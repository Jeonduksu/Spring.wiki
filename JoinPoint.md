# JoinPoint 메소드를 사용하는 이유

---

* 횡단 관심에 해당되는 어드바이스 메소드를 의미있게 구현하려면 비즈니스 메소드 정보가 필요함
* 예를 들어, After Throwing 기능의 어드바이스 메소드를 구현한다고 가정하면 예외가 발생한 비지니스 메소드의 이름과 그 메소드가 속한 클래스와 패키기 정보를 알아야함
* 이러한 다양한 정보를 이용할 수 있도록 JoinPoint 인터페이스를 이용





# JoinPoint에서 제공하는 유용한 메소드들

* Signature getSignature()
  * 클라이언트가 호출한 메소드의 시그니처(리턴타입, 이름, 매개변수) 정보가 저장된 Signature 객체 리턴
* Object getTarget()
  * 클라이언트가 호출한 비즈니스 메소드를 포함하는 비즈니스 객체 리턴
* Objectp[] getArgs()
  * 클라이언트가 메소드를 호출할 때 넘겨준 인자 목록을 Object 배열로 리턴
* ProceedingJoinPoint 인터페이스
  * 지금 실행중인 포인트컷 메소드, JoinPoint 인터페이스를 상속받아서 구현한 객체
* ProceedingJoinPoint 인터페이스
  * JoinPoint가 가진 모든 메소드를 지원하며 proceed()메소드를 추가함
* getTarget() 메소드 예시 
  * insertBoard 호출 시 BoardServiceImpl 객체 리턴
* Before, After-Returning, After-Throwing, After 어드바이스에서는 JoinPoint를 사용해야 하고 Around 어드바이스 에서만 ProceedingJoinPoint를 매개변수로 사용함(Around 어드바이스에서만 proceed() 메소드가 필요하기 때문)



# 어드바이스별 정리

---

* aop: before, after-returning, after-throwing, after 어드바이스 : JoinPoint 인터페이스를 직접 사용
* aop:around : ProceedingJoinPoint 객체를 사용해야 됨
* ProceedingJoinPoint : JoinPoint 인터페이스를 상속받아서 추가로 proceed라는 메소드를 구현한 객체
* proceed() : 포인트컷 메소드를 실행하는 메소드



# Before 어드바이스

---

* JoinPoint 객체의 getSignature() 메소드를 통해 클라이언트가 호출한 메소드 이름을 출력할 수 있음
* 또한 getArgs() 메소드를 통해 인자 목록을 Object 배열로 얻어낼 수 있음



# After Returning 어드바이스

---

* 첫 번째 매개변수 : 클라이언트가 호출한 비즈니스 메소드 정보를 알아내기 위해 선언
* 두 번째 매개변수 : Object 타입의 변수로서 이를 바인드 변수라고 함
* 바인드 변수 : 비즈니스 메소드가 리턴한 결괏값을 바인딩할 목적으로 사용 (어떤 값이 리턴될지 몰라 Object 타입으로 선언)



# After Throwing 어드바이스

---

* 예외가 발생한 메소드 이름과 발생한 예외 객체의 메시지를 출력하도록 수정
* 예외 객체를 exceptObj라는 바인드 변수를 통해 받는다(예외 클래스의 최상위 타입인 Exception으로 선언)



