
---

**Index**

* [이미지 업로드](#이미지-업로드)

---

## **이미지 업로드**
----
  이미지를 업로드합니다.

* **URL**

  /image/upload

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>content</dt>
  <dd>File</dd>
  <dd>업로드할 이미지 파일</dd>
  </dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"image": {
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
	<dt>image</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ImageModel">ImageModel</a></dd>
	<dd>요청이 성공한 경우 업로드된 이미지 정보</dd>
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

   None

* **Notes:**

   * 요청 헤더의 Content-Type은 "application/form-data"입니다.

<br/>