# Ex.05 Complex Problem: Restaurant Website
## Date:2.12.2026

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
admin.html
<html>
    <head>
        <link href="admin.css" rel="stylesheet">
      <div class="dead2">
          <a href="yogesh.html">Home</a>
          <a href="yoo.html">Admin</a>
          <a href="res.html">Menu</a>
          <a href="admin.html">Contact</a>
        </div>
    </head>
    <body>
        <h1> Contact </h1>
        <h2 id="de1"> Visit us at: </h2>
        <h3 id="de2">
            Banglore MG Road 560001,karnataka.
        </h3>
        <h2 id="de3">contact no:</h2>
        <h3 id="de4">9080873553</h3>
        <h2 id="de5">Email ID:</h2>
        <h3 id="de6">yogesh20189488@gmail.com</h3>
      <footer class="foot">
        <p>&copy;Yogesh bala guru.M (26018320)</p>
     </footer>
    </body>
    </body>
</html>

admin.css
body
{
    background-image:url('bgimg.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
.dead2
{   
    background-color: beige;
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 40px;
}
h1
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
#de1
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:aqua;
}
#de2
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque;
}
#de3
{
     font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:aqua;
}
#de4
{
     font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque
}
#de5
{
     font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:aqua;
}
#de6
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque;
}
.foot
{
color:azure;
padding-bottom: 10%;
text-align: center;
font-size: large;
}

res.html
<html>
    <head> 
        <link href="res.css" rel="stylesheet">
         <div class="dead3">
          <a href="yogesh.html">Home</a>
          <a href="yoo.html">Admin</a>
          <a href="res.html">Menu</a>
          <a href="admin.html">Contact</a>
         </div>
         
    </head>
    <body>
        <h1> Menu </h1>
    <div class="menu">
         <div class="card">
             <img src="burrito.jpg">
             <h3>burrito</h3>
             <p>Rs.150</p>
         </div>
             <div class="card">
             <img src="Malai.jpg">
             <h3>Malai chicken</h3>
             <p> Rs.250</p>
             </div>
             <div class="card">
             <img src="Mutton briyani.jpg">
             <h3>Mutton briyani </h3>
             <p> Rs.350</p>
             </div>
             <div class="card">
             <img src="Nuggets.jpg">
             <h3> Nuggets </h3>
             <p> Rs.200</p>
             </div>
             <div class="card">
             <img src="Kashimiri honey chicken gravy.jpg">
             <h3> kashmiri chicken curry</h3>
             <p> Rs.300</p>
             </div>
             <div class="card">
             <img src="White sauce pasta.jpg">
             <h3>White sauce paste</h3>
             <p> Rs.190></p>
             </div>
             <div class="card">
             <img src="No bun burger.jpg">
             <h3>No bun burger</h3>
             <p> Rs.150</p>
             </div>
             <div class="card">
             <img src="Andra meals.jpg">
             <h3>Andra meals</h3>
             <p> Rs.200</p>
             </div>
         
    </div>
     <footer class="foot">
        <p>&copy;Yogesh bala guru.M (26018320)</p>
     </footer>
    </body>
    </body>
</html>

res.css
body
{
    background-image:url('bgimg.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    font-size: 100px;
    font-weight: bold;
    font-style: oblique;
    text-align:center;
    line-height: 2;
    color: white;
}
.card
{
    flex: 1;
    min-width: 140px;
    background: white;
    border-radius: 12px;
    padding: 12px;
    text-align: center;
}
.card img{
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 12px;
}
.card h3
{
    margin: 10px 0 4px;
    color: gold;
}
.card p
{
    margin: 0;
    font-size: 14px;
    color: gold;
}
.menu
{
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: space-between;
    padding: 40px 20px;
}
.dead3
{   
    background-color: beige;
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 22px;
}
.foot
{
color:azure;
padding-bottom: 10%;
text-align: center;
}

yogesh.html
<html>
    <head>
        <title> Restaurant </title>
        <link href="yogesh.css" rel="stylesheet">
         <div class="res">
          <a href="yogesh.html">Home</a>
          <a href="yoo.html">Admin</a>
          <a href="res.html">Menu</a>
          <a href="admin.html">Contact</a>
         </div> 
      
    </head>
    <body>
        <h1>DEXA RESTAURANT</h1>
        <h2>Redefining the Art of Exceptional Dining!</h2>
        <h3 id="id1">"Where Every Flavor Becomes an Experience</h3>
        <h3 id="id2">Discover an exquisite culinary journey featuring exceptional flavors, artfully prepared dishes, and impeccable hospitality. Every visit is an opportunity to indulge, connect, and create lasting memories.</h3>
        <img src="resta.jpg" alt="My image" align="right" width="600" height="400">
        <img src="restar.jpg" alt="My image" align="left" width="600" height="400">
     <footer class="foot">
        <p>&copy;M.Yogesh bala guru (26018320)</p>
     </footer>
    </body>                                                                                                                                                                          
 </html>

 yogesh.css
 body
{
    background-image:url('bgimg.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: greenyellow;
}
h2
{
    font-size: 25px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:greenyellow;
}
#id1
{
    font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color: goldenrod;
}
#id2
{
    font-size: 28px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color:burlywood;
}
.res
{   
    background-color: beige;
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 40px;
}
.foot
{
color:azure;
padding-top: 22%;
text-align: center;
}

yoo.html
<html>
    <head>
         <link href="yoo.css" rel="stylesheet">
         <div class="dead3">
          <a href="yogesh.html">Home</a>
          <a href="yoo.html">Admin</a>
          <a href="res.html">Menu</a>
          <a href="admin.html">Contact</a>
         </div>
    </head>
    <body>
        <h1>Administration Team</h1>
        
    <div class="persons">
            <div class="p1">
             <img src="yogesh.jpeg">
             <h3>yogesh.M</h3>
             <p>Founder</p>
             </div>
             <div class="p1"> 
             <img src="kuberan.jpeg">
             <h3>kuberan.R</h3>
             <p>CEO</p>
            </div>
             <div class="p1">
             <img src="issam.jpeg">
             <h3>Isaam mohamed.I</h3>
             <p>Marketing manager</p>
             </div>
             <div class="p1">
             <img src="chandru.jpeg">
             <h3>Chandru.M</h3>
             <p> Operator</p>
             </div>
             <div class="p1">
             <img src="Dha.jpeg">
             <h3>Dhaneesh niranjan.K</h3>
             <p> HR Manager</p>
             </div>
             <div class="p1">
             <img src="maran.jpeg">
             <h3> Illamaran.M</h3>
             <p> Executive manager</p>
             </div>
        
             
            
    </div>
     <footer class="foot">
        <p>&copy; Yogesh bala guru.M (26018320)</p>
     </footer>
    </body>
</html>

yoo.css
body
{
    background-image:url('bgimg.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
.dead3
{   
    background-color: beige;
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 30px;
}
h1
{
    font-size: 160px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
.p1
{
    flex: 1;
    min-width: 140px;
    background:white;
    border-radius: 12px;
    padding: 12px;
    text-align: center;
}
.p1 img{
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}
.p1 h3
{
    margin: 10px 0 4px;
    color: gold;
}
.p1 p
{
    margin: 0;
    font-size: 14px;
    color: gold;
}
.persons
{
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: center;
    padding: 40px 20px;
}
.foot
{
color:azure;
padding-top: 2%;
text-align: center;
}

```

## OUTPUT:
![alt text](<Screenshot (22).png>)
![alt text](<Screenshot (23).png>)
![alt text](<Screenshot (24).png>)
![alt text](<Screenshot (25).png>)
![alt text](<Screenshot (26).png>)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
