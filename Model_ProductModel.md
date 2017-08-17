`ProductModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>name</dt>
<dd>string</dd>
<dd>제품명</dd>

<dt>price</dt>
<dd>integer</dd>
<dd>제품 가격</dd>

<dt>amount</dt>
<dd>string</dd>
<dd>분량</dd>

<dt>ingredient</dt>
<dd>string</dd>
<dd>재료</dd>

<dt>contents</dt>
<dd>Array&lt;string&gt;</dd>
<dd>본문 내용</dd>

<dt>category</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CategoryModel">CategoryModel</a></dd>
<dd>제품 카테고리</dd>

<dt>date_reg</dt>
<dd>date</dd>
<dd>등록 날짜</dd>

<dt>cnt_like</dt>
<dd>integer</dd>
<dd>추천(좋아요) 개수</dd>

<dt>avg_rate</dt>
<dd>number</dd>
<dd>평균 평점</dd>

<dt>images</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ImageModel">ImageModel</a>&gt;</dd>
<dd>제품 이미지 배열</dd>

</dl>

<br/>

## Example

```
{
	"_id": "5993cce589d47e657b885ba3",
	"name": "Product1",
	"price": 3000,
	"amount": "2인분(600g)",
	"ingredient": "ing1, ing2, ing3, ...",
	"contents": [
		"lorem ipsum dolor sit amet",
		"consectetur adipisicing elit",
	],
	"category": {
		"text": "Cat1"
	},
	"date_reg": "2017-08-15T15:05:47.469Z",
	"cnt_like": 20,
	"avg_rate": 4.3,
	"images": [
		{
			path: "..."
		},
		...
	]
}
```