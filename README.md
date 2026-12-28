<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عرض البحث المدرسي</title>

<style>
:root {
  --bg: #08070b;
  --panel: #111016;
  --purple: #9670d8;
  --white: #f7f5fa;
  --line: rgba(150,112,216,.48);
  --glow: rgba(150,112,216,.16);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: var(--bg);
  color: var(--white);
  font-family: Tahoma, Arial, sans-serif;
  line-height: 1.8;
}

button {
  font: inherit;
}

.screen {
  display: none;
  min-height: 100vh;
  width: 100%;
  padding: 42px 6% 110px;
  animation: fade .35s ease;
}

.screen.active {
  display: flex;
  flex-direction: column;
}

@keyframes fade {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

.center {
  align-items: center;
  justify-content: center;
  text-align: center;
}

.eyebrow {
  font-size: .88rem;
  margin-bottom: 12px;
}

h1 {
  font-size: clamp(2rem,5vw,4.5rem);
  margin-bottom: 18px;
}

h2 {
  font-size: clamp(1.45rem,3vw,2.5rem);
}

.main-question {
  font-size: clamp(1.15rem,2.5vw,1.8rem);
  max-width: 1000px;
  margin-bottom: 32px;
}

/* أسماء الطلاب في الصفحة الرئيسية */

.student-names {
  display: flex;
  flex-direction: column;
  gap: 9px;
  align-items: center;
  margin: 12px 0 28px;
}

.student-link {
  color: var(--white);
  border: 0;
  background: transparent;
  padding: 3px 12px;
  cursor: pointer;
  font-size: 1.2rem;
}

.student-link:before {
  content: "";
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--purple);
  margin-left: 12px;
}

/* بيانات المعلم والمدرسة */

.meta-row {
  width: min(760px,100%);
  margin: 14px auto 34px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px 34px;
  text-align: center;
}

.meta-item.district {
  grid-column: 1 / -1;
}

.meta-label,
.meta-value {
  color: var(--white);
}

/* الأزرار */

.primary-btn,
.nav-btn {
  border: 1px solid var(--purple);
  color: var(--white);
  background: rgba(150,112,216,.07);
  cursor: pointer;
  transition: .2s;
}

.primary-btn {
  border-radius: 999px;
  padding: 12px 30px;
  min-width: 190px;
}

.primary-btn:hover,
.nav-btn:hover {
  background: rgba(150,112,216,.13);
  box-shadow: 0 0 18px var(--glow);
}

/* صفحة اختيار الطلاب */

.section-heading {
  text-align: center;
  margin: 0 auto 38px;
}

.student-list {
  width: min(1050px,100%);
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(3,minmax(0,1fr));
  gap: 20px;
}

.student-card {
  width: 100%;
  min-height: 220px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  text-align: center;
  border: 1.5px solid var(--purple);
  background: #0d0b11;
  color: var(--white);
  border-radius: 20px;
  padding: 24px 14px;
  cursor: pointer;
  transition: .2s;
}

.student-card:hover {
  box-shadow: 0 0 18px var(--glow);
  transform: translateY(-3px);
}

.student-icon {
  width: 48px;
  height: 48px;
  color: var(--purple);
}

.student-card strong {
  font-size: 1.15rem;
}

.student-card small {
  color: var(--white);
  font-size: .9rem;
}

/* صفحة محتوى الطالب */

.content-wrap {
  width: min(1050px,100%);
  margin: 0 auto;
}

.content-panel {
  background: var(--panel);
  border: 1px solid rgba(150,112,216,.22);
  border-radius: 16px;
  padding: 35px;
  min-height: 260px;
}

.content-panel h3 {
  margin: 22px 0 8px;
}

.content-panel p {
  white-space: pre-wrap;
}

/* صفحة المصادر */

.sources-list {
  width: min(900px,100%);
  margin: 0 auto;
  padding: 0;
  list-style: none;
  counter-reset: source;
}

