<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PNK - Perlindungan Nusantara Komunitas</title>
    
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

    <style>
        /* CSS DASAR */
        body, html {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', sans-serif;
            color: white;
            overflow: hidden;
            background: #000;
        }

        /* PERBAIKAN ANIMASI LUAR ANGKASA */
        #space-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, #001220 0%, #000000 100%);
            z-index: -1;
        }

        .star {
            position: absolute;
            background: white;
            border-radius: 50%;
            opacity: 0.8;
            animation: moveStar linear infinite;
        }

        @keyframes moveStar {
            from { transform: translateY(100vh); }
            to { transform: translateY(-10vh); }
        }

        /* Konten */
        section {
            display: none;
            height: 100vh;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            text-align: center;
        }

        section.active { display: flex; }

        .glass-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(15px);
            padding: 30px;
            border-radius: 20px;
            border: 1px solid rgba(0, 210, 255, 0.5);
            width: 85%;
            max-width: 380px;
            box-shadow: 0 0 20px rgba(0, 210, 255, 0.3);
        }

        input, select, textarea {
            width: 100%;
            margin: 10px 0;
            padding: 12px;
            border-radius: 8px;
            border: none;
            background: rgba(0,0,0,0.6);
            color: #00ffcc;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            margin-top: 10px;
            border-radius: 8px;
            border: none;
            background: linear-gradient(45deg, #00d2ff, #3a7bd5);
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }

        button:active { transform: scale(0.95); }

        /* Kartu VIP */
        .vip-card {
            width: 320px;
            height: 180px;
            background: linear-gradient(135deg, #0f0f0f, #2c2c2c);
            border: 2px solid #ffd700;
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            position: relative;
            box-shadow: 0 0 25px gold;
            animation: float 3s ease-in-out infinite;
            text-align: left;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        .wa-biz { background: #128C7E; }
    </style>
</head>
<body>

    <div id="space-container"></div>

    <audio id="clickSound" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio>

    <section id="loginSec" class="active">
        <div class="glass-card">
            <h1 style="color:#00d2ff">PNK TERMINAL</h1>
            <input type="text" placeholder="Username Bebas">
            <input type="password" placeholder="Password Bebas">
            <button onclick="nav('loginSec', 'dashSec')">LOGIN SEKARANG</button>
        </div>
    </section>

    <section id="dashSec">
        <div class="glass-card">
            <h2>MENU PNK</h2>
            <button onclick="pilihKomunitas(1)">KOMUNITAS 1</button>
            <button onclick="pilihKomunitas(2)">KOMUNITAS 2</button>
            <button onclick="window.open('https://www.tiktok.com/@satriaofficial170?_r=1&_t=ZS-95XtmwCfUSG')">TIKTOK OWNER</button>
            <button onclick="window.open('https://whatsapp.com/channel/0029VbCSJzPISTkPirtPBx1O')">SALURAN WA</button>
        </div>
    </section>

    <section id="regisSec">
        <div class="glass-card">
            <h3>BIODATA ANGGOTA</h3>
            <input type="text" id="inNama" placeholder="Nama Lengkap">
            <input type="number" id="inUmur" placeholder="Umur">
            <input type="text" id="inAsal" placeholder="Asal Daerah">
            <button onclick="buatKartu()">SIMPAN DATA</button>
        </div>
    </section>

    <section id="cardSec">
        <div class="vip-card">
            <div style="color:gold; font-weight:bold; border-bottom:1px solid gold">PNK VIP MEMBER</div>
            <p>NAMA: <span id="outNama"></span></p>
            <p>ID: PNK-<span id="outID"></span></p>
            <p>STATUS: <span style="color:#00ffcc">VERIFIED</span></p>
            <div style="position:absolute; bottom:10px; right:15px; font-size:10px; color:cyan">PNK-AI SECURE</div>
        </div>
        <div class="glass-card">
            <button onclick="nav('cardSec', 'dashSec')">DOWNLOAD KARTU</button>
            <div style="display:flex; gap:10px; margin-top:10px">
                <button onclick="join(1)">WA BIASA</button>
                <button class="wa-biz" onclick="join(2)">WA BISNIS</button>
            </div>
        </div>
    </section>

    <script>
        // Generate Bintang Bergerak Secara Otomatis
        const space = document.getElementById('space-container');
        for (let i = 0; i < 150; i++) {
            const star = document.createElement('div');
            star.className = 'star';
            const size = Math.random() * 3 + 'px';
            star.style.width = size;
            star.style.height = size;
            star.style.left = Math.random() * 100 + 'vw';
            star.style.animationDuration = (Math.random() * 3 + 2) + 's';
            star.style.animationDelay = Math.random() * 5 + 's';
            space.appendChild(star);
        }

        const audio = document.getElementById('clickSound');
        let komTerpilih = 1;

        function nav(hide, show) {
            audio.play();
            document.getElementById(hide).classList.remove('active');
            document.getElementById(show).classList.add('active');
        }

        function pilihKomunitas(n) {
            komTerpilih = n;
            nav('dashSec', 'regisSec');
        }

        function buatKartu() {
            const n = document.getElementById('inNama').value;
            if(!n) return alert("Isi nama!");
            
            document.getElementById('outNama').innerText = n;
            document.getElementById('outID').innerText = Math.floor(1000 + Math.random() * 9000);
            nav('regisSec', 'cardSec');
        }

        function join(type) {
            audio.play();
            const link = komTerpilih === 1 ? "https://chat.whatsapp.com/KJQGOzP9OazAF3MbyUFx65" : "https://chat.whatsapp.com/L0tUvAFxcw75l6oasLUjHL";
            window.open(link, '_blank');
        }
    </script>
</body>
</html>
