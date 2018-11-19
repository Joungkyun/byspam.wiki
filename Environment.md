## BySpam 을 사용하기 위한 환경 체크

이 문서는 ***BySpam*** 1.0을 사용하기 위한 환경에 대한 문서입니다.

***BySpam*** 을 사용하기 위해서는 ***SMTP 데몬*** 에 ***procmail*** 이 연동이 되어 있어야 하며, ***perl*** 이 설치되어 있어야 합니다.

***BySpam*** 의 필터링은 ***perl*** 과 ***perl*** 의 ***MIME-Base64*** 모듈이 필요합니다. 만약 이 모듈이 설치가 되어 있지 않다면 아래를 참고하여 설치를 하도록 합니다.

***perl*** 5.8 이상 버전에서는 기본적으로 ***BySpam*** 을 구동하는데 필요한 모듈들이 모두 기본 지원이 됩니다.

5.8 미만 버전 사용자들은 ***MIME::Base64*** 모듈이 지원되는지 아래와 같이 확인 하도록 합니다.

## 1. ***MIME::Base64*** 모듈 설치 확인

```bash
   [root@host ~]$ perl -e 'use MIME::Base64;'
```

위의 명령을 실행하였을 때, 아무런 메세지가 나오지 않는다면, 설치가 되어 있는 것 입니다. 만약 어떠한 메세지(에러 메세지이다) 가 나온다면, ***CPAN*** 을 이용해서 모듈을 설치 하도록 합니다.

## 2. Shared memory support

***BySpam*** 1.0 부터는 shared memory를 이용합니다. 기존의 ***BySpam*** 이 프로세스가 구동일 될 때 마다 config file 과 filter file 들을 open 하던 문제를 1.0 부터는 처음 process 가 구동이 될 때, shared memory 에 올려 놓고, 그 이후에 구동되는 프로세스들은 shared memory 의 정보를 가져와서 처리하게 됩니다.

이 기능은 기본이 아니며 perl 5.6 / 5.8 사용자 모두 ***IPC::ShareLite*** 모듈을 설치해 주면 ***BySpam*** 이 자동적으로 이 모드를 사용하게 됩니다.

shared memory mode 로 작동할 경우에는, ***byspam.conf*** 와 filter file 을 변경하였을 때, ***byspamReload*** 명령을 아무런 옵션 없이 구동해 줘야 변경된 설정이 반영이 됩니다.

사용하던 shared memory 를 초기화 하고 싶을 경우에는, ***byspamClear*** 명령을 실행 하면 됩니다.

***IPC::ShareLite*** 모듈 설치는 상단의 ***Mime::Base64*** 모듈 설치 파트를 참고하도록 하며, 적극적으로 이 기능을 사용하는 것을 권장 합니다. 물론, 이 모듈이 있거나 없거나 작동하는 것은 ***BySpam*** 이 내부적으로 알아서 합니다.

***IPC::ShareLite*** 모듈 설치할 때 무언가 물어보는 것이 있는데, 그냥 무시하고 무조건 enter 를 치면 됩니다.