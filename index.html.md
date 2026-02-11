<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Harshita ❤️ Raman</title>  
  
<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>  
  
<style>  
body {  
    margin: 0;  
    padding: 0;  
    font-family: Arial, sans-serif;  
    background: linear-gradient(135deg, #ff4e8a, #ff9a9e);  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    height: 100vh;  
    text-align: center;  
    color: white;  
    overflow: hidden;  
}  
  
.container {  
    background: rgba(0,0,0,0.4);  
    padding: 40px;  
    border-radius: 20px;  
    z-index: 2;  
}  
  
h1 {  
    font-size: 2.2rem;  
}  
  
button {  
    padding: 15px 30px;  
    font-size: 18px;  
    border: none;  
    border-radius: 50px;  
    cursor: pointer;  
    margin: 10px;  
    transition: 0.3s;  
}  
  
#yesBtn {  
    background: #00ff88;  
    color: black;  
}  
  
#noBtn {  
    background: #ff3333;  
    color: white;  
    position: absolute;  
}  
  
.message {  
    margin-top: 20px;  
    font-size: 22px;  
    min-height: 60px;  
}  
  
/* Floating hearts */  
.heart {  
    position: fixed;  
    bottom: -10px;  
    font-size: 20px;  
    animation: floatUp linear infinite;  
}  
  
@keyframes floatUp {  
    to { transform: translateY(-110vh); }  
}  
  
canvas {  
    position: fixed;  
    top: 0;  
    left: 0;  
    pointer-events: none;  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
    <h1>Harshita ❤️<br>Will You Be My Valentine? 💕</h1>  
  
    <button id="yesBtn">Yes 💖</button>  
    <button id="noBtn">No 😢</button>  
  
    <div class="message" id="typedMessage"></div>  
</div>  
  
<audio autoplay loop>  
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mp3">  
</audio>  
  
<script>  
const yesBtn = document.getElementById("yesBtn");  
const noBtn = document.getElementById("noBtn");  
const message = document.getElementById("typedMessage");  
  
let noScale = 1;  
  
// NO button runs away + shrinks  
noBtn.addEventListener("mouseover", moveNoButton);  
noBtn.addEventListener("click", function() {  
    noScale -= 0.1;  
    if (noScale < 0.3) noScale = 0.3;  
    noBtn.style.transform = "scale(" + noScale + ")";  
    moveNoButton();  
});  
  
function moveNoButton() {  
    const x = Math.random() * (window.innerWidth - 100);  
    const y = Math.random() * (window.innerHeight - 50);  
    noBtn.style.left = x + "px";  
    noBtn.style.top = y + "px";  
}  
  
// YES button click  
yesBtn.addEventListener("click", function() {  
  
    // Confetti blast  
    confetti({  
        particleCount: 200,  
        spread: 120,  
        origin: { y: 0.6 }  
    });  
  
    // Fireworks effect  
    let duration = 3 * 1000;  
    let end = Date.now() + duration;  
  
    (function frame() {  
        confetti({  
            particleCount: 5,  
            angle: 60,  
            spread: 55,  
            origin: { x: 0 }  
        });  
        confetti({  
            particleCount: 5,  
            angle: 120,  
            spread: 55,  
            origin: { x: 1 }  
        });  
        if (Date.now() < end) {  
            requestAnimationFrame(frame);  
        }  
    }());  
  
    // Typing effect  
    const text = "Harshita ❤️\n\nYou just made Raman the happiest person alive! 🥰\nI promise to protect your smile forever 💖";  
    typeWriter(text);  
});  
  
// Typing animation  
function typeWriter(text) {  
    message.innerHTML = "";  
    let i = 0;  
    function typing() {  
        if (i < text.length) {  
            message.innerHTML += text.charAt(i) === "\n" ? "<br>" : text.charAt(i);  
            i++;  
            setTimeout(typing, 50);  
        }  
    }  
    typing();  
}  
  
// Floating hearts  
function createHeart() {  
    const heart = document.createElement("div");  
    heart.classList.add("heart");  
    heart.innerHTML = "❤️";  
    heart.style.left = Math.random() * 100 + "vw";  
    heart.style.fontSize = Math.random() * 20 + 15 + "px";  
    heart.style.animationDuration = Math.random() * 3 + 3 + "s";  
    document.body.appendChild(heart);  
    setTimeout(() => heart.remove(), 6000);  
}  
setInterval(createHeart, 300);  
  
</script>  
  
</body>  
</html>  
  
