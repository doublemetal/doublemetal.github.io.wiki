https://docs.qore.org/qore-0.8.12.6/modules/OracleSqlUtil/html/

http://databaser.net/moniwiki/pds/OracleServer/Oracle_Hard_Parsing.pdf

http://www.exemwiki.com/?p=2927

http://ukja.tistory.com/185

http://betteratoracle.com/posts/20-how-do-i-bind-a-variable-in-list

http://stackoverflow.com/questions/21008853/how-to-use-array-as-bind-variable

http://www.akadia.com/services/ora_bind_variables.html

http://blog.naver.com/pyungjae85/220433908232

<br>

@Oracle DBMS 사용 중

1. 검색조건이 굉장히 많다. => 다양한게 아니라 그저 양이 많다.
2. IN => 1000개 제한
3. IN OR => 제한은 없지만, literal query의 특성상 hard parsing이 일어나게 되어 굉장히 느리다.

 - SELECT COUNT(*) FROM SEARCH_TABLE WHERE ID IN ('?', ...) OR IN ...
 - 몇 분은 기본이고, 18만개 row를 가진 테이블에서 5만개의 key를 IN에 넣고 돌리니 3시간정도 걸렸다.

4. Hard parsing을 회피해야 해결가능
5. Bind variable 을 사용하면 회피가능 => 바인딩한 변수를 개별 ID로 분리해야 하는 문제
6. Oracle sys.odcivarchar2list function 사용 => literal 

 - IN OR 절에 사용했을 때는 동일한 이슈 발생
 - IN에 UNION ALL로 테이블 병합하는 쿼리로 변경 => IN (table union all table)
 - odcivarchar2list function에 의해 hard parsing이 회피 되는 것인지는.. 더 검색해봐야 함