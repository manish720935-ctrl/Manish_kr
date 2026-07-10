<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>D.N Jewellers | Since 2007</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;700&display=swap" rel="stylesheet">

<style>
*{
box-sizing:border-box;
margin:0;
padding:0;
font-family:Poppins,sans-serif;
}

body{
background:#faf8f3;
color:#222;
}

header{
background:#8b6508;
color:white;
padding:20px;
text-align:center;
}

header h1{
font-size:28px;
}

header p{
font-size:14px;
}

.container{
padding:15px;
}

.filters{
display:flex;
gap:10px;
overflow:auto;
margin-bottom:15px;
}

.filters button{
border:none;
background:#d4af37;
padding:10px 15px;
border-radius:20px;
cursor:pointer;
white-space:nowrap;
}

.products{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:15px;
}

.card{
background:white;
border-radius:15px;
padding:10px;
box-shadow:0 3px 10px #ddd;
animation:.3s;
}

.card img{
width:100%;
height:150px;
object-fit:cover;
border-radius:10px;
}

.card h3{
font-size:16px;
margin-top:8px;
}

.price{
color:#8b6508;
font-weight:bold;
}

.card button{
width:100%;
margin-top:8px;
padding:10px;
background:#8b6508;
color:white;
border:0;
border-radius:8px;
}

.cart-btn{
position:fixed;
right:20px;
bottom:80px;
background:#8b6508;
color:white;
width:60px;
height:60px;
border-radius:50%;
display:flex;
align-items:center;
justify-content:center;
font-size:22px;
z-index:10;
}

.whatsapp{
position:fixed;
bottom:15px;
right:20px;
background:#25d366;
color:white;
padding:12px 18px;
border-radius:30px;
text-decoration:none;
}

.modal{
display:none;
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:#0008;
z-index:20;
}

.box{
background:white;
width:90%;
max-height:90%;
overflow:auto;
margin:30px auto;
padding:20px;
border-radius:15px;
}

.cart-item{
border-bottom:1px solid #ddd;
padding:10px 0;
}

input,textarea{
width:100%;
padding:10px;
margin:7px 0;
border:1px solid #ccc;
border-radius:8px;
}

.action{
padding:8px;
border:none;
background:#8b6508;
color:white;
border-radius:5px;
}

.total{
font-size:20px;
font-weight:bold;
margin:15px 0;
}
</style>
</head>

<body>

<header>
<h1>D.N Jewellers</h1>
<p>since. 2007</p>
<p>Sujawalpur, Dholi Station, Muzaffarpur Bihar</p>
</header>

<div class="container">

<div class="filters">
<button onclick="filterProducts('all')">All</button>
<button onclick="filterProducts('chains')">Chains</button>
<button onclick="filterProducts('rings')">Rings</button>
<button onclick="filterProducts('bracelets')">Bracelets</button>
<button onclick="filterProducts('payals')">Payals</button>
<button onclick="filterProducts('coins')">Coins</button>
</div>

<div class="products" id="products"></div>

</div>


<div class="cart-btn" onclick="openCart()">
🛒 <span id="count">0</span>
</div>


<a class="whatsapp" target="_blank"
href="https://wa.me/917294142552">
Chat on WhatsApp
</a>


<div class="modal" id="cartModal">

<div class="box">

<h2>Your Cart</h2>

<div id="cartItems"></div>

<div class="total" id="total"></div>

<button class="action" onclick="showCheckout()">
Place Order
</button>

<button class="action" onclick="closeCart()">
Close
</button>

<div id="checkout" style="display:none">

<h3>Customer Details</h3>

<form id="orderForm"
action="https://formspree.io/f/xdarrvyw"
method="POST">

<input name="name" placeholder="Customer Name" required>

<input name="phone" placeholder="Phone Number" required>

<textarea name="address" placeholder="Delivery Address" required></textarea>

<textarea name="instructions" placeholder="Special Instructions"></textarea>

<input type="hidden" name="order_summary" id="summary">

<input type="hidden" name="total_amount" id="emailTotal">


<button class="action" type="submit">
Submit Order
</button>

</form>

</div>

</div>

</div>


<script>

const products=[
{
name:"Silver chain",
price:3500,
cat:"chains",
img:"https://i.ibb.co/FkDd50b1/fe30c2ec35154442c910fb43286b096d.jpg",
desc:"Premium chain design"
},
{
name:"Silver ring",
price:4500,
cat:"rings",
img:"https://i.ibb.co/3ydykw2C/327d2e5964fa66ad9569be9e5129c425.jpg",
desc:"Premium silver rings"
},
{
name:"Silver bracelet",
price:3000,
cat:"bracelets",
img:"https://i.ibb.co/qMDWTtsb/18b4d6e349f132e4cd5af6896212fb54.jpg",
desc:"Bracelets"
},
{
name:"Payal",
price:4550,
cat:"payals",
img:"https://i.ibb.co/5XkmWDjY/612855c6d8293cb9a886aa26164c291d.jpg",
desc:"C.B payals"
},
{
name:"Silver coins",
price:4300,
cat:"coins",
img:"https://i.ibb.co/RGdgQTG4/4458aa842627109084ba734f8d8638aa.jpg",
desc:"Coins in budget"
}
];

let cart=JSON.parse(localStorage.getItem("cart"))||[];

function display(list=products){

let box=document.getElementById("products");
box.innerHTML="";

list.forEach((p,i)=>{

box.innerHTML+=`

<div class="card">

<img loading="lazy" src="${p.img}" alt="${p.name}">

<h3>${p.name}</h3>

<p>${p.desc}</p>

<div class="price">₹${p.price}</div>

<button onclick="addCart(${i})">
Add to Cart
</button>

</div>

`;

});

}

display();

function filterProducts(cat){

if(cat=="all") display();

else display(products.filter(p=>p.cat==cat));

}

function addCart(i){

let item=cart.find(x=>x.name==products[i].name);

if(item)item.qty++;

else cart.push({...products[i],qty:1});

save();

}

function save(){

localStorage.setItem("cart",JSON.stringify(cart));

document.getElementById("count").innerHTML=
cart.reduce((a,b)=>a+b.qty,0);

}

save();function openCart(){

document.getElementById("cartModal").style.display="block";

renderCart();

}


function closeCart(){

document.getElementById("cartModal").style.display="none";

}


function renderCart(){

let box=document.getElementById("cartItems");

box.innerHTML="";

let total=0;


cart.forEach((item,i)=>{

let sub=item.price*item.qty;

total+=sub;


box.innerHTML+=`

<div class="cart-item">

<b>${item.name}</b><br>

₹${item.price} × ${item.qty}
= ₹${sub}

<br>

<button class="action" onclick="changeQty(${i},-1)">
-
</button>

<button class="action">
${item.qty}
</button>

<button class="action" onclick="changeQty(${i},1)">
+
</button>

<button class="action" onclick="removeItem(${i})">
Remove
</button>

</div>

`;

});


document.getElementById("total").innerHTML=
"Grand Total: ₹"+total;


let summary="";

cart.forEach(item=>{

summary+=
`${item.name} | Qty: ${item.qty} | Price: ₹${item.price}\n`;

});


document.getElementById("summary").value=summary;

document.getElementById("emailTotal").value=
"₹"+total;


}


function changeQty(i,num){

cart[i].qty+=num;

if(cart[i].qty<=0){

cart.splice(i,1);

}

save();

renderCart();

}



function removeItem(i){

cart.splice(i,1);

save();

renderCart();

}



function showCheckout(){

if(cart.length==0){

alert("Your cart is empty");

return;

}

document.getElementById("checkout").style.display="block";

renderCart();

}



// After successful Formspree submission
document.getElementById("orderForm").addEventListener(
"submit",
function(){

setTimeout(()=>{

alert(
"Order placed! D.N Jewellers will contact you on WhatsApp to confirm."
);

cart=[];

save();

},1000);

});

</script>


</body>
</html>
