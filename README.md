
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

.logo{
font-size:21px;
font-weight:800
}

.header-btn{
background:#fff;
color:#0f766e;
padding:9px 16px;
border-radius:9px;
font-weight:bold
}

.container{
width:min(1100px,94%);
margin:auto
}

.hero{
margin-top:22px;
padding:28px 20px;
border-radius:20px;
background:linear-gradient(135deg,#0f766e,#115e59);
color:#fff
}

.hero h1{
margin:0 0 8px;
font-size:30px
}

.hero p{
margin:0;
opacity:.9
}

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

input:focus,
textarea:focus,
select:focus{
border-color:#0f766e
}

.search button,
.primary{
background:#0f766e;
color:#fff;
border-radius:10px;
font-weight:bold
}

.search button{
padding:12px
}

.section-title{
display:flex;
align-items:center;
justify-content:space-between;
margin:30px 0 15px
}

.section-title h2{
margin:0;
font-size:22px
}

.count{
color:#687386;
font-size:14px
}

.services{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:16px;
padding-bottom:35px
}

.card{
background:#fff;
border:1px solid #e6e9ef;
border-radius:15px;
padding:18px;
box-shadow:0 3px 12px rgba(0,0,0,.04);
transition:.2s
}

.card:hover{
transform:translateY(-3px);
box-shadow:0 8px 22px rgba(0,0,0,.08)
}

.card-top{
display:flex;
align-items:center;
gap:12px;
margin-bottom:14px
}

.avatar{
width:48px;
height:48px;
border-radius:50%;
background:#d9f3ef;
color:#0f766e;
display:flex;
align-items:center;
justify-content:center;
font-size:22px;
font-weight:bold
}

.card h3{
margin:0 0 4px;
font-size:18px
}

.provider{
font-size:13px;
color:#687386
}

.category{
display:inline-block;
background:#ecfdf5;
color:#0f766e;
padding:5px 9px;
border-radius:20px;
font-size:12px;
margin-bottom:10px
}

.description{
color:#596579;
font-size:14px;
line-height:1.7;
min-height:48px
}

.location{
color:#687386;
font-size:13px;
margin:12px 0
}

.card-footer{
display:flex;
align-items:center;
justify-content:space-between;
border-top:1px solid #edf0f4;
padding-top:13px
}

.price{
font-weight:bold;
color:#0f766e
}

.contact{
background:#0f766e;
color:#fff;
padding:8px 13px;
border-radius:8px;
font-size:13px
}

.empty{
grid-column:1/-1;
background:#fff;
border-radius:15px;
padding:35px;
text-align:center;
color:#687386
}

.modal{
display:none;
position:fixed;
inset:0;
background:rgba(0,0,0,.5);
z-index:100;
align-items:center;
justify-content:center;
padding:20px
}

.modal.show{
display:flex
}

.modal-box{
background:#fff;
width:min(520px,100%);
border-radius:18px;
padding:24px;
max-height:90vh;
overflow:auto
}

.modal-header{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:20px
}

.modal-header h2{
margin:0
}

.close{
background:#f1f3f5;
width:35px;
height:35px;
border-radius:50%;
font-size:20px
}

.form-group{
margin-bottom:14px
}

.form-group label{
display:block;
font-weight:bold;
font-size:14px;
margin-bottom:7px
}

textarea{
min-height:100px;
resize:vertical
}

.form-actions{
display:flex;
gap:8px;
margin-top:20px
}

.form-actions button{
flex:1;
padding:12px;
border-radius:10px
}

.cancel{
background:#eef1f4
}

footer{
background:#172033;
color:#fff;
padding:25px 5%;
text-align:center;
font-size:13px
}

.loading{
grid-column:1/-1;
text-align:center;
padding:35px;
color:#687386
}

.toast{
position:fixed;
bottom:20px;
left:20px;
background:#172033;
color:#fff;
padding:12px 18px;
border-radius:10px;
display:none;
z-index:200
}

.toast.show{
display:block
}

@media(max-width:800px){
.services{
grid-template-columns:repeat(2,1fr)
}

.search{
grid-template-columns:1fr 1fr
}

.search button{
grid-column:1/-1
}
}

@media(max-width:550px){
header{
padding:0 4%
}

.logo{
font-size:18px
}

.header-btn{
padding:8px 11px;
font-size:13px
}

.hero{
padding:22px 16px
}

.hero h1{
font-size:24px
}

.search{
grid-template-columns:1fr
}

.search button{
grid-column:auto
}

.services{
grid-template-columns:1fr
}
}
</style>
</head>

<body>

<header>
<div class="logo">إيجاد خدمة 🇩🇿</div>
<button class="header-btn" onclick="openModal()">
أضف خدمتك
</button>
</header>

<main class="container">

<section class="hero">
<h1>ابحث عن الخدمة التي تحتاجها</h1>
<p>اعثر على مقدمي الخدمات بالقرب منك في الجزائر بسهولة.</p>

<div class="search">
<input
id="searchInput"
type="search"
placeholder="مثلاً: كهربائي، مصمم، مصلح سيارات..."
oninput="filterServices()"
>

<select id="categoryFilter" onchange="filterServices()">
<option value="">كل التصنيفات</option>
<option value="منزل">المنزل</option>
<option value="تقنية">تقنية</option>
<option value="تعليم">تعليم</option>
<option value="نقل">نقل</option>
<option value="تصميم">تصميم</option>
<option value="صيانة">صيانة</option>
<option value="أخرى">أخرى</option>
</select>

<button onclick="filterServices()">بحث</button>
</div>
</section>

<div class="section-title">
<h2>الخدمات المتاحة</h2>
<span class="count" id="serviceCount">0 خدمة</span>
</div>

<section id="services" class="services">
<div class="loading">جاري تحميل الخدمات...</div>
</section>

</main>

<footer>
© 2026 إيجاد خدمة 🇩🇿 — منصة للعثور على مقدمي الخدمات في الجزائر
</footer>

<!-- Modal -->
<div class="modal" id="serviceModal">

<div class="modal-box">

<div class="modal-header">
<h2>إضافة خدمتك</h2>
<button class="close" onclick="closeModal()">×</button>
</div>

<form id="serviceForm">

<div class="form-group">
<label>اسم الخدمة</label>
<input
id="serviceName"
required
placeholder="مثلاً: تصليح مكيفات"
>
</div>

<div class="form-group">
<label>اسم مقدم الخدمة</label>
<input
id="providerName"
required
placeholder="اسمك أو اسم النشاط"
>
</div>

<div class="form-group">
<label>التصنيف</label>
<select id="serviceCategory" required>
<option value="">اختر التصنيف</option>
<option value="منزل">المنزل</option>
<option value="تقنية">تقنية</option>
<option value="تعليم">تعليم</option>
<option value="نقل">نقل</option>
<option value="تصميم">تصميم</option>
<option value="صيانة">صيانة</option>
<option value="أخرى">أخرى</option>
</select>
</div>

<div class="form-group">
<label>الولاية / المدينة</label>
<input
id="serviceLocation"
required
placeholder="مثلاً: الجزائر العاصمة"
>
</div>

<div class="form-group">
<label>السعر</label>
<input
id="servicePrice"
placeholder="مثلاً: ابتداءً من 1500 دج"
>
</div>

<div class="form-group">
<label>رقم الهاتف</label>
<input
id="servicePhone"
type="tel"
required
placeholder="05xxxxxxxx"
>
</div>

<div class="form-group">
<label>وصف الخدمة</label>
<textarea
id="serviceDescription"
required
placeholder="اكتب وصفاً مختصراً للخدمة..."
></textarea>
</div>

<div class="form-actions">
<button type="button" class="cancel" onclick="closeModal()">
إلغاء
</button>

<button type="submit" class="primary">
إضافة الخدمة
</button>
</div>

</form>

</div>
</div>

<div class="toast" id="toast"></div>

<script>

/* =========================================
   إعداد Supabase
   ضع بيانات مشروعك هنا
========================================= */

const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
sb_publishable_fGfA9YCjvhW-25zDlLcgVg_72jHwvlu
let supabaseClient = null;

if (
SUPABASE_URL !== "YOUR_SUPABASE_URL" &&
SUPABASE_ANON_KEY !== "YOUR_SUPABASE_ANON_KEY"
) {
supabaseClient = window.supabase.createClient(
SUPABASE_URL,
SUPABASE_ANON_KEY
);
}

/* =========================================
   بيانات تجريبية
========================================= */

const demoServices = [

{
id:1,
name:"تصليح الأجهزة المنزلية",
provider:"أحمد للصيانة",
category:"صيانة",
location:"الجزائر العاصمة",
price:"ابتداءً من 1500 دج",
phone:"0550000000",
description:"تصليح الثلاجات والغسالات والمكيفات والأجهزة المنزلية."
},

{
id:2,
name:"تصميم مواقع إلكترونية",
provider:"DZ Web Studio",
category:"تقنية",
location:"وهران",
price:"ابتداءً من 20000 دج",
phone:"0560000000",
description:"تصميم وتطوير مواقع إلكترونية للشركات والمشاريع الصغيرة."
},

{
id:3,
name:"دروس خصوصية",
provider:"أستاذ محمد",
category:"تعليم",
location:"قسنطينة",
price:"1500 دج / ساعة",
phone:"0570000000",
description:"دروس خصوصية في الرياضيات والفيزياء لجميع المستويات."
},

{
id:4,
name:"تصميم شعارات",
provider:"Creative DZ",
category:"تصميم",
location:"البليدة",
price:"ابتداءً من 3000 دج",
phone:"0580000000",
description:"تصميم شعارات وهوية بصرية للمؤسسات والمشاريع."
},

{
id:5,
name:"نقل الأثاث",
provider:"نقل الجزائر",
category:"نقل",
location:"سطيف",
price:"حسب المسافة",
phone:"0590000000",
description:"خدمة نقل الأثاث والمعدات داخل الولاية وخارجها."
},

{
id:6,
name:"تنظيف المنازل",
provider:"خدمات المنزل",
category:"منزل",
location:"عنابة",
price:"ابتداءً من 2000 دج",
phone:"0600000000",
description:"تنظيف شامل للمنازل والمكاتب مع إمكانية الحجز المسبق."
}

];

let services = [...demoServices];

/* =========================================
   تحميل الخدمات
========================================= */

async function loadServices(){

if(!supabaseClient){
renderServices(services);
return;
}

try{

const { data, error } = await supabaseClient
.from("services")
.select("*")
.order("created_at",{ascending:false});

if(error) throw error;

services = data || [];

renderServices(services);

}catch(error){

console.error(error);

showToast("تعذر الاتصال بقاعدة البيانات");

renderServices(services);
}

}

/* =========================================
   عرض الخدمات
========================================= */

function renderServices(list){

const container = document.getElementById("services");

document.getElementById("serviceCount").textContent =
`${list.length} خدمة`;

if(!list.length){

container.innerHTML = `
<div class="empty">
لا توجد خدمات مطابقة لبحثك.
</div>
`;

return;
}

container.innerHTML = list.map(service => `

<article class="card">

<div class="card-top">

<div class="avatar">
${getInitial(service.provider || service.name)}
</div>

<div>
<h3>${escapeHTML(service.name)}</h3>

<div class="provider">
${escapeHTML(service.provider || "")}
</div>
</div>

</div>

<span class="category">
${escapeHTML(service.category || "أخرى")}
</span>

<div class="description">
${escapeHTML(service.description || "لا يوجد وصف للخدمة.")}
</div>

<div class="location">
📍 ${escapeHTML(service.location || "الجزائر")}
</div>

<div class="card-footer">

<span class="price">
${escapeHTML(service.price || "السعر عند الطلب")}
</span>

<button
class="contact"
onclick="contactProvider('${escapeJS(service.phone || "")}')"
>
اتصل
</button>

</div>

</article>

`).join("");

}

/* =========================================
   البحث والتصفية
========================================= */

function filterServices(){

const search =
document.getElementById("searchInput")
.value
.trim()
.toLowerCase();

const category =
document.getElementById("categoryFilter")
.value;

const filtered = services.filter(service => {

const text = `
${service.name || ""}
${service.provider || ""}
${service.description || ""}
${service.location || ""}
${service.category || ""}
`.toLowerCase();

const matchesSearch =
!search || text.includes(search);

const matchesCategory =
!category || service.category === category;

return matchesSearch && matchesCategory;

});

renderServices(filtered);
}

/* =========================================
   إضافة خدمة
========================================= */

document
.getElementById("serviceForm")
.addEventListener("submit", async function(e){

e.preventDefault();

const newService = {

name: document.getElementById("serviceName").value.trim(),

provider: document.getElementById("providerName").value.trim(),

category: document.getElementById("serviceCategory").value,

location: document.getElementById("serviceLocation").value.trim(),

price: document.getElementById("servicePrice").value.trim(),

phone: document.getElementById("servicePhone").value.trim(),

description:
document.getElementById("serviceDescription").value.trim()

};

if(supabaseClient){

try{

const {data,error} = await supabaseClient
.from("services")
.insert([newService])
.select()
.single();

if(error) throw error;

services.unshift(data);

showToast("تمت إضافة خدمتك بنجاح");

}catch(error){

console.error(error);

showToast("حدث خطأ أثناء إضافة الخدمة");

return;
}

}else{

newService.id = Date.now();

services.unshift(newService);

showToast("تمت إضافة الخدمة محلياً");

}

renderServices(services);

document.getElementById("serviceForm").reset();

closeModal();

});

/* =========================================
   النافذة المنبثقة
========================================= */

function openModal(){

document
.getElementById("serviceModal")
.classList.add("show");

}

function closeModal(){

document
.getElementById("serviceModal")
.classList.remove("show");

}

document
.getElementById("serviceModal")
.addEventListener("click",function(e){

if(e.target === this){
closeModal();
}

});

/* =========================================
   الاتصال بمقدم الخدمة
========================================= */

function contactProvider(phone){

if(!phone){

showToast("رقم الهاتف غير متوفر");

return;
}

const cleanPhone =
phone.replace(/[^\d+]/g,"");

window.location.href =
`tel:${cleanPhone}`;

}

/* =========================================
   أدوات مساعدة
========================================= */

function getInitial(name){

if(!name) return "خ";

return name
.trim()
.charAt(0)
.toUpperCase();

}

function escapeHTML(value){

return String(value)
.replace(/&/g,"&amp;")
.replace(/</g,"&lt;")
.replace(/>/g,"&gt;")
.replace(/"/g,"&quot;")
.replace(/'/g,"&#039;");

}

function escapeJS(value){

return String(value)
.replace(/\\/g,"\\\\")
.replace(/'/g,"\\'")
.replace(/\n/g,"\\n")
.replace(/\r/g,"\\r");

}

function showToast(message){

const toast =
document.getElementById("toast");

toast.textContent = message;

toast.classList.add("show");

setTimeout(()=>{
toast.classList.remove("show");
},3000);

}

/* =========================================
   تشغيل التطبيق
========================================= */

loadServices();

</script>

</body>
</html>
