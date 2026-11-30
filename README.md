# Ex.05 Complex Problem: Restaurant Website
## Date:30/11/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
    <head>
        <title>
            Restaurent
        </title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
        
        <div class="header">
        <div class="head-child1">
            <a href="home.html">Home</a>
        </div>
        <div class="head-child1">
            <a href="menu.html">Menu</a>
        </div>
        <div class="head-child1">
            <a href="admin.html">Admin</a>
        </div>
        <div class="head-child1">
            <a href="contact.html">Contact</a>
        </div>
        </div>
        <footer>
            Lohitashwa-26015531 &copy; 2026
        </footer>
        <br>
        <h1 class="font-child1">Kalyana Virundhu</h1>
        <h2>Delicious Food, Wonderful Memories.</h2>
        <h2 class="font-child2">Experience the taste of happiness with our freshly prepared meals.</h2>
        <h2 class="font-child2">Our goal is to provide quality food and excellent service.</h2>
        <img src="rest1.png" class="img1">
    </body>  
</html>  

home.css
             .header
            {
                display: flex;
                border: 2px solid rgb(0, 0, 0);
                padding: 10px;
                background: rgba(0, 255, 106, 0.534);
                position: fixed;
                width: 100%;
                top: 0%;
                left: 0%;
                justify-content: space-evenly;
            }
            .head-child1
            {
                background-color: rgb(223, 213, 8);
            }
            .font-child1
            {
                font-size: 100px;
                color: rgb(3, 113, 248);
            }
            .font-child2
            {
                text-align: center;
            }
            body
            {
                background: linear-gradient(-45deg,rgb(170, 255, 0),yellow ,rgb(213, 75, 0) );
            }
            footer
            {
                position: fixed;
                bottom: 0%;
                background: grey;
                width: 100%;
                left: 0%;
                text-align: center;
            }
            a
            {
                text-decoration: none;
                color: rgb(0, 0, 0);
            }
            .img1
            {
                height:350px ;
                width: 650px;
            }
           
menu.html
<html>
    <head>
        <link href="menu.css" rel="stylesheet">
    </head>
<body>
    <div class="header">
        <div class="head-child1">
            <a href="home.html">Home</a>
        </div>
        <div class="head-child1">
            <a href="menu.html">Menu</a>
        </div>
        <div class="head-child1">
            <a href="admin.html">Admin</a>
        </div>
        <div class="head-child1">
            <a href="contact.html">Contact</a>
        </div>
        </div>
        <footer>
            Lohitashwa-26015531 &copy; 2026
        </footer>
<br>
        <h1 class="font-child">MENU</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child">
                <img src="Dosa.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Dosa</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.100</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Idli.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Idly</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.80</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Parota.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Parota</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.120</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="biriyani.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Biriyani</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.200</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Chapathi.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Chapathi</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.100</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Fish.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Fish</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.80</h3>
            </div>
        </div>
        </div>
    </body>
</html>

menu.css
            .card
            {
                margin: 20px;
                display: flex;
                flex-direction: column;
                border:1px solid black;
                background: beige;
                border-radius: 20px;
                padding: 8px;
                align-items: center; 

            }
            .header
            {
                display: flex;
                border: 2px solid rgb(0, 0, 0);
                padding: 10px;
                background: rgba(0, 255, 106, 0.534);
                position: fixed;
                width: 100%;
                top: 0%;
                left: 0%;
                justify-content: space-evenly;
            }
            
            .parent-card
            {
                display: flex;
            }
            body
            {
                background: linear-gradient(-45deg,rgb(170, 255, 0),yellow ,rgb(213, 75, 0) );
            }
            .font-child
            {
                align:left;
                font-size: 100px;
                color: rgb(3, 113, 248);
            }
            a
            {
                text-decoration: none;
                color: rgb(0, 0, 0);
            }
            footer
            {
                position: fixed;
                bottom: 0%;
                background: grey;
                width: 100%;
                left:0%;
                text-align: center;
            }
            .font-child1
            {
                font-size: 100px;
                color: rgb(3, 113, 248);
            }
            .head-child1
            {
                background-color: rgb(223, 213, 8);
            }
            .img
            {
                height: 220;
                width: 250;
            }
