# Ex04 Time Table
# Date:25/11/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```



<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: "Times New Roman", serif;
            margin: 10px;
            background-color: white;
        }

        .college {
            text-align: center;
            color: #183c83;
            font-family: Arial, sans-serif;
            font-weight: bold;
            font-size: 28px;
            margin-bottom: 25px;
        }

        .college span {
            color: red;
        }

        h3 {
            text-align: center;
            margin-bottom: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 28px;
        }

        th, td {
            border: 2px solid #999;
            padding: 10px 5px;
            text-align: center;
            font-size: 18px;
        }

        .timetable th,
        .time {
            background-color: yellow;
            font-weight: bold;
        }

        .timetable td {
            background-color: #00dddd;
        }

        .lunch {
            letter-spacing: 5px;
        }

        .subjects th {
            background-color: #f5f5f5;
        }

        .subjects td {
            text-align: left;
        }

        .subjects td:first-child {
            text-align: center;
        }

        @media (max-width: 600px) {
            th, td {
                font-size: 12px;
                padding: 6px 2px;
            }

            .college {
                font-size: 18px;
            }
        }
    </style>
</head>

<body>

    <div class="college">
        SAVEETHA <span>AUTONOMOUS</span><br>
        ENGINEERING COLLEGE<br>
        <small style="font-size:14px;">
            Approved by AICTE | Affiliated to Anna University
        </small>
    </div>

    <h3>SLOT TIME TABLE </h3>

    <table class="timetable">
        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <td class="time">8-9.30</td>
            <td colspan="1">web application</td>
            <td>web application</td>
            <td>calculats</td>
            <td>software engennering</td>
            <td>FREE SLOT</td>
            <td>python</td>
        </tr>

        <tr>
            <td class="time">9.45-11.15</td>
            <td>python</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>PHY</td>
            <td>BEEE</td>
        </tr>

        <tr>
            <td class="time">12-1</td>
            <td colspan="6" class="lunch">LUNCH</td>
        </tr>

        <tr>
            <td class="time">1.15-2.45</td>
            <td colspan="1">software engeenering</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>software engeenering</td>
            <td>FREE SLOT</td>
            <td>web application</td>
        </tr>

        <tr>
            <td class="time">3-4.30</td>
            <td colspan="2">FREE SLOT</td>
            <td>EDM</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            
            <td>EDM</td>
        </tr>
    </table>

    <table class="subjects">
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>19AI301</td>
            <td>Python programming</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>19CS408</td>
            <td>Software engineering</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>19EE305</td>
            <td>BEEE</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra (MAT)</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>19AI302</td>
            <td>EDM</td>
        </tr>
    </table>

</body>
</html>


```
# OUTPUT
<img width="1917" height="817" alt="Screenshot 2026-12-11 102348" src="https://github.com/user-attachments/assets/19955c6c-8632-4877-a716-738e219dd46d" />

<img width="1916" height="526" alt="image" src="https://github.com/user-attachments/assets/ec36db68-5c00-4f80-8873-c6ded4abdd0c" />



# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
