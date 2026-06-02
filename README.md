File :- App.py

from flask import Flask, render_template, request, redirect, url_for, session
import sqlite3
import os
from werkzeug.utils import secure_filename
from datetime import datetime

app = Flask(__name__)
app.secret_key = "secretkey"

UPLOAD_FOLDER = 'static/uploads'
app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER

# ---------------- DATABASE INIT ---------------- #

def init_db():
    conn = sqlite3.connect('students.db')
    cursor = conn.cursor()

    # User Table
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS students (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE,
            password TEXT
        )
    ''')

    # Student Records Table
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS student_records (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT,
            roll_no TEXT,
            course TEXT,
            year TEXT,
            sub1 INTEGER,
            sub2 INTEGER,
            sub3 INTEGER,
            total INTEGER,
            percentage REAL,
            cgpa REAL,
            grade TEXT
        )
    ''')

    # Achievements Table (NEW)
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS achievements (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            student_id INTEGER,
            title TEXT,
            filename TEXT,
            FOREIGN KEY(student_id) REFERENCES student_records(id)
        )
    ''')

    # Default Login
    cursor.execute("INSERT OR IGNORE INTO students (id, username, password) VALUES (1, 'admin', '1234')")

    conn.commit()
    conn.close()

init_db()

# ---------------- LOGIN ---------------- #

@app.route('/')
def home():
    return render_template('login.html')

@app.route('/login', methods=['POST'])
def login():
    username = request.form['username']
    password = request.form['password']

    conn = sqlite3.connect('students.db')
    cursor = conn.cursor()

    cursor.execute("SELECT * FROM students WHERE username=? AND password=?", (username, password))
    user = cursor.fetchone()

    conn.close()

    if user:
        session['user'] = username
        return redirect(url_for('dashboard'))
    else:
        return "Invalid Login"

@app.route('/logout')
def logout():
    session.pop('user', None)
    return redirect(url_for('home'))

# ---------------- DASHBOARD ---------------- #

@app.route('/dashboard')
def dashboard():
    if 'user' not in session:
        return redirect(url_for('home'))

    conn = sqlite3.connect('students.db')
    cursor = conn.cursor()

    # Student Records
    cursor.execute("SELECT * FROM student_records")
    records = cursor.fetchall()

    # Analytics
    cursor.execute("SELECT COUNT(*) FROM student_records")
    total_students = cursor.fetchone()[0]

    cursor.execute("SELECT AVG(percentage) FROM student_records")
    avg_percentage = cursor.fetchone()[0]
    avg_percentage = round(avg_percentage, 2) if avg_percentage else 0

    cursor.execute("SELECT MAX(percentage) FROM student_records")
    highest_percentage = cursor.fetchone()[0]
    highest_percentage = round(highest_percentage, 2) if highest_percentage else 0

    cursor.execute("SELECT AVG(cgpa) FROM student_records")
    avg_cgpa = cursor.fetchone()[0]
    avg_cgpa = round(avg_cgpa, 2) if avg_cgpa else 0

    # Graph Data
    cursor.execute("SELECT name, percentage FROM student_records")
    data = cursor.fetchall()

    student_names = [row[0] for row in data]
    student_percentages = [row[1] for row in data]

    # Achievements
    cursor.execute("SELECT * FROM achievements")
    achievements = cursor.fetchall()

    conn.close()

    return render_template(
        'dashboard.html',
        user=session['user'],
        records=records,
        total_students=total_students,
        avg_percentage=avg_percentage,
        highest_percentage=highest_percentage,
        avg_cgpa=avg_cgpa,
        student_names=student_names,
        student_percentages=student_percentages,
        achievements=achievements
    )

# ---------------- ADD STUDENT ---------------- #

@app.route('/add_student', methods=['POST'])
def add_student():
    if 'user' not in session:
        return redirect(url_for('home'))

    name = request.form['name']
    roll_no = request.form['roll_no']
    course = request.form['course']
    year = request.form['year']

    sub1 = int(request.form['sub1'])
    sub2 = int(request.form['sub2'])
    sub3 = int(request.form['sub3'])

    total = sub1 + sub2 + sub3
    percentage = total / 3
    cgpa = round(percentage / 9.5, 2)

    if percentage >= 80:
        grade = "A"
    elif percentage >= 60:
        grade = "B"
    else:
        grade = "C"

    conn = sqlite3.connect('students.db')
    cursor = conn.cursor()

    cursor.execute('''
        INSERT INTO student_records 
        (name, roll_no, course, year, sub1, sub2, sub3, total, percentage, cgpa, grade)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    ''', (name, roll_no, course, year, sub1, sub2, sub3, total, percentage, cgpa, grade))

    conn.commit()
    conn.close()

    return redirect(url_for('dashboard'))

# ---------------- DELETE STUDENT ---------------- #

@app.route('/delete/<int:id>')
def delete(id):
    if 'user' not in session:
        return redirect(url_for('home'))

    conn = sqlite3.connect('students.db')
    cursor = conn.cursor()

    cursor.execute("DELETE FROM student_records WHERE id=?", (id,))
    conn.commit()
    conn.close()

    return redirect(url_for('dashboard'))

# ---------------- CERTIFICATE ---------------- #

@app.route('/certificate/<int:id>')
def certificate(id):
    if 'user' not in session:
        return redirect(url_for('home'))

    conn = sqlite3.connect('students.db')
    cursor = conn.cursor()

    cursor.execute("SELECT * FROM student_records WHERE id=?", (id,))
    record = cursor.fetchone()

    conn.close()

    if record:
        return render_template(
            "certificate.html",
            record=record,
            date=datetime.now().strftime("%d-%m-%Y")
        )
    else:
        return "Student Not Found"

# ---------------- UPLOAD ACHIEVEMENT ---------------- #

@app.route('/upload/<int:student_id>', methods=['POST'])
def upload(student_id):
    if 'user' not in session:
        return redirect(url_for('home'))

    title = request.form['title']
    file = request.files['file']

    if file:
        filename = secure_filename(file.filename)
        filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
        file.save(filepath)

        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()

        cursor.execute(
            "INSERT INTO achievements (student_id, title, filename) VALUES (?, ?, ?)",
            (student_id, title, filename)
        )

        conn.commit()
        conn.close()

    return redirect(url_for('dashboard'))

# ---------------- RUN ---------------- #

if __name__ == '__main__':
    app.run(debug=True) 

< > Login .Html :-
<!DOCTYPE html>
<html>
<head>
    <title>Login - Student ERP</title>
    <style>

        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea, #764ba2);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .login-box {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            padding: 40px;
            border-radius: 15px;
            width: 320px;
            text-align: center;
            color: white;
            box-shadow: 0 8px 32px rgba(0,0,0,0.2);
        }

        .login-box h2 {
            margin-bottom: 20px;
        }

        .login-box input {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border: none;
            border-radius: 8px;
            outline: none;
        }

        .login-box button {
            width: 100%;
            padding: 10px;
            border: none;
            border-radius: 8px;
            background: #ff7eb3;
            color: white;
            font-size: 16px;
            cursor: pointer;
            transition: 0.3s;
        }

        .login-box button:hover {
            background: #ff4f91;
            transform: scale(1.05);
        }

    </style>
</head>
<body>

    <div class="login-box">
        <h2>Student ERP Login</h2>

        <form method="POST" action="/login">
            <input type="text" name="username" placeholder="Username" required>
            <input type="password" name="password" placeholder="Password" required>
            <button type="submit">Login</button>
        </form>
    </div>

</body>
</html>

 < > Dashboard. Html :-
<!DOCTYPE html>
<html>
<head>
<title>Student ERP Dashboard</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
body{
font-family: Arial;
background: linear-gradient(135deg,#667eea,#764ba2);
margin:0;
}

.navbar{
background:#222;
color:white;
padding:15px;
text-align:right;
}

.container{
width:90%;
margin:30px auto;
}

.card{
background:white;
padding:20px;
border-radius:10px;
margin-bottom:20px;
box-shadow:0 5px 10px rgba(0,0,0,0.2);
}

table{
width:100%;
border-collapse:collapse;
}

table,th,td{
border:1px solid #ddd;
}

th{
background:#333;
color:white;
}

td{
padding:8px;
text-align:center;
}

input,button{
width:100%;
padding:8px;
margin-bottom:10px;
}

button{
background:#667eea;
color:white;
border:none;
cursor:pointer;
}

button:hover{
background:#5a67d8;
}

</style>
</head>

<body>

<div class="navbar">
Welcome {{ user }}
<a href="/logout">Logout</a>
</div>

<div class="container">

<!-- ADD STUDENT -->

<div class="card">
<h3>Add Student</h3>

<form method="POST" action="/add_student">

<input type="text" name="name" placeholder="Student Name" required>
<input type="text" name="roll_no" placeholder="Roll Number" required>
<input type="text" name="course" placeholder="Course" required>
<input type="text" name="year" placeholder="Year" required>

<input type="number" name="sub1" placeholder="Subject 1 Marks" required>
<input type="number" name="sub2" placeholder="Subject 2 Marks" required>
<input type="number" name="sub3" placeholder="Subject 3 Marks" required>

<button type="submit">Add Student</button>

</form>

</div>

<!-- STUDENT TABLE -->

<div class="card">

<h3>Student Records</h3>

<table>

<tr>
<th>ID</th>
<th>Name</th>
<th>Roll</th>
<th>Course</th>
<th>Year</th>
<th>Total</th>
<th>%</th>
<th>CGPA</th>
<th>Grade</th>
<th>Action</th>
</tr>

{% for record in records %}

<tr>

<td>{{record[0]}}</td>
<td>{{record[1]}}</td>
<td>{{record[2]}}</td>
<td>{{record[3]}}</td>
<td>{{record[4]}}</td>
<td>{{record[8]}}</td>
<td>{{record[9]}}</td>
<td>{{record[10]}}</td>
<td>{{record[11]}}</td>

<td>
<a href="/delete/{{record[0]}}">Delete</a>
</td>

</tr>

{% endfor %}

</table>

</div>


<!-- CERTIFICATE UPLOAD -->

<div class="card">

<h3>Upload Achievement / Certificate</h3>

<form method="POST" enctype="multipart/form-data">

<input type="number" name="student_id" placeholder="Student ID" required>

<input type="text" name="title" placeholder="Achievement Title" required>

<input type="file" name="file" required>

<button type="submit"
onclick="this.form.action='/upload/'+document.getElementsByName('student_id')[0].value">

Upload Certificate

</button>

</form>

</div>


<!-- ACHIEVEMENTS LIST -->

<div class="card">

<h3>Achievements</h3>

<table>

<tr>
<th>ID</th>
<th>Student ID</th>
<th>Title</th>
<th>Certificate</th>
</tr>

{% for a in achievements %}

<tr>

<td>{{a[0]}}</td>
<td>{{a[1]}}</td>
<td>{{a[2]}}</td>

<td>
<a href="/static/uploads/{{a[3]}}" target="_blank">
View
</a>
</td>

</tr>

{% endfor %}

</table>

</div>


<!-- PERFORMANCE CHART -->

<div class="card">

<h3>Student Performance Chart</h3>

<canvas id="chart"></canvas>

</div>

</div>


<script>

var ctx=document.getElementById('chart');

new Chart(ctx,{
type:'bar',
data:{
labels: {{student_names|tojson}},
datasets:[{
label:'Percentage',
data: {{student_percentages|tojson}},
borderWidth:1
}]
},
options:{
scales:{
y:{
beginAtZero:true,
max:100
}
}
}
});

</script>

</body>
</html>

< > Student.html :- 
<!DOCTYPE html>
<html>
<head>
    <title>Student Section</title>
</head>
<body>
    <h2>Student Information</h2>

    <p>Name: Ayush</p>
    <p>Course: BCA Data Analytics</p>
    <p>Status: Active</p>

    <br>
    <a href="/dashboard">Back to Dashboard</a>
</body>
</html>


< > Edit.html :-
<!DOCTYPE html>
<html>
<head>
    <title>Edit Student</title>
</head>
<body>

    <h2>Edit Student</h2>

    <form method="POST" action="/update/{{ record[0] }}">
        <input type="text" name="name" value="{{ record[1] }}" required><br><br>
        <input type="text" name="roll_no" value="{{ record[2] }}" required><br><br>
        <input type="text" name="course" value="{{ record[3] }}" required><br><br>
        <input type="text" name="year" value="{{ record[4] }}" required><br><br>
        <button type="submit">Update</button>
    </form>

</body>
</html>




