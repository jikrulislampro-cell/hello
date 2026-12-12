<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>অফিস ব্যয় হিসাব — Cloud</title>
<style>
:root{font-family:system-ui,"Noto Sans Bengali",sans-serif;color:#172033;background:#f3f6fb}
*{box-sizing:border-box}body{margin:0;padding:16px}.wrap{max-width:1100px;margin:auto}
header{background:#123b63;color:white;padding:22px;border-radius:16px;margin-bottom:15px}
h1{margin:0 0 6px;font-size:25px}header p{margin:0;color:#dce9f5}
.panel,.card{background:white;border-radius:14px;padding:16px;box-shadow:0 2px 12px #14213d0d;margin:13px 0}
h2{font-size:18px;margin:0 0 14px}.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.card{margin:0}.card small{color:#64748b}.amount{font-size:23px;font-weight:750;margin-top:5px}
form.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
label{font-size:14px;color:#475569;display:block;margin-bottom:5px}
input,select,button{font:inherit;width:100%;padding:10px;border:1px solid #cbd5e1;border-radius:9px;background:white}
button{border:0;background:#1769aa;color:white;font-weight:650;cursor:pointer}
button:disabled{opacity:.55;cursor:not-allowed}
button.secondary{background:#e7eef6;color:#183b5b}button.danger{background:#b42318;padding:7px}
.actions,.tools{display:flex;gap:9px;flex-wrap:wrap;margin-top:12px}.actions button,.tools button{width:auto}
.tools{margin:0 0 12px}.tools input{max-width:220px}
.full{grid-column:1/-1}.tablewrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:720px}th,td{text-align:left;padding:10px;border-bottom:1px solid #e5eaf0;font-size:14px}
th{background:#f8fafc;color:#475569}td.money{font-weight:700}
.note{font-size:12px;color:#64748b;margin-top:10px}.status{padding:10px 12px;border-radius:9px;background:#edf5ff;color:#164574;margin:10px 0;font-size:14px}
.authrow{display:grid;grid-template-columns:1fr 1fr;gap:10px;max-width:650px}.authrow .wide{grid-column:1/-1}
.topline{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
.hidden{display:none!important}
@media(max-width:700px){body{padding:10px}.cards{grid-template-columns:1fr}form.grid{grid-template-columns:1fr 1fr}h1{font-size:21px}}
@media(max-width:440px){form.grid,.authrow{grid-template-columns:1fr}.full,.authrow .wide{grid-column:auto}}
@media print{body{background:white}.no-print,#authPanel{display:none!important}.panel,.card{box-shadow:none}}
</style>
</head>
<body><div class="wrap">
<header><div class="topline"><div><h1>অফিস ব্যয় হিসাব</h1><p>মোবাইল ও ডেস্কটপে একই অনলাইন হিসাব</p></div><div id="signedInBox" class="hidden"><span id="userEmail"></span> <button id="logout" class="secondary" style="width:auto;margin-left:8px">লগআউট</button></div></div></header>

<section class="panel" id="authPanel">
<h2>অ্যাকাউন্টে প্রবেশ / নতুন অ্যাকাউন্ট</h2>
<div class="authrow">
 <div class="wide"><label for="email">ইমেইল</label><input id="email" type="email" placeholder="আপনার ইমেইল" autocomplete="username"></div>
 <div class="wide"><label for="password">পাসওয়ার্ড</label><input id="password" type="password" placeholder="কমপক্ষে ৬ অক্ষর" autocomplete="current-password"></div>
 <button id="login">লগইন</button><button id="signup" class="secondary">নতুন অ্যাকাউন্ট খুলুন</button>
</div>
<div class="note">মোবাইল ও ডেস্কটপ—দুই জায়গায় একই ইমেইল ও পাসওয়ার্ড দিয়ে লগইন করবেন।</div>
</section>

<div id="app" class="hidden">
<div class="status" id="status">অনলাইন ডাটাবেজের সঙ্গে সংযোগ হচ্ছে...</div>
<section class="cards">
 <div class="card"><small>সর্বমোট ব্যয়</small><div class="amount" id="total">৳ ০.০০</div></div>
 <div class="card"><small>আজকের ব্যয়</small><div class="amount" id="today">৳ ০.০০</div></div>
 <div class="card"><small>মোট এন্ট্রি</small><div class="amount" id="count">০</div></div>
</section>
<section class="panel">
<h2>নতুন ব্যয়ের তথ্য যোগ করুন</h2>
<form id="expenseForm" class="grid">
 <div><label for="date">তারিখ</label><input id="date" type="date" required></div>
 <div><label for="category">ব্যয়ের খাত</label><select id="category" required><option value="">নির্বাচন করুন</option><option>যাতায়াত</option><option>আপ্যায়ন</option><option>স্টেশনারি</option><option>মেরামত</option><option>বিদ্যুৎ/ইউটিলিটি</option><option>মালামাল ক্রয়</option><option>অন্যান্য</option></select></div>
 <div><label for="amount">টাকার পরিমাণ (৳)</label><input id="amount" type="number" min="0.01" step="0.01" placeholder="যেমন ৫০০" required></div>
 <div><label for="description">বিবরণ</label><input id="description" type="text" placeholder="খরচের বিস্তারিত" required></div>
 <div><label for="paidBy">পরিশোধের মাধ্যম</label><select id="paidBy"><option>নগদ</option><option>ব্যাংক</option><option>মোবাইল ব্যাংকিং</option><option>অন্যান্য</option></select></div>
 <div><label for="receiver">গ্রহণকারী/দোকানের নাম</label><input id="receiver" type="text" placeholder="ঐচ্ছিক"></div>
 <div class="full"><button type="submit" id="saveBtn">+ ব্যয় যোগ করুন</button></div>
</form><p class="note">এন্ট্রি Supabase Cloud Database-এ সংরক্ষিত হবে।</p>
</section>
<section class="panel">
<h2>ব্যয়ের তালিকা</h2>
<div class="tools no-print"><input id="search" type="search" placeholder="বিবরণ/খাত খুঁজুন"><input id="from" type="date" aria-label="শুরুর তারিখ"><input id="to" type="date" aria-label="শেষ তারিখ"><button type="button" class="secondary" id="clearFilter">ফিল্টার মুছুন</button></div>
<div class="tablewrap"><table><thead><tr><th>তারিখ</th><th>খাত</th><th>বিবরণ</th><th>পরিশোধ</th><th>গ্রহণকারী</th><th>টাকা</th><th class="no-print">মুছুন</th></tr></thead><tbody id="rows"></tbody></table></div>
<div class="actions no-print"><button type="button" id="export">CSV ডাউনলোড</button><button type="button" class="secondary" onclick="window.print()">প্রিন্ট</button></div>
</section></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL = "https://koixbbbklggocclvujbb.supabase.co";
const SUPABASE_KEY = "sb_publishable_GJkqtnWBTcFqTUe08vG2-g_v4gz95Sq";
const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
const $ = id => document.getElementById(id);
let expenses = [], currentUser = null, channel = null;
const todayStr=()=>{const d=new Date();return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`};
$('date').value=todayStr();
const money=n=>'৳ '+Number(n).toLocaleString('bn-BD',{minimumFractionDigits:2,maximumFractionDigits:2});
function message(s,isError=false){$('status').textContent=s;$('status').style.background=isError?'#fff0ef':'#edf5ff';$('status').style.color=isError?'#a1261c':'#164574'}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function render(){
 const total=expenses.reduce((s,x)=>s+Number(x.amount),0);
 const today=expenses.filter(x=>x.expense_date===todayStr()).reduce((s,x)=>s+Number(x.amount),0);
 $('total').textContent=money(total);$('today').textContent=money(today);$('count').textContent=expenses.length.toLocaleString('bn-BD');
 const q=$('search').value.trim().toLowerCase(),from=$('from').value,to=$('to').value;
 const filtered=expenses.filter(x=>(!q||[x.category,x.description,x.paid_by,x.receiver].join(' ').toLowerCase().includes(q))&&(!from||x.expense_date>=from)&&(!to||x.expense_date<=to));
 $('rows').innerHTML=filtered.length?filtered.map(x=>`<tr><td>${x.expense_date}</td><td>${esc(x.category)}</td><td>${esc(x.description)}</td><td>${esc(x.paid_by)}</td><td>${esc(x.receiver||'-')}</td><td class="money">${money(x.amount)}</td><td class="no-print"><button class="danger" onclick="removeExpense('${x.id}')">মুছুন</button></td></tr>`).join(''):'<tr><td colspan="7">কোনো হিসাব পাওয়া যায়নি।</td></tr>';
}
async function loadExpenses(){
 if(!currentUser)return;
 const {data,error}=await db.from('office_expenses').select('*').order('expense_date',{ascending:false}).order('created_at',{ascending:false});
 if(error){message('ডাটা লোড হয়নি: '+error.message,true);return}
 expenses=data||[];render();message('ডাটাবেজ সংযুক্ত। সর্বশেষ হিসাব আপডেট হয়েছে।');
}
async function enterApp(user){
 currentUser=user;$('authPanel').classList.add('hidden');$('app').classList.remove('hidden');$('signedInBox').classList.remove('hidden');$('userEmail').textContent=user.email||'লগইন করা আছে';
 await loadExpenses();
 if(channel)await db.removeChannel(channel);
 channel=db.channel('office-expenses-live').on('postgres_changes',{event:'*',schema:'public',table:'office_expenses'},()=>loadExpenses()).subscribe();
}
async function leaveApp(){
 if(channel){await db.removeChannel(channel);channel=null}
 currentUser=null;expenses=[];$('app').classList.add('hidden');$('authPanel').classList.remove('hidden');$('signedInBox').classList.add('hidden');
}
$('login').onclick=async()=>{const email=$('email').value.trim(),password=$('password').value;if(!email||!password)return alert('ইমেইল ও পাসওয়ার্ড দিন।');const {data,error}=await db.auth.signInWithPassword({email,password});if(error)alert('লগইন হয়নি: '+error.message);else await enterApp(data.user)};
$('signup').onclick=async()=>{const email=$('email').value.trim(),password=$('password').value;if(!email||password.length<6)return alert('সঠিক ইমেইল ও কমপক্ষে ৬ অক্ষরের পাসওয়ার্ড দিন।');const {data,error}=await db.auth.signUp({email,password});if(error)alert('অ্যাকাউন্ট তৈরি হয়নি: '+error.message);else if(data.session)await enterApp(data.user);else alert('অ্যাকাউন্ট তৈরি হয়েছে। ইমেইলে পাঠানো verification link-এ ক্লিক করে তারপর লগইন করুন।')};
$('logout').onclick=async()=>{await db.auth.signOut();await leaveApp()};
$('expenseForm').addEventListener('submit',async e=>{
 e.preventDefault();if(!currentUser)return;
 const amount=Number($('amount').value);if(!Number.isFinite(amount)||amount<=0)return alert('সঠিক টাকার পরিমাণ লিখুন।');
 $('saveBtn').disabled=true;$('saveBtn').textContent='সংরক্ষণ হচ্ছে...';
 const record={user_id:currentUser.id,expense_date:$('date').value,category:$('category').value,amount,description:$('description').value.trim(),paid_by:$('paidBy').value,receiver:$('receiver').value.trim()};
 const {error}=await db.from('office_expenses').insert(record);
 $('saveBtn').disabled=false;$('saveBtn').textContent='+ ব্যয় যোগ করুন';
 if(error){message('সংরক্ষণ হয়নি: '+error.message,true);return}
 e.target.reset();$('date').value=todayStr();await loadExpenses();message('ব্যয় সফলভাবে সংরক্ষিত হয়েছে।');
});
async function removeExpense(id){if(!confirm('এই ব্যয়ের এন্ট্রি মুছবেন?'))return;const {error}=await db.from('office_expenses').delete().eq('id',id);if(error){message('মুছতে সমস্যা: '+error.message,true);return}await loadExpenses()}
window.removeExpense=removeExpense;
['search','from','to'].forEach(id=>$(id).addEventListener('input',render));
$('clearFilter').onclick=()=>{$('search').value='';$('from').value='';$('to').value='';render()};
$('export').onclick=()=>{const data=[['তারিখ','ব্যয়ের খাত','বিবরণ','পরিশোধের মাধ্যম','গ্রহণকারী','টাকা'],...expenses.map(x=>[x.expense_date,x.category,x.description,x.paid_by,x.receiver,x.amount])];const csv='\uFEFF'+data.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\r\n');const a=document.createElement('a'),url=URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8;'}));a.href=url;a.download='office-expenses.csv';a.click();URL.revokeObjectURL(url)};
db.auth.getSession().then(({data})=>{if(data.session)enterApp(data.session.user)});
db.auth.onAuthStateChange((event,session)=>{if(event==='SIGNED_OUT')leaveApp();});
window.addEventListener('focus',()=>{if(currentUser)loadExpenses()});
</script></body></html>
