# Ex.05 Complex Problem: Restaurant Website
## Date:3/12/26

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
    <title>Namba Restaurant</title>
    <link rel="stylesheet" href="Home.css">
</head>

<body>

    
    <header>
    <nav>
        <a href="Home.html">HOME</a>
        <a href="Menu.html">MENU</a>
        <a href="Administration.html">ADMIN</a>
        <a href="Contact.html">CONTACT US</a>
    </nav>
</header>

    
    <section class="banner">
        <div class="banner-content">
            <h1>Welcome to Namba Restaurant</h1>
            <h2>every bites tells you the story!</h2>
            <p>Experience the art of taste!</p>
            
        </div>
    </section>
    


    
    <section class="about">
        <h1>EXPLORE OUR  RESTAURANT</h1>

        <p>
            Namba Restaurant is welcoming and modern dining destination
        that offers a delightful variety of delicious .our restaurant
        focuses on providing quality food,excellent service and 
        confortable dining 
        </p>

        <p>
            discover a world of delicious cuisines
            freshly prepared dishes and delightfull
            flavour.every visit is a celebration of 
            taste,comfort and happiness
        </p>
    </section>

    
    <section class="special">
        <div class="special-image">
            <img src="https://basepic.com/Mt6URxgE.png" width="700>"
                 alt="Restaurant Interior">
        </div>

        <div class="special-content">
            <h1>Our offers for customer</h1>
            <p>
                Namba Restaurant brings you an unforgettable
                dining Experience with perfect blend of authentic
                flavors.
            </p>
            
        </div>
    </section>
    
<div class="timings">
    <h1>OUR OPENING HOURS</h1>
    
       <p> Monday - Friday : 8 AM - 10 PM</p>
        <p> Saturday - Sunday : 9 AM - 11 PM</p>
    </p>
</section>

  
    <footer class="my-footer">
        &copy;Prathiksha S - (26002593)
    </footer>

</body>
</html>
```
menu.html
```
<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1>MENU</h1>

  <div class="cards">
    <div class="card"><img src="images/pannertikka.jpg.jpg"><h2>Panner Tikka</h2><p>Rs. 170</p></div>
    <div class="card"><img src="images/roti.jpg.jpg"><h2>Roti</h2><p>Rs. 30</p></div>
    <div class="card"><img src="images/malabarparaota.jpg.jpg"><h2>Malabar Parotta</h2><p>Rs. 60</p></div>
    <div class="card"><img src="images/grilled chicken.jpg.jpg"><h2>Grilled Chicken</h2><p>Rs. 250</p></div>
    <div class="card"><img src="images/dosa.jpg.jpg"><h2>Family Dosa</h2><p>Rs. 250</p></div>
    <div class="card"><img src="images/pannerbriyani.jpg.jpg"><h2>Panner Biryani</h2><p>Rs. 220</p></div>
    <div class="card"><img src="images/kunafa.jpg.jpg"><h2>Kunafa</h2><p>Rs. 180</p></div>
    <div class="card"><img src="images/fruit salad.jpg.jpg"><h2>Fruit Salad</h2><p>Rs. 60</p></div>
    <div class="card"><img src="images/tiamisu.jpg.jpg"><h2>Tiramisu</h2><p>Rs. 220</p></div>
    <div class="card"><img src="images/chilli paraota.jpg.jpg"><h2>Chilli Parotta</h2><p>Rs. 180</p></div>
    <div class="card"><img src="images/alfredopasta5.webp"><h2>Pasta</h2><p>Rs. 200</p></div>
    <div class="card"><img src="images/tomotosoup.jpg.jpg"><h2>Tomato Soup</h2><p>Rs. 80</p></div>
    <div class="card"><img src="images/chicken noodles.jpg.jpg"><h2>Chicken Noodles</h2><p>Rs. 200</p></div>
  </div>

  <footer>prathiksha.s (26002593)</footer>
</body>
</html>
```
admin.html
```
<html>
<head>
  <title>founder</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1>ADMINISTRATION TEAM</h1>

  <div class="cards">
    <div class="card"><img src="images/prathiksha.jpg.jpeg"><h2>prathiksha</h2></h2><p>CEO</p></div>
    <div class="card"><img src="images/vijay,jpg.jpg"><h2>vijay</h2><p>Marketing Manager</p></div>
    <div class="card"><img src="images/virat.jpg.jpg"><h2>virat</h2><p>Operations Manager</p></div>
    <div class="card"><img src="images/siva.jpg.jpg"><h2>siva</h2><p>HR Manager</p></div>
    <div class="card"><img  src="images/ajith.jpg.jpg"><h2>ajith</h2><p>Executive Chef</p></div>
    <div class="card"><img src="images/siddhu.jpg.jpg"><h2>siddhu</h2><p>Customer Service Manager</p></div>
  </div>

  <footer> prathiksha s- (26002593)</footer>
