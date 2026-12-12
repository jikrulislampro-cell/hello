<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>অফিস ব্যয় হিসাব</title>
<style>
:root{font-family:system-ui,"Noto Sans Bengali",sans-serif;color:#172033;background:#f3f6fb}
*{box-sizing:border-box}body{margin:0;padding:18px}.wrap{max-width:1050px;margin:auto}
header{background:#123b63;color:white;padding:22px;border-radius:16px;margin-bottom:16px}
h1{margin:0 0 6px;font-size:25px}header p{margin:0;color:#dce9f5}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:14px 0}
.card,.panel{background:white;border-radius:14px;padding:16px;box-shadow:0 2px 12px #14213d0d}
.card small{color:#64748b}.amount{font-size:23px;font-weight:750;margin-top:5px}
.panel{margin:14px 0}h2{font-size:18px;margin:0 0 14px}
form{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
label{font-size:14px;color:#475569;display:block;margin-bottom:5px}
input,select,button{font:inherit;width:100%;padding:10px;border:1px solid #cbd5e1;border-radius:9px;background:white}
button{border:0;background:#1769aa;color:white;font-weight:650;cursor:pointer}
button.secondary{background:#e7eef6;color:#183b5b}button.danger{background:#b42318;padding:7px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.actions button{width:auto}
.full{grid-column:1/-1}
.tablewrap{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:700px}
th,td{text-align:left;padding:10px;border-bottom:1px solid #e5eaf0;font-size:14px}
th{background:#f8fafc;color:#475569}td.money{font-weight:700}
.tools{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:12px}.tools input,.tools select{max-width:220px}
.note{font-size:12px;color:#64748b;margin-top:12px}
@media(max-width:700px){body{padding:10px}.cards{grid-template-columns:1fr}form{grid-template-columns:1fr 1fr}h1{font-size:21px}}
@media(max-width:430px){form{grid-template-columns:1fr}.full{grid-column:auto}}
</style>
</head>
<body><div class="wrap">
<header><h1>অফিস ব্যয় হিসাব</h1><p>দৈনিক খরচ লিখুন, মোট ব্যয় দেখুন এবং CSV ফাইলে সংরক্ষণ করুন।</p></header>
<section class="cards">
 <div class="card"><small>সর্বমোট ব্যয়</small><div class="amount" id="total">৳ ০.০০</div></div>
 <div class="card"><small>আজকের ব্যয়</small><div class="amount" id="today">৳ ০.০০</div></div>
 <div class="card"><small>মোট এন্ট্রি</small><div class="amount" id="count">০</div></div>
</section>
<section class="panel">
<h2>নতুন ব্যয়ের তথ্য যোগ করুন</h2>
<form id="expenseForm">
 <div><label for="date">তারিখ</label><input id="date" type="date" required></div>
 <div><label for="category">ব্যয়ের খাত</label><select id="category" required>
 <option value="">নির্বাচন করুন</option><option>যাতায়াত</option><option>আপ্যায়ন</option><option>স্টেশনারি</option><option>মেরামত</option><option>বিদ্যুৎ/ইউটিলিটি</option><option>মালামাল ক্রয়</option><option>অন্যান্য</option></select></div>
 <div><label for="amount">টাকার পরিমাণ (৳)</label><input id="amount" type="number" min="0.01" step="0.01" placeholder="যেমন ৫০০" required></div>
 <div><label for="description">বিবরণ</label><input id="description" type="text" placeholder="খরচের বিস্তারিত" required></div>
 <div><label for="paidBy">পরিশোধের মাধ্যম</label><select id="paidBy"><option>নগদ</option><option>ব্যাংক</option><option>মোবাইল ব্যাংকিং</option><option>অন্যান্য</option></select></div>
 <div><label for="receiver">গ্রহণকারী/দোকানের নাম</label><input id="receiver" type="text" placeholder="ঐচ্ছিক"></div>
 <div class="full"><button type="submit">+ ব্যয় যোগ করুন</button></div>
</form>
<p class="note">আপনার এন্ট্রিগুলো এই ব্রাউজারের Local Storage-এ থাকবে। একই ডিভাইস ও ব্রাউজার ব্যবহার করুন।</p>
</section>
<section class="panel">
<h2>ব্যয়ের তালিকা</h2>
<div class="tools">
 <input id="search" type="search" placeholder="বিবরণ/খাত খুঁজুন">
 <input id="from" type="date" aria-label="শুরুর তারিখ">
 <input id="to" type="date" aria-label="শেষ তারিখ">
 <button type="button" class="secondary" id="clearFilter">ফিল্টার মুছুন</button>
</div>
<div class="tablewrap"><table><thead><tr><th>তারিখ</th><th>খাত</th><th>বিবরণ</th><th>পরিশোধ</th><th>গ্রহণকারী</th><th>টাকা</th><th>মুছুন</th></tr></thead><tbody id="rows"></tbody></table></div>
<div class="actions">
 <button type="button" id="export">CSV ডাউনলোড</button>
 <button type="button" class="secondary" onclick="window.print()">প্রিন্ট</button>
 <button type="button" class="danger" id="clearAll">সব হিসাব মুছুন</button>
</div>
</section></div>
<script>
const KEY='office_expenses_bn_v1';
let expenses=JSON.parse(localStorage.getItem(KEY)||'[]');
const $=id=>document.getElementById(id);
const todayStr=()=>{const d=new Date();return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`};
$('date').value=todayStr();
const money=n=>'৳ '+Number(n).toLocaleString('bn-BD',{minimumFractionDigits:2,maximumFractionDigits:2});
const save=()=>localStorage.setItem(KEY,JSON.stringify(expenses));
function render(){
 const todayTotal=expenses.filter(x=>x.date===todayStr()).reduce((s,x)=>s+x.amount,0);
 $('total').textContent=money(expenses.reduce((s,x)=>s+x.amount,0));
 $('today').textContent=money(todayTotal);$('count').textContent=expenses.length.toLocaleString('bn-BD');
 const q=$('search').value.trim().toLowerCase(),from=$('from').value,to=$('to').value;
 const filtered=expenses.filter(x=>(!q||[x.category,x.description,x.paidBy,x.receiver].join(' ').toLowerCase().includes(q))&&(!from||x.date>=from)&&(!to||x.date<=to)).sort((a,b)=>b.date.localeCompare(a.date)||b.id-a.id);
 $('rows').innerHTML=filtered.length?filtered.map(x=>`<tr><td>${x.date}</td><td>${esc(x.category)}</td><td>${esc(x.description)}</td><td>${esc(x.paidBy)}</td><td>${esc(x.receiver||'-')}</td><td class="money">${money(x.amount)}</td><td><button class="danger" onclick="removeExpense(${x.id})">মুছুন</button></td></tr>`).join(''):'<tr><td colspan="7">কোনো হিসাব পাওয়া যায়নি।</td></tr>';
}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
$('expenseForm').addEventListener('submit',e=>{
 e.preventDefault();const amount=Number($('amount').value);
 if(!Number.isFinite(amount)||amount<=0)return alert('সঠিক টাকার পরিমাণ লিখুন।');
 expenses.push({id:Date.now(),date:$('date').value,category:$('category').value,amount,description:$('description').value.trim(),paidBy:$('paidBy').value,receiver:$('receiver').value.trim()});
 save();e.target.reset();$('date').value=todayStr();render();
});
function removeExpense(id){if(confirm('এই ব্যয়ের এন্ট্রি মুছবেন?')){expenses=expenses.filter(x=>x.id!==id);save();render()}}
window.removeExpense=removeExpense;
['search','from','to'].forEach(id=>$(id).addEventListener('input',render));
$('clearFilter').onclick=()=>{$('search').value='';$('from').value='';$('to').value='';render()};
$('clearAll').onclick=()=>{if(confirm('সতর্কতা: সব ব্যয়ের হিসাব স্থায়ীভাবে মুছে যাবে। নিশ্চিত?')){expenses=[];save();render()}};
$('export').onclick=()=>{
 const data=[['তারিখ','ব্যয়ের খাত','বিবরণ','পরিশোধের মাধ্যম','গ্রহণকারী','টাকা'],...expenses.map(x=>[x.date,x.category,x.description,x.paidBy,x.receiver,x.amount])];
 const csv='\uFEFF'+data.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\r\n');
 const a=document.createElement('a'),url=URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8;'}));a.href=url;a.download='office-expenses.csv';a.click();URL.revokeObjectURL(url);
};
render();
</script></body></html>
