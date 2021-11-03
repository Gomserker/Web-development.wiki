## 1. 서블릿(Servlet)이란?  
**클라이언트의 요청을 처리하고, 그 결과를 반환하는 Servlet 클래스의 구현 규칙을 지킨 Java 웹 프로그래밍 기술**  
간단히 말하면, Java를 사용하여 웹을 만들기 위해 필요한 기술이다. 클라이언트가 어떤 요청을 하면 그에 대한 결과를 다시 전송해주는 Java 프로그램이다.  

### 1.1 Servlet의 특징  
* 클라이언트의 요청에 대해 동적으로 작동하는 Web Application Component  
* html을 사용해 요청에 응답한다.(Java 소스 코드 속에 HTML이 들어가 있는 형태)  
* Java Thread를 이용해 동작한다.  
* HTTP 프로토콜 서비스를 지원하는 javax.servlet.http.HttpServlet 클래스를 상속받는다.  

### 1.2 Servlet의 동작 방식  
![](https://t1.daumcdn.net/cfile/tistory/993A7F335A04179D20)  
1. 클라이언트가 URL을 입력하면 HTTP Request가 Servlet Container로 전송  
2. 요청을 받은 Servlet Container는 HttpServletRequest, HttpServletResponse 객체를 생성  
3. web.xml을 기반으로 사용자가 요청한 URL이 어느 Servlet에 대한 요청인지 검색  
4. 해당 Servlet에서 service 메소드를 호출한 후, GET이냐 POST냐 여부에 따라 doGet() 또는 doPost() 메소드 호출.  
5. doGet(), doPost() 메소드는 동적 페이지를 생성한 후, HttpServletResponse 객체에 응답 전송.  
6. 응답이 끝나면 HttpServletRequest, HttpServletResponse 두 객체는 소멸  

### 1.3 Servlet 작례  
```java
import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;


@WebServlet("/Calc")
public class Calc extends HttpServlet {
    
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	int x = Integer.parseInt(request.getParameter("x"));
	int y = Integer.parseInt(request.getParameter("y"));
		
	response.setCharacterEncoding("euc-kr");
	PrintWriter out = response.getWriter();
		
		
	out.print("<html>");
	out.print("<head>");
	out.print("<meta charset=\"euc-kr\">");
	out.print("</head>");
	out.print("<body>");
	out.print("<h1>Calc file</h1>");
		
//		x=10 y=5
	out.print("<table border=\"3\" style=\"width: 400px; height: 300px\">");
	out.printf("<tr><td>%d + %d = %d</td></tr>", x, y, x+y);
	out.printf("<tr><td>%d - %d = %d</td></tr>", x, y, x-y);
	out.printf("<tr><td>%d X %d = %d</td></tr>", x, y, x*y);
	out.printf("<tr><td>%d / %d = %d</td></tr>", x, y, x/y);
		
	out.print("</table>");		
	out.print("</body>");
	out.print("</html>");
}
	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {		
	}
}
```