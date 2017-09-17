
---

**Index**

* [맛 등록](#맛-등록)
* [맛 조회](#맛-조회)
* [맛 전체 조회](#맛-전체-조회)
* [맛 갱신](#맛-갱신)
* [맛 제거](#맛-제거)

---

## **맛 등록**
----
  맛을 등록합니다.

* **URL**

  /taste/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>title</dt>
  <dd>string</dd>
  <dd>표시될 텍스트</dd>
  </dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"taste": {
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
	<dt>taste</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_TasteModel">TasteModel</a></dd>
	<dd>요청이 성공한 경우 생성된 맛 정보</dd>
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
  {
	"title": "Salty"
  }
  ```

* **Notes:**

   none

<br/>

## **맛 조회**
----
  맛을 조회하는 API입니다.

* **URL**

  /taste/{tasteId}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
	<dl>
	<dt>tasteId</dt>
	<dd>string</dd>
	<dd>맛의 "_id" 필드값</dd>
	</dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"taste": {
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
	<dt>taste</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_TasteModel">TasteModel</a></dd>
	<dd>조회된 맛</dd>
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
  GET /taste/599297a54a03b51a11aa3d27
  ```

* **Notes:**

   None

<br/>

## **맛 전체 조회**
----
  생성된 전체 맛을 조회합니다.

* **URL**

  /taste/tastes

* **Method:**

  `GET`
  
*  **URL Params**

   None

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"tastes": [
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
	<dt>tastes</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_TasteModel">TasteModel</a></dd>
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
  GET /taste/tastes
  ```

* **Notes:**

   None

<br/>

## **맛 갱신**
----
  생성된 맛을 갱신합니다.

* **URL**

  /taste/{tasteId}/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**<br/>
	<dl>
	<dt>tasteId</dt>
	<dd>string</dd>
	<dd>맛의 "_id" 필드</dd>
	</dl>

* **Data Params**

   **Body**
	</dl>
	<dt>title</dt>
	<dd>string</dd>
	<dd>수정될 텍스트</dd>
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
  {
	"title": "Changed Title"
  }
  ```

* **Notes:**

   None

<br/>

## **맛 제거**
----
  생성된 맛을 제거합니다.

* **URL**

  /taste/{tasteId}/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>tasteId</dt>
	<dd>string</dd>
	<dd>맛의 "_id" 필드</dd>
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
  DELETE /taste/599a5eb80abb413e0a7abff4/delete
  ```

* **Notes:**

   none

<br/>