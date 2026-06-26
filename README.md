Love-Surprise/ │── index.html │── style.css │── script.js │── assets/ ├── moon.jpg ├── butterfly1.png ├── butterfly2.png ├── butterfly3.pngbody{ margin:0; font-family:Arial; background:url("assets/moon.jpg"); background-size:cover; overflow:hidden; text-align:center; color:white; } .page{ display:none; height:100vh; justify-content:center; align-items:center; flex-direction:column; } .active{ display:flex; } button{ padding:15px 35px; border:none; border-radius:40px; font-size:20px; background:#ff4d6d; color:white; cursor:pointer; } .butterflies{ display:flex; gap:40px; margin-top:40px; } .butterflies img{ width:120px; cursor:pointer; animation:fly 4s infinite alternate; } @keyframes fly{ from{ transform:translateY(0px); } to{ transform:translateY(-25px); } } .hearts::before{ content:"❤️ ❤️ ❤️ ❤️ ❤️ ❤️ ❤️"; position:absolute; width:100%; font-size:30px; animation:fall 12s linear infinite; } @keyframes fall{ 0%{ top:-20%; } 100%{ top:120%; } }function nextPage(){ document.getElementById("page1").classList.remove("active"); document.getElementById("page2").classList.add("active"); } function pickButterfly(){ alert("🦋 Great Choice!\n\nYou picked the butterfly beautifully ❤️"); } A Little Surprise ❤️ 

A Little Surprise For You ❤️

Shimi ✝️

Open Surprise 

Choose Your Butterfly 🦋

Pick the one your heart likes...

￼ ￼ ￼ 

🦋

You chose your butterfly beautifully ❤️

Every beautiful butterfly reminds me of you.
Your smile makes my world brighter.

Today, I have a little gift for you... 💖 

Continue ❤️ 

💍

A Small Gift For You

Please hold out your hand... ✋❤️ 

💎💍 

Next ❤️ 

#ringBox{ font-size:90px; margin:30px; opacity:0; transform:scale(0); transition:1s; } .showRing{ opacity:1!important; transform:scale(1)!important; animation:ringGlow 1.5s infinite; } @keyframes ringGlow{ 0%{ transform:scale(1); } 50%{ transform:scale(1.12); } 100%{ transform:scale(1); } } #ringText{ font-size:24px; margin-top:20px; }function pickButterfly(){ document.getElementById("page2") .classList.remove("active"); document.getElementById("page3") .classList.add("active"); } function showRing(){ document.getElementById("page3") .classList.remove("active"); document.getElementById("page4") .classList.add("active"); setTimeout(function(){ document.getElementById("ringBox") .classList.add("showRing"); },1500); setTimeout(function(){ document.getElementById("ringText") .innerHTML="💖 This diamond ring is a symbol of my love for you. 💖"; },3000); setTimeout(function(){ document.getElementById("nextBtn") .style.display="inline-block"; },4500); } function nextCertificate(){ alert("Part 3 → Certificate Page ❤️"); } 
