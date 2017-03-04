어플리케이션에 필요한 모듈을 불러올땐 require 명령을 사용함.
HTTP 모듈을 불러오고 반환되는 HTTP 인스턴스를 http 변수에 저장

http 인스턴스를 사용하여 http.createServer() 메소드를 실행

listen 메소드를 사용하여 포트 8081과 bind


http.createServer() 의 매개변수로는 request와 response를 매개변수로 가지고있는 함수를 넣어준다.

main.js
```
var http = require("http");

http.createServer(function(request, response){
    /* 
        HTTP 헤더 전송
        HTTP Status: 200 : OK
        Content Type: text/plain
    */
    response.writeHead(200, {'Content-Type': 'text/plain'});
    
    /*
        Response Body 를 "Hello World" 로 설정
    */
    response.end("Hello World\n");
}).listen(8081);
console.log("Server running at http://127.0.0.1:8081");
```

node main.js 로 web구현확인가능

