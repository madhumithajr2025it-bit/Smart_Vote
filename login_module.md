Database (SQLite)



import sqlite3



def create\_db():

&nbsp;   conn = sqlite3.connect("careerconnect.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   cursor.execute("""

&nbsp;   CREATE TABLE IF NOT EXISTS users (

&nbsp;       id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;       username TEXT UNIQUE NOT NULL,

&nbsp;       password TEXT NOT NULL

&nbsp;   )

&nbsp;   """)



&nbsp;   conn.commit()

&nbsp;   conn.close()



if \_\_name\_\_ == "\_\_main\_\_":

&nbsp;   create\_db()



Flask Backend (Login Logic)



from flask import Flask, render\_template, request, redirect, session

import sqlite3

from werkzeug.security import check\_password\_hash



app = Flask(\_\_name\_\_)

app.secret\_key = "secretkey123"  # needed for session



\# Login Page

@app.route('/')

def login\_page():

&nbsp;   return render\_template("login.html")



\# Login Logic

@app.route('/login', methods=\['POST'])

def login():



&nbsp;   username = request.form\['username']

&nbsp;   password = request.form\['password']



&nbsp;   conn = sqlite3.connect("careerconnect.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # Fetch user details

&nbsp;   cursor.execute("SELECT \* FROM users WHERE username = ?", (username,))

&nbsp;   user = cursor.fetchone()



&nbsp;   conn.close()



&nbsp;   if user:

&nbsp;       stored\_password = user\[2]



&nbsp;       # Compare hashed password

&nbsp;       if check\_password\_hash(stored\_password, password):

&nbsp;           session\['user'] = username   # Create session

&nbsp;           return redirect("/dashboard")

&nbsp;       else:

&nbsp;           return "Invalid Password"

&nbsp;   else:

&nbsp;       return "User Not Found"





@app.route('/dashboard')

def dashboard():

&nbsp;   if 'user' in session:

&nbsp;       return f"Welcome {session\['user']}!"

&nbsp;   return redirect("/")





@app.route('/logout')

def logout():

&nbsp;   session.pop('user', None)

&nbsp;   return redirect("/")





if \_\_name\_\_ == "\_\_main\_\_":

&nbsp;   app.run(debug=True)



Login Page (HTML + CSS + JS)



<!DOCTYPE html>

<html>

<head>

&nbsp;   <title>Login - CareerConnect</title>

&nbsp;   <style>

&nbsp;       body {

&nbsp;           font-family: Arial;

&nbsp;           background-color: #f2f2f2;

&nbsp;       }

&nbsp;       .login-box {

&nbsp;           width: 350px;

&nbsp;           margin: 100px auto;

&nbsp;           padding: 30px;

&nbsp;           background: white;

&nbsp;           box-shadow: 0px 0px 10px gray;

&nbsp;           border-radius: 8px;

&nbsp;       }

&nbsp;       input {

&nbsp;           width: 100%;

&nbsp;           padding: 10px;

&nbsp;           margin: 10px 0;

&nbsp;       }

&nbsp;       button {

&nbsp;           width: 100%;

&nbsp;           padding: 10px;

&nbsp;           background: blue;

&nbsp;           color: white;

&nbsp;           border: none;

&nbsp;           cursor: pointer;

&nbsp;       }

&nbsp;       button:hover {

&nbsp;           background: darkblue;

&nbsp;       }

&nbsp;   </style>



&nbsp;   <script>

&nbsp;       function validateForm() {

&nbsp;           let username = document.forms\["loginForm"]\["username"].value;

&nbsp;           let password = document.forms\["loginForm"]\["password"].value;



&nbsp;           if (username == "" || password == "") {

&nbsp;               alert("All fields must be filled out");

&nbsp;               return false;

&nbsp;           }

&nbsp;           return true;

&nbsp;       }

&nbsp;   </script>

</head>

<body>



<div class="login-box">

&nbsp;   <h2>Login</h2>

&nbsp;   <form name="loginForm" action="/login" method="POST" onsubmit="return validateForm()">

&nbsp;       <input type="text" name="username" placeholder="Enter Username">

&nbsp;       <input type="password" name="password" placeholder="Enter Password">

&nbsp;       <button type="submit">Login</button>

&nbsp;   </form>

</div>



</body>

</html>



Insert User With Hashed Password



import sqlite3

from werkzeug.security import generate\_password\_hash



username = "admin"

password = "1234"



hashed\_password = generate\_password\_hash(password)



conn = sqlite3.connect("careerconnect.db")

cursor = conn.cursor()



cursor.execute("INSERT INTO users (username, password) VALUES (?, ?)",

&nbsp;              (username, hashed\_password))



conn.commit()

conn.close()



print("User Added Successfully")



