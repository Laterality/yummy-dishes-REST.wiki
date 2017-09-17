
---

**Index**

* [리뷰 등록](#리뷰-등록)
* [답글 등록](#답글-등록)
* [리뷰 조회](#리뷰-조회)
* [리뷰 갱신](#리뷰-갱신)
* [리뷰 제거](#리뷰-제거)

---

  ## **리뷰 등록**
----
  새 리뷰를 등록합니다.

* **URL**

  /comment/register

* **Method:**

  `POST`
  
*  **URL Params**

  None

* **Data Params**

<dl>

<dt>author</dt>
<dd>string</dd>
<dd>리뷰를 작성한 사용자의 "_id" 필드값</dd>

<dt>product</dt>
<dd>string</dd>
<dd>리뷰 대상 제품의 "_id" 필드값</dd>

<dt>rate</dt>
<dd>integer</dd>
<dd>평점(1~5)</dd>

<dt>tastes</dt>
<dd>Array&lt;string&gt;</dd>
<dd>사용자가 선택한 Tastes의 "_id" 배열</dd>

<dt>content</dt>
<dd>리뷰 내용</dd>
<dd>

<dl>
<dt>text</dt>
<dd>string</dd>
<dd>리뷰의 텍스트 내용</dd>

<dt>images</dt>
<dd>Array&lt;string&gt;</dd>
<dd>첨부 이미지의 "_id" 필드값 배열</dd>
</dl>

</dd>


</dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"comment": {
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
	<dt>product</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a></dd>
	<dd>요청이 성공한 경우 제품 정보</dd>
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
			"author": "...",
			"product": "...",
			"rate": 3,
			"tastes": [ ... ],
			"content": {
				"text": "comment text content",
				"images": [],
			}
  ```

* **Notes:**

<br/>


  ## **답글 등록**
----
  리뷰에 대한 답글을 등록합니다.

* **URL**

  /comment/{commentId}/reply

* **Method:**

  `POST`
  
*  **URL Params**

	<dl>
	<dt>commentId</dt>
	<dd>string</dd>
	<dd>답글을 등록할 리뷰의 "_id"필드값</dd>
	</dl>

* **Data Params**

	<dl>

	<dt>author</dt>
	<dd>string</dd>
	<dd>답글을 작성한 사용자의 "_id" 필드값</dd>

	<dt>content</dt>
	<dd>string</dd>
	<dd>답글 내용</dd>

	</dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"comment": {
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
	<dt>comment</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">CommenttModel</a></dd>
	<dd>요청이 성공한 경우 생성된 리뷰</dd>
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
	"author": "...",
	"content": "reply content",
	...
  }
  ```

* **Notes:**

<br/>


  ## **리뷰 조회**
----
  리뷰의 _id로 단일 리뷰를 조회합니다.

* **URL**

  /comment/{commentId}

* **Method:**

  `GET`
  
*  **URL Params**

	<dl>
	<dt>commentId</dt>
	<dd>string</dd>
	<dd>조회 할 리뷰의 "_id" 필드값</dd>

	<dt>q</dt>
	<dd>string</dd>
	<dd>반환받을 필드명</dd>
	<dd>["author", "product", "date_reg", "rate", "tastes", "content", "reply"]</dd>
	</dl>

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"comment": {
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
	<dt>comment</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CommentModel">CommentModel</a></dd>
	<dd>요청이 성공한 경우 조회된 리뷰</dd>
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
  GET /comment/59bd562d61c8fa3ce8ccf4eb?q=author,product,date_reg
  ```

* **Notes:**

<br/>

  ## **리뷰 갱신**
----
  기존 리뷰를 갱신합니다.

* **URL**

  /comment/{commentId}/update

* **Method:**

  `PUT`
  
*  **URL Params**

    **Required:**

	<dl>
	<dt>commentId</dt>
	<dd>string</dd>
	<dd>갱신할 리뷰의 "_id" 필드 값</dd>
	</dl>

* **Data Params**

	<dl>

	<dt>rate</dt>
	<dd>integer</dd>
	<dd>평점(1~5)</dd>

	<dt>content</dt>
	<dd>리뷰 내용</dd>
	<dd>
	<dl>

	<dt>text</dt>
	<dd>string</dd>
	<dd>리뷰 텍스트</dd>
	<dt>images</dt>
	<dd>Array&lt;string&gt;</dd>
	<dd>이미지의 "_id" 필드값 배열</dd>

	</dl>
	</dd>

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

  * **Code:** 404 NOT FOUND <br/>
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
  PUT /product/599297a54a03b51a11aa3d27/update
  {
	  rate: 5,
	  content: {
		  text: "changed content",
		  images: []
	  }
  }
  ```

* **Notes:**

<br/>

  ## **리뷰 제거**
----
  리뷰를 제거합니다.

* **URL**

  /comment/{commentId}/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**

	<dl>
	<dt>commentId</dt>
	<dd>string</dd>
	<dd>삭제할 리뷰의 "_id" 필드 값</dd>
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
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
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
  # _id필드값이 599297a54a03b51a11aa3d27인 리뷰를 삭제
  DELETE /product/599297a54a03b51a11aa3d27/delete
  ```

* **Notes:**
