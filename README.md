# Ex08 CAMU Schedule using Bootstrap
## Date:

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
        <title> Time Table </title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <center>
               <h1>Time Table For 1st semester - Arjun M [26017171]</h1>
        </center>
        <table class="table" >
                <tr class ="bg-warning">
                    <td>Day&time</th>
                    <td>Monday</th>
                    <td>Tuesday</th>
                    <td>Wednesday</th>
                    <td>Thursday</th>
                    <td>Friday</th>
                    <td>Saturday</th>
                </tr>
                <tr class="bg-info">
                    <td>08:00 - 09:30</th>
                    <td>Free</th>
                    <td>MAI</th>
                    <td>MAI</th>
                    <td>Free</th>
                    <td>MAI</th>
                    <td>Free</th>
                </tr>
                <tr class="bg-info">
                    <td>09:45 - 11:15</td>
                    <td>EDM</td>
                    <td>FWAD</td>
                    <td>Free</td>
                    <td>EDM</td>
                    <td>FWAD</td>
                    <td>Free</td>
                </tr>
                <tr class="bg-info">
                    <td>11:30 - 12:15</td>
                    <td>Free</td>
                    <td>MM</td>
                    <td>MM</td>
                    <td>MM</td>
                    <td>MM</td>
                    <td>MM</td>
                </tr>
                <tr class="bg-info">
                    <td>01:15 - 02:45</td>
                    <td>FWAD</td>
                    <td>Free</td>
                    <td>Free</td>
                    <td>CE</td>
                    <td>Free</td>
                    <td>Free</td>
                </tr>
                <tr class="bg-info">
                    <td>03:00 - 04:30</td>
                    <td>DE</td>
                    <td>CE</td>
                    <td>CA</td>
                    <td>DE</td>
                    <td>CA</td>
                    <td>Free</td>
                </tr>                
        </table>
        <br>
        <table class="table">
                <tr class="bg-success">
                    <th>S:NO</th>
                    <th>SUBJECT CODE</th>
                    <th>SUBJECT NAME</th>
                </tr>
                <tr class="bg-primary">
                    <td>1;</td>
                    <td>19AI220</td>
                    <td>MATHEMATICS FOR ARTIFICIAL INTELLIGENCE(MAI)</td>
                </tr>
                <tr class="bg-primary">
                    <td>2;</td>
                    <td>19AI302</td>
                    <td>ENGINEERING DESIGN AND MODELLING(EDM)</td>
                </tr>
                <tr class="bg-primary">
                    <td>3;</td>
                    <td>19CS305</td>
                    <td>COMPUTER ARCHITECTURE(CA)</td>
                </tr>
                <tr class="bg-primary">
                    <td>4;</td>
                    <td>19EE404</td>
                    <td>DIGITAL ELECTRONICS(DE)</td>
                </tr>
                <tr class="bg-primary">
                    <td>5;</td>
                    <td>19AI1414</td>
                    <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT(FWAD)</td>
                </tr>
                <tr class="bg-primary">
                    <td>6;</td>
                    <td>19EN101</td>
                    <td>COMMUNICATIVE ENGLISH(CE)</td>
                </tr>
                <tr class="bg-primary">
                    <td>7;</td>
                    <td>260D2M009</td>
                    <td>MENTOR MEET(MM)</td>
                </tr>
        </table>
    </body>


```


## OUTPUT:

</html><img width="1600" height="900" alt="WhatsApp Image 2026-12-09 at 9 22 48 AM" src="https://github.com/user-attachments/assets/df918388-f83b-4448-a2d9-42959c0a43a9" />
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
