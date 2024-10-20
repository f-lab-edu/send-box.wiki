엔드포인트 URL | 메서드 | 설명
-- | -- | --
/login | POST | 로그인
/buyers | POST | 구매자 회원가입
/buyers/{buyerId} | GET | 구매자 정보 조회
/sellers | POST | 판매자 회원가입
/sellers/{sellers} | GET | 판매자 정보 조회
/products | POST | 물품 등록
/products/{productId} | GET | 물품 정보 조회
/products/{productId} | PUT | 물품 재고 업데이트
/orders | POST | 물품 주문 생성
/orders/{orderId} | GET | 주문 상세 정보 조회
/orders | DELETE | 주문 취소
/reviews | POST | 텍스트 리뷰 작성
/popular-products | GET | 인기 물품 목록 제공
/buyers/{userId}/recent-products | GET | 최근 본 물품 목록 제공
/sellers/{sellerId}/coupons | POST | 판매자가 쿠폰을 등록한다.
/buyers/{buyerId}/coupons | POST | 등록한 쿠폰을 발행한다.