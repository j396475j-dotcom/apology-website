<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Forgive Me ❤️</title>  
  <style>  
    body {  
      margin: 0;  
      font-family: 'Arial', sans-serif;  
      background: linear-gradient(to right, #ff9a9e, #fad0c4);  
      text-align: center;  
      color: #fff;  
      overflow: hidden;  
    }  
  
    h1 {  
      font-size: 3em;  
      margin-top: 50px;  
    }  
  
    p {  
      font-size: 1.3em;  
      margin: 20px auto;  
      width: 80%;  
      max-width: 600px;  
    }  
  
    button {  
      padding: 15px 30px;  
      margin-top: 20px;  
      font-size: 1.2em;  
      border: none;  
      border-radius: 25px;  
      background: #ff6b6b;  
      color: white;  
      cursor: pointer;  
      transition: transform 0.2s;  
      position: relative;  
    }  
  
    button:hover {  
      transform: scale(1.1);  
      background: #ff4a4a;  
    }  
  
    #forgive-message {  
      display: none;  
      font-size: 1.5em;  
      margin-top: 30px;  
    }  
  
    /* Floating hearts */  
    .heart {  
      position: absolute;  
      color: red;  
      font-size: 24px;  
      animation: floatUp 6s linear infinite;  
    }  
  
    @keyframes floatUp {  
      0% { transform: translateY(100vh) scale(0.5); opacity: 1; }  
      100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }  
    }  
  
    /* Mini-game button */  
    #runaway {  
      position: absolute;  
      top: 70%;  
      left: 50%;  
      transform: translateX(-50%);  
    }  
  </style>  
</head>  
<body>  
  <h1>I’m Sorry Baby🫂🫠❤️</h1>  
  <p>  
   Jaan Ik mene galti ki hai Plz mujhe maaf krdo🫂    
    You mean everything to Me🫂🫠 Me abb juth nhi bolunga aapse Okiee🥺    
    Ye page bss aapke liye banaya hai kyuki I Care about YOU Melaa Baccha🫠❤️  
  </p>  
  
<img src="[https://i.postimg.cc/Y2FJ56Jc/IMG-8933.jpg](https://i.postimg.cc/Y2FJ56Jc/IMG-8933.jpg)" alt="I LOVE YOU Foreverr🫠🫂❤️🧿💋✨" width="300">  
  
  <!-- Main forgive button -->  
  <button onclick="forgiveMe()">Maaf kiya toh click here🫠💋</button>  
    
  <p id="forgive-message">  
    Mwahhh😚💋 I love you sooo sooo muchh thanku Mujhe maaf krne ke liye Baby🥹🫂🫠🫠  
    Aap khush Me khush Hum khush🫠🫂❤️✨  
  </p>  
  
  <!-- Mini-game runaway button -->  
  <button id="runaway">Pkdo Mujhe😆💋</button>  
  
  <!-- Floating hearts animation -->  
  <script>  
    function createHeart() {  
      const heart = document.createElement("div");  
      heart.className = "heart";  
      heart.innerHTML = "❤️";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.fontSize = Math.random() * 20 + 20 + "px";  
      document.body.appendChild(heart);  
      setTimeout(() => heart.remove(), 6000);  
    }  
    setInterval(createHeart, 500);  
  
    // Forgive Me button  
    function forgiveMe() {  
      document.getElementById("forgive-message").style.display = "block";  
      alert("Thanku mujhe maaf krne ke liye Me aage se dhyaan rkhunga Okiee Baby🥹🫂💋");  
    }  
  
    // Mini-game runaway button  
    const runaway = document.getElementById("runaway");  
    runaway.addEventListener("mouseover", () => {  
      const x = Math.random() * (window.innerWidth - runaway.clientWidth);  
      const y = Math.random() * (window.innerHeight - runaway.clientHeight);  
      runaway.style.left = x + "px";  
      runaway.style.top = y + "px";  
    });  
  </script>  
  
  <!-- Optional background music -->  
  <iframe width="0" height="0"   
    src="[https://youtu.be/nyuo9-OjNNg?si=CO-OxoTa2JnCUhRx](https://youtu.be/nyuo9-OjNNg?si=CO-OxoTa2JnCUhRx)"   
    frameborder="0" allow="autoplay"></iframe>  
