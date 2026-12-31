
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Myy Januuuu 💗</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
* {
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body {
    height:100vh;
    overflow:hidden;
    font-family:'Poppins',sans-serif;
    color:white;
    background:
      radial-gradient(circle at 15% 20%,#702653,transparent 40%),
      radial-gradient(circle at 85% 80%,#46216a,transparent 45%),
      linear-gradient(135deg,#100817,#260e32,#100817);
}

/* BACKGROUND */

#fireworks {
    position:fixed;
    inset:0;
    width:100%;
    height:100%;
    pointer-events:none;
    z-index:0;
}

.stars {
    position:fixed;
    inset:0;
    pointer-events:none;
    z-index:0;
    background-image:
    radial-gradient(2px 2px at 20% 30%,white,transparent),
    radial-gradient(2px 2px at 70% 20%,#ffb7dd,transparent),
    radial-gradient(2px 2px at 50% 70%,white,transparent),
    radial-gradient(2px 2px at 90% 60%,#ffb7dd,transparent);
    background-size:180px 180px;
    animation:twinkle 3s infinite alternate;
}

@keyframes twinkle {
    from {opacity:.3;}
    to {opacity:1;}
}

/* FLOATING STICKERS */

.sticker {
    position:fixed;
    z-index:1;
    pointer-events:none;
    font-size:30px;
    animation:stickerFloat 5s ease-in-out infinite;
}

.s1 {top:15%;left:7%;animation-delay:0s;}
.s2 {top:24%;right:8%;animation-delay:1s;}
.s3 {bottom:17%;left:8%;animation-delay:2s;}
.s4 {bottom:20%;right:7%;animation-delay:1.5s;}
.s5 {top:50%;left:3%;animation-delay:2.5s;}
.s6 {top:55%;right:3%;animation-delay:.5s;}

@keyframes stickerFloat {
    0%,100% {transform:translateY(0) rotate(-10deg) scale(1);}
    50% {transform:translateY(-25px) rotate(12deg) scale(1.15);}
}

/* FLYING BUTTERFLIES */

.butterfly {
    position:fixed;
    font-size:25px;
    z-index:1;
    pointer-events:none;
    animation:fly 10s linear infinite;
}

@keyframes fly {
    0% {transform:translate(-20vw,100vh) rotate(0deg);}
    50% {transform:translate(50vw,40vh) rotate(30deg);}
    100% {transform:translate(110vw,-10vh) rotate(-20deg);}
}

/* FLOWER PETALS */

.petal {
    position:fixed;
    top:-30px;
    z-index:1;
    pointer-events:none;
    animation:petalFall linear forwards;
}

@keyframes petalFall {
    to {
        transform:translateY(110vh) rotate(600deg);
        opacity:0;
    }
}

/* CONTAINER */

.container {
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:18px;
    position:relative;
    z-index:2;
}

/* LIQUID GLASS */

.slide {
    display:none;
    width:min(100%,520px);
    padding:35px 24px;
    text-align:center;
    position:relative;
    overflow:hidden;

    background:linear-gradient(
      135deg,
      rgba(255,255,255,.17),
      rgba(255,255,255,.045)
    );

    backdrop-filter:blur(25px) saturate(170%);
    -webkit-backdrop-filter:blur(25px) saturate(170%);

    border:1px solid rgba(255,255,255,.28);
    border-radius:30px;

    box-shadow:
      0 10px 45px rgba(0,0,0,.35),
      inset 0 1px 2px rgba(255,255,255,.35),
      0 0 35px rgba(255,100,180,.15);
}

.slide::before {
    content:"";
    position:absolute;
    top:-100%;
    left:-100%;
    width:50%;
    height:300%;
    background:linear-gradient(
      90deg,
      transparent,
      rgba(255,255,255,.17),
      transparent
    );
    transform:rotate(25deg);
    animation:glassShine 7s infinite;
    pointer-events:none;
}

@keyframes glassShine {
    0% {left:-100%;}
    50%,100% {left:160%;}
}

/* EACH SLIDE DIFFERENT ANIMATION */

.slide.active {
    display:block;
}

.slide.active[data-animation="1"] {
    animation:zoomLove .9s cubic-bezier(.16,1.4,.3,1);
}

.slide.active[data-animation="2"] {
    animation:flipLove .9s ease;
}

.slide.active[data-animation="3"] {
    animation:slideUp .85s cubic-bezier(.2,1.3,.4,1);
}

.slide.active[data-animation="4"] {
    animation:rotateLove .9s ease;
}

.slide.active[data-animation="5"] {
    animation:bounceLove 1s ease;
}

.slide.active[data-animation="6"] {
    animation:finalLove 1.2s cubic-bezier(.16,1.3,.3,1);
}

@keyframes zoomLove {
    from {opacity:0;transform:scale(.4);}
    to {opacity:1;transform:scale(1);}
}

@keyframes flipLove {
    from {opacity:0;transform:perspective(900px) rotateY(90deg);}
    to {opacity:1;transform:perspective(900px) rotateY(0);}
}

@keyframes slideUp {
    from {opacity:0;transform:translateY(100px);}
    to {opacity:1;transform:translateY(0);}
}

@keyframes rotateLove {
    from {opacity:0;transform:rotate(-12deg) scale(.7);}
    to {opacity:1;transform:rotate(0) scale(1);}
}

@keyframes bounceLove {
    0% {opacity:0;transform:translateY(-100px) scale(.8);}
    65% {opacity:1;transform:translateY(12px) scale(1.05);}
    100% {transform:translateY(0) scale(1);}
}

@keyframes finalLove {
    from {opacity:0;transform:scale(.5) rotate(8deg);filter:blur(12px);}
    to {opacity:1;transform:scale(1) rotate(0);filter:blur(0);}
}

/* TEXT */

h1 {
    font-family:'Great Vibes',cursive;
    font-size:clamp(43px,10vw,68px);
    color:#ffb4dc;
    text-shadow:0 0 20px #ff4f9c,0 0 45px #ff4f9c;
    margin:15px 0;
}

h2 {
    font-size:22px;
    color:#ffd0e8;
    margin:14px 0;
}

p {
    font-size:13px;
    line-height:2;
    color:#ffe6f2;
}

.small {
    font-size:10px;
    letter-spacing:4px;
    color:#ffadd5;
}

.year {
    font-size:55px;
    font-weight:700;
    background:linear-gradient(90deg,#ff8ec8,#fff,#ff80bb);
    background-clip:text;
    -webkit-background-clip:text;
    color:transparent;
    filter:drop-shadow(0 0 15px #ff4f9c);
}

/* ANIMATED STICKER INSIDE SLIDES */

.mainSticker {
    font-size:65px;
    display:block;
    margin:10px auto;
    animation:stickerPop 2s ease-in-out infinite;
}

@keyframes stickerPop {
    0%,100% {transform:translateY(0) rotate(-5deg);}
    50% {transform:translateY(-12px) rotate(5deg) scale(1.1);}
}

.signature {
    font-family:'Great Vibes',cursive;
    font-size:37px;
    color:#ffb4dc;
    margin-top:20px;
}

/* BUTTON */

button {
    background:linear-gradient(120deg,#ff65ad,#b75cff);
    border:1px solid rgba(255,255,255,.35);
    color:white;
    padding:13px 24px;
    border-radius:30px;
    margin-top:23px;
    font-weight:600;
    font-family:inherit;
    box-shadow:0 0 22px #ff65ad77;
    cursor:pointer;
    transition:.3s;
}

button:hover {
    transform:translateY(-4px) scale(1.04);
    box-shadow:0 0 30px #ff65ad;
}

button:active {
    transform:scale(.9);
}

.progress {
    position:fixed;
    z-index:5;
    top:15px;
    left:50%;
    transform:translateX(-50%);
    font-size:12px;
    color:#ffc2df;
}

.music {
    position:fixed;
    z-index:10;
    right:12px;
    top:40px;
    margin:0;
    padding:10px 15px;
    font-size:11px;
}

.bottom {
    position:fixed;
    bottom:12px;
    left:0;
    right:0;
    text-align:center;
    color:#d9a4c8;
    font-size:10px;
    z-index:5;
}

@media(max-width:400px) {
    .slide {padding:30px 17px;}
    p {font-size:12px;}
    h2 {font-size:19px;}
    .sticker {font-size:22px;}
}
</style>
</head>

<body>

<canvas id="fireworks"></canvas>
<div class="stars"></div>

<!-- FLOATING STICKERS -->

<div class="sticker s1">🧸</div>
<div class="sticker s2">🎀</div>
<div class="sticker s3">🌷</div>
<div class="sticker s4">💗</div>
<div class="sticker s5">✨</div>
<div class="sticker s6">🌸</div>

<div class="butterfly" style="animation-delay:0s">🦋</div>
<div class="butterfly" style="animation-delay:4s">🦋</div>
<div class="butterfly" style="animation-delay:7s">💫</div>

<div class="progress" id="progress">01 / 06</div>

<button class="music" id="musicBtn" onclick="toggleMusic()">
🎵 Play Music
</button>

<audio id="song" loop>
    <source src="song.mp3" type="audio/mpeg">
</audio>

<div class="container">

<!-- SLIDE 1 -->

<div class="slide active" data-animation="1">
    <div class="small">✨ A SPECIAL SURPRISE ✨</div>
    <span class="mainSticker">🧸💗</span>
    <h1>Myy... Januuuu 💗</h1>
    <p>
        Heyyy Januuuu! 🥺💕<br>
        Tor jonno chotto ekta surprise baniyechi.
        Open kor, tor jonno onek kichu ache!
    </p>
    <button onclick="nextSlide()">Open My Heart 💌</button>
</div>

<!-- SLIDE 2 -->

<div class="slide" data-animation="2">
    <div class="small">A NEW BEGINNING ✨</div>
    <span class="mainSticker">🎆🎉</span>
    <h1>Happy New Year!</h1>
    <div class="year">2027</div>
    <h2>My Favourite Person 💗</h2>
    <p>
        Another year, another beautiful beginning.
        I hope this year brings you endless
        happiness, smiles and unforgettable moments.
    </p>
    <button onclick="nextSlide()">Next Surprise 💕</button>
</div>

<!-- SLIDE 3 -->

<div class="slide" data-animation="3">
    <span class="mainSticker">🦋🌷</span>
    <h1>Dear Janu...</h1>
    <p>
        Tui amar jiboner ekta khub special part.
        Tor sathe kotha bola, tor hasi,
        ar choto choto moments gulo amar kache
        onek precious.
        <br><br>
        I hope this year makes you happier
        than ever before. 💗
    </p>
    <button onclick="nextSlide()">Keep Going 🦋</button>
</div>

<!-- SLIDE 4 -->

<div class="slide" data-animation="4">
    <span class="mainSticker">🌙⭐</span>
    <h1>My Wishes For You</h1>
    <p>
        🌸 May your dreams come true.<br>
        ✨ May your days be full of happiness.<br>
        🦋 May you always find reasons to smile.<br>
        💗 May your heart always feel peaceful.<br>
        🌷 May every day bring something beautiful.
    </p>
    <button onclick="nextSlide()">One More Thing 💌</button>
</div>

<!-- SLIDE 5 -->

<div class="slide" data-animation="5">
    <span class="mainSticker">🐻💞</span>
    <h1>A Little Promise</h1>
    <p>
        Not every day will be perfect,
        but I hope we keep understanding each other,
        supporting each other and making
        beautiful memories together.
        <br><br>
        Thank you for being you, Januuuu! 💗
    </p>
    <button onclick="nextSlide()">Final Surprise 🎀</button>
</div>

<!-- SLIDE 6 -->

<div class="slide" data-animation="6">
    <div class="small">MADE WITH LOVE 💗</div>
    <span class="mainSticker">💖🧸</span>
    <h1>Happy New Year</h1>
    <h2>Myy... Januuuu 💗</h2>
    <p>
        Ei notun bochor ta tor jonno
        onek sundor hok.
        Tor mukher hasi ta jeno sobsomoy
        emni thake.
        <br><br>
        Stay happy, stay blessed
        and keep shining!
    </p>
    <div class="signature">Forever Special 💗</div>
    <button onclick="restart()">Replay Our Story ↻</button>
</div>

</div>

<div class="bottom">Made with 💗 just for you</div>

<script>

/* SLIDE SYSTEM */

let current=0;
const slides=document.querySelectorAll(".slide");

function showSlide(index) {
    slides.forEach(s=>s.classList.remove("active"));
    slides[index].classList.add("active");

    document.getElementById("progress").innerText=
        "0"+(index+1)+" / 06";

    if(index===5) {
        for(let i=0;i<12;i++) {
            setTimeout(()=>{
                launchFirework(
                    Math.random()*canvas.width,
                    Math.random()*canvas.height*.7
                );
            },i*250);
        }
    }
}

function nextSlide() {
    if(current<slides.length-1) {
        current++;
        showSlide(current);
    }
}

function restart() {
    current=0;
    showSlide(current);
}

/* MUSIC */

let playing=false;
const song=document.getElementById("song");

function toggleMusic() {
    const btn=document.getElementById("musicBtn");

    if(!playing) {
        song.play().then(()=>{
            playing=true;
            btn.innerText="⏸ Pause Music";
        }).catch(()=>{
            btn.innerText="🎵 Try Again";
        });
    } else {
        song.pause();
        playing=false;
        btn.innerText="🎵 Play Music";
    }
}

/* FLOATING HEARTS */

function createHeart() {
    const heart=document.createElement("div");

    heart.style.position="fixed";
    heart.style.bottom="-30px";
    heart.style.left=Math.random()*100+"vw";
    heart.style.fontSize=(12+Math.random()*22)+"px";
    heart.style.pointerEvents="none";
    heart.style.zIndex="1";
    heart.style.animation=
        "floatUp "+(5+Math.random()*5)+"s linear forwards";

    heart.innerHTML=["💗","💕","💖","✨","🌸","🎀"][
        Math.floor(Math.random()*6)
    ];

    document.body.appendChild(heart);
    setTimeout(()=>heart.remove(),10000);
}

const floatStyle=document.createElement("style");
floatStyle.innerHTML=`
@keyframes floatUp {
    to {
        transform:translateY(-110vh) rotate(360deg);
        opacity:0;
    }
}`;
document.head.appendChild(floatStyle);

setInterval(createHeart,350);

/* FLOWER PETALS */

function createPetal() {
    const petal=document.createElement("div");
    petal.className="petal";

    petal.innerHTML=["🌸","🌷","💮","✨"][
        Math.floor(Math.random()*4)
    ];

    petal.style.left=Math.random()*100+"vw";
    petal.style.animationDuration=(5+Math.random()*6)+"s";

    document.body.appendChild(petal);
    setTimeout(()=>petal.remove(),11000);
}

setInterval(createPetal,650);

/* FIREWORKS */

const canvas=document.getElementById("fireworks");
const ctx=canvas.getContext("2d");

function resizeCanvas() {
    canvas.width=window.innerWidth;
    canvas.height=window.innerHeight;
}

resizeCanvas();
window.addEventListener("resize",resizeCanvas);

let particles=[];

const colors=[
    "#ff66b3","#ffd166","#b56cff",
    "#ffffff","#ff4f70","#75eaff",
    "#ff9e55","#ffb8d9"
];

function launchFirework(x,y) {
    const color=colors[
        Math.floor(Math.random()*colors.length)
    ];

    for(let i=0;i<65;i++) {
        const angle=Math.random()*Math.PI*2;
        const speed=1.5+Math.random()*5;

        particles.push({
            x:x,
            y:y,
            vx:Math.cos(angle)*speed,
            vy:Math.sin(angle)*speed,
            life:1,
            color:color,
            size:1.5+Math.random()*2.5
        });
    }
}

function animateFireworks() {
    ctx.clearRect(0,0,canvas.width,canvas.height);

    particles.forEach((p,index)=>{
        p.x+=p.vx;
        p.y+=p.vy;
        p.vy+=.035;
        p.vx*=.99;
        p.life-=.012;

        ctx.globalAlpha=Math.max(0,p.life);
        ctx.fillStyle=p.color;
        ctx.shadowBlur=12;
        ctx.shadowColor=p.color;

        ctx.beginPath();
        ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
        ctx.fill();

        if(p.life<=0) {
            particles.splice(index,1);
        }
    });

    ctx.globalAlpha=1;
    ctx.shadowBlur=0;

    requestAnimationFrame(animateFireworks);
}

animateFireworks();

function randomFirework() {
    launchFirework(
        50+Math.random()*(canvas.width-100),
        50+Math.random()*(canvas.height*.65)
    );
}

setInterval(randomFirework,850);

/* CLICK FIREWORK */

document.addEventListener("click",e=>{
    if(e.target.tagName==="BUTTON") return;
    launchFirework(e.clientX,e.clientY);
});

</script>
</body>
</html>
