**Database Structure**



import sqlite3



def create\_db():

&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # Users table

&nbsp;   cursor.execute("""

&nbsp;   CREATE TABLE IF NOT EXISTS users (

&nbsp;       id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;       username TEXT UNIQUE NOT NULL,

&nbsp;       has\_voted BOOLEAN DEFAULT 0

&nbsp;   )

&nbsp;   """)



&nbsp;   # Candidates table

&nbsp;   cursor.execute("""

&nbsp;   CREATE TABLE IF NOT EXISTS candidates (

&nbsp;       id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;       name TEXT NOT NULL,

&nbsp;       vote\_count INTEGER DEFAULT 0

&nbsp;   )

&nbsp;   """)



&nbsp;   # Votes table

&nbsp;   cursor.execute("""

&nbsp;   CREATE TABLE IF NOT EXISTS votes (

&nbsp;       id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;       user\_id INTEGER,

&nbsp;       candidate\_id INTEGER,

&nbsp;       FOREIGN KEY(user\_id) REFERENCES users(id),

&nbsp;       FOREIGN KEY(candidate\_id) REFERENCES candidates(id)

&nbsp;   )

&nbsp;   """)



&nbsp;   conn.commit()

&nbsp;   conn.close()



if \_\_name\_\_ == "\_\_main\_\_":

&nbsp;   create\_db()



**Flask Backend (Voting Logic)**



from flask import Flask, render\_template, request, redirect, session

import sqlite3



app = Flask(\_\_name\_\_)

app.secret\_key = "secretkey"



\# Dummy login for testing

@app.route('/login/<username>')

def login(username):

&nbsp;   session\['username'] = username

&nbsp;   return redirect('/vote')





\# Display Candidates

@app.route('/vote')

def vote\_page():



&nbsp;   if 'username' not in session:

&nbsp;       return "Please login first"



&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   cursor.execute("SELECT \* FROM candidates")

&nbsp;   candidates = cursor.fetchall()



&nbsp;   conn.close()



&nbsp;   return render\_template("vote.html", candidates=candidates)





\# Submit Vote

@app.route('/submit\_vote', methods=\['POST'])

def submit\_vote():



&nbsp;   if 'username' not in session:

&nbsp;       return "Please login first"



&nbsp;   selected\_candidate = request.form.get("candidate")



&nbsp;   if not selected\_candidate:

&nbsp;       return "No candidate selected"



&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # Get user details

&nbsp;   cursor.execute("SELECT id, has\_voted FROM users WHERE username=?",

&nbsp;                  (session\['username'],))

&nbsp;   user = cursor.fetchone()



&nbsp;   if user\[1] == 1:

&nbsp;       conn.close()

&nbsp;       return "You have already voted!"



&nbsp;   user\_id = user\[0]

&nbsp;   candidate\_id = selected\_candidate



&nbsp;   # 1️⃣ Record vote

&nbsp;   cursor.execute("INSERT INTO votes (user\_id, candidate\_id) VALUES (?, ?)",

&nbsp;                  (user\_id, candidate\_id))



&nbsp;   # 2️⃣ Update candidate vote count

&nbsp;   cursor.execute("""

&nbsp;       UPDATE candidates

&nbsp;       SET vote\_count = vote\_count + 1

&nbsp;       WHERE id = ?

&nbsp;   """, (candidate\_id,))



&nbsp;   # 3️⃣ Update voter status

&nbsp;   cursor.execute("""

&nbsp;       UPDATE users

&nbsp;       SET has\_voted = 1

&nbsp;       WHERE id = ?

&nbsp;   """, (user\_id,))



&nbsp;   conn.commit()

&nbsp;   conn.close()



&nbsp;   return "Vote Submitted Successfully!"





if \_\_name\_\_ == "\_\_main\_\_":

&nbsp;   app.run(debug=True)



**Voting Page (HTML + CSS + JS)**



<!DOCTYPE html>

<html>

<head>

&nbsp;   <title>Vote</title>

&nbsp;   <style>

&nbsp;       body {

&nbsp;           font-family: Arial;

&nbsp;           background-color: #f4f4f4;

&nbsp;       }

&nbsp;       .box {

&nbsp;           width: 400px;

&nbsp;           margin: 100px auto;

&nbsp;           padding: 20px;

&nbsp;           background: white;

&nbsp;           box-shadow: 0px 0px 10px gray;

&nbsp;           border-radius: 8px;

&nbsp;       }

&nbsp;       button {

&nbsp;           margin-top: 15px;

&nbsp;           padding: 10px;

&nbsp;           width: 100%;

&nbsp;           background: green;

&nbsp;           color: white;

&nbsp;           border: none;

&nbsp;       }

&nbsp;   </style>



&nbsp;   <script>

&nbsp;       function validateVote() {

&nbsp;           let options = document.getElementsByName("candidate");

&nbsp;           let selected = false;



&nbsp;           for (let i = 0; i < options.length; i++) {

&nbsp;               if (options\[i].checked) {

&nbsp;                   selected = true;

&nbsp;                   break;

&nbsp;               }

&nbsp;           }



&nbsp;           if (!selected) {

&nbsp;               alert("Please select one candidate before submitting!");

&nbsp;               return false;

&nbsp;           }

&nbsp;           return true;

&nbsp;       }

&nbsp;   </script>

</head>

<body>



<div class="box">

&nbsp;   <h2>Select Candidate</h2>



&nbsp;   <form action="/submit\_vote" method="POST" onsubmit="return validateVote()">



&nbsp;       {% for candidate in candidates %}

&nbsp;           <input type="radio" name="candidate" value="{{ candidate\[0] }}">

&nbsp;           {{ candidate\[1] }} <br>

&nbsp;       {% endfor %}



&nbsp;       <button type="submit">Submit Vote</button>

&nbsp;   </form>

</div>



</body>

</html>



**Insert Sample Data**



import sqlite3



conn = sqlite3.connect("voting.db")

cursor = conn.cursor()



\# Add users

cursor.execute("INSERT INTO users (username) VALUES ('madhumitha')")

cursor.execute("INSERT INTO users (username) VALUES ('user2')")



\# Add candidates

cursor.execute("INSERT INTO candidates (name) VALUES ('Candidate A')")

cursor.execute("INSERT INTO candidates (name) VALUES ('Candidate B')")

cursor.execute("INSERT INTO candidates (name) VALUES ('Candidate C')")



conn.commit()

conn.close()



print("Sample Data Inserted")





