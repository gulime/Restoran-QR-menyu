# Restoran-QR-menyu
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  New Content
</body>
</html> 
 
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QR Restaurant</title>

<style>
*{box-sizing:border-box}
body{margin:0;background:#f2f5f9;font-family:Arial,sans-serif;color:#222}
header{background:#142d4e;color:white;text-align:center;padding:22px}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:7px;background:white;padding:12px;position:sticky;top:0;z-index:5}
button{cursor:pointer;border:0;border-radius:8px;padding:11px 14px;font-weight:bold}
nav button{background:#e5ebf3}
nav button.active,.primary{background:#1769aa;color:white}
.container{max-width:1100px;margin:auto;padding:15px}
.page{display:none}
.page.active{display:block}
h2{color:#17385d}
.card,.order{background:white;padding:16px;border-radius:12px;margin:12px 0;box-shadow:0 2px 9px #0001}
input,select,textarea{width:100%;padding:12px;border:1px solid #ccd3df;border-radius:8px;margin:7px 0;font-size:15px}
.menu{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:14px}
.food{background:white;border-radius:12px;overflow:hidden;box-shadow:0 2px 8px #0001}
.food img{width:100%;height:145px;object-fit:cover}
.food-info{padding:12px}
.food-info button{width:100%}
.price{color:#13834b;font-weight:bold}
.cart-row{display:flex;justify-content:space-between;align-items:center;gap:8px;border-bottom:1px solid #eee;padding:10px 0}
.qty button{background:#e5ebf3;padding:6px 11px}
.primary{width:100%;margin-top:10px}
.total{font-size:20px;font-weight:bold;color:#13834b;margin:12px 0}
.status{display:inline-block;background:#fff0bd;padding:7px 10px;border-radius:7px;margin:7px 0}
.danger{background:#d93636;color:white}
.muted{color:#777}
.qr-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px}
.qr-card{text-align:center}
.qr-card img{width:150px;height:150px}
footer{text-align:center;background:#142d4e;color:white;padding:18px;margin-top:25px}
</style>
</head>

<body>

<header>
<h1>🍽️ QR RESTAURANT</h1>
<p>Elektron menyu va buyurtmalar tizimi</p>
</header>

<nav>
<button class="active" onclick="openPage('home',this)">🏠 Mijoz</button>
<button onclick="openPage('kitchen',this)">👨‍🍳 Oshxona</button>
<button onclick="openPage('waiter',this)">🧑‍🍽️ Ofitsiant</button>
<button onclick="openPage('tracking',this)">📦 Kuzatish</button>
<button onclick="openPage('qr',this)">📱 QR kodlar</button>
</nav>

<div class="container">

<section id="home" class="page active">
<h2>🍔 Elektron menyu</h2>

<div class="card">
<h3>Stolni tanlang</h3>
<select id="tableSelect" onchange="updateTable()"></select>
<p>Ofitsiant: <b id="waiterName">Ali</b></p>
</div>

<div class="card">
<h3>🛒 Savatcha</h3>
<div id="cartItems"><p class="muted">Savatcha bo'sh.</p></div>
<div class="total" id="cartTotal">Jami: 0 so'm</div>
<label>Buyurtmaga izoh:</label>
<textarea id="note" placeholder="Masalan: piyozsiz..."></textarea>
<button class="primary" onclick="sendOrder()">BUYURTMA BERISH</button>
</div>

<h2>Taomlar menyusi</h2>
<div class="menu" id="menu"></div>
</section>

<section id="kitchen" class="page">
<h2>👨‍🍳 Oshxona paneli</h2>
<div id="kitchenList"></div>
</section>

<section id="waiter" class="page">
<h2>🧑‍🍽️ Ofitsiant paneli</h2>
<div class="card">
<label>Ofitsiantni tanlang</label>
<select id="waiterFilter" onchange="renderWaiter()">
<option value="all">Barcha ofitsiantlar</option>
<option value="Ali">Ali</option>
<option value="Vali">Vali</option>
<option value="Madina">Madina</option>
<option value="Dilnoza">Dilnoza</option>
</select>
</div>
<div id="waiterList"></div>
</section>

<section id="tracking" class="page">
<h2>📦 Buyurtmani kuzatish</h2>
<div class="card">
<p>Tanlangan stol: <b id="trackingTable">1</b></p>
<div id="trackingResult">Buyurtma mavjud emas.</div>
</div>
</section>

<section id="qr" class="page">
<h2>📱 Stol QR kodlari</h2>
<p>QR kodlar internetga joylashtirilgan sayt manzili bilan ishlaydi.</p>
<div class="qr-grid" id="qrList"></div>
</section>

</div>

<footer>QR Restaurant © 2026</footer>

<script>
"use strict";

// TAOMLAR
const foods=[
{id:1,name:"Cheeseburger",price:28000,image:"https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600"},
{id:2,name:"Chicken Burger",price:26000,image:"https://images.unsplash.com/photo-1606755962773-d324e0a13086?w=600"},
{id:3,name:"Fri kartoshka",price:16000,image:"https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=600"},
{id:4,name:"Hot Dog",price:22000,image:"https://images.unsplash.com/photo-1612392062631-94dd858cba88?w=600"},
{id:5,name:"Pizza",price:55000,image:"https://images.unsplash.com/photo-1579751626657-72bc17010498?w=600"},
{id:6,name:"Coca Cola",price:10000,image:"https://images.unsplash.com/photo-1554866585-cd94860890b7?w=600"},
{id:7,name:"Fanta",price:10000,image:"https://images.unsplash.com/photo-1624517452488-04869289c4ca?w=600"},
{id:8,name:"Lavash",price:30000,image:"https://images.unsplash.com/photo-1529006557810-274b9b2fc783?w=600"},
{id:9,name:"Burger Combo",price:45000,image:"https://images.unsplash.com/photo-1550547660-d9450f859349?w=600"},
{id:10,name:"Salat",price:20000,image:"https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=600"}
];

const waiters=["Ali","Vali","Madina","Dilnoza"];
let cart=[];
let tableNumber=1;
const STORAGE_KEY="qr_restaurant_orders";

function money(n){
 return Number(n).toLocaleString("uz-UZ")+" so'm";
}

function getWaiter(table){
 return waiters[(Number(table)-1)%waiters.length];
}

// BUYURTMALARNI SAQLASH
function getOrders(){
 try{
  const raw=localStorage.getItem(STORAGE_KEY);
  const data=raw?JSON.parse(raw):[];
  return Array.isArray(data)?data:[];
 }catch(error){
  console.error("Saqlangan buyurtmalarni o'qishda xato:",error);
  return [];
 }
}

function saveOrders(orders){
 localStorage.setItem(STORAGE_KEY,JSON.stringify(orders));
}

// STOLLAR
function setupTables(){
 const select=document.getElementById("tableSelect");

 for(let i=1;i<=10;i++){
  const option=document.createElement("option");
  option.value=i;
  option.textContent=i+"-stol";
  select.appendChild(option);
 }

 const params=new URLSearchParams(location.search);
 const qrTable=Number(params.get("table"));

 if(qrTable>=1&&qrTable<=10){
  select.value=qrTable;
 }

 updateTable();
}

function updateTable(){
 tableNumber=Number(document.getElementById("tableSelect").value);
 document.getElementById("waiterName").textContent=getWaiter(tableNumber);
 renderTracking();
}

// MENYU
function renderMenu(){
 const menu=document.getElementById("menu");

 menu.innerHTML=foods.map(food=>`
  <div class="food">
   <img src="${food.image}" alt="${food.name}"
   onerror="this.src='https://placehold.co/500x300?text=Taom'">
   <div class="food-info">
    <h3>${food.name}</h3>
    <p class="price">${money(food.price)}</p>
    <button class="primary" onclick="addToCart(${food.id})">+ Savatchaga qo'shish</button>
   </div>
  </div>
 `).join("");
}

// SAVATCHA
function addToCart(id){
 const food=foods.find(f=>f.id===id);
 if(!food)return;

 const found=cart.find(x=>x.id===id);

 if(found)found.qty++;
 else cart.push({...food,qty:1});

 renderCart();
}

function changeQty(id,amount){
 const item=cart.find(x=>x.id===id);
 if(!item)return;

 item.qty+=amount;

 if(item.qty<=0){
  cart=cart.filter(x=>x.id!==id);
 }

 renderCart();
}

function renderCart(){
 const box=document.getElementById("cartItems");

 if(cart.length===0){
  box.innerHTML='<p class="muted">Savatcha bo\'sh.</p>';
 }else{
  box.innerHTML=cart.map(item=>`
   <div class="cart-row">
    <div>
     <b>${item.name}</b><br>
     ${money(item.price)} × ${item.qty}
    </div>
    <div class="qty">
     <button onclick="changeQty(${item.id},-1)">−</button>
     ${item.qty}
     <button onclick="changeQty(${item.id},1)">+</button>
    </div>
   </div>
  `).join("");
 }

 const total=cart.reduce((s,x)=>s+x.price*x.qty,0);
 document.getElementById("cartTotal").textContent="Jami: "+money(total);
}

// BUYURTMA BERISH
function sendOrder(){
 if(cart.length===0){
  alert("Avval menyudan taom tanlang va savatchaga qo'shing!");
  return;
 }

 const table=Number(document.getElementById("tableSelect").value);

 if(!table||table<1||table>10){
  alert("Stolni tanlang!");
  return;
 }

 const total=cart.reduce((s,x)=>s+x.price*x.qty,0);

 const order={
  id:Date.now(),
  table:table,
  waiter:getWaiter(table),
  items:cart.map(x=>({
   id:x.id,
   name:x.name,
   price:x.price,
   qty:x.qty
  })),
  total:total,
  note:document.getElementById("note").value.trim(),
  status:"Yangi",
  time:new Date().toLocaleString("uz-UZ")
 };

 try{
  const orders=getOrders();
  orders.push(order);
  saveOrders(orders);

  // Saqlanganini qayta tekshirish
  const check=getOrders();
  if(!check.some(x=>String(x.id)===String(order.id))){
   throw new Error("Buyurtma saqlanmadi");
  }

  cart=[];
  document.getElementById("note").value="";

  renderCart();
  renderAll();

  alert("Buyurtma muvaffaqiyatli yuborildi! Oshxona va ofitsiant panelini tekshiring.");

 }catch(error){
  console.error(error);
  alert("Buyurtmani saqlashda xato: "+error.message);
 }
}

// XAVFSIZ MATN
function safe(value){
 return String(value??"").replace(/[&<>"']/g,c=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}

// BUYURTMA KARTASI
function orderHTML(order,controls){
 const items=Array.isArray(order.items)?order.items:[];

 return `
 <div class="order">
  <h3>🍽️ ${safe(order.table)}-stol</h3>
  <p><b>Buyurtma raqami:</b> ${safe(order.id)}</p>
  <p><b>Ofitsiant:</b> ${safe(order.waiter)}</p>
  <p><b>Vaqt:</b> ${safe(order.time)}</p>
  <p><b>Taomlar:</b></p>
  <ul>
   ${items.map(x=>`<li>${safe(x.name)} — ${safe(x.qty)} dona</li>`).join("")}
  </ul>
  <p><b>Izoh:</b> ${safe(order.note||"Yo'q")}</p>
  <p><b>Jami:</b> ${money(order.total||0)}</p>
  <div class="status">Holati: ${safe(order.status)}</div>
  ${controls?`
   <label>Buyurtma holati:</label>
   <select onchange="changeStatus('${order.id}',this.value)">
    <option value="Yangi" ${order.status==="Yangi"?"selected":""}>Yangi</option>
    <option value="Tayyorlanmoqda" ${order.status==="Tayyorlanmoqda"?"selected":""}>Tayyorlanmoqda</option>
    <option value="Tayyor" ${order.status==="Tayyor"?"selected":""}>Tayyor</option>
   </select>
   <button class="danger" onclick="deleteOrder('${order.id}')">Buyurtmani o'chirish</button>
  `:""}
 </div>`;
}

// OSHXONA PANELI
function renderKitchen(){
 const box=document.getElementById("kitchenList");
 const orders=getOrders().slice().reverse();

 if(orders.length===0){
  box.innerHTML='<p class="muted">Hozircha buyurtmalar yo\'q.</p>';
  return;
 }

 box.innerHTML=orders.map(o=>orderHTML(o,true)).join("");
}

// OFITSIANT PANELI
function renderWaiter(){
 const box=document.getElementById("waiterList");
 const filter=document.getElementById("waiterFilter").value;
 let orders=getOrders().slice().reverse();

 if(filter!=="all"){
  orders=orders.filter(o=>o.waiter===filter);
 }

 if(orders.length===0){
  box.innerHTML='<p class="muted">Hozircha buyurtmalar yo\'q.</p>';
  return;
 }

 box.innerHTML=orders.map(o=>orderHTML(o,false)).join("");
}

// STATUSNI O'ZGARTIRISH
function changeStatus(id,status){
 const orders=getOrders();
 const order=orders.find(x=>String(x.id)===String(id));

 if(!order)return;

 order.status=status;
 saveOrders(orders);
 renderAll();
}

// BUYURTMANI O'CHIRISH
function deleteOrder(id){
 if(!confirm("Buyurtmani o'chirmoqchimisiz?"))return;

 const orders=getOrders().filter(x=>String(x.id)!==String(id));
 saveOrders(orders);
 renderAll();
}

// MIJOZ KUZATUVI
function renderTracking(){
 const box=document.getElementById("trackingResult");
 document.getElementById("trackingTable").textContent=tableNumber+"-stol";

 const order=getOrders()
  .filter(x=>Number(x.table)===tableNumber)
  .sort((a,b)=>Number(b.id)-Number(a.id))[0];

 if(!order){
  box.innerHTML='<p class="muted">Bu stol uchun buyurtma yo\'q.</p>';
  return;
 }

 box.innerHTML=`
  <p><b>Buyurtma:</b> ${safe(order.id)}</p>
  <p><b>Ofitsiant:</b> ${safe(order.waiter)}</p>
  <p><b>Holati:</b> <span class="status">${safe(order.status)}</span></p>
  <p><b>Jami:</b> ${money(order.total)}</p>
 `;
}

// QR KODLAR
function renderQR(){
 const box=document.getElementById("qrList");
 const base=location.href.split("?")[0];

 box.innerHTML=Array.from({length:10},(_,i)=>{
  const table=i+1;
  const url=base+"?table="+table;
  const qr="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data="+encodeURIComponent(url);

  return `
   <div class="card qr-card">
    <h3>${table}-stol</h3>
    <img src="${qr}" alt="QR kod">
    <p>Ofitsiant: ${getWaiter(table)}</p>
   </div>
  `;
 }).join("");
}

// HAMMA PANELNI YANGILASH
function renderAll(){
 renderKitchen();
 renderWaiter();
 renderTracking();
}

// SAHIFA ALMASHTIRISH
function openPage(id,button){
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 document.getElementById(id).classList.add("active");

 document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");

 renderAll();
}

// BOSHQA OYNADAGI O'ZGARISHLAR
window.addEventListener("storage",function(e){
 if(e.key===STORAGE_KEY)renderAll();
});

// DASTURNI ISHGA TUSHIRISH
setupTables();
renderMenu();
renderCart();
renderQR();
renderAll();

</script>
