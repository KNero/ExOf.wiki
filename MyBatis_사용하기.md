exof 는 MyBatis 를 사용할 수 있는 기본 구조를 가지고 있으며 현재는 사용할 수 있는 기본 구조만 내장돼 있다.
사용하기 위해서는 우선 환경설정파일이 모여있는 env 폴더의 mybatis-config.xml 를 수정해 준다.
(자세한 설정은 [MyBatis Mapper 설정페이지](http://www.mybatis.org/mybatis-3/ko/configuration.html#)를 참고하면 된다.)

   1. DB 접속 정보 설정
```xml
<properties>
	<property name="driver" value="org.postgresql.Driver"/>
	<property name="url" value="jdbc:postgresql://localhost:5432/test"/>
	<property name="username" value="test"/>
	<property name="password" value="test123"/>
</properties>
```

   2. datasource 를 추가해 준다.
```xml
<environments default="master">
	<environment id="master">
		<transactionManager type="JDBC" />
		<dataSource type="POOLED">
			<property name="driver" value="${driver}" />
			<property name="url" value="${url}" />
			<property name="username" value="${username}" />
			<property name="password" value="${password}" />
			<property name="poolMaximumActiveConnections" value="10"/>
			<property name="poolMaximumIdleConnections" value="5"/>
			<property name="poolMaximumCheckoutTime" value="20000"/>
			<property name="poolPingEnabled" value="true"/>
			<property name="poolPingQuery" value="select 1"/>
			<property name="poolPingConnectionsNotUsedFor" value="10000"/>
			<property name="poolTimeToWait" value="15000"/>
		</dataSource>
	</environment>
</environments>
```
mybatis-config.xml 의 모든 설정은 ```<configuration></configuration>``` 사이에 추가해 주어야 한다.

   3. 이제 쿼리를 작성할 xml 파일을 생성해 주는데 위치는 상관없지만 나는 패키지안에 생성해 주었다.

![](https://github.com/KNero/ExOf/blob/master/images/mybatis/mybatis_mapper_file.png)

그리고 db-mapper.xml 에 쿼리를 작성해 준다. (자세한 설명은 [MyBatis 설명 페이지](http://www.mybatis.org/mybatis-3/ko/sqlmap-xml.html) 참고)
```xml
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="team.balam.test">
    <select id="test" resultType="int">
        select count(*) from test_table;
    </select>
</mapper>
```

   4. 이제 스크린샷에서의 DbMapper 클래스에 쿼리를 실행하는 코드를 작성하면 된다.
```java
public class DbMapper {
    public int testSelect() {
        try (SqlSession sqlSession = DbSessionFactory.getInstance().getDefaultSqlSession()) {
            return sqlSession.selectOne("team.balam.test.test");
        }
    }
}
```
`team.balam.test` 까지는 mapper 의 namespace  부분이고 `<select> 의 id` 를 마지막에 붙여서 실행한다.

   5. db-mapper.xml 을 mybatis-config.xml 에 추가해 준다.
```xml
<mappers>
	<mapper resource="team/balam/mapper/db-mapper.xml"/>
</mappers>
```
추가할 때 class path 안에 파일이 있느냐 파일 경로로 접근할 것이냐에 따라 작성 방법이 다른데 자세한 내용은 [이 부분](http://www.mybatis.org/mybatis-3/ko/configuration.html#mappers)을 참고하면 된다.

   
   거의 모든 방법은 링크돼 있는 mybatis 페이지를 참고하면 되며 exof 가 제공하는 `DbSessionFactory.getInstance()` 에 조금 더 알아볼 것이다.
`mybatis-config.xml` 은 기본적으로 DbSessionFactory에 defaultSqlSessionFactory 로 등록되며 `getDefaultSqlSessionFactory ` method 를 통해서 가져올 수 있다.
```java
DbSessionFactory.getInstance().getDefaultSqlSessionFactory()
```
그리고 위에서 작성한 datasource 설정 중 `<environments default="master">` 의 `default` 에 설정된 datasource 는 `getDefaultSqlSession` 를 통해서 `org.apache.ibatis.session.SqlSession` 을 가져올 수 있다.
```java
DbSessionFactory.getInstance().getDefaultSqlSession()
```

다른 datasource 는 (예 <environment id="slave">) 아래와 같은 방법으로 가져올 수 있다.

```java
DbSessionFactory.getInstance().getSqlSession("slave");
DbSessionFactory.getInstance().getSqlSession("slave", false);
```