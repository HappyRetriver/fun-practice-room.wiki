using Microsoft.AspNetCore.Mvc;
Microsoft.AspNetCore.Mvc해당 네임 스페이스를 현제 파일에서 사용 가능하게 하는 선언이다. Microsoft.AspNetCore.Mvc네임 스페이스는 ASP.NET에서 컨트롤러 기반 HTTP API/MVC를 만들기 위한 타입들이 모여 있는 네임스페이스이다. 컨트롤러 모델로 HTTP 요청을 처리하는 방식 및 요청 데이터를 매개변수, 모델로 바인딩(입력처리)하며 API개발에 필요한 어트리뷰트 기반 라우팅과 동작규칙을 제공한다.

[ApiController] -> ASP.NET core의 속성 이다.
해당 클래스를 HTTP사용하여 호출할 수 있도록 만든 API처리 컨트롤러라는 것을 뜻함

[Route("api/hello")] ->HTTP
API/hello경로로 들어오는 HTTP요청을 해당 컨트롤러와 연결한다.

public class HelloController : ControllerBase
ContrllerBase상속을 통해 컨트롤러로 사용하는데 필요한 기본 기능을 제공받고 ASP.NET의 컨트롤러 규약을 따르게 해준다.
{
    [HttpGet] ->HTTP
해당 메서드(바로 아래 메서드)는 HTTP GET요청만 한정하여 요청을 처리하는 메서드임을 알리는 어트리뷰트이다.
    public string Get() 문자열 타입의 메서드 선언이는 해당 메서드의 실행 결과로 문자열 값을 반드시 하나를 반환해야 한다. 즉 해당 함수의 결과가 어떤 타입인냐의 의미를 가진다. 
    {
        return "Hello Backend"; 리턴 값으로 메서드와 일치하도록 작성했다.
    }
}
