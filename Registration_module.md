**Registration by html**

<!DOCTYPE html>

<html lang="en">

<head>

&nbsp; <meta charset="UTF-8" />

&nbsp; <meta name="viewport" content="width=device-width, initial-scale=1.0"/>

&nbsp; <title>Voter Registration</title>

&nbsp; <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700\&family=DM+Sans:wght@300;400;500\&display=swap" rel="stylesheet"/>

&nbsp; <style>

&nbsp;   \*, \*::before, \*::after { box-sizing: border-box; margin: 0; padding: 0; }



&nbsp;   :root {

&nbsp;     --ink: #0d0d0d;

&nbsp;     --paper: #f5f0e8;

&nbsp;     --accent: #c0392b;

&nbsp;     --muted: #7a7060;

&nbsp;     --border: #d4c9b0;

&nbsp;   }



&nbsp;   body {

&nbsp;     background-color: var(--paper);

&nbsp;     background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c0b090' fill-opacity='0.08'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");

&nbsp;     min-height: 100vh;

&nbsp;     display: flex;

&nbsp;     align-items: center;

&nbsp;     justify-content: center;

&nbsp;     font-family: 'DM Sans', sans-serif;

&nbsp;     padding: 2rem;

&nbsp;   }



&nbsp;   .card {

&nbsp;     background: #fff;

&nbsp;     border: 1px solid var(--border);

&nbsp;     border-radius: 2px;

&nbsp;     width: 100%;

&nbsp;     max-width: 480px;

&nbsp;     box-shadow: 8px 8px 0 var(--border);

&nbsp;     overflow: hidden;

&nbsp;     animation: slideUp 0.5s ease both;

&nbsp;   }



&nbsp;   @keyframes slideUp {

&nbsp;     from { opacity: 0; transform: translateY(24px); }

&nbsp;     to   { opacity: 1; transform: translateY(0); }

&nbsp;   }



&nbsp;   .card-header {

&nbsp;     background: var(--ink);

&nbsp;     color: #fff;

&nbsp;     padding: 2rem 2.5rem;

&nbsp;     position: relative;

&nbsp;     overflow: hidden;

&nbsp;   }



&nbsp;   .card-header::before {

&nbsp;     content: '';

&nbsp;     position: absolute;

&nbsp;     right: -20px; top: -20px;

&nbsp;     width: 140px; height: 140px;

&nbsp;     border-radius: 50%;

&nbsp;     background: var(--accent);

&nbsp;     opacity: 0.15;

&nbsp;   }



&nbsp;   .badge {

&nbsp;     font-size: 0.65rem;

&nbsp;     font-weight: 500;

&nbsp;     letter-spacing: 0.2em;

&nbsp;     text-transform: uppercase;

&nbsp;     color: var(--accent);

&nbsp;     margin-bottom: 0.5rem;

&nbsp;   }



&nbsp;   .card-header h1 {

&nbsp;     font-family: 'Playfair Display', serif;

&nbsp;     font-size: 2rem;

&nbsp;     line-height: 1.1;

&nbsp;   }



&nbsp;   .card-header p {

&nbsp;     margin-top: 0.5rem;

&nbsp;     font-size: 0.85rem;

&nbsp;     color: #aaa;

&nbsp;     font-weight: 300;

&nbsp;   }



&nbsp;   .card-body {

&nbsp;     padding: 2.5rem;

&nbsp;   }



&nbsp;   .field {

&nbsp;     margin-bottom: 1.5rem;

&nbsp;   }



&nbsp;   label {

&nbsp;     display: block;

&nbsp;     font-size: 0.75rem;

&nbsp;     font-weight: 500;

&nbsp;     letter-spacing: 0.1em;

&nbsp;     text-transform: uppercase;

&nbsp;     color: var(--muted);

&nbsp;     margin-bottom: 0.5rem;

&nbsp;   }



&nbsp;   input {

&nbsp;     width: 100%;

&nbsp;     border: 1px solid var(--border);

&nbsp;     border-radius: 2px;

&nbsp;     padding: 0.75rem 1rem;

&nbsp;     font-family: 'DM Sans', sans-serif;

&nbsp;     font-size: 0.95rem;

&nbsp;     color: var(--ink);

&nbsp;     background: var(--paper);

&nbsp;     transition: border-color 0.2s, box-shadow 0.2s;

&nbsp;     outline: none;

&nbsp;   }



