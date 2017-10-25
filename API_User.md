
---

**Index**

* [사용자 생성](#사용자-생성)
* [사용자 로그인](#사용자-로그인)
* [사용자 조회](#사용자-조회)
* [사용자 갱신](#사용자-갱신)
* [사용자 제거](#사용자-제거)
* [중복 확인](#중복-확인)
* [리뷰 조회](#리뷰-조회)
* [쿠폰 조회](#쿠폰-조회)
* [장바구니 추가](#장바구니-추가)
* [수량 변경](#수량-변경)
* [장바구니의 제품 제거](#장바구니의-제품-제거)

---

## **사용자 생성**
----
  사용자를 생성하는 API입니다.

* **URL**

  /user/register

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>email</dt>
  <dd>string</dd>
  <dd>사용자 이메일 (<strong>유효성 검사 필요</strong>)</dd>
  <dt>password</dt>
  <dd>string</dd>
  <dd>암호화되지 않은(raw) 사용자 패스워드 (<strong>유효성 검사 필요</strong>)</dd>
  <dt>username</dt>
  <dd>string</dd>
  <dd>사용자 유저네임(<strong>유효성 검사 필요</strong>)</dd>
  <dt>login_type</dt>
  <dd>string</dd>
  <dd>로그인 형태 ["native", "google"]</dd>
  <dt>access_token</dt>
  <dd>string<dd>
  <dd>외부 플랫폼에 의한 가입인 경우, 액세스 토큰</dd>
  <dt>phone_number</dt>
  <dd>string</dd>
  <dd>사용자 휴대폰 번호 (하이픈('-') 제외, <strong>유효성 검사 필요</strong>)
  <dt>age</dt>
  <dd>integer</dd>
  <dd>사용자 연령대</dd>
  <dt>device_id</dt>
  <dd>string</dd>
  <dd>푸시알림을 위한 device registration id</dd>
  </dl>

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** 
	```
	{ 
		"result": "ok",
		"user": UserModel
	}
	```

	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	<dt>user</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/UserModel">UserModel</a></dd>
	<dd>요청이 성공한 경우 생성된 사용자에 대한 정보</dd>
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

  * **Code:** 409 DUPLICATES <br/>
    **Content:** 
	```
	{
		"result": "fail",
		"message": "email or username duplicates"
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
	"email": "foo@bar.com",
	"username": "JohnSmith",
	"password": "p@ssW0rd",
	"login_type": "native",
	"phone_number": "01012345678",
	"age": 20,
	"device_id": "bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1..."
  }
  ```

* **Notes:**

  * 구글 등 타 플랫폼 계정을 이용하는 경우 본 API 호출 전에 login API를 먼저 호출해서 게정 생성 가능 여부를 확인해야 합니다.
  * `email`, `password`, `username` 등에 대해 API 호출 전에 반드시 유효성 검사가 이루어져야 합니다. 
  * 푸시알림과 개인정보 이용 동의는 생성시 기본값을 '동의함'으로 생성하므로, 필요한 경우 갱신 API를 호출해야 합니다.

<br/>

## **사용자 로그인**
----
  사용자 로그인 API입니다.

* **URL**

  /user/login

* **Method:**

  `POST`
  
*  **URL Params**

   none

* **Data Params**

  **Body**

  <dl>
  <dt>email</dt>
  <dd>string</dd>
  <dd>사용자 이메일 (<strong>유효성 검사 필요</strong>)</dd>
  <dt>password</dt>
  <dd>string</dd>
  <dd>암호화되지 않은(raw) 사용자 패스워드 (<strong>유효성 검사 필요</strong>)</dd>
  <dt>login_type</dt>
  <dd>string</dd>
  <dd>로그인 형태 ["native", "google"]</dd>
  </dl>

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:**
	```
	{
		"result": "ok",
		"message": "redirect to sign up"
	}
	```
	
	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지</dd>
	<dt>user</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/UserModel">UserModel</a></dd>
	<dd>로그인에 성공한 경우 사용자 정보</dd>
	</dl>

  OR

  * **Code:** 201 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"user": {
			...
		}
	}
	```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
    **Content:** 
	```
	{
		result: "fail",
		message: "email or password incorrect"
	}
	```

  OR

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
		result: "error",
		message: "server fault"
	}
	```

* **Sample Call:**

  ```
  {
	"email": "foo@bar.com",
	"password": "p@ssW0rd",
	"login_type": "native",
  }
  ```

* **Notes:**

  * 외부계정 회원의 경우 회원가입 전에 본 API를 호출해서 회원가입 여부를 확인해주세요.
  * `login_type`이 `native`가 아닌 경우 status code가 200이면 외부계정 사용자의 회원가입이 필요한 경우이므로 클라이언트에서 이를 처리해야 합니다.
  * `email`, `password` 등에 대해 API 호출 전에 반드시 유효성 검사가 이루어져야 합니다. 
  * 푸시알림과 개인정보 이용 동의는 생성시 기본값을 '동의함'으로 생성하므로, 필요한 경우 갱신 API를 호출해야 합니다.

<br/>

## **사용자 조회**
----
  사용자 정보 조회 API입니다.

* **URL**

  /user/{userId}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**

   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드 값</dd>
   </dl>

   **Optional:**

   <dl>
   <dt>q</dt>
   <dd>string</dd>
   <dd>요청하는 사용자 정보(,로 분리)</dd>
   <dd>["login_type", "phone_number", "date_reg", "age", "accept_push", "accept_privacy", "bucket", "tastes", "likes", "comments", "coupons", "cnt_reviewable", "cnt_stamp", "classes_prefer"]</dd>
   </dl>

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:**
	```
	{
		"result": "ok",
		"User": {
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
	<dt>user</dt>
	<dd><a href="https://github.com/Laterality/yummy-dishes-REST/wiki/UserModel">UserModel</a></dd>
	<dd>요청에 성공한 경우 사용자 정보</dd>
	</dl>
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br/>
    **Content:** 
	```
	{
		result: "fail",
		message: "not found"
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		result: "error",
		message: "server fault"
	}
	```

* **Sample Call:**

  ```
  Path: GET /user/599297a54a03b51a11aa3d27?q=likes,comments,coupons
  ```

* **Notes:**

  * 쿼리문자열은 대소문자 구분합니다. 소문자로만 입력해주세요.
  * 쿼리문자열에 공백 들어가지 않음에 유의하세요.

<br/>

## **사용자 갱신**
----
  사용자 정보 갱신 API입니다.

* **URL**

  /user/{userId}/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**

   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드 값</dd>
   </dl>

* **Data Params**

  <dl>
  <dt>email</dt>
  <dd>string</dd>
  <dd>새로운 이메일</dd>
  <dt>username</dt>
  <dd>string</dd>
  <dd>새로운 사용자명</dd>
  <dt>device_id</dt>
  <dd>string</dd>
  <dd>새로운 device registration id</dd>
  <dt>tastes</dt>
  <dd>Array&lt;string&gt;</dd>
  <dd>사용자 입맛</dd>
  <dt>cnt_stamp</dt>
  <dd>integer</dd>
  <dd>새로운 스탬프 개수</dd>
  </dl>

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:**
	```
	{
		"result": "ok",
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
		result: "fail",
		message: "user not found"
	}
	```

  OR

  * **Code:** 409 USERNAME DUPLICATES <br/>
    **Content:**
	```
	{
		result: "fail",
		message: "username duplicates",
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		result: "error",
		message: "server fault"
	}
	```

* **Sample Call:**

  ```
  Path: PUT /user/599297a54a03b51a11aa3d27

  {
	  "cnt_stamp": 2,
  }
  ```

* **Notes:**

  * Request Body의 각 값은 변경하는 값만 선택하여 입력하면 됩니다.

## **사용자 제거**
----
  사용자를 제거하는 API입니다.

* **URL**

  /user/{userId}/delete

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**

   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>제거할 사용자의 "_id" 필드값</dd>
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
		result: "fail",
		message: "not found",
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		result: "error",
		message: "server fault"
	}
	```

* **Sample Call:**

  ```
  Path: GET /user/is/duplicates?where=username&value=Lauren
  ```

* **Notes:**

  * 쿼리문자열 둘 다 필수사항입니다.


<br/>

## **중복 확인**
----
  이메일과 유저네임 중복여부를 확인하는 API입니다.

* **URL**

  /user/is/duplicates

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**

   <dl>
   <dt>where</dt>
   <dd>string</dd>
   <dd>중복여부를 확인할 필드명</dd>
   <dd>["email", "username"]</dd>
   <dt>value</dt>
   <dd>string</dd>
   <dd>대조할 값</dd>
   </dl>

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:**
	```
	{
		"result": "ok",
		"message": "duplicates"
	}
	```
	
	<dl>
	<dt>result</dt>
	<dd>string</dd>
	<dd>요청에 대한 처리 결과["ok", "fail", "error"]</dd>
	<dt>message</dt>
	<dd>string</dd>
	<dd>처리 결과에 대한 추가 메시지, 요청이 성공한 경우 중복 여부["duplicates", "not duplicates""]</dd>
	</dl>

* **Error Response:**

  * **Code:** 405 INVALID PARAMETERS <br/>
    **Content:**
	```
	{
		result: "fail",
		message: "invalid parameters",
	}
	```

  OR

  * **Code:** 500 SERVER FAULT <br/>
    **Content:**
	```
	{
		result: "error",
		message: "server fault"
	}
	```

* **Sample Call:**

  ```
  Path: GET /user/is/duplicates?where=username&value=Lauren
  ```

* **Notes:**

  * 쿼리문자열 둘 다 필수사항입니다.

<br/>

  ## **리뷰 조회**
----
  사용자가 작성한 리뷰 리스트를 반환합니다.

* **URL**

  /user/{userId}/comments

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
	<dl>
	<dt>userId</dt>
	<dd>사용자의 "_id" 필드값</dd>
	</dl>

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"comments": [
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
	<dt>comments</dt>
	<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CommentModel">CommentModel</a>&gt;</dd>
	<dd>요청이 성공한 경우 작성한 리뷰 목록</dd>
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
  GET /user/599297a54a03b51a11aa3d27/comments
  ```

* **Notes:**

   None

<br/>

  ## **쿠폰 조회**
----
  사용자가 보유한 쿠폰 중, 사용 가능한 쿠폰 리스트를 반환합니다.

* **URL**

  /user/{userId}/coupons

* **Method:**

  `GEt`
  
*  **URL Params**

   **Required:**
	<dl>
	<dt>userId</dt>
	<dd>string</dd>
	<dd>사용자의 "_id" 필드 값</dd>
	</dl>

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br/>
    **Content:** 
	```
	{ 
		"result": "ok",
		"coupons": [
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
	<dt>coupons</dt>
	<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CouponModel">CouponModel</a>&gt;</dd>
	<dd>요청이 성공한 경우 쿠폰 리스트</dd>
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
  GET /user/599297a54a03b51a11aa3d27/coupons
  ```

* **Notes:**

   None

<br/>

## **장바구니 추가**
----
  사용자의 장바구니에 제품을 추가합니다.

* **URL**

  /user/{userId}/add-bucket

* **Method:**

  `POST`
  
*  **URL Params**

   **REQUIRED:**
   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드값</dd>
   </dl>

* **Data Params**

  **Body**

  <dl>
  <dt>product</dt>
  <dd>string</dd>
  <dd>추가할 제품의 "_id" 필드값</dd>
  <dt>quantity</dt>
  <dd>integer</dd>
  <dd>제품의 수량</dd>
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
		"message": "not found(user)"
	}
	```
	```
	{
		"result": "fail",
		"message": "not found(product)"
	}
	```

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
	"productId": "...",
	"quantity": 1,
  }
  ```

* **Notes:**

   none

<br/>

## **수량 변경**
----
  장바구니에 추가된 제품의 수량을 변경합니다.

* **URL**

  /user/{userId}/update-bucket

* **Method:**

  `PUT`
  
*  **URL Params**

   **REQUIRED:**
   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드값</dd>
   </dl>

* **Data Params**

  **Body**

  <dl>
  <dt>product</dt>
  <dd>string</dd>
  <dd>변경할 제품의 "_id" 필드값</dd>
  <dt>quantity</dt>
  <dd>integer</dd>
  <dd>변경될 수량</dd>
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
	"product": "...",
	"quantity": 3
  }
  ```

* **Notes:**

   * 장바구니에 product와 일치하는 제품이 없는 경우에는 200 응답을 반환하되, message에 "not updated: bucket has no matched product"가 전달됩니다.

<br/>

## **장바구니의 제품 제거**
----
  장바구니에 추가된 제품을 제거합니다.

* **URL**

  /user/{userId}/delete-from-bucket

* **Method:**

  `PUT`
  
*  **URL Params**

   **REQUIRED:**
   <dl>
   <dt>userId</dt>
   <dd>string</dd>
   <dd>사용자의 "_id" 필드값</dd>
   </dl>

* **Data Params**

  **Body**

  <dl>
  <dt>product</dt>
  <dd>string</dd>
  <dd>제거할 제품의 "_id" 필드값</dd>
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
	"product": "..."
  }
  ```

* **Notes:**

   * 장바구니에 product와 일치하는 제품이 없는 경우에는 200 응답을 반환하되, message에 "not deleted: bucket has no matched product"가 전달됩니다.
