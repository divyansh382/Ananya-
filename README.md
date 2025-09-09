<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Movie Invitation for Ananya 🎬</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Arial', sans-serif;
      text-align: center;
    }
    .container {
      background: #fff;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    }
    h1 {
      color: #ff4b5c;
    }
    button {
      padding: 15px 30px;
      margin: 15px;
      font-size: 16px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.3s;
    }
    .yes {
      background-color: #4CAF50;
      color: white;
    }
    .no {
      background-color: #f44336;
      color: white;
    }
    button:hover {
      transform: scale(1.1);
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Hey Ananya! 😊</h1>
    <p>Chalo movie dekhne chale? 🎬🍿</p>
    <button class="yes" onclick="yesClicked()">Yes!</button>
    <button class="no" onclick="noClicked()">No 😢</button>
  </div>

  <script>
    function yesClicked() {
      alert("Yay! 🎉 I knew you'd say yes! 😎");
      document.body.style.background = "linear-gradient(135deg, #a8edea, #fed6e3)";
    }

    function noClicked() {
      alert("Oh no 😢, maybe next time!");
    }
  </script>
</body>
</html>
