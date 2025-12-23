var builder = WebApplication.CreateBuilder(args);
타입을 컴파일 시점에 추론하는 var로 builder 변수를 만들었고,
이미 정의된 CreateBuilder 메서드를 호출해 초기 설정용 객체를 생성했으며,
그 호출에 Main 메서드의 매개변수인 args를 인자로 전달했다.
Args에는 프로그램 실행 시 외부에서 값이 정해진다.
CreateBuilder(args)는 그 값을 읽어서 환경 설정, 옵션, 구성 값에 적용한다. 
초기 설정에 사용할 수 있는 외부 입력을 전달하며 준비 객체를 만든 것.
메서드 호출을 진행하였고 인자로 args를 넣어 값을 사용하였으며 객체를 반환하여 해당 변수에 객체의 참조 값이 대입됐다. Args는 들어가고 객체의 참조값은 builer로 대입됐다.

builder.Services.AddControllers();
애플리케이션에서 기능 등록을 위해 Services 속성에 접근하였으며 AddControllers 메서드를 호출하여 [ApiController], [Route]가 붙은 컨트롤러들을 HTTP 요청 처리 대상으로 인식할 수 있도록 등록하기 위해 호출을 진행한다.

builder.Services.AddEndpointsApiExplorer();
API의 엔드 포인트들을 수집한다. 수집대상으로는 컨트롤러, 라우트, HTTP 메서드 정보 등을 문서화 및 조회용으로 제공한다. API 구조 정보를 볼 수 있게 준비하는 것

builder.Services.AddSwaggerGen();
Swagger 문서를 생성하는 기능을 등록한다 애플리케이션에 있는 API엔드포인트 정보를 기반으로 OpenAPI(Swagger)명세 문서를 만들어 낼 수 있게 준비한다.

var app = builder.Build();
Build 메서드를 사용하여 지금까지 등록한(추가한) 설정들을 확정하여 실제로 실행 가능한 애플리케이션 객체를 생성한다. 좀더 자세하게 설명하자면 지금까지 등록한 옵션들을 더 이상 바뀌지 않게 확정하고 그 결과를 하나의 애플리케이션 객체로 만드는 단계다. 해당 대입을 통해 애플리케이션 객체가 만들어지고 use메서드 계열을 사용 가능하게 된다.

app.UseSwagger();
Swagger 명세 문서를 HTTP 요청으로 접근 가능하게 제공하겠다는 설정이다. 해당 코드가 없다면 HTTP요청을 진행하더라도 접근할 수 없다.

app.UseSwaggerUI();
Swagger명세를 사람이 볼 수 있는 웹 화면UI로 제공한다. 브라우저에서 확인할 수 있게 한다.  UI는 HTTP로 제공되며 보통 /swagger경로로 접근한다. 

app.MapControllers();
[ApiController], [Route] 인식된 표시들을 실제로 읽어 요청경로, HTTP방식과 일치하는 컨트롤러와 메서드를 실제 처리 흐름에 연결한다. 
표시를 읽고 해당 정보를 바탕으로 HTTP요청과 컨트롤러 메서드 연결을 진행한다.
 
app.Run();
웹 서버를 실제로 시작한다. HTTP요청을 받기 시작하고 응답을 처리한다. 해당 호출 이후에는 요청 대기상태로 들어가 다음 코드로 진행하지 않는다.
