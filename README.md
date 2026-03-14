# Mapnavigation
This code has seperate html, css, and js..a basic frontend page which has the given constraint..random popup

<!DOCTYPE html>
<html>
<head>

<title>Apocalypse Navigation</title>

<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css"/>

<link href="https://fonts.googleapis.com/css2?family=Special+Elite&display=swap" rel="stylesheet">

<style>

body{
margin:0;
font-family:'Special Elite',monospace;
background:#0b0b0b;
color:#ddd;

/* CHANGE THIS IMAGE */
background-image:url("PASTE_IMAGE_URL_HERE");
background-size:cover;
background-position:center;
}

/* glitch overlay */

body::after{
content:"";
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:repeating-linear-gradient(
45deg,
transparent,
transparent 15px,
rgba(255,0,0,0.05) 15px,
rgba(255,0,0,0.05) 30px
);
pointer-events:none;
}

.icons{
display:flex;
justify-content:center;
gap:40px;
margin:20px;
}

.icon{
font-size:34px;
text-align:center;
color:#ff6a00;
cursor:pointer;
border:2px dashed #ff6a00;
padding:10px;
transform:rotate(-5deg);
}

.icon:hover{
background:#300000;
}

.icon p{
margin:0;
font-size:12px;
}

#map{
height:60vh;
width:90%;
margin:auto;
border:3px solid #444;
}

.popup{
position:fixed;
top:30%;
left:50%;
transform:translate(-50%,-50%);
background:#111;
border:3px solid red;
padding:20px;
display:none;
color:#ff4444;
box-shadow:0 0 20px red;
z-index:1000;
}

button{
background:#222;
color:#ff6a00;
border:2px solid #ff6a00;
padding:10px;
cursor:pointer;
}

#rhythmGuide{
text-align:center;
margin-top:10px;
color:#aaa;
}

</style>

</head>

<body>

<div class="icons">

<div class="icon" data-action="deploy">
🧭
<p>DEPLOY</p>
</div>

<div class="icon" data-action="broadcast">
📡
<p>BROADCAST</p>
</div>

<div class="icon" data-action="archive">
💾
<p>ARCHIVE</p>
</div>

<div class="icon" data-action="supply">
⚙
<p>SUPPLY</p>
</div>

</div>

<div id="map"></div>

<div id="rhythmGuide">
Tap pattern to stabilize GPS: TAP TAP PAUSE TAP
</div>

<div id="popup" class="popup">

<p id="popupText"></p>

<button onclick="closePopup()">DISMISS ALERT</button>

</div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>

<script>

let map = L.map('map').setView([13.0827,80.2707],12);

L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{
maxZoom:19
}).addTo(map);

let routeLine;

let popups=[
"⚠ RADIATION SURGE DETECTED",
"⚠ FOOD SUPPLY FAILURE",
"⚠ SIGNAL JAMMED BY FACTION",
"⚠ SATELLITE NETWORK COLLAPSE",
"⚠ OXYGEN FILTER DAMAGE",
"⚠ DRONE SCAN ACTIVE"
];

function randomWarnings(){

return popups[Math.floor(Math.random()*popups.length)];

}

function randomPopup(callback){

let popupCount=Math.floor(Math.random()*3)+1;

let i=0;

function next(){

if(i>=popupCount){

if(callback)callback();
return;

}

document.getElementById("popupText").innerText=randomWarnings();

document.getElementById("popup").style.display="block";

window.popupNext=function(){

document.getElementById("popup").style.display="none";

i++;

next();

}

}

next();

}

function closePopup(){

if(window.popupNext)popupNext();

}

document.querySelectorAll(".icon").forEach(icon=>{

icon.onclick=()=>{

randomPopup(()=>{

if(icon.dataset.action==="deploy"){

askDestination();

}

});

};

});

function askDestination(){

let from=prompt("ENTER ORIGIN SECTOR");

let to=prompt("ENTER DESTINATION SECTOR");

if(!from||!to)return;

generateFakeRoute();

}

function fakeLocation(lat,lng){

return [

lat+(Math.random()*1),
lng+(Math.random()*1)

];

}

function generateFakeRoute(){

let start=[13.0827,80.2707];

let fake=fakeLocation(start[0],start[1]);

let end=[13.0674,80.2376];

let longRoute=[

fake,
[13.7,80.6],
[13.3,81],
[12.8,80.9],
[13.2,80.5],
end

];

if(routeLine)map.removeLayer(routeLine);

routeLine=L.polyline(longRoute,{color:"red"}).addTo(map);

map.fitBounds(routeLine.getBounds());

}

let taps=[];
let stage=0;

