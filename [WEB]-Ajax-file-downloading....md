# 파일을 Ajax로 다운로드 받는 방법을 알아보자.

## 기존 방식

- 다운로드 URL을 링크로 만들어 접근
- Anchor 태그 사용
- window.location.href에 URL 할당

### 문제점

- GET 방식만 가능
- Spring의 @RequestBody를 사용할 수 없음. 
 => 스펙 상 body에 데이터를 싣어 보내는 것은 가능하지만, 활용할 수는 없다고 되어 있다.
- 정확한 로딩바 적용 불가능(브라우저 자체 진행률만 확인...)
- GET이기 때문에 특정 브라우저에서 요청 길이 제한이 있을 수 있음
 => 표준 스펙에서는 GET에서도 요청에 제한이 없지만, IE에서는 제한이 있다고 한다.

## Data URI Scheme

## File Saver JS