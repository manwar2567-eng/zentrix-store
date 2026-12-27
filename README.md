
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZENTRIX | Premium Online Store</title>
<meta name="description" content="Shop premium electronics, smartphones, laptops and accessories at ZENTRIX.">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,Helvetica,sans-serif;color:#171717;background:#fff}
header{height:70px;border-bottom:1px solid #eee;display:flex;
align-items:center;justify-content:space-between;padding:0 6%;position:sticky;
top:0;background:#ffffffed;z-index:10}
.logo{font-size:27px;font-weight:800;letter-spacing:4px}
nav{display:flex;gap:22px}
nav a{color:#222;text-decoration:none;font-size:14px}
.cart{border:1px solid #ddd;padding:10px 16px;border-radius:25px;
background:white;cursor:pointer}
.hero{background:#f5f5f7;text-align:center;padding:75px 20px 65px}
.hero small{letter-spacing:3px;color:#777}
.hero h1{font-size:clamp(38px,7vw,65px);margin:18px 0 12px;letter-spacing:-2px}
.hero p{color:#666;font-size:17px;line-height:1.6}
.shopbtn{display:inline-block;background:#111;color:white;text-decoration:none;
padding:14px 28px;border-radius:30px;margin-top:25px}
.section{padding:55px 6%}
.section h2{font-size:30px;margin-bottom:10px}
.subtitle{color:#777;margin-bottom:28px}
.categories{display:flex;gap:12px;flex-wrap:wrap;margin:25px 0}
.categories button{border:1px solid #ddd;background:white;padding:11px 19px;
border-radius:25px;cursor:pointer}
.categories button.active{background:#111;color:white}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:25px}
.product{border:1px solid #eee;border-radius:16px;padding:14px;overflow:hidden}
.mainimg{width:100%;height:230px;object-fit:contain;background:#f6f6f7;
border-radius:12px;cursor:pointer}
.thumbs{display:flex;gap:8px;margin-top:9px}
.thumbs img{width:31%;height:65px;object-fit:contain;background:#f6f6f7;
border-radius:8px;cursor:pointer;border:1px solid #eee}
.product h3{font-size:18px;margin-top:17px}
.desc{font-size:13px;color:#777;line-height:1.5;margin:8px 0}
.price{font-size:20px;font-weight:bold;margin:12px 0}
.old{font-size:13px;color:#999;text-decoration:line-through;margin-left:8px}
.add{width:100%;padding:13px;background:#111;color:white;border:0;
border-radius:25px;cursor:pointer}
.add:hover,.shopbtn:hover{background:#444}
.features{background:#f6f6f7;padding:45px 6%;display:grid;
grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:25px;text-align:center}
.features h3{margin-bottom:8px}
.features p{font-size:13px;color:#777}
footer{background:#111;color:white;text-align:center;padding:35px 15px}
footer p{color:#aaa;font-size:13px;margin-top:10px}
.modal{display:none;position:fixed;inset:0;background:#0008;z-index:30;
align-items:center;justify-content:center;padding:15px}
.modalbox{background:white;padding:25px;border-radius:18px;width:100%;
max-width:430px;max-height:85vh;overflow:auto}
.modalbox h2{margin-bottom:18px}
.close{float:right;border:0;background:white;font-size:23px;cursor:pointer}
.cartline{display:flex;justify-content:space-between;gap:10px;
padding:13px 0;border-bottom:1px solid #eee;font-size:14px}
.checkout{display:block;width:100%;padding:15px;background:#111;color:white;
border:0;border-radius:25px;margin-top:20px;cursor:pointer}
input{width:100%;padding:13px;border:1px solid #ddd;border-radius:9px;margin:8px 0}
@media(max-width:600px){
header{padding:0 4%;height:62px}
.logo{font-size:21px}
nav{gap:10px}
nav a{font-size:12px}
.section{padding:40px 5%}
.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.product{padding:9px}
.mainimg{height:145px}
.thumbs img{height:43px}
.product h3{font-size:15px}
.desc{font-size:11px}
.price{font-size:16px}
.add{font-size:12px;padding:11px 5px}
}
</style>
</head>
<body>

<header>
<div class="logo">ZENTRIX</div>
<nav>
<a href="#home">Home</a>
<a href="#shop">Shop</a>
<a href="#about">About</a>
</nav>
<button class="cart" onclick="openCart()">Cart (<span id="count">0</span>)</button>
</header>

<section class="hero" id="home">
<small>THE PREMIUM COLLECTION</small>
<h1>Technology.<br>Beautifully Selected.</h1>
<p>Discover premium electronics and everyday essentials.<br>
A smarter way to shop online.</p>
<a href="#shop" class="shopbtn">Explore Collection</a>
</section>

<section class="section" id="shop">
<h2>Featured Products</h2>
<p class="subtitle">Discover your next favourite product.</p>

<div class="categories">
<button class="active" onclick="filterProducts('All',this)">All</button>
<button onclick="filterProducts('Phones',this)">Phones</button>
<button onclick="filterProducts('Laptops',this)">Laptops</button>
<button onclick="filterProducts('Audio',this)">Audio</button>
<button onclick="filterProducts('Gaming',this)">Gaming</button>
</div>

<div class="grid" id="products"></div>
</section>

<section class="features" id="about">
<div><h3>Premium Selection</h3><p>Carefully selected products.</p></div>
<div><h3>Secure Checkout</h3><p>Checkout through supported payment providers.</p></div>
<div><h3>Customer Support</h3><p>We're here to help you.</p></div>
<div><h3>Worldwide Shopping</h3><p>International customers welcome.</p></div>
</section>

<footer>
<h2>ZENTRIX</h2>
<p>Premium Online Shopping</p>
<p>Contact: support@yourdomain.com</p>
<p>© 2026 ZENTRIX. All rights reserved.</p>
</footer>

<div class="modal" id="cartModal">
<div class="modalbox">
<button class="close" onclick="closeCart()">×</button>
<h2>Your Shopping Cart</h2>
<div id="cartItems"></div>
<h3 style="margin-top:18px">Total: $<span id="total">0</span></h3>
<button class="checkout" onclick="checkout()">Continue to Checkout</button>
<p style="font-size:11px;color:#888;margin-top:12px">
Payment will be available after the Nomod checkout integration is configured.
</p>
</div>
</div>

<script>
const products = [
{
id:1, name:"Zentrix Pro Smartphone", category:"Phones",
price:899, old:1099,
desc:"Premium smartphone with an advanced camera, vibrant display and powerful performance.",
images:[
"https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=700",
"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=700",
"https://images.unsplash.com/photo-1598327105666-5b89351aff97?w=700"
]
},
{
id:2, name:"Premium Pro Laptop", category:"Laptops",
price:1499, old:1799,
desc:"Elegant laptop for productivity, creative work and everyday performance.",
images:[
"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=700",
"https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=700",
"https://images.unsplash.com/photo-1588872657578-7efd1f1555ed?w=700"
]
},
{
id:3, name:"Wireless Premium Headphones", category:"Audio",
price:249, old:329,
desc:"Comfortable wireless listening with rich sound and a modern design.",
images:[
"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=700",
"https://images.unsplash.com/photo-1546435770-a3e426bf472b?w=700",
"https://images.unsplash.com/photo-1484704849700-f032a568e944?w=700"
]
},
{
id:4, name:"Gaming Console Setup", category:"Gaming",
price:499, old:599,
desc:"A modern gaming experience for entertainment and immersive play.",
images:[
"https://images.unsplash.com/photo-1486572788966-cfd3df1f5b42?w=700",
"https://images.unsplash.com/photo-1606144042614-b2417e99c4e3?w=700",
"https://images.unsplash.com/photo-1592840496694-26d035b52b48?w=700"
]
}
];

let cart = [];

function renderProducts(category="All"){
const area=document.getElementById("products");
area.innerHTML="";
products.filter(p=>category==="All"||p.category===category)
.forEach(p=>{
const card=document.createElement("div");
card.className="product";
card.innerHTML=`
<img class="mainimg" id="main-${p.id}" src="${p.images[0]}" alt="${p.name}">
<div class="thumbs">
${p.images.map((img,i)=>`
<img src="${img}" alt="${p.name} view ${i+1}"
onclick="changeImage(${p.id},${i})">`).join("")}
</div>
<h3>${p.name}</h3>
<p class="desc">${p.desc}</p>
<div class="price">$${p.price}<span class="old">$${p.old}</span></div>
<button class="add" onclick="addToCart(${p.id})">Add to Cart</button>`;
area.appendChild(card);
});
}

function changeImage(id,index){
const p=products.find(x=>x.id===id);
document.getElementById("main-"+id).src=p.images[index];
}

function filterProducts(category,button){
document.querySelectorAll(".categories button").forEach(b=>b.classList.remove("active"));
button.classList.add("active");
renderProducts(category);
}

function addToCart(id){
const p=products.find(x=>x.id===id);
const item=cart.find(x=>x.id===id);
if(item)item.qty++;
else cart.push({...p,qty:1});
updateCart();
alert(p.name+" added to your cart!");
}

function updateCart(){
document.getElementById("count").textContent=
cart.reduce((sum,p)=>sum+p.qty,0);
document.getElementById("total").textContent=
cart.reduce((sum,p)=>sum+p.price*p.qty,0).toFixed(2);
document.getElementById("cartItems").innerHTML=cart.length?
cart.map(p=>`
<div class="cartline">
<span>${p.name} × ${p.qty}</span>
<strong>$${(p.price*p.qty).toFixed(2)}</strong>
</div>`).join(""):"Your cart is empty.";
}

function openCart(){
updateCart();
document.getElementById("cartModal").style.display="flex";
}
function closeCart(){
document.getElementById("cartModal").style.display="none";
}

function checkout(){
if(!cart.length){alert("Your cart is empty.");return;}
alert("Nomod checkout is not connected yet. A secure server-side checkout integration is required before accepting payments.");
}

renderProducts();
updateCart();
</script>
</body>
</html>
