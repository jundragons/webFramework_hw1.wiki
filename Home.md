# 2020-2 웹 프레임워크1 첫번째 과제입니다.

회원들의 신규 Register 기능을 만들기 위하여 3가지 파일을 추가하였습니다.

MVC에 구조로 view에는 registerForm.jsp와 registerSuccess.jsp를 추가하고 
Controller에는 DoRegister라는 서블릿을 추가했습니다.


***
* ### registerForm.jsp

   테이블 Form을 만들어 post방식으로 doRegister에 데이터를 전송합니다.


* ### registerSuccess.jsp

   controller에서 Doregister가 잘 실행되면 실행되는 화면입니다.

   doRegister에서 customer 객체를 받아서 Id와 password 등의 정보를 나타내 줍니다.


* ### DoRegister.java

   post방식으로 registerForm에서 정보를 받아 CustomerService의 인스턴스를 가져와서 CustomerService에 있는 addCustomer메서드로 회원을 추가합니다.
   
