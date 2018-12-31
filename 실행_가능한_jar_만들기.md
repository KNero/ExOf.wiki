[release](https://github.com/KNero/ExOf/releases) 에서 install 을 다운 받아서 실행해도 되지만
새로운 dependency 가 추가된다면 매번 lib 밑에 jar 를 추가하는 게 번거로울 수 있다.
이럴 경우에는 실행가능한 jar 를 만들면 되는데 우선 build.gradle 에 jar 설정을 추가해 준다.
```
jar {
    from {
        (configurations.runtime).collect {
            it.isDirectory() ? it : zipTree(it)
        }
    }
    manifest {
        attributes("Main-Class": "team.balam.exof.App" )
    }
    exclude 'META-INF/*.RSA', 'META-INF/*.SF','META-INF/*.DSA'
}
```
그러면 `build/libs/xxxx.jar` 로 생성이 되는데 이 jar 를 바로 실행하면 된다.(안에 모든 dependency 가 포함돼 있다.)
```
java -jar xxx.jar
```