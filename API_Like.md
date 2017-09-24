
---

**Index**

* [선호 표시](#선호-표시)
* [선호 취소](#선호-취소)

---

## **선호 표시**
----
  선호하는 제품으로 등록합니다.

* **URL**

  /{userId}/like

* **Method:**

  `GET`
  
*  **URL Params**

   **REQUIRED:** <br/>
   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드값</dd>
   <dt>prod</dt>
   <dd>string</dd>
   <dd>선호 제품으로 등록할 제품의 "_id"필드값</dd>
   </dl>


* **Data Params**
  
   None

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

  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(user)"
	}
	```
	```
	{
		"result": "fail",
		"message": "not found(product)"
	}
	```
	```
	{
		"result": "fail",
		"message": "not found(user,product)"
	}
	```

  OR

  * **Code:** 409 CONFLICT <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "already liked"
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
  GET /user/59c733633c8b86337211914f/like?prod=59c733633c8b863372119146
  ```

* **Notes:**

   none

<br/>

## **선호 취소**
----
  선호 제품 목록에서 삭제합니다.

* **URL**

  /{userId}/unlike

* **Method:**

  `GET`
  
*  **URL Params**

   **REQUIRED:** <br/>
   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드값</dd>
   <dt>prod</dt>
   <dd>string</dd>
   <dd>삭제할 제품의 "_id"필드값</dd>
   </dl>


* **Data Params**
  
   None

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

  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(user)"
	}
	```
	```
	{
		"result": "fail",
		"message": "not found(product)"
	}
	```
	```
	{
		"result": "fail",
		"message": "not found(user,product)"
	}
	```

  OR

  * **Code:** 405 INVALID PARAMETER <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "already liked the product"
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
  GET /user/59c733633c8b86337211914f/unlike?prod=59c733633c8b863372119146
  ```

* **Notes:**

   none
