# formyspecialperson
cute message for my baby
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Baby ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    height:100vh;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ffd6e7,#fff0f6);
    font-family:Arial,sans-serif;
}

.card{
    background:white;
    padding:30px;
    border-radius:25px;
    text-align:center;
    max-width:350px;
    box-shadow:0 10px 30px rgba(0,0,0,.1);
    z-index:2;
}

h1{
    color:#ff4f8b;
}

p{
    margin-top:10px;
    color:#555;
    line-height:1.6;
}

.buttons{
    margin-top:20px;
}

button{
    padding:12px 24px;
    border:none;
    border-radius:30px;
    cursor:pointer;
    font-size:16px;
}

#yes{
    background:#ff4f8b;
    color:white;
}

#no{
    background:#eee;
    margin-left:10px;
    position:relative;
}

#loveMessage{
    margin-top:15px;
    color:#ff4f8b;
    font-weight:bold;
    display:none;
}

.heart{
    position:absolute;
    color:#ff6fa5;
    animation:float 8s linear infinite;
    user-select:none;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-100px);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="card">
    <h1>🥺❤️</h1>

    <h2>Are You Still Mad At Me?</h2>

    <p>
        Hi Baby... 🥺<br><br>
        I know I made mistakes and I'm truly sorry. 💔<br>
        I miss you so much and I just want us to be happy again. ❤️<br><br>

        Will you forgive me?
    </p>

    <div class="buttons">
        <button id="yes">Yes, My Baby ❤️</button>
        <button id="no">No 😤</button>
    </div>

    <div id="loveMessage">
        YAYYYY!! ❤️🥺<br><br>
        Thank you for forgiving me!<br>
        I love you more than words can say. 💕✨
    </div>
</div>

<script>
const yesBtn = document.getElementById("yes");
const noBtn = document.getElementById("no");
const loveMessage = document.getElementById("loveMessage");

yesBtn.addEventListener("click", () => {
    loveMessage.style.display = "block";
});

noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 120);
    const y = Math.random() * (window.innerHeight - 60);

    noBtn.style.position = "fixed";
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});

function createHeart(){
    const heart = document.createElement("div");
    heart.innerHTML = "❤️";
    heart.classList.add("heart");

    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.fontSize = (20 + Math.random()*30) + "px";

    document.body.appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },8000);
}

setInterval(createHeart,500);
</script>

</body>
</html>
