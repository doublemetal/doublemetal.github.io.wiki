JPA에서 트랜잭션이 사용되는/사용가능한 방법은 어떤 것들이 있을까?
ntree2에서 사용하는 DB 접근 방법 : mybatis, JPA(hibernate) - queryDsl(@Query-native, JPQL, JPAQuery, QueryDslPredicateExecutor), Spring-data-jpa => Ehcache

이렇게 다양한 방법이 존재하기 때문에,
개발 시에 빠트리거나 잘못 작성하는 스타일이 있을 수 있음(?)

이번에는 트랜잭션과 관련된 혼란스러울 수 있는 내용을 정리


그래서 본론으로 다시 돌아와서, 트랜잭션과 관련된 것들은 아래와 같다.
abstract method (findAll, save...)
@Transactional (spring or java)
EntityManager
entityManager autoCommit();

