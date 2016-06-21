 ExOf의 Container는 프레임워크와 완전히 독립적인 사용자 정의 기능을 추가하는 방법으로 Container interface(team.balam.exof.Container)를 구현하여 사용할 수 있다.
```java
public interface Container 
{
	String getName();
	
	void start() throws Exception;
	
	void stop() throws Exception;
}
```

프레임워크의 모든 설정 및 자원을 초기화 한 뒤 사용자 정의 Container의 start를 호출하므로 프레임워크의 자원을 활용하여 원하는 초기화를
구현할 수 있다.

구현된 Container는 framework.yaml에 등록 할 수 있으며 다수의 Container를 사용 가능하다.
```java
framework :
   container :
      - com.test.TestContainer1
      - com.test.TestContainer2
```