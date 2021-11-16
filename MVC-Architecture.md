## 1. MVC Architecture란?
![](https://img1.daumcdn.net/thumb/R720x0.q80/?scode=mtistory2&fname=http%3A%2F%2Fcfile7.uf.tistory.com%2Fimage%2F23108A4E595BB8E50BFE0B)  
MVC는 **Model, View, Controller**의 약자로, 개발할 때 3가지 역할로 나누어 개발하는 개발 방법론이다.  
비즈니스 로직과 유저 인터페이스 요소를 분리시켜 개발하기에 서로 간섭하는 일이 적어 개발하기 수월하다고 한다.  

* Model  
어플리케이션이 "무엇"을 할 것인가를 정의한다. 내부 비즈니스 로직을 처리하기 위한 역할을 담당한다. 자바 등 프로그래밍 언어를 사용하는 구역  
example) 처리 알고리즘, DB 등등  

* Controller  
모델이 "어떻게" 처리할 것인가를 알려주고, 화면에서 사용자의 요청을 받아 처리되는 부분을 구현한다. 그리고 요청 내용을 분석해서 Model과 View에 업데이트 요청을 한다.  
사실상 웹사이트의 진입점.

* View  
화면에 "뭔가를 보여주기 위한" 역할을 한다. 컨트롤러의 하위에 종속되어, 모델이나 컨트롤러가 보여주려 하는 모든 것들을 표현한다.  

## 2. 페이지 이동  
MVC Architecture 내에서 페이지를 이동할때 사용하는 방법이 있다.  
```java
redirect → 파라미터의 value는 가지고 가지 않는다. 따라서 파라미터 값이 필요없을때 주로 사용한다.  
ex) 페이지 보수 작업 페이지 호출  
include → 같은 페이지에 호출되며, JSP 속에 다른 JSP가 포함된다는 점이 특징이다. 하지만 호출 순서를 조절할 수 없기에 잘 사용하지는 않는다.  
forward → 요청한 정보를 다음까지 넘겨준다. 문자 그대로 포워딩(전달)의 역할.
RequestDispatcher rd = request.getRequestDispatcher("이동하는 곳");
rd.forward(request, response);  
```  

## 3. MVC Architecture 작례  
**View(HTML)**  
```html  
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

<!-- 
View
사용자에게 보여지는 영역 -> 웹 디자이너가 작업하는 영역
여기서 발생하는 모든 요청은 C(Controller)로 간다.
 -->
 
 <form action="C" method="post">
 	a <input name="a"><p>
 	b <input name="b"><p>
 	<button>calculate</button>
 </form>
</body>
</html>
```
**Controller(Servlet)**  
```java  
import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/C")
public class C extends HttpServlet {
	//주소를 입력해서 접속하거나 클릭해서 접속하는 경우. -> 어떤 사이트에 처음으로 들어가는 경우는 get 방식 요청
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		//get 방식 들어오면 v.html로 포워드
		
		request.getRequestDispatcher("v.html").forward(request, response);
//		response.sendRedirect("v.html");
//		Redirect의 경우 처음 접속할때는 사용해도 되지만 결국 나중엔 forward로 처리한다.
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
//		계산은 별도의 자바 클래스를 만들어서 한다.
		
//		M m = new M(); // M 객체 생성
//		m.calc(request);
		
		M.calc(request);
		
		request.getRequestDispatcher("v2.jsp").forward(request, response);			
			}
}
```  
**Model(Java Class)**  
```java  
import javax.servlet.http.HttpServletRequest;

public class M {

	public static void calc(HttpServletRequest request) {
		
		//받아온 a,b가 request에 담겨있음.
		int aa = Integer.parseInt(request.getParameter("a"));
		int bb = Integer.parseInt(request.getParameter("b"));
		System.out.println(aa);
		System.out.println(bb);
		int cc = aa + bb;
		
		//여기서 나온 cc를 v2로 보낼 수 있게
		request.setAttribute("ccc", cc);
	}
}  
```  
**view2(JSP)**  
입력받은 파라미터를 처리하기 위해 HTML이 아닌 Servlet으로 작성한다.
```html  
<%@page import="com.bg.hc.Result"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
<%
	Result r = (Result) request.getAttribute("rr");
%>

		<table>
			<tr>
				<td>상품 가격 : <%= r.getPrice() %></td>
			</tr>
			<tr>
				<td>지불한 돈 : <%= r.getMoney()%></td>
			</tr>
			<tr>
				<td>잔돈 : <%= r.getExchange()%></td>
			</tr>
			<tr>
				<td>텍스트 : <%= r.getSay()%></td>
			</tr>	
		</table>
	
	
</body>
</html>
```  
## 4. Parameter와 Attribute  
![](https://t1.daumcdn.net/cfile/tistory/991016395C6F3DAC29)  
```
Parameters are part of the original request (e.g. from the browser). 
Attributes are purely server-side, and are used to pass data when forwarding from, e.g. servlet to JSP.
```
※ Parameter가 아닌 Attribute로 받기  
Parameter의 경우 HTML 단계에서 설정되지만, attribute의 경우엔 이야기가 조금 다르다. 따라서,  
```java
    //say는 출력 문구, ex는 잔돈을 포함하는 변수
    String say = null;
    int ex = 0;
		
	if (price < money) {
		ex = money - price;
		say = "Here is your change";
	} else if (price > money) {
		ex = money - price;
		say = "You cannot afford this shit.";
	} else {
		say = "Thank you for coming";
	}
```
위에서 ex와 say를 attribute로 받기 위해서는  
```java  
request.setAttribute("exchange", ex);
request.setAttribute("say", say);
```
setAttribute로 지정을 해야한다. 이렇게 Model에서 설정된 attribute는 View(JSP)에서  
```java  
request.getAttribute("exchange")
request.getAttribute("say"
```  
getAttribute로 불러와서 사용할 수 있게 된다. 파라미터로 불러올때는 getParameter를 사용하면 된다.