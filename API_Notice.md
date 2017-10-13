
---

**Index**

* [공지사항 등록](#공지사항-등록)
* [공지사항 조회](#공지사항-조회)
* [공지사항 리스트 조회](#공지사항-리스트-조회)
* [공지사항 갱신](#공지사항-갱신)
* [공지사항 제거](#공지사항-제거)

---

## **공지사항 등록**
----
  공지사항를 등록하는 API입니다.

* **URL**

  /notice/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>title</dt>
  <dd>string</dd>
  <dd>공지사항명</dd>
  <dt>category</dt>
  <dd>string</dd>
  <dd>공지사항 종류</dd>
  <dt>content</dt>
  <dd>string</dd>
  <dd>공지사항 내용</dd>
  <dt>author</dd>
  <dd>공지사항 작성자의 "_id" 필드값</dd>
  </dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"notice": {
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
	<dt>notice</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_NoticeModel">NoticeModel</a></dd>
	<dd>요청이 성공한 경우 생성된 공지사항 정보</dd>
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
	"title": "notice title1",
	"category": "공지",
	"content": "some notice content",
	"author": "..."
  }
  ```

* **Notes:**

   * 공지사항 작성은 관리자 권한(is_admin == true)을 가진 사용자만 가능합니다.

<br/>

## **공지사항 조회**
----
  단일 공지사항을 조회하는 API입니다.

* **URL**

  /notice/{noticeId}

* **Method:**

  `GET`
  
*  **URL Params**

   <dl>
   <dt>noticeId</dt>
   <dd>string</dd>
   <dd>조회할 공지사항의 "_id" 필드값</dd>
   </dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"notice": {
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
	<dt>categories</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_NoticeModel">NoticeModel</a></dd>
	<dd>조회된 공지사항</dd>
	</dl>
 
* **Error Response:**
  * **Code:** 404 NOT FOUND <br/>
    **Content:**
	```
	{
		"result": "fail",
		"message": "not found(notice)"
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
  GET /notice/...
  ```

* **Notes:**

   None

<br/>

## **공지사항 리스트 조회**
----
  날짜 범위로 공지사항 리스트를 조회하는 API입니다.

* **URL**

  /notice/notices

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**<br/>
	<dl>
	<dt>from</dt>
	<dd>Date</dd>
	<dd>조회 범위 시작 날짜</dd>
	<dt>to</dt>
	<dd>Date</dd>
	<dd>조회 범위 끝 날짜</dd>
	</dl>

   **Optional:**<br/>
	<dl>
	<dt>from</dt>
	<dd>string</dd>
	<dd>조회 범위 시작 날짜(기본값: 오늘)</dd>
	<dt>to</dt>
	<dd>string</dd>
	<dd>조회 범위 끝 날짜(기본값: 오늘)</dd>
	</dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"notices": [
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
	<dt>notices</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_NoticeModel">NoticesModel</a></dd>
	<dd>조회된 공지사항 배열</dd>
	</dl>
 
* **Error Response:**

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
  GET /notice/notices?from=2017-09-18&to=2017-09-21
  ```

* **Notes:**

   * 날짜 형식은 "yyyy-mm-dd"입니다.

<br/>

## **공지사항 갱신**
----
  공지사항를 갱신하는 API입니다.

* **URL**

  /notice/{noticeId}/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>noticeId</dt>
	<dd>string</dd>
	<dd>공지사항의 "_id" 필드</dd>
	</dl>

* **Data Params**

   **Body**
   </dl>
   <dt>title</dt>
   <dd>string</dd>
   <dd>업데이트할 공지사항 제목</dd>
   <dt>category</dt>
   <dd>string</dd>
   <dd>업데이트할 공지사항 유형</dd>
   <dt>content</dt>
   <dd>string</dd>
   <dd>업데이트할 공지사항 내용</dd>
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
	"title": "Changed notice title"
  }
  ```

* **Notes:**

   None

<br/>

## **공지사항 제거**
----
  공지사항를 제거하는 API입니다.

* **URL**

  /notice/{noticeId}/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>noticeId</dt>
	<dd>string</dd>
	<dd>공지사항의 "_id" 필드</dd>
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
  DELETE /notice/599a5eb80abb413e0a7abff4/delete
  ```

* **Notes:**

   none

<br/>