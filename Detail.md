# Detail

## Render 조건

Vertical Cluster List Feature의 Summary Component를 클릭하는 경우 Detail Component가 렌더링 됩니다.

## Props

{ data , id }

data : 전체 데이터 <br />
id : Click한 Summary ( Commit ) Id

## Component UI

![스크린샷 2022-09-03 오전 4 23 17](https://user-images.githubusercontent.com/70205497/188223219-fe4a5c26-76d3-4c4d-97a9-5eb72d2d7992.png)

## Component UI Data

diffStatistics => Statistics Component 렌더링 <br />
author => name => Summary Component 렌더링 , email 렌더 가능 <br />
authorDate => 렌더 가능 <br />
commitDate => 렌더 가능 <br />
committer => name,emails 렌더 가능 <br />
message => Summary Component 에서 렌더링 <br />
해당 STEM 의 COMMIT 나열 가능 <br />

## 희망

- relation issue  => 메세지에서 찾아야 하는가 ?
- relation pr => url 가져올 수 있는가 ?