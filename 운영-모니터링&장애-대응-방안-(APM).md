# Application Performance Monitoring(APM) and System Monitoring

on-host application의 성능 matrix 모니터링 (request/sec, response latency, resquest-response statistics 등)의 어플리케이션의 성능과 관련한 실시간 모니터링과 장애 대응 경보(alert)가 가능한 시스템

## Overview
* WAS 성능 모니터링
* Micro Architecture로 분산된 서버들간의 트랙젝션 추적 가능
* 장애 노드에 대한 추적 가능
* 트랜젝션 구간별 성능 측정 가능
* 시스템 리소스 모니터링 측정

## Reference
* [Github](https://github.com/naver/pinpoint)
* [기술 블로그 - 대규모 분산 시스템 추적 플랫폼, Pinpoint](https://d2.naver.com/helloworld/1194202)
* [소개/설치 방법](http://dev2.prompt.co.kr/33)

## Screenshot
![](https://github.com/naver/pinpoint/raw/master/doc/images/ss_server-map.png)

![](https://github.com/naver/pinpoint/raw/master/doc/images/ss_call-stack.png)

![](https://github.com/naver/pinpoint/raw/master/doc/images/ss_inspector.png)