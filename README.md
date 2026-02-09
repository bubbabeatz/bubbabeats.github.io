# bubbabeats.github.io
Help to sell beats
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Your Producer Name | Beats & Riddims</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0f0f0f;
      color: #fff;
    }

    header {
      background: #111;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-size: 28px;
    }

    header p {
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
      margin-bottom: 20px;
      border-radius: 8px;
    }

    .beat h2 {
      margin-top: 0;
    }

    audio {
      width: 100%;
      margin: 10px 0;
    }

    .price {
      font-size: 18px;
      margin: 10px 0;
      color: #00ff99;
    }

    footer {
      text-align: center;
      padding: 20px;
      color: #666;
      font-size: 14px;
    }
  </style>
</head>

<body>

<header>
  <h1>bubba beats</h1>
  <p>Buy Beats & Riddims • Dancehall • Afro • Trap</p>
</header>

<div class="container">

  <!-- BEAT 1 -->
  <div class="beat">
    <h2>Beat Name 1</h2>
    <audio controls>
      <source src="beat1.mp3" type="audio/mpeg">
      Your browser does not support audio.
    </audio>

    <p class="price">$20 USD</p>

    <!-- PAYPAL BUTTON -->
    <form action="https://www.paypal.com/paypalme/YOURPAYPALUSERNAME/20" method="get" target="_blank">
      <button type="submit">Buy Now (PayPal)</button>
    </form>
  </div>

  <!-- BEAT 2 -->
  <div class="beat">
    <h2>Beat Name 2</h2>
    <audio controls>
      <source src="beat2.mp3" type="audio/mpeg">
    </audio>

    <p class="price">$15 USD</p>

    <form action="https://www.paypal.com/paypalme/vashseanplays/30" method="get" target="_blank">
      <button type="submit">Buy Now (PayPal)</button>
    </form>
  </div>

</div>

<footer>
  © 2026 YOUR PRODUCER NAME • All Rights Reserved
</footer>

</body>
</html>
