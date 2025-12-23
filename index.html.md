Welcome to the fruzi-mini-app wiki!
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Fruzi Coin</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
body{
margin:0;
background:#b30000;
color:white;
font-family:Arial;
text-align:center;
}
.coin{
width:220px;
margin-top:80px;
animation:spin 8s linear infinite;
}
@keyframes spin{
from{transform:rotate(0deg);}
to{transform:rotate(360deg);}
}
.btn{
margin-top:40px;
padding:15px 40px;
font-size:20px;
background:gold;
border:none;
border-radius:30px;
}
</style>
</head>
<body>

<h1>FRUZI COIN</h1>
<h2 id="score">0</h2>

<img src="https://i.imgur.com/9QZ7ZyB.png" class="coin">

<br>
<button class="btn" onclick="tap()">TAP</button>

<script>
let score = 0;
function tap(){
score++;
document.getElementById("score").innerText = score;
Telegram.WebApp.sendData(score.toString());
}
</script>

</body>
</html>