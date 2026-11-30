[index.html](https://github.com/user-attachments/files/35608778/inde<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Psychometrix</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root{--fon:#0b1514;--karta:#14231f;--chiziq:#24403a;--matn:#eef7f4;--xira:#9bb8af;--urg:#34d399}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--fon);color:var(--matn);font:16px/1.5 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;
 padding:16px 16px calc(24px + env(safe-area-inset-bottom))}
main{max-width:520px;margin:0 auto}
.bosh{background:linear-gradient(135deg,#0f766e,#14532d);border-radius:22px;padding:22px 20px;margin-bottom:16px}
.bosh .belgi{font-size:36px;line-height:1}
.bosh h1{font-size:26px;letter-spacing:.3px;margin-top:8px}
.bosh p{color:#d5f5e9;font-size:14px}
.tor{display:grid;grid-template-columns:1fr 1fr;gap:12px}
button{font:inherit;color:inherit;cursor:pointer;background:var(--karta);border:1px solid var(--chiziq);
 border-radius:18px;padding:14px;text-align:left;display:flex;flex-direction:column;gap:4px;min-height:104px}
button:active{transform:scale(.97);border-color:var(--urg)}
button:focus-visible{outline:2px solid var(--urg);outline-offset:2px}
button i{font-style:normal;font-size:26px}
button b{font-size:15px;line-height:1.3}
button small{color:var(--xira);font-size:12px;line-height:1.35}
.keng{grid-column:1/-1;flex-direction:row;align-items:center;gap:14px;min-height:76px}
.keng span{display:flex;flex-direction:column}
.sahifa{background:var(--karta);border:1px solid var(--chiziq);border-radius:18px;padding:18px}
.sahifa h2{font-size:20px;margin-bottom:12px}
.sahifa p{margin-bottom:10px}
.qator{display:flex;justify-content:space-between;gap:12px;padding:12px 0;border-bottom:1px solid var(--chiziq)}
.qator strong{color:var(--urg);white-space:nowrap}
.asosiy{width:100%;margin-top:14px;min-height:0;align-items:center;text-align:center;background:var(--urg);
 color:#052e22;border:0;font-weight:700}
.orqaga{min-height:0;padding:8px 14px;margin-bottom:12px;border-radius:12px}
#ogoh{margin-top:14px;color:#fde68a;font-size:14px;text-align:center}
[hidden]{display:none!important}
</style>
</head>
<body>
<main>
 <header class="bosh"><div class="belgi">🧠</div><h1>Psychometrix</h1><p>Ilmiy tadqiqotlar uchun so'rovnoma xizmati</p></header>
 <div id="menyu" class="tor"></div>
 <div id="ichki" hidden></div>
 <p id="ogoh" role="status"></p>
</main>
<script>
(function(){
"use strict";
var tg = window.Telegram && window.Telegram.WebApp;
var p = new URLSearchParams(location.search);
var $ = function(id){return document.getElementById(id)};
function el(tur, matn, sinf){var e=document.createElement(tur); if(matn!==undefined)e.textContent=matn; if(sinf)e.className=sinf; return e}
function son(n){return String(n).replace(/\B(?=(\d{3})+(?!\d))/g," ")+" so'm"}
var aloqa = (p.get("a")||"").slice(0,64);
var tariflar = (p.get("t")||"").split(",").map(function(x){return x.split("-")})
  .filter(function(x){return x.length===2 && /^\d+$/.test(x[0]) && /^\d+$/.test(x[1])});
var stat = /^\d+$/.test(p.get("s")||"") ? p.get("s") : null;

// Botga yuborish: faqat pastki klaviatura tugmasidan ochilganda ishlaydi
function yubor(buyruq){
  if(tg && tg.initDataUnsafe !== undefined && tg.platform !== "unknown"){
    tg.sendData(JSON.stringify({b:buyruq}));
  } else {
    $("ogoh").textContent = "Bu sahifani Telegram'dagi bot tugmasi orqali oching.";
  }
}
function orqaga(){
  $("ichki").hidden=true; $("menyu").hidden=false; $("ogoh").textContent="";
  if(tg && tg.BackButton) tg.BackButton.hide();
}
function sahifa(sarlavha, toldir){
  var q=$("ichki"); q.textContent="";
  var o=el("button","⬅️ Orqaga","orqaga"); o.onclick=orqaga; q.appendChild(o);
  var s=el("div",undefined,"sahifa"); s.appendChild(el("h2",sarlavha)); toldir(s); q.appendChild(s);
  $("menyu").hidden=true; q.hidden=false; $("ogoh").textContent=""; window.scrollTo(0,0);
  if(tg && tg.BackButton) tg.BackButton.show();
}
function amal(s, matn, buyruq){var b=el("button",matn,"asosiy"); b.onclick=function(){yubor(buyruq)}; s.appendChild(b)}

var ICHKI = {
 tariflar:function(){sahifa("💰 Tariflar",function(s){
   if(!tariflar.length){amal(s,"Tariflarni chatda ko'rish","tariflar");return}
   function q(n,v){var d=el("div",undefined,"qator"); d.appendChild(el("span",n)); d.appendChild(el("strong",son(v))); s.appendChild(d)}
   tariflar.forEach(function(t){q(t[0]+" kun",t[1])});
   if(stat!==null) q("Statistika (ixtiyoriy)",stat);
   s.appendChild(el("p","To'lov administrator bilan kelishiladi. Ilova va bot pul yechmaydi."));
   amal(s,"📞 Buyurtma uchun bog'lanish","aloqa");
 })},
 maxfiylik:function(){sahifa("🔒 Maxfiylik",function(s){
   ["Javoblar administrator kompyuteri yoki fleshkasidagi bazada va zaxiralarda saqlanadi. Baza shifrlanmagan.",
    "Xabarlar va Excel fayli Telegram serverlari orqali o'tadi.",
    "Javoblarni administrator va tadqiqotchi ko'radi.",
    "Bu to'liq anonimlik emas. To'liq matnni quyidagi tugma orqali o'qing."].forEach(function(m){s.appendChild(el("p",m))});
   amal(s,"To'liq matnni chatda ochish","maxfiylik");
 })},
 yordam:function(){sahifa("❓ Yo'riqnoma",function(s){
   ["1. Tadqiqotchi bergan havolani bosing.","2. Rozilik bering va savollarga javob bering.",
    "3. To'xtab qolsangiz, havolani qayta bosing.","Faol so'rovni o'chirish uchun chatda /bekor yozing.",
    "Natijalar, Excel va statistika faqat tadqiqotchi (o'z tadqiqoti uchun) va administratorga ochiq."]
   .forEach(function(m){s.appendChild(el("p",m))});
   amal(s,"Buyruqlar ro'yxatini chatda ochish","yordam");
 })}
};

var KARTALAR = [
 ["tadqiqot","🔬","Tadqiqot xizmatlari","Xizmatlar va tadqiqotlaringiz",true],
 ["metodika","📚","Metodikalar","Metodikalar bilan ishlash"],
 ["natijalar","📊","Natijalar","Tadqiqot holati"],
 ["excel","📥","Excel olish","Fayl chatga keladi"],
 ["statistika","📈","Statistika","Qo'shimcha xizmat"],
 ["tariflar","💰","Tariflar","Muddat va narxlar"],
 ["maxfiylik","🔒","Maxfiylik","Ma'lumotlar himoyasi"],
 ["yordam","❓","Yordam","Foydalanish tartibi"],
 ["aloqa","📞","Aloqa",aloqa||"Administrator"]
];
// Admin kartasi faqat ko'rinish uchun: ruxsatni botning o'zi tekshiradi
if(p.get("admin")==="1") KARTALAR.push(["panel","🎛","Boshqaruv paneli","Administrator uchun",true]);
KARTALAR.forEach(function(k){
  var b=el("button",undefined,k[4]?"keng":""); b.type="button"; b.dataset.b=k[0];
  b.appendChild(el("i",k[1]));
  var ich=k[4]?el("span"):b; ich.appendChild(el("b",k[2])); ich.appendChild(el("small",k[3]));
  if(k[4]) b.appendChild(ich);
  b.onclick=function(){ if(ICHKI[k[0]]) ICHKI[k[0]](); else yubor(k[0]) };
  $("menyu").appendChild(b);
});
if(tg){
  tg.ready(); tg.expand();
  if(tg.BackButton) tg.BackButton.onClick(orqaga);
  try{ tg.setHeaderColor("#0b1514"); tg.setBackgroundColor("#0b1514") }catch(e){}
}
})();
</script>
</body>
</html>
a tadqiqot moduli
