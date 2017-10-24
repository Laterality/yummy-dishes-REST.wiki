`UserModel`에 대해 설명하는 문서입니다.

* [정의](#정의)
* [예제](#example)

<br/>

## 정의

<dl>

<dt>_id</dt>
<dd>string</dd>
<dd>식별자</dd>

<dt>email</dt>
<dd>string</dd>
<dd>사용자 이메일</dd>

<dt>is_admin</dt>
<dd>boolean</dd>
<dd>관리자여부</dd>

<dt>username</dt>
<dd>string</dd>
<dd>유저네임</dd>

<dt>login_type</dt>
<dd>string</dd>
<dd>로그인 형태 ["native", "google"]</dd>

<dt>access_token</dt>
<dd>string</dd>
<dd>외부 플랫폼에 의한 로그인인 경우, 액세스 토큰</dd>

<dt>phone_number</dt>
<dd>string</dd>
<dd>휴대폰 번호 ('-' 없음, pattern: [0-9]+$ )<dd>

<dt>date_reg</dt>
<dd>date</dd>
<dd>등록 날짜</dd>

<dt>age</dt>
<dd>integer</dd>
<dd>연령대 (pattern: [1-6]0 )</dd>

<dt>device_id</dt>
<dd>string</dd>
<dd>푸시알림을 위한 device id</dd>

<dt>accept_push</dt>
<dd>푸시알림</dd>
<dd>
<dl>
<dt>accepted</dt>
<dd>boolean</dd>
<dd>동의 여부</dd>
<dt>date_accepted</dt>
<dd>date</dd>
<dd>동의 일자</dd>
</dl>
</dd>

<dt>accept_privacy</dt>
<dd>개인정보 이용 동의</dd>
<dd>
<dl>
<dt>accepted</dt>
<dd>boolean</dd>
<dd>동의 여부</dd>
<dt>date_accepted</dt>
<dd>date</dd>
<dd>동의 일자</dd>
</dl>
</dd>

<dt>bucket</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a>&gt;</dd>
<dd>장바구니</dd>

<dt>tastes</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_TasteModel">TasteModel</a>&gt;</dd>
<dd>초기 설문 시 선택한 기호</dd>

<dt>likes</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductModel">ProductModel</a>&gt;</dd>
<dd>선호하는 제품 목록</dd>

<dt>classes_prefer</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_ProductClassModel">ProductClassModel</a>&gt;</dd>
<dd>선호하는 제품 분류 목록</dd>

<dt>comments</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CommentModel">CommentModel</a>&gt;</dd>
<dd>작성한 코멘트 목록</dd>

<dt>coupons</dt>
<dd>Array&lt;<a href="https://github.com/Laterality/yummy-dishes-REST/wiki/Model_CouponModel">CouponModel</a>&gt;</dd>
<dd>소유한 쿠폰 목록</dd>

<dt>cnt_reviewable</dt>
<dd>integer</dd>
<dd>작성 가능한 리뷰 개수</dd>

<dt>cnt_stamp</dt>
<dd>integer</dd>
<dd>보유중인 스탬프 개수</dd>

</dl>

<br/>

## Example

```
{
	"_id": "59930dcbd5b72c3903bd405d",
	"email": "foo@bar.com",
	"is_admin": false,
	"username": "JohnSmith",
	"login_type": "native",
	"access_token": "",
	"phone_number": "01012345678",
	"date_reg": "2017-08-15T06:41:41.448Z"
	"age": 20,
	"device_id": "bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1...",
	"accept_push": {
		"accepted": true,
		"date_accepted": "2017-08-15T06:41:41.448Z"
	},
	"accepted_privacy": {
		"accepted": true,
		"date_accepted": "2017-08-15T06:41:41.448Z"
	}
	"bucket": [
		{
			"product": {
				"name": "Product1",
				"price": 3000,
				...
			},
			"quantity": 2
		},
		{
			"product": {
				"name": "Product2",
				"price": 5000,
				...
			}
			"quantity": 1
		},
		...
	],
	"tastes": [
		{
			"text": "짭짤"
		},
		...
	],
	"likes": [
		{
			"name": "Product1",
			"price": 3000,
			...
		},
		{
			"name": "Product2",
			"price": 5000,
			...
		},
		...
	],
	"comments": [
		{
			"product": {
				"name": "Product1",
				...
			},
			"date_reg": "2017-08-15T06:41:41.448Z",
			"rate": 4,
			"tastes": [
				{
					"text": "짭짤",
				},
			],
			"content": {
				"text": "lorem ipsum dolor sit amet",
				"images": [
					{
						"path": "..."
					},
					...
				]
			}
		},
		...
	],
	"cnt_reviewable": 2,
	"cnt_stamp": 6
}
```