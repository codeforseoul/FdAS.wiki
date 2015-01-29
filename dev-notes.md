### production info

임시 도메인: fdas.mozo.kr

```
client/javascripts/constatnt/define.js

define([], function(){
	return {
		'host': 'localhost:3000',
		'serviceHost': 'localhost:3000', // fdas.mozo.kr

server/config.json

{
  "restApiRoot": "/api",
  "host": "0.0.0.0",
  "port": 3000,
  "url": "http://localhost:3000/",
  "cookieSecret": "246bace2-38cb-4138-85d9-0ae8160b07c8"
}
```

### development
처음에 vagrant 등 개발 환경 구성하고 나면 몽고에 데이터가 없습니다.   
프로젝트 디렉토리에서 아래 명령어를 실행하면 임시 데이터가 들어갑니다.

#### 임시 데이터 넣기
- node server/create-test-grade-data.js
- node server/create-test-reply-data.js
- node server/create-test-service-data.js
- node server/create-test-user-data.js