&nbsp;   input:focus {

&nbsp;     border-color: var(--ink);

&nbsp;     box-shadow: 3px 3px 0 var(--ink);

&nbsp;   }



&nbsp;   input.error {

&nbsp;     border-color: var(--accent);

&nbsp;     box-shadow: 3px 3px 0 var(--accent);

&nbsp;   }



&nbsp;   .error-msg {

&nbsp;     font-size: 0.75rem;

&nbsp;     color: var(--accent);

&nbsp;     margin-top: 0.35rem;

&nbsp;     display: none;

&nbsp;   }



&nbsp;   .error-msg.show { display: block; }



&nbsp;   .strength-bar {

&nbsp;     height: 3px;

&nbsp;     background: var(--border);

&nbsp;     border-radius: 2px;

&nbsp;     margin-top: 0.5rem;

&nbsp;     overflow: hidden;

&nbsp;   }



&nbsp;   .strength-fill {

&nbsp;     height: 100%;

&nbsp;     width: 0%;

&nbsp;     border-radius: 2px;

&nbsp;     transition: width 0.3s, background 0.3s;

&nbsp;   }



&nbsp;   .strength-label {

&nbsp;     font-size: 0.7rem;

&nbsp;     color: var(--muted);

&nbsp;     margin-top: 0.25rem;

&nbsp;   }



&nbsp;   .divider {

&nbsp;     border: none;

&nbsp;     border-top: 1px solid var(--border);

&nbsp;     margin: 0.5rem 0 1.5rem;

&nbsp;   }



&nbsp;   button\[type="submit"] {

&nbsp;     width: 100%;

&nbsp;     background: var(--ink);

&nbsp;     color: #fff;

&nbsp;     border: none;

&nbsp;     border-radius: 2px;

&nbsp;     padding: 0.9rem 1rem;

&nbsp;     font-family: 'DM Sans', sans-serif;

&nbsp;     font-size: 0.9rem;

&nbsp;     font-weight: 500;

&nbsp;     letter-spacing: 0.08em;

&nbsp;     cursor: pointer;

&nbsp;     transition: transform 0.15s, box-shadow 0.15s;

&nbsp;   }



&nbsp;   button\[type="submit"]:hover {

&nbsp;     transform: translate(-2px, -2px);

&nbsp;     box-shadow: 4px 4px 0 var(--accent);

&nbsp;   }



&nbsp;   button\[type="submit"]:active {

&nbsp;     transform: translate(0, 0);

&nbsp;     box-shadow: none;

&nbsp;   }



&nbsp;   .footer-note {

&nbsp;     text-align: center;

&nbsp;     font-size: 0.75rem;

&nbsp;     color: var(--muted);

&nbsp;     margin-top: 1.25rem;

&nbsp;   }



&nbsp;   .footer-note a { color: var(--ink); font-weight: 500; text-decoration: underline; }



&nbsp;   .success-toast {

&nbsp;     display: none;

&nbsp;     background: #e9f5ee;

&nbsp;     border: 1px solid #a3d9b1;

&nbsp;     color: #2d6a4f;

&nbsp;     border-radius: 2px;

&nbsp;     padding: 0.75rem 1rem;

&nbsp;     font-size: 0.85rem;

&nbsp;     margin-bottom: 1.25rem;

&nbsp;     animation: fadeIn 0.3s ease;

&nbsp;   }



&nbsp;   .success-toast.show { display: block; }



&nbsp;   @keyframes fadeIn { from { opacity: 0 } to { opacity: 1 } }

&nbsp; </style>

</head>

<body>



<div class="card">

&nbsp; <div class="card-header">

&nbsp;   <div class="badge">🗳 Civic Portal</div>

&nbsp;   <h1>Voter Registration</h1>

&nbsp;   <p>Create your secure account to participate in elections.</p>

&nbsp; </div>



&nbsp; <div class="card-body">

&nbsp;   <div class="success-toast" id="successToast">✔ Registration submitted successfully!</div>



