# Ex04 Time Table
## Date:28.11.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
<html>
    <head>
        <title>Timetable</title>
    </head>
    <body bgcolor="white">
        <center>
            <h2><img src="logo.png" width="780" height="100" align="center"></h2
        </center>
        <center>
            <h3>Timetable:Revathi K</h3>
        </center>
        <table  cellpadding="9" cellspacing="9" border="8" bgcolor="white" align="center">
            <tr bgcolor="lime">
                <th bgcolor="magenta">Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
           </tr>
            <tr>
                <th bgcolor="cyan">8.00-9.30</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="green">CA</th>
                <th bgcolor="green">CYBER</th>
                <th bgcolor="green">EDM</th>
                <th bgcolor="green">EDM</th>
                <th bgcolor="green">PYTHON</th>
            </tr>
            <tr>
            <th bgcolor="cyan">9.45-11.15</th>
                <th bgcolor="green">CA</th>
                <th bgcolor="green">CALCULUS</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="GREEN">PYTHON</th>
                <th bgcolor="RED">FREE</th>
                <th bgcolor="GREEN">CDS</th>
            </tr>
            <tr>
                <th bgcolor="cyan">11.30-12.15</th>
                    <th bgcolor="purple">LUCH</th>
                    <th bgcolor="purple">LUNCH</th>
                    <th bgcolor="BLUE">MENTOR MEET</th>
                    <th bgcolor="purple">LUNCH</th>
                    <th bgcolor="BLUE">MENTOR MEET</th>
                    <th bgcolor="purple">LUNCH</th>
            </tr>
            <tr>
                <th bgcolor="cyan">12.15-1.00</th>
                    <th bgcolor="blue">MENTOR MEET</th>
                    <th bgcolor="blue">MENTOR MEET</th>
                    <th bgcolor="purple">LUNCH</th>
                    <th bgcolor="blue">MENTOR MEET</th>
                    <th bgcolor="purple">LUNCH</th>
                    <th bgcolor="purple">LUNCH</th>
            </tr>
            <tr><th bgcolor="cyan">1.15-2.45</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="green">CYBER</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="green">WEB</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="green">WEB</th>

            </tr>
            <tr>
                <th bgcolor="cyan">3.00-4.30</th>
                    <th bgcolor="green">WEB</th>
                    <th bgcolor="red">FREE</th>
                    <th bgcolor="green">PYTHON</th>
                    <th bgcolor="red">FREE</th>
                    <th bgcolor="green">CALCULUS</th>
                    <th bgcolor="red">FREE</th>
            </tr>
            
        </table>
        <br><br>


        <table cellpadding="5"cellspacing="8" border="6" align="center">
            <tr bgcolor="brown">
                <th>S. NO.</th>
                <th>SUBJECT CODE</th>
                <th align="center">SUBJECT NAME</th>
            </tr>
            <tr bgcolor="white">
                <th>1.</th>
                <th>19AI301</th>
                <th>PYTHON PROGRAMMING(PYTHON)</th>
            </tr>
            <tr bgcolor="white">
                <th>2.</th>
                <th>19AI414</th>
                <th>FUNDAMENTAL OF WEB APPLICATION(WEB)</th>
            </tr>
            <tr gcolor="white">
                <th>3.</th>
                <th>19AI302</th>
                <th>ENGINEERING DESIGN AND MODELLING(EDM)</th>
            </tr>
            <tr>
                <th>4.</th>
                <th>19CS305</th>
                <th>COMPUTER ARCHITECTURE(CA)</th>
            </tr>
            <tr bgcolor="white">
                <th>5.</th>
                <th>19CS418</th>
                <th>CYBER LAW AND COMPLIANCE(CYBER)</th>
            </tr>
            <tr bgcolor="white">
                <th>6.</th>
                <th>19MA201</th>
                <th>CALCULUS AND MATRIX ALGEBRA(CALCULUS)</th>
            </tr>
            <tr bgcolor="white">
                <th>7.</th>
                <th>19EY708</th>
                <th>CAREER DEVELOPMENT SKILLS(CDS)</th>
            </tr>
        </table>
    </body>
</html>                              
~~~

## OUTPUT
![alt text](<Screenshots/Screenshot 2026-11-28 225204.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
