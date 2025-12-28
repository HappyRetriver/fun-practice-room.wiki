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