&nbsp;   <form id="registrationForm" novalidate action="/register" method="POST">

&nbsp;     <div class="field">

&nbsp;       <label for="name">Full Name</label>

&nbsp;       <input type="text" id="name" name="name" placeholder="e.g. Priya Sharma" autocomplete="name"/>

&nbsp;       <div class="error-msg" id="nameErr">Name is required.</div>

&nbsp;     </div>



&nbsp;     <div class="field">

&nbsp;       <label for="voter\_id">Voter ID</label>

&nbsp;       <input type="text" id="voter\_id" name="voter\_id" placeholder="e.g. MH/001/2024" autocomplete="off"/>

&nbsp;       <div class="error-msg" id="idErr">Voter ID is required.</div>

&nbsp;     </div>



&nbsp;     <hr class="divider"/>



&nbsp;     <div class="field">

&nbsp;       <label for="password">Password</label>

&nbsp;       <input type="password" id="password" name="password" placeholder="Minimum 8 characters"/>

&nbsp;       <div class="strength-bar"><div class="strength-fill" id="strengthFill"></div></div>

&nbsp;       <div class="strength-label" id="strengthLabel"></div>

&nbsp;       <div class="error-msg" id="passErr">Password must be at least 8 characters.</div>

&nbsp;     </div>



&nbsp;     <div class="field">

&nbsp;       <label for="confirm\_password">Confirm Password</label>

&nbsp;       <input type="password" id="confirm\_password" name="confirm\_password" placeholder="Re-enter password"/>

&nbsp;       <div class="error-msg" id="confirmErr">Passwords do not match.</div>

&nbsp;     </div>



&nbsp;     <button type="submit">Register as Voter →</button>

&nbsp;     <p class="footer-note">Already registered? <a href="/login">Sign in here</a></p>

&nbsp;   </form>

&nbsp; </div>

</div>



<script src="validation.js"></script>

</body>

</html>



**Validation by js**

// ============================================================

//  validation.js — Voter Registration Form Validation

// ============================================================



