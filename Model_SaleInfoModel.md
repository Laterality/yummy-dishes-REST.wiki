`SaleInfoModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>date_sale</dt>
<dd>date</dd>
<dd>판매 일자</dd>

<dt>prods_today</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a>&gt;</dd>
<dd>판매되는 제품</dd>

<dt>timesale</dt>
<dd>타임세일 정보</dd>
<dd>
<dl>
<dt>started</dt>
<dd>boolean</dd>
<dd>타임세일 시작 여부</dd>

<dt>date_started</dt>
<dd>Date</dd>
<dd>타임세일 시작 날짜</dd>

<dt>ratio</dt>
<dd>integer</dd>
<dd>세일 할인율</dd>

<dt>prods</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a>&gt;</dd>
</dl>

</dl>

<br/>

## Example

```
{
	"_id": "5993cce589d47e657b885ba3",
	"date_sale": "2017-08-15T15:05:47.469Z",
	"prods_today": [
		{
			name: "Product1",
			...
		},
		...
	],
	"timesale": {
		"started": false,
		"ratio": 20
	},
}
```