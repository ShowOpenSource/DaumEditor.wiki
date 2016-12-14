#Ant 사용법

## 빌드 

ant를 이용하여 빌드

### ant 폴더 구조

* build
src, web, docs에서 결과적으로 만들어진 산출물 디렉토리
* dist
build를 배포하기 위한 배포 디렉토리
* docs
배포판에 배포할 정적인 문서를 관리할 디렉토리
* src
/WEB-INF/classes에 위치할 java 소스 디렉토리
* web
HTML, JSP, 이미지등의 컨텐츠 디렉토리(WEB-INF의 서브 디렉토리 포함)
* build.properties
build.xml에서 사용할 properties
* build.xml
ant명령으로 실행될 설정파일
        
        
### build.xml

하나의 build 파일은 하나의 project로 구성되며 이는 다시 여러 target으로 구성됨.

* project
하나 이상의 target을 정의함
    ant를 실행할시에 어느 타겟을 실행할 것인지 지정할 수 있음
    지정하지 않은 경우 디폴트로 설정된 값이 사용됨
* property
전역 변수 설정 혹은 그렇게 사용할 buld.properties를 정의
* echo
말그대로 echo
* target
빌드 과정중 수행해야할 task들을 모아놓은 job단위
name으로 구분함
    depends : 이 타겟이 의존하는, 타겟의 이름의 콤마로 단락지어진 리스트
* taskdef
새로운 TASK를 정의할때 사용됨
    name : 새로운 Task의 태그명
    classname : task를 구현한 클래스 이름을 입력
* copy
* fileset
* zip
* exclude
* trycatch
* ant


* 참고 
    http://srand.tistory.com/entry/apache-Ant-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0
    http://egloos.zum.com/c36wn/v/4235824