QMail 에서 BySpam 사용하기
====

이 문서는 유재현&lt;ibecky@dreamwiz.com&gt;님께서 포스팅 해 주셨습니다.

***/var/qmail/rc*** 파일 수정

```inc
exec env - PATH="/var/qmail/bin:$PATH" \ 
qmail-start '|preline /usr/bin/procmail -p -m /etc/procmailrc ./Maildir/' splogger qmail 
```

***/etc/procmailrc*** 파일 수정

```inc
VERBOSE=no 
DEFAULT=$HOME/Maildir/new/`date +%s`.$$.$HOST 
LOCKFILE=/var/tmp/$LOGNAME 
INCLUDERC=/usr/local/byspam/etc/filter.rc 
```

설정을 마친 후에, qmail을 재시작 하면 됩니다.