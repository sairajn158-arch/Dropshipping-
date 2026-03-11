<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MyShop</title>

<style>
body{
    font-family: Arial;
    margin:0;
    background:#f1f3f6;
}

.header{
    background:#2874f0;
    color:white;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px;
}

.logo{
    font-size:22px;
    font-weight:bold;
}

.search input{
    padding:8px;
    width:250px;
}

.menu{
    font-weight:bold;
}

.products{
    display:grid;
    grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
    gap:20px;
    padding:20px;
}

.card{
    background:white;
    padding:15px;
    text-align:center;
    border-radius:6px;
}

.card img{
    width:100%;
}

.price{
    color:green;
    font-weight:bold;
}

button{
    background:#fb641b;
    color:white;
    border:none;
    padding:10px;
    cursor:pointer;
}

.cart{
    background:white;
    padding:20px;
    margin:20px;
}
</style>
</head>

<body>

<div class="header">
<div class="logo">MyShop</div>

<div class="search">
<input type="text" placeholder="Search products">
</div>

<div class="menu">
Cart: <span id="cart-count">0</span>
</div>
</div>

<div class="products">

<div class="card">
<img src="https://via.placeholder.com/200">
<h3>Smartphone</h3>
<p class="price">₹12000</p>
<button onclick="addCart()">Add to Cart</button>
</div>

<div class="card">
<img src="https://via.placeholder.com/200">
<h3>Headphones</h3>
<p class="price">₹1500</p>
<button onclick="addCart()">Add to Cart</button>
</div>

<div class="card">
<img src="https://via.placeholder.com/200">
<h3>Shoes</h3>
<p class="price">₹2500</p>
<button onclick="addCart()">Add to Cart</button>
</div>

<div class="card">
<img src="https://via.placeholder.com/200">
<h3>Laptop</h3>
<p class="price">₹55000</p>
<button onclick="addCart()">Add to Cart</button>
</div>

</div>

<script>
let cart = 0;

function addCart(){
    cart++;
    document.getElementById("cart-count").innerText = cart;
}
</script>

</body>
</html>
