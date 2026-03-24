**Database (Use Same voting.db)**



CREATE TABLE IF NOT EXISTS candidates (

&nbsp;   id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;   name TEXT NOT NULL,

&nbsp;   vote\_count INTEGER DEFAULT 0

);



**Flask Backend (Admin Functions)**



from flask import Flask, render\_template, request, redirect

import sqlite3



app = Flask(\_\_name\_\_)



\# -------------------------

\# Admin Dashboard

\# -------------------------

@app.route('/admin')

def admin\_dashboard():



&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # Fetch vote count

&nbsp;   cursor.execute("SELECT \* FROM candidates")

&nbsp;   candidates = cursor.fetchall()



&nbsp;   conn.close()



&nbsp;   return render\_template("admin.html", candidates=candidates)





\# -------------------------

\# Add Candidate

\# -------------------------

@app.route('/add\_candidate', methods=\['POST'])

def add\_candidate():



&nbsp;   candidate\_name = request.form\['candidate\_name']



&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # Insert new candidate

&nbsp;   cursor.execute("INSERT INTO candidates (name) VALUES (?)",

&nbsp;                  (candidate\_name,))



&nbsp;   conn.commit()

&nbsp;   conn.close()



&nbsp;   return redirect('/admin')





\# -------------------------

\# Reset Election

\# -------------------------

@app.route('/reset\_election')

def reset\_election():



&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # Reset vote counts

&nbsp;   cursor.execute("UPDATE candidates SET vote\_count = 0")



&nbsp;   # Reset voter status

&nbsp;   cursor.execute("UPDATE users SET has\_voted = 0")



&nbsp;   # Delete vote records

&nbsp;   cursor.execute("DELETE FROM votes")



&nbsp;   conn.commit()

&nbsp;   conn.close()



&nbsp;   return "Election Reset Successfully!"



**Admin Dashboard Page (HTML + CSS + JS)**



<!DOCTYPE html>

<html>

<head>

&nbsp;   <title>Admin Dashboard</title>



&nbsp;   <style>

&nbsp;       body {

&nbsp;           font-family: Arial;

&nbsp;           background-color: #f4f4f4;

&nbsp;       }



&nbsp;       .container {

&nbsp;           width: 600px;

&nbsp;           margin: 50px auto;

&nbsp;           background: white;

&nbsp;           padding: 20px;

&nbsp;           box-shadow: 0px 0px 10px gray;

&nbsp;           border-radius: 8px;

&nbsp;       }



&nbsp;       input {

&nbsp;           padding: 8px;

&nbsp;           width: 70%;

&nbsp;       }



&nbsp;       button {

&nbsp;           padding: 8px;

&nbsp;           background: blue;

&nbsp;           color: white;

&nbsp;           border: none;

&nbsp;           cursor: pointer;

&nbsp;       }



&nbsp;       table {

&nbsp;           width: 100%;

&nbsp;           margin-top: 20px;

&nbsp;           border-collapse: collapse;

&nbsp;       }



&nbsp;       th, td {

&nbsp;           padding: 8px;

&nbsp;           border: 1px solid gray;

&nbsp;           text-align: center;

&nbsp;       }



&nbsp;       .reset-btn {

&nbsp;           background: red;

&nbsp;           margin-top: 15px;

&nbsp;       }

&nbsp;   </style>



&nbsp;   <script>

&nbsp;       function validateCandidate() {

&nbsp;           let name = document.getElementById("candidate\_name").value;



&nbsp;           if (name.trim() === "") {

&nbsp;               alert("Candidate name cannot be empty!");

&nbsp;               return false;

&nbsp;           }

&nbsp;           return true;

&nbsp;       }

&nbsp;   </script>

</head>

<body>



<div class="container">

&nbsp;   <h2>Admin Dashboard</h2>



&nbsp;   <!-- Add Candidate Form -->

&nbsp;   <form action="/add\_candidate" method="POST" onsubmit="return validateCandidate()">

&nbsp;       <input type="text" id="candidate\_name" name="candidate\_name" placeholder="Enter Candidate Name">

&nbsp;       <button type="submit">Add Candidate</button>

&nbsp;   </form>



&nbsp;   <!-- Candidate List -->

&nbsp;   <h3>Candidate Vote Count</h3>



&nbsp;   <table>

&nbsp;       <tr>

&nbsp;           <th>ID</th>

&nbsp;           <th>Name</th>

&nbsp;           <th>Votes</th>

&nbsp;       </tr>



&nbsp;       {% for candidate in candidates %}

&nbsp;       <tr>

&nbsp;           <td>{{ candidate\[0] }}</td>

&nbsp;           <td>{{ candidate\[1] }}</td>

&nbsp;           <td>{{ candidate\[2] }}</td>

&nbsp;       </tr>

&nbsp;       {% endfor %}

&nbsp;   </table>



&nbsp;   <!-- Reset Election -->

&nbsp;   <a href="/reset\_election">

&nbsp;       <button class="reset-btn">Reset Election</button>

&nbsp;   </a>



</div>



</body>

</html>





