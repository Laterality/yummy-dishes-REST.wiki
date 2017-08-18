`CategoryModel`에 대해 설명하는 문서입니다.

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
<dd>카테고리명</dd>

<dt>products</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a>&gt;</dd>
<dd>해당 카테고리에 속한 제품 배열</dd>

</dl>

<br/>

## Example

```
{
	"_id": "59930dcbd5b72c3903bd405d",
	"name": "짭짤",
	"product": [
		{
			name: "product1",
			price: 2000,
			...
		},
		...
	]
}
```