
---

**Index**

* [카테고리 등록](#카테고리-등록)
* [카테고리 조회](#카테고리-조회)
* [카테고리 단위 제품 조회](#카테고리-단위-제품-조회)
* [카테고리 갱신](#카테고리-갱신)
* [카테고리 제거](#카테고리-제거)

---

## **카테고리 등록**
----
  카테고리를 등록하는 API입니다.

* **URL**

  /category/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>name</dt>
  <dd>string</dd>
  <dd>카테고리명</dd>
  </dl>

* **Success Response:**

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"category": {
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
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CategoryModel">CategoryModel</a></dd>
	<dd>요청이 성공한 경우 생성된 카테고리 정보</dd>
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
	"name": "Product1"
  }
  ```

* **Notes:**

   none

<br/>

## **카테고리 조회**
----
  카테고리 리스트를 조회하는 API입니다.

* **URL**

  /category/categories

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
		"categories": [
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
	<dt>categories</dt>
	<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CategoryModel">CategoryModel</a>&gt;</dd>
	<dd>카테고리 리스트</dd>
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
  GET /category/categories
  ```

* **Notes:**

   None

<br/>

## **카테고리 단위 제품 조회**
----
  카테고리 별 제품 리스트를 조회하는 API입니다.

* **URL**

  /category/{categoryId}/products

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**<br/>
	<dl>
	<dt>categoryId</dt>
	<dd>string</dd>
	<dd>카테고리의 "_id" 필드</dd>
	<dt>q</dt>
	<dd>string</dd>
	<dd>반환받을 제품 필드(,로 구분), `name`와 `price`는 기본값</dd>
	<dd>["amount", "ingredient", "contents", "date_reg", "cnt_like", "avg_rate", "images"]
	</dl>

* **Data Params**

   none

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"category": {
			"_id": "...",
			"products": [
				...
			]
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
	<dt>category</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CategoryModel">CategoryModel</a></dd>
	<dd>조회된 카테고리</dd>
	<dd>
	<dl>
	<dt>_id</dt>
	<dd>string</dd>
	<dd>카테고리 식별자</dd>
	<dt>products</dt>
	<dd>Array&lt;<a href= "https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a>&gt;</dd>
	<dd>해당 카테고리에 속한 제품</dd>
	</dl>
	</dd>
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
  GET /category/59930dcbd5b72c3903bd405d/products?q=amount,cnt_like
  ```

* **Notes:**

   None

<br/>

## **카테고리 갱신**
----
  카테고리를 갱신하는 API입니다.

* **URL**

  /category/{categoryId}/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>categoryId</dt>
	<dd>string</dd>
	<dd>카테고리의 "_id" 필드</dd>
	</dl>

* **Data Params**

   **Body**
   </dl>
   <dt>name</dt>
   <dd>string</dd>
   <dd>업데이트할 카테고리명</dd>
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
	"name": "ChangedProduct1"
  }
  ```

* **Notes:**

   None

<br/>

## **카테고리 제거**
----
  카테고리를 제거하는 API입니다.

* **URL**

  /category/{categoryId}/delete

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**<br/>
    <dl>
	<dt>categoryId</dt>
	<dd>string</dd>
	<dd>카테고리의 "_id" 필드</dd>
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
  DELETE /product/599a5eb80abb413e0a7abff4/delete
  ```

* **Notes:**

   none

<br/>