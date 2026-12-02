# Bongo-Football-tv-Live-sports-App.github.io
Well come to enjoy more sports with Bongo football tv Live Sports App
index.html.
<!DOCTYPE html>
<html lang="sw">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#071b13">
  <title>Bongo Football TV</title>

  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #07130e;
      color: white;
    }
    header {
      background: #0b281b;
      padding: 20px 15px;
      text-align: center;
      border-bottom: 2px solid #16a05a;
    }
    header h1 {
      margin: 0;
      color: #35df83;
      font-size: 25px;
    }
    header p { margin-bottom: 0; color: #c9d9cf; }
    nav {
      display: flex;
      justify-content: center;
      gap: 10px;
      padding: 12px 5px;
      background: #10251a;
      flex-wrap: wrap;
    }
    nav a {
      color: white;
      text-decoration: none;
      padding: 8px 12px;
      border-radius: 6px;
      background: #19432c;
      font-size: 14px;
    }
    main { padding: 15px; max-width: 750px; margin: auto; }
    .section {
      background: #10251a;
      padding: 16px;
      border-radius: 10px;
      margin-bottom: 16px;
    }
    h2 { color: #35df83; margin-top: 0; }
    input {
      width: 100%;
      padding: 13px;
      border-radius: 6px;
      border: 1px solid #47745a;
      margin: 8px 0;
      font-size: 15px;
    }
    button {
      padding: 12px 16px;
      border: 0;
      border-radius: 6px;
      background: #16a05a;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }
    .video {
      width: 100%;
      aspect-ratio: 16 / 9;
      background: black;
      border-radius: 8px;
      overflow: hidden;
      margin-top: 12px;
    }
    iframe { width: 100%; height: 100%; border: 0; }
    .note { color: #c9d9cf; font-size: 13px; line-height: 1.5; }
    footer {
      text-align: center;
      padding: 20px;
      color: #a9b9ae;
      font-size: 13px;
    }
  </style>
</head>

<body>
  <header>
    <h1>⚽ BONGO FOOTBALL TV</h1>
    <p>Habari za Soka | Live Football | Matokeo</p>
  </header>

  <nav>
    <a href="#home">Home</a>
    <a href="#live">Live</a>
    <a href="#about">Kuhusu</a>
  </nav>

  <main>
    <section class="section" id="home">
      <h2>Karibu Bongo Football TV</h2>
      <p>Fuatilia matangazo ya soka, habari na burudani za michezo.</p>
    </section>

    <section class="section" id="live">
      <h2>🔴 Football Live</h2>
      <p class="note">
        Weka YouTube Video ID ya matangazo rasmi yanayoruhusu kuonyeshwa
        kwenye tovuti nyingine.
      </p>

      <input id="videoId" type="text"
        placeholder="Weka YouTube Video ID hapa">

      <button onclick="playVideo()">Tazama Live</button>

      <div class="video" id="player">
        <p style="text-align:center;padding:30px">
          Video itaonekana hapa.
        </p>
      </div>

      <p id="message" class="note"></p>
      <p>
        <a id="youtubeLink" href="https://www.youtube.com/"
          target="_blank" rel="noopener" style="color:#35df83">
          Fungua YouTube
        </a>
      </p>
    </section>

    <section class="section" id="about">
      <h2>Kuhusu Sisi</h2>
      <p>
        Bongo Football TV ni jukwaa la habari za soka,
        matangazo rasmi, matokeo na taarifa mbalimbali za michezo.
      </p>
    </section>
  </main>

  <footer>
    © 2026 Bongo Football TV. All Rights Reserved.
  </footer>

  <script>
    function playVideo() {
      const id = document.getElementById("videoId").value.trim();
      const message = document.getElementById("message");
      const player = document.getElementById("player");
      const link = document.getElementById("youtubeLink");

      const valid = /^[a-zA-Z0-9_-]{11}$/.test(id);

      if (!valid) {
        message.textContent = "Tafadhali weka YouTube Video ID sahihi yenye herufi 11.";
        return;
      }

      player.innerHTML =
        '<iframe src="https://www.youtube.com/embed/' +
        encodeURIComponent(id) +
        '" title="Bongo Football TV video" allowfullscreen ' +
        'allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"></iframe>';

      link.href = "https://www.youtube.com/watch?v=" + encodeURIComponent(id);
      link.textContent = "Fungua video hii kwenye YouTube";
      message.textContent =
        "Ikiwa video hairuhusu embedding, ifungue moja kwa moja YouTube.";
    }
  </script>
</body>
</html>
