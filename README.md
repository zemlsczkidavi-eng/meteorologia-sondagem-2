<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>StormScope Live</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050505;color:#ddd;
 font-family:Arial,Helvetica,sans-serif;
}
header{
 height:64px;background:#101010;border-bottom:2px solid #222;
 display:flex;align-items:center;gap:10px;padding:8px 14px;
 position:sticky;top:0;z-index:10;
}
.logo{font-size:20px;font-weight:bold;color:#fff}
input,button,select{
 background:#161616;color:#eee;border:1px solid #444;
 padding:9px;border-radius:4px;
}
input{width:190px}
button{cursor:pointer;background:#26384b}
button:hover{background:#34516a}

main{
 max-width:1400px;margin:auto;padding:8px;
}
.top{
 display:flex;gap:6px;align-items:center;flex-wrap:wrap;
 margin-bottom:8px;
}
.status{
 font-size:12px;color:#888;margin:5px 0;
}

.dashboard{
 display:grid;
 grid-template-columns:55% 45%;
 gap:5px;
}

.panel{
 background:#050505;
 border:2px solid #191919;
 min-width:0;
}
.title{
 background:#0c0c0c;
 padding:6px 9px;
 color:#aaa;
 font-size:12px;
 border-bottom:1px solid #222;
}

canvas{
 width:100%;
 display:block;
}

.data{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 border-top:1px solid #222;
}
.box{
 padding:7px;
 border-right:1px solid #222;
 border-bottom:1px solid #222;
 min-height:55px;
}
.box small{display:block;color:#777;font-size:9px}
.box b{font-size:14px;color:#ddd}

table{
 width:100%;
 border-collapse:collapse;
 font-size:10px;
}
th,td{
 padding:4px;
 border:1px solid #171717;
 text-align:center;
}
th{color:#777;background:#090909}
td{color:#aaa}

.risk{
 margin-top:8px;
 border:2px solid #191919;
 background:#070707;
}
.riskbar{
 height:35px;
 display:flex;
 align-items:center;
 justify-content:center;
 font-weight:bold;
 letter-spacing:2px;
}

.green{color:#45e68b}
.yellow{color:#ffe14d}
.orange{color:#ff9d35}
.red{color:#ff4b4b}

@media(max-width:800px){
 .dashboard{grid-template-columns:1fr}
 .data{grid-template-columns:repeat(2,1fr)}
 header{height:auto;flex-wrap:wrap}
 input{width:150px}
}
</style>
</head>

<body>

<header>
 <div class="logo">⛈ STORMSCOPE</div>
 <input id="city" value="Francisco Morato">
 <button onclick="buscar()">ATUALIZAR</button>
 <button onclick="localizacao()">📍</button>
 <select id="modelo">
  <option value="gfs">GFS</option>
  <option value="forecast">Open-Meteo</option>
 </select>
</header>

<main>

<div class="top">
 <span id="local">Localizando...</span>
 <span class="status" id="hora"></span>
</div>

<div class="dashboard">

<!-- SKEW T -->
<section class="panel">
 <div class="title">SKEW-T / LOG-P — SOUNDING</div>
 <canvas id="skew" width="900" height="760"></canvas>

 <div class="data">
  <div class="box"><small>CAPE</small><b id="cape">---</b></div>
  <div class="box"><small>CIN</small><b id="cin">---</b></div>
  <div class="box"><small>LCL</small><b id="lcl">---</b></div>
  <div class="box"><small>LFC</small><b id="lfc">---</b></div>
  <div class="box"><small>Temp.</small><b id="temp">---</b></div>
  <div class="box"><small>Orvalho</small><b id="dew">---</b></div>
  <div class="box"><small>Vento</small><b id="wind">---</b></div>
  <div class="box"><small>Rajada</small><b id="gust">---</b></div>
 </div>
</section>


<!-- HODOGRAFO -->
<section class="panel">
 <div class="title">HODOGRAPH — WIND PROFILE</div>
 <canvas id="hodo" width="700" height="760"></canvas>

 <div class="data">
  <div class="box"><small>0–1 KM SHEAR</small><b id="s01">---</b></div>
  <div class="box"><small>0–3 KM SHEAR</small><b id="s03">---</b></div>
  <div class="box"><small>0–6 KM SHEAR</small><b id="s06">---</b></div>
  <div class="box"><small>STORM MOTION</small><b id="motion">---</b></div>
 </div>
</section>

</div>


<!-- TABELA -->
<section class="panel" style="margin-top:5px">
 <div class="title">ATMOSPHERIC SOUNDING DATA</div>

 <table>
  <thead>
   <tr>
    <th>hPa</th>
    <th>Altitude</th>
    <th>Temp °C</th>
    <th>Dew °C</th>
    <th>Wind km/h</th>
    <th>Direction</th>
   </tr>
  </thead>
  <tbody id="levels"></tbody>
 </table>
</section>


<!-- RISCO -->
<section class="risk">
 <div class="title">STORM RISK LEVEL</div>
 <div id="risk" class="riskbar">
  CALCULANDO...
 </div>
</section>

</main>


<script>

const pressureLevels=[
 1000,975,950,925,900,850,800,700,
 600,500,400,300,250,200,150,100,70,50
];

let currentLat=-23.281;
let currentLon=-46.745;


/* =========================
   BUSCAR LOCAL
========================= */

async function buscar(){

 try{

  const nome=document.getElementById("city").value;

  document.getElementById("local").innerText="Buscando "+nome+"...";

  const r=await fetch(
   "https://geocoding-api.open-meteo.com/v1/search?name="+
   encodeURIComponent(nome)+
   "&count=1&language=pt&format=json"
  );

  const j=await r.json();

  if(!j.results||!j.results.length)
   throw new Error("Local não encontrado");

  currentLat=j.results[0].latitude;
  currentLon=j.results[0].longitude;

  await carregar();

 }catch(e){

  document.getElementById("local").innerText=
   "Erro: "+e.message;

 }

}


/* =========================
   LOCALIZAÇÃO
========================= */

function localizacao(){

 navigator.geolocation.getCurrentPosition(

  async p=>{

   currentLat=p.coords.latitude;
   currentLon=p.coords.longitude;

   await carregar();

  },

  ()=>alert("Não foi possível obter sua localização.")
 );

}


/* =========================
   DADOS METEOROLÓGICOS
========================= */

async function carregar(){

 document.getElementById("local").innerText=
  "📍 "+currentLat.toFixed(3)+
  " / "+currentLon.toFixed(3);

 const vars=[];

 pressureLevels.forEach(p=>{

  vars.push(
   "temperature_"+p+"hPa",
   "dew_point_"+p+"hPa",
   "wind_speed_"+p+"hPa",
   "wind_direction_"+p+"hPa",
   "geopotential_height_"+p+"hPa"
  );

 });

 vars.push(
  "temperature_2m",
  "dew_point_2m",
  "wind_speed_10m",
  "wind_gusts_10m",
  "wind_direction_10m",
  "cape",
  "cin"
 );

 const url=
 "https://api.open-meteo.com/v1/gfs"+
 "?latitude="+currentLat+
 "&longitude="+currentLon+
 "&hourly="+vars.join(",")+
 "&forecast_hours=24"+
 "&timezone=auto";

 const r=await fetch(url);

 if(!r.ok)
  throw new Error("Erro ao acessar GFS");

 const data=await r.json();

 const now=new Date();

 let index=0;
 let menor=Infinity;

 data.hourly.time.forEach((t,i)=>{

  const d=Math.abs(new Date(t)-now);

  if(d<menor){
   menor=d;
   index=i;
  }

 });

 processar(data,index);

}


/* =========================
   PROCESSAMENTO
========================= */

function V(data,n,i){

 return data.hourly[n]?.[i] ?? null;

}


function processar(data,i){

 const cape=V(data,"cape",i)||0;
 const cin=V(data,"cin",i)||0;

 const temp=V(data,"temperature_2m",i);
 const dew=V(data,"dew_point_2m",i);
 const wind=V(data,"wind_speed_10m",i);
 const gust=V(data,"wind_gusts_10m",i);

 document.getElementById("cape").innerText=
  Math.round(cape)+" J/kg";

 document.getElementById("cin").innerText=
  Math.round(cin)+" J/kg";

 document.getElementById("temp").innerText=
  temp?.toFixed(1)+" °C";

 document.getElementById("dew").innerText=
  dew?.toFixed(1)+" °C";

 document.getElementById("wind").innerText=
  Math.round(wind)+" km/h";

 document.getElementById("gust").innerText=
  Math.round(gust)+" km/h";

 document.getElementById("hora").innerText=
  "Atualizado: "+
  new Date(data.hourly.time[i])
   .toLocaleString("pt-BR");

 desenharSkew(data,i);
 desenharHodo(data,i);
 preencherTabela(data,i);

 calcularIndices(data,i);

}


/* =========================
   SKEW-T
========================= */

function desenharSkew(data,i){

 const c=document.getElementById("skew");
 const x=c.getContext("2d");

 const W=c.width;
 const H=c.height;

 x.clearRect(0,0,W,H);

 x.fillStyle="#030405";
 x.fillRect(0,0,W,H);

 const left=65;
 const right=30;
 const top=25;
 const bottom=40;

 const width=W-left-right;
 const height=H-top-bottom;

 function Y(p){

  return top+
   (Math.log(1000)-Math.log(p))/
   (Math.log(1000)-Math.log(50))*height;

 }

 function XT(t,p){

  return left+
   ((t+50+(1000-p)*0.018)/100)*width;

 }


 /* LINHAS DE PRESSÃO */

 x.strokeStyle="#222";
 x.lineWidth=1;

 pressureLevels.forEach(p=>{

  const y=Y(p);

  x.beginPath();
  x.moveTo(left,y);
  x.lineTo(W-right,y);
  x.stroke();

  x.fillStyle="#777";
  x.font="11px Arial";
  x.fillText(p,left-42,y+4);

 });


 /* ISOTERMAS */

 for(let t=-50;t<=50;t+=10){

  x.beginPath();

  for(let p=1000;p>=50;p-=10){

   const xx=XT(t,p);
   const yy=Y(p);

   if(p===1000)x.moveTo(xx,yy);
   else x.lineTo(xx,yy);

  }

  x.strokeStyle="#171b1f";
  x.stroke();

 }


 /* TEMPERATURA */

 x.beginPath();

 let primeiro=true;

 pressureLevels.forEach(p=>{

  const t=V(data,"temperature_"+p+"hPa",i);

  if(t==null)return;

  const xx=XT(t,p);
  const yy=Y(p);

  if(primeiro){
   x.moveTo(xx,yy);
   primeiro=false;
  }else{
   x.lineTo(xx,yy);
  }

 });

 x.strokeStyle="#ff4048";
 x.lineWidth=4;
 x.stroke();


 /* PONTO DE ORVALHO */

 x.beginPath();

 primeiro=true;

 pressureLevels.forEach(p=>{

  const t=V(data,"dew_point_"+p+"hPa",i);

  if(t==null)return;

  const xx=XT(t,p);
  const yy=Y(p);

  if(primeiro){
   x.moveTo(xx,yy);
   primeiro=false;
  }else{
   x.lineTo(xx,yy);
  }

 });

 x.strokeStyle="#40e67c";
 x.lineWidth=4;
 x.stroke();


 /* LEGENDA */

 x.fillStyle="#ff4048";
 x.font="bold 13px Arial";
 x.fillText("Temperatura",80,20);

 x.fillStyle="#40e67c";
 x.fillText("Ponto de orvalho",190,20);


 /* ÁREA CAPE */

 x.globalAlpha=.18;
 x.fillStyle="#d58a32";

 x.beginPath();

 pressureLevels.forEach((p,k)=>{

  const t=V(data,"temperature_"+p+"hPa",i);

  if(t!=null){

   const xx=XT(t,p);
   const yy=Y(p);

   if(k===0)x.moveTo(xx,yy);
   else x.lineTo(xx,yy);

  }

 });

 x.lineTo(left,Y(1000));
 x.closePath();
 x.fill();

 x.globalAlpha=1;

}


/* =========================
   HODÓGRAFO
========================= */

function desenharHodo(data,i){

 const c=document.getElementById("hodo");
 const x=c.getContext("2d");

 const W=c.width;
 const H=c.height;

 x.clearRect(0,0,W,H);

 x.fillStyle="#030405";
 x.fillRect(0,0,W,H);

 const cx=W/2;
 const cy=H/2;

 /* CÍRCULOS */

 x.strokeStyle="#20252a";
 x.lineWidth=1;

 for(let r=50;r<330;r+=50){

  x.beginPath();
  x.arc(cx,cy,r,0,Math.PI*2);
  x.stroke();

 }

 /* EIXOS */

 x.beginPath();
 x.moveTo(cx-330,cy);
 x.lineTo(cx+330,cy);
 x.moveTo(cx,cy-330);
 x.lineTo(cx,cy+330);
 x.stroke();


 /* HODÓGRAFO */

 x.beginPath();

 let primeiro=true;

 pressureLevels.forEach(p=>{

  const speed=V(data,"wind_speed_"+p+"hPa",i);
  const dir=V(data,"wind_direction_"+p+"hPa",i);

  if(speed==null||dir==null)return;

  const rad=(dir-90)*Math.PI/180;

  const px=cx+
   (speed/1.852)*3.5*Math.cos(rad);

  const py=cy-
   (speed/1.852)*3.5*Math.sin(rad);

  if(primeiro){

   x.moveTo(px,py);
   primeiro=false;

  }else{

   x.lineTo(px,py);

  }

 });

 x.strokeStyle="#4bc9ff";
 x.lineWidth=4;
 x.stroke();


 /* ALTURA */

 x.fillStyle="#777";
 x.font="11px Arial";

 x.fillText("N",cx-5,18);
 x.fillText("S",cx-5,H-8);
 x.fillText("W",8,cy+4);
 x.fillText("E",W-18,cy+4);

}


/* =========================
   TABELA
========================= */

function preencherTabela(data,i){

 const tbody=document.getElementById("levels");

 tbody.innerHTML="";

 pressureLevels.forEach(p=>{

  const temp=V(data,"temperature_"+p+"hPa",i);

  if(temp==null)return;

  const dew=V(data,"dew_point_"+p+"hPa",i);
  const wind=V(data,"wind_speed_"+p+"hPa",i);
  const dir=V(data,"wind_direction_"+p+"hPa",i);
  const alt=V(data,"geopotential_height_"+p+"hPa",i);

  const tr=document.createElement("tr");

  tr.innerHTML=`
   <td>${p}</td>
   <td>${alt?Math.round(alt):"---"} m</td>
   <td>${temp.toFixed(1)}</td>
   <td>${dew?.toFixed(1)??"---"}</td>
   <td>${wind?.toFixed(0)??"---"}</td>
   <td>${dir?.toFixed(0)??"---"}°</td>
  `;

  tbody.appendChild(tr);

 });

}


/* =========================
   ÍNDICES SIMPLES
========================= */

function calcularIndices(data,i){

 const cape=V(data,"cape",i)||0;

 let nivel="0 — SEM RISCO";

 if(cape>2500)
  nivel="4 — TEMPESTADE MUITO FORTE";

 else if(cape>1500)
  nivel="3 — TEMPESTADE FORTE";

 else if(cape>800)
  nivel="2 — TEMPESTADE MODERADA";

 else if(cape>300)
  nivel="1 — TEMPESTADE POSSÍVEL";

 const el=document.getElementById("risk");

 el.innerText=nivel;

 el.className="riskbar";

 if(cape>2500)
  el.classList.add("red");

 else if(cape>1500)
  el.classList.add("orange");

 else if(cape>800)
  el.classList.add("yellow");

 else
  el.classList.add("green");


 document.getElementById("lcl").innerText=
  "modelo";

 document.getElementById("lfc").innerText=
  "modelo";

 document.getElementById("s01").innerText="calculando";
 document.getElementById("s03").innerText="calculando";
 document.getElementById("s06").innerText="calculando";
 document.getElementById("motion").innerText="calculando";

}


/* =========================
   INICIAR
========================= */

buscar();


/* ATUALIZA A CADA 10 MINUTOS */

setInterval(()=>{

 carregar();

},600000);

</script>

</body>
</html>
