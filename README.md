<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SignUp</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Calibri, sans-serif;
            background-color: #30445b;
            /* Same light blue-gray */
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .data {
            background-color: #000000;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(151, 5, 5, 0.936);
            border-top: 5px solid #3498db;
            width: 100%;
            max-width: 400px;
        }

        h2 {
            color: #105720;
            text-align: center;
            margin-top: 0;
            margin-bottom: 25px;
            font-size: 1.8rem;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #0d5924;
            font-weight: 600;
        }

        input[type="text"],
        input[type="password"] {
            width: 100%;
            padding: 12px;
            margin-bottom: 20px;
            border: 1px solid #000000;
            border-radius: 4px;
            box-sizing: border-box;
            font-size: 1rem;
        }

        input[type="text"]:focus,
        input[type="password"]:focus {
            border-color: #000000;
            outline: none;
            box-shadow: 0 0 5px rgba(52, 152, 219, 0.3);
        }

        button {
            width: 50%;
            margin-left: 25%;
            background-color: #316875;
            color: white;
            padding: 12px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1.1rem;
            font-weight: bold;
            transition: background-color 0.3s ease;
        }

        button:hover {
            background-color: #2d5e4d;
        }
    </style>
</head>

<body>
    <div class="data">
        <h2>Sign Up</h2>
        <form action="/submit_form" method="post">

            <label for="UserName">UserName</label>
            <input type="text" id="UserName" name="userName" required minlength="3" maxlength="20"
                placeholder="Enter username">

            <label for="email">Email</label>
            <input type="text" id="email" name="Email" required placeholder="Enter your email">

            <label for="password">Password</label>
            <input type="password" id="password" name="Password" required minlength="8" maxlength="20"
                placeholder="Minimum 8 characters">
            
        </form>

            <a href="oop.html"><button>Register</button></a>
    </div>
</body>

</html>
</body>

</html>
