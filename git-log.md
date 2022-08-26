
## git log

Git metadata는 각 commit에 대한 정보 모음이다. 각 commit에는 작성자, 메세지, 날짜, 변경사항 등의 정보가 담겨 있다. commit은 상위 commit에 연결되므로 metadata는 DAG로 표현될 수 있다. 



<img width="1083" alt="image" src="https://user-images.githubusercontent.com/60775453/186929813-c8c4f968-63d8-4702-a635-d9bcff526b83.png">

<img width="448" alt="image" src="https://user-images.githubusercontent.com/60775453/186929886-8118a1aa-4726-4179-a1ab-4676bf380114.png">


commit은 다음과 같은 유형으로 나눌 수 있다.
- 일반
- merge
- PR

각 commit log의 형태가 달라 구성하는 interface도 달라진다.