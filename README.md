
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>دليل قليوب | محلات وخدمات قليوب البلد</title>
<style>
*{box-sizing:border-box}
body{font-family:Arial;background:#f4f6fb;margin:0;color:#222}
header{background:#0b3d91;color:white;text-align:center;padding:28px 15px}
header h1{margin:0;font-size:30px}
header p{margin:10px 0 0}
.container{max-width:850px;margin:20px auto;padding:12px}
.card{background:white;border-radius:15px;padding:18px;margin-bottom:15px;box-shadow:0 3px 12px #0001}
h2{color:#0b3d91;margin-top:0}
input,select,textarea{width:100%;padding:12px;margin:7px 0;border:1px solid #ddd;border-radius:9px;font-size:15px}
textarea{min-height:85px}
button{background:#0b3d91;color:white;border:0;padding:12px 18px;border-radius:9px;font-size:15px;cursor:pointer;margin:5px 0}
button.secondary{background:#555}
button:disabled{opacity:.5}
.shop{border-bottom:1px solid #eee;padding:12px 0}
.shop img{width:100%;max-height:220px;object-fit:cover;border-radius:10px}
.muted{color:#777;font-size:13px}
#message{padding:10px;border-radius:8px;margin:10px 0;display:none}
footer{text-align:center;background:#111;color:white;padding:18px;margin-top:30px}
</style>
</head>
<body>

<header>
<h1>📍 دليل قليوب</h1>
<p>كل محلات وخدمات قليوب البلد في مكان واحد</p>
<p>أضف محلك بنفسك مجانًا خلال أول أسبوعين</p>
</header>

<div class="container">

<div class="card">
<h2>🔎 ابحث عن محل</h2>
<input id="search" placeholder="اكتب اسم المحل أو نوع النشاط">
<div id="shops">جاري تحميل المحلات...</div>
</div>

<div class="card">
<h2>👤 حساب صاحب المحل</h2>
<input id="email" type="email" placeholder="البريد الإلكتروني">
<input id="password" type="password" placeholder="كلمة المرور">
<button onclick="signup()">إنشاء حساب</button>
<button onclick="login()">تسجيل الدخول</button>
<button class="secondary" onclick="logout()">تسجيل الخروج</button>
<p id="account" class="muted">لم تسجل الدخول بعد</p>
</div>

<div class="card">
<h2>🏪 أضف محلك إلى دليل قليوب</h2>
<p class="muted">أضف بيانات محلك وصوره ورابط صفحتك على فيسبوك. سيظهر المحل بعد المراجعة والموافقة.</p>

<input id="shopName" placeholder="اسم المحل">
<select id="category">
<option value="">اختر النشاط</option>
<option>مطاعم وكافيهات</option>
<option>ملابس وأحذية</option>
<option>صيدليات</option>
<option>سوبر ماركت</option>
<option>موبايلات وصيانة</option>
<option>خدمات</option>
<option>أخرى</option>
</select>
<textarea id="description" placeholder="وصف المحل والخدمات"></textarea>
<input id="phone" placeholder="رقم الهاتف">
<input id="address" placeholder="العنوان داخل قليوب البلد">
<input id="facebook" placeholder="رابط صفحة فيسبوك">
<label>صور المحل</label>
<input id="photos" type="file" accept="image/png,image/jpeg,image/webp" multiple>
<button id="addButton" onclick="addShop()">إرسال المحل للمراجعة</button>
<p class="muted">يجب تسجيل الدخول قبل إضافة المحل. لا ترفع صورًا أكبر من 5 ميجابايت للصورة.</p>
</div>

<div id="message"></div>
</div>

<footer>
دليل قليوب © 2026
</footer>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL = "https://nyrxvwlzbyudqfdafmgz.supabase.co";
const SUPABASE_KEY = "sb_publishable_MFAVkW6PnCtstjxLUPavnw_FO7Fplxb";
const BUCKET = "Shop-imay";

const db = window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
let currentUser = null;

function message(text){
 const box=document.getElementById("message");
 box.textContent=text;
 box.style.display="block";
 window.scrollTo({top:box.offsetTop,behavior:"smooth"});
}

async function refreshUser(){
 const {data}=await db.auth.getUser();
 currentUser=data.user;
 document.getElementById("account").textContent=
 currentUser ? "تم تسجيل الدخول: "+currentUser.email : "لم تسجل الدخول بعد";
}

async function signup(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 if(!email||password.length<6)return message("اكتب البريد وكلمة مرور من 6 أحرف على الأقل");
 const {error}=await db.auth.signUp({email,password});
 if(error)return message(error.message);
 message("تم إنشاء الحساب. افحص بريدك الإلكتروني إذا طُلب منك تأكيد الحساب.");
 await refreshUser();
}

async function login(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 const {error}=await db.auth.signInWithPassword({email,password});
 if(error)return message(error.message);
 await refreshUser();
 message("تم تسجيل الدخول بنجاح");
}

async function logout(){
 await db.auth.signOut();
 await refreshUser();
 message("تم تسجيل الخروج");
}

async function addShop(){
 await refreshUser();
 if(!currentUser)return message("سجل الدخول أولًا");

 const name=document.getElementById("shopName").value.trim();
 const category=document.getElementById("category").value;
 const files=[...document.getElementById("photos").files];

 if(!name||!category)return message("اكتب اسم المحل واختر النشاط");
 if(files.some(f=>f.size>5*1024*1024))return message("حجم الصورة يجب ألا يتجاوز 5 ميجابايت");

 const button=document.getElementById("addButton");
 button.disabled=true;
 button.textContent="جاري الإرسال...";

 try{
  const imagePaths=[];

  for(const file of files){
   const safeName=Date.now()+"-"+Math.random().toString(36).slice(2)+"-"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_");
   const path=currentUser.id+"/"+safeName;

   const {error:uploadError}=await db.storage.from(BUCKET).upload(path,file,{
    cacheControl:"3600",
    upsert:false
   });

   if(uploadError)throw uploadError;
   imagePaths.push(path);
  }

  const {error}=await db.from("shops").insert({
   owner_id:currentUser.id,
   shop_name:name,
   category:category,
   description:document.getElementById("description").value.trim(),
   phone:document.getElementById("phone").value.trim(),
   address:document.getElementById("address").value.trim(),
   facebook_url:document.getElementById("facebook").value.trim(),
   image_urls:imagePaths,
   status:"pending"
  });

  if(error)throw error;

  message("تم إرسال المحل للمراجعة بنجاح. سيظهر بعد الموافقة عليه.");
  ["shopName","description","phone","address","facebook"].forEach(id=>document.getElementById(id).value="");
  document.getElementById("photos").value="";
 }catch(error){
  message("حصل خطأ: "+error.message);
 }finally{
  button.disabled=false;
  button.textContent="إرسال المحل للمراجعة";
 }
}

async function loadShops(){
 const box=document.getElementById("shops");
 const {data,error}=await db.from("shops")
  .select("*")
  .eq("status","approved")
  .order("created_at",{ascending:false});

 if(error){
  box.textContent="تعذر تحميل المحلات: "+error.message;
  return;
 }

 window.allShops=data||[];
 renderShops();
}

function renderShops(){
 const box=document.getElementById("shops");
 const search=document.getElementById("search").value.trim().toLowerCase();
 const filtered=window.allShops.filter(s=>
  (s.shop_name||"").toLowerCase().includes(search)||
  (s.category||"").toLowerCase().includes(search)
 );

 if(!filtered.length){
  box.textContent="لا توجد محلات معتمدة مطابقة للبحث حتى الآن.";
  return;
 }

 box.innerHTML="";
 filtered.forEach(shop=>{
  const item=document.createElement("div");
  item.className="shop";

  const title=document.createElement("h3");
  title.textContent=shop.shop_name;
  item.appendChild(title);

  const category=document.createElement("p");
  category.textContent=shop.category;
  item.appendChild(category);

  const desc=document.createElement("p");
  desc.textContent=shop.description||"";
  item.appendChild(desc);

  const address=document.createElement("p");
  address.textContent=shop.address||"";
  item.appendChild(address);

  if(shop.phone){
   const phone=document.createElement("a");
   phone.href="tel:"+shop.phone;
   phone.textContent="اتصل بالمحل";
   item.appendChild(phone);
  }

  if(shop.facebook_url){
   const fb=document.createElement("p");
   const link=document.createElement("a");
   link.href=shop.facebook_url;
   link.target="_blank";
   link.rel="noopener";
   link.textContent="صفحة فيسبوك";
   fb.appendChild(link);
   item.appendChild(fb);
  }

  box.appendChild(item);
 });
}

document.getElementById("search").addEventListener("input",renderShops);
db.auth.onAuthStateChange(()=>refreshUser());

refreshUser();
loadShops();
</script>
</body>
</html>
