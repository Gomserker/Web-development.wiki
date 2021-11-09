## 01. form 태그에 대한 이해.  
form 태그란 **정보를 제출하기 위한** 대화형 컨트롤을 포함하는 문서구획을 나타낸다.  
form 태그에는 다른 태그와 마찬가지로 다양한 attribute가 있지만 이번에 확인할 것은 action과 method. 그리고 enctype이다.  
* action  
양식 데이터를 처리할 프로그램의 URI(Uniform Resource Identifier)이다.  
URI란 하나의 리소스를 가리키는 문자열로, URL가 대표적인 URI이다.  
* method  
양식을 제출할때 사용하는 메소드로, get과 post가 있다. 이 둘의 차이는 Day 02 문서에 기록했다.  
* enctype  
method 타입이 post일때, enctype은 양식을 제출할때 데이터의 [미디어 타입](https://ko.wikipedia.org/wiki/%EB%AF%B8%EB%94%94%EC%96%B4_%ED%83%80%EC%9E%85)을 나타낸다.  
다양한 미디어 타입이 있는데, 이번 수업에서 배운 것은 두 가지로, **application**과 **multipart**이다.  
application은 모든 종류의 이진 데이터를 나타내며, multipart타입은, 합성된 문서를 가리키는 것으로 이번 수업에서 배운 enctype="multipart/form-data" 의 경우, 브라우저에서 서버로 HTML form의 내용을 전송할 때 사용할 수 있다.  
따라서 위의 내용들을 활용해, 서버에 파일을 업로드할 HTML과 서블릿을 작성하면,  
```html  
<form action="FileUpload" enctype="multipart/form-data" method="post"><p>
 	이름 <input name="n"><p>
 	사진 <input name="f" type="file"><p>
 	기타 <input name="e" type="file"><p>
 	<button>확인</button>
 </form>
```  
```java
String path = request.getSession().getServletContext().getRealPath("img");
System.out.println(path);
MultipartRequest mr = new MultipartRequest(request, path, 30 * 1024 * 1024, new DefaultFileRenamePolicy());
(멀티파트 Request 객체 생성, 멀티파트 Request 객체만 생성되면 업로드 기능은 처리가 완료된다.)

String name = mr.getParameter("n");
System.out.println(name);

String file = mr.getFilesystemName("f");
System.out.println(file);
		
String etc = mr.getFilesystemName("e");
System.out.println(etc);
		
response.setCharacterEncoding("utf-8");
PrintWriter out = response.getWriter();

out.print("<html>");
out.print("<head>");
out.print("<meta charset=\"utf-8\">");
out.print("</head>");
out.print("<body>");
		
out.print("<h1>" + name + "</h1>");
out.printf("<img src='img/%s' width=200px>", file);
out.printf("<a href='img/%s'> 사진보기</a>", file);				
		
out.print("</body>");
out.print("</html>");
```  
위와 같이 작성할 수 있다.  

## 02. JSP(Java Server Programming)  
또는 확장자로 jsp(java server page)이다. Servlet이 Java 파일 내에 html 문법을 사용하는 것이라면 JSP는 html 파일 내에서 자바 문법을 사용하는 것이다. 따라서 외형은 HTML 문서와 대단히 유사하다. 작례는 다음과 같다.  
```html  
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<form action="o.jsp">
		x : <input name="x"><p>
		y : <input name="y">
		<button>Calculate</button>
	</form>
</body>
</html>
```
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

<%!
//메소드 정의는 <% >안에 쓸 수 없다. %! 안에 써야한다.
	public int getMulti(int a, int b){
		return a * b;
	}
%>
<%

	//1. 값 받기
	int x = Integer.parseInt(request.getParameter("x"));
	int y = Integer.parseInt(request.getParameter("y"));

	int plus = x + y;
	int minus = x - y;
	int multi = getMulti(x,y);

%>

<%=x%> + <%=y%> = <%=plus%><br>
<%=x %> * <%=y %> = <%=getMulti(x,y) %>
</body>
</html>
```  

## 03. Servlet과 JSP의 관계  
* Servlet  
Java 코드 안에 HTML 코드 (하나의 클래스)  
data processing(Controller)에 좋다.  
즉 DB와의 통신, Business Logic 호출, 데이터를 읽고 확인하는 작업 등에 유용하다.  
Servlet이 수정된 경우 Java 코드를 컴파일(.class 파일 생성)한 후 동적인 페이지를 처리하기 때문에 전체 코드를 업데이트하고 다시 컴파일한 후 재배포하는 작업이 필요하다. **(개발 생산성 저하)**  
* JSP  
HTML 코드 안에 Java 코드
presentation(View)에 좋다.  
즉 요청 결과를 나타내는 HTML 작성하는데 유용하다.  
JSP가 수정된 경우 재배포할 필요가 없이 WAS가 알아서 처리한다. **(쉬운 배포)**  


Servlet과 JSP는 기능의 차이는 없고 역할의 차이만 존재하는데, 두 가지의 역할의 차이를 활용한 모델이 바로 **MVC-Architecture**이다.  
![](https://gmlwjd9405.github.io/images/web/servlet-jsp-model2.png)  
JSP와 Servlet을 모두 사용하여 JSP는 겉으로 보이는 프레젠테이션 로직을,(View) Servlet은 다른 자바 클래스에 데이터를 넘겨주는 역할을 담당하는 Controller에 사용하여, 프레젠테이션 로직과 비즈니스 로직을 분리하는 구조이다.  


##### 참고 링크  
https://gmlwjd9405.github.io/2018/11/04/servlet-vs-jsp.html  
(JSP와 Servlet)  
https://developer.mozilla.org/ko/docs/Web/HTTP/Basics_of_HTTP/MIME_types  
(HTML에서의 MIME 타입(미디어 타입))