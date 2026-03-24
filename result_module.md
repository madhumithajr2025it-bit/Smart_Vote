**Flask Backend (Result Logic)**



from flask import Flask, render\_template

import sqlite3



app = Flask(\_\_name\_\_)



\# -------------------------

\# Result Module

\# -------------------------

@app.route('/results')

def results():



&nbsp;   conn = sqlite3.connect("voting.db")

&nbsp;   cursor = conn.cursor()



&nbsp;   # 1️⃣ Retrieve candidate details + vote data

&nbsp;   cursor.execute("SELECT name, vote\_count FROM candidates")

&nbsp;   candidates = cursor.fetchall()



&nbsp;   # 2️⃣ Fetch total votes

&nbsp;   cursor.execute("SELECT SUM(vote\_count) FROM candidates")

&nbsp;   total\_votes = cursor.fetchone()\[0]



&nbsp;   if total\_votes is None:

&nbsp;       total\_votes = 0



&nbsp;   # 3️⃣ Decide winner (highest vote)

&nbsp;   cursor.execute("""

&nbsp;       SELECT name, vote\_count 

&nbsp;       FROM candidates 

&nbsp;       ORDER BY vote\_count DESC 

&nbsp;       LIMIT 1

&nbsp;   """)

&nbsp;   winner = cursor.fetchone()



&nbsp;   conn.close()



&nbsp;   return render\_template("results.html",

&nbsp;                          candidates=candidates,

&nbsp;                          total\_votes=total\_votes,

&nbsp;                          winner=winner)



**Result Display Page (HTML + CSS + JS Chart)**



<!DOCTYPE html>

<html>

<head>

&nbsp;   <title>Election Results</title>



&nbsp;   <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>



&nbsp;   <style>

&nbsp;       body {

&nbsp;           font-family: Arial;

&nbsp;           background-color: #f2f2f2;

&nbsp;       }



&nbsp;       .container {

&nbsp;           width: 700px;

&nbsp;           margin: 50px auto;

&nbsp;           background: white;

&nbsp;           padding: 20px;

&nbsp;           border-radius: 8px;

&nbsp;           box-shadow: 0px 0px 10px gray;

&nbsp;       }



&nbsp;       h2, h3 {

&nbsp;           text-align: center;

&nbsp;       }



&nbsp;       table {

&nbsp;           width: 100%;

&nbsp;           border-collapse: collapse;

&nbsp;           margin-top: 20px;

&nbsp;       }



&nbsp;       th, td {

&nbsp;           border: 1px solid gray;

&nbsp;           padding: 8px;

&nbsp;           text-align: center;

&nbsp;       }



&nbsp;       .winner {

&nbsp;           background: lightgreen;

&nbsp;           padding: 10px;

&nbsp;           margin-top: 15px;

&nbsp;           text-align: center;

&nbsp;           font-weight: bold;

&nbsp;       }

&nbsp;   </style>

</head>

<body>



<div class="container">

&nbsp;   <h2>Election Results</h2>



&nbsp;   <h3>Total Votes: {{ total\_votes }}</h3>



&nbsp;   {% if winner %}

&nbsp;   <div class="winner">

&nbsp;       🏆 Winner: {{ winner\[0] }} ({{ winner\[1] }} Votes)

&nbsp;   </div>

&nbsp;   {% endif %}



&nbsp;   <table>

&nbsp;       <tr>

&nbsp;           <th>Candidate</th>

&nbsp;           <th>Votes</th>

&nbsp;       </tr>



&nbsp;       {% for candidate in candidates %}

&nbsp;       <tr>

&nbsp;           <td>{{ candidate\[0] }}</td>

&nbsp;           <td>{{ candidate\[1] }}</td>

&nbsp;       </tr>

&nbsp;       {% endfor %}

&nbsp;   </table>



&nbsp;   <canvas id="voteChart"></canvas>

</div>



<script>

&nbsp;   const candidateNames = \[

&nbsp;       {% for candidate in candidates %}

&nbsp;           "{{ candidate\[0] }}",

&nbsp;       {% endfor %}

&nbsp;   ];



&nbsp;   const voteCounts = \[

&nbsp;       {% for candidate in candidates %}

&nbsp;           {{ candidate\[1] }},

&nbsp;       {% endfor %}

&nbsp;   ];



&nbsp;   const ctx = document.getElementById('voteChart').getContext('2d');



&nbsp;   new Chart(ctx, {

&nbsp;       type: 'bar',

&nbsp;       data: {

&nbsp;           labels: candidateNames,

&nbsp;           datasets: \[{

&nbsp;               label: 'Vote Count',

&nbsp;               data: voteCounts,

&nbsp;               backgroundColor: 'blue'

&nbsp;           }]

&nbsp;       }

&nbsp;   });

</script>



</body>

</html>





