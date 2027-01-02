
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090909">
<title>رَوَاء | القرآن الكريم</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#090909;color:#f5f0e5;
 font-family:Tahoma,Arial,sans-serif;
}
header{
 text-align:center;padding:30px 15px;
 background:linear-gradient(135deg,#090909,#211906);
 border-bottom:1px solid #b99742;
}
.logo{font-size:38px;color:#d8b65c;font-weight:bold}
header p{color:#c5b98e}
nav{
 display:flex;justify-content:center;gap:10px;
 flex-wrap:wrap;padding:15px;
}
button,select,input{
 background:#171717;color:#f4d77d;
 border:1px solid #9b7b32;border-radius:9px;
 padding:12px;font-size:15px;
}
button{cursor:pointer}
button:hover{background:#3b2c0b}
main{max-width:950px;margin:auto;padding:15px}
.card{
 background:#141414;border:1px solid #55451f;
 border-radius:15px;padding:20px;margin-bottom:18px;
}
h2{color:#d9b75d;font-size:21px}
label{display:block;margin:15px 0 7px;color:#d9b75d}
select,input{width:100%}
.controls{
 display:grid;grid-template-columns:repeat(2,minmax(0,1fr));
 gap:12px;
}
.player{text-align:center}
.current{
 color:#f4d77d;font-size:26px;line-height:2.2;
 min-height:110px;padding:15px;
}
.status{color:#b8a36a;margin:12px}
.ayah-list{
 line-height:2.5;font-size:23px;text-align:center;
 padding:15px;color:#eee2c1;
}
.ayah{
 display:inline;
 padding:3px;
 border-radius:5px;
}
.ayah.active{
 background:#554016;color:#fff0ae;
}
.ayah.done{color:#a58e59}
footer{
 text-align:center;padding:25px;color:#9d8b5b;
 border-top:1px solid #443719;
}
@media(max-width:550px){
 .controls{grid-template-columns:1fr}
 .current{font-size:22px}
 .ayah-list{font-size:20px}
}
</style>
</head>

<body>

<header>
 <div class="logo">رَوَاء</div>
 <p>رفيقك في تلاوة القرآن الكريم</p>
</header>

<nav>
 <button onclick="showSection('quran')">القرآن الكريم</button>
 <button onclick="showSection('adhkar')">الأذكار</button>
 <button onclick="showSection('tasbih')">المسبحة</button>
</nav>

<main>

<section id="quran">

<div class="card">
<h2>القرآن الكريم</h2>

<label>اختر السورة</label>
<select id="surah"></select>

<label>اختر القارئ</label>
<select id="reciter">
 <option value="ar.alafasy">مشاري العفاسي</option>
 <option value="ar.mahermuaiqly">ماهر المعيقلي</option>
 <option value="ar.yasseraldosari">ياسر الدوسري</option>
</select>

<div class="controls">
 <div>
  <label>من الآية</label>
  <input id="start" type="number" min="1" value="1">
 </div>
 <div>
  <label>إلى الآية</label>
  <input id="end" type="number" min="1" value="10">
 </div>
</div>

<br>
<button onclick="loadRange()">عرض الآيات</button>
</div>

<div class="card player">
<h2>التلاوة الصوتية</h2>
<div id="current" class="current">اختر السورة والآيات للبدء</div>
<div id="status" class="status">جاهز للتلاوة</div>

<button onclick="playQuran()">▶ تشغيل</button>
<button onclick="pauseQuran()">⏸ إيقاف مؤقت</button>
<button onclick="resumeQuran()">استكمال</button>
<button onclick="stopQuran()">⏹ إيقاف</button>

<audio id="audio" preload="none"></audio>
</div>

<div class="card">
<h2>الآيات المحددة</h2>
<div id="verses" class="ayah-list">
اختر السورة وحدد الآيات
</div>
</div>

</section>

<section id="adhkar" style="display:none">
<div class="card">
<h2>أذكار يومية</h2>
<div id="dhikr" class="current">
سُبْحَانَ اللَّهِ وَبِحَمْدِهِ
</div>
<button onclick="nextDhikr()">ذكر آخر</button>
</div>
</section>

<section id="tasbih" style="display:none">
<div class="card player">
<h2>المسبحة الإلكترونية</h2>
<div id="count" class="current">0</div>
<button onclick="increment()">تسبيح</button>
<button onclick="resetCount()">تصفير</button>
</div>
</section>

</main>

<footer>
رَوَاء | اللهم اجعل القرآن ربيع قلوبنا
</footer>

<script>
const API="https://api.alquran.cloud/v1";

const surahSelect=document.getElementById("surah");
const reciterSelect=document.getElementById("reciter");
const audio=document.getElementById("audio");

let allVerses=[];
let selectedVerses=[];
let currentIndex=0;
let playing=false;
let count=0;
let generation=0;

async function getJSON(url){
 const response=await fetch(url);
 if(!response.ok) throw new Error("تعذر الاتصال بالمصدر");
 const data=await response.json();
 if(data.code!==200) throw new Error("تعذر تحميل البيانات");
 return data.data;
}

async function init(){
 try{
  const surahs=await getJSON(API+"/surah");

  surahSelect.innerHTML="";

  surahs.forEach(s=>{
   const option=document.createElement("option");
   option.value=s.number;
   option.textContent=s.number+" - "+s.name;
   option.dataset.count=s.numberOfAyahs;
   surahSelect.appendChild(option);
  });

  updateEnd();
 }catch(error){
  document.getElementById("status").textContent=
  "تعذر تحميل السور. تحقق من الإنترنت.";
 }
}

function updateEnd(){
 const selected=surahSelect.selectedOptions[0];
 if(!selected)return;
 const total=Number(selected.dataset.count);
 document.getElementById("start").max=total;
 document.getElementById("end").max=total;
 document.getElementById("end").value=total;
}

surahSelect.addEventListener("change",updateEnd);

async function loadRange(){
 stopQuran();

 const number=Number(surahSelect.value);
 const start=Number(document.getElementById("start").value);
 const end=Number(document.getElementById("end").value);

 if(!number||!start||!end||start<1||end<start){
  alert("تأكد من أرقام الآيات");
  return;
 }

 try{
  document.getElementById("status").textContent="جارٍ تحميل الآيات...";

  allVerses=await getJSON(API+"/surah/"+number+"/quran-uthmani");

  const total=allVerses.ayahs.length;

  if(end>total||start>total){
   alert("رقم الآية أكبر من عدد آيات السورة");
   return;
  }

  selectedVerses=allVerses.ayahs.filter(
   a=>a.numberInSurah>=start&&a.numberInSurah<=end
  );

  currentIndex=0;
  renderVerses();

  document.getElementById("current").textContent=
  "تم تجهيز "+selectedVerses.length+" آية";

  document.getElementById("status").textContent="جاهز للتلاوة";

 }catch(error){
  document.getElementById("status").textContent=
  "حدث خطأ في تحميل الآيات";
 }
}

function renderVerses(){
 const container=document.getElementById("verses");
 container.innerHTML="";

 selectedVerses.forEach((v,i)=>{
  const span=document.createElement("span");
  span.className="ayah";
  span.id="verse-"+i;
  span.textContent=v.text+" ۝ ";
  container.appendChild(span);
 });
}

function highlightVerse(){
 selectedVerses.forEach((v,i)=>{
  const element=document.getElementById("verse-"+i);
  if(!element)return;

  element.classList.toggle("active",i===currentIndex);
  element.classList.toggle("done",i<currentIndex);
 });

 const current=document.getElementById("verse-"+currentIndex);

 if(current){
  current.scrollIntoView({
   behavior:"smooth",
   block:"center"
  });
 }
}

async function playQuran(){
 if(!selectedVerses.length){
  alert("حدد السورة والآيات أولاً");
  return;
 }

 stopQuran();
 generation++;
 const myGeneration=generation;
 playing=true;
 currentIndex=0;

 await playNext(myGeneration);
}

async function playNext(myGeneration){
 if(myGeneration!==generation||!playing)return;

 if(currentIndex>=selectedVerses.length){
  playing=false;
  document.getElementById("status").textContent="اكتملت التلاوة";
  document.getElementById("current").textContent="صدق الله العظيم";
  return;
 }

 const verse=selectedVerses[currentIndex];

 document.getElementById("current").textContent=verse.text;
 document.getElementById("status").textContent=
 "الآية "+verse.numberInSurah+" من "+selectedVerses.length;

 highlightVerse();

 try{
  const edition=reciterSelect.value;
  const data=await getJSON(
   API+"/ayah/"+verse.number+"/"+edition
  );

  if(myGeneration!==generation||!playing)return;

  if(!data.audio)throw new Error("التسجيل غير متوفر");

  audio.src=data.audio;
  audio.load();

  await audio.play();

 }catch(error){
  if(myGeneration!==generation)return;

  playing=false;
  document.getElementById("status").textContent=
  "تعذر تشغيل تسجيل هذه الآية. تحقق من اتصال الإنترنت أو توفر تسجيل القارئ.";
 }
}

audio.addEventListener("ended",()=>{
 if(!playing)return;
 currentIndex++;
 playNext(generation);
});

function pauseQuran(){
 if(!audio.paused){
  audio.pause();
  playing=false;
  document.getElementById("status").textContent="متوقف مؤقتاً";
 }
}

function resumeQuran(){
 if(!selectedVerses.length)return;

 if(currentIndex>=selectedVerses.length){
  playQuran();
  return;
 }

 playing=true;
 audio.play().catch(()=>{
  document.getElementById("status").textContent=
  "اضغط تشغيل لاستكمال التلاوة";
 });
}

function stopQuran(){
 generation++;
 playing=false;
 audio.pause();
 audio.currentTime=0;
}

function showSection(id){
 ["quran","adhkar","tasbih"].forEach(section=>{
  document.getElementById(section).style.display=
  section===id?"block":"none";
 });
}

const adhkar=[
 "سُبْحَانَ اللَّهِ وَبِحَمْدِهِ",
 "أَسْتَغْفِرُ اللَّهَ وَأَتُوبُ إِلَيْهِ",
 "لَا إِلَهَ إِلَّا اللَّهُ",
 "اللَّهُمَّ صَلِّ وَسَلِّمْ عَلَى نَبِيِّنَا مُحَمَّدٍ",
 "سُبْحَانَ اللَّهِ وَالْحَمْدُ لِلَّهِ"
];

let dhikrIndex=0;

function nextDhikr(){
 dhikrIndex=(dhikrIndex+1)%adhkar.length;
 document.getElementById("dhikr").textContent=
 adhkar[dhikrIndex];
}

function increment(){
 count++;
 document.getElementById("count").textContent=count;
}

function resetCount(){
 count=0;
 document.getElementById("count").textContent=count;
}

init();
</script>
</body>
</html>
