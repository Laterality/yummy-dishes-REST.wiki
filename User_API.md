**사용자 생성**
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
		result: "ok",
		user: UserModel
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
		result: "fail",
		message: "invalid parameters"
	}
	```

  OR

  * **Code:** 409 DUPLICATES <br/>
    **Content:** 
	```
	{
		result: "fail",
		message: "email or username duplicates"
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
	"username": "JohnSmith",
	"password": "p@ssW0rd",
	"login_type": "native",
	"phone_number": "01012345678",
	"age": 20,
	"device_id": "bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1..."
  }
  ```

* **Notes:**

  * `email`, `password`, `username` 등에 대해 API 호출 전에 반드시 유효성 검사가 이루어져야 합니다. 
  * 푸시알림과 개인정보 이용 동의는 생성시 기본값을 '동의함'으로 생성하므로, 필요한 경우 갱신 API를 호출해야 합니다.