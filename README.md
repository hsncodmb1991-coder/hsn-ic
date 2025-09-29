<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>مشروع الكتب الإسلامية — اختر الكتاب</title>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;600;800&display=swap" rel="stylesheet">
  <style>
    body { margin:0; font-family:'Tajawal', sans-serif; background:#f6faf8; color:#0f172a; }
    header { display:flex; align-items:center; justify-content:space-between;
             padding:18px 22px; background:linear-gradient(180deg,#0ea5e9,#22c55e); color:#fff }
    header h1 { margin:0; font-size:22px }
    .container { max-width:1000px; margin:auto; padding:18px }
    .grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:14px }
    .card { background:#fff; border:1px solid #e5e7eb; border-radius:16px; padding:16px;
            transition:0.2s; }
    .card:hover { transform:translateY(-2px); box-shadow:0 6px 14px rgba(0,0,0,0.08); }
    .title { font-weight:800; margin-bottom:6px }
    .desc { color:#6b7280; font-size:.95rem }
    .btn { display:inline-block; margin-top:10px; padding:8px 14px; border-radius:8px;
           background:#10b981; color:#fff; text-decoration:none; font-weight:600 }
  </style>
</head>
<body>
  <header>
    <h1>📚 مشروع الكتب الإسلامية</h1>
    <div>واجهة اختيار الكتب</div>
  </header>

  <div class="container">
    <div class="grid">
      <!-- بطاقة كتاب غذاء الألباب -->
      <div class="card">
        <div class="title">غذاء الألباب في شرح منظومة الآداب</div>
        <div class="desc">للسفاريني — أسئلة وفوائد وتعريف</div>
        <a class="btn" href="ghidhaa.html">فتح الكتاب</a>
      </div>

      <!-- بطاقات مستقبلية لكتب أخرى -->
      <div class="card">
        <div class="title">كتاب قادم</div>
        <div class="desc">سيُضاف لاحقًا</div>
        <a class="btn" href="#">قريبًا</a>
      </div>
    </div>
  </div>
</body>
</html>
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>غذاء الألباب — أسئلة وفوائد</title>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;600;800&display=swap" rel="stylesheet">
  <style>
    body { margin:0; font-family:'Tajawal', sans-serif; background:#f6faf8; color:#0f172a; }
    header { display:flex; align-items:center; gap:10px; padding:16px; background:#10b981; color:#fff }
    header a { color:#fff; text-decoration:none; padding:6px 10px; border:1px solid rgba(255,255,255,.5); border-radius:8px }
    .container { max-width:900px; margin:auto; padding:16px }
    .tabs { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:16px }
    .tab { padding:10px 14px; border:1px solid #e5e7eb; border-radius:20px; cursor:pointer; background:#fff }
    .tab.active { background:#10b981; color:#fff; border-color:#10b981 }
    .list { display:none; gap:12px }
    .q { background:#fff; border:1px solid #e5e7eb; border-radius:14px; padding:14px }
    details { background:#f9fafb; padding:10px; border-radius:10px; margin-top:6px }
    .benefit { background:#fff; border:1px solid #e5e7eb; border-radius:14px; padding:12px }
  </style>
</head>
<body>
  <header>
    <a href="index.html">← رجوع</a>
    <h2>غذاء الألباب — أسئلة وفوائد</h2>
  </header>

  <div class="container">
    <div class="tabs">
      <button class="tab active" data-tab="questions">الأسئلة</button>
      <button class="tab" data-tab="benefits">الفوائد</button>
      <button class="tab" data-tab="about">عن الكتاب</button>
    </div>

    <div id="questions" class="list"></div>
    <div id="benefits" class="list"></div>
    <div id="about" class="list"></div>
  </div>

<script>
// ====== 20 سؤال مع الإجابات ======
const QUESTIONS = [
  {t:"ما معنى الإخلاص ولماذا هو أصل الأعمال؟", a:"الإخلاص تصفية القصد لله وحده بلا التفات لمدح الناس أو ذمهم؛ وهو شرط قبول الأعمال."},
  {t:"اذكر طبقات الناس في الأدب الشرعي.", a:"منهم السابقون الملتزمون، والمتوسطون الآتون بالجمهور، والمقصرون المفرطون."},
  {t:"ما مراتب العلم والتعلم؟", a:"السماع، الفهم، الحفظ، المذاكرة، التكرار، العمل، الدعوة."},
  {t:"ما أوجه النصيحة لله وكتابه ورسوله وأئمة المسلمين وعامتهم؟", a:"لله التوحيد، لكتابه التعظيم والعمل به، لرسوله الاتباع، للأئمة المعاونة، للعامة الإرشاد والشفقة."},
  {t:"ما أقسام الهداية؟", a:"هداية الدلالة والإرشاد، وهداية التوفيق والإلهام."},
  {t:"اذكر شيئًا من آفات اللسان.", a:"الغيبة، النميمة، الكذب، السخرية، الفحش."},
  {t:"ما ضوابط الغيبة؟", a:"الأصل تحريمها، إلا لمصلحة شرعية كالتظلم والاستفتاء والتحذير."},
  {t:"ما النميمة وما علاجها؟", a:"النميمة نقل الكلام للإفساد، وعلاجها تقوى الله، نصح النمام، عدم تصديقه."},
  {t:"هل كل ما يتكلم به الإنسان يُكتب؟", a:"نعم، يكتب الملكان كل قول وعمل، لذا يجب ضبط اللسان."},
  {t:"اذكر فوائد غض البصر.", a:"طهارة القلب، حفظ الوقت، سلامة الفكر، البعد عن الفاحشة."},
  {t:"ما مراتب الإنكار في الأمر بالمعروف؟", a:"باليد ثم باللسان ثم بالقلب حسب القدرة."},
  {t:"هل يشترط عدالة الآمر بالمعروف؟", a:"لا، فالمقصود إزالة المنكر، لكن الأكمل أن يكون عدلاً."},
  {t:"ما آداب السلام؟", a:"البدء بالسلام سنة مؤكدة، وردّه واجب، وصيغه المشروعة معروفة."},
  {t:"اذكر بعض آداب الاستئذان.", a:"الطرق برفق، التعريف بالنفس، عدم الوقوف بوجه الباب."},
  {t:"ما خلاصة آداب الأكل والشرب؟", a:"التسمية، الأكل باليمين، الأكل مما يليه، الحمد بعده، ترك الإسراف."},
  {t:"اذكر بعض آداب المسجد.", a:"خفض الصوت، ترك البيع والشراء، توقير المسجد وصيانته."},
  {t:"ما فضل بر الوالدين؟", a:"من أعظم القربات، ويدخل الجنة، ويستمر بعد موتهما بالدعاء والصلة."},
  {t:"ما آداب النوم؟", a:"ذكر الله، الوضوء، النوم على الشق الأيمن، نفض الفراش."},
  {t:"ما منزلة الذكر والدعاء؟", a:"الذكر حياة القلوب وسبب الطمأنينة، والدعاء عبادة عظيمة."},
  {t:"ما شروط التوبة النصوح؟", a:"الإقلاع عن الذنب، الندم، العزم على عدم العودة، رد الحقوق."}
];

// ====== 10 فوائد ======
const BENEFITS = [
  "الإخلاص شرط لقبول العمل.",
  "اللسان أخطر الجوارح ويجب حفظه.",
  "الأمر بالمعروف والنهي عن المنكر من شعائر الإسلام.",
  "السلام شعار المسلمين وفيه نشر المودة.",
  "غض البصر يحفظ القلب من الشهوات.",
  "بر الوالدين من أعظم القربات.",
  "المساجد بيوت الله لها آداب خاصة.",
  "الذكر والدعاء حياة القلوب.",
  "التوبة النصوح سبب لمغفرة الذنوب.",
  "العلم يرفع الله به الدرجات."
];

// ====== تعريف بالكتاب ======
const ABOUT = `
<div class="benefit">
<b>عن الكتاب:</b> "غذاء الألباب في شرح منظومة الآداب" للإمام السفاريني (ت 1188هـ)،
وهو شرح لمنظومة ابن عبد القوي في الآداب الشرعية، يجمع أبواب الإخلاص، النصيحة، العلم، آفات اللسان،
الغيبة والنميمة، الأمر بالمعروف والنهي عن المنكر، آداب الطعام والشراب، بر الوالدين،
آداب المساجد، الذكر والدعاء، آداب النوم، وآداب أخرى كثيرة.
</div>`;

// ====== عرض البيانات ======
const qWrap = document.getElementById('questions');
QUESTIONS.forEach((q,i)=>{
  qWrap.innerHTML += `<div class="q"><b>${i+1}. ${q.t}</b>
    <details><summary>إظهار الإجابة</summary>${q.a}</details></div>`;
});

const bWrap = document.getElementById('benefits');
BENEFITS.forEach((b,i)=>{
  bWrap.innerHTML += `<div class="benefit">${i+1} - ${b}</div>`;
});

document.getElementById('about').innerHTML = ABOUT;

// ====== التبويبات ======
const tabs = document.querySelectorAll('.tab');
tabs.forEach(btn=>btn.addEventListener('click',()=>{
  tabs.forEach(x=>x.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.list').forEach(x=>x.style.display='none');
  document.getElementById(btn.dataset.tab).style.display='grid';
}));

// الأسئلة أول صفحة
document.getElementById('questions').style.display='grid';
</script>
</body>
</html>
