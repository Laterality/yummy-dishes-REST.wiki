`CommentModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>coupon_num</dt>
<dd>string</dd>
<dd>쿠폰 번호</dd>

<dt>date_reg</dt>
<dd>date</dd>
<dd>쿠폰 등록일자</dd>

<dt>date_expiration</dt>
<dd>date</dd>
<dd>쿠폰 만료일자</dd>

<dt>message</dt>
<dd>string</dd>
<dd>쿠폰 내용</dd>

<dt>available</dt>
<dd>boolean</dd>
<dd>쿠폰 사용 가능여부</dd>

<dt>owner</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_UserModel">UserModel</a></dd>

</dl>

<br/>

## Example

```
{
	"_id": "5993cce589d47e657b885ba3",
	"coupon_num": "1234-5678-9123",
	"date_reg": "2017-08-15T15:05:47.469Z",
	"date_expiration": "2017-08-15T15:05:47.469Z",
	"message": "D/C 20% for time sale menu",
	"available": true
}
```
