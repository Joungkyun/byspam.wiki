SPAM을 Trash로 보내지 않고 mail client 에서 필터링 하기
===

이 방법을 사용하는 것을 권장 합니다.

기존의 ***filter.rc*** 에서 start Filtering 아래 부분을 다음으로 교체를 한 합니다.

```inc
################### 
# start Filtering # 
################### 

:0 
  * 
  { 
    :0: 
      * < 5500000 
      * ? test -n "${FilterValue}" 
      { 
        :0 fhw 
         | formail -A "X-BySpam-Filter: ${FilterValue}" 
      } 
   } 
```

***BySpam*** 1.0.0 부터는 spam mail 에 ***X-BySpam-Filter*** 라는 헤더를 추가하는데, 기존의 버전에서도 아래와 같이 수정을 한 후에, mail client 에서 ***X-BySpam-Filter*** 헤더를 체크해서 스팸 처리를 하면 됩니다.

***X-BySpam-Filter*** 의 값은, filtering 된 ***filter*** 이름를 의미합니다.