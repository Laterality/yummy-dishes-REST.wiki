`CommentModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>author</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_UserModel">UserModel</a></dd>
<dd>작성자</dd>

<dt>product</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a></dd>
<dd>제품</dd>

<dt>date_reg</dt>
<dd>date</dd>
<dd>등록 일자</dd>

<dt>rate</dt>
<dd>integer</dd>
<dd>평점(1~5)</dd>

<dt>tastes</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_TasteModel">TasteModel</a>&gt;</dd>
<dd>입맛</dd>

<dt>content<dt>
<dd>코멘트 내용</dd>
<dd>
<dl>
<dt>text</dt>
<dd>string</dd>
<dd>텍스트 내용</dd>

<dt>images</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ImageModel">ImageModel</a>&gt;</dd>
<dd>이미지 배열</dd>
</dl>
</dd>

<dt>reply</dt>
<dd>답글</dd>
<dd>
<dl>
<dt>content</dt>
<dd>string</dd>
<dd>답글 내용</dd>
<dt>author</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_UserModel">UserModel</a></dd>
<dd>답글 작성자</dd>
</dl>

</dd>
</dl>

<br/>

## Example

```
{
	"_id": "5993cce589d47e657b885ba3",
	"author": {
		"username": "JohnSmith",
		...
	},
	"product": {
		name: "Product1",
		...
	},
	"date_reg": "2017-08-15T15:05:47.469Z",
	"rate": 4,
	"tastes": [
		{
			"text": "Salty"
		},
		...
	],
	"content": {
		"text": "lorem ipsum dolor sir amet",
		"images": [
			{
				path: "...",
			},
			...
		]
	},
	"reply": {
		"content": "reply content",
		"author": {
			"_id": "...",
			"username": "operating team",
			...
		}
	}
}
```