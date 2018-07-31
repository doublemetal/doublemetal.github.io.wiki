## 이슈

- 빌드 수행시간 : 평균 6분 -> 개발 생산성 하락
- QueryDsl : 정적 타입을 이용해서 SQL과 같은 쿼리를 생성할 수 있도록 해 주는 프레임워크

```java
// Using pre-compiled Q-Objects
public Contents getContents(int cntsNo, Board board) {
        return contentsRepository.findOne(QContents.contents.seq.eq(cntsNo)
                .and(QContents.contents.board.seq.eq(board.getSeq()));
}
```


.
## 개선 사항 및 효과

- version-up : gradle / querydsl / querydsl apt / query-dsl gradle plugin / spring-data-jpa(!)
- 병목지점 파악 : queryDsl -> lombok
- querydsl : Q-Object 생성 => 끝
- lombok : 보일러플레이트 코드 자동 생성 => `@Getter @Setter, @AllArgsConstructor`
- [javac annotation processor](https://docs.oracle.com/javase/7/docs/technotes/tools/solaris/javac.html)(JDK5~) : 컴파일 시에 스캐닝/프로세싱

```java
public class AnnoProc extends AbstractProcessor {
    public boolean process(Set<? extends TypeElement> elems, RoundEnvironment renv) {
        return true;
    }

    public SourceVersion getSupportedSourceVersion() {
        return SourceVersion.latest();
    }
}
```

- [Gradle caching & incremental compilation](https://blog.gradle.org/incremental-compiler-avoidance) : 3.4 ~, not annotation processor

```groovy
tasks.withType(JavaCompile) {
   options.incremental = true // one flag, and things will get MUCH faster
}
```

- jvm option : gradle.properties(org.gradle.jvmargs=-Xmx4096m), 6m -> 2m
- Gradle 4.7 ~ : [incremental compile for annotation prossesor gradle#1320](https://github.com/gradle/gradle/issues/1320), [lombok annotation processor gradle#5277, since lombok:1.6.22](https://github.com/gradle/gradle/issues/5277)
- Error : 4.7(x), 4.8~9(https://github.com/rzwitserloot/lombok/pull/1718)

.
## 하반기 개선

- gradle 빌드스크립트 정리, gradle / lombok 개선사항 적용 및 테스트