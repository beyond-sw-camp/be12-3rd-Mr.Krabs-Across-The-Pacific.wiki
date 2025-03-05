== Base Response 클래스 ==
* 이름: BaseResponse
{| style="text-align:center"
! 이름 !! 타입 !! 설명
|-
| isSuccess 
| Boolean
| 성공/실패 여부를 표시합니다.
|-
| code
| String
| 에러 코드를 표시합니다.
|-
| message
| String
| 에러 메세지를 표시합니다.
|-
| result
| T
| 결과 데이터를 담습니다. 제네릭 타입이므로 사용할 때 result가 어떤 타입인지 표시하세요
|-
|}

* public BaseResponse success(T result)
:* 성공 결과를 반환합니다.

== Error Response ==

=== 404 Error : 일반적인 없는 URL 접근 ===
<pre>
{
  "isSuccess" : false,
  "code" : "404",
  "message" : "없는 URL입니다"
  "result" : null
}
</pre>
=== 403 Error : 일반적인 권한 없는 페이지 접근 ===
<pre>
{
  "isSuccess" : false,
  "code" : "403",
  "message" : "접근 권한이 없습니다"
  "result" : null
}
</pre>
=== 유저 정보 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10101",
  "message" : "유저 정보를 불러올 수 없습니다"
  "result" : null
}
</pre>
=== 한 유저의 포트폴리오 리스트 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10201",
  "message" : "홍길동 유저의 예시 1 포트폴리오를 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>

=== 한 유저가 만든 모든 포트폴리오 리스트 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "20201",
  "message" : "홍길동 유저의 포트폴리오 목록을 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 신규 포트폴리오 리스트 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "20301",
  "message" : "신규 포트폴리오 목록을 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 이번 분기의 인기 포트폴리오 리스트 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "20302",
  "message" : "이번 분기 인기 포트폴리오 목록을 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 누적 좋아요 수에 따른 포트폴리오 리스트 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "20303",
  "message" : "누적 인기 포트폴리오 목록을 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 특정 주식 상세 정보 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "30101",
  "message" : "주식 정보를 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 주식 그래프 하나 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "30102",
  "message" : "주식 그래프를 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 주식 리스트 정보 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "30201",
  "message" : "주식 종목 리스트를 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 주식 그래프 리스트 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "30202",
  "message" : "주식 종목 별 주가 그래프를 불러오는 데에 실패했습니다."
}
</pre>
=== 답글 목록 불러오기 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "40201",
  "message" : "댓글 목록을 불러오는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 회원 가입 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10301",
  "message" : "회원 가입에 실패했습니다."
  "result" : null
}
</pre>
=== 유저 정보 변경 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10302",
  "message" : "유저 정보 변경에 실패했습니다."
  "result" : null
}
</pre>
=== 로그인 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10303",
  "message" : "로그인에 실패했습니다."
  "result" : null
}
</pre>

=== 팔로우 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10304",
  "message" : "사용자 팔로우에 실패했습니다."
  "result" : null
}
</pre>
=== 언팔로우 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10305",
  "message" : "사용자 언팔로우에 실패했습니다."
  "result" : null
}
</pre>
=== 관심 포트폴리오 북마크 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10306",
  "message" : "포트폴리오 북마크에 실패했습니다."
  "result" : null
}
</pre>

=== 관심 포트폴리오 북마크 해제 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10307",
  "message" : "포트폴리오 북마크 해제에 실패했습니다."
  "result" : null
}
</pre>
=== 관심 종목 등록 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10308",
  "message" : "관심 종목 등록에 실패했습니다."
  "result" : null
}
</pre>
=== 관심 종목 삭제 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10309",
  "message" : "관심 종목 삭제에 실패했습니다."
  "result" : null
}
</pre>
=== 포트폴리오 생성 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "10310",
  "message" : "포트폴리오를 생성하는 데에 실패했습니다."
  "result" : null
}
</pre>
=== 답글 등록 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "40101",
  "message" : "댓글 작성에 실패했습니다."
  "result" : null
}
</pre>
=== 답글 삭제 실패 ===
<pre>
{
  "isSuccess" : false,
  "code" : "40102",
  "message" : "댓글 삭제에 실패했습니다."
  "result" : null
}
</pre>
== Success Response ==
<pre>
{
  "isSuccess" : true,
  "result": ...
}
</pre>
result는 단일한 객체거나, 객체 리스트일 수 있다.
<!-- 아래 회원가입 성공 문단을 복붙하면 됩니다.-->
=== 회원가입 성공 ===
<pre>
{
  "isSuccess" : true,
  "result": "성공"
}
</pre>