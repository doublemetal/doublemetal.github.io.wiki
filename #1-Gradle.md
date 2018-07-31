# 1 주차

.
## Gradle

Build tool (or System) => Compile / Library

사용해보셨나요?


.
## 강의 범위

- 주제 선정 : 초기에 설정할 때 외에는 손댈 일이 거의 없어서 만든 사람 외에 건드릴 수 있는 사람이 극히 적음. 변경이 적으니 사용법을 잊기도 해서 이번 기회에 잘 익혀보고자 함

- Gradle 개요 / 설치 / 빌드 직전까지

- 예제 소스 : https://github.com/gilbutITbook/006791

.
## 1 도입편

https://gradle.org

Gradlephant : https://twitter.com/gradlephant / 이상한 점(maven 의 시장 점유율 때문?)

Google trend : https://trends.google.com/trends/explore?cat=5&date=2018-06-28%202018-07-28&q=gradle,ant,maven

Enterprice : https://gradle.com, Build scan(빌드를 분석해서 보여줌, 웹링크생성, 괜찮은 건가..), Build cache (빌드속도향상)

Remote cache (일반 버전도 셋팅 가능, locale cache 는 3.5 버전부터 제공)

Reuse : ant (task, build script), maven repository 사용 가능

유연함 : 그루비, DSL, 빌드 순서 제어(의존관계 구성), Gradle wrapper(gradlew)

Multi projects : 서브 프로젝트 정의, 공통 기능 집약, 서브 프로젝트 간 의존관계 정의

.
### Build tools : 

1-4 빌드 툴의 진화와 그레이들의 위치 / 진화 과정

Make : C / Makefile

ant : 디렉토리 구조 표준 없음, 라이브러리 의존 관리 기능 없음(아이비로 해결)

```xml
코드 1-1 : https://github.com/gilbutITbook/006791/blob/master/chapter01/java-project/build.xml
```

maven

```xml
코드 1-2 https://github.com/gilbutITbook/006791/blob/master/chapter01/java-project/pom.xml
```

- Maven V.S Gradle : https://www.trustradius.com/compare-products/apache-maven-vs-gradle

- http://www.holaxprogramming.com/2017/07/04/devops-gradle-is-faster-than-maven/

gradle(ntree)


.
## 2 설치와 설정

- jDK6 이상 : 2007
- 그루비 내장
- GVM(the Groovy enVironment Manager) : http://gvmtool.net => Fadeout
- SDKMAN : https://sdkman.io/install `$curl -s "https://get.sdkman.io" | bash`
- http://leetschau.github.io/install-sdkman-on-windows-git-bash.html
- zip : https://sourceforge.net/projects/gnuwin32/files/zip/3.0/
- bzip2.dll : https://sourceforge.net/projects/gnuwin32/files/bzip2/1.0.5/
- Wrapper creation : `$gradle wrapper`


.
## 3 그레이들 시작

### 그루비 문법

- 작은따옴표(') : 자바의 문자열과 거의 같은 용도
- 큰따옴표(") : 문자열 내부에 $ 기호로 동적인 내용을 넣을 수 있음
- 같은 따옴표 3개 연속 사용 : 여러 줄 표기
- 메서드 괄호 생략 : 
```groovy
println //X 
println() //O
```
- def / closure
```groovy
task hello << {
  println 'Hello Gradle world!'
} // << == leftShift()
```

.
### 빌드 스크립트

- build.gradle
- `$gradle hello` => 현재 디렉토리에 있는 build.gradle 참조
- `$gradle tasks`
- `$gradle properties`
- `$gradle --info / --stacktrace / --debug <task>`
- `$gradle init --type java-library` => 교재와 다른 내용 있음
- `$gradle build / build / clean`
- `build/test-results` => JUnit4 가 출력하는 XML 형식의 테스트 리포트, 젠킨스 등과 연계 가능 =>  Test 실행 결과를 문서로 만들어 준다 `./build/reports`

.
### Gradle Daemon

- gradle daemon(JVM) : 미리 프로세스를 실행시켜 놓고 재사용
- `$gradle --daemon <task>`

.
### Gradle wrapper

- Gradle install : 1명만 하면 됨
- `$gradle wrapper`
- gradle/wrapper/* : 부트스트랩/설정파일
- gradlew/gradlew.bat
- .gitingnore!


.
## 4 자바 프로젝트 빌드

- `apply plugin: 'java'`
- gradle core: 전형적인 반복 작업을 자동화하기 위한 구조 / 자동화된 처리를 실행하기 위한 부품 => The Enterprice Automation Tool
- 이러한 단순한 아키텍처로 인해 어떤 프로그래밍 언어 든지 자동화(빌드)할 수 있다.
- 자바 플러그인 기본 소스셋 : main / test, 소스셋별로 전용 태스크 제공
- jcenter(https://brunch.co.kr/@nser789/1, bintray), mavenCentral

.
### 태스크

- compileJava, classes, clean, build
- 태스크명이 기억하기 어려울수록 사용 빈도가 낮으므로 크게 신경 쓰지 않아도 된다.
- 소스셋을 추가하면 소스셋 단위로 태스크가 자동으로 추가 => comPile<XXX>Java => compileQuerydslJava

.
- 규칙 및 속성 : 기본 설정 값이 있고, 필요한 경우 커스터마이징한다. 4.2.3 / 4.2.4
- 전역변수(?) : project.docsDir
- 지역변수(?) : project.main.java
- 코드 4-3 테스트
- Java 플로그인의 태스크 의존관계 : build 를 실행하면 여러가지 task 가 자동 실행된다
- 기본규칙에서 벗어난 프로젝트는 손이 많이 간다

.
### 환경 구성 및 의존관계
- 의존관계 그룹화 > configuration : compile, runtime, testCompile, archives, default, compileOnly(provided)
- 직접 추가할 수 있다 => querydsl, annotationProcessor

.
- 소스셋을 추가하고 몇 가지 설정을 추가하는 경우

```groovy
sourceSets {
  integrationTest {
    java.srcDir file('src/intTest/java')
  }
}

sourceSets {
  integrationTest {
    compileClasspath = sourceSets.main.output + configurations.testCompile
    runtimeClasspath = output + compileClasspath + configurations.testCompile
  }
}
```

- 환경구성도 소스셋을 추가하면 자동으로 추가 된다 : xxxCompile, xxxRuntime

.