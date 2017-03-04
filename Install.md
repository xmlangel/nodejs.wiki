ubuntu 환경에서 설치하기
```
apt-get update 
apt-get install -y nodejs
apt-get install -y npm
ln -s /usr/bin/nodejs /usr/bin/node
```

helloworkl 로 동작하는지 확인

main.js 파일 생성

```
/* Hello World in NodeJS */
console.log("Hello, World!");
```
확인
```
node main.js
```

결과
```
Hello, World!
```