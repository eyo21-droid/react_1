● REACT 설치하기
- https://ko.legacy.reactjs.org/ : 시작할 때 참조하는 react 라이브러리 사이트입니다.
- https://ko.legacy.reactjs.org/docs/create-a-new-react-app.html#create-react-app

npx create-react-app my-app
cd my-app
npm start


	npx create-react-app .

- https://nodejs.org/ko/download : Node.js 다운로드(v20.19.4(LTS))를 선택해서 다운로드 하기

- Node.js 확인방법 : window 버튼 옆에 검색버튼 클릭 -> cdm : 명령프롬프트 프로그램 선택
  C:\Users\302-3>npm –v : 버전확인 10.8.2: 완료
- npm : 패키지를 설치하고 관리하는 명령어(자주쓰는 명령어를 다운받아서 쓸 때 사용)
- npx : 패키지를 임시로 실행하는 도구(명령어를 다운받지 않고 온라인상에서 실행)
- create-react-app my-app 설치
  npm install –g create-react-app  

create-react-app 안될때는
	Node.js 다운로드(v20.19.4(LTS))를 확인
	제어판 – 프로그램 삭제 = Node.js 더블클릭해서 삭제 후 재부팅

npx create-react-app my-app
cd my-app
npm start


- node_modules : 프로젝트에서 사용하는 외부 라이브러리와 모듈이 들어있는 저장소
- public 폴더 : 이 폴더는 웹 애플리케이션의 루트 폴더입니다. html 파일, 이미지 파일, 파비콘 파일 등과 같은 리소스 파일을 가지고 있는 폴더입니다. (index.html 필요)
- src 폴더 : 소스코드를 모두 포함하고 있는 폴더
- App.js : 이 파일은 리액트 애플리케이션의 최상위 컴포넌트인 “App” 컴퍼넌트를 정의 한 파일입니다.
- package.json : 프로젝트의 이름, 버전, 필요한 패키지들, 스크립트 등의 정보를 저장한 파일입니다.

- node_modules 삭제 후: npm i 쓰면 재설치됨 (작업한거 보낼 때 module 삭제하고 보낼 것)
  npm start 입력해야 서버 연결됨