# bubbabeats.github.io
Help to sell beats
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>BUBBABEATS | Beats & Riddims</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Basic security headers (limited but helpful) -->
  <meta http-equiv="X-Content-Type-Options" content="nosniff">
  <meta http-equiv="X-Frame-Options" content="DENY">
  <meta http-equiv="Referrer-Policy" content="no-referrer">

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0b0b0b;
      color: #ffffff;
    }

    header {
      background: #111;
      padding: 25px;
      text-align: center;
      border-bottom: 1px solid #222;
    }

    header h1 {
      margin: 0;
      font-size: 30px;
      letter-spacing: 2px;
    }

    header p {
      margin-top: 8px;
      color: #aaa;
    }

    .container {
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }

    .beat {
      background: #1a1a1a;
      padding: 20px;
      margin-bottom: 25px;
      border-radius: 10px;
    }

    .beat h2 {
      margin-top: 0;
    }

    audio {
      width: 100%;
      margin: 12px 0;
    }

    .price {
      font-size: 18px;
      margin: 10px 0;
      color: #00ff99;
      font-weight: bold;
    }

    button {
      background: #00ff99;
      color: #000;
      border: none;
      padding: 12px 18px;
      font-size: 16px;
      cursor: pointer;
      border-radius: 6px;
    }

    button:hover {
      opacity: 0.85;
    }

    footer {
      text-align: center;
      padding: 25px;
      color: #666;
      font-size: 14px;
      border-top: 1px solid #222;
    }
  </style>
</head>

<body>

<header>
  <h1>BUBBABEATS</h1>
  <p>Buy Beats & Riddims • Dancehall • Afro • Trap</p>
</header>

<div class="container">

  <!-- BEAT 1 -->
  <div class="beat">
    <h2>Riddim Name 1</h2>

    <audio controls>
      <source src="beat1.mp3" type="audio/mpeg">
      Your browser does not support audio.
    </audio>

    <p class="price">$20 USD</p>

    <form action="https://www.paypal.com/paypalme/YOURPAYPALUSERNAME/20" method="get" target="_blank">
      <button type="submit">Buy Now (PayPal)</button>
    </form>
  </div>

  <!-- BEAT 2 -->
  <div class="beat">
    <h2>Riddim Name 2</h2>

    <audio controls>
      <source src="beat2.mp3" type="audio/mpeg">
    </audio>

    <p class="price">$30 USD</p>

    <form action="https://www.paypal.com/paypalme/YOURPAYPALUSERNAME/30" method="get" target="_blank">
      <button type="submit">Buy Now (PayPal)</button>
    </form>
  </div>

</div>

<footer>
  © 2026 BUBBABEATS • All Rights Reserved
</footer>

</body>
</html>
