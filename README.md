<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Someone Special</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
            transition: all 0.5s ease;
        }

        body {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            padding: 20px 0;
            color: #333;
            overflow-x: hidden;
        }

        .container {
            width: 95%;
            max-width: 100%;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            padding: 20px;
            text-align: center;
            transform: scale(0.95);
            opacity: 0;
            animation: fadeIn 0.8s forwards;
            margin: 0 auto;
        }

        @keyframes fadeIn {
            to {
                transform: scale(1);
                opacity: 1;
            }
        }

        .hero-image {
            width: 100%;
            border-radius: 15px;
            overflow: hidden;
            margin-bottom: 20px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .hero-image img {
            width: 100%;
            height: auto;
            display: block;
        }

        h1 {
            color: #ff6b6b;
            margin-bottom: 10px;
            font-size: 1.5rem;
        }

        p {
            color: #555;
            line-height: 1.5;
            margin-bottom: 15px;
            font-size: 0.9rem;
        }

        .btn {
            background: linear-gradient(to right, #ff6b6b, #ff8e8e);
            color: white;
            border: none;
            padding: 10px 25px;
            border-radius: 50px;
            font-size: 1rem;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
            transition: all 0.3s ease;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 20px rgba(255, 107, 107, 0.6);
        }

        .btn:active {
            transform: translateY(1px);
        }

        .page {
            display: none;
        }

        .page.active {
            display: block;
        }

        .special-link {
            display: inline-block;
            margin-top: 15px;
            font-size: 0.9rem;
            color: #ff6b6b;
            text-decoration: none;
            font-weight: bold;
            border-bottom: 2px dashed #ff6b6b;
            padding-bottom: 3px;
        }

        .heart {
            color: #ff6b6b;
            font-size: 1.5rem;
            display: inline-block;
            animation: beat 1.5s infinite;
        }
        
        .photo-gallery {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin-top: 20px;
        }
        
        .photo-gallery img {
            width: 45%;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        @keyframes beat {
            0% { transform: scale(1); }
            25% { transform: scale(1.1); }
            40% { transform: scale(1); }
            60% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>
    <!-- Hidden Music Player -->
    <audio id="bgMusic" loop autoplay style="display: none;">
        <source src="your-music-file.mp3" type="audio/mpeg" id="musicSource">
        Your browser does not support the audio element.
    </audio>
    
    <div class="container">
        <!-- Page 1 -->
        <div class="page active" id="page1">
            <div class="hero-image">
                <img src="ciafoto.jpg" alt="Romantic sunset scene with a couple holding hands on a beach with golden light" />
            </div>
            <h1>Untuk Yang Tercinta</h1>
            <p>Hai sayangku, aku punya sesuatu yang spesial untuk kamu hari ini...</p>
            <p>Siap untuk kejutan?</p>
            <button class="btn" onclick="playMusicAndNextPage()">Buka Kejutan <span class="heart">❤️</span></button>
        </div>

        <!-- Page 2 -->
        <div class="page" id="page2">
            <h1>Ini Khusus Untukmu</h1>
            <p>Setiap hari bersamamu adalah hadiah terindah dalam hidupku.</p>
            <p>Klik link di bawah ini untuk melihat sesuatu yang aku persiapkan untukmu:</p>
            <a href="https://example.com/special-gift" class="special-link" target="_blank">Buka Hadiah Spesial</a>
            <p><small style="outline: rgb(0, 0, 0) dotted 3px; outline-offset: 1px;">Ganti link di atas dengan tautan spesial untuk pacarmu</small></p>
            
            <div class="photo-gallery">
                <img src="https://placehold.co/300x400?text=Photo+1" alt="Special moment 1">
                <img src="https://placehold.co/300x400?text=Photo+2" alt="Special moment 2">
                <img src="https://placehold.co/300x400?text=Photo+3" alt="Special moment 3">
                <img src="https://placehold.co/300x400?text=Photo+4" alt="Special moment 4">
            </div>
        </div>
    </div>

    <script>
        // Auto-play when page loads (hidden controls)
        document.addEventListener('DOMContentLoaded', function() {
            const music = document.getElementById('bgMusic');
            music.volume = 0.5; // Set moderate volume
            music.play().catch(e => console.log("Autoplay may be blocked by browser:", e));
        });

        function changeSong(songFile) {
            const music = document.getElementById('bgMusic');
            const source = document.getElementById('musicSource');
            source.src = songFile;
            music.load();
            music.play();
        }

        function playMusicAndNextPage() {
            const music = document.getElementById('bgMusic');
            music.play();
            
            document.getElementById('page1').classList.remove('active');
            document.getElementById('page2').classList.add('active');
            
            // Scroll to top when changing pages
            window.scrollTo(0, 0);
            
            // Change background gradient for page 2
            document.body.style.background = 'linear-gradient(135deg, #a18cd1 0%, #fbc2eb 100%)';
        }
    </script>
</body>
</html>

