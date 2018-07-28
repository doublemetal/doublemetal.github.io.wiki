# 1 주차

## Gradle

Build tool (or System) => Compile / Library

.
## 오늘 강의 범위

.
## https://gradle.org

Gradlephant : https://twitter.com/gradlephant / 이상한 점(maven 의 시장 점유율 때문?)

Google trend : https://trends.google.com/trends/explore?cat=5&date=2018-06-28%202018-07-28&q=gradle,ant,maven

.
## 유료버전 : 

gradle.com 속도가 장점?

Remote cache 제공 (일반 버전도 셋팅 가능, locale cache 는 3.5 버전부터 제공)

.
## Maven V.S Gradle : 

https://www.trustradius.com/compare-products/apache-maven-vs-gradle

http://www.holaxprogramming.com/2017/07/04/devops-gradle-is-faster-than-maven/

.
## 정의, 장점, 단점, 비교

- ant task, build script, maven repository 사용 가능

- Build tool : .java -> .class ^^, dependency

- make -> ant(생긴 거만 간단히!) -> maven(소놀 거 가져오자) -> gradle(ntree)

- 1-4 빌드 툴의 진화와 그레이들의 위치 / 진화 과정

- Multi projects

.
## ntree

.
## 빌드툴의 맹점 : maven, gradle, 초기에 설정할 때 외에는 손댈 일이 거의 없다 => 만든 사람 외에 건드릴 수 있는 사람이 극히 적음, 자주 쓰지는 않으니 사용법을 잊기도.. => 이번 기회에 익혀보자 => 썩기 전에 냉장고에 보관...
Wrapper : gradlew, 편하다, 다른 툴의 wrapper 는 뭐가 있을까?




.
# 1 
설치/설정/시작 : 문법, 프로젝트 생성, 빌드, gradlew

.
# 2 설치와 설정

.
# 3 그레이들 시작

.
# 4 자바 프로젝트 빌드

기초 : 빌드기초, 아키텍처, 설정로드, 프로젝트구성, 태스크, 파일조작, 로그

- 소개 jcenter(https://brunch.co.kr/@nser789/1, bintray), mavenCentral
- 자바 플러그인? apply 'java'
- gradle core: 전형적인 반복 작업을 자동화하기 위한 구조 / 자동화된 처리를 실행하기 위한 부품 => The Enterprice Automation Tool
- 이러한 단순한 아키텍처로 인해 어떤 프로그래밍 언어 든지 자동화(빌드)할 수 있다.
- 98p 소스셋의 특징 이해한 다음 정리
- 자바 플러그인 기본 소스셋 : main / test

.