document.addEventListener("click",()=>{

let now=Date.now();

taps.push(now);

if(taps.length>=4){

let a=taps[1]-taps[0];
let b=taps[2]-taps[1];
let c=taps[3]-taps[2];

if(a<400 && b>600 && c<400){

if(stage===0){

halfRoute();
stage=1;

alert("GPS PARTIALLY STABILIZED");

}

else{

optimalRoute();

alert("FULL NAVIGATION RESTORED");

}

}

taps=[];

}

});

function halfRoute(){

let route=[

[13.0827,80.2707],
[13.075,80.26]

];

map.removeLayer(routeLine);

routeLine=L.polyline(route,{color:"orange"}).addTo(map);

}

function optimalRoute(){

let route=[

[13.0827,80.2707],
[13.07,80.25],
[13.0674,80.2376]

];

map.removeLayer(routeLine);

routeLine=L.polyline(route,{color:"lime"}).addTo(map);

}

</script>

</body>
</html>


css...
  
body{
margin:0;
background:#0d0d0d;
color:#eee;
font-family:'Special Elite',monospace;
}

h1{
text-align:center;
color:#ff4500;
letter-spacing:3px;
}

.overlay{
padding:10px;
}

.icons{
display:flex;
justify-content:center;
gap:40px;
margin:20px;
}

.icon{
cursor:pointer;
text-align:center;
color:#ff4500;
font-size:32px;
border:2px dashed #ff4500;
padding:10px;
transform:rotate(-5deg);
}

.icon:hover{
background:#330000;
}

#map{
height:450px;
width:90%;
margin:auto;
border:3px solid #444;
}

.popup{
position:fixed;
top:30%;
left:50%;
transform:translate(-50%,-50%);
background:#111;
border:3px solid red;
padding:20px;
display:none;
color:#ff4444;
box-shadow:0 0 20px red;
}

button{
background:#222;
color:#ff4500;
border:2px solid #ff4500;
padding:10px;
cursor:pointer;
}

#rhythmGuide{
text-align:center;
margin-top:20px;
color:#aaa;
}


js...


let map = L.map('map').setView([13.0827,80.2707],12);

L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{
maxZoom:19
}).addTo(map);

let routeLine;

let popups=[
"⚠ RADIATION SURGE DETECTED",
"⚠ FOOD SUPPLY FAILURE",
"⚠ SIGNAL JAMMED BY UNKNOWN FACTION",
"⚠ OXYGEN LEVELS CRITICAL",
"⚠ SATELLITE NETWORK COLLAPSED"
];

function randomPopup(callback){

let msg=popups[Math.floor(Math.random()*popups.length)];

document.getElementById("popupText").innerText=msg;

document.getElementById("popup").style.display="block";

document.getElementById("closePopup").onclick=function(){

document.getElementById("popup").style.display="none";

if(callback)callback();

};

}

document.querySelectorAll(".icon").forEach(icon=>{

icon.onclick=()=>{

randomPopup(()=>{

if(icon.dataset.action==="navigate"){

askDestination();

}

});

};

});

function askDestination(){

let from=prompt("ENTER ORIGIN SECTOR");

let to=prompt("ENTER DESTINATION SECTOR");

if(!from || !to)return;

generateFakeRoute();

}

function generateFakeRoute(){

let start=[13.0827,80.2707];

let fakeCurrent=[14.0827,80.2707]; // about 100km away

let end=[13.0674,80.2376];

let longRoute=[
fakeCurrent,
[13.8,80.5],
[13.3,81],
[12.7,80.8],
[13.2,80.2],
end
];

if(routeLine) map.removeLayer(routeLine);

routeLine=L.polyline(longRoute,{color:"red"}).addTo(map);

map.fitBounds(routeLine.getBounds());

}

let taps=[];
let stage=0;

document.addEventListener("click",()=>{

let now=Date.now();

taps.push(now);

if(taps.length>=4){

let rhythm1=taps[1]-taps[0];

let rhythm2=taps[2]-taps[1];

let rhythm3=taps[3]-taps[2];

if(rhythm1<500 && rhythm2>600 && rhythm3<500){

if(stage===0){

halfRoute();

stage=1;

alert("GPS PARTIALLY STABILIZED");

}

else{

optimalRoute();

alert("FULL NAVIGATION RESTORED");

}

}

taps=[];

}

});

function halfRoute(){

let route=[
[13.0827,80.2707],
[13.075,80.26]
];

map.removeLayer(routeLine);

routeLine=L.polyline(route,{color:"orange"}).addTo(map);

}

function optimalRoute(){

let route=[
[13.0827,80.2707],
[13.07,80.25],
[13.0674,80.2376]
];

map.removeLayer(routeLine);

routeLine=L.polyline(route,{color:"lime"}).addTo(map);

}


