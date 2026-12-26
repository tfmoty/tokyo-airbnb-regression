# 데이터

분석에 쓴 `tokyo_airbnb.csv`(27,859행 × 64열, 약 22MB)는 저장소에 포함하지 않습니다.

- **원자료**: [Inside Airbnb](https://insideairbnb.com/get-the-data/), Tokyo, 2026년 9월 25일 수집 스냅샷 (CC BY 4.0)
- **제외 이유**: Inside Airbnb가 [커뮤니티 가이드라인](https://insideairbnb.com/data-policies/)에서 데이터 재게시 자제를 요청합니다.
- **주의**: 이 파일은 원자료 그대로가 아니라 수업에서 변수를 정리해 배포한 가공본입니다. 원자료를 내려받기만 해서는 같은 파일이 되지 않으며, 아래 파생 변수를 직접 만들어야 합니다.

파일이 있으면 이 폴더에 `tokyo_airbnb.csv`라는 이름으로 두고 노트북을 실행합니다.

## 분석에 쓴 주요 변수

| 구분 | 변수 | 설명 |
|---|---|---|
| 리뷰 | `reviews_ltm`, `number_of_reviews` | 최근 12개월 리뷰 수, 누적 리뷰 수 |
| 가격 | `price`, `log_price` | 1박 가격(엔), 자연로그 |
| 지역 | `neighbourhood` | 구·시 28개 |
| 거리 | `dist_center_km`, `dist_nearest_hub_km` | 도쿄역까지, 가장 가까운 관광 거점 7곳까지의 직선거리(km) |
| 숙소 | `room_type`, `accommodates`, `beds`, `bathrooms`, `shared_bath`, `minimum_nights` | 방 유형, 수용 인원, 침대·욕실 수, 공용 욕실, 최소 숙박일 |
| 편의시설 | `n_amenities`, `am_self_checkin` | 편의시설 수, 셀프 체크인 제공 여부 |
| 규제 | `license_type` | `minpaku`(연 180일 제한), `hotel_act`(여관업법), `special_zone`(특구 민박), `none`(기재 없음), `other` |
| 호스트 | `superhost`, `host_years`, `host_listings` | 슈퍼호스트, 경력(년), 운영 숙소 수 |
| 평점 | `rating`, `score_cleanliness` | 종합 평점, 청결 평점 (5점 만점) |
| 설명문 | `description`, `desc_sentiment`, `topic_*` | 영어 설명문, VADER 감성점수, 주제 언급 여부 |
