<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Student Login | ABC College</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #dbeafe, #ffffff);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .login-card {
            background: white;
            width: 100%;
            max-width: 420px;
            padding: 35px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 65, 150, 0.15);
            text-align: center;
        }

        .logo {
            width: 75px;
            height: 75px;
            background: #1565c0;
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 15px;
            font-size: 38px;
        }

        h1 {
            color: #0d47a1;
            font-size: 26px;
        }

        h2 {
            color: #1565c0;
            margin: 20px 0 8px;
        }

        .subtitle {
            color: #64748b;
            font-size: 14px;
            margin-bottom: 25px;
        }

        .input-group {
            text-align: left;
            margin-bottom: 18px;
        }

        label {
            display: block;
            color: #243b53;
            font-weight: bold;
            margin-bottom: 8px;
            font-size: 14px;
        }

        input {
            width: 100%;
            padding: 13px;
            border: 1px solid #b8cce4;
            border-radius: 8px;
            font-size: 16px;
            outline: none;
        }

        input:focus {
            border-color: #1565c0;
            box-shadow: 0 0 5px #90caf9;
        }

        .show-password {
            display: flex;
            align-items: center;
            gap: 7px;
            font-size: 13px;
            font-weight: normal;
            margin-top: 10px;
        }

        .show-password input {
            width: auto;
        }

        .forgot {
            text-align: right;
            margin-bottom: 20px;
        }

        .forgot button {
            background: none;
            color: #1565c0;
            border: none;
            cursor: pointer;
            font-size: 14px;
        }

        .login-btn {
            width: 100%;
            padding: 14px;
            background: #1565c0;
            color: white;
            border: none;
            border-radius: 9px;
            font-size: 17px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        .login-btn:hover {
            background: #0d47a1;
        }

        .message {
            margin-top: 18px;
            padding: 12px;
            border-radius: 8px;
            font-size: 14px;
        }

        .success {
            background: #dcfce7;
            color: #166534;
        }

        .error {
            background: #fee2e2;
            color: #991b1b;
        }

        .info {
            background: #e3f2fd;
            color: #0d47a1;
        }

        .demo-note {
            margin-top: 20px;
            font-size: 12px;
            color: #64748b;
            line-height: 1.6;
        }

        footer {
            margin-top: 22px;
            padding-top: 15px;
            border-top: 1px solid #dbeafe;
            color: #64748b;
            font-size: 12px;
        }

        @media (max-width: 480px) {
            .login-card {
                padding: 25px 20px;
            }

            h1 {
                font-size: 22px;
            }
        }
    </style>
</head>

<body>

    <main class="login-card">

        <div class="logo">🎓</div>

        <h1>ABC Engineering College</h1>

        <h2>Student Login</h2>

        <p class="subtitle">
            Welcome to the Student Portal
        </p>

        <form id="loginForm">

            <div class="input-group">
                <label for="username">Student Username</label>

                <input
                    type="text"
                    id="username"
                    placeholder="Enter demo username"
                    autocomplete="off"
                    required
                >
            </div>

            <div class="input-group">
                <label for="password">Password</label>

                <input
                    type="password"
                    id="password"
                    placeholder="Enter demo password"
                    autocomplete="off"
                    required
                >

                <label class="show-password">
                    <input type="checkbox" id="showPassword">
                    Show Password
                </label>
            </div>

            <div class="forgot">
                <button type="button" id="forgotBtn">
                    Forgot Password?
                </button>
            </div>

            <button type="submit" class="login-btn">
                Login
            </button>

        </form>

        <div id="message" role="status" hidden></div>

        <p class="demo-note">
            Demo Login Credentials<br>
            Username: student<br>
            Password: demo123<br>
            Use demo credentials only.
        </p>

        <footer>
            © 2026 ABC Engineering College
        </footer>

    </main>

    <script>
        const form = document.getElementById("loginForm");
        const username = document.getElementById("username");
        const password = document.getElementById("password");
        const showPassword = document.getElementById("showPassword");
        const message = document.getElementById("message");

        function showMessage(text, type) {
            message.textContent = text;
            message.className = "message " + type;
            message.hidden = false;
        }

        // Show or hide password
        showPassword.addEventListener("change", function () {
            password.type = this.checked ? "text" : "password";
        });

        // Demo login
        form.addEventListener("submit", function (event) {
            event.preventDefault();

            if (
                username.value.trim() === "student" &&
                password.value === "demo123"
            ) {
                showMessage(
                    "Login Successful! Welcome, Student!",
                    "success"
                );
            } else {
                showMessage(
                    "Invalid demo credentials. Please try again.",
                    "error"
                );
            }

            password.value = "";
            password.type = "password";
            showPassword.checked = false;
        });

        // Forgot password demo
        document.getElementById("forgotBtn")
            .addEventListener("click", function () {

                showMessage(
                    "Demo password: demo123. " +
                    "No real password recovery is performed.",
                    "info"
                );
            });
    </script>

</body>
</html># Login-page-
The Student Login Page is a responsive college website designed using HTML, CSS, and JavaScript. It features a blue and white theme, username and password fields, a show/hide password option, a login button, and a forgot password option. 
