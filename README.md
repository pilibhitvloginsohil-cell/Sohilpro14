# Sohilpro14
Welcome to my website<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sohil ❤️ Shifa</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}body{
  background: linear-gradient(135deg,#ff758c,#ff7eb3);
  color:white;
}

nav{
  display:flex;
  justify-content:space-between;
  padding:20px 40px;
  background:rgba(0,0,0,0.2);
}

nav h1{font-size:24px}

nav a{
  color:white;
  text-decoration:none;
  margin-left:20px;
  font-weight:500;
}

.hero{
  height:90vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
}

.hero h2{font-size:50px}

.hero p{margin:20px 0;font-size:18px}

.btn{
  padding:12px 25px;
  background:white;
  color:#ff4b7d;
  border:none;
  border-radius:25px;
  cursor:pointer;
  font-weight:bold;
}

.section{
  padding:60px 20px;
  text-align:center;
}

.cards{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  gap:20px;
}

.card{
  background:rgba(255,255,255,0.2);
  padding:20px;
  width:250px;
  border-radius:20px;
  backdrop-filter:blur(10px);
}

footer{
  text-align:center;
  padding:20px;
  background:rgba(0,0,0,0.2);
}

  </style>
</head>
<body><nav>
  <h1>Sohil ❤️ Shifa</h1>
  <div>
    <a href="#">Home</a>
    <a href="#about">About</a>
    <a href="#memories">Memories</a>
  </div>
</nav><div class="hero">
  <h2>Welcome to Our Love Story 💖</h2>
  <p>Ek special website sirf hum dono ke liye</p>
  <button class="btn" onclick="showMessage()">Click for Love</button>
  <p id="loveMsg"></p>
</div><div class="section" id="about">
  <h2>About Us</h2>
  <div class="cards">
    <div class="card">
      <h3>Sohil</h3>
      <p>Dreamer 💭 | Future Rich 💰</p>
    </div>
    <div class="card">
      <h3>Shifa</h3>
      <p>Beautiful Soul 💖</p>
    </div>
  </div>
</div><div class="section" id="memories">
  <h2>Our Memories</h2>
  <div class="cards">
    <div class="card">First Chat 💬</div>
    <div class="card">First Meet ❤️</div>
    <div class="card">Special Moments ✨</div>
  </div>
</div><footer>
  Made with ❤️ by Sohil
</footer><script>
  function showMessage(){
    document.getElementById('loveMsg').innerText = "I Love You Shifa ❤️ Always & Forever";
  }
</script></body>
</html><h1>Hello Sohil ❤️</h1>
<p>Website chal rahi hai 😎</p>
