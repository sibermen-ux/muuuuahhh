<html lang="tr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Feyza İçin</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Quicksand:wght@400;600&display=swap" rel="stylesheet">

<style>
:root{
  --bg:#0a0a12;
  --accent:#ff5f85;
}

*{margin:0;padding:0;box-sizing:border-box;}

body{
  font-family:'Quicksand',sans-serif;
  background:var(--bg);
  color:#fff;
  min-height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
  overflow:hidden;
}

/* Yıldızlar */
.stars{
  position:fixed;
  width:100%;
  height:100%;
  background:transparent;
  z-index:0;
}

.star{
  position:absolute;
  width:2px;
  height:2px;
  background:white;
  opacity:0.8;
  animation:twinkle 2s infinite alternate;
}

@keyframes twinkle{
  from{opacity:0.2;}
  to{opacity:1;}
}

/* Kart */
.container{
  position:relative;
  z-index:2;
  max-width:700px;
  background:rgba(255,255,255,0.05);
  padding:30px;
  border-radius:20px;
  backdrop-filter:blur(10px);
  box-shadow:0 0 40px rgba(255,95,133,0.2);
  text-align:center;
}

h1{
  font-family:'Playfair Display',serif;
  color:var(--accent);
  margin-bottom:25px;
}

/* Şiir */
.gazel span{
  display:block;
  opacity:0;
  transform:translateY(20px);
  animation:fadeUp 1s forwards;
  margin-bottom:8px;
  transition:0.3s;
}

.gazel span:hover{
  color:var(--accent);
  transform:scale(1.05);
}

@keyframes fadeUp{
  to{
    opacity:1;
    transform:translateY(0);
  }
}

/* Gecikmeler */
.gazel span:nth-child(1){animation-delay:0.3s;}
.gazel span:nth-child(2){animation-delay:0.6s;}
.gazel span:nth-child(3){animation-delay:1s;}
.gazel span:nth-child(4){animation-delay:1.3s;}
.gazel span:nth-child(5){animation-delay:1.8s;}
.gazel span:nth-child(6){animation-delay:2.1s;}
.gazel span:nth-child(7){animation-delay:2.6s;}
.gazel span:nth-child(8){animation-delay:3s;}
.gazel span:nth-child(9){animation-delay:3.5s;}
.gazel span:nth-child(10){animation-delay:3.8s;}

</style>
</head>

<body>

<div class="stars" id="stars"></div>

<div class="container">
  <h1>Senin İçin</h1>

  <div class="gazel">
    <span>Gönül bir gizli deryadır, akar durur duman olmaz</span>
    <span>Seven can bir yanardağdır, söner sanma zaman olmaz</span>
    <span> </span>
    <span>Bütün dünya yalan olsa, senin sevdan gerçektir hep</span>
    <span>Bu yolda baş koyan aşık, gider geri yaman olmaz</span>
    <span> </span>
    <span>Güneş doğsa, ay batsa da içimde sönmeyen nursun</span>
    <span>Gözüm senden başkasını, görür amma inan olmaz</span>
    <span> </span>
    <span>Ne mülk ister bu divane, ne tacın zerresini bekler</span>
    <span>Gönül bir tek seni özler, sensiz dertte aman olmaz</span>
    <span> </span>
    <span>Sözüm bitti, sustu dilim; gönül artık seninle bir</span>
    <span>Bu aşkın sonu sonsuzluk, ölen candır, iman olmaz</span>
  </div>
</div>

<script>
// yıldız üretme
const starsContainer = document.getElementById("stars");

for(let i=0;i<80;i++){
  const star = document.createElement("div");
  star.className="star";
  star.style.top=Math.random()*100+"%";
  star.style.left=Math.random()*100+"%";
  star.style.animationDuration=(1+Math.random()*2)+"s";
  starsContainer.appendChild(star);
}
</script>

</body>
</html>
