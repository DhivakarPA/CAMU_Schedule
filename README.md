# Ex08 CAMU Schedule using Bootstrap
## Date: 09-12-2026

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
        <title>TIME TABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <center>
            <h1>SLOT TIME TABLE - DHIVAKAR PA(26019255)</h1>
        <table class="table table-bordered">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-success">
                <th>8-9.30</th>
                <td>PYTHON</td>
                <td>ENGLISH</td>
                <td align="center">FWAD</td>
                <td>PYTHON</td>
                <td>PYTHON</td>
                <td colspan="1">FREE SLOT</td>

            </tr>
            <tr class="bg-info">
                <th>9.45-11.14</th>
                <td align="center">FWAD</td>
                <td>ENGLISH</td>
                <td colspan="1">FREE SLOT</td>
                <td align="center">CA</td>
                <td colspan="1">FREE SLOT</td>
                <td colspan="1">FREE SLOT</td>
            </tr>
            <tr class="bg-warning">
                <th>11.14-1.14</th>
                <td colspan="6" align="center">LUNCH BREAK</td>
            </tr>
            <tr class="bg-danger">
                <th>1.15-2.50</th>
                <td align="center">FREE SLOT</td>
                <td align="center">FWAD</td>
                <td align="center">FREE SLOT</td>
                <td align="center">EDM</td>
                <td align="center">FREE SLOT</td>
                <td align="center">CA</td>
            </tr>
            <tr class="bg-white">
                <th>3.00-4.30</th>
                <td align="center">DE</td>
                <td align="center">FREE SLOT</td>
                <td align="center">EDM</td>
                <td align="center">DE</td>
                <td align="center">BEEE</td>
                <td align="center">FREE SLOT</td>
            </tr>
        </table>
        <br>
        <table class="table table-bordered">
        <tr class="bg-primary">
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr class="bg-white">
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr class="bg-warning">
            <td>2.</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling (EDM)</td>
        </tr>

        <tr class="bg-info">
            <td>3.</td>
            <td>19AI301</td>
            <td>Python Programming </td>
        </tr>

        <tr class="bg-success">
            <td>4.</td>
            <td>19EEE404</td>
            <td>Digital Electronics (DE)</td>
        </tr>

        <tr class="bg-danger">
            <td>5.</td>
            <td>19EEE3O5</td>
            <td>Basic Electrical Electronics and Measurement Engineering (BEEE)</td>
        </tr>

        <tr class="bg-primary">
            <td>6.</td>
            <td>19EN101</td>
            <td>Communictive English(CE)</td>
        </tr>
        <tr class="bg-warning">
            <td>7.</td>
            <td>19CS305</td>
            <td>Computer Architecture(CA)</td>
        </tr>
        </table>
        </center>
    </body>
</html>

```


## OUTPUT:


![alt text](<Screenshot (28).png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
