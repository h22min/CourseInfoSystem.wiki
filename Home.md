***

###**Controller**

1. DoLogin 




2. DoRegister

   

***

###**Service**

1. CustomerService

   

***

###**DAO**

1. Customer

***


###**Model**

1. Customer

    

***

###**View**

1. error

    

2. loginForm

    아이디와 비밀번호를 입력받고 submit 을 하면 post 방식으로 doLogin 을 호출하는 액션이 발생한다.

3. loginSuccess

    로그인에 성공하면 고객의 정보들을 보여준다.

4. loginFail

    로그인에 실패하면 로그인에 실패한 아이디를 보여준다.

5. resisterForm

    아이디, 비밀번호, 이름, 성별, 이메일을 입력받고 submit 을 하면 post 방식으로 doResister 을 호출하는 액션이 발생한다.

6. resisterSuccess

    DoResister 가 동작한 후 정상적으로 등록되었을 때 고객의 정보들을 보여준다.