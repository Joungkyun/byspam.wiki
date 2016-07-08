필터링 된 스팸을 특정 계정으로 보내기
====

spam 이라는 계정으로 모든 spam 을 몰아 버릴 경우의 예 입니다. 기존의 ***filter.rc*** 에서 start Filtering 하위 부분을 아래로 교체를 하십시오.

X-BySpam-Filter 헤더는 1.0.0 부터 기본 지원이 됩니다.

```inc
################### 
# start Filtering # 
################### 

:0: 
  * < 5500000 
  * ? test -n "${FilterValue}" 
  { 
    :0 ic 
      * ? test ! -f "/var/spool/mail/spam" 
      | chown spam /var/spool/mail/spam; 

    # spam filtering part header 추가 
    :0 fhw 
    | formail -A "X-BySpam-Filter: ${FilterValue}" 

    :0 fbw 
    /var/spool/mail/spam 
  }
```