(function () {

&nbsp; "use strict";



&nbsp; /\* ── DOM refs ─────────────────────────────────────────── \*/

&nbsp; const form        = document.getElementById("registrationForm");

&nbsp; const nameInput   = document.getElementById("name");

&nbsp; const idInput     = document.getElementById("voter\_id");

&nbsp; const passInput   = document.getElementById("password");

&nbsp; const confInput   = document.getElementById("confirm\_password");



&nbsp; const nameErr   = document.getElementById("nameErr");

&nbsp; const idErr     = document.getElementById("idErr");

&nbsp; const passErr   = document.getElementById("passErr");

&nbsp; const confirmErr= document.getElementById("confirmErr");



&nbsp; const strengthFill  = document.getElementById("strengthFill");

&nbsp; const strengthLabel = document.getElementById("strengthLabel");

&nbsp; const successToast  = document.getElementById("successToast");



&nbsp; /\* ── Helpers ──────────────────────────────────────────── \*/

&nbsp; function showError(input, msgEl, message) {

&nbsp;   input.classList.add("error");

&nbsp;   msgEl.textContent = message;

&nbsp;   msgEl.classList.add("show");

&nbsp; }



&nbsp; function clearError(input, msgEl) {

&nbsp;   input.classList.remove("error");

&nbsp;   msgEl.classList.remove("show");

&nbsp; }



&nbsp; /\* ── Password Strength ────────────────────────────────── \*/

&nbsp; function getStrength(pwd) {

&nbsp;   let score = 0;

&nbsp;   if (pwd.length >= 8)  score++;

&nbsp;   if (pwd.length >= 12) score++;

&nbsp;   if (/\[A-Z]/.test(pwd)) score++;

&nbsp;   if (/\[0-9]/.test(pwd)) score++;

&nbsp;   if (/\[^A-Za-z0-9]/.test(pwd)) score++;

&nbsp;   return score; // 0–5

&nbsp; }



&nbsp; const strengthMap = \[

&nbsp;   { label: "",          color: "transparent", pct: 0   },

&nbsp;   { label: "Very Weak", color: "#e74c3c",     pct: 20  },

&nbsp;   { label: "Weak",      color: "#e67e22",     pct: 40  },

&nbsp;   { label: "Fair",      color: "#f1c40f",     pct: 60  },

&nbsp;   { label: "Strong",    color: "#27ae60",     pct: 80  },

&nbsp;   { label: "Very Strong",color:"#1a8a4a",     pct: 100 },

&nbsp; ];



&nbsp; passInput.addEventListener("input", function () {

&nbsp;   const score = getStrength(this.value);

&nbsp;   const s = strengthMap\[score];

&nbsp;   strengthFill.style.width      = s.pct + "%";

&nbsp;   strengthFill.style.background = s.color;

&nbsp;   strengthLabel.textContent     = s.label;

&nbsp;   // live clear error while typing

&nbsp;   if (this.value.length >= 8) clearError(passInput, passErr);

&nbsp; });



&nbsp; /\* ── Individual Field Validators ─────────────────────── \*/

&nbsp; function validateName() {

&nbsp;   const val = nameInput.value.trim();

&nbsp;   if (!val) {

&nbsp;     showError(nameInput, nameErr, "Full name is required.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   if (val.length < 2) {

&nbsp;     showError(nameInput, nameErr, "Name must be at least 2 characters.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   if (!/^\[A-Za-z\\s.'-]+$/.test(val)) {

&nbsp;     showError(nameInput, nameErr, "Name contains invalid characters.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   clearError(nameInput, nameErr);

&nbsp;   return true;

&nbsp; }



&nbsp; function validateVoterID() {

&nbsp;   const val = idInput.value.trim();

&nbsp;   if (!val) {

&nbsp;     showError(idInput, idErr, "Voter ID is required.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   if (val.length < 5) {

&nbsp;     showError(idInput, idErr, "Voter ID seems too short.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   clearError(idInput, idErr);

&nbsp;   return true;

&nbsp; }



&nbsp; function validatePassword() {

&nbsp;   const val = passInput.value;

&nbsp;   if (!val) {

&nbsp;     showError(passInput, passErr, "Password is required.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   if (val.length < 8) {

&nbsp;     showError(passInput, passErr, "Password must be at least 8 characters.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   clearError(passInput, passErr);

&nbsp;   return true;

&nbsp; }



&nbsp; function validateConfirm() {

&nbsp;   if (confInput.value !== passInput.value) {

&nbsp;     showError(confInput, confirmErr, "Passwords do not match.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   if (!confInput.value) {

&nbsp;     showError(confInput, confirmErr, "Please confirm your password.");

&nbsp;     return false;

&nbsp;   }

&nbsp;   clearError(confInput, confirmErr);

&nbsp;   return true;

&nbsp; }



&nbsp; /\* ── Live blur validation ─────────────────────────────── \*/

&nbsp; nameInput.addEventListener("blur",  validateName);

&nbsp; idInput.addEventListener("blur",    validateVoterID);

&nbsp; passInput.addEventListener("blur",  validatePassword);

&nbsp; confInput.addEventListener("blur",  validateConfirm);



&nbsp; /\* ── Form Submit ──────────────────────────────────────── \*/

&nbsp; form.addEventListener("submit", function (e) {

&nbsp;   e.preventDefault();



&nbsp;   const valid =

&nbsp;     validateName()     \&

&nbsp;     validateVoterID()  \&

&nbsp;     validatePassword() \&

&nbsp;     validateConfirm();   // all run (no short-circuit)



&nbsp;   if (!valid) return;



&nbsp;   // Show success toast (remove this block when using real backend)

&nbsp;   successToast.classList.add("show");

&nbsp;   form.reset();

&nbsp;   strengthFill.style.width = "0%";

&nbsp;   strengthLabel.textContent = "";

&nbsp;   setTimeout(() => successToast.classList.remove("show"), 4000);



&nbsp;   // For real backend submission, replace the lines above with:

&nbsp;   // form.submit();

&nbsp;   //  — OR —

&nbsp;   // submitViaFetch();

&nbsp; });



&nbsp; /\* ── Optional: Fetch-based AJAX submission ────────────── \*/

&nbsp; async function submitViaFetch() {

&nbsp;   const payload = {

&nbsp;     name:     nameInput.value.trim(),

&nbsp;     voter\_id: idInput.value.trim(),

&nbsp;     password: passInput.value,

&nbsp;   };



&nbsp;   try {

&nbsp;     const res  = await fetch("/register", {

&nbsp;       method:  "POST",

&nbsp;       headers: { "Content-Type": "application/json" },

&nbsp;       body:    JSON.stringify(payload),

&nbsp;     });

&nbsp;     const data = await res.json();



&nbsp;     if (res.ok) {

&nbsp;       successToast.textContent = data.message || "Registration successful!";

&nbsp;       successToast.classList.add("show");

&nbsp;       form.reset();

&nbsp;     } else {

&nbsp;       // Surface server-side errors (e.g. duplicate voter ID)

&nbsp;       if (data.field === "voter\_id") {

&nbsp;         showError(idInput, idErr, data.message || "Voter ID already registered.");

&nbsp;       } else {

&nbsp;         alert(data.message || "Registration failed. Please try again.");

&nbsp;       }

&nbsp;     }

&nbsp;   } catch (err) {

&nbsp;     alert("Network error. Please check your connection.");

&nbsp;     console.error(err);

&nbsp;   }

&nbsp; }

})();



**app.py**

\#============================================================

\#  app.py — Flask Backend: Voter Registration

\# ============================================================



from flask import Flask, request, jsonify, render\_template\_string

import sqlite3

import hashlib

import os

import re



app = Flask(\_\_name\_\_)



\# ── Database path ────────────────────────────────────────────

DB\_PATH = "voters.db"





\# ── Initialize DB on startup ─────────────────────────────────

def init\_db():

&nbsp;   """Create tables if they don't exist."""

&nbsp;   with sqlite3.connect(DB\_PATH) as conn:

&nbsp;       conn.execute("""

&nbsp;           CREATE TABLE IF NOT EXISTS voters (

&nbsp;               id          INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;               name        TEXT    NOT NULL,

&nbsp;               voter\_id    TEXT    NOT NULL UNIQUE,

&nbsp;               password    TEXT    NOT NULL,

&nbsp;               has\_voted   INTEGER NOT NULL DEFAULT 0,

&nbsp;               created\_at  DATETIME DEFAULT CURRENT\_TIMESTAMP

&nbsp;           )

&nbsp;       """)

&nbsp;       conn.commit()





\# ── Password hashing ─────────────────────────────────────────

def hash\_password(password: str, salt: str = None) -> tuple\[str, str]:

&nbsp;   """

&nbsp;   Returns (hashed\_password, salt).

&nbsp;   Uses SHA-256 with a random salt.

&nbsp;   For production, prefer bcrypt or argon2 instead.

&nbsp;   """

&nbsp;   if salt is None:

&nbsp;       salt = os.urandom(32).hex()          # 64-char hex salt

&nbsp;   hashed = hashlib.sha256((salt + password).encode()).hexdigest()

&nbsp;   return hashed, salt





\# ── Input validation helpers ─────────────────────────────────

def validate\_input(name: str, voter\_id: str, password: str) -> list\[str]:

&nbsp;   errors = \[]



&nbsp;   if not name or len(name.strip()) < 2:

&nbsp;       errors.append("Name must be at least 2 characters.")

&nbsp;   if not re.match(r"^\[A-Za-z\\s.'-]+$", name.strip()):

&nbsp;       errors.append("Name contains invalid characters.")



&nbsp;   if not voter\_id or len(voter\_id.strip()) < 5:

&nbsp;       errors.append("Voter ID must be at least 5 characters.")



&nbsp;   if not password or len(password) < 8:

&nbsp;       errors.append("Password must be at least 8 characters.")



&nbsp;   return errors





\# ── Routes ───────────────────────────────────────────────────

@app.route("/", methods=\["GET"])

def index():

&nbsp;   """Serve the registration form (for demo; in prod serve statically)."""

&nbsp;   with open("registration\_form.html", encoding="utf-8") as f:

&nbsp;       return f.read()





@app.route("/register", methods=\["POST"])

def register():

&nbsp;   """

&nbsp;   Accept JSON or form-encoded data.

&nbsp;   Returns JSON response.

&nbsp;   """

&nbsp;   # -- Parse incoming data (supports both JSON and form POST) --

&nbsp;   if request.is\_json:

&nbsp;       data = request.get\_json(silent=True) or {}

&nbsp;   else:

&nbsp;       data = request.form



&nbsp;   name     = (data.get("name", "") or "").strip()

&nbsp;   voter\_id = (data.get("voter\_id", "") or "").strip().upper()

&nbsp;   password = data.get("password", "") or ""



&nbsp;   # -- Validate inputs --

&nbsp;   errors = validate\_input(name, voter\_id, password)

&nbsp;   if errors:

&nbsp;       return jsonify({"success": False, "message": errors\[0]}), 400



&nbsp;   # -- Check for duplicate Voter ID --

&nbsp;   with sqlite3.connect(DB\_PATH) as conn:

&nbsp;       cursor = conn.execute(

&nbsp;           "SELECT id FROM voters WHERE voter\_id = ?", (voter\_id,)

&nbsp;       )

&nbsp;       if cursor.fetchone():

&nbsp;           return jsonify({

&nbsp;               "success": False,

&nbsp;               "field":   "voter\_id",

&nbsp;               "message": "This Voter ID is already registered."

&nbsp;           }), 409   # 409 Conflict



&nbsp;   # -- Hash the password --

&nbsp;   hashed\_pw, salt = hash\_password(password)

&nbsp;   stored\_hash = f"{salt}:{hashed\_pw}"   # store as "salt:hash" in one field



&nbsp;   # -- Insert into database --

&nbsp;   try:

&nbsp;       with sqlite3.connect(DB\_PATH) as conn:

&nbsp;           conn.execute(

&nbsp;               """

&nbsp;               INSERT INTO voters (name, voter\_id, password, has\_voted)

&nbsp;               VALUES (?, ?, ?, 0)

&nbsp;               """,

&nbsp;               (name, voter\_id, stored\_hash)

&nbsp;           )

&nbsp;           conn.commit()

&nbsp;   except sqlite3.IntegrityError:

&nbsp;       # Race-condition guard (duplicate voter\_id inserted between check \& write)

&nbsp;       return jsonify({

&nbsp;           "success": False,

&nbsp;           "field":   "voter\_id",

&nbsp;           "message": "This Voter ID is already registered."

&nbsp;       }), 409



&nbsp;   return jsonify({

&nbsp;       "success": True,

&nbsp;       "message": f"Voter '{name}' registered successfully."

&nbsp;   }), 201





@app.route("/voters", methods=\["GET"])

def list\_voters():

&nbsp;   """

&nbsp;   Dev/admin endpoint: list all registered voters (no passwords).

&nbsp;   Remove or protect with auth in production!

&nbsp;   """

&nbsp;   with sqlite3.connect(DB\_PATH) as conn:

&nbsp;       conn.row\_factory = sqlite3.Row

&nbsp;       rows = conn.execute(

&nbsp;           "SELECT id, name, voter\_id, has\_voted, created\_at FROM voters"

&nbsp;       ).fetchall()



&nbsp;   voters = \[dict(row) for row in rows]

&nbsp;   return jsonify({"count": len(voters), "voters": voters}), 200





\# ── Entry point ───────────────────────────────────────────────

if \_\_name\_\_ == "\_\_main\_\_":

&nbsp;   init\_db()

&nbsp;   print("✔ Database initialized:", DB\_PATH)

&nbsp;   print("✔ Starting Flask server at http://127.0.0.1:5000")

&nbsp;   app.run(debug=True, port=5000)



**Database.py**

\# ============================================================

\#  database.py — Database Helper Module

\# ============================================================

\#

\#  Standalone module that can be imported by app.py or any

\#  other Flask blueprint/route file.

\#

\#  Usage:

\#      from database import init\_db, add\_voter, voter\_exists,

\#                           get\_voter, mark\_voted, list\_voters



import sqlite3

import hashlib

import os



DB\_PATH = "voters.db"





\# ── Setup ─────────────────────────────────────────────────────

def get\_connection() -> sqlite3.Connection:

&nbsp;   """Return a connection with Row factory for dict-like access."""

&nbsp;   conn = sqlite3.connect(DB\_PATH)

&nbsp;   conn.row\_factory = sqlite3.Row

&nbsp;   return conn





def init\_db():

&nbsp;   """Create all required tables."""

&nbsp;   with get\_connection() as conn:

&nbsp;       conn.executescript("""

&nbsp;           CREATE TABLE IF NOT EXISTS voters (

&nbsp;               id          INTEGER  PRIMARY KEY AUTOINCREMENT,

&nbsp;               name        TEXT     NOT NULL,

&nbsp;               voter\_id    TEXT     NOT NULL UNIQUE,

&nbsp;               password    TEXT     NOT NULL,

&nbsp;               has\_voted   INTEGER  NOT NULL DEFAULT 0,

&nbsp;               created\_at  DATETIME DEFAULT CURRENT\_TIMESTAMP

&nbsp;           );



&nbsp;           CREATE UNIQUE INDEX IF NOT EXISTS idx\_voter\_id

&nbsp;               ON voters(voter\_id);



&nbsp;           CREATE TABLE IF NOT EXISTS vote\_audit (

&nbsp;               id          INTEGER  PRIMARY KEY AUTOINCREMENT,

&nbsp;               voter\_id    TEXT     NOT NULL,

&nbsp;               voted\_at    DATETIME DEFAULT CURRENT\_TIMESTAMP,

&nbsp;               FOREIGN KEY (voter\_id) REFERENCES voters(voter\_id)

&nbsp;           );

&nbsp;       """)

&nbsp;       conn.commit()

&nbsp;   print(f"\[DB] Tables ready in '{DB\_PATH}'")





\# ── Password utilities ────────────────────────────────────────

def hash\_password(password: str, salt: str = None) -> tuple\[str, str]:

&nbsp;   """

&nbsp;   Hash a password with a random salt using SHA-256.

&nbsp;   Returns (hashed\_string, salt).



&nbsp;   ⚠️  For production, replace with bcrypt or argon2:

&nbsp;        pip install bcrypt

&nbsp;        hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())

&nbsp;   """

&nbsp;   if salt is None:

&nbsp;       salt = os.urandom(32).hex()

&nbsp;   hashed = hashlib.sha256((salt + password).encode()).hexdigest()

&nbsp;   return hashed, salt





def verify\_password(plain: str, stored: str) -> bool:

&nbsp;   """Verify plain-text password against stored 'salt:hash'."""

&nbsp;   try:

&nbsp;       salt, expected\_hash = stored.split(":", 1)

&nbsp;       actual\_hash, \_ = hash\_password(plain, salt)

&nbsp;       return actual\_hash == expected\_hash

&nbsp;   except ValueError:

&nbsp;       return False





\# ── CRUD operations ───────────────────────────────────────────

def voter\_exists(voter\_id: str) -> bool:

&nbsp;   """Return True if voter\_id is already in the database."""

&nbsp;   with get\_connection() as conn:

&nbsp;       row = conn.execute(

&nbsp;           "SELECT 1 FROM voters WHERE voter\_id = ?", (voter\_id,)

&nbsp;       ).fetchone()

&nbsp;   return row is not None





def add\_voter(name: str, voter\_id: str, password: str) -> dict:

&nbsp;   """

&nbsp;   Hash password and insert a new voter record.

&nbsp;   Returns inserted voter data or raises on failure.

&nbsp;   """

&nbsp;   hashed, salt = hash\_password(password)

&nbsp;   stored\_password = f"{salt}:{hashed}"



&nbsp;   with get\_connection() as conn:

&nbsp;       cursor = conn.execute(

&nbsp;           """

&nbsp;           INSERT INTO voters (name, voter\_id, password, has\_voted)

&nbsp;           VALUES (?, ?, ?, 0)

&nbsp;           """,

&nbsp;           (name, voter\_id.upper(), stored\_password)

&nbsp;       )

&nbsp;       conn.commit()

&nbsp;       new\_id = cursor.lastrowid



&nbsp;   return {

&nbsp;       "id":       new\_id,

&nbsp;       "name":     name,

&nbsp;       "voter\_id": voter\_id.upper(),

&nbsp;       "has\_voted": False,

&nbsp;   }





def get\_voter(voter\_id: str) -> dict | None:

&nbsp;   """Fetch voter row by voter\_id. Returns None if not found."""

&nbsp;   with get\_connection() as conn:

&nbsp;       row = conn.execute(

&nbsp;           "SELECT \* FROM voters WHERE voter\_id = ?", (voter\_id.upper(),)

&nbsp;       ).fetchone()

&nbsp;   return dict(row) if row else None





def mark\_voted(voter\_id: str) -> bool:

&nbsp;   """

&nbsp;   Set has\_voted = 1 and write an audit log entry.

&nbsp;   Returns True on success, False if voter not found.

&nbsp;   """

&nbsp;   if not voter\_exists(voter\_id):

&nbsp;       return False



&nbsp;   with get\_connection() as conn:

&nbsp;       conn.execute(

&nbsp;           "UPDATE voters SET has\_voted = 1 WHERE voter\_id = ?",

&nbsp;           (voter\_id.upper(),)

&nbsp;       )

&nbsp;       conn.execute(

&nbsp;           "INSERT INTO vote\_audit (voter\_id) VALUES (?)",

&nbsp;           (voter\_id.upper(),)

&nbsp;       )

&nbsp;       conn.commit()

&nbsp;   return True





def list\_voters(include\_voted: bool = True) -> list\[dict]:

&nbsp;   """Return all voters. Optionally filter to only non-voters."""

&nbsp;   query = "SELECT id, name, voter\_id, has\_voted, created\_at FROM voters"

&nbsp;   params = ()

&nbsp;   if not include\_voted:

&nbsp;       query += " WHERE has\_voted = 0"



&nbsp;   with get\_connection() as conn:

&nbsp;       rows = conn.execute(query, params).fetchall()

&nbsp;   return \[dict(r) for r in rows]





\# ── Standalone test ───────────────────────────────────────────

if \_\_name\_\_ == "\_\_main\_\_":

&nbsp;   init\_db()



&nbsp;   # Add a test voter

&nbsp;   if not voter\_exists("TEST/001"):

&nbsp;       v = add\_voter("Test User", "TEST/001", "securePass1!")

&nbsp;       print("Added:", v)



&nbsp;   # Verify password

&nbsp;   voter = get\_voter("TEST/001")

&nbsp;   print("Password OK:", verify\_password("securePass1!", voter\["password"]))

&nbsp;   print("Wrong PW:  ", verify\_password("wrongpass",    voter\["password"]))



&nbsp;   # Mark as voted

&nbsp;   print("Mark voted:", mark\_voted("TEST/001"))



&nbsp;   # List all

&nbsp;   print("All voters:", list\_voters())



**Schema.sql**

-- ============================================================

--  schema.sql — Voter Registration Database Schema

-- ============================================================



-- Drop existing tables for fresh setup (comment out in production)

DROP TABLE IF EXISTS voters;



-- ── Main voters table ────────────────────────────────────────

CREATE TABLE IF NOT EXISTS voters (

&nbsp;   id          INTEGER  PRIMARY KEY AUTOINCREMENT,  -- Auto PK

&nbsp;   name        TEXT     NOT NULL,                   -- Full name

&nbsp;   voter\_id    TEXT     NOT NULL UNIQUE,            -- Unique Voter ID (e.g. MH/001/2024)

&nbsp;   password    TEXT     NOT NULL,                   -- "salt:sha256hash" string

&nbsp;   has\_voted   INTEGER  NOT NULL DEFAULT 0,         -- 0 = not voted, 1 = voted

&nbsp;   created\_at  DATETIME DEFAULT CURRENT\_TIMESTAMP   -- Registration timestamp

);



-- ── Index for fast voter\_id lookups ─────────────────────────

CREATE UNIQUE INDEX IF NOT EXISTS idx\_voter\_id ON voters(voter\_id);



-- ── Optional: audit log table ────────────────────────────────

CREATE TABLE IF NOT EXISTS vote\_audit (

&nbsp;   id          INTEGER  PRIMARY KEY AUTOINCREMENT,

&nbsp;   voter\_id    TEXT     NOT NULL,

&nbsp;   voted\_at    DATETIME DEFAULT CURRENT\_TIMESTAMP,

&nbsp;   FOREIGN KEY (voter\_id) REFERENCES voters(voter\_id)

);

