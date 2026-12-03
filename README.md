# sorry-Parinitha-

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sorry My Baby ❤️</title>
<style>
* {box-sizing:border-box}
body {
 margin:0;
 min-height:100vh;
 font-family:Georgia,serif;
 text-align:center;
 color:white;
 background:linear-gradient(135deg,#ff416c,#ff4b8b,#8e44ad,#4776e6);
 background-size:400% 400%;
 animation:bg 10s infinite;
 overflow-x:hidden;
}
@keyframes bg {
 0%{background-position:0% 50%}
 50%{background-position:100% 50%}
 100%{background-position:0% 50%}
}
.container {padding:55px 20px;max-width:650px;margin:auto}
h1 {font-size:36px;text-shadow:2px 3px 8px #700}
.card {
 background:#ffffff25;
 border:1px solid #ffffff70;
 backdrop-filter:blur(12px);
 border-radius:25px;
 padding:25px 20px;
 box-shadow:0 10px 35px #0003;
}
p {font-size:19px;line-height:1.7}
.heart {font-size:65px;animation:beat 1s infinite}
@keyframes beat {
 50%{transform:scale(1.25)}
}
button {
 background:#ff1744;color:white;border:0;
 padding:16px 25px;border-radius:30px;
 font-size:18px;font-weight:bold;
 margin:12px;cursor:pointer;
 box-shadow:0 5px 15px #0004;
}
button:hover {transform:scale(1.07)}
#surprise {display:none;font-size:22px;color:#fff4a8}
.floating {
 position:fixed;bottom:-30px;
 animation:float 7s linear infinite;
 pointer-events:none;
}
@keyframes float {
 to {transform:translateY(-110vh) rotate(360deg);opacity:0}
}
</style>
</head>
<body>
<div class="container">
 <div class="heart">❤️</div>
 <h1>I'm Sorry, My Baby!</h1>
 <h2>My Dearest Parinitha 🥺💕</h2>

 <div class="card">
  <p>
   My love, I know I may have hurt you, and
   I'm truly sorry from the bottom of my heart.
  </p>
  <p>
   I never wanted to make you sad.
   You mean more to me than words could ever explain.
   Your smile, your happiness and your love
   mean everything to me. ❤️
  </p>
  <p>
   I know saying sorry cannot undo what happened,
   but I promise to learn from my mistakes,
   understand your feelings and do better.
  </p>
  <p>
   Please don't let this moment take away
   the beautiful memories we've created together.
   I miss your smile, my baby. 🥹
  </p>
  <div class="heart">💗</div>
  <h2>Will you forgive me, Parinitha?</h2>

  <button onclick="forgive()">YES, MY BABY ❤️</button>
  <button onclick="love()">I NEED A HUG 🥺</button>

  <div id="surprise">
   <h2>THANK YOU, MY LOVE! 😭❤️</h2>
   <p>I love you so much, Parinitha!</p>
   <p>Forever you and me. 💍💕</p>
   <p>One more tight hug! 🤗</p>
  </div>
 </div>
 <h2>Forever Yours ❤️</h2>
 <p>Made with all my heart, just for you.</p>
</div>

<script>
function forgive() {
 document.getElementById("surprise").style.display="block";
 for(let i=0;i<35;i++) heart();
}
function love() {
 alert("Sending you the biggest hug ever, my baby! 🤗❤️ I am truly sorry!");
}
function heart() {
 let h=document.createElement("div");
 h.className="floating";
 h.innerHTML=["❤️","💕","💖","🌹","💗"][Math.floor(Math.random()*5)];
 h.style.left=Math.random()*100+"vw";
 h.style.fontSize=(20+Math.random()*25)+"px";
 document.body.appendChild(h);
 setTimeout(()=>h.remove(),7000);
}
setInterval(heart,500);
</script>
</body>
</html>
