● REACT 설치하기
- https://ko.legacy.reactjs.org/ : 시작할 때 참조하는 react 라이브러리 사이트입니다.
- Node.js를 다운로드(v20.19.4(LTS))를 선택해서 다운로드 하기 https://nodejs.org/ko/download
- https://ko.legacy.reactjs.org/docs/create-a-new-react-app.html#create-react-app(추천 툴체인 찾기)

npx create-react-app my-app
cd my-app
npm start


- Node.js – 확인방법 – 윈도우버튼 옆에 검색버튼 클릭 – cdm – 명령프롬프트 프로그램 선택
  C:\Users\302-4>npm –v : 버전확인 10.8.2 ->완료
- npm : 패키지를 설치하고 관리하는 명령어(자주쓰는 명령어를 다운 받아서 쓸 때 사용)
- npx : 패키지를 임시로 실행하는 도구(명령어를 다운받지 않고 온라인 상에서 실행)

- create-react-app 설치(비쥬얼스튜디오에서 컨트롤 J 후 붙여넣기, 한칸 띄우고 . 쓰고 엔터)
- npm install –g create-react-app(이건 복붙하면 안됨 직접 써야함, 처음 깔때)


- creat-react-app 안될때는
  Node.js 다운로드(v20.19.4(LTS))를 확인
  제어판 – 프로그램 삭제 = node.js 더블클릭해서 삭제 후 재부팅

npx create-react-app my-app
cd my-app
npm start


- node_modules : 프로젝트에서 사용하는 외부 라이브러리와 모듈이 들어있는 저장소
- public 폴더 : 이 폴더는 웹 애플리케이션의 루트 폴더입니다. html 파일, 이피지 파일, 파비콘 파일 등과 같은 리	        소스 파일을 가지고 있는 폴더입니다.

- node_modules를 삭제했다면 npm I를 써서 재설치할 수 있음
- npm start를 써서 리액트 창을 열 수 있음

- src 폴더 : 모든 소스코드를 포함하고 있는 폴더

- App.js : 이 파일은 리액트 애플리케이션의 최상위 컴포넌트인 “App” 컴퍼넌트를 정의 한 파일입니다.

- package.json : 프로젝트의 이름, 버전, 필요한 패키지들, 스크립트 등의 정보를 저장한 파일입니다.
npm i : 노드 모듈 어쩌구