</body>
</html>
```
contact.html
```
<html>
<head>
  <title>Contacts</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1>CONTACT</h1>

  <div class="content">
    <h2>Visit us at:</h2>
    <p>Namba Restaurant<br>
       16, sakthi nagar <br>
       chrompet,Chennai<br>
       Tamil Nadu-600040,<br>
       India</p>

    <h2>Phone:</h2>
    <p>+91 790421383</p>

    <h2>Email ID:</h2>
    <p>NambaRestaurant@gmail.com</p>
  </div>

  <footer>prathiksha s- (26002593)</footer>
</body>
</html>
```
home.css
body {
  margin: 0;
  font-family: Georgia, serif;
  background-color:saddlebrown;
  background-image: url("images/babypink.jpg.png");
  background-size: cover;
  background-attachment: fixed;
  color:black;
}

nav {
  background-color: wheat;
  border: 2px solid goldenrod;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
  color:black;
}
nav a {
  margin: 0 20px;
  color:black;
}

h1 {
  font-size: 33px;
  color: black;
  margin: 20px;
}
p{
  font-size:24px;
}
.cards {
  display: flex;
  gap: 15px;
  padding: 20px;
}
.card {
  background-color:cornsilk;
  color: black;
  text-align: center;
  padding: 15px;
  border-radius: 10px;
  flex: 1;
}
.card img {
  width: 50px;
  height: auto;
  object-fit: cover;
  width:50%;
}

footer {
  background-color:red;
  text-align: center;
  padding: 5px;
  color: black;
}
```
menu.css
body {
  margin: 0;
  font-family: Georgia, serif;
  background-color: saddlebrown;
  background-image: url("images/menu.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: white;
}

nav {
  background-color: wheat;
  border: 2px solidgoldenrod;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
}
nav a {
  margin: 0 20px;
  color: maroon;
}

h1 {
  font-size: 80px;
  color: mediumvioletred;
  margin: 20px;
}

.cards {
  display: grid;
  grid-template-columns:repeat(4,1fr);
  gap: 20px;
  padding: 20px;
}
.card {
  background-color: cornsilk;
  color: black;
  text-align: center;
  padding: 20px;
  border-radius: 10px;
  flex: 1;
}
.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

footer {
  background-color:sienna;
  text-align: center;
  padding: 5px;
  font-size:200px
  color: black;
}
```
admin.css
body {
  margin: 0;
  font-family: Georgia, serif;
  background-color: saddlebrown;
  background-image: url("images/admin.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: white;
}

nav {
  background-color: wheat;
  border: 2px solidgoldenrod;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
}
nav a {
  margin: 0 20px;
  color: maroon;
}

h1 {
  font-size: 80px;
  color: maroon;
  margin: 20px;
}

.cards {
  display: flex;
  gap: 15px;
  padding: 20px;
}
.card {
  background-color: cornsilk;
  color: black;
  text-align: center;
  padding: 15px;
  border-radius: 10px;
  flex: 1;
}
.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  margin:0 auto;
}

footer {
  background-color: sienna;
  text-align: center;
  padding: 5px;
  color: white;
  ```
  contact.css
  body {
  margin: 0;
  font-family: Georgia, serif;
  background-color:saddlebrown;
  background-image: url("images/images.jpg");
  background-size: cover;
  background-attachment: fixed;
  color: babypink;
}

nav {
  background-color: wheat;
  border: 2px solid goldenrod;
  width: 550px;
  padding: 15px;
  margin: 20px 20px 0 auto;
  text-align: center;
}
nav a {
  margin: 0 20px;
  color: maroon;
}

h1 {
  font-size: 80px;
  colorgold;
  margin: 20px;
}

.content {
  padding: 20px;
}

footer {
  background-color:sienna;
  text-align: center;
  padding: 5px;
  color: white;
}
```
## OUTPUT:
![alt text](<Screenshot (63).png>)
![alt text](<Screenshot (64).png>)
![alt text](<Screenshot (65).png>)
![alt text](<Screenshot (66).png>)
![alt text](<Screenshot (67).png>)















## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
