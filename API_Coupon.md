
---

**Index**

* [쿠폰 등록](#쿠폰-등록)
* [쿠폰 조회](#쿠폰-조회)
* [쿠폰 사용](#쿠폰-사용)
* [쿠폰 제거](#쿠폰-제거)

---

## **쿠폰 등록**
----
  쿠폰을 등록하는 API입니다.

* **URL**

  /coupon/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

   **Body**

	<dl>
	<dt>message</dt>
	<dd>string</dd>
	<dd>쿠폰 설명</dd>
	
	<dt>owner</dt>
	<dd>string</dd>
	<dd>쿠폰 소유자의 "_id" 필드값</dd>
	</dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"coupon": {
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
	<dt>coupon</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CouponModel">CouponModel</a></dd>
	<dd>요청이 성공한 경우 생성된 쿠폰 정보</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 405 INVALID PARAMETERS <br/>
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
	"message": "15% D/C during the time sale",
	"owner": "..."
  }
  ```

* **Notes:**

   none

<br/>

## **쿠폰 조회**
----
  쿠폰 번호로 쿠폰을 조회합니다.

* **URL**

  /coupon/by-coupon-number

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**

	<dl>
	<dt>cn</dt>
	<dd>string</dd>
	<dd>쿠폰 번호</dd>
	</dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"coupon": {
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
	<dt>coupon</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CouponModel">CouponModel</a></dd>
	<dd>조회된 쿠폰</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found"
	}
	```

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
  GET /coupon/by-coupon-number?cn=1234-5678-9876
  ```

* **Notes:**

   None

<br/>

## **쿠폰 사용**
----
  쿠폰을 사용합니다.

* **URL**

  /coupon/consume

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**<br/>
	<dl>
	<dt>cn</dt>
	<dd>string</dd>
	<dd>쿠폰 번호</dd>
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
  GET /coupon/consume?cn=1234-5678-9876
  ```

* **Notes:**

   None

<br/>


## **쿠폰 제거**
----
  쿠폰을 제거합니다.

* **URL**

  /coupon/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**<br/>
	<dl>
	<dt>cn</dt>
	<dd>string</dd>
	<dd>쿠폰 번호</dd>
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
  DELETE /coupon/delete?cn=1234-5678-9876
  ```

* **Notes:**

   none

<br/>