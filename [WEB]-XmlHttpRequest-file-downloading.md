# 파일을 Ajax로 다운로드 받는 방법을 알아보자.

<br>

## 기존 방식

- 다운로드 URL을 링크로 만들어 접근
- Anchor 태그 사용
- window.location.href에 URL 할당

<br>

### 문제점

- GET 방식만 가능
- Spring의 @RequestBody를 사용할 수 없음. 
 => 스펙 상 body에 데이터를 싣어 보내는 것은 가능하지만, 활용할 수는 없다고 되어 있다.
- 정확한 로딩바 적용 불가능(브라우저 자체 진행률만 확인...)
- GET이기 때문에 특정 브라우저에서 요청 길이 제한이 있을 수 있음
 => 표준 스펙에서는 GET에서도 요청에 제한이 없지만, IE에서는 제한이 있다고 한다.

<br>

## Form Submit

- form 을 사용
- action, method, enctype 지정
- POST 사용 가능
- 데이터는 input 태그 생성하여 설정
- form submit spec(w3c) : https://www.w3.org/TR/html5/forms.html#form-submission-algorithm

<br>

## Data URI Scheme

- XmlHttpRequest, Blob : 
```
- data를 binray(Blob)으로 받을 수 있어야함
- XmlHttpRequest의 responseType을 'blob'으로 지정, IE 10이상
- javascript Blob(Binary Large Object) 사용 : IE 10 이상
```

- Data URI Scheme : IE 9 이상 지원 `data:[<MIME-type>][;charset=<encoding>][;base64],<data>`

```javascript
var anchor = document.createElement("a");
anchor.href = "data:text/plain;charset=utf-8,test";
anchor.target = "_blank";
anchor.download = "hello.txt";
anchor.click();
```

<br>

## File Saver JS (https://github.com/eligrey/FileSaver.js)

- blob URI Scheme을 이용한 라이브러리
- blob URLs : https://w3c.github.io/FileAPI/#url
- 개발자가 [BlobJS](https://github.com/eligrey/Blob.js)도 지원하여 IE 10 하위 브라우저 같은 Blob이 없는 브라우저도 사용가능 할 듯
- ex : 아래 코드를 통해 데이터를 파일로 생성
```javascript
saveAs(
    new Blob(["Hello world!"], {type:"text/plain"}),
    "helloworld.txt"
);
```
- window.URL.createObjectURL() : http://ohgyun.com/446, https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL
- Safari 이슈 : 사파리에서는 javascript로 파일을 바로 다운로드할 수 없어서 새탭을 열어서 다운로드하는 편법(?)으로 해결을 하려고 하는 것으로 보이는데.. 아직 안 된다. https://github.com/eligrey/FileSaver.js/issues/12

<br>

## 관련 사이트

- XmlHttpRequest : https://msdn.microsoft.com/ko-kr/library/hh673569(v=vs.85).aspx
- 자바스크립트에서의 BLOB 객체 : [https://firejune.com/1788/자바스크립트에서의+BLOB+객체](https://firejune.com/1788/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EC%97%90%EC%84%9C%EC%9D%98+BLOB+%EA%B0%9D%EC%B2%B4)
- IANA URI Scheme list : http://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml
- Data URI Scheme(RFC 2397) : https://tools.ietf.org/html/rfc2397
- Data URI Scheme Usage : http://cocosoft.kr/364
- Custom URI Scheme : http://nsinc.tistory.com/77
- Blob URL : https://taegon.kim/archives/5078