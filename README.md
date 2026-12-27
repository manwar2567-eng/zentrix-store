# zentrix-store
Premium Zentrix # zentrix-store
Premium Zentrix Online 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZENTRIX | Online Store</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f5f8;color:#172033}
header{background:#101827;color:white;padding:20px;text-align:center}
header h1{font-size:32px;margin:5px;color:#f5a623}
header p{margin:5px}
nav{background:#202d40;padding:13px;text-align:center}
nav a{color:white;text-decoration:none;margin:0 9px;font-size:14px}
.hero{background:linear-gradient(120deg,#111827,#344767);color:white;text-align:center;padding:55px 15px}
.hero h2{font-size:32px}
.hero button,.buy{background:#f5a623;color:#111;border:0;padding:12px 20px;border-radius:6px;font-weight:bold;cursor:pointer}
.container{padding:20px;max-width:1100px;margin:auto}
h2{text-align:center}
.search{width:100%;padding:14px;border:1px solid #ccc;border-radius:7px;margin-bottom:18px}
.categories{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-bottom:20px}
.categories button{padding:10px 14px;border:0;background:#202d40;color:white;border-radius:5px;cursor:pointer}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:15px}
.card{background:white;border-radius:10px;padding:13px;text-align:center;box-shadow:0 2px 10px #0001}
.photo{height:125px;background:#e8edf5;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:55px}
.card h3{font-size:16px}
.price{font-size:19px;font-weight:bold;color:#d58b00}
.buy{width:100%;margin-top:8px}
.cart{background:#fff;padding:18px;border-radius:10px;margin-top:25px}
footer{background:#101827;color:white;text-align:center;padding:25px;margin-top:30px}
footer a{color:#f5a623}
</style>
</head>
<body>

<header>
<h1>ZENTRIX</h1>
<p>Your World of Smart Shopping</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#shop">Shop</a>
<a href="#cart">Cart</a>
<a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
<h2>WELCOME TO ZENTRIX</h2>
<p>Discover Electronics, Fashion, Cars & Winter Products</p>
<button onclick="document.getElementById('shop').scrollIntoView()">SHOP NOW</button>
</section>

<div class="container" id="shop">
<h2>Our Collections</h2>

<input class="search" id="search" placeholder="Search products..." oninput="showProducts()">

<div class="categories">
<button onclick="filter('All')">All</button>
<button onclick="filter('Electronics')">Electronics</button>
<button onclick="filter('Laptops')">Laptops</button>
<button onclick="filter('Shoes')">Shoes</button>
<button onclick="filter('Cars')">Used Cars</button>
<button onclick="filter('Winter')">Winter</button>
</div>

<div class="products" id="products"></div>

<div class="cart" id="cart">
<h2>Shopping Cart 🛒</h2>
<div id="cartitems">Your cart is empty.</div>
<h3 id="total">Total: $0</h3>
<button class="buy" onclick="checkout()">ORDER NOW</button>
</div>
</div>

<footer id="contact">
<h2>ZENTRIX</h2>
<p>Smart Shopping. Better Living.</p>
<p>Email: your-email@example.com</p>
<p>International online shopping</p>
<p>© 2026 ZENTRIX. All rights reserved.</p>
</footer>

<script>
const products=[
{name:"iPhone Pro",price:999,cat:"Electronics",icon:"📱"},
{name:"Samsung Smartphone",price:699,cat:"Electronics",icon:"📲"},
{name:"MacBook Laptop",price:1299,cat:"Laptops",icon:"💻"},
{name:"Gaming Laptop",price:1099,cat:"Laptops",icon:"🎮"},
{name:"Wireless Headphones",price:99,cat:"Electronics",icon:"🎧"},
{name:"Smart Watch",price:149,cat:"Electronics",icon:"⌚"},
{name:"Running Shoes",price:75,cat:"Shoes",icon:"👟"},
{name:"Sports Shoes",price:89,cat:"Shoes",icon:"👞"},
{name:"Winter Jacket",price:120,cat:"Winter",icon:"🧥"},
{name:"Electric Heater",price:85,cat:"Winter",icon:"🔥"},
{name:"Winter Gloves",price:25,cat:"Winter",icon:"🧤"},
{name:"Used Sedan Car",price:8500,cat:"Cars",icon:"🚗"},
{name:"Used SUV Car",price:14500,cat:"Cars",icon:"🚙"}
];

let selected="All";
let cart=[];

function showProducts(){
let q=document.getElementById("search").value.toLowerCase();
let list=products.filter(p=>(selected==="All"||p.cat===selected)&&p.name.toLowerCase().includes(q));
document.getElementById("products").innerHTML=list.map(p=>`
<div class="card">
<div class="photo">${p.icon}</div>
<h3>${p.name}</h3>
<p>${p.cat}</p>
<div class="price">$${p.price.toLocaleString("en-US")}</div>
<button class="buy" onclick="add('${p.name}')">Add to Cart</button>
</div>`).join("");
}

function filter(category){
selected=category;
showProducts();
}

function add(name){
let p=products.find(x=>x.name===name);
cart.push(p);
showCart();
}

function showCart(){
document.getElementById("cartitems").innerHTML=cart.length?
cart.map((p,i)=>`<p>${p.name} - $${p.price} <button onclick="removeItem(${i})">Remove</button></p>`).join(""):"Your cart is empty.";
let total=cart.reduce((sum,p)=>sum+p.price,0);
document.getElementById("total").innerText="Total: $"+total.toLocaleString("en-US");
}

function removeItem(i){
cart.splice(i,1);
showCart();
}

function checkout(){
if(cart.length===0){
alert("Your cart is empty!");
return;
}
alert("Thank you for shopping at ZENTRIX! Online payment is not connected yet. Please contact the store to complete your order.");
}

showProducts();
</script>
</body>
</html>
 Store

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZENTRIX | Online Store</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f5f8;color:#172033}
header{background:#101827;color:white;padding:20px;text-align:center}
header h1{font-size:32px;margin:5px;color:#f5a623}
header p{margin:5px}
nav{background:#202d40;padding:13px;text-align:center}
nav a{color:white;text-decoration:none;margin:0 9px;font-size:14px}
.hero{background:linear-gradient(120deg,#111827,#344767);color:white;text-align:center;padding:55px 15px}
.hero h2{font-size:32px}
.hero button,.buy{background:#f5a623;color:#111;border:0;padding:12px 20px;border-radius:6px;font-weight:bold;cursor:pointer}
.container{padding:20px;max-width:1100px;margin:auto}
h2{text-align:center}
.search{width:100%;padding:14px;border:1px solid #ccc;border-radius:7px;margin-bottom:18px}
.categories{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-bottom:20px}
.categories button{padding:10px 14px;border:0;background:#202d40;color:white;border-radius:5px;cursor:pointer}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:15px}
.card{background:white;border-radius:10px;padding:13px;text-align:center;box-shadow:0 2px 10px #0001}
.photo{height:125px;background:#e8edf5;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:55px}
.card h3{font-size:16px}
.price{font-size:19px;font-weight:bold;color:#d58b00}
.buy{width:100%;margin-top:8px}
.cart{background:#fff;padding:18px;border-radius:10px;margin-top:25px}
footer{background:#101827;color:white;text-align:center;padding:25px;margin-top:30px}
footer a{color:#f5a623}
</style>
</head>
<body>

<header>
<h1>ZENTRIX</h1>
<p>Your World of Smart Shopping</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#shop">Shop</a>
<a href="#cart">Cart</a>
<a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
<h2>WELCOME TO ZENTRIX</h2>
<p>Discover Electronics, Fashion, Cars & Winter Products</p>
<button onclick="document.getElementById('shop').scrollIntoView()">SHOP NOW</button>
</section>

<div class="container" id="shop">
<h2>Our Collections</h2>

<input class="search" id="search" placeholder="Search products..." oninput="showProducts()">

<div class="categories">
<button onclick="filter('All')">All</button>
<button onclick="filter('Electronics')">Electronics</button>
<button onclick="filter('Laptops')">Laptops</button>
<button onclick="filter('Shoes')">Shoes</button>
<button onclick="filter('Cars')">Used Cars</button>
<button onclick="filter('Winter')">Winter</button>
</div>

<div class="products" id="products"></div>

<div class="cart" id="cart">
<h2>Shopping Cart 🛒</h2>
<div id="cartitems">Your cart is empty.</div>
<h3 id="total">Total: $0</h3>
<button class="buy" onclick="checkout()">ORDER NOW</button>
</div>
</div>

<footer id="contact">
<h2>ZENTRIX</h2>
<p>Smart Shopping. Better Living.</p>
<p>Email: your-email@example.com</p>
<p>International online shopping</p>
<p>© 2026 ZENTRIX. All rights reserved.</p>
</footer>

<script>
const products=[
{name:"iPhone Pro",price:999,cat:"Electronics",icon:"📱"},
{name:"Samsung Smartphone",price:699,cat:"Electronics",icon:"📲"},
{name:"MacBook Laptop",price:1299,cat:"Laptops",icon:"💻"},
{name:"Gaming Laptop",price:1099,cat:"Laptops",icon:"🎮"},
{name:"Wireless Headphones",price:99,cat:"Electronics",icon:"🎧"},
{name:"Smart Watch",price:149,cat:"Electronics",icon:"⌚"},
{name:"Running Shoes",price:75,cat:"Shoes",icon:"👟"},
{name:"Sports Shoes",price:89,cat:"Shoes",icon:"👞"},
{name:"Winter Jacket",price:120,cat:"Winter",icon:"🧥"},
{name:"Electric Heater",price:85,cat:"Winter",icon:"🔥"},
{name:"Winter Gloves",price:25,cat:"Winter",icon:"🧤"},
{name:"Used Sedan Car",price:8500,cat:"Cars",icon:"🚗"},
{name:"Used SUV Car",price:14500,cat:"Cars",icon:"🚙"}
];

let selected="All";
let cart=[];

function showProducts(){
let q=document.getElementById("search").value.toLowerCase();
let list=products.filter(p=>(selected==="All"||p.cat===selected)&&p.name.toLowerCase().includes(q));
document.getElementById("products").innerHTML=list.map(p=>`
<div class="card">
<div class="photo">${p.icon}</div>
<h3>${p.name}</h3>
<p>${p.cat}</p>
<div class="price">$${p.price.toLocaleString("en-US")}</div>
<button class="buy" onclick="add('${p.name}')">Add to Cart</button>
</div>`).join("");
}

function filter(category){
selected=category;
showProducts();
}

function add(name){
let p=products.find(x=>x.name===name);
cart.push(p);
showCart();
}

function showCart(){
document.getElementById("cartitems").innerHTML=cart.length?
cart.map((p,i)=>`<p>${p.name} - $${p.price} <button onclick="removeItem(${i})">Remove</button></p>`).join(""):"Your cart is empty.";
let total=cart.reduce((sum,p)=>sum+p.price,0);
document.getElementById("total").innerText="Total: $"+total.toLocaleString("en-US");
}

function removeItem(i){
cart.splice(i,1);
showCart();
}

function checkout(){
if(cart.length===0){
alert("Your cart is empty!");
return;
}
alert("Thank you for shopping at ZENTRIX! Online payment is not connected yet. Please contact the store to complete your order.");
}

showProducts();
</script>
</body>
</html>
