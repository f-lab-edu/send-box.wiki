엔드포인트 URL | 메서드 | 설명
-- | -- | --
/api/v1/buyers/new | POST | 구매자 회원가입
/api/v1/buyers?={id} | GET | 구매자 정보 조회
/api/v1/sellers/new | POST | 판매자 회원가입
/api/v1/sellers?id={id} | GET | 판매자 정보 조회
/api/v1/coupons/welcome | POST | 회원가입 시 환영 쿠폰 발행
/api/v1/products/new | POST | 물품 등록
/api/v1/products?id={id} | GET | 물품 재고 확인
/api/v1/products/{id} | PUT | 물품 재고 업데이트
/api/v1/products/history?id={id} | GET | 물품 변경 이력 조회
/api/v1/orders/new | POST | 물품 주문 생성
/api/v1/orders?id={id} | GET | 주문 상세 정보 조회
/api/v1/orders/cancel | POST | 주문 취소
/api/v1/reviews/new | POST | 텍스트 리뷰 작성
/api/v1/products/popular | GET | 인기 물품 목록 제공
/api/v1/products/recent?id={id} | GET | 최근 본 물품 목록 제공
/api/v1/coupons/new | POST | 판매자가 쿠폰을 등록한다.
/api/v1/coupons/issued/new | POST | 등록한 쿠폰을 발행한다.