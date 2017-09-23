
---

**Index**

* [주문 등록](#주문-등록)
* [주문 조회](#주문-조회)
* [사용자 별 주문 조회](#사용-별-주문-조회)
* [주문 갱신](#주문-갱신)
* [주문 제거](#주문-제거)

---

## **주문 등록**
----
  주문을 등록합니다.

* **URL**

  /order/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>date_to_receive</dt>
  <dd>date</dd>
  <dd>수령 희망 일자</dd>
  
  <dt>orderer</dt>
  <dd>string</dd>
  <dd>주문자의 "_id" 필드값</dd>

  <dt>phone_number</dt>
  <dd>string</dd>
  <dd>휴대폰 번호, 기본값은 주문자의 휴대폰 번호</dd>

  <dt>additional</dt>
  <dd>string</dd>
  <dd>요청사항</dd>

  </dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"order": {
			...
		}
	}
	```

	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	<dt>order</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_OrderModel">OrderModel</a></dd>
	<dd>요청이 성공한 경우 생성된 주문 정보</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
    **Content:** 
	```
	{
		"result": "fail",
		"message": "not found(user)"
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		"result": "error",
		"message": "server fault"
	}
	```

* **Sample Call:**

  ```
  {
	  "date_to_receive": "2017-09-23",
	  "orderer": "...",
	  "additional": "some additional content of order",
  }
  ```

* **Notes:**

   * 주문이 생성되면 사용자의 장바구니는 자동으로 비워집니다.

<br/>

## **주문 조회**
----
  단일 주문을 조회합니다.

* **URL**

  /order/{orderId}

* **Method:**

  `GET`
  
*  **URL Params**

   **REQUIRED:**

   <dl>
   <dt>orderId</dt>
   <dd>string</dd>
   <dd>조회할 주문의 "_id" 필드값</dd>
   <dt>q</dt>
   <dd>string</dd>
   <dd>조회할 필드명(,로 구분)</dd>
   <dd>["date_ordered", "date_to_receive", "date_received", "orderer", "products", "phone_number", "state", "additional", "price_total"]</dd>
   </dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"order": {
			...
		}
	}
	```

	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	<dt>order</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_OrderModel">OrderModel</a></dd>
	<dd>조회된 주문 정보</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(order)"
	}
	```

  OR

  * **Code:** 405 INVALID PARAMETER
    **Content:**
	```
	{
		"result": "fail",
		"message": "invalid parameter"
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		"result": "error",
		"message": "server fault"
	}
	```

* **Sample Call:**

  ```
  GET /order/59c616906e104f08a8e4a7df
  ```

* **Notes:**

   None

<br/>

## **사용자 별 주문 조회**
----
  특정 사용자의 주문 내역을 조회합니다.

* **URL**

  /user/{userId}/orders

* **Method:**

  `GET`
  
*  **URL Params**

   **REQUIRED:**

   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>조회할 사용자의 "_id" 필드값</dd>
   <dt>q</dt>
   <dd>string</dd>
   <dd>조회할 필드명(,로 구분)</dd>
   <dd>["date_ordered", "date_to_receive", "date_received", "orderer", "products", "phone_number", "state", "additional", "price_total"]</dd>
   </dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"orders": [{
				...
			},
			{
				...
			},
			...
		]
	}
	```

	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	<dt>orders</dt>
	<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_OrderModel">OrderModel</a>&gt;</dd>
	<dd>조회된 주문 정보</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(user)"
	}
	```

  OR

  * **Code:** 405 INVALID PARAMETER
    **Content:**
	```
	{
		"result": "fail",
		"message": "invalid parameter"
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		"result": "error",
		"message": "server fault"
	}
	```

* **Sample Call:**

  ```
  GET /user/59c616906e104f08a8e4a7df/orders
  ```

* **Notes:**

   None

<br/>

## **주문 갱신**
----
  주문을 갱신합니다.

* **URL**

  /{orderId}/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>orderId</dt>
	<dd>string</dd>
	<dd>카테고리의 "_id" 필드</dd>
	</dl>

* **Data Params**

   **Body**
   </dl>
   <dt>state</dt>
   <dd>string</dd>
   <dd>업데이트할 상태</dd>
   <dd>["pending", "processing", "receiving", "received", "rejected", "cancelled"]</dd>
   </dl>

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok"
	}
	```

	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(order)"
	}
	```

  OR

  * **Code:** 405 INVALID PARAMETERS
    **Content:**
	```
	{
		"result": "fail",
		"message": "invalid parameters"
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		"result": "error",
		"message": "server fault"
	}
	```

* **Sample Call:**

  ```
  {
	"state": "processing"
  }
  ```

* **Notes:**

   * 주문 상태는 다음과 같습니다 <br/>
     pending(대기중) -> processing(주문 처리중) -> receiving(제품 수령 대기중) -> received(제품 수령됨) <br/>
     \`-> rejected(주문 거부) <br/>
     \`-> cancelled(주문 취소)

<br/>

## **주문 제거**
----
  카테고리를 제거하는 API입니다.

* **URL**

  /{orderId}/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>orderId</dt>
	<dd>string</dd>
	<dd>주문의 "_id" 필드</dd>
	</dl>

* **Data Params**

  none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok"
	}
	```

	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found"
	}
	```

  OR

  * **Code:** 405 INVALID PARAMETERS
    **Content:**
	```
	{
		"result": "fail",
		"message": "invalid parameters"
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		"result": "error",
		"message": "server fault"
	}
	```

* **Sample Call:**

  ```
  DELETE /order/599a5eb80abb413e0a7abff4/delete
  ```

* **Notes:**

   none

<br/>