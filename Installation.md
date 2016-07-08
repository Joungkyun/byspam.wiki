BySpam Installation
====

## 1. 설치 전 참고 사항

***BySpam***은 ***smtp dameon***과 ***procmail***에 연동되어 작동을 합니다. 설치 후에 따로 구동을 하는 것이 아니라 smtp에 연동이 되어 알아서 작동이 되게 됩니다. 일단 설치를 마친 다음에 제대로 설치가 되었는지는 일단, ***procmailrc*** 에 ***INCLUDERC*** 행에서 ***filter.rc*** 를 인클루드 하고 있는지 여부를 확인한 다음 smtp daemon을 재시작한 후에 /var/log 에 있는 procmail 로그 파일을 살펴 보면 됩니다. 간단하게 제대로 작동하는지 테스트 하는 방법은 

>1. 설치 후 procmailrc 에 fliter.rc 를 등록한 후 smtp 재시작 
2. tail -f /var/log/procmail 명령을 실행하여 실시간 모니터링 
3. 제목에 광고 라는 문자를 넣어 메일을 발송 
4. byspamTrash 를 실행하여 이 메일이 Trash 에 있는지 확인 


의 과정을 거치면 됩니다.

## 2. BySpam 의 설치 옵션 

***BySpam*** 1.0은 이전 버전과 달리 ***autoconf***를 도입하였습니다. 그러므로 1.0 부터는 ***upgrade*** 와 ***uninstall*** 스크립트를 제공하지 않습니다. 

***BySpam*** 설치 방법은 ```./configure --help``` 명령으로 알 수 있습니다. 

```bash
[root@host byspam-1.0.4]$ `configure' configures byspam 1.0.4 to adapt to many kinds of systems.

Usage: ./configure [OPTION]... [VAR=VALUE]...

To assign environment variables (e.g., CC, CFLAGS...), specify them as
VAR=VALUE.  See below for descriptions of some of the useful variables.

Defaults for the options are specified in brackets.

Configuration:
  -h, --help              display this help and exit
      --help=short        display options specific to this package
      --help=recursive    display the short help of all the included packages
  -V, --version           display version information and exit
  -q, --quiet, --silent   do not print `checking...' messages
      --cache-file=FILE   cache test results in FILE [disabled]
  -C, --config-cache      alias for `--cache-file=config.cache'
  -n, --no-create         do not create output files
      --srcdir=DIR        find the sources in DIR [configure dir or `..']

Installation directories:
  --prefix=PREFIX         install architecture-independent files in PREFIX
                          [/usr/local/byspam]
  --exec-prefix=EPREFIX   install architecture-dependent files in EPREFIX
                          [PREFIX]

By default, `make install' will install all the files in
`/usr/local/byspam/bin', `/usr/local/byspam/lib' etc.  You can specify
an installation prefix other than `/usr/local/byspam' using `--prefix',
for instance `--prefix=$HOME'.

For better control, use the options below.

Fine tuning of the installation directories:
  --bindir=DIR           user executables [EPREFIX/bin]
  --sbindir=DIR          system admin executables [EPREFIX/sbin]
  --libexecdir=DIR       program executables [EPREFIX/libexec]
  --datadir=DIR          read-only architecture-independent data [PREFIX/share]
  --sysconfdir=DIR       read-only single-machine data [PREFIX/etc]
  --sharedstatedir=DIR   modifiable architecture-independent data [PREFIX/com]
  --localstatedir=DIR    modifiable single-machine data [PREFIX/var]
  --libdir=DIR           object code libraries [EPREFIX/lib]
  --includedir=DIR       C header files [PREFIX/include]
  --oldincludedir=DIR    C header files for non-gcc [/usr/include]
  --infodir=DIR          info documentation [PREFIX/info]
  --mandir=DIR           man documentation [PREFIX/man]

Optional Packages:
  --with-PACKAGE[=ARG]    use PACKAGE [ARG=yes]
  --without-PACKAGE       do not use PACKAGE (same as --with-PACKAGE=no)
  --with-filter=PATH      byspam filter path (default @sysconfdir@/Filter)
  --with-procrc=PATH      procmailrc path (default /etc/procmailrc)
  --with-perl=PATH        perl path (system default)

Report bugs to <http://oops.org>.
[root@host byspam-1.0.4]$
```

## 3. BySpam 설치 옵션 예제 

***configure*** 시에 ***--sysconfdir*** 옵션과 ***--with-filter*** 옵션을 꼭 위치를 지정해 주는 것을 권장 합니다. 기본적으로 권장하는 설치 옵션 설정은 다음과 같습니다.

```bash
[root@host byspam-1.0.4]$ ./configure --prefix=/usr \
                                      --sysconfdir=/etc/byspam \
                                      --with-filter=/etc/byspam/Filter \
                                      --with-perl=/usr/bin/perl \
                                      --with-procrc=/etc/mail/procmailrc
[root@host byspam-1.0.4]$ make
[root@host byspam-1.0.4]$ make install
```

배포본 패키징이나 또는 설치 위치를 미리 확인을 해 보고 싶다면 ***make install*** 시에 ***DESTDIR*** 환경 변수를 사용할 수 있습니다.

```bash
[root@host byspam-1.0.4]$ make install DESTDIR=/tmp/byspam-test-install
```

이렇게 설치를 하면, /tmp/byspam-test-install 아래에 설치가 됩니다.

설치를 완료 하였으면, ***procmailrc*** 파일(보통 /etc 또는 /etc/mail 에 있습니다.)에 ***BySpam*** filter를 등록해 주어야 합니다.

```bash
[root@host byspam-1.0.4]$ cat <<EOF >> /etc/procmailrc
INCLUDERC=/etc/byspam/filter.rc
EOF
[root@host byspam-1.0.4]$
```

## 4. BySpam 설정 파일 

설치를 완료 했다면, 간단한 설정을 알아 보도록 하겠습니다. 일단 ***BySpam*** 의 설정파일은 ***byspam.conf*** 와 ***filter.rc*** 가 존재합니다. 이 파일은 설치 시에 ***@confdir@***로 지정한 디렉토리에 위치합니다. 

### 4.1 filter.rc

***filter.rc***는 ***procmail***에 ***BySpam***을 연결하는 설정 파일 입니다. ***procmailrc***에서 ***INCLUDERC*** 옵션을 이용하여 이 파일을 include 하도록 설정을 해 주면 됩니다.

***filter.rc***에서는 ***BySpam***이 처리할 메일의 용량 설정이 들어 있습니다. 즉, 여기서 지정한 이상의 크기를 가진 메일(첨부 파일 용량을 포함)은 검사를 하지 않는다는 의미입니다.

***BySpam***은 기본적으로 총 용량 약 (첨부파일을 포함한) ***5 MB*** 이하의 메일만을 체크를 합니다. 이는 ***BySpam***이 메일 전체를 사람이 판독할 수 있는 형태로 파싱을 하여 필터링을 하므로 용량이 큰 메일이 오면 서버에 부하를 주기 때문입니다. 실제로 ***BySpam***5 MB***BySpam*** 정도의 설정이면 거의 99% 는 필터링이 되어 진다고 봅니다만, 이것도 클 수 있습니다. 만약 메일 서버의 부하가 높거나 또는 전송되는 메일의 크기가 얼마되지 않는다고 생각한다면 ***BySpam***1 MB***BySpam*** 정도로 수정을 해 주는 것이 좋습니다. 널널한 서버에서는 별로 신경을 쓰지 않아도 상관이 없겠지만 말이죠. 각설하고, 이 부분을 수정하는 방법을 보도록 하겠습니다. 

```bash
[root@host ~]$ cat /etc/byspam/filter.rc
... 상략 ...
# size 가 5500000 byte 미만일 경우만 체크
:0
  * < 5500000
  {
    # 필터링 체크
    FilterValue=`/usr/bin/byspamFilter`

... 하략 ...
[root@host ~]$
```

위의 예와 같이 ```* < 55000000``` 라인에서 설정이 됩니다. 여기서의 55000000 값은 55000000 byte를 의미합니다. 이 부분을 수정해 주시면 되며, ***1 MB***의 경우에는 ```1024 * 1024 * 1024```의 값을 지정하면 됩니다.

### 4.2 byspam.conf

## 5. BySpam 필터 설정 

## 6. Trash 관리 