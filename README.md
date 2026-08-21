<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>إيجاد خدمة 🇩🇿</title>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial,Tahoma,sans-serif;
background:#f5f7fa;
color:#172033
}
button,input,textarea,select{font:inherit}
button{cursor:pointer;border:0}
header{
height:65px;
background:#0f766e;
color:#fff;
display:flex;
align-items:center;
justify-content:space-between;
padding:0 5%;
position:sticky;
top:0;
z-index:20
}
.logo{font-size:21px;font-weight:800}
.container{width:min(1100px,94%);margin:auto}
.hero{
margin-top:22px;
padding:28px 20px;
border-radius:20px;
background:linear-gradient(135deg,#0f766e,#115e59);
color:#fff
}
.hero h1{margin:0 0 8px;font-size:30px}
.hero p{margin:0;opacity:.9}
.search{
margin-top:20px;
background:#fff;
padding:8px;
border-radius:13px;
display:grid;
grid-template-columns:1fr 190px 100px;
gap:8px
}
input,textarea,select{
width:100%;
border:1px solid #d9dee7;
border-radius:10px;
padding:12px;
outline:none;
background:#fff
}
input:focus,textarea:focus,select:focus{border-color:#0f766e}
.primary{
background:#0f766e;
color:#fff;
padding:11px 16px;
border-radius:10px
}
.white{
background:#fff;
color:#0f766e;
padding:10px 14px;
border-radius:10px
}
.section{margin-top:25px}
.title{
display:flex;
align-items:center;
justify-content:space-between;
margin-bottom:14px
}
.filters{
display:flex;
gap:7px;
overflow:auto
}
.filter{
background:#fff;
padding:9px 13px;
border-radius:20px;
white-space:nowrap
}
.filter.active{background:#0f766e;color:#fff}
.grid{
display:grid;
grid-template-columns:repeat(auto-fill,minmax(270px,1fr));
gap:15px
}
.card{
background:#fff;
border-radius:16px;
padding:17px;
box-shadow:0 4px 18px #0000000b
}
.card img{
width:100%;
height:160px;
object-fit:cover;
border-radius:12px;
margin-bottom:10px
}
.cat{color:#0f766e;font-size:13px;font-weight:bold}
.card h3{margin:7px 0}
.desc{color:#667085;line-height:1.6}
.location{color:#667085;font-size:13px}
.price{font-size:19px;color:#0f766e;font-weight:bold}
.cardbottom{
display:flex;
align-items:center;
justify-content:space-between;
gap:8px;
margin-top:14px
}
.empty{
background:#fff;
padding:30px;
border-radius:15px;
text-align:center;
color:#667085
}

/* النوافذ */
.overlay{
position:fixed;
inset:0;
background:rgba(0,0,0,.55);
display:flex;
align-items:center;
justify-content:center;
padding:15px;
z-index:100
}
.modal{
width:min(430px,100%);
max-height:90vh;
overflow:auto;
background:#fff;
border-radius:18px;
padding:20px;
box-shadow:0 15px 50px #0004
}
.modalhead{
display:flex;
align-items:center;
justify-content:space-between;
margin-bottom:15px
}
.close{
width:38px;
height:38px;
border-radius:50%;
background:#f1f3f5;
font-size:20px;
color:#333
}
.field{margin-bottom:12px}
.field label{
display:block;
font-size:14px;
font-weight:bold;
margin-bottom:6px
}
.password{
position:relative
}
.password button{
position:absolute;
left:8px;
top:7px;
background:none;
font-size:17px
}
.message{
padding:11px;
border-radius:9px;
background:#ecfdf3;
color:#047857;
margin-bottom:12px;
font-size:14px
}
.error{
background:#fef2f2;
color:#b91c1c
}
.link{
color:#0f766e;
font-weight:bold;
cursor:pointer;
text-align:center;
margin-top:14px
}
.hidden{display:none!important}

@media(max-width:650px){
header{padding:0 3%}
.hero h1{font-size:25px}
.search{display:block}
.search>*{margin-bottom:7px}
.grid{grid-template-columns:1fr}
}
</style>
</head>

<body>

<header>
<div class="logo">🔎 إيجاد خدمة 🇩🇿</div>

<div>
<button id="loginBtn" class="white" onclick="openLogin()">
تسجيل الدخول
</button>

<button id="logoutBtn" class="white hidden" onclick="logout()">
خروج
</button>
</div>
</header>


<main class="container">

<section class="hero">
<h1>إيجاد خدمة بسهولة</h1>
<p>ابحث عن الخدمات في ولايتك أو انشر خدمتك للزبائن.</p>

<div class="search">
<input id="search"
placeholder="ما الخدمة التي تبحث عنها؟"
oninput="loadServices()">

<select id="searchWilaya" onchange="loadServices()">
<option value="">كل الولايات</option>
</select>

<button class="primary" onclick="loadServices()">بحث</button>
</div>
</section>


<section class="section">

<div class="filters">

<button class="filter active" onclick="category('',this)">الكل</button>
<button class="filter" onclick="category('منزل',this)">🏠 منزل</button>
<button class="filter" onclick="category('تقنية',this)">💻 تقنية</button>
<button class="filter" onclick="category('تصميم',this)">🎨 تصميم</button>
<button class="filter" onclick="category('نقل',this)">🚗 نقل</button>
<button class="filter" onclick="category('أخرى',this)">📦 أخرى</button>

</div>

</section>.


<section class="section">

<div class="title">
<h2>الخدمات</h2>

<button class="primary" onclick="openService()">
+ نشر خدمة
</button>
</div>

<div id="services" class="grid"></div>

</section>

</main>


<!-- تسجيل الدخول -->

<div id="loginModal" class="overlay hidden">

<div class="modal">

<div class="modalhead">
<h2 id="authTitle">تسجيل الدخول</h2>

<button class="close" onclick="closeAll()">×</button>
</div>

<div id="authMsg"></div>

<div id="nameField" class="field hidden">
<label>الاسم الكامل</label>
<input id="name" placeholder="اكتب اسمك">
</div>

<div id="wilayaField" class="field hidden">
<label>الولاية</label>
<select id="accountWilaya"></select>
</div>

<div class="field">
<label>البريد الإلكتروني</label>
<input id="email" type="email" placeholder="example@email.com">
</div>

<div class="field">
<label>كلمة المرور</label>

<div class="password">
<input id="password" type="password">
<button type="button" onclick="togglePassword()">👁️</button>
</div>

</div>

<button class="primary" style="width:100%" onclick="submitAuth()">
<span id="authButton">دخول</span>
</button>

<div class="link" onclick="toggleAuth()" id="switchAuth">
إنشاء حساب جديد
</div>

</div>
</div>


<!-- نشر خدمة -->

<div id="serviceModal" class="overlay hidden">

<div class="modal">

<div class="modalhead">
<h2>نشر خدمة</h2>
<button class="close" onclick="closeAll()">×</button>
</div>

<div id="serviceMsg"></div>

<div class="field">
<label>اسم الخدمة *</label>
<input id="serviceTitle" placeholder="مثال: تصليح الهواتف">
</div>

<div class="field">
<label>الوصف</label>
<textarea id="serviceDesc" placeholder="اكتب تفاصيل خدمتك"></textarea>
</div>

<div class="field">
<label>التصنيف</label>
<select id="serviceCategory">
<option>منزل</option>
<option>تقنية</option>
<option>تصميم</option>
<option>نقل</option>
<option>أخرى</option>
</select>
</div>

<div class="field">
<label>الولاية *</label>
<select id="serviceWilaya"></select>
</div>

<div class="field">
<label>البلدية</label>
<input id="serviceCommune" placeholder="اسم البلدية">
</div>

<div class="field">
<label>السعر بالدينار</label>
<input id="servicePrice" type="number" min="0" placeholder="1500">
</div>

<div class="field">
<label>رابط صورة الخدمة</label>
<input id="serviceImage" placeholder="https://...">
</div>

<button class="primary" style="width:100%" onclick="createService()">
نشر الخدمة
</button>

</div>
</div>


<script>

/* ================================
   SUPABASE
================================ */

const SUPABASE_URL =
"https://hkeaubbiztxursxjcvcb.supabase.co";

const SUPABASE_KEY =
"ضع_هنا_مفتاح_sb_publishable_الخاص_بك";

const db =
supabase.createClient(
SUPABASE_URL,
SUPABASE_KEY
);


/* sb_publishable_fGfA9YCjvhW-25zDlLcgVg_72jHwvlu
   الولايات ا

const wilayas = [
"أدرار","الشلف","الأغواط","أم البواقي","باتنة",
"بجاية","بسكرة","بشار","البليدة","البويرة",
"تمنراست","تبسة","تلمسان","تيارت","تيزي وزو",
"الجزائر","الجلفة","جيجل","سطيف","سعيدة",
"سكيكدة","سيدي بلعباس","عنابة","قالمة","قسنطينة",
"المدية","مستغانم","المسيلة","معسكر","ورقلة",
"وهران","البيض","إليزي","برج بوعريريج","بومرداس",
"الطارف","تندوف","تيسمسيلت","الوادي","خنشلة",
"سوق أهراس","تيبازة","ميلة","عين الدفلى","النعامة",
"عين تموشنت","غرداية","غليزان",
"تيميمون","برج باجي مختار","أولاد جلال","بني عباس",
"عين صالح","عين قزام","تقرت","جانت","المغير",
"المنيعة"
];


/* ================================
   الحالة
================================ */

let user = null;
let selectedCategory = "";
let registerMode = false;


/* ================================
   تعبئة الولايات
================================ */

function fillWilayas(){

const selects = [
"searchWilaya",
"accountWilaya",
"serviceWilaya"
];

selects.forEach(id=>{

const select =
document.getElementById(id);

if(!select)return;

wilayas.forEach(w=>{

const option =
document.createElement("option");

option.value = w;
option.textContent = w;

select.appendChild(option);

});

});

}


/* ================================
   النوافذ
================================ */

function openLogin(){

document
.getElementById("loginModal")
.classList.remove("hidden");

}

function openService(){

if(!user){

openLogin();

return;

}

document
.getElementById("serviceModal")
.classList.remove("hidden");

}

function closeAll(){

document
.querySelectorAll(".overlay")
.forEach(x=>
x.classList.add("hidden")
);

}


/* ================================
   تبديل الدخول / التسجيل
================================ */

function toggleAuth(){

registerMode = !registerMode;

document.getElementById("authTitle")
.textContent =
registerMode
? "إنشاء حساب"
: "تسجيل الدخول";

document.getElementById("authButton")
.textContent =
registerMode
? "إنشاء الحساب"
: "دخول";

document.getElementById("switchAuth")
.textContent =
registerMode
? "لدي حساب بالفعل"
: "إنشاء حساب جديد";

document.getElementById("nameField")
.classList.toggle(
"hidden",
!registerMode
);

document.getElementById("wilayaField")
.classList.toggle(
"hidden",
!registerMode
);

}


/* ================================
   كلمة المرور
================================ */

function togglePassword(){

const input =
document.getElementById("password");

input.type =
input.type === "password"
? "text"
: "password";

}


/* ================================
   رسائل
================================ */

function authMessage(text,error=false){

document.getElementById("authMsg")
.innerHTML =
`<div class="message ${error?"error":""}">
${escapeHTML(text)}
</div>`;

}

function serviceMessage(text,error=false){

document.getElementById("serviceMsg")
.innerHTML =
`<div class="message ${error?"error":""}">
${escapeHTML(text)}
</div>`;

}


/* ================================
   التسجيل / الدخول
================================ */

async function submitAuth(){

const email =
document.getElementById("email")
.value.trim();

const password =
document.getElementById("password")
.value;

if(!email || !password){

authMessage(
"أدخل البريد الإلكتروني وكلمة المرور.",
true
);

return;

}


if(registerMode){

const name =
document.getElementById("name")
.value.trim();

const wilaya =
document.getElementById("accountWilaya")
.value;


if(!name){

authMessage(
"أدخل اسمك.",
true
);

return;

}


const result =
await db.auth.signUp({

email,
password,

options:{
data:{
full_name:name,
wilaya:wilaya
}
}

});


if(result.error){

authMessage(
result.error.message,
true
);

return;

}


authMessage(
"تم إنشاء الحساب بنجاح. إذا طُلب منك تأكيد البريد الإلكتروني، افتح بريدك وأكّد الحساب."
);

return;

}


const result =
await db.auth.signInWithPassword({

email,
password

});


if(result.error){

authMessage(
result.error.message,
true
);

return;

}

closeAll();

}


/* ================================
   المستخدم
================================ */

async function refreshUser(){

const result =
await db.auth.getUser();

user =
result.data.user || null;

document
.getElementById("loginBtn")
.classList.toggle(
"hidden",
!!user
);

document
.getElementById("logoutBtn")
.classList.toggle(
"hidden",
!user
);

}


/* ================================
   الخروج
================================ */

async function logout(){

await db.auth.signOut();

user = null;

}


/* ================================
   التصنيف
================================ */

function category(value,button){

selectedCategory = value;

document
.querySelectorAll(".filter")
.forEach(x=>
x.classList.remove("active")
);

button.classList.add("active");

loadServices();

}


/* ================================
   تحميل الخدمات
================================ */

async function loadServices(){

const box =
document.getElementById("services");

box.innerHTML =
`<div class="empty">جاري تحميل الخدمات...</div>`;


let query =
db
.from("services")
.select("*")
.order(
"created_at",
{ascending:false}
);


const search =
document.getElementById("search")
.value.trim();

const wilaya =
document.getElementById("searchWilaya")
.value;


if(search){

query =
query.or(
`title.ilike.%${search}%,description.ilike.%${search}%`
);

}

if(wilaya){

query =
query.eq(
"wilaya",
wilaya
);

}

if(selectedCategory){

query =
query.eq(
"category",
selectedCategory
);

}


const result =
await query;


if(result.error){

box.innerHTML =
`<div class="empty">
${escapeHTML(result.error.message)}
</div>`;

return;

}


if(!result.data.length){

box.innerHTML =
`<div class="empty">
لا توجد خدمات حاليًا.
</div>`;

return;

}


box.innerHTML =
result.data
.map(serviceCard)
.join("");

}


/* ================================
   بطاقة الخدمة
================================ */

function serviceCard(s){

const image =
s.image_url
?
`<img src="${escapeHTML(s.image_url)}"
onerror="this.style.display='none'">`
:"";


return `
<article class="card">

${image}

<div class="cat">
${escapeHTML(s.category || "أخرى")}
</div>

<h3>
${escapeHTML(s.title)}
</h3>

<div class="desc">
${escapeHTML(s.description || "لا يوجد وصف")}
</div>

<p class="location">
📍 ${escapeHTML(s.wilaya)}
${s.commune
? " - "+escapeHTML(s.commune)
:""}
</p>

<div class="cardbottom">

<div class="price">
${Number(s.price||0)
.toLocaleString("ar-DZ")} دج
</div>

<button class="primary"
onclick="requestService('${s.id}')">
طلب الخدمة
</button>

</div>

</article>
`;

}


/* ================================
   إنشاء خدمة
================================ */

async function createService(){

if(!user){

openLogin();

return;

}


const title =
document.getElementById("serviceTitle")
.value.trim();

const description =
document.getElementById("serviceDesc")
.value.trim();

const category =
document.getElementById("serviceCategory")
.value;

const wilaya =
document.getElementById("serviceWilaya")
.value;

const commune =
document.getElementById("serviceCommune")
.value.trim();

const price =
Number(
document.getElementById("servicePrice")
.value || 0
);

const image =
document.getElementById("serviceImage")
.value.trim() || null;


if(!title || !wilaya){

serviceMessage(
"أدخل اسم الخدمة والولاية.",
true
);

return;

}


const result =
await db
.from("services")
.insert({

user_id:user.id,
title,
description,
category,
wilaya,
commune,
price,
image_url:image

});


if(result.error){

serviceMessage(
result.error.message,
true
);

return;

}


closeAll();

loadServices();

alert("تم نشر الخدمة بنجاح ✅");

}


/* ================================
   طلب الخدمة
================================ */

async function requestService(serviceId){

if(!user){

openLogin();

return;

}


const message =
prompt(
"اكتب رسالة لصاحب الخدمة:"
);

if(message === null)return;


const result =
await db
.from("service_requests")
.insert({

service_id:serviceId,
client_id:user.id,
message,
status:"pending"

});


if(result.error){

alert(result.error.message);

return;

}


alert(
"تم إرسال طلبك بنجاح ✅"
);

}


/* ================================
   حماية النص
================================ */

function escapeHTML(value){

return String(value ?? "")
.replace(/&/g,"&amp;")
.replace(/</g,"&lt;")
.replace(/>/g,"&gt;")
.replace(/"/g,"&quot;")
.replace(/'/g,"&#039;");

}


/* ================================
   البداية
================================ */

fillWilayas();

refreshUser();

loadServices();


db.auth.onAuthStateChange(
async ()=>{
await refreshUser();
}
);

</script>

</body>
</html>
