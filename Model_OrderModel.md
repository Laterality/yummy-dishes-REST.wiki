`OrderModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>date_ordered</dt>
<dd>date</dd>
<dd>주문 일자</dd>

<dt>date_to_receive</dt>
<dd>date</dd>
<dd>수령 희망일자</dd>

<dt>date_received</dt>
<dd>date</dd>
<dd>수령일자</dd>

<dt>orderer</dt>
<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_UserModel">UserModel</a></dd>
<dd>주문자</dd>

<dt>products</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_OrderItemModel">OrderItemModel</a>&gt;</dd>
<dd>주문한 제품</dd>

<dt>state</dt>
<dd>string</dd>
<dd>주문 진행 상태</dd>
<dd>["pending", "processing", "receiving", "received", "rejected", "cancelled]</dd>

<dt>additional</dt>
<dd>string</dd>
<dd>주문 요청사항</dd>

<dt>price_total</dt>
<dd>integer</dd>
<dd>합계 금액</dd>

</dl>

<br/>

## Example

```
{
	"_id": "5993cce589d47e657b885ba3",
	"date_ordered": "2017-08-15T15:05:47.469Z",
	"date_to_receive": "2017-08-15T15:05:47.469Z",
	"orderer": {
		"username": "JohnSmith",
	},
	"products": [
		{
			"name": "Product2",
			...
		},
		...
	],
	"state": "pending",
	"additional": "Half, lot of radish",
	"price_total": 12000
}
```