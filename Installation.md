BySpam Installation
====

## 1. 설치 전 참고 사항

***BySpam***은 ***smtp dameon***과 ***procmail***에 연동되어 작동을 한다. 설치 후에 따로 구동을 하는 것이 아니라 smtp에 연동이 되어 알아서 작동이 되게 된다. 일단 설치를 마친 다음에 제대로 설치가 되었는지는 일단, ***procmailrc*** 에 ***INCLUDERC*** 행에서 ***filter.rc*** 를 인클루드 하고 있는지 여부를 확인한 다음 smtp daemon을 재시작한 후에 /var/log 에 있는 procmail 로그 파일을 살펴 보면 된다. 간단하게 제대로 작동하는지 테스트 하는 방법은 

>1. 설치 후 procmailrc 에 fliter.rc 를 등록한 후 smtp 재시작 
2. tail -f /var/log/procmail 명령을 실행하여 실시간 모니터링 
3. 제목에 광고 라는 문자를 넣어 메일을 발송 
4. byspamTrash 를 실행하여 이 메일이 Trash 에 있는지 확인 


의 과정을 거치면 된다.

## 2. BySpam 의 설치 옵션 



## 3. BySpam 설치 옵션 예제 

## 4. BySpam 설정 파일 

## 5. BySpam 필터 설정 

## 6. Trash 관리 