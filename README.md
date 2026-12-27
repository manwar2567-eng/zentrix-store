
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ZENTRIX | Premium Online Store</title>
<meta name="description" content="Shop premium electronics, laptops, shoes, winter products and used cars at ZENTRIX.">

<style>
*{box-sizing:border-box}
:root{--gold:#e6b44c;--dark:#090d14;--panel:#151c28;--line:#303c50}
body{margin:0;background:var(--dark);color:white;font-family:Arial,sans-serif}
header{background:#101827;padding:17px 5%;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:10;border-bottom:1px solid var(--line)}
.logo{font-size:27px;font-weight:900;letter-spacing:3px;color:var(--gold)}
header small{font-size:10px;color:#bbb}
nav{display:flex;gap:17px}
nav a{color:white;text-decoration:none;font-size:13px}
nav a:hover{color:var(--gold)}
.hero{text-align:center;padding:75px 15px;background:linear-gradient(120deg,#111827,#29364b,#101827)}
.hero h1{font-size:42px;color:var(--gold);margin:0}
.hero p{color:#ddd;line-height:1.6}
button{cursor:pointer}
.gold{background:var(--gold);color:#111;border:0;border-radius:5px;padding:12px 17px;font-weight:bold}
.container{max-width:1200px;margin:auto;padding:30px 17px}
.heading{text-align:center;font-size:27px;margin-bottom:25px}
.heading span{color:var(--gold)}
.search{width:100%;padding:15px;background:var(--panel);border:1px solid var(--line);color:white;border-radius:6px;margin-bottom:18px}
.categories{display:flex;flex-wrap:wrap;justify-content:center;gap:9px;margin-bottom:25px}
.categories button{background:#202a39;color:white;border:1px solid var(--line);padding:10px 15px;border-radius:5px}
.categories button.active,.categories button:hover{background:var(--gold);color:#111}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:17px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:11px;overflow:hidden}
.card:hover{border-color:var(--gold)}
.mainphoto{width:100%;height:195px;object-fit:cover;border-radius:7px;background:#293343}
.thumbs{display:flex;gap:6px;margin-top:7px}
.thumbs img{width:33.33%;height:55px;object-fit:cover;border:2px solid transparent;border-radius:5px;cursor:pointer}
.thumbs img.selected{border-color:var(--gold)}
.card h3{font-size:16px;margin-bottom:5px}
.category{font-size:12px;color:#aeb8c8}
.price{font-size:21px;color:var(--gold);font-weight:bold;margin:12px 0}
.card-actions{display:grid;grid-template-columns:1fr 1fr;gap:7px}
.card-actions button{font-size:11px;padding:11px 5px}
.details-btn{background:#27364b;color:white;border:1px solid #4a5970;border-radius:5px}
.cart{background:var(--panel);padding:20px;border:1px solid var(--line);border-radius:10px;margin-top:35px}
.cart h2{text-align:center;color:var(--gold)}
.cartrow{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:12px 0;border-bottom:1px solid var(--line)}
.qty{display:flex;align-items:center;gap:7px}
.qty button,.remove{background:#34435a;color:white;border:0;padding:7px;border-radius:4px}
.remove{background:#8b3333}
.total{text-align:right;color:var(--gold);font-size:23px}
.empty{text-align:center;color:#aaa;padding:20px}
.note{font-size:12px;color:#aab4c4;line-height:1.6}
footer{text-align:center;background:#101827;padding:30px;margin-top:35px;color:#ccc}
footer h2{color:var(--gold);letter-spacing:3px}

/* Product details popup */
.modal{display:none;position:fixed;inset:0;background:#000d;z-index:30;overflow-y:auto;padding:20px}
.modal.show{display:flex;align-items:flex-start;justify-content:center}
.modal-box{background:#151c28;border:1px solid var(--gold);border-radius:12px;width:100%;max-width:650px;margin:auto;padding:20px;position:relative}
.close{position:absolute;right:15px;top:12px;background:#303c50;color:white;border:0;padding:9px 13px;border-radius:5px}
.modal-image{width:100%;height:260px;object-fit:contain;background:#202a39;border-radius:8px}
.modal-thumbs{display:flex;gap:8px;margin-top:8px}
.modal-thumbs img{width:33.33%;height:75px;object-fit:cover;border-radius:5px;border:2px solid transparent;cursor:pointer}
.modal-thumbs img.selected{border-color:var(--gold)}
.modal h2{color:var(--gold);padding-right:55px}
.modal-price{font-size:26px;color:var(--gold);font-weight:bold}
.specs{width:100%;border-collapse:collapse;margin:15px 0}
.specs td{padding:11px 7px;border-bottom:1px solid var(--line);font-size:13px}
.specs td:first-child{color:#b9c3d2;width:40%}
.modal h3{color:var(--gold)}
@media(max-width:600px){
 header{flex-wrap:wrap;gap:12px}
 nav{width:100%;justify-content:space-between}
 nav a{font-size:12px}
 .hero{padding:55px 15px}
 .hero h1{font-size:32px}
 .products{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
 .card{padding:8px}
 .mainphoto{height:140px}
 .thumbs img{height:42px}
 .card h3{font-size:14px}
 .card-actions{grid-template-columns:1fr}
 .modal{padding:10px}
 .modal-box{padding:14px}
}
</style>
</head>

<body>

<header>
<div>
<div class="logo">ZENTRIX</div>
<small>PREMIUM ONLINE STORE</small>
</div>
<nav>
<a href="#home">Home</a>
<a href="#shop">Shop</a>
<a href="#cart">Cart 🛒</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero" id="home">
<h1>WELCOME TO ZENTRIX</h1>
<p>Discover Electronics, Fashion, Cars & Winter Collections.</p>
<button class="gold" onclick="document.getElementById('shop').scrollIntoView({behavior:'smooth'})">EXPLORE STORE</button>
</section>

<main class="container" id="shop">
<h2 class="heading">OUR <span>COLLECTIONS</span></h2>

<input class="search" id="search" placeholder="Search products..." oninput="showProducts()">

<div class="categories">
<button class="active" onclick="filter('All',this)">All</button>
<button onclick="filter('Electronics',this)">Electronics</button>
<button onclick="filter('Laptops',this)">Laptops</button>
<button onclick="filter('Shoes',this)">Shoes</button>
<button onclick="filter('Winter',this)">Winter</button>
<button onclick="filter('Cars',this)">Used Cars</button>
</div>

<div class="products" id="products"></div>

<section class="cart" id="cart">
<h2>SHOPPING CART 🛒</h2>
<div id="cartitems"></div>
<h3 class="total" id="total">Total: $0.00</h3>
<p class="note">Prices shown in USD. Shipping and taxes are calculated separately.</p>
<button class="gold" style="width:100%" onclick="checkout()">PROCEED TO CHECKOUT</button>
</section>
</main>

<!-- PRODUCT DETAILS POPUP -->
<div class="modal" id="modal" onclick="if(event.target===this)closeDetails()">
<div class="modal-box">
<button class="close" onclick="closeDetails()">CLOSE ✕</button>
<div id="modalContent"></div>
</div>
</div>

<footer id="contact">
<h2>ZENTRIX</h2>
<p>Smart Shopping. Better Living.</p>
<p>International Online Shopping</p>
<p>Email: your-email@example.com</p>
<p>© 2026 ZENTRIX. All rights reserved.</p>
</footer>

<script>

const productsData=[

{
id:1,name:"Premium Smartphone",cat:"Electronics",price:999,
description:"A premium smartphone designed for everyday communication, photography, entertainment and productivity.",
images:[
"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=700",
"https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=700",
"https://images.unsplash.com/photo-1512499617640-c74ae3a79d37?w=700"
],
specs:[
["Product type","Smartphone"],
["Display","Large touchscreen display"],
["Storage","Choose available storage option"],
["Camera","Multi-camera system"],
["Connectivity","Check exact model for 5G support"],
["Colour","Check available colours"]
]},

{
id:2,name:"Samsung Smartphone",cat:"Electronics",price:699,
description:"A modern Android smartphone for communication, social media, photography and entertainment.",
images:[
"https://images.unsplash.com/photo-1598327105666-5b89351aff97?w=700",
"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=700",
"https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=700"
],
specs:[
["Product type","Android smartphone"],
["Display","Touchscreen"],
["Storage","Depends on selected model"],
["Camera","Rear and front cameras"],
["Operating system","Android (model dependent)"],
["Colour","Check availability"]
]},

{
id:3,name:"MacBook Laptop",cat:"Laptops",price:1299,
description:"Premium laptop for professional work, education, content creation and everyday productivity.",
images:[
"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=700",
"https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=700",
"https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=700"
],
specs:[
["Product type","Laptop"],
["Processor","Depends on selected model"],
["RAM","Choose available configuration"],
["Storage","SSD; capacity varies"],
["Display","High-resolution laptop screen"],
["Operating system","macOS (model dependent)"]
]},

{
id:4,name:"Gaming Laptop",cat:"Laptops",price:1099,
description:"Gaming and performance laptop suitable for gaming, entertainment and demanding computer tasks.",
images:[
"https://images.unsplash.com/photo-1593642702821-c8da6771f0c6?w=700",
"https://images.unsplash.com/photo-1603302576837-37561b2e2302?w=700",
"https://images.unsplash.com/photo-1588872657578-7efd1f1555ed?w=700"
],
specs:[
["Product type","Gaming laptop"],
["Processor","Varies by model"],
["RAM","Check selected configuration"],
["Graphics","Dedicated or integrated; model dependent"],
["Storage","SSD capacity varies"],
["Display","Gaming display; exact refresh rate varies"]
]},

{
id:5,name:"Wireless Headphones",cat:"Electronics",price:99,
description:"Wireless headphones designed for music, entertainment, calls and everyday listening.",
images:[
"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=700",
"https://images.unsplash.com/photo-1546435770-a3e426bf472b?w=700",
"https://images.unsplash.com/photo-1484704849700-f032a568e944?w=700"
],
specs:[
["Product type","Wireless headphones"],
["Connection","Bluetooth (model dependent)"],
["Microphone","Model dependent"],
["Battery","Check manufacturer specification"],
["Controls","Model dependent"],
["Colour","Check availability"]
]},

{
id:6,name:"Premium Smart Watch",cat:"Electronics",price:149,
description:"A stylish smartwatch for notifications, everyday convenience and activity tracking.",
images:[
"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=700",
"https://images.unsplash.com/photo-1508685096489-7aacd43bd3b1?w=700",
"https://images.unsplash.com/photo-1434493789847-2f02dc6ca35d?w=700"
],
specs:[
["Product type","Smartwatch"],
["Display","Digital display"],
["Connectivity","Model dependent"],
["Health features","Features vary by model"],
["Battery","Check manufacturer specification"],
["Strap","Style and size vary"]
]},

{
id:7,name:"Running Sneakers",cat:"Shoes",price:75,
description:"Sport-inspired sneakers designed for casual wear and everyday comfort.",
images:[
"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=700",
"https://images.unsplash.com/photo-1460353581641-37baddab0fa2?w=700",
"https://images.unsplash.com/photo-1495555961986-6d4c1ecb7be3?w=700"
],
specs:[
["Product type","Running sneakers"],
["Upper material","Depends on selected model"],
["Sole","Rubber or synthetic; model dependent"],
["Sizes","Confirm available sizes"],
["Colour","Confirm available colours"],
["Fit","Check product size guide"]
]},

{
id:8,name:"Sports Shoes",cat:"Shoes",price:89,
description:"Versatile sports shoes suitable for casual outfits and everyday activities.",
images:[
"https://images.unsplash.com/photo-1552346154-21d32810aba3?w=700",
"https://images.unsplash.com/photo-1600185365483-26d7a4cc7519?w=700",
"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=700"
],
specs:[
["Product type","Sports shoes"],
["Material","Model dependent"],
["Sole","Synthetic or rubber"],
["Sizes","Confirm stock"],
["Colour","Confirm stock"],
["Care","Follow material care instructions"]
]},

{
id:9,name:"Premium Winter Jacket",cat:"Winter",price:120,
description:"A winter jacket designed for cold-weather layering and everyday outdoor wear.",
images:[
"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=700",
"https://images.unsplash.com/photo-1544923246-77307dd654cb?w=700",
"https://images.unsplash.com/photo-1539533018447-63fcce2678e3?w=700"
],
specs:[
["Product type","Winter jacket"],
["Material","Confirm product label"],
["Insulation","Check selected model"],
["Sizes","Confirm available sizes"],
["Colour","Confirm available colours"],
["Season","Cold-weather collection"]
]},

{
id:10,name:"Electric Room Heater",cat:"Winter",price:85,
description:"A home heating product for cold weather. Always check the rated electrical specifications and safety instructions before use.",
images:[
"https://images.unsplash.com/photo-1484154218962-a197022b5858?w=700",
"https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?w=700",
"https://images.unsplash.com/photo-1631545806609-4d8a4a1f3c2b?w=700"
],
specs:[
["Product type","Electric room heater"],
["Power rating","Confirm on manufacturer label"],
["Voltage","Confirm local electrical compatibility"],
["Safety","Use according to manufacturer instructions"],
["Coverage","Depends on exact model"],
["Warranty","Confirm seller warranty"]
]},

{
id:11,name:"Winter Gloves",cat:"Winter",price:25,
description:"Winter gloves for cold-weather comfort and everyday outdoor use.",
images:[
"https://images.unsplash.com/photo-1516762689617-e1cffcef479d?w=700",
"https://images.unsplash.com/photo-1544923246-77307dd654cb?w=700",
"https://images.unsplash.com/photo-1457545195570-67f207084966?w=700"
],
specs:[
["Product type","Winter gloves"],
["Material","Check product label"],
["Sizes","Confirm availability"],
["Colour","Confirm availability"],
["Season","Winter"],
["Care","Follow garment care label"]
]},

{
id:12,name:"Used Sedan Car",cat:"Cars",price:8500,
description:"Used sedan listing. Actual vehicle details, photographs, service history and inspection report must be confirmed before purchase.",
images:[
"https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=700",
"https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=700",
"https://images.unsplash.com/photo-1503736334956-4c8f8e92946d?w=700"
],
specs:[
["Vehicle type","Used sedan"],
["Model year","To be confirmed"],
["Mileage","To be confirmed"],
["Engine","To be confirmed"],
["Transmission","To be confirmed"],
["Condition","Subject to inspection"],
["Registration","Verify documents before purchase"]
]},

{
id:13,name:"Used SUV Car",cat:"Cars",price:14500,
description:"Used SUV listing. Contact the seller for exact vehicle specifications, inspection details and ownership documents.",
images:[
"https://images.unsplash.com/photo-1519641471654-76ce0107ad1b?w=700",
"https://images.unsplash.com/photo-1518987048-93e29699e79a?w=700",
"https://images.unsplash.com/photo-1511919884226-fd3cad34687c?w=700"
],
specs:[
["Vehicle type","Used SUV"],
["Model year","To be confirmed"],
["Mileage","To be confirmed"],
["Engine","To be confirmed"],
["Transmission","To be confirmed"],
["Condition","Subject to inspection"],
["Registration","Verify documents before purchase"]
]}

];

let selected="All";
let cart=[];

function showProducts(){
const q=document.getElementById("search").value.toLowerCase();

const list=productsData.filter(p=>
(selected==="All"||p.cat===selected)&&
(p.name.toLowerCase().includes(q)||
p.cat.toLowerCase().includes(q))
);

document.getElementById("products").innerHTML=list.map(p=>`
<article class="card">
<img class="mainphoto" id="photo-${p.id}" src="${p.images[0]}" alt="${p.name}" loading="lazy">
<div class="thumbs">
${p.images.map((img,i)=>`
<img src="${img}" alt="Product photo ${i+1}"
class="${i===0?'selected':''}" loading="lazy"
onclick="changePhoto(${p.id},${i},this)">
`).join("")}
</div>
<h3>${p.name}</h3>
<div class="category">${p.cat}</div>
<div class="price">$${p.price.toLocaleString("en-US")}</div>
<div class="card-actions">
<button class="details-btn" onclick="openDetails(${p.id})">VIEW DETAILS</button>
<button class="gold" onclick="addToCart(${p.id})">ADD TO CART</button>
</div>
</article>
`).join("")||'<div class="empty">No products found.</div>';
}

function changePhoto(id,index,el){
const p=productsData.find(x=>x.id===id);
document.getElementById("photo-"+id).src=p.images[index];
el.parentElement.querySelectorAll("img").forEach(x=>x.classList.remove("selected"));
el.classList.add("selected");
}

function filter(cat,button){
selected=cat;
document.querySelectorAll(".categories button").forEach(x=>x.classList.remove("active"));
button.classList.add("active");
showProducts();
}

function openDetails(id){
const p=productsData.find(x=>x.id===id);

document.getElementById("modalContent").innerHTML=`
<h2>${p.name}</h2>
<img id="detailPhoto" class="modal-image" src="${p.images[0]}" alt="${p.name}">
<div class="modal-thumbs">
${p.images.map((img,i)=>`
<img src="${img}" class="${i===0?'selected':''}"
onclick="changeDetailPhoto('${img}',this)" alt="Product view ${i+1}">
`).join("")}
</div>
<p class="modal-price">$${p.price.toLocaleString("en-US")}</p>
<p class="note">${p.cat}</p>
<h3>Product Description</h3>
<p class="note">${p.description}</p>
<h3>Product Specifications</h3>
<table class="specs">
${p.specs.map(s=>`<tr><td>${s[0]}</td><td>${s[1]}</td></tr>`).join("")}
</table>
<button class="gold" style="width:100%" onclick="addToCart(${p.id});closeDetails()">ADD TO CART</button>
<p class="note">Please confirm the exact model, specifications, availability and warranty before ordering. Product photographs may be illustrative.</p>
`;

document.getElementById("modal").classList.add("show");
document.body.style.overflow="hidden";
}

function changeDetailPhoto(src,el){
document.getElementById("detailPhoto").src=src;
el.parentElement.querySelectorAll("img").forEach(x=>x.classList.remove("selected"));
el.classList.add("selected");
}

function closeDetails(){
document.getElementById("modal").classList.remove("show");
document.body.style.overflow="";
}

function addToCart(id){
const p=productsData.find(x=>x.id===id);
const item=cart.find(x=>x.id===id);
if(item)item.qty++;
else cart.push({...p,qty:1});
showCart();
}

function changeQty(id,amount){
const p=cart.find(x=>x.id===id);
if(!p)return;
p.qty+=amount;
if(p.qty<=0)cart=cart.filter(x=>x.id!==id);
showCart();
}

function removeItem(id){
cart=cart.filter(x=>x.id!==id);
showCart();
}

function showCart(){
const area=document.getElementById("cartitems");

if(cart.length===0){
area.innerHTML='<div class="empty">Your cart is empty.</div>';
}else{
area.innerHTML=cart.map(p=>`
<div class="cartrow">
<div>
<strong>${p.name}</strong><br>
<small>$${p.price.toLocaleString("en-US")} each</small>
</div>
<div class="qty">
<button onclick="changeQty(${p.id},-1)">−</button>
${p.qty}
<button onclick="changeQty(${p.id},1)">+</button>
<button class="remove" onclick="removeItem(${p.id})">Remove</button>
</div>
</div>
`).join("");
}

const total=cart.reduce((s,p)=>s+p.price*p.qty,0);
document.getElementById("total").innerText=
"Total: $"+total.toLocaleString("en-US",{minimumFractionDigits:2});
}

function checkout(){
if(cart.length===0){
alert("Your cart is empty!");
return;
}

alert("Your ZENTRIX cart is ready! Secure online payments will be activated after Nomod integration. No payment has been taken.");
}

showProducts();
showCart();

</script>
</body>
</html>
