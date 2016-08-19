ServiceObject는 Service를 호출하기 위한 중요한 수단으로 원하는 Service(특정 Method)를 찾고 Service에 해당하는 Parameter를 지정할 수 있다.
Listener로 들어온 데이터는 messageTransform을 통해 ServiceObject로 Wrapping되어야 하며 ServiceObject를 생성할 때는 Service Path를 입력해야 합니다.

```java
ServiceObject serviceObject = new ServiceObject(String _path);
```

또한 Listener의 messageTransform에서는 생성된 ServiceObject에 `public void setRequest(Object _request)`
를 사용하여 들어온 데이터를 세팅해 줘야합니다. 이렇게 생성된 ServiceObject는 Service의 Inbound를 통과하게 됩니다.

Service에 해당하는 Method를 호출할 때는 ServiceObject의 `final public Object[] getServiceParameter()`의 리턴값을 사용하여 Method의 Parameter로 사용하게 되는데 이 값은 사용자에 의해 Inbound에서 ServiceObject의 public `void setServiceParameter(Object[] _parameter)`를 통해서 지정할 수 있습니다.
Parameter 사용의 우선순위는 아래와 같습니다.

1. 사용자가 지정한 ServiceParameter가 있다면 ServiceParameter사용
2. 요청데이터와 서비스 등록 시 사용한 ServiceVariables가 있다면 Request + ServiceVariables
3. 요청 데이터만 있다면 요청 데이터만 사용
4. ServiceVariables만 있다면 ServiceVariables만 사용
