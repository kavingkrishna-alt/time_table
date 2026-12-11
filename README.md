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

<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            background-color: gold;
            text-align: center;
        }

        h1 {
            color: aqua;
        }

        .calc {
            background-color: whitesmoke;
             width: 360px;
             margin: auto;
             padding: 20px;
             border: 3px solid black;
        }

        #cal {
            width: 250px;
            height: 30px;
            margin-bottom: 10px;
            font-size: 20px;
            margin-top: 10px;
            padding: 10px;
            text-align: right;
        }

        .row {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-top: 10px;
        }

        input[type="button"] {
            width: 100%;
            height: 55px;
            font-size: 20px;
            background-color: gray;
            border: 1px solid black;
            box-sizing: border-box;
            margin: 0;
        }
    </style>
</head>

<body>

    <h1>Calculator</h1>

    <div class="calc">

        <input type="text" id="cal">

        <div class="row">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>

        <div class="row">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
        </div>

        <div class="row">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>

        <div class="row">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" onclick="cal.value=eval(cal.value)">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="/" onclick="cal.value+='/ '">
        </div>

    </div>

</body>
</html>

```
# OUTPUT
<img width="700" height="500" alt="Screenshot 2026-12-06 225054" src="https://github.com/user-attachments/assets/446a512a-ec01-41d0-adde-e76a5f790011" />
<img width="700" height="500" alt="Screenshot 2026-12-06 225107" src="https://github.com/user-attachments/assets/3f19b2a2-bff8-465c-a187-5e3c08f09fc8" />



# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
