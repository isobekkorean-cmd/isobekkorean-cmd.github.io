<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<title>TOPIK CITY Xorazm - Ultimate Dashboard</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
body{margin:0;font-family:'Roboto',sans-serif;background:#f0fdf4;transition:0.3s}
header{background:#16a34a;color:white;padding:25px;text-align:center;box-shadow:0 4px 6px rgba(0,0,0,.1)}
.box{max-width:1400px;margin:auto;padding:20px}
.card{background:white;border-radius:12px;padding:20px;box-shadow:0 6px 18px rgba(0,0,0,.1);margin-bottom:20px;transition:0.3s}
.card:hover{box-shadow:0 8px 25px rgba(0,0,0,.2);transform:translateY(-3px)}
button{background:#22c55e;color:white;border:none;padding:10px 18px;border-radius:8px;font-weight:bold;cursor:pointer;margin:5px;transition:0.3s}
button:hover{background:#16a34a}
input, select{padding:10px;margin:5px;border:1px solid #ccc;border-radius:8px;transition:0.3s}
table{width:100%;border-collapse:collapse;margin-top:15px;table-layout:fixed}
th,td{border:1px solid #ddd;padding:10px;text-align:center;word-wrap:break-word;transition:0.2s}
th{background:#dcfce7}
.status{cursor:pointer;transition:0.2s}
.status:hover{background:#bbf7d0;border-radius:6px}
.highlight{animation:highlightAnim 0.5s ease;}
@keyframes highlightAnim{0%{background:#fef3c7}50%{background:#fde68a}100%{background:#fef3c7}}
.hidden{display:none}
h3{margin-top:0}
</style>
</head>
<body>

<header>
<h1>TOPIK CITY Xorazm</h1>
<p>koreys tilini topik city bilan birga o'rganing</p>
</header>

<div class="box">

<!-- LOGIN -->
<div id="loginCard" class="card">
<h2>Kirish</h2>
<button onclick="login()">Kirish</button>
</div>

<!-- USTOZ TANLOVI -->
<div id="teacherSelect" class="card hidden">
<h2>bo'limlar</h2>
<button onclick="setTeacher('admin@test.com')">Admin</button>
<button onclick="setTeacher('mohigul@test.com')">Mohigul</button>
</div>

<!-- GROUP TANLOVI -->
<div id="groupSelect" class="card hidden">
<h3 id="teacherName"></h3>
<div id="groupButtons"></div>
<button onclick="backToTeacher()">⬅ Orqaga</button>
</div>

<!-- CONTENT (Davomat / To‘lov / Dars Rejasi) -->
<div id="groupContent"></div>

</div>

<script>
// -------------------- DATA --------------------
let currentTeacher=null;
let currentGroup=null;
const colors=["#22c55e","#15803d","#4ade80","#86efac","#a7f3d0","#bbf7d0","#dcfce7"];
const today = new Date().toLocaleDateString('uz-UZ'); // Bugungi sana

const groups={
1:{name:"Group 1",students:[],reja:[]},
2:{name:"Group 2",students:[],reja:[]},
3:{name:"Group 3",students:[],reja:[]}
};

const demoNames=[
{ism:"Ali",fam:"Karimov"},
{ism:"Dilnoza",fam:"Saidova"},
{ism:"Javohir",fam:"Islomov"},
{ism:"Azamat",fam:"Nurmatov"},
{ism:"Aziza",fam:"Rustamova"},
{ism:"Nilufar",fam:"Bekova"},
{ism:"Sardor",fam:"Xolmatov"},
{ism:"Malika",fam:"Toshpulatova"},
{ism:"Bekzod",fam:"Abdullayev"},
{ism:"Gulnoza",fam:"Rahmatova"},
{ism:"Odil",fam:"Qodirov"},
{ism:"Shahlo",fam:"Ermatova"}
];

// Init students
for(let g=1; g<=3; g++){
  groups[g].students=[];
  demoNames.forEach(s=>groups[g].students.push({ism:s.ism,fam:s.fam,kel:false,pay:0}));
}

// Mohigul uchun dars rejasi
for(let g=1; g<=3; g++){
  groups[g].reja=[
    {kun:1,dars:"Fun Fun 2",otildi:false},
    {kun:3,dars:"Topik Master + Yonsei Korean Reading",otildi:false},
    {kun:5,dars:"Fun Fun 2 takrorlash",otildi:false}
  ];
}

// -------------------- FUNCTIONS --------------------
function login(){
  document.getElementById("loginCard").classList.add("hidden");
  document.getElementById("teacherSelect").classList.remove("hidden");
}

function setTeacher(email){
  currentTeacher=email;
  document.getElementById("teacherSelect").classList.add("hidden");
  document.getElementById("teacherName").innerText = email==="admin@test.com"?"Admin bo‘limi":"Mohigul bo‘limi";
  renderGroupButtons();
  document.getElementById("groupSelect").classList.remove("hidden");
  document.getElementById("groupContent").innerHTML="";
}

function backToTeacher(){
  document.getElementById("groupSelect").classList.add("hidden");
  document.getElementById("teacherSelect").classList.remove("hidden");
  document.getElementById("groupContent").innerHTML="";
}

function renderGroupButtons(){
  const div=document.getElementById("groupButtons");
  div.innerHTML="";
  [1,2,3].forEach(g=>{
    const btn=document.createElement("button");
    btn.innerText=groups[g].name;
    btn.onclick=()=>openGroup(g);
    div.appendChild(btn);
  });
}

function openGroup(g){
  currentGroup=g;
  renderGroupContent();
}

function renderGroupContent(){
  const div=document.getElementById("groupContent");
  div.innerHTML="";
  const group=groups[currentGroup];
  const card=document.createElement("div");
  card.className="card";
  card.style.borderLeft="6px solid "+colors[currentGroup-1];

  let html=`<h3>${group.name} - ${currentTeacher==="admin@test.com"?"Davomat & To‘lov":"Dars Rejasi"}</h3>`;
  
  if(currentTeacher==="admin@test.com"){
    // Davomat
    html+="<h4>Davomat (1 haftalik)</h4><table><thead><tr><th>Sana</th><th>Ism</th><th>Familiya</th><th>Keldi/Kelmadi</th></tr></thead><tbody>";
    group.students.forEach((s,index)=>{
      html+=`<tr>
      <td data-label="Sana">${today}</td>
      <td data-label="Ism">${s.ism}</td>
      <td data-label="Familiya">${s.fam}</td>
      <td class="status" onclick="toggleDavomat(${currentGroup},${index},this)">${s.kel?'✅':'❌'}</td>
      </tr>`;
    });
    html+="</tbody></table>";
    // To‘lov
    html+="<h4>To‘lov</h4><table><thead><tr><th>Sana</th><th>Ism</th><th>Familiya</th><th>To‘lov qildi/qilmadi</th></tr></thead><tbody>";
    group.students.forEach((s,index)=>{
      html+=`<tr>
      <td data-label="Sana">${today}</td>
      <td data-label="Ism">${s.ism}</td>
      <td data-label="Familiya">${s.fam}</td>
      <td contenteditable oninput="updatePay(${currentGroup},${index},this.innerText,this)">${s.pay}</td>
      </tr>`;
    });
    html+="</tbody></table>";
  }

  if(currentTeacher==="mohigul@test.com"){
    // Dars rejasi
    html+="<h4>Dars Rejasi (1-3-5 kun)</h4><table><thead><tr><th>Kun</th><th>Dars</th><th>O‘tilgan/O‘tilmagan</th></tr></thead><tbody>";
    group.reja.forEach((d,index)=>{
      html+=`<tr>
      <td data-label="Kun">${d.kun}</td>
      <td data-label="Dars">${d.dars}</td>
      <td class="status" onclick="toggleDars(${currentGroup},${index},this)">${d.otildi?'✅':'❌'}</td>
      </tr>`;
    });
    html+="</tbody></table>";
  }

  card.innerHTML=html + '<button onclick="backToGroups()">⬅ Orqaga</button>';
  div.appendChild(card);
}

function backToGroups(){
  document.getElementById("groupContent").innerHTML="";
}

function toggleDavomat(group,index,td){
  groups[group].students[index].kel=!groups[group].students[index].kel;
  td.innerText=groups[group].students[index].kel?'✅':'❌';
  td.classList.add("highlight");
  setTimeout(()=>td.classList.remove("highlight"),500);
}

function updatePay(group,index,val,el){
  groups[group].students[index].pay=val;
  el.classList.add("highlight");
  setTimeout(()=>el.classList.remove("highlight"),500);
}

function toggleDars(group,index,td){
  groups[group].reja[index].otildi=!groups[group].reja[index].otildi;
  td.innerText=groups[group].reja[index].otildi?'✅':'❌';
  td.classList.add("highlight");
  setTimeout(()=>td.classList.remove("highlight"),500);
}
</script>

</body>
</html>
