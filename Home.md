BySPAM 이란?
====

## 1. License

Copyright &copy; 2016 JoungKyun.Kim &lt;http://oops.org&gt; and all rights reserved.

이 프로그램은 [BPL(BOB Please License)](/JoungKyun/byspam/blob/master/LICENSE)의 적용을 받습니다.

## 2. 소개

***By SPAM*** 은 스팸메일 때문에 이 프로그램이 만들어 졌다는 의미입니다. 이 프로그램은 ***procmail*** 에 의해 호출이 되어지며, ***perl*** 로 작성이 되어져 있습니다. 

***By SPAM*** 은 root 의 권한으로 작동을 합니다. 또한 계정 유저의 권한으로도 작동이 가 능 합니다. 이 프로그램을 root 의 권한 또는 계정 유저의 권한으로 동시에 사용하는 것은 권장하지 않습니다. 동시에 사용할 경우 중복 필터링이 되기 때문에 관리자는 이 프로그램을 사용함에 있어 중앙 집중식(루트의 권한)으로 메일 필터를 제어할 것인지 각 계정에게 메일 필터를 할 것인지를 결정해야 합니다. 

중앙집중식으로 관리를 할 경우엔 설치시 ./configure 에서 --level=root 를 지정하며 각 계정에서 설정을 할 경우에는 ./configure --level=account 로 할 수 있습니다. 

필터링은 메일 헤더에서 <u>제목, From, To, Date</u> 를 할 수 있으며, 이 외의 헤더에 대해서 사용자 지정을 하여 필터링 할 수 있습니다. 또한 메일 본문 역시 필터링이 가능하며, plain, base64, qouted-printable 인코딩 된 모든 메일을 필터링 할 수 있습니다. 

또한, 필터링 문자는 ***perl*** 의 정규표현식을 이용하여 필터링을 하기 때문에 아주 강력 하지만, 대신 아주 조심해서 설정을 해 주셔야 합니다. 이 프로그램을 사용하기 위해서는 간단한 정규 표현식에 대해서는 이해를 하셔야 합니다. 이를 위해서 ***regexChk*** 라는 유틸리티를 지원 합니다. 

1.0.0 부터는 charset 을 체크하여 변환을 하도록 지원이 추가가 되었습니다. EUC-KR 시스템에서 UTF8 메일을 체크하지 못하던 또는 UTF8 시스템에서 EUC-KR 로 오는 메일을 처리하지 못하던 문제가 해결이 되었습니다. 

## 2. 주의 사항

By SPAM 의 필터링 방식은 인코딩 되어 있는 내용들을 우리가 인식을 할 수 있도록 디코딩을 하여 필터링을 하는 방식입니다. 하지만 이 디코딩시의 문제는 한글 문자셋에 대해서만 필터링이 가능합니다. 영어와 EUC-KR KSX 5601 UTF-8 이외의 문자셋에 대해서는 정상작동을 하지 못합니다.

또한, By SPAM 은 Perl 의 정규표현식을 이용한 필터링을 합니다. 만약 정규 표현식에 대한 지식이 모자르다고 생각하시는 분들께는 절대 권장하지 않습니다. 조금만 잘못 설정해도 모든 메일들이 Trash 로 가 버리게 됩니다. 

아주 중요한 문제이니 잘 생각하고 사용하시기 바랍니다. 

0.x 에서 1.x 로 업데이트를 할 경우, byspam.conf 는 꼭 1.x 용을 재 편집 해서 사용하셔야 합니다. 특히 share memory 를 사용하실 경우에는 일단 byspam update 이 후에, IPC::ShareLite 모듈을 설치 하십시오. 

## 3. 참고 문서

1. [[BySpam을 사용하기 위한 환경|Environment]]
2. [[BySpam Installation|Installation-And-Configuraion]]
3. [[Trash 사용하지 않고, 메일에 SPAM mark 하기|SPAM-Marking]]
4. [[필터링 된 스팸을 특정 계정으로 보내기|SPAM-Forwarding]]
5. [[QMail|QMail]]