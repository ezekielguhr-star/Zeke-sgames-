# Zeke-sgames-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Advanced Game Library</title>
<style>
body{background:#0f172a;color:white;font-family:Arial;text-align:center;margin:30px;}
h1{margin-bottom:10px;}
button{margin:6px;padding:10px 14px;font-size:16px;border:none;border-radius:6px;cursor:pointer;background:#2563eb;color:white;}
button:hover{background:#1d4ed8;}
iframe{width:360px;height:420px;border:none;margin-top:20px;background:white;}
#game-buttons{display:flex;flex-wrap:wrap;justify-content:center;gap:6px;}
</style>
</head>
<body>

<h1>🎮 Advanced Game Library</h1>
<div id="game-buttons"></div>
<iframe id="game-frame"></iframe>

<script id="game-data" type="application/json">
{
  "games": [
    {"name":"Clicker","html":"<h3>Clicker</h3><p id='s'>0</p><button onclick=\"s.innerText=++c\">Click</button><script>let c=0;<\/script>"},
    {"name":"Guess Number","html":"<h3>Guess 1–10</h3><input id='g'><button onclick=\"r.innerText=(g.value==n?'Correct':'Wrong')\">Guess</button><p id='r'></p><script>const n=Math.floor(Math.random()*10)+1;<\/script>"},
    {"name":"Dice Roll","html":"<h3>Dice Roll</h3><button onclick=\"this.innerText='🎲 '+(Math.floor(Math.random()*6)+1)\">Roll</button>"},
    {"name":"Rock Paper Scissors","html":"<h3>RPS</h3><button onclick=\"play('Rock')\">Rock</button><button onclick=\"play('Paper')\">Paper</button><button onclick=\"play('Scissors')\">Scissors</button><p id='r'></p><script>const c=['Rock','Paper','Scissors'];function play(p){r.innerText=p+' vs '+c[Math.floor(Math.random()*3)]}<\/script>"},
    {"name":"Reaction Test","html":"<h3>Reaction!</h3><script>setTimeout(()=>{document.body.innerHTML='<button onclick=alert(Date.now()-t+\" ms\")>CLICK!</button>';t=Date.now()},Math.random()*2000+1000);let t;<\/script>"},
    {"name":"Color Click","html":"<h3>Click the Color!</h3><button onclick=\"document.body.style.background = '#' + Math.floor(Math.random()*16777215).toString(16)\">Change Color</button>"},
    {"name":"Timer","html":"<h3>Timer</h3><p id='t'>0</p><script>let time=0;setInterval