admin.html
<html>
    <head>
        <title>
            Restaurent
        </title>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        
        <div class="header">
        <div class="head-child1">
            <a href="home.html">Home</a>
        </div>
        <div class="head-child1">
            <a href="menu.html">Menu</a>
        </div>
        <div class="head-child1">
            <a href="admin.html">Admin</a>
        </div>
        <div class="head-child1">
            <a href="contact.html">Contact</a>
        </div>
        </div>
        <footer>
            Lohitashwa-26015531 &copy; 2026
        </footer>
        <br>
        <h1 class="font-child">ADMINISTRATION TEAM</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child">
                <img src="Lohit.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Lohitashwa</h3>
            </div>
            <div class="card-child3">
                <h3>CEO</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Vijay.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>CM Vijay</h3>
            </div>
            <div class="card-child3">
                <h3>Marketing Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Surya.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>The One Surya</h3>
            </div>
            <div class="card-child3">
                <h3>Operation Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Ajith.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Kadavulae Ajith</h3>
            </div>
            <div class="card-child3">
                <h3>HR Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Dhanush.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Lap Tup Dhanush</h3>
            </div>
            <div class="card-child3">
                <h3>Executive Chef</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child">
                <img src="Praveen.png" class="img">
            </div>
            <div class="card-child-2">
                <h3>Youth Praveen</h3>
            </div>
            <div class="card-child3">
                <h3>Customer Manager</h3>
            </div>
        </div>
        </div>
    </body>  
</html>  

admin.css
            .card
            {
                margin: 20px;
                display: flex;
                flex-direction: column;
                border:1px solid black;
                background: beige;
                border-radius: 20px;
                padding: 8px;
                align-items: center; 

            }
            .parent-card
            {
                display: flex;
            }
            body
            {
                background: linear-gradient(-45deg,rgb(170, 255, 0),yellow ,rgb(213, 75, 0) );
            }
            .font-child
            {
                align:left;
                font-size: 100px;
                color: rgb(3, 113, 248);
            }
            .header
            {
                display: flex;
                border: 2px solid rgb(0, 0, 0);
                padding: 10px;
                background: rgba(0, 255, 106, 0.534);
                position: fixed;
                width: 100%;
                top: 0%;
                left: 0%;
                justify-content: space-evenly;
            }
            a
            {
                text-decoration: none;
                color: rgb(0, 0, 0);
            }
            .head-child1
            {
                background-color: rgb(223, 213, 8);
            }
            footer
            {
                position: fixed;
                bottom: 0%;
                background: grey;
                width: 100%;
                left:0%;
                text-align: center;
            }
            .font-child1
            {
                font-size: 100px;
                color: rgb(3, 113, 248);
            }
            .img
            {
                height: 220;
                width: 250;
            }

           
contact.html
<html>
    <head>
        <title>
            Restaurent
        </title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        
        <div class="header">
        <div class="head-child1">
            <a href="home.html">Home</a>
        </div>
        <div class="head-child1">
            <a href="menu.html">Menu</a>
        </div>
        <div class="head-child1">
            <a href="admin.html">Admin</a>
        </div>
        <div class="head-child1">
            <a href="contact.html">Contact</a>
        </div>
        </div>
        <footer>
            Lohitashwa-26015531 &copy; 2026
        </footer>
        <br>
        <h1 class="font-child">CONTACT</h1>
        <h1>Visit us at:</h3>
        <h4>SEC entrance</h4>
        <h4>123 street</h4>
        <h4>Chennai</h4>
        <h4>India</h4>
        <br>
        <h1>Phone:</h3>
        <h3>+91 8248382104</h3>
        <br>
        <h1>Email:</h1>
        <h3>lohitashwa.sendilkumar@gmail.com</h3>
    </body>  
</html>  

contact.css
            .header
            {
                display: flex;
                border: 2px solid rgb(0, 0, 0);
                padding: 10px;
                background: rgba(0, 255, 106, 0.534);
                position: fixed;
                width: 100%;
                top: 0%;
                left: 0%;
                justify-content: space-evenly;
            }
            .head-child1
            {
                background-color: rgb(223, 213, 8);
            }
            .font-child1
            {
                font-size: 100px;
                color: rgb(3, 113, 248);
            }
            .font-child2
            {
                text-align: center;
            }
            body
            {
                background: linear-gradient(-45deg,rgb(170, 255, 0),yellow ,rgb(213, 75, 0) );
            }
            footer
            {
                position: fixed;
                bottom: 0%;
                background: grey;
                width: 100%;
                left: 0%;
                text-align: center;
            }
            a
            {
                text-decoration: none;
                color: rgb(0, 0, 0);
            }

```
## OUTPUT:
Home:
lohitrest/lohitapp/static/image.png
Menu:
lohitrest/lohitapp/static/image-1.png
Admin:
lohitrest/lohitapp/static/image-2.png
Contact:
lohitrest/lohitapp/static/image-3.png

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
