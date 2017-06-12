# 핵잼용 프로그램 개발기

## What?

- Secret

## Detail

### Action tracker
- https://github.com/chashnikov/intellij-action-tracker
- start -> User's action(like click, action) -> stop -> file creation

개선점
- tracking on/off 개선(옵션) : 기본값을 지정할 수 있게
- file creation 개선 : 현재 구현은 잘모르겠지만, 파일이 너무 커지지 않도록 혹은 네트웍으로 데이터를 주기적으로 모아서 보내도록 구현
- destination 지정(옵션) : path 혹은 url을 지정해서 로그를 전송하도록 개선

### Intellij plugin development

- intellij plugin은 코틀린으로 개발하는 것으로 보인다.
- 개발가이드는 오른쪽 -> http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started.html

우선 Action tracker를 로컬에서 돌려보자.
1. 프로젝트 생성 : git clone
2. SDK 설정 : intellij platform  plugin SDK를 추가하면 된다.
3. 버그 픽스 : 으으
4. 빌드