.sources-list li {
  counter-increment: source;
  padding: 16px 18px;
  margin-bottom: 12px;
  background: var(--panel);
  border: 1px solid rgba(150,112,216,.22);
  border-radius: 12px;
}

.sources-list li:before {
  content: counter(source,decimal-leading-zero);
  margin-left: 14px;
  border-left: 1px solid var(--purple);
  padding-left: 14px;
}

/* أزرار التنقل */

.footer-nav {
  position: fixed;
  bottom: 18px;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  z-index: 5;
}

.nav-btn {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  font-size: 1.25rem;
}

.progress {
  color: var(--white);
  background: #111016;
  border: 1px solid rgba(150,112,216,.2);
  border-radius: 999px;
  padding: 7px 14px;
}

/* توافق الموبايل */

@media(max-width:600px) {

  .screen {
    padding: 30px 18px 100px;
  }

  .student-list {
    grid-template-columns: 1fr;
    gap: 14px;
  }

  .student-card {
    min-height: 145px;
  }

  .meta-row {
    gap: 12px 10px;
  }

  .nav-btn {
    width: 44px;
    height: 44px;
  }
}
</style>
</head>

<body>

<!-- الصفحة الرئيسية -->

<section id="home" class="screen active center">

  <p class="eyebrow">بحث مدرسي تفاعلي</p>

  <h1 id="groupName">اسم المجموعة هنا</h1>

  <p class="main-question" id="mainQuestion">
    اكتبي السؤال البحثي الرئيسي هنا
  </p>

  <div class="student-names">

    <button class="student-link">
      اسم الطالب الأول
    </button>

    <button class="student-link">
      اسم الطالب الثاني
    </button>

    <button class="student-link">
      اسم الطالب الثالث
    </button>

  </div>

  <div class="meta-row">

    <div class="meta-item">
      <div class="meta-label">المعلم المشرف</div>
      <div class="meta-value" id="supervisor">
        اسم المعلم المشرف
      </div>
    </div>

    <div class="meta-item">
      <div class="meta-label">المدرسة</div>
      <div class="meta-value" id="school">
        اسم المدرسة
      </div>
    </div>

    <div class="meta-item district">
      <div class="meta-label">الإدارة التعليمية</div>
      <div class="meta-value" id="district">
        اسم الإدارة التعليمية
      </div>
    </div>

  </div>

  <button class="primary-btn" onclick="showScreen('students')">
    ابدأ عرض البحث ↗
  </button>

</section>


<!-- صفحة اختيار الطلاب -->

<section id="students" class="screen">

  <div class="section-heading">

    <p class="eyebrow">محتويات البحث</p>

    <h2>أعضاء المجموعة</h2>

    <p>اختاري الطالب لعرض البحث الخاص به</p>

  </div>

  <div class="student-list" id="studentList"></div>

  <div style="text-align:center;margin-top:28px">

    <button class="primary-btn" onclick="showScreen('sources')">
      المصادر والمراجع ↗
    </button>

  </div>

</section>


<!-- صفحة محتوى الطالب -->

<section id="content" class="screen">

  <div class="content-wrap">

    <div class="section-heading">

      <p id="contentStudentName"></p>

      <h2 id="contentTitle"></h2>

    </div>

    <div class="content-panel" id="contentBody">

      محتوى البحث هنا

    </div>

  </div>

</section>


<!-- صفحة المصادر -->

<section id="sources" class="screen">

  <div class="section-heading">

    <p class="eyebrow">توثيق البحث</p>

    <h2>المصادر والمراجع</h2>

    <p>المراجع التي اعتمد عليها فريق البحث</p>

  </div>

  <ol class="sources-list">

    <li>اكتبي المصدر الأول هنا.</li>

    <li>اكتبي المصدر الثاني هنا.</li>

    <li>اكتبي المصدر الثالث هنا.</li>

  </ol>

</section>


<!-- شريط التنقل -->

<nav class="footer-nav">

  <button class="nav-btn" onclick="goBack()" title="رجوع">
    ←
  </button>

  <span class="progress" id="progress">
    الصفحة 1 من 4
  </span>

  <button class="nav-btn" onclick="showScreen('home')" title="الرئيسية">
    ⌂
  </button>

  <button class="nav-btn" onclick="goNext()" title="التالي">
    →
  </button>

</nav>


<script>

/* بيانات الطلاب ومحتوى البحث */

const students = [

  {
    name: "اسم الطالب الأول",

    question: "السؤال الفرعي الأول",

    content: `
      <h3>العنوان الرئيسي الأول</h3>

      <p>
        اكتبي محتوى الطالب الأول هنا.
      </p>

      <h3>عنوان فرعي</h3>

      <p>
        أضيفي المزيد من المعلومات هنا.
      </p>
    `
  },

  {
    name: "اسم الطالب الثاني",

    question: "السؤال الفرعي الثاني",

    content: `
      <h3>العنوان الرئيسي</h3>

      <p>
        اكتبي محتوى الطالب الثاني هنا.
      </p>
    `
  },

  {
    name: "اسم الطالب الثالث",

    question: "السؤال الفرعي الثالث",

    content: `
      <h3>العنوان الرئيسي</h3>

      <p>
        اكتبي محتوى الطالب الثالث هنا.
      </p>
    `
  }

];


let currentScreen = "home";

let currentStudent = 0;

let historyStack = [];


const $ = id => document.getElementById(id);


/* عرض الصفحات */

function showScreen(id, addHistory = true) {

  if (addHistory && currentScreen !== id) {
    historyStack.push(currentScreen);
  }

  document.querySelectorAll(".screen").forEach(screen => {
    screen.classList.remove("active");
  });

  $(id).classList.add("active");

  currentScreen = id;

  updateProgress();

  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });

}


/* مؤشر الصفحات */

function updateProgress() {

  const pages = {
    home: 1,
    students: 2,
    content: 3,
    sources: 4
  };

  $("progress").textContent =
    `الصفحة ${pages[currentScreen]} من 4`;

}


/* إنشاء بطاقات الطلاب */

function renderStudents() {

  $("studentList").innerHTML = students.map((student,index) => `

    <div>

      <button class="student-card"
        onclick="openStudent(${index})">

        <svg class="student-icon"
          viewBox="0 0 64 64">

          <path fill="currentColor"
            d="M32 7 3 20l29 13 23-10v16h5V20L32 7Zm-19 23v13c0 8 9 14 19 14s19-6 19-14V30L32 40 13 30Z"/>

        </svg>

        <strong>${student.name}</strong>

        <small>
          الطالب ${["الأول","الثاني","الثالث"][index]}
        </small>

      </button>

    </div>

  `).join("");

}


/* فتح محتوى الطالب */

function openStudent(index) {

  currentStudent = index;

  const student = students[index];

  $("contentStudentName").textContent =
    student.name;

  $("contentTitle").textContent =
    student.question;

  $("contentBody").innerHTML =
    student.content;

  showScreen("content");

}


/* زر الرجوع */

function goBack() {

  if (historyStack.length > 0) {

    const previous = historyStack.pop();

    showScreen(previous,false);

  } else {

    showScreen("home",false);

  }

}


/* زر الانتقال التالي */

function goNext() {

  if (currentScreen === "content") {

    if (currentStudent === students.length - 1) {

      showScreen("sources");

    } else {

      showScreen("students");

    }

  } else if (currentScreen === "home") {

    showScreen("students");

  } else if (currentScreen === "students") {

    showScreen("sources");

  } else if (currentScreen === "sources") {

    showScreen("home");

  }

}


/* تشغيل الموقع */

renderStudents();

updateProgress();

</script>

</body>
</html>
