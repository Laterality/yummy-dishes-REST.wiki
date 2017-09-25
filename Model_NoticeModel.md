`NoticeModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>title</dt>
<dd>string</dd>
<dd>공지사항 제목</dd>

<dt>category</dt>
<dd>string</dd>
<dd>카테고리</dd>

<dt>date_reg</dt>
<dd>date</dd>
<dd>등록일자</dd>

<dt>content</dt>
<dd>string</dd>
<dd>공지사항 내용</dd>

<dt>author</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_NoticeModel">UserModel</a><dd>
<dd>작성자</dd>

</dl>

<br/>

## Example

```
{
	"_id": "59930dcbd5b72c3903bd405d",
	"title": "Notice Title",
	"caategory": "NOTICE",
	"date_reg": "...",
	"content": "notice content",
	"author": "..."
}
```