# Student-Data-Management-System
Student Data Management System using HTML, CSS and JavaScript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Data Management System</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f4f6f8;
            color: #222;
        }

        header {
            background: #1769aa;
            color: white;
            padding: 25px;
            text-align: center;
        }

        header h1 {
            margin-bottom: 8px;
        }

        header p {
            font-size: 15px;
        }

        .container {
            width: 92%;
            max-width: 1100px;
            margin: 25px auto;
        }

        .card {
            background: white;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 12px;
            box-shadow: 0 3px 12px rgba(0,0,0,0.10);
        }

        .card h2 {
            margin-bottom: 20px;
            color: #1769aa;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 7px;
            font-weight: bold;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 7px;
            font-size: 15px;
        }

        .buttons {
            margin-top: 20px;
            display: flex;
            gap: 10px;
        }

        button {
            border: none;
            padding: 12px 20px;
            border-radius: 7px;
            cursor: pointer;
            font-size: 15px;
            font-weight: bold;
        }

        .add-btn {
            background: #1769aa;
            color: white;
        }

        .clear-btn {
            background: #e9ecef;
            color: #222;
        }

        .add-btn:hover {
            background: #0d4f82;
        }

        .clear-btn:hover {
            background: #d5d8dc;
        }

        .search-box {
            width: 100%;
            padding: 13px;
            border: 1px solid #ccc;
            border-radius: 7px;
            margin-bottom: 20px;
            font-size: 15px;
        }

        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 850px;
        }

        table th,
        table td {
            padding: 12px;
            border-bottom: 1px solid #ddd;
            text-align: left;
        }

        table th {
            background: #1769aa;
            color: white;
        }

        table tr:hover {
            background: #f5f5f5;
        }

        .edit-btn {
            background: #f0ad4e;
            color: white;
            padding: 7px 12px;
        }

        .delete-btn {
            background: #d9534f;
            color: white;
            padding: 7px 12px;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 25px;
        }

        .stat-box {
            background: white;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.08);
        }

        .stat-box h3 {
            color: #1769aa;
            font-size: 28px;
            margin-bottom: 5px;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #172033;
            color: white;
            margin-top: 30px;
        }

        .empty {
            text-align: center;
            padding: 25px;
            color: #777;
        }

        @media screen and (max-width: 700px) {

            .form-grid {
                grid-template-columns: 1fr;
            }

            .stats {
                grid-template-columns: 1fr;
            }

            .container {
                width: 95%;
            }

            header h1 {
                font-size: 24px;
            }

            .buttons {
                flex-direction: column;
            }

            button {
                width: 100%;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>Student Data Management System</h1>
    <p>Web Development Project using HTML, CSS & JavaScript</p>
</header>

<div class="container">

    <!-- Statistics -->
    <div class="stats">

        <div class="stat-box">
            <h3 id="totalStudents">0</h3>
            <p>Total Students</p>
        </div>

        <div class="stat-box">
            <h3 id="totalCourses">0</h3>
            <p>Total Courses</p>
        </div>

        <div class="stat-box">
            <h3 id="averageMarks">0</h3>
            <p>Average Marks</p>
        </div>

    </div>


    <!-- Student Form -->
    <div class="card">

        <h2 id="formTitle">Add Student</h2>

        <div class="form-grid">

            <div class="form-group">
                <label>Student Name *</label>
                <input type="text" id="studentName"
                       placeholder="Enter student name">
            </div>

            <div class="form-group">
                <label>Roll Number *</label>
                <input type="text" id="rollNumber"
                       placeholder="Enter roll number">
            </div>

            <div class="form-group">
                <label>Course *</label>
                <select id="course">
                    <option value="">Select Course</option>
                    <option value="BCA">BCA</option>
                    <option value="B.Tech">B.Tech</option>
                    <option value="MCA">MCA</option>
                    <option value="MBA">MBA</option>
                    <option value="B.Sc">B.Sc</option>
                    <option value="B.Com">B.Com</option>
                    <option value="BA">BA</option>
                    <option value="Other">Other</option>
                </select>
            </div>

            <div class="form-group">
                <label>Mobile Number</label>
                <input type="tel" id="mobile"
                       placeholder="Enter mobile number">
            </div>

            <div class="form-group">
                <label>Email</label>
                <input type="email" id="email"
                       placeholder="Enter email">
            </div>

            <div class="form-group">
                <label>Marks</label>
                <input type="number" id="marks"
                       placeholder="Enter marks" min="0" max="100">
            </div>

        </div>

        <div class="buttons">

            <button class="add-btn" onclick="saveStudent()">
                Add Student
            </button>

            <button class="clear-btn" onclick="clearForm()">
                Clear
            </button>

        </div>

    </div>


    <!-- Student Records -->
    <div class="card">

        <h2>Student Records</h2>

        <input
            type="text"
            id="search"
            class="search-box"
            placeholder="Search student by name, roll number or course..."
            onkeyup="displayStudents()"
        >

        <div class="table-container">

            <table>

                <thead>
                    <tr>
                        <th>Name</th>
                        <th>Roll No.</th>
                        <th>Course</th>
                        <th>Mobile</th>
                        <th>Email</th>
                        <th>Marks</th>
                        <th>Actions</th>
                    </tr>
                </thead>

                <tbody id="studentTable">
                </tbody>

            </table>

        </div>

    </div>

</div>


<footer>
    <p>Student Data Management System | Web Development Project</p>
</footer>


<script>

    // Student data
    let students = JSON.parse(
        localStorage.getItem("students")
    ) || [];

    let editIndex = -1;


    // Save student
    function saveStudent() {

        let name = document.getElementById("studentName").value.trim();
        let roll = document.getElementById("rollNumber").value.trim();
        let course = document.getElementById("course").value;
        let mobile = document.getElementById("mobile").value.trim();
        let email = document.getElementById("email").value.trim();
        let marks = document.getElementById("marks").value.trim();


        // Validation
        if (name === "" || roll === "" || course === "") {

            alert(
                "Please enter Student Name, Roll Number and Course."
            );

            return;
        }


        // Marks validation
        if (marks !== "" && (marks < 0 || marks > 100)) {

            alert("Marks must be between 0 and 100.");

            return;
        }


        // Check duplicate roll number
        let duplicate = students.findIndex(
            (student, index) =>
            student.roll.toLowerCase() === roll.toLowerCase()
            && index !== editIndex
        );

        if (duplicate !== -1) {

            alert("This Roll Number already exists.");

            return;
        }


        let student = {

            name: name,
            roll: roll,
            course: course,
            mobile: mobile,
            email: email,
            marks: marks

        };


        // Add or update
        if (editIndex === -1) {

            students.push(student);

            alert("Student added successfully!");

        } else {

            students[editIndex] = student;

            alert("Student updated successfully!");

            editIndex = -1;

        }


        // Save to LocalStorage
        localStorage.setItem(
            "students",
            JSON.stringify(students)
        );


        clearForm();

        displayStudents();

    }


    // Display students
    function displayStudents() {

        let table = document.getElementById("studentTable");

        let search = document
            .getElementById("search")
            .value
            .toLowerCase();


        let filteredStudents = students.filter(student => {

            return (
                student.name.toLowerCase().includes(search) ||
                student.roll.toLowerCase().includes(search) ||
                student.course.toLowerCase().includes(search)
            );

        });


        table.innerHTML = "";


        if (filteredStudents.length === 0) {

            table.innerHTML = `
                <tr>
                    <td colspan="7" class="empty">
                        No student records found.
                    </td>
                </tr>
            `;

        } else {

            filteredStudents.forEach(student => {

                let originalIndex =
                    students.indexOf(student);


                let row = `

                    <tr>

                        <td>${escapeHTML(student.name)}</td>

                        <td>${escapeHTML(student.roll)}</td>

                        <td>${escapeHTML(student.course)}</td>

                        <td>${escapeHTML(student.mobile)}</td>

                        <td>${escapeHTML(student.email)}</td>

                        <td>${escapeHTML(student.marks)}</td>

                        <td>

                            <button
                                class="edit-btn"
                                onclick="editStudent(${originalIndex})">
                                Edit
                            </button>

                            <button
                                class="delete-btn"
                                onclick="deleteStudent(${originalIndex})">
                                Delete
                            </button>

                        </td>

                    </tr>

                `;

                table.innerHTML += row;

            });

        }


        updateStatistics();

    }


    // Edit student
    function editStudent(index) {

        let student = students[index];


        document.getElementById("studentName").value =
            student.name;

        document.getElementById("rollNumber").value =
            student.roll;

        document.getElementById("course").value =
            student.course;

        document.getElementById("mobile").value =
            student.mobile;

        document.getElementById("email").value =
            student.email;

        document.getElementById("marks").value =
            student.marks;


        editIndex = index;


        document.getElementById("formTitle").innerText =
            "Update Student";


        window.scrollTo({
            top: 0,
            behavior: "smooth"
        });

    }


    // Delete student
    function deleteStudent(index) {

        let confirmDelete = confirm(
            "Are you sure you want to delete this student?"
        );


        if (confirmDelete) {

            students.splice(index, 1);


            localStorage.setItem(
                "students",
                JSON.stringify(students)
            );


            displayStudents();

            alert("Student deleted successfully!");

        }

    }


    // Clear form
    function clearForm() {

        document.getElementById("studentName").value = "";

        document.getElementById("rollNumber").value = "";

        document.getElementById("course").value = "";

        document.getElementById("mobile").value = "";

        document.getElementById("email").value = "";

        document.getElementById("marks").value = "";


        editIndex = -1;


        document.getElementById("formTitle").innerText =
            "Add Student";

    }


    // Statistics
    function updateStatistics() {

        document.getElementById("totalStudents").innerText =
            students.length;


        let courses = new Set(
            students.map(student => student.course)
        );

        document.getElementById("totalCourses").innerText =
            courses.size;


        let marksArray = students
            .filter(student => student.marks !== "")
            .map(student => Number(student.marks));


        let average = 0;


        if (marksArray.length > 0) {

            let total = marksArray.reduce(
                (sum, mark) => sum + mark,
                0
            );

            average = (total / marksArray.length).toFixed(2);

        }


        document.getElementById("averageMarks").innerText =
            average;

    }


    // Security helper
    function escapeHTML(value) {

        return String(value)
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;")
            .replace(/'/g, "&#039;");

    }


    // Load data when page opens
    displayStudents();

</script>

</body>
</html>