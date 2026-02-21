# Birthday-website-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Happy Birthday ml🎉</title>

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(to right, #ff9a9e, #fad0c4);
      text-align: center;
      color: #333;
    }

    .container {
      padding: 30px 15px;
      max-width: 800px;
      margin: auto;
    }

    h1 {
      font-size: 40px;
      margin-bottom: 10px;
    }

    h2 {
      color: #ff4b5c;
    }

    .message {
      font-size: 18px;
      margin: 20px 0;
      line-height: 1.6;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
      gap: 10px;
      margin-top: 20px;
    }

    .gallery img {
      width: 100%;
      height: 150px;
      object-fit: cover;
      border-radius: 10px;
      border: 3px solid white;
    }

    footer {
      margin-top: 30px;
      font-size: 14px;
      color: #555;
    }

    button {
      background: #ff4b5c;
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 20px;
      font-size: 16px;
      cursor: pointer;
      margin-top: 15px;
    }

    button:hover {
      background: #ff2e44;
    }
  </style>
</head>

<body>

  <div class="container">

    <!-- Birthday Title -->
    <h1>🎉 Happy Birthday 🎉</h1>

    <!-- Name -->
    <h2 id="name">My Best Guy ❤️</h2>

    <!-- Message -->
    <div class="message" id="message">
      Happy Birthday to my amazing homeboy!  
      You mean so much to me and I’m grateful for you every day.  
      May your new age bring you happiness, success, and blessings.  
      I wish you long life and big money 😄💙
    </div>

    <!-- Button -->
    <button onclick="showLove()">Click Me 💝</button>

    <!-- Pictures -->
    <div class="gallery">
      <img src="photo1.jpg" alt="Pic 1">
      <img src="photo2.jpg" alt="Pic 2">
      <img src="photo3.jpg" alt="Pic 3">
      <img src="photo4.jpg" alt="Pic 4">
    </div>

    <!-- Footer -->
    <footer>
      Made with ❤️ just for you
    </footer>

  </div>

  <script>
    function showLove() {
      alert("I love and appreciate you so much! 💙🎉");
    }
  </script>

</body>
</html>
