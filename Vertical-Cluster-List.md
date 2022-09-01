# Description
<img width="348" alt="image" src="https://user-images.githubusercontent.com/41473964/186888404-8672bb1f-c324-4b1b-8432-86d392d1cff6.png">

위 그림에서는 Graph와 details라고 적힌 부분입니다.
그러나 Detail 컴포넌트와 구별하기 위하여 이하 Summary로 언급하겠습니다.
왼쪽 Graph와 오른쪽 Summary가 존재합니다.
지정된 height을 기준으로 scroll할 수 있습니다.

## Collapsable Graph
@vgihan 님

![image](https://user-images.githubusercontent.com/41473964/186885097-f3d98616-1b47-445b-9dc2-0192fb482364.png)
위 이미지를 수직으로 변형하여 적용합니다.

## Profile & Summary
@jejecrunch 님

![image](https://user-images.githubusercontent.com/41473964/186888926-bc4c1730-b528-481a-8d2e-4abf962ed05a.png)

commit author의 이름과 클러스터 맨 마지막의 commit message가 보여집니다.
이때 commit author의 경우 cluster별로 가공하고 있으며, 보여지는 것은 4~5개 정도로 진행할 예정입니다.
여기서 한 개의 summary를 누르면 해당 내용의 index 데이터가 Detail 컴포넌트와 Statistics 컴포넌트에 전달됩니다.

# Usage Type

```ts

interface Info {
  ids: Array<Array<string>>;
  names: Array<Array<string>>;
  messages: Array<string>;
  lengths: Array<number>;
  graphHeights: Array<number>;
};
```

@jejecrunch
* ids : commit의 id를 모아둔 배열
* names : commit author를 cluster별로 모아둔 배열
* messages : commit message를 모아둔 배열

@vgihan
* lengths : cluster별로 commit의 갯수를 모아둔 배열
* graphHeights : commit의 갯수에 따른 height을 미리 넣어둔 배열

위와 같이 interface를 결정했습니다.
