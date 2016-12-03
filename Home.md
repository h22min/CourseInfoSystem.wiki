***

#**Controller**

### CoursesController
RequestMapping 을 이용하여 각 각의 Request 를 맵핑 시킨 후
CourseService 를 이용하여 Model 에 사용할 객체를 저장시킨후 사용할 View 의 이름을 return 해주는 메소드들로 구성

### HomeController 
Home(첫 화면) 을 보여주기위한 Controller 
 
***

#**Service**

### CoursesService
CourseDAO 에게 원하는 것을 갖고오는 메소드들로 구성
Controller 와 DAO 를 연결해주는 역할
   

***

#**DAO**

### CourseDAO
실제 DataBase(MySQL) 에게 query 를 날려 원하는 답을 얻는 클래스 (JdbcTemplete 를 이용)

### CourseMapper
Course 객체에 맵핑을 시켜주는 클래스 (mapRow 를 오버라이딩)

***


#**Model**

### Course
사용될 Course 모델 클래스로 각 각의 멤버변수에 대한 Setter, getter 로 구성,
각 멤버변수별 Hibernate 의 Valid 기능을 이용한 error 체크, message 구현
    

***

#**View**

### home
시작시 보여지는 화면으로 1~4번 메뉴로 구성

### semester
1번 메뉴인 학기별 이수 학점을 보여줌

### moresemester
1번 메뉴에서 특정 학기 상세보기 링크를 통해 보여지는 View 로 해당 학기의 상세 수강이력을 보여줌

### classify
2번 메뉴인 이수 구분별 학점 조회를 보여줌

### signup
3번 메뉴인 수강 신청하기 메뉴. 필요한 정보를 입력받고 각 input 에 대한 Valid, error message 출력 구현

### signupinfo
4번 메뉴인 수강 신청 조회 메뉴. 신청했던 정보를 보여줌

