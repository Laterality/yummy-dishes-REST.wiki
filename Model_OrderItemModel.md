`OrderItemModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>product</dt>
<dd>string | <a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a></dd>
<dd>제품의 "_id" 필드값 혹은 제품 객체</dd>

<dt>quantity</dt>
<dd>integer</dd>
<dd>제품의 수량</dd>

</dl>

<br/>

## Example

```
{
	"_id": "5993cce589d47e657b885ba3",
	"prodcut": {
		...
	},
	"quantity": 2
}
```