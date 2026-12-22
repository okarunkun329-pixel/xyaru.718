<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Neo Katalog</title>
<link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#070a1f;--panel:#111740;--line:#3d52d5;--glow:#62e6ff;--text:#eef1ff;--mute:#9aa4d6;--danger:#ff7a9c;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
*{box-sizing:border-box;margin:0;font-family:'Chakra Petch',system-ui,sans-serif}
[hidden]{display:none!important}
html,body{min-height:100%}
body{background:radial-gradient(ellipse 90% 45% at 50% 105%,#3b2a9e88,transparent),var(--bg);color:var(--text);background-attachment:fixed}
body::after{content:"";position:fixed;left:-50%;right:-50%;bottom:0;height:34vh;z-index:-1;background:repeating-linear-gradient(90deg,#62e6ff33 0 1px,transparent 1px 60px),repeating-linear-gradient(#62e6ff33 0 1px,transparent 1px 36px);transform:perspective(300px) rotateX(55deg);transform-origin:bottom;mask-image:linear-gradient(transparent,#000)}
.wrap{max-width:720px;margin:auto;padding:0 18px 40px}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:18px 0;border-bottom:1px solid var(--line)}
h1{font-size:1.4rem;letter-spacing:.04em;overflow-wrap:anywhere}
button,input{font-size:1rem;color:var(--text);border:1px solid var(--line);border-radius:999px;padding:11px 18px;background:var(--panel)}
button{cursor:pointer}
:focus-visible{outline:2px solid var(--glow);outline-offset:2px}
input{width:100%}
#cari{margin-top:0;padding:17px 26px;font-size:1.15rem;box-shadow:0 0 28px #62e6ff44;transition:margin .4s}
.mencari #cari{margin-top:24px}
ul{list-style:none;padding:0;margin-top:18px}
li{display:flex;flex-wrap:wrap;align-items:center;gap:8px;padding:14px 4px;border-bottom:1px solid #3d52d566}
li span{flex:1 1 140px;overflow-wrap:anywhere}
li b{color:var(--glow);font-size:1.1rem}
li button{padding:6px 14px;font-size:.9rem}
.hapus{color:var(--danger)}
form{display:grid;gap:10px;margin:20px 0}
h2{font-size:1.05rem;margin-top:26px}
#status{color:var(--mute);font-size:.85rem;margin-top:14px;text-align:center}
.utama{background:var(--line)}
#nav{flex:none}
#nav{width:46px;height:46px;padding:0;display:grid;place-items:center;box-shadow:0 0 16px #62e6ff55}
select{font-size:1rem;color:var(--text);background:var(--panel);border:1px solid var(--line);border-radius:999px;padding:10px 14px;width:100%}
.alat{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:8px;margin-top:12px}
li small{color:var(--mute)}
#jawab,#fotoInfo{white-space:pre-line;line-height:1.6}
#statistik{white-space:pre-line;line-height:1.7;background:#11174099;border:1px solid var(--line);border-radius:18px;padding:14px;margin-top:10px}
#undo{position:fixed;left:16px;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));max-width:480px;margin:auto;display:flex;justify-content:space-between;align-items:center;gap:10px;background:var(--panel);border:1px solid var(--glow);border-radius:20px;padding:12px 16px}
button{transition:transform .15s}button:active{transform:scale(.95)}
#utama,#atur,#undo{animation:masuk .3s ease}
@keyframes masuk{from{opacity:0;transform:translateY(8px)}}
#ornamen{position:relative;height:30vh;min-height:190px}
#ornamen i{position:absolute;left:50%;top:50%;width:160px;height:160px;margin:-80px;border-radius:50%;border:1px solid #62e6ff66;animation:putar 18s linear infinite}
#ornamen i::after{content:"";position:absolute;width:9px;height:9px;border-radius:50%;background:var(--glow);box-shadow:0 0 14px var(--glow);top:-5px;left:50%}
#ornamen i:nth-child(2){width:116px;height:116px;margin:-58px;border-color:#3d52d5;animation-duration:12s;animation-direction:reverse}
#ornamen i:nth-child(3){width:62px;height:62px;margin:-31px;background:radial-gradient(circle,#62e6ff99,#3b2a9e 55%,transparent 72%);animation-duration:8s}
@keyframes putar{to{transform:rotate(360deg)}}
#ornamen::before,#ornamen::after{content:"";position:absolute;left:50%;top:50%;width:270px;height:86px;margin:-43px -135px;border-radius:50%;border:1px solid #b78cff99;box-shadow:0 0 18px #b78cff44;transform:rotate(24deg);animation:denyut 4s ease-in-out infinite}
#ornamen::after{transform:rotate(-24deg);border-color:#62e6ff77;animation-delay:-2s}
@keyframes denyut{50%{opacity:.35}}
#langit{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none}
#langit i{position:absolute;border-radius:50%;background:var(--glow);box-shadow:0 0 10px var(--glow);animation:kedip 3s ease-in-out infinite}
#langit i:nth-child(3n){background:#c9a6ff;box-shadow:0 0 12px #c9a6ff}
#langit b{position:absolute;width:110px;height:2px;background:linear-gradient(90deg,transparent,#fff);transform:rotate(145deg);opacity:0;animation:meteor 6s linear infinite}
@keyframes kedip{50%{opacity:.15;transform:translateY(-14px)}}
@keyframes meteor{0%{opacity:0;translate:0 0}5%{opacity:1}22%{opacity:0;translate:-260px 180px}100%{opacity:0;translate:-260px 180px}}
.mencari #ornamen{display:none}
#status:not(:empty){position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:8px 12px;color:var(--text)}
#jumlah{color:var(--mute);margin-top:10px;font-size:.9rem}
h1{background:linear-gradient(90deg,#fff,var(--glow),#c9a6ff);-webkit-background-clip:text;background-clip:text;color:transparent}
li{background:linear-gradient(135deg,#1a2260cc,#111740aa);border:1px solid #3d52d588;border-radius:18px;padding:14px 16px;margin-bottom:10px}
h2{border-left:3px solid var(--glow);padding-left:10px}
#cari:focus{box-shadow:0 0 40px #62e6ff99}
.utama{background:linear-gradient(90deg,#3d52d5,#7a4fd6)}
#langit::after{content:"";position:absolute;left:0;right:0;bottom:0;height:16vh;background:linear-gradient(#3b2a9e99,#070a1f);clip-path:polygon(0 100%,0 60%,7% 60%,7% 35%,13% 35%,13% 70%,21% 70%,21% 15%,25% 0,29% 15%,29% 55%,38% 55%,38% 40%,46% 40%,46% 75%,55% 75%,55% 25%,62% 25%,62% 65%,70% 65%,70% 10%,76% 10%,76% 50%,85% 50%,85% 30%,92% 30%,92% 65%,100% 65%,100% 100%)}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
body{animation:none}
body::before{content:"";position:fixed;inset:-20%;z-index:-2;pointer-events:none;background:radial-gradient(circle at 20% 25%,#1fb6d555,transparent 32%),radial-gradient(circle at 82% 40%,#8a3ffc55,transparent 34%);animation:aurora 14s ease-in-out infinite alternate}
body{background-color:var(--bg);isolation:auto}
@keyframes aurora{to{transform:translate(6%,4%) scale(1.1)}}
header{border-bottom:0;background:linear-gradient(90deg,transparent,var(--glow),#c9a6ff,transparent) bottom/100% 1px no-repeat}
h1{font-size:1.7rem}
#cari{border:2px solid transparent;background:linear-gradient(var(--panel),var(--panel)) padding-box,linear-gradient(90deg,var(--glow),#8a3ffc,var(--glow)) border-box}
#fTanya,#fBarang,#pindai{background:#111740b3;border:1px solid #3d52d588;border-radius:24px;padding:16px;backdrop-filter:blur(8px);box-shadow:0 10px 30px #0006}
#pindai{margin:20px 0}
li b{background:#62e6ff1a;border:1px solid #62e6ff55;border-radius:999px;padding:4px 12px}
button:hover{border-color:var(--glow);box-shadow:0 0 14px #62e6ff55}
#urutCari{grid-column:1/-1}
button:disabled{opacity:.55;cursor:not-allowed;transform:none}
input:invalid{border-color:var(--danger)}
#hasil:empty,#semua:empty{display:none}
@media(max-width:420px){.wrap{padding-left:12px;padding-right:12px}header{padding:14px 0}h1{font-size:1.4rem}button{padding:10px 13px}li{gap:7px}li span{flex-basis:100%}li b{margin-right:auto}}
@media(prefers-reduced-motion:reduce){body::before{animation:none}}
</style>
</head>
<body>
<div id="langit" aria-hidden="true"></div>
<div class="wrap">
<header><h1 id="judul">Neo Katalog</h1><button id="nav" aria-label="Pengaturan"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="3"/><circle cx="12" cy="12" r="7"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M4.9 4.9 7 7M17 17l2.1 2.1M19.1 4.9 17 7M7 17l-2.1 2.1"/></svg></button></header>
<p id="status" role="status">Menghubungkan penyimpanan…</p>
<main id="utama">
<div id="ornamen" aria-hidden="true"><i></i><i></i><i></i></div>
<input id="cari" type="search" placeholder="Pencarian" aria-label="Cari barang" autocomplete="off">
<div class="alat" id="alatCari" hidden><select id="urutCari" aria-label="Urutkan"></select><input id="min" type="number" min="0" inputmode="numeric" placeholder="Harga min" aria-label="Harga minimum"><input id="maks" type="number" min="0" inputmode="numeric" placeholder="Harga maks" aria-label="Harga maksimum"></div>
<p id="jumlah" role="status"></p>
<ul id="hasil"></ul>
</main>
<section id="atur" hidden>
<form id="fBarang">
<h2 id="fJudul">Tambah barang</h2>
<input id="nama" placeholder="Nama barang" required maxlength="80">
<input id="harga" type="number" inputmode="numeric" min="0" step="1" placeholder="Harga (Rp)" required>
<input id="kategori" list="daftarKat" placeholder="Kategori (boleh kosong)" maxlength="30">
<datalist id="daftarKat"></datalist>
<button class="utama" id="simpan">Simpan barang</button>
<button type="button" id="batal" hidden>Batal</button>
</form>
<h2>Cadangan data</h2>
<div class="alat"><button id="unduh">Unduh cadangan</button></div>
<p>Pulihkan dari file cadangan:</p>
<input id="berkas" type="file" accept=".json,application/json" aria-label="Pilih file cadangan">
<p id="cadanganInfo" role="status"></p>
<button id="pulihkan" class="utama" hidden>Pulihkan barang</button>
<h2>Statistik barang</h2>
<p id="statistik"></p>
<h2>Semua barang</h2>
<div class="alat"><select id="saring" aria-label="Saring kategori"></select><select id="urut" aria-label="Urutkan"></select></div>
<ul id="semua"></ul>
</section>
<div id="undo" role="status" hidden><span id="undoTeks"></span><button id="batalHapus">Urungkan</button></div>
</div>
<script>
const $=id=>document.getElementById(id);
let items=[],editId=null,db=null,siap=false;
const GEAR=$('nav').innerHTML;
const KEY='neo-katalog';
// Tempel alamat Firebase Realtime Database di sini, contoh: https://nama-proyek-default-rtdb.firebaseio.com
// Kalau kosong, data disimpan di perangkat ini saja.
const DB_URL='';
async function minta(path,method='GET',data){
  const r=await fetch(DB_URL.replace(/\/+$/,'')+'/'+path+'.json',{method,cache:'no-store',body:data===undefined?undefined:JSON.stringify(data)});
  if(!r.ok)throw new Error('Database menolak: '+r.status);
  return r.json();
}
async function muat(){
  const [b,p]=await Promise.all([minta('barang'),minta('pengaturan/utama')]);
  items=Object.entries(b||{}).filter(([,d])=>d).map(([id,d])=>({...d,id}));siap=true;
  if(p)judul(p.nama);
  $('status').textContent=$('status').textContent.startsWith('Penyimpanan online')?'':$('status').textContent;
  gambar();
}
function lokal(){try{return JSON.parse(localStorage.getItem(KEY))||{}}catch(e){return {}}}
function simpanLokal(x){localStorage.setItem(KEY,JSON.stringify({...lokal(),...x}))}
function judul(n){if(n){$('judul').textContent=n;document.title=n}}

function baris(it){
  const li=document.createElement('li'),n=document.createElement('span'),h=document.createElement('b');
  n.textContent=it.nama;const k=document.createElement('small');k.textContent=' · '+kat(it);n.append(k);if(it.riwayat&&it.riwayat.length){const r=document.createElement('small');r.style.display='block';r.textContent='Sebelumnya: '+it.riwayat.map(x=>rp(x.h)+' (diganti '+String(x.t).split('-').reverse().join('/')+')').join(', ');n.append(r)}h.textContent='Rp '+Number(it.harga).toLocaleString('id-ID');
  const e=document.createElement('button'),d=document.createElement('button');
  e.textContent='Edit';d.textContent='Hapus';d.className='hapus';
  e.onclick=()=>{editId=it.id;$('nama').value=it.nama;$('harga').value=it.harga;$('kategori').value=it.kategori||'';$('fJudul').textContent='Edit barang';$('batal').hidden=false;buka(true);scrollTo(0,0);$('harga').focus()};
  d.onclick=async()=>{
    if(d.textContent==='Hapus'){d.textContent='Yakin hapus?';setTimeout(()=>d.textContent='Hapus',3000);return}
    try{
      await hapus(it.id);
      if(editId===it.id)reset();
      tawarkanUndo(it);
    }catch(err){$('status').textContent='Gagal menghapus. Kamu mungkin tidak punya izin.'}
  };
  li.append(n,h,e,d);return li;
}
function isi(ul,list,kosong){
  if(list.length)ul.replaceChildren(...list.map(baris));
  else{const li=document.createElement('li');li.textContent=kosong;ul.replaceChildren(li)}
}
function gambar(){
  const q=$('cari').value.trim().toLowerCase();
  $('utama').classList.toggle('mencari',!!q);
  $('alatCari').hidden=!q;
  if(q){
    const lo=$('min').value===''?0:Number($('min').value);
    const hi=$('maks').value===''?Infinity:Number($('maks').value);
    const rentangValid=Number.isFinite(lo)&&lo>=0&&(hi===Infinity||(Number.isFinite(hi)&&hi>=0))&&lo<=hi;
    const cocok=rentangValid?items.filter(i=>(i.nama+' '+kat(i)+' '+i.harga+' '+Number(i.harga).toLocaleString('id-ID')).toLowerCase().includes(q)&&Number(i.harga)>=lo&&Number(i.harga)<=hi):[];
    $('jumlah').textContent=!siap?'':(!rentangValid?'Rentang harga tidak valid.':cocok.length+' barang ditemukan');
    isi($('hasil'),urutkan(cocok,$('urutCari').value),!siap?'Memuat barang…':(!rentangValid?'Periksa batas harga minimum dan maksimum.':'Barang tidak ditemukan. Periksa ejaan atau batas harga.'))
  }
  else{$('hasil').replaceChildren();$('jumlah').textContent=''}
  $('hasil').querySelectorAll('button').forEach(b=>b.remove());
  const daftar=[...new Set(items.map(kat))].sort(),pilih=$('saring').value;
  $('saring').replaceChildren(new Option('Semua kategori',''),...daftar.map(k=>new Option(k,k)));
  $('saring').value=daftar.includes(pilih)?pilih:'';
  $('daftarKat').replaceChildren(...daftar.map(k=>new Option(k)));
  statistik();
  isi($('semua'),urutkan(items.filter(i=>!$('saring').value||kat(i)===$('saring').value),$('urut').value),siap?'Belum ada barang. Isi formulir di atas.':'Memuat barang…');
}
function kat(i){return i.kategori||'Tanpa kategori'}
function urutkan(list,cara){return [...list].sort((a,b)=>cara==='murah'?a.harga-b.harga:cara==='mahal'?b.harga-a.harga:String(a.nama).localeCompare(b.nama))}
const rp=x=>'Rp '+Math.round(x).toLocaleString('id-ID');
function statistik(){
  if(!items.length){$('statistik').textContent='Belum ada data.';return}
  const u=urutkan(items,'murah'),a=u[0],z=u[u.length-1],hit={};
  items.forEach(i=>hit[kat(i)]=(hit[kat(i)]||0)+1);
  $('statistik').textContent=`Jumlah barang: ${items.length}
Harga rata-rata: ${rp(items.reduce((t,i)=>t+Number(i.harga),0)/items.length)}
Termurah: ${a.nama} (${rp(a.harga)})
Termahal: ${z.nama} (${rp(z.harga)})
Per kategori: ${Object.entries(hit).map(([k,n])=>k+' '+n).join(', ')}`;
}
async function tulis(it){
  if(!it||typeof it.id!=='string'||!/^[\w-]{1,40}$/.test(it.id))throw new Error('ID barang tidak valid');
  const nama=String(it.nama||'').trim(),harga=Number(it.harga),kategori=String(it.kategori||'').trim().slice(0,30);
  if(!nama||nama.length>80||!Number.isSafeInteger(harga)||harga<0)throw new Error('Nama atau harga barang tidak valid');
  it={...it,nama,harga,kategori};
  const lama=items.find(x=>x.id===it.id);
  let riwayat=(lama&&lama.riwayat)||it.riwayat||[];
  if(lama&&Number(lama.harga)!==Number(it.harga))riwayat=[{h:Number(lama.harga),t:new Date().toLocaleDateString('sv-SE')},...riwayat].slice(0,5);
  it={...it,riwayat};
  const {id,...data}=it;
  if(db){await minta('barang/'+id,'PUT',data);await muat().catch(()=>{})}
  else{const baru=[...items.filter(x=>x.id!==id),it];simpanLokal({items:baru});items=baru;gambar()}
}
async function hapus(id){
  if(db){await minta('barang/'+id,'DELETE');await muat().catch(()=>{})}
  else{const baru=items.filter(x=>x.id!==id);simpanLokal({items:baru});items=baru;gambar()}
}
let terhapus=[],waktu;
function tawarkanUndo(it){
  terhapus.push(it);clearTimeout(waktu);
  $('undoTeks').textContent=it.nama+' dihapus.';$('undo').hidden=false;
  waktu=setTimeout(()=>{terhapus=[];$('undo').hidden=true},8000);
}
$('batalHapus').onclick=async()=>{
  const it=terhapus.pop();if(!it)return;
  try{await tulis(it)}catch(e){terhapus.push(it);$('status').textContent='Gagal mengembalikan barang.';return}
  if(!terhapus.length)$('undo').hidden=true;else $('undoTeks').textContent=terhapus[terhapus.length-1].nama+' dihapus.';
};
for(const id of ['urut','urutCari']){$(id).append(new Option('Urut nama','nama'),new Option('Harga termurah','murah'),new Option('Harga termahal','mahal'));$(id).onchange=gambar}
$('saring').onchange=gambar;
$('cari').oninput=$('min').oninput=$('maks').oninput=gambar;

function pakaiLokal(){
  const x=lokal();items=x.items||[];judul(x.nama);siap=true;gambar();
  $('status').textContent='Mode perangkat: data hanya tersimpan di sini.';
}
let cadangan=[];
const info=t=>$('cadanganInfo').textContent=t;
$('unduh').onclick=async()=>{
  if(!siap){info('Data belum selesai dimuat.');return}
  const data=JSON.stringify(items,null,2),filename='cadangan-katalog-'+new Date().toLocaleDateString('sv-SE')+'.json';
  try{
    const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([data],{type:'application/json'}));a.download=filename;a.click();
    info('Cadangan '+items.length+' barang dibuat.');
    return true;
  }catch(e){info('Cadangan batal atau gagal diunduh.')}
};
$('berkas').onchange=async()=>{
  cadangan=[];$('pulihkan').hidden=true;
  const f=$('berkas').files[0];if(!f)return;
  try{
    const d=JSON.parse(await f.text());
    if(!Array.isArray(d))throw new Error('Format cadangan harus berupa daftar barang.');
    const ids=new Set();
    const valid=d.every(x=>x&&typeof x.id==='string'&&/^[\w-]{1,40}$/.test(x.id)&&!ids.has(x.id)&&ids.add(x.id)&&typeof x.nama==='string'&&x.nama.trim().length<=80&&Number.isSafeInteger(Number(x.harga))&&Number(x.harga)>=0);
    if(!valid)throw new Error('Ada data barang yang tidak valid atau ID ganda.');
    cadangan=d.map(x=>({id:x.id,nama:x.nama.trim(),harga:Number(x.harga),kategori:String(x.kategori||'').slice(0,30),riwayat:Array.isArray(x.riwayat)?x.riwayat.filter(r=>r&&Number.isSafeInteger(Number(r.h))&&Number(r.h)>=0&&/^\d{4}-\d{2}-\d{2}$/.test(String(r.t))).slice(0,5).map(r=>({h:Number(r.h),t:String(r.t)})):[]}));
    info(cadangan.length+' barang siap dipulihkan. Data dengan ID sama akan diperbarui; barang lain tetap dipertahankan.');
    $('pulihkan').hidden=!cadangan.length;
  }catch(e){info('File ini bukan cadangan yang bisa dibaca.')}
  $('berkas').value='';
};
$('pulihkan').onclick=async()=>{
  if(!siap)return;
  $('pulihkan').disabled=true;let n=0;
  if(items.length&&!await $('unduh').onclick()){info('Pemulihan dibatalkan karena data sekarang belum tercadangkan.');$('pulihkan').disabled=false;return}
  const sebelum=items.map(x=>({...x,riwayat:Array.isArray(x.riwayat)?x.riwayat.map(r=>({...r})):[]}));
  try{
    for(const it of cadangan){await tulis(it);n++}
    $('pulihkan').hidden=true;info(n+' barang dipulihkan.');
  }catch(e){
    let pulih=true;
    try{
      const idsCadangan=new Set(cadangan.map(x=>x.id));
      for(const id of idsCadangan){
        const lama=sebelum.find(x=>x.id===id);
        if(lama)await tulis(lama);else await hapus(id);
      }
    }catch(rollbackError){pulih=false}
    info(pulih?'Pemulihan gagal. Perubahan yang sempat dilakukan sudah dibatalkan.':'Pemulihan gagal dan pembatalan otomatis tidak tuntas. Periksa data lalu pulihkan dari cadangan.');
  }
  $('pulihkan').disabled=false;
};

function buka(atur){$('langit').hidden=atur;$('atur').hidden=!atur;$('utama').hidden=atur;const n=$('nav');if(atur){n.innerHTML='<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 11 12 3l9 8M5 10v10h5v-6h4v6h5V10"/></svg>';n.setAttribute('aria-label','Halaman utama')}else{n.innerHTML=GEAR;n.setAttribute('aria-label','Pengaturan')}}
function reset(){editId=null;ganda='';$('fBarang').reset();$('fJudul').textContent='Tambah barang';$('batal').hidden=true}

$('nav').onclick=()=>buka($('atur').hidden);
$('batal').onclick=reset;

let ganda='';
for(const id of ['nama','harga','kategori'])$(id).addEventListener('input',()=>{ganda=''});
$('fBarang').onsubmit=async ev=>{
  ev.preventDefault();
  if(!siap){$('status').textContent='Tunggu, penyimpanan belum siap.';return}
  const data={nama:$('nama').value.trim(),harga:Number($('harga').value),kategori:$('kategori').value.trim()};
  if(!data.nama)return;
  const kunci=data.nama.toLowerCase();
  if(items.some(i=>i.id!==editId&&String(i.nama).toLowerCase()===kunci)&&ganda!==kunci){ganda=kunci;$('status').textContent='Barang bernama sama sudah ada. Ketuk Simpan sekali lagi kalau tetap mau menyimpan.';scrollTo(0,0);return}
  ganda='';
  const id=editId||Date.now().toString(36)+Math.random().toString(36).slice(2,6);
  $('simpan').disabled=true;
  try{
    await tulis({id,...data});
    reset();$('status').textContent='Barang tersimpan.';setTimeout(()=>{if($('status').textContent==='Barang tersimpan.')$('status').textContent=''},2500);
  }catch(err){$('status').textContent='Gagal menyimpan. Periksa koneksi atau izinmu.'}
  $('simpan').disabled=false;
};

function pakaiLokal(){
  const x=lokal();items=x.items||[];judul(x.nama);siap=true;gambar();
  $('status').textContent='Mode perangkat: data hanya tersimpan di sini.';
}
(()=>{
  gambar();
  db=!!DB_URL;
  if(!db)return pakaiLokal();
  const gagal=()=>$('status').textContent='Penyimpanan online belum terbaca. Periksa koneksi.';
  const segarkan=()=>muat().catch(gagal);
  segarkan();
  const es=new EventSource(DB_URL.replace(/\/+$/,'')+'/.json');
  es.addEventListener('put',segarkan);es.addEventListener('patch',segarkan);es.onerror=gagal;
})();
</script>
</body>
</html>
