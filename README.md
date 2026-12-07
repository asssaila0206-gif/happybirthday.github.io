<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>С днём рождения, Сереженька!</title>
<style>
  :root{
    --bg:#fdf6f0; --paper:#fff; --ink:#3a2c24; --muted:#8a7a70;
    --gold:#e6b85e; --rose:#e8a0a0; --sky:#a8c8e0; --green:#b8d8a8;
  }
  *{box-sizing:border-box; margin:0; padding:0}
  html{scroll-behavior:smooth}
  body{background:var(--bg); color:var(--ink); font-family:"Georgia","Times New Roman",serif;
    line-height:1.6; overflow-x:hidden}
  .wrap{max-width:760px; margin:0 auto; padding:32px 20px 80px; position:relative; z-index:5}

  header{text-align:center; padding:48px 0 24px}
  .badge{display:inline-block; font-size:14px; letter-spacing:3px; text-transform:uppercase;
    color:var(--gold); border:1px solid var(--gold); border-radius:999px; padding:6px 18px; margin-bottom:18px}
  h1{font-size:clamp(34px,7vw,64px); line-height:1.15; font-weight:400}
  h1 em{font-style:italic; color:var(--rose)}
  .sub{color:var(--muted); margin-top:12px; font-size:17px}

  section{background:var(--paper); border-radius:18px; padding:30px 28px; margin:26px 0;
    box-shadow:0 2px 14px rgba(58,44,36,.06); border:1px solid #f1e7df}
  .kicker{font-size:13px; letter-spacing:2px; text-transform:uppercase; color:var(--muted); margin-bottom:10px}
  h2{font-size:26px; font-weight:400; margin-bottom:12px}
  p{margin:8px 0; font-size:18px}
  .lead{font-size:20px; color:var(--muted)}

  /* ---------- Торт: порядок снизу вверх: plate (поднос) -> tier-1 (низ) -> tier-2 (верх) ---------- */
  .cake-wrap{display:flex; justify-content:center; margin:16px 0 2px; position:relative}
  .plate{position:relative; width:230px; height:15px; background:#d8c0aa; border-radius:999px;
    box-shadow:inset 0 -4px 8px rgba(0,0,0,.16), 0 6px 14px rgba(58,44,36,.22)}
  /* tier-1 и tier-2 — position:relative, чтобы absolute-дети (глазурь/свечи) привязались к tier-2.
     z-index: tier-2 поверх tier-1. Порядок в ПОТОКЕ: tier-2 ПЕРВЫМ (выше по странице = верхушка),
     tier-1 ВТОРЫМ (ниже по странице = основание). plate — фон-контейнер под обоими. */
  .tier{position:relative; margin:0 auto; border-radius:12px; overflow:hidden;
    box-shadow:0 8px 18px rgba(58,44,36,.3)}
  .tier-1{width:178px; height:62px; background:linear-gradient(170deg,#f2d3b2,#e5b68c); z-index:1}
  .tier-2{width:128px; height:52px; margin:3px auto 0; background:linear-gradient(170deg,#f6ddc4,#e9c09a);
    border-radius:9px; z-index:2}
  .glaze{position:absolute; top:-7px; left:-6px; right:-6px; height:22px; background:#fff7ea;
    border-radius:999px 999px 6px 6px; box-shadow:inset 0 -3px 8px rgba(140,100,60,.25),
    0 3px 8px rgba(0,0,0,.14); z-index:3}
  .glaze::before{content:""; position:absolute; left:8px; right:8px; bottom:3px; height:4px;
    background:rgba(255,255,255,.55); border-radius:999px; filter:blur(2px)}
  .candles{position:absolute; top:-2px; left:50%; transform:translateX(-50%);
    display:flex; gap:16px; z-index:4}
  .candle{position:relative; width:9px; height:30px; border-radius:2px 2px 1px 1px;
    box-shadow:inset -1px -2px 4px rgba(0,0,0,.15)}
  .candle:nth-child(1){background:linear-gradient(180deg,#ffe3a8,#f2c96a 70%,#e0ad4c)}
  .candle:nth-child(2){background:linear-gradient(180deg,#ffd9c0,#f2a878 70%,#e08c58)}
  .candle:nth-child(3){background:linear-gradient(180deg,#d8e8ff,#9db8e8 70%,#6a94d0)}
  .flame{position:absolute; top:-14px; left:50%; transform:translateX(-50%); width:12px; height:16px;
    border-radius:50% 50% 20% 20%; box-shadow:0 0 14px #ffb347; z-index:5}
  .flame.yellow{background:radial-gradient(circle at 40% 30%,#ffe27a,#ffb300 55%,#ff7a00)}
  .flame.pink{background:radial-gradient(circle at 40% 30%,#ffd0e0,#ff7ab0 55%,#ff3070)}
  .flame.blue{background:radial-gradient(circle at 40% 30%,#d0e8ff,#6aa8ff 55%,#2a70e8)}
  .caption{text-align:center; font-size:15px; color:var(--muted); margin-top:8px}

  .count{display:flex; justify-content:center; gap:18px; margin-top:18px; flex-wrap:wrap}
  .num{text-align:center}
  .n{font-size:40px; font-weight:600; color:var(--gold)}
  .lbl{font-size:13px; color:var(--muted); text-transform:uppercase; letter-spacing:1px}

  .music{display:block; margin:22px auto 0; background:none; border:1.5px solid var(--ink);
    color:var(--ink); font-family:inherit; font-size:16px; padding:12px 26px;
    border-radius:999px; cursor:pointer; transition:.25s; z-index:10; position:relative; text-decoration:none}
  .music:hover{background:var(--ink); color:#fff}
  .gift{display:block; margin:14px auto 0; background:none; border:1.5px solid var(--gold);
    color:var(--ink); font-family:inherit; font-size:16px; padding:12px 26px;
    border-radius:999px; cursor:pointer; transition:.25s; z-index:10; position:relative;
    background:var(--gold); color:#fff}
  .gift:hover{filter:brightness(1.08)}

  footer{text-align:center; color:var(--muted); font-size:14px; padding:36px 0 12px; position:relative; z-index:5}

  /* ---------- Конфетти ---------- */
  .confetti{position:fixed; top:-14px; left:0; width:100%; pointer-events:none; z-index:50}
  .confetti span{position:absolute; top:-24px; display:block; opacity:0; animation:fall linear infinite}
  .cf-strip{width:8px; height:14px}
  .cf-circle{width:12px; height:12px; border-radius:50%}
  .cf-tri{width:0; height:0; border-left:6px solid transparent; border-right:6px solid transparent;
    border-bottom:14px solid transparent}
  @keyframes fall{0%{transform:translateY(0) rotate(0); opacity:1}
    100%{transform:translateY(112vh) rotate(760deg); opacity:0}}

  /* ---------- Шары: яркие, без бликов ---------- */

    50%{transform:translateX(-50%) rotate(1.5deg)}}
  
    100%{transform:translateY(calc(-100vh - 210px)) translateX(30px)}}

  .muted{color:var(--muted)}

/* ---------- Торт по образцу: круглый, крем, шоколадный дрип, свечи, буквы ---------- */
.cake-sample{display:flex; justify-content:center; margin:16px 0 2px; position:relative}
.plate{position:relative; width:260px; height:18px; background:#fff; border-radius:999px;
  box-shadow:inset 0 -4px 8px rgba(0,0,0,.12), 0 8px 18px rgba(58,44,36,.25)}
.cake-body{position:relative; width:220px; height:140px; margin:0 auto; border-radius:14px;
  background:linear-gradient(180deg,#fff9f0,#f7f0e0); box-shadow:0 8px 20px rgba(58,44,36,.35);
  overflow:hidden; position:relative}
.drip{position:absolute; top:0; left:0; right:0; height:60px; background:#4a2b1a;
  border-radius:0 0 14px 14px; clip-path:polygon(0 0, 100% 0, 100% 100%, 0 100%);
  box-shadow:inset 0 -4px 10px rgba(0,0,0,.25)}
.drip::before{content:""; position:absolute; top:60px; left:10%; width:80%; height:0; border-top:10px solid #4a2b1a;
  border-left:10px solid transparent; border-right:10px solid transparent; opacity:.8}
.drip::after{content:""; position:absolute; top:60px; left:20%; width:60%; height:0; border-top:8px solid #4a2b1a;
  border-left:8px solid transparent; border-right:8px solid transparent; opacity:.7}
.drip div{position:absolute; top:60px; width:12px; height:20px; background:#4a2b1a; border-radius:2px;
  box-shadow:0 2px 4px rgba(0,0,0,.2)}
.drip div:nth-child(1){left:18%; animation:drip 3s infinite linear}
.drip div:nth-child(2){left:28%; animation:drip 3.2s infinite linear}
.drip div:nth-child(3){left:38%; animation:drip 3.4s infinite linear}
.drip div:nth-child(4){left:48%; animation:drip 3.1s infinite linear}
.drip div:nth-child(5){left:58%; animation:drip 3.3s infinite linear}
.drip div:nth-child(6){left:68%; animation:drip 3.5s infinite linear}
.drip div:nth-child(7){left:78%; animation:drip 3.2s infinite linear}
@keyframes drip{0%{transform:translateY(0); opacity:1} 100%{transform:translateY(140px); opacity:0}}

.top-decor{position:absolute; top:10px; left:0; right:0; height:60px; display:flex; justify-content:center; align-items:center; gap:10px; z-index:3}
.cream-rosettes{display:flex; gap:12px; position:relative; z-index:2}
.rosette{width:28px; height:28px; background:#fff; border-radius:50%; box-shadow:inset 0 2px 6px rgba(255,255,255,.6), 0 2px 6px rgba(0,0,0,.15);
  position:relative}
.rosette::before{content:""; position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);
  width:14px; height:14px; border-radius:50%; background:#fff; box-shadow:inset 0 1px 3px rgba(0,0,0,.2)}
.sprinkles-top{position:absolute; top:12px; left:50%; transform:translateX(-50%); width:180px; height:12px;
  display:flex; gap:2px; justify-content:center; z-index:1}
.sprinkles-top span{width:6px; height:6px; border-radius:50%; background:#ff5a5a; box-shadow:0 0 2px rgba(0,0,0,.2)}
.sprinkles-top span:nth-child(2n){background:#ff8a3d}
.sprinkles-top span:nth-child(3n){background:#ffd23f}
.sprinkles-top span:nth-child(4n){background:#4ade80}
.sprinkles-top span:nth-child(5n){background:#4fd1f0}
.sprinkles-top span:nth-child(6n){background:#a78bfa}
.sprinkles-top span:nth-child(7n){background:#ff7ac8}
.letters{position:absolute; top:-20px; left:50%; transform:translateX(-50%); display:flex; gap:6px; font-family:"Comic Sans MS",cursive,sans-serif;
  font-size:28px; font-weight:bold; z-index:4}
.letter{color:#ff5a5a; text-shadow:0 2px 4px rgba(0,0,0,.2); animation:pop 0.6s ease-out forwards}
.letter:nth-child(2){color:#ff8a3d; animation-delay:0.05s}
.letter:nth-child(3){color:#ffd23f; animation-delay:0.1s}
.letter:nth-child(4){color:#ff7ac8; animation-delay:0.15s}
.letter:nth-child(5){color:#a78bfa; animation-delay:0.2s}
.letter:nth-child(6){color:#ff5a5a; animation-delay:0.25s}
.letter:nth-child(7){color:#ff8a3d; animation-delay:0.3s}
.letter:nth-child(8){color:#ffd23f; animation-delay:0.35s}
.letter:nth-child(9){color:#4ade80; animation-delay:0.4s}
.letter:nth-child(10){color:#4fd1f0; animation-delay:0.45s}
.letter:nth-child(11){color:#ff7ac8; animation-delay:0.5s}
.letter:nth-child(12){color:#ff5a5a; animation-delay:0.55s}
.letter:nth-child(13){color:#ff8a3d; animation-delay:0.6s}
@keyframes pop{0%{transform:scale(0.3) translateY(20px); opacity:0} 100%{transform:scale(1) translateY(0); opacity:1}}
.candles{position:absolute; top:-30px; left:50%; transform:translateX(-50%); display:flex; gap:14px; z-index:5}
.candle{position:relative; width:10px; height:32px; border-radius:3px; background:linear-gradient(180deg,#fff6d6,#f4e9c0 60%,#e8d9a8);
  box-shadow:inset -1px -2px 4px rgba(0,0,0,.15)}
.candle::after{content:""; position:absolute; top:-1px; left:1px; width:2px; height:4px; background:#d8c48a; border-radius:2px}
.flame{position:absolute; top:-14px; left:50%; transform:translateX(-50%); width:12px; height:16px;
  border-radius:50% 50% 20% 20%; box-shadow:0 0 14px #ffb347; z-index:6}
.flame:nth-child(1){background:radial-gradient(circle at 40% 30%,#ffe27a,#ffb300 55%,#ff7a00)}
.flame:nth-child(2){background:radial-gradient(circle at 40% 30%,#ffd0e0,#ff7ab0 55%,#ff3070)}
.flame:nth-child(3){background:radial-gradient(circle at 40% 30%,#d0e8ff,#6aa8ff 55%,#2a70e8)}
.flame:nth-child(4){background:radial-gradient(circle at 40% 30%,#ffd25a,#ff9b3a 55%,#ff5a00)}
.flame:nth-child(5){background:radial-gradient(circle at 40% 30%,#ffd0e0,#ff7ab0 55%,#ff3070)}
.flame:nth-child(6){background:radial-gradient(circle at 40% 30%,#d0e8ff,#6aa8ff 55%,#2a70e8)}
.flame:nth-child(7){background:radial-gradient(circle at 40% 30%,#ffd25a,#ff9b3a 55%,#ff5a00)}
.flame:nth-child(8){background:radial-gradient(circle at 40% 30%,#ffd0e0,#ff7ab0 55%,#ff3070)}
.side-decor{position:absolute; bottom:0; left:0; right:0; height:20px; overflow:hidden; z-index:1}
.sprinkles-side{position:absolute; bottom:0; left:0; right:0; height:12px; display:flex; gap:2px; justify-content:center;
  animation:spin 12s linear infinite}
.sprinkles-side span{width:6px; height:6px; border-radius:50%; background:#ff5a5a}
.sprinkles-side span:nth-child(2n){background:#ff8a3d}
.sprinkles-side span:nth-child(3n){background:#ffd23f}
.sprinkles-side span:nth-child(4n){background:#4ade80}
.sprinkles-side span:nth-child(5n){background:#4fd1f0}
.sprinkles-side span:nth-child(6n){background:#a78bfa}
.sprinkles-side span:nth-child(7n){background:#ff7ac8}
@keyframes spin{0%{transform:translateY(0)} 100%{transform:translateY(-12px)}}

</style>
</head>
<body>
<div class="confetti" id="confetti"></div>
<div class="confetti" id="confetti"></div>
<div class="wrap">
  <header>
    <div class="badge">7 декабря</div>
    <h1>С днём рождения,<br><em>Сереженька</em></h1>
    <div class="sub">человек, с которым можно и в игру, и на прогулки, и просто помолчать</div>
  </header>

  <section>
    <div class="kicker">Немного о тебе</div>
    <h2>Друг, с которым легко и надёжно</h2>
    <p>Ты очень добрый. Иногда даже слишком. Ты выручаешь меня в трудных ситуациях — а я тебя. Мы делимся опытом и даём друг другу советы: про учёбу, работу, личную жизнь. Это и есть дружба — не громкая, а проверенная.</p>
    <p>Дома у тебя — собаки, целая компания. И это, пожалуй, лучшая мера человека: сколько живого к нему тянется.</p>
  </section>

  <section>
    <div class="kicker">Главное</div>
    <h2>Я ценю тебя</h2>
    <p>Как друга, проверенного временем. Мы прошли через многое — и я знаю, что могу на тебя положиться, а ты на меня.</p>
    <p>Не каждый день говорят такое вслух — так вот, говорю: спасибо, что ты есть. За то, что слушаешь, когда не просят, и приходишь, когда не ждёшь. За доброту, которая не напоказ.</p>
    <p>Пусть этот год принесёт тебе дело, которое будет твоим. Не «работу», а то, от чего не хочется отрываться. Ты этого достоин.</p>
  </section>

<!-- Поле ввода имени убрано. На его месте — кнопка-ссылка «Подарок» -->
  <a class="gift" id="giftBtn" href="https://vt.tiktok.com/ZSswMKyt3" target="_blank" rel="noopener">🎁 Подарок</a>
</div>

<footer>Сделано с теплом · 7 декабря 2026</footer>

<audio id="song" preload="metadata">
  <source src="https://upload.wikimedia.org/wikipedia/commons/0/05/Happy_Birthday_to_You.ogg" type="audio/ogg">
</audio>

<script>
  // Автозапуск музыки
  const song = document.getElementById("song");
  const tryPlay = () => {
    song.play().catch(() => {
      const btn = document.createElement("button");
      btn.className = "music";
      btn.id = "musicFallback";
      btn.textContent = "🎵 Включить музыку";
      btn.style.display = "block";
      btn.style.margin = "22px auto 0";
      document.body.appendChild(btn);
      btn.addEventListener("click", () => {
        song.play().then(() => { btn.remove(); });
      });
    });
  };
  window.addEventListener("load", tryPlay);

  // Конфетти: 150 штук трёх форм
  const conf = document.getElementById("confetti");
  const cols = ["#ff5a5a","#ff8a3d","#ffd23f","#4ade80","#4fd1f0","#a78bfa","#ff7ac8","#34d399"];
  const kinds = ["strip","circle","tri"];
  for (let i = 0; i < 150; i++) {
    const s = document.createElement("span");
    const k = kinds[i % 3];
    s.className = "cf-" + k;
    s.style.left = Math.random() * 100 + "%";
    s.style.background = cols[i % cols.length];
    if (k === "strip"){ s.style.width = 6 + Math.random()*10 + "px"; s.style.height = 10 + Math.random()*12 + "px"; }
    if (k === "circle"){ s.style.width = 8 + Math.random()*10 + "px"; s.style.height = s.style.width; }
    s.style.animationDuration = 4 + Math.random()*6 + "s";
    s.style.animationDelay = Math.random()*8 + "s";
    conf.appendChild(s);
  }

  // Шары: 24 штуки — 12 левых, 12 правых, 4 маленьких вверху
  const bal = document.getElementById("balloons");
  const bcols = ["#ff5a5a","#ff8a3d","#ffd23f","#4ade80","#4fd1f0","#a78bfa","#ff7ac8","#34d399"];
  const makeBalloon = (side) => {
    const d = document.createElement("div");
    d.className = "balloon " + side;
    d.style.animationDuration = 15 + Math.random()*12 + "s";
    d.style.animationDelay = Math.random()*12 + "s";
    const body = document.createElement("div");
    body.className = "body";
    const [hi, lo] = bcols[Math.floor(Math.random()*bcols.length)];
    body.style.background = "linear-gradient(160deg," + hi + " 0%," + lo + " 100%)";
    body.style.boxShadow = "0 6px 16px " + lo + "55, inset 0 2px 0 " + hi + "cc";
    const str = document.createElement("div");
    str.className = "string";
    d.appendChild(body); d.appendChild(str);
    return d;
  };
  for (let i = 0; i < 12; i++) bal.appendChild(makeBalloon("left"));
  for (let i = 0; i < 12; i++) bal.appendChild(makeBalloon("right"));
  for (let i = 0; i < 4; i++){
    const d = makeBalloon(i % 2 ? "right" : "left");
    d.style.top = "8%"; d.style.bottom = "auto";
    d.style.width = "36px";
    const b = d.querySelector(".body"); b.style.width = "36px"; b.style.height = "48px";
    b.style.borderRadius = "50% 50% 44% 44%";
    const st = d.querySelector(".string"); st.style.height = "30px";
    bal.appendChild(d);
  }
</script>
</script>
</body>
</html>
