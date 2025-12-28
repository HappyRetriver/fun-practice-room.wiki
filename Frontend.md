<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>로그인 페이지</title>

    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
        }

        /* 화면 전체를 좌/우 두 공간으로 나누기 */
        .container {
            display: flex;
            height: 100vh;
        }

        /* 왼쪽: 영상 영역 */
        .left {
            flex: 1;
            background-color: black;
        }

        /* 오른쪽: 로그인 영역 */
        .right {
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            background-color: #f1f1f1;
        }

        /* 로그인 박스 */
        .login-box {
            width: 300px;
            display: flex;
            flex-direction: column;
        }

        .login-box input {
            padding: 12px;
            margin-bottom: 15px;
            font-size: 15px;
        }

        .login-box button {
            padding: 12px;
            font-size: 16px;
            background-color: #4A90E2;
            border: none;
            color: white;
            cursor: pointer;
        }

        .login-box button:hover {
            background-color: #357ABD;
        }
    </style>
</head>

<body>

    <div class="container">

        <!-- 왼쪽 영상 -->
        <div class="left">
            <video src="video.mp4" autoplay loop muted style="width:100%; height:100%; object-fit:cover;"></video>
        </div>

        <!-- 오른쪽 로그인 UI -->
        <div class="right">
            <div class="login-box">
                <h1>로그인</h1>

                <input type="text" id="id" placeholder="아이디 입력">
                <input type="password" id="pw" placeholder="비밀번호 입력">
                
                <button onclick="login()">확인</button>
            </div>
        </div>

    </div>

    <script>
        function login() {
            let id = document.getElementById("id").value;
    일단 C# 처럼 . 구간을 나눠서 봐야함 총 3단계 
document
getElementByld(“ ”) -> id값이 (  )인 요소를 찾는다.
let pw = document.getElementById("pw").value;
        pw를 찾아 pw에 반환 즉 값을 넣는다.

            console.log("입력한 아이디:", id);
            console.log("입력한 비밀번호:", pw);

            alert("로그인 기능은 나중에 백엔드와 연결됩니다.");
        }
    </script>

</body>
</html>


<!DOCTYPE html> 해당 문서를 HTML 문서로 해석하라고 브라우저에 알리는 선언문이다.  
해당 문서는 HTML5의 규격을 따른다는 의미를 가지며 브라우저에게 표준모드로 해석하라 지시하는 선언이다. 

<html>
<body>
<button onclick="callApi()">API 호출</button>
태그에 클릭 이벤트가 발생했을 경우 함수를 실행하도록 하는 규칙을 설정하고 있다. 

  <script>
    function callApi() {
java script로 함수를 선언을 진행
      fetch("https://localhost:7031/api/hello")
URL 주소로 API fetch를 사용하여 HTTP 요청을 비동기 방식으로 진행하여 값을 promise로 돌려받는 것을 진행하였다. 추가로 이과정에서 Response객체가 만들어진다.
        .then(res => res.text())
.then은 Promise가 fulfilled로 완료되면 then은 콜백 함수를 호출함과 동시에 Promise의 결과값은 콜백 함수의 매개변수인 res로 전달함과 콜백함수 본문을 실행한다.
    +then의 조건은 promise가 fulfilled의 상태가 되는 것으로 그 순간 (값 전달),(호출),(본문실행)은 함께 진행된다.
 res는 서버의 응답을 나타내는 객체 Response를 참조한 매개변수가 된다. 해당 매개변수의 
.text는 HTTP 응답 본문(body)을 텍스트 문자열로 변환하는 과정을 진행하는 비동기 메서드이다. Text()의 promise는 then으로 반환되고 then에서 새로 만들어진 promise에서 text에서 반환된 promise를 채택한다. 

 .then(data => console.log(data));
Data는 res.text()가 반환한 promise<string>이 완료된(fulfilled) 후의 결과값인 본문의 텍스트 문자열을 참조 받게 된다. 이후
console 전역객체의 log메서드를 호출하여 data가 가진 텍스트 문자열 값을 콘솔에 출력하도록 하였다.

    }

  </script>
</body>
</html>

정리
버튼 클릭 이벤트가 발생하면 JavaScript 함수가 실행되고,
fetch를 통해 비동기 방식으로 HTTP 요청을 수행하며 Promise를 반환한다.
요청이 성공하면 서버 응답을 기반으로 Response 객체가 생성되고,
해당 객체가 res 매개변수로 전달된다.
이후 res.text()를 호출하여 응답 본문을 텍스트 문자열로 변환하는 비동기 작업을 수행하고,
그 결과가 Promise로 처리된 뒤 완료 시 data 매개변수로 전달된다.
마지막으로 console 전역 객체의 log 메서드를 호출하여
변환된 본문 텍스트 값을 콘솔에 출력한다.

+Response 객체에서 본문(body)만을 string 타입으로 변환하며 그 결과를 반환하는 Promise는 Promise<string>이다.

