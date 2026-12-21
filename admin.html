<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ادمن - لاغيث</title>
<style>
body{font-family:Arial;background:#0f172a;color:white;padding:20px;max-width:600px;margin:auto}
h1{text-align:center;color:#facc15}
input{width:100%;padding:12px;margin:8px 0;border-radius:10px;border:none;font-size:16px}
button{width:100%;padding:13px;background:#facc15;border:none;border-radius:10px;font-size:18px;font-weight:bold;cursor:pointer}
.card{background:#1e293b;padding:15px;border-radius:15px;margin-top:15px}
table{width:100%;margin-top:15px;border-collapse:collapse}
td,th{padding:8px;border-bottom:1px solid #334155;text-align:center}
.active{color:#4ade80}.inactive{color:#f87171}
</style>
</head>
<body>
<div id="login">
<h1>🔒 ادمن لاغيث</h1>
<input type="password" id="pass" placeholder="اكتب كلمة السر" inputmode="numeric">
<button onclick="login()">دخول</button>
</div>

<div id="panel" style="display:none">
<h1>لوحة الزبائن</h1>
<input id="code" placeholder="رقم الميدالية مثل 009" inputmode="numeric">
<input id="name" placeholder="اسم الزبون">
<input id="phone" placeholder="رقم تلفون الزبون">
<input id="whats" placeholder="واتساب الزبون">
<button onclick="save()">حفظ / تفعيل ✅</button>
<button onclick="del()" style="background:#f87171;margin-top:10px">حذف / الغاء تفعيل</button>
<div class="card">
<h3>الزبائن المفعّلين:</h3>
<div id="list"></div>
</div>
</div>

<script>
function login(){
  if(document.getElementById('pass').value==='2003'){
    document.getElementById('login').style.display='none';
    document.getElementById('panel').style.display='block';
    render();
  }else{alert('كلمة السر غلط');}
}
function getData(){return JSON.parse(localStorage.getItem('lageth')||'{}')}
function save(){
  let code=document.getElementById('code').value.padStart(3,'0');
  let name=document.getElementById('name').value;
  let phone=document.getElementById('phone').value;
  let whats=document.getElementById('whats').value;
  if(!code||!name||!phone){alert('اكمل المعلومات');return;}
  let d=getData(); d[code]={name,phone,whats}; localStorage.setItem('lageth',JSON.stringify(d));
  alert('تم تفعيل '+code+' باسم '+name); render();
}
function del(){
  let code=document.getElementById('code').value.padStart(3,'0');
  let d=getData(); delete d[code]; localStorage.setItem('lageth',JSON.stringify(d));
  alert('تم حذف '+code); render();
}
function render(){
  let d=getData(); let h='';
  for(let k in d){h+='<div>'+k+' - '+d[k].name+' - '+d[k].phone+'</div>'}
  document.getElementById('list').innerHTML=h||'لا يوجد زبائن بعد';
}
</script>
</body>
</html>
