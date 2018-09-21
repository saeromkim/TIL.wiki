- GET은 주소줄에 값이 ?뒤에 쌍으로 이어붙고 POST는 숨겨져서(body안에) 보내진다.  
- GET은 URL에 이어붙기 때문에 길이제한이 있어서 많은양의 데이터는 보내기 어렵고 POST는 많은 양의 보내기에도 적합하다.(역시 용량제한은 있지만)  
- GET은 불러오는 기능이고 POST는 수행하는 기능이다.
 - id로 게시글을 불러오거나 하는 것은 GET을 쓰고 게시글을 작성하는 것은 POST를 사용한다.
> - 즉 http://url/bbslist.html?id=5&pagenum=2 같이 하는 것이 GET방식이고 form을 이용해서 submit을 하는 형태가 POST이다.