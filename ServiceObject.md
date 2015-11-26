ServiceObject는 Service를 호출하기 위한 중요한 수단으로 Listener을 통해서 들어온 데이터는 
Transform을 통해서 ServiceObject로 Wrapping되어야 하며 ServiceObject를 생성할 때는 Service Path를 입력해야 한다.

`ServiceObject serviceObject = new ServiceObject(String _path);`

또한 Listener의 Transform에서는 생성된 ServiceObject에 `public void setRequest(Object _request)`
를 통해 들어온 데이터를 세팅해 줘야한다. 이렇게 생성된 ServiceObject는 Service의 Inbound를 통과하게 됩니다.

Service에 해당하는 Method를 호출할 때는 ServiceObject의 `public Object[] getServiceParameter()`의 리턴값을 사용하게 되는데 이 값은 사용자에 의해서 Inbound에서 ServiceObject의 public `void setServiceParameter(Object[] _parameter)`를 통해서 지정할 수 있습니다.