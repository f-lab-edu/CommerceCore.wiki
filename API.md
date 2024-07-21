<br><br>

## 사용자 기능

회원가입 

`POST/singup`

<br>

로그인 

`POSt/login`

<br>

로그아웃 

`POST/logout`

<br>

## 주문 기능

상품 전체 조회

`GET/products`

<br>

상품 상세 조회

`GET/product/{productId}`

<br>

장바구니에 상품추가

`POST/cart`

<br>

장바구니 조회

`GET/cart`

<br>

장바구니 상품 개수 수정

`PATCH/cart/{cartItemId}`

<br>

장바구니 아이템 삭제

`DELETE/cart/{cartIdItem}`

<br>

주문 생성

`POST/order`

<br>

주문 상태 조회

`GET/order/{orderId}`

<br>

## 결제 기능

결제처리

`POST/payment`

<br>

결제 상태 조회

`GET/payment/{paymentId}`

<br>

## 재고 관리 기능

재고 등록

`POST/inventory`

<br>

재고 업데이트

`PATCH/inventory/{inventoryId}`

<br>

재고 조회

`GET/inventory`

