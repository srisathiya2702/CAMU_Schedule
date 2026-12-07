# Ex08 CAMU Schedule using Bootstrap
## Date:6.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
    <title>College Schedule</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

<h1> TIME TABLE -SRI SATHIYA M(26018933) </h1>

<table class="table table-bordered">

<tr class="bg-warning">
    <th>SCHEDULE</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
</tr>

<tr class="bg-primary">
    <th>8:00-9:30</th>
    <td>EDM</td>
    <td>FREE SLOT</td>
    <td>EDM</td>
    <td>PYTHON</td>
    <td>STAT</td>
    <td>FREE SLOT</td>
</tr>

<tr class="bg-info">
    <th>9:45-11:15</th>
    <td>PYTHON</td>
    <td>FWAD</td>
    <td>FREE SLOT</td>
    <td>PYTHON</td>
    <td>FWAD</td>
    <td>CE</td>
</tr>

<tr class="bg-danger">
    <th>11:16-1:14</th>
    <td colspan="6"  align="center">LUNCH</td>
</tr>

<tr class="bg-success">
    <th>1:15-2:44</th>
    <td>FWAD</td>
    <td>BEEE</td>
    <td>FREE SLOT</td>
    <td>CE</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>    

<tr class="bg-dark">
    <th>3:00-4:30</th>
    <td>CA</td>
    <td>PYTHON</td>
    <td>CA</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

</table>

<br><br>

<table class="table table-bordered">

<tr class="bg-dark">
    <th>S.No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
</tr>

<tr class="bg-success">
    <td>1</td>
    <td>19AI302</td>
    <td>Engineering Design And Modelling</td>
</tr>

<tr class="bg-danger">
    <td>2</td>
    <td>19AI301</td>
    <td>Python Programming</td>
</tr>

<tr class="bg-info">
    <td>3</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development</td>
</tr>

<tr class="bg-primary">
    <td>4</td>
    <td>19MA211</td>
    <td>Statistics And Numerical Methods</td>
</tr>

<tr class="bg-warning">
    <td>5</td>
    <td>19EN101</td>
    <td>Communicative English</td>
</tr>

<tr class="bg-info">
    <td>6</td>
    <td>19EE305</td>
    <td>Basic Electrical,Electronics and Measurement Engineering</td>
</tr>

<tr class="bg-primary">
    <td>7</td>
    <td>19CS305</td>
    <td>Computer Architecture</td>
</tr>
</table>

</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-07 152758.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
