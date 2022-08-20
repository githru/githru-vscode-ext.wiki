# 각 feature 톺아보기

<details>
<summary>git log</summary>
</details>

<details>
<summary>DAG</summary>

## DAG (Directed Acyclic Graph)

- 순환이 없는 무한 유향 그래프 [wikipedia](https://ko.wikipedia.org/wiki/%EC%9C%A0%ED%96%A5_%EB%B9%84%EC%88%9C%ED%99%98_%EA%B7%B8%EB%9E%98%ED%94%84)
  - 방향 그래프이므로, 각 간선은 방향을 가진다.
  - 비순환 그래프이므로, 임의의 노드 s, v에서 s -> v로 향하는 경로가 있다면 v -> s 방향으로 이어지는 경로는 없다.

### Git Commit DAG

Git 메타데이터는 각 커밋의 집합이다. 커밋은 부모 커밋과 연결되며, 이는 DAG로 표현된다.

![Git Commit DAG](https://user-images.githubusercontent.com/40057032/185669442-1a0f05c1-086f-499a-a38b-641c5e4deb98.png)
[이미지 출처](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

- Root 노드는 여러개일 수 있다 (orphan branch)
- 하나의 노드가 여러 개의 parent를 가질 수 있다 (merge commit)

#### 한계

프로젝트가 성장하는 만큼, 개발자가 만드는 브랜치 수와 생성되는 implicit branch도 늘어난다. 
브랜치의 개수가 많아지면 그래프가 매우 많은 갈래로 갈라지며 복잡해지고, 결국 그래프만을 통해서는 전반적인 개발 히스토리를 알기 어렵다.

### [기존 코드 분석](https://github.com/githru/githru/blob/master/frontend/src/components/analyzer/GitAnalyzer.js#:~:text=%7D-,buildContextAbstractionGraph,-()%20%7B)

기존 Githru Analyzer에서, 그래프를 생성하는 코드를 간소화한 코드.

#### DAG 부분에서 해줘야 할 일

- 주요
  - 커밋 리스트의 각 커밋에 해당하는 노드를 생성
    - 이때, 커밋과 parent commit이 연결될 수 있도록 처리해주기 (이후 STEM 생성을 위해)
  - 노드를 잇는 간선 생성
    - 🤔 사용하는 곳이 있는지?
- 부차적
  - 커밋이 머지 커밋인지 체크
  - 머지 커밋에 PR 정보를 연결
  - 커밋에 등록된 태그가 release 태그인지 확인 + release 태그라면 노드에 표시해주기

```ts
const allNodeMap: Map<string, CommitNode> = new Map();
const allNodeList: Array<CommitNode> = [];
const rootNodeList: Array<CommitNode> = [];
const edgeList: Array<CommitEdge> = [];
const nodeToFirstParentIdMap: Map<string, string> = new Map();

function buildContextAbstractionGraph(commits, headId) {
    // 커밋 노드 생성
    commits.forEach(commit => {
        const node = new CommitNode(commit.id, commit);
        allNodeList.push(node);
        allNodeMap.set(commit.id, node);

        if (commit.parents.length === 0) {
            rootNodeList.push(node);
        } else {
            // 나중에 STEM 만들 때 필요함
            nodeToFirstParentIdMap.set(commit.id, commit.parents[0]);
        }

        if (isMergeCommit(node)) {
            node.isMergeCommit = true;
        }
    })

    /**
     * -- 여기서 PR 관련 처리...
     */

    // 간선 생성 =>> view에서 사용?
    commits.forEach(commit => {
        commit.parents.forEach(parentId => {
            const edge = new CommitEdge(commit.id, parentId);
            edgeList.push(edge);
        })
    })

    /**
     * -- 여기서 tag 관련 처리...
     * release 태그가 붙은 커밋을 가진 노드는 isMajorRelease 표시해둔다.
     */

    /**
     *  STEM 만드는 부분
     */
    const allBranchedNodes = allNodeList.filter(node => node.hasBranches());
    const branchIdToNodeListMap: Map<string, CommitNode[]> = new Map();

    allBranchedNodes.forEach(branchedNode => {
        let nowNode = branchedNode
        const isHead = branchedNode.id === headId

        const orderedNodeListInBranch = [branchedNode];
        // 브랜치가 가리키고 있는 노드부터 parent 방향으로 순회한다
        while (nowNode.id in nodeToFirstParentIdMap) {
            nowNode = nodeToFirstParentIdMap[nowNode.id];
            if (isHead) {
                nowNode.isMainStream = true;
            } else if (nowNode.isRoot()) {
                break;
            }

            orderedNodeListInBranch.push(nowNode);
            nowNode.leafNode = branchedNode;
        }

        branchIdToNodeListMap.set(branchedNode.id, orderedNodeListInBranch);
    })

    /**
     * -- 여기서 implicit branch number 계산..
     */

    /**
     * CSM 만드는 부분
     * -- 여기서 branchIdToNodeListMap를 돌면서, 머지 커밋을 찾는다...
     * 머지 커밋을 찾으면 squash함
     */
}
```
</details>

<details>
<summary>STEM</summary>
</details>


<details>
<summary>CSM</summary>

## CSM (Context-preserving Squash Merge)
- 필요한 이유
  - DAG의 병합 커밋에서 부모로 돌아가는 것을 추적하는 것은 힘듬
  - DAG를 STEM으로 변환하는 것은 복잡도를 낮출 수 있으나 STEM의 수를 줄이지는 못함
- 방식
  - 병합 커밋을 단순성을 위해서 단일 노드에 합침
  - 컨텍스트를 보존하기 위해서 메시지를 가져옴
  - ! 커밋이 여러 CSM 기반의 부모인 경우 가장 왼쪽에 있는 커밋을 기준으로 선택
  - Author, Commit Type, Log Message 등을 수집해 필드 끝에 추가
  - 병합된 PR의 경우 PR의 추가 정보들 (Pull Number, Message, Content)를 포함

## [target codes](https://github.com/githru/git-metadata-preprocessor/blob/master/code/logGenerator.ipynb)
### Reducing raw PR data to compact PR data
Python
```.py
with open("../log/" + repo_name + ".pulls_raw.json", "r", encoding="utf-8") as pulls_json:
    raw_pulls = json.load(pulls_json)
    pulls_compact_data = []
    for item in raw_pulls:
        newItem = {}
        newItem["number"] = item["number"]
        newItem["state"] = item["state"]
        newItem["title"] = item["title"]
        newItem["body"] = item["body"]
        newItem["message"] = item["title"] if item["body"] == None else item["title"] + " " + item["body"]
        newItem["merge_commit_sha"] = item["merge_commit_sha"]
        newItemHead = {}
        newItemHead["sha"] = item["head"]["sha"]
        newItem["head"] = newItemHead
        newItemBase = {}
        newItemBase["sha"] = item["base"]["sha"]
        newItem["base"] = newItemBase
        newItem["commitsLink"] = item["_links"]["commits"]["href"]
        newItem["merged"] = item["merged"]
        pulls_compact_data.append(newItem)
    
    with open("../log/"+ repo_name + "." + "pulls_compress.json","w", encoding="utf-8") as info_json:
        json.dump(pulls_compact_data, info_json, indent="\t")
```
JS (porting sample)
```.js
return pull_requests.map({number, state, title, body, merge_commit_sha, head, base, _link: {commits: {href}}, merged} => {
  number,
  state,
  title,
  body,
  message: body ? `${title} ${body}` : title,
  merge_commit_sha,
  head,
  base,
  commitsLink: href,
  merged,
}
```
Remark

개발 단계에서 commitsLink를 그대로 사용할지 의사결정 필요 (좋은 단어 선택이 있다면 변경 가능)

### Connecting pull / issue info with commit history
Python
```.py
with open('./token.txt', "r") as token_file:
    access_token = "?access_token=" + token_file.readline()

def add_issue():
    origin_file_name = "../log/" + repo_name + ".nlp.json"
    
    with open(origin_file_name) as origin_commit_file:
        origin_commits = json.load(origin_commit_file)
        for commit in origin_commits:
            message = commit["message"]
            issue_reg = re.compile("#\d+")
            m = issue_reg.findall(message)
            
            related_issues = []            
            if m:
                for issue in m:
                    related_issues.append(issue[1:])
            
            commit["issues"] = related_issues
    
        return origin_commits

def add_pull(origin_commits):
    origin_pull_file_name = "../log/" + repo_name + ".pulls_compress.json"
    final_file_name = "../log/" + repo_name + ".nlp.withissue.json"
    
    sha2Index = {}
    
    for (idx, commit) in enumerate(origin_commits):
        sha2Index[commit["id"]] = idx
        
    with open(origin_pull_file_name) as pull_info_file:
        pulls_info = json.load(pull_info_file)
        
        print("Total pull #: " + str(len(pulls_info)))
        for (idx, pull) in enumerate(pulls_info):
            link = pull["commitsLink"]
            r = requests.get(link + access_token)
            if (r.ok):
                repoItem = json.loads(r.text or r.content)
                for commit_info in repoItem:
                    try:
                        index = sha2Index[commit_info["sha"]]
                    except:
                        continue
                    
                    if "pulls" not in origin_commits[index].keys():
                        origin_commits[index]["pulls"] = [int(pull["number"])]
                    else:
                        origin_commits[index]["pulls"].append(int(pull["number"]))
            else:
                while True:
                    print("Wait until the api rate restores...[3 minutes]")
                    time.sleep(180)
                    remaining_rate = retreive_rate(access_token)              
                    print("Remaining API Rate: " + str(remaining_rate) + " times")
                    if(remaining_rate > 2000):
                        break
            if idx % 10 == 0:
                print("Pull #" + str(idx) + " handled")

    final_file = open(final_file_name, "w")
    final_file.write(json.dumps(origin_commits, indent=4, separators=(',', ': ')))
   
add_pull(add_issue())
```
JS (porting sample)
```.js
const regex = new Regex('#\d+');

const commits = origin_commits;

for(const commit of commits) {
  const {message} = commit;
  const pullRequestMessages = message.filter(m => regex.test(m));
  const related_issues = [];
  for(const pullRequestMessage of pullRequestMessages) {
    related_issues.push(pullRequestMessage.slice(1));
  }
  commit.issues = related_issues;
}

const add_pull = async (origin_commits) => {
  const sha2Index = {};
  origin_commits.foreach((commit, index) => {
    sha2Index[commit.id] = index;
  });

  const pullRequests = pulls_compression;
  for(const [index, pullRequest] of pullRequests.entries()) {
    const response = await axios.get(pullRequest.commitsLink) // TODO : request as octokit
    if(response.ok) {
      const targetCommit = response.text || response.content;
      targetCommit.foreach(info => {
        let index;
        if(info.sha) {
          index = sha2Index[info.sha]; 
        } else {
          continue;
        }
        if(origin_commits[index].keys().has("pulls"))
          origin_commits[index]["pulls"].push(+pullRequest["number"]);
        else
          origin_commits[index]["pulls"] = +pullRequest["number"];
      });
    } else {
      // TODO : retry as octokit
    }
  }
}
```
Remark

regex를 사용하는 이유는 `#35`와 같은 PR로 구성되어 있는 커밋 메시지를 찾기 위함

개발 단계에서 확인이 필요한 사항
- message가 어떤 Type인지 (Array | Object)일 가능성 높음
- slice(1)을 하는 행위
- axios call의 response Type
- 현재 python코드에서 exception처리되어 있는 부분을 핸들링하기

Squash Merge
- https://github.com/githru/githru/blob/master/frontend/src/components/analyzer/GitAnalyzer.js#L91
</details>