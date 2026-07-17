<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nazrul's Mega Website</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#111;
    color:white;
}

/* Navbar */

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px;
    background:#000;
}

.logo{
    font-size:30px;
    font-weight:bold;
}

nav ul{
    display:flex;
    list-style:none;
}

nav ul li{
    margin:0 15px;
}

nav ul li a{
    color:white;
    text-decoration:none;
}

/* Hero */

.hero{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    background:linear-gradient(45deg,#ff0000,#0000ff);
}

.hero h1{
    font-size:70px;
}

.hero p{
    margin-top:20px;
    font-size:25px;
}

.hero button{
    margin-top:30px;
    padding:15px 30px;
    border:none;
    background:yellow;
    cursor:pointer;
    border-radius:30px;
    font-size:20px;
}

/* About */

.about{
    padding:80px;
}

.about h2{
    text-align:center;
    margin-bottom:30px;
}

.about p{
    line-height:1.8;
}

/* Cards */

.container{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
    padding:50px;
}

.card{
    width:300px;
    padding:20px;
    background:#222;
    border-radius:20px;
    transition:0.5s;
}

.card:hover{
    transform:scale(1.05);
}

.card img{
    width:100%;
    border-radius:20px;
}

.card h3{
    margin-top:15px;
}

.card p{
    margin-top:10px;
}

/* Gallery */

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:50px;
}

.box{
    height:200px;
    background:linear-gradient(red,blue);
    border-radius:20px;
}

/* Table */

table{
    width:90%;
    margin:auto;
    border-collapse:collapse;
}

table,th,td{
    border:1px solid white;
}

th,td{
    padding:15px;
    text-align:center;
}

/* Contact */

.contact{
    padding:50px;
}

form{
    width:80%;
    margin:auto;
}

input,textarea{
    width:100%;
    padding:15px;
    margin-top:15px;
    border:none;
    border-radius:10px;
}

button{
    padding:15px;
    margin-top:20px;
}

/* Footer */

footer{
    text-align:center;
    padding:30px;
    background:black;
    margin-top:50px;
}

/* Animation */

@keyframes glow{

0%{
box-shadow:0 0 10px red;
}

50%{
box-shadow:0 0 30px blue;
}

100%{
box-shadow:0 0 10px red;
}

}

.card{
animation:glow 3s infinite;
}

/* Responsive */

@media(max-width:768px){

.hero h1{
font-size:40px;
}

.container{
flex-direction:column;
align-items:center;
}

}

</style>
</head>

<body>

<nav>

<div class="logo">NAZRUL</div>

<ul>
<li><a href="#">Home</a></li>
<li><a href="#">About</a></li>
<li><a href="#">Services</a></li>
<li><a href="#">Gallery</a></li>
<li><a href="#">Contact</a></li>
</ul>

</nav>

<section class="hero">

<h1>Welcome To My Website</h1>

<p>This is a very large HTML project.</p>

<button>Explore More</button>

</section>


<section class="about">

<h2>About Us</h2>

<p>
Lorem ipsum dolor sit amet consectetur adipisicing elit.
Voluptates consequatur quasi minima cupiditate possimus
necessitatibus molestias. Lorem ipsum dolor sit amet
consectetur adipisicing elit. Saepe, ducimus.
</p>

</section>


<div class="container">

<div class="card">

<img src="https://picsum.photos/300/200">

<h3>Web Development</h3>

<p>
Learn HTML, CSS and JavaScript easily.
</p>

</div>


<div class="card">

<img src="https://picsum.photos/301/200">

<h3>Programming</h3>

<p>
Learn C, C++, Python and Java.
</p>

</div>


<div class="card">

<img src="https://picsum.photos/302/200">

<h3>Gaming</h3>

<p>
Best Gaming Experience.
</p>

</div>

</div>


<h2 style="text-align:center;">Gallery</h2>

<section class="gallery">

<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>

</section>


<h2 style="text-align:center;">Student Information</h2>

<br>

<table>

<tr>
<th>Name</th>
<th>Age</th>
<th>Country</th>
</tr>

<tr>
<td>Nazrul</td>
<td>18</td>
<td>Bangladesh</td>
</tr>

<tr>
<td>Tanvir</td>
<td>18</td>
<td>Bangladesh</td>
</tr>

<tr>
<td>Siam</td>
<td>19</td>
<td>Bangladesh</td>
</tr>

<tr>
<td>Khaled</td>
<td>18</td>
<td>Bangladesh</td>
</tr>

</table>



<section class="contact">

<h2 style="text-align:center;">Contact Us</h2>

<form>

<input type="text" placeholder="Enter Your Name">

<input type="email" placeholder="Enter Your Email">

<textarea rows="8"
placeholder="Write Your Message"></textarea>

<button type="submit">
Send Message
</button>

</form>

</section>



<footer>

<h3>Made By Nazrul</h3>

<p>Copyright © 2026</p>

</footer>


<script>

// Welcome Message

alert("Welcome To Nazrul's Website!");


// Button Animation

let btn = document.querySelector(".hero button");

btn.addEventListener("click",()=>{

alert("Thanks For Visiting!");

});


// Random Background Color

setInterval(()=>{

document.body.style.transition="1s";

},1000);


// Current Time

setInterval(()=>{

console.log(new Date());

},1000);


// Typing Effect

let text = "Welcome To My Website";
let i = 0;

function typing(){

if(i < text.length){

console.log(text.charAt(i));
i++;

}

}

setInterval(typing,300);


// Scroll Effect

window.addEventListener("scroll",()=>{

console.log(window.scrollY);

});

</script>

</body>
</html>
