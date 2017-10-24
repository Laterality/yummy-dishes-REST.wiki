---

**Index**

* [제품 분류 등록](#제품-분류-등록)
* [제품 분류 전체 조회](#제품-분류-전체-조회)
* [제품 분류 제거](#제품-분류-제거)

---

## **제품 분류 등록**
----
  제품 분류를 등록합니다.

* **URL**

  /class/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>name</dt>
  <dd>string</dd>
  <dd>분류명</dd>
  </dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"class": {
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
	<dt>class</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductClassModel">ProductClassModel</a></dd>
	<dd>요청이 성공한 경우 생성된 제품 분류 정보</dd>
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
	"name": "class1"
  }
  ```

* **Notes:**

   none

<br/>

## **제품 분류 전체 조회**
----
  전체 제품 분류를 조회합니다.

* **URL**

  /class/classes

* **Method:**

  `GET`
  
*  **URL Params**

   none

* **Data Params**
  
   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"class": {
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
	<dt>classes</dt>
	<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductClassModel">ProductClassModel</a>&gt;</dd>
	<dd>요청이 성공한 경우 조회된 제품 분류 리스트</dd>
	</dl>
 
* **Error Response:**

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
    
  ```

* **Notes:**

   none

<br/>

## **제품 분류 제거**
----
  제품 분류를 제거합니다.

* **URL**

  /class/{classId}/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **REQUIRED:**
   <dl>
   <dt>classId</dt>
   <dd>string</dd>
   <dd>제거할 제품 분류의 "_id" 필드값</dd>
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

  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(productclass)"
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
    
  ```

* **Notes:**

   none

<br/>
