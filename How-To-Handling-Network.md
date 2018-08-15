1. API 문서 Response나 Request에 따라서 data/remote/model/Models.kt 파일 내에 data 클래스 생성
2. data/remote/api/ApiService 인터페이스에 API 문서 상에 있는 API 호출 메소스 선언(Retrofit2 doc 참조)
3. 이때 메소스 리턴 값은 RxJava의 Single이나 Observable
4. 위 2가지 리턴값이 아닐 경우 나한테 말해줭 쓰레드 때문에 다른 클래스 조작해야하거든
5. data/repository에 관련 Repository 클래스 생성(User 관련이면 UserRepository, MyPage 관련이면 MyPageRepository, 제보 관련이면 ReportRepository0
6. 이때 생성하는 Repository 클래스는 BaseRepository 클래스를 상속
7. 생성한 클래스 내에 선언한 API 메소드 호출
8. DI 처리되도록 생성자에 @Inject 선언
9. presenter 패키지내에 별도의 패키지리를 선언하여 Presenter 클래스와 View 인터페이스를 상속받는 관련 Presenter 및 View 생성
ex) UserPresenter, UserView
10. 생성하는 Presenter 클래스는 제네릭으로 생성한 View 인터페이스를 할당
11. 생성하는 Presenter 클래스에서 필요로 하는 Repository를 생성자의 매개변수로 추가
12. DI 처리되도록 생성자에 @Inject 선언
13. 생성하는 Presenter 내에 API 호출 메소드 정의
14. Presenter를 호출하는 View(Activity, Fragment)에서 생성한 View 인터페이스를 상속
15. @Inject 어노테이션을 이용하여 Presenter를 주입
16. presenter.attachView를 이용하여 Presenter에 View 할당

NOTE : 위 과정은 모두 presenter/turck 내의 TruckPresenter나 TruckView를 참고
NOTE : Presenter와 View를 DI로 할당하는 부분은 ui/fragment/TruckFragment 참고