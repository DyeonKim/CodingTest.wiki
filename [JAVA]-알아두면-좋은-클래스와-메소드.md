코딩테스트를 볼 때 알아두면 좋은 클래스들 정리

1. Collection 클래스 상속 정리
![](https://blog.kakaocdn.net/dn/bJuyoz/btqPRBxPOcX/kCnx6olWOxKKMEgSfZ7Co0/img.png)

<br />

2. 문자열배열에 문자열이 포함되어 있는지 확인하는 메소드
<table>
  <tr>
    <th>java Version</th><th>Type</th><th>return</th><th>Expression</th><th>Explanation</th>
  </tr>
  <tr>
    <td>java 7 이하</td><td>String</td><td rowspan="3">boolean</td><td>Arrays.asList(배열).contains(특정값);</td><td></td>
  </tr>
  <tr>
    <td rowspan="2">java 8 이상</td><td>String</td><td>Arrays.stream(배열).anyMatch(특정값::equals);</td><td>equals 외에 String 의 다른 메소드도 사용이 가능하다.</td>
  </tr>
  <tr>
    <td>Integer</td><td>IntStream.of(배열).anyMatch(x -> x == 특정값);</td><td></td>
  </tr>
</table>