## 1. HTTP method로서의 Get과 Post
웹을 사용하는 사용자는 URL을 브라우저 주소창에 작성하고 엔터를 누르는 것뿐이지만, 서버 내부에서는 사용자(클라이언트)의 요청에 따라 웹페이지로 표현하기 위해 이를 처리를 해야 한다. 이때, 사용자가 서버로 요청을 보내는 방법인 **HTTP Method**를 사용하는데, 크게 Get 방식과 Post 방식이 있다.  
### 1.1 Get의 특징  
Get이라는 뜻과 같이, **어떠한 정보를 가져와서 조회하기 위해 사용**하는 방식이다.  
* URL에 변수를 포함시켜 요청한다.  
* 변수를 Header에 포함하여 전송한다.  
* URL에 변수가 노출되므로 보안에 매우 취약하다.  

```java  
@WebServlet("/Login")
public class Login extends HttpServlet {
	
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		String id = request.getParameter("id");
		String pw = request.getParameter("pw");
		
		
		
		response.setCharacterEncoding("utf-8");
		PrintWriter out = response.getWriter();
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"utf-8\">");
		out.print("</head>");
		out.print("<body>");
		
		out.print("ID: " + id + "<br>");
		out.print("PW: " + pw + "<br>");
		
		
		if(id.equals("bg")) {
			if(pw.equals("1004")) {
				out.print("<hr><h1>login</h1>");
			} else {
				out.print("<hr><h1>false pw</h1>");
			}
		} else {
			out.print("<hr><h1> invalid id</h1>");
		}
		
		
		out.print("</body>");
		out.print("</html>");
	}
```
```
/login?id=bg&pw=1004
```
위와 같이 작성할 경우, URL에 입력한 ID와 비밀번호가 그대로 노출되어버린다. 때문에 ID나 비밀번호 혹은 개인정보를 다룰때는 get 방식을 사용하면 큰일난다.
### 1.2 Post의 특징  
Post는 데이터를 서버로 제출하여 추가 또는 수정하기 위해 사용하는 방식이다.  
* URL에 변수를 노출하지 않고 요청한다.  
* 데이터를 Body에 포함시킨다.  
* URL에 데이터가 노출되지 않아 최소한의 보안은 제공한다.  
```java  
protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		String id = request.getParameter("id");
		String pw = request.getParameter("pw");
		
		//post 방식 한글처리할때 필요한 코드
		request.setCharacterEncoding("utf-8");
		
		
		response.setCharacterEncoding("utf-8");
		PrintWriter out = response.getWriter();
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"utf-8\">");
		out.print("</head>");
		out.print("<body>");
		
		out.print("ID: " + id + "<br>");
		out.print("PW: " + pw + "<br>");
		
		
		if(id.equals("bg")) {
			if(pw.equals("1004")) {
				out.print("<hr><h1>login</h1>");
			} else {
				out.print("<hr><h1>false pw</h1>");
			}
		} else {
			out.print("<hr><h1> invalid id</h1>");
		}
		
		
		out.print("</body>");
		out.print("</html>");
	}
```
코드의 내용은 동일하지만 doGet 메소드가 아닌 doPost에 작성했다는 것에 주목한다.  

## 2. 파라미터 얻어오고 서블릿에서 사용하기  
get이나 post를 사용하기로 했으면 HTML 문서에서 파라미터를 받아와 코드를 구현해야 한다. 이때의 문법은 자바스크립트와 유사하다.(자바스크립트가 자바와 유사한건가? 아무튼)  
```html  
 <form action="Login" method="post">
 	<input name="id", placeholder="INPUT ID"><br>
 	<input name="pw", placeholder="INPUT PASSWORD"><br>
 	<button>ㄱㄱ</button>
 </form>
```
위와 같이 form 태그 안에 파라미터로 받아올 항목들이 작성되어 있으면(name) 서블릿을 통해 해당 파라미터를 받아올 수 있다.  
```java
    String id = request.getParameter("id");
    String pw = request.getParameter("pw");
```
이렇게 받아온 파라미터는 변수를 사용해 Java문법과 같이 사용할 수 있다.  
```java
PrintWriter out = response.getWriter();
		
	out.print("<html>");
	out.print("<head>");
	out.print("<meta charset=\"utf-8\">");
	out.print("</head>");
	out.print("<body>");
		
	out.print("ID: " + id + "<br>");
	out.print("PW: " + pw + "<br>");
		
		
	if(id.equals("bg")) {
		if(pw.equals("1004")) {
			out.print("<hr><h1>login</h1>");
		} else {
			out.print("<hr><h1>false pw</h1>");
		}
	} else {
		out.print("<hr><h1> invalid id</h1>");
	}
		
		
	out.print("</body>");
	out.print("</html>");
}
```