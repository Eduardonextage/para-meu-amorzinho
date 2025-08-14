# para-meu-amorzinho
é um pagina inteira para meu amor
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para Minha Namorada</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&family=Poppins:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #fff5f7;
            color: #333;
            overflow-x: hidden;
        }
        
        .heart {
            position: absolute;
            pointer-events: none;
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
        }
        
        .photo-frame {
            border: 12px solid #ff9eb5;
            border-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><rect x="0" y="0" width="100" height="100" fill="%23ff9eb5" stroke="%23ff6b8b" stroke-width="5"/><circle cx="20" cy="20" r="5" fill="%23ff6b8b"/><circle cx="80" cy="20" r="5" fill="%23ff6b8b"/><circle cx="20" cy="80" r="5" fill="%23ff6b8b"/><circle cx="80" cy="80" r="5" fill="%23ff6b8b"/></svg>') 20% round;
            box-shadow: 0 10px 20px rgba(255, 105, 140, 0.3);
        }
        
        .music-player {
            background: linear-gradient(135deg, #ff9eb5 0%, #ff6b8b 100%);
            border-radius: 15px;
            box-shadow: 0 8px 15px rgba(255, 105, 140, 0.3);
        }
        
        .kitty-ears::before, .kitty-ears::after {
            content: '';
            position: absolute;
            top: -20px;
            width: 25px;
            height: 30px;
            background-color: white;
            border-radius: 50% 50% 0 0;
            border: 2px solid #333;
        }
        
        .kitty-ears::before {
            left: 15px;
            transform: rotate(-30deg);
        }
        
        .kitty-ears::after {
            right: 15px;
            transform: rotate(30deg);
        }
        
        .message-box {
            background: linear-gradient(to bottom right, #fff, #ffe6eb);
            border-left: 5px solid #ff6b8b;
            border-radius: 10px;
            box-shadow: inset 0 0 10px rgba(255, 105, 140, 0.1);
        }
        
        .btn-pink {
            background: linear-gradient(135deg, #ff9eb5 0%, #ff6b8b 100%);
            transition: all 0.3s ease;
            box-shadow: 0 4px 6px rgba(255, 105, 140, 0.2);
        }
        
        .btn-pink:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(255, 105, 140, 0.3);
        }
        
        .ribbon {
            position: absolute;
            top: 0;
            right: 0;
            width: 150px;
            height: 150px;
            overflow: hidden;
            z-index: 10;
        }
        
        .ribbon-content {
            position: absolute;
            display: block;
            width: 225px;
            padding: 15px 0;
            background-color: #ff6b8b;
            box-shadow: 0 5px 10px rgba(0,0,0,.1);
            color: #fff;
            font-size: 13px;
            text-align: center;
            right: -25px;
            top: 30px;
            transform: rotate(45deg);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .handwriting {
            font-family: 'Dancing Script', cursive;
        }
        
        .progress-container {
            width: 100%;
            height: 6px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 3px;
            margin-top: 10px;
        }
        
        .progress-bar {
            height: 100%;
            background: white;
            border-radius: 3px;
            width: 0%;
            transition: width 0.1s linear;
        }
        
        .photo-gallery img {
            transition: transform 0.3s ease;
        }
        
        .photo-gallery img:hover {
            transform: scale(1.05);
        }
        
        .floating-btn {
            animation: floatBtn 3s ease-in-out infinite;
        }
        
        @keyframes floatBtn {
            0% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0); }
        }
        
        .polaroid-effect {
            background: white;
            padding: 15px 15px 40px 15px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            transform: rotate(-2deg);
            transition: transform 0.3s ease;
        }
        
        .polaroid-effect:hover {
            transform: rotate(0deg) scale(1.05);
        }
        
        .polaroid-effect:nth-child(even) {
            transform: rotate(2deg);
        }
        
        .polaroid-effect:nth-child(even):hover {
            transform: rotate(0deg) scale(1.05);
        }
    </style>
</head>
<body class="min-h-screen relative">
    <!-- Floating hearts -->
    <div id="hearts-container"></div>
    
    <!-- Ribbon -->
    <div class="ribbon">
        <span class="ribbon-content">Para Minha Namorada</span>
    </div>

    <div class="container mx-auto px-4 py-12 max-w-6xl">
        <!-- Header with Hello Kitty theme -->
        <header class="text-center mb-12 relative">
            <div class="inline-block relative kitty-ears">
                <h1 class="text-4xl md:text-5xl font-bold text-pink-600 mb-2 bg-white px-6 py-3 rounded-full shadow-lg">
                    <i class="fas fa-heart text-red-400 mr-2"></i> Para Você <i class="fas fa-heart text-red-400 ml-2"></i>
                </h1>
            </div>
            <p class="text-lg text-pink-500 mt-4">Um presente especial cheio de amor e carinho</p>
            
            <!-- Animated floating button to scroll down -->
            <button onclick="scrollToContent()" class="mt-8 bg-white text-pink-600 w-12 h-12 rounded-full flex items-center justify-center mx-auto shadow-lg floating-btn">
                <i class="fas fa-chevron-down text-xl"></i>
            </button>
        </header>
        
        <!-- Countdown to anniversary -->
        <div class="bg-white rounded-xl p-6 shadow-lg mb-8 text-center">
            <h2 class="text-2xl font-bold text-pink-600 mb-2">
                <i class="fas fa-calendar-heart mr-2"></i> Contagem Regressiva
            </h2>
            <p class="text-gray-600 mb-4">Faltam apenas...</p>
            <div class="grid grid-cols-4 gap-2 max-w-md mx-auto">
                <div class="bg-pink-100 rounded-lg p-3">
                    <div class="text-2xl font-bold text-pink-600" id="countdown-days">00</div>
                    <div class="text-xs text-pink-500">Dias</div>
                </div>
                <div class="bg-pink-100 rounded-lg p-3">
                    <div class="text-2xl font-bold text-pink-600" id="countdown-hours">00</div>
                    <div class="text-xs text-pink-500">Horas</div>
                </div>
                <div class="bg-pink-100 rounded-lg p-3">
                    <div class="text-2xl font-bold text-pink-600" id="countdown-minutes">00</div>
                    <div class="text-xs text-pink-500">Minutos</div>
                </div>
                <div class="bg-pink-100 rounded-lg p-3">
                    <div class="text-2xl font-bold text-pink-600" id="countdown-seconds">00</div>
                    <div class="text-xs text-pink-500">Segundos</div>
                </div>
            </div>
            <p class="text-pink-500 mt-4 font-medium" id="anniversary-text"></p>
        </div>

        <!-- Main content -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8" id="main-content">
            <!-- Photo upload section -->
            <div class="bg-white rounded-xl p-6 shadow-lg transform hover:-translate-y-1 transition-transform duration-300">
                <h2 class="text-2xl font-bold text-pink-600 mb-4 flex items-center">
                    <i class="fas fa-camera-retro mr-2"></i> Nossa Foto Especial
                </h2>
                <div class="photo-frame rounded-lg overflow-hidden mb-4 h-64 flex items-center justify-center bg-gray-100 relative">
                    <img id="displayed-photo" src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Nossa foto" class="w-full h-full object-cover cursor-pointer">
                    <input type="file" id="photo-upload" accept="image/*" class="hidden">
                </div>
                <button onclick="document.getElementById('photo-upload').click()" class="btn-pink text-white font-medium py-3 px-4 rounded-lg w-full flex items-center justify-center">
                    <i class="fas fa-upload mr-2"></i> Escolher Foto
                </button>
            </div>
            
            <!-- Music player -->
            <div class="bg-white rounded-xl p-6 shadow-lg transform hover:-translate-y-1 transition-transform duration-300">
                <h2 class="text-2xl font-bold text-pink-600 mb-4 flex items-center">
                    <i class="fas fa-music mr-2"></i> Nossa Música
                </h2>
                <div class="music-player p-4 mb-4">
                    <div class="flex items-center mb-4">
                        <div class="w-16 h-16 bg-pink-200 rounded-full flex items-center justify-center mr-4 shadow-inner">
                            <i class="fas fa-headphones text-pink-600 text-2xl"></i>
                        </div>
                        <div>
                            <h3 id="song-title" class="font-bold text-white">Perfect</h3>
                            <p id="song-artist" class="text-pink-100 text-sm">Ed Sheeran</p>
                        </div>
                    </div>
                    <div class="progress-container">
                        <div class="progress-bar" id="progress-bar"></div>
                    </div>
                    <div class="flex items-center justify-between mt-4">
                        <button id="play-btn" class="bg-white text-pink-600 w-10 h-10 rounded-full flex items-center justify-center shadow-md hover:shadow-lg transition-shadow">
                            <i class="fas fa-play"></i>
                        </button>
                        <div class="text-white text-sm" id="current-time">0:00</div>
                        <div class="text-white text-sm" id="duration">0:00</div>
                        <input type="file" id="music-upload" accept="audio/*" class="hidden">
                        <button onclick="document.getElementById('music-upload').click()" class="bg-white text-pink-600 text-sm font-medium py-2 px-4 rounded-lg shadow-md hover:shadow-lg transition-shadow">
                            <i class="fas fa-upload mr-2"></i> Escolher
                        </button>
                    </div>
                    <audio id="audio-player"></audio>
                </div>
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-2">Ou selecione uma das nossas sugestões:</p>
                    <div class="grid grid-cols-3 gap-2">
                        <button onclick="selectSong('Perfect', 'Ed Sheeran', 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3')" class="bg-pink-100 hover:bg-pink-200 text-pink-700 text-xs py-2 px-2 rounded shadow-sm transition-colors">
                            Perfect
                        </button>
                        <button onclick="selectSong('Thinking Out Loud', 'Ed Sheeran', 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3')" class="bg-pink-100 hover:bg-pink-200 text-pink-700 text-xs py-2 px-2 rounded shadow-sm transition-colors">
                            Thinking Out Loud
                        </button>
                        <button onclick="selectSong('All of Me', 'John Legend', 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3')" class="bg-pink-100 hover:bg-pink-200 text-pink-700 text-xs py-2 px-2 rounded shadow-sm transition-colors">
                            All of Me
                        </button>
                    </div>
                </div>
            </div>
            
            <!-- Message section -->
            <div class="md:col-span-2 bg-white rounded-xl p-6 shadow-lg transform hover:-translate-y-1 transition-transform duration-300">
                <h2 class="text-2xl font-bold text-pink-600 mb-4 flex items-center">
                    <i class="fas fa-envelope mr-2"></i> Mensagem Especial
                </h2>
                <div class="message-box rounded-lg p-4 mb-4">
                    <textarea id="love-message" class="w-full h-40 p-3 focus:outline-none resize-none bg-transparent" placeholder="Escreva aqui uma mensagem especial para ela...">Querida,

Neste momento quero te dizer o quanto você é especial para mim. Cada dia ao seu lado é um presente que eu agradeço.

Com todo meu amor,
Seu namorado</textarea>
                </div>
                <div class="flex justify-between items-center">
                    <div class="flex space-x-2">
                        <button onclick="addHeart()" class="bg-pink-100 hover:bg-pink-200 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center shadow-sm transition-colors">
                            <i class="fas fa-heart"></i>
                        </button>
                        <button onclick="addKitty()" class="bg-pink-100 hover:bg-pink-200 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center shadow-sm transition-colors">
                            <i class="fas fa-cat"></i>
                        </button>
                        <button onclick="addKiss()" class="bg-pink-100 hover:bg-pink-200 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center shadow-sm transition-colors">
                            <i class="fas fa-kiss-wink-heart"></i>
                        </button>
                    </div>
                    <button onclick="saveMessage()" class="btn-pink text-white font-medium py-3 px-6 rounded-lg flex items-center">
                        <i class="fas fa-save mr-2"></i> Salvar Mensagem
                    </button>
                </div>
            </div>
            
            <!-- Gallery -->
            <div class="md:col-span-2 bg-white rounded-xl p-6 shadow-lg transform hover:-translate-y-1 transition-transform duration-300">
                <h2 class="text-2xl font-bold text-pink-600 mb-4 flex items-center">
                    <i class="fas fa-images mr-2"></i> Nosso Álbum de Memórias
                </h2>
                <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4 photo-gallery" id="photo-gallery">
                    <!-- Sample photos -->
                    <div class="polaroid-effect">
                        <img src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" class="w-full h-32 object-cover mb-2">
                        <p class="text-center text-xs text-gray-600">Nosso primeiro dia</p>
                    </div>
                    <div class="polaroid-effect">
                        <img src="https://images.unsplash.com/photo-1529333166437-7750a6dd5a70?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" class="w-full h-32 object-cover mb-2">
                        <p class="text-center text-xs text-gray-600">Passeio no parque</p>
                    </div>
                    <div class="polaroid-effect">
                        <img src="https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" class="w-full h-32 object-cover mb-2">
                        <p class="text-center text-xs text-gray-600">Noite especial</p>
                    </div>
                    <div class="polaroid-effect">
                        <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" class="w-full h-32 object-cover mb-2">
                        <p class="text-center text-xs text-gray-600">Seu sorriso</p>
                    </div>
                    <!-- Photos will be added here -->
                </div>
                <input type="file" id="gallery-upload" accept="image/*" multiple class="hidden">
                <button onclick="document.getElementById('gallery-upload').click()" class="btn-pink text-white font-medium py-3 px-4 rounded-lg w-full mt-6 flex items-center justify-center">
                    <i class="fas fa-plus mr-2"></i> Adicionar Fotos ao Álbum
                </button>
            </div>
            
            <!-- Love Letter -->
            <div class="md:col-span-2 bg-white rounded-xl p-6 shadow-lg transform hover:-translate-y-1 transition-transform duration-300">
                <h2 class="text-2xl font-bold text-pink-600 mb-4 flex items-center">
                    <i class="fas fa-heart mr-2"></i> Carta de Amor
                </h2>
                <div class="bg-pink-50 p-6 rounded-lg border border-pink-100">
                    <div class="handwriting text-lg text-gray-700 leading-relaxed">
                        <p class="mb-4">Minha querida,</p>
                        <p class="mb-4">Escrevo esta carta para expressar o que sinto por você, pois às palavras faladas não são suficientes para demonstrar a intensidade do meu amor.</p>
                        <p class="mb-4">Desde o momento em que te conheci, minha vida ganhou novas cores. Seu sorriso ilumina meus dias e sua presença aquece meu coração.</p>
                        <p class="mb-4">Amo a forma como você me entende sem precisar de palavras, como transforma os dias comuns em momentos especiais, e como me faz sentir amado todos os dias.</p>
                        <p class="mb-4">Prometo estar ao seu lado nos bons e maus momentos, compartilhando risadas, sonhos e até mesmo as lágrimas. Você é a pessoa mais especial da minha vida.</p>
                        <p class="text-right">Com todo meu amor,<br><span class="text-pink-600 font-bold">Seu namorado</span></p>
                    </div>
                    <button onclick="printLetter()" class="btn-pink text-white font-medium py-2 px-4 rounded-lg mt-4">
                        <i class="fas fa-print mr-2"></i> Imprimir Carta
                    </button>
                </div>
            </div>
        </div>
        
        <!-- Footer with Hello Kitty -->
        <footer class="text-center mt-12 mb-6">
            <div class="inline-block relative mb-4">
                <div class="bg-white rounded-full w-16 h-16 mx-auto flex items-center justify-center shadow-lg transform hover:scale-110 transition-transform">
                    <i class="fas fa-heart text-red-400 text-3xl"></i>
                </div>
            </div>
            <p class="text-pink-500">Feito com <i class="fas fa-heart text-red-400"></i> especialmente para você</p>
            <p class="text-sm text-gray-400 mt-2">© <span id="current-year"></span> - Todos os direitos reservados</p>
        </footer>
    </div>

    <script>
        // Create floating hearts
        function createHearts() {
            const container = document.getElementById('hearts-container');
            const colors = ['#ff6b8b', '#ff9eb5', '#ffb3c6', '#ffcad4'];
            
            for (let i = 0; i < 20; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.innerHTML = '<i class="fas fa-heart"></i>';
                heart.style.color = colors[Math.floor(Math.random() * colors.length)];
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.top = Math.random() * 100 + 'vh';
                heart.style.fontSize = (Math.random() * 20 + 10) + 'px';
                heart.style.animationDuration = (Math.random() * 5 + 5) + 's';
                heart.style.animationDelay = (Math.random() * 5) + 's';
                container.appendChild(heart);
            }
        }
        
        // Photo upload
        document.getElementById('photo-upload').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    document.getElementById('displayed-photo').src = event.target.result;
                    
                    // Add to gallery
                    addToGallery(event.target.result, "Nova foto");
                }
                reader.readAsDataURL(file);
            }
        });
        
        // Gallery upload
        document.getElementById('gallery-upload').addEventListener('change', function(e) {
            const files = e.target.files;
            if (files) {
                for (let i = 0; i < files.length; i++) {
                    const reader = new FileReader();
                    reader.onload = function(event) {
                        addToGallery(event.target.result, files[i].name.replace(/\.[^/.]+$/, ""));
                    }
                    reader.readAsDataURL(files[i]);
                }
            }
        });
        
        // Add photo to gallery
        function addToGallery(imageSrc, caption = "Nova foto") {
            const gallery = document.getElementById('photo-gallery');
            const photoDiv = document.createElement('div');
            photoDiv.className = 'polaroid-effect';
            photoDiv.innerHTML = `
                <img src="${imageSrc}" class="w-full h-32 object-cover mb-2">
                <p class="text-center text-xs text-gray-600">${caption}</p>
                <button class="absolute top-2 right-2 bg-white text-pink-600 w-6 h-6 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity shadow">
                    <i class="fas fa-times text-xs"></i>
                </button>
            `;
            gallery.appendChild(photoDiv);
            
            // Add delete functionality
            photoDiv.querySelector('button').addEventListener('click', function() {
                photoDiv.remove();
            });
        }
        
        // Music player functionality
        const audioPlayer = document.getElementById('audio-player');
        const playBtn = document.getElementById('play-btn');
        const progressBar = document.getElementById('progress-bar');
        const currentTimeEl = document.getElementById('current-time');
        const durationEl = document.getElementById('duration');
        let isPlaying = false;
        
        // Set initial song
        selectSong('Perfect', 'Ed Sheeran', 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3');
        
        // Update progress bar
        audioPlayer.addEventListener('timeupdate', updateProgress);
        
        function updateProgress(e) {
            const { duration, currentTime } = e.srcElement;
            const progressPercent = (currentTime / duration) * 100;
            progressBar.style.width = `${progressPercent}%`;
            
            // Update time display
            currentTimeEl.textContent = formatTime(currentTime);
            if (duration) {
                durationEl.textContent = formatTime(duration);
            }
        }
        
        function formatTime(seconds) {
            const minutes = Math.floor(seconds / 60);
            const secs = Math.floor(seconds % 60);
            return `${minutes}:${secs < 10 ? '0' : ''}${secs}`;
        }
        
        playBtn.addEventListener('click', function() {
            if (audioPlayer.src) {
                if (isPlaying) {
                    audioPlayer.pause();
                    playBtn.innerHTML = '<i class="fas fa-play"></i>';
                } else {
                    audioPlayer.play();
                    playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                }
                isPlaying = !isPlaying;
            }
        });
        
        // Music upload
        document.getElementById('music-upload').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    audioPlayer.src = event.target.result;
                    document.getElementById('song-title').textContent = file.name.replace(/\.[^/.]+$/, "");
                    document.getElementById('song-artist').textContent = "Arquivo local";
                    
                    // Auto-play
                    audioPlayer.play();
                    playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                    isPlaying = true;
                }
                reader.readAsDataURL(file);
            }
        });
        
        // Select predefined song
        function selectSong(title, artist, url) {
            document.getElementById('song-title').textContent = title;
            document.getElementById('song-artist').textContent = artist;
            audioPlayer.src = url;
            
            // Auto-play
            audioPlayer.play();
            playBtn.innerHTML = '<i class="fas fa-pause"></i>';
            isPlaying = true;
        }
        
        // Add heart emoji to message
        function addHeart() {
            const messageBox = document.getElementById('love-message');
            messageBox.value += '  ❤️';
            messageBox.focus();
        }
        
        // Add Hello Kitty emoji to message
        function addKitty() {
            const messageBox = document.getElementById('love-message');
            messageBox.value += '  🐱';
            messageBox.focus();
        }
        
        // Add kiss emoji to message
        function addKiss() {
            const messageBox = document.getElementById('love-message');
            messageBox.value += ' 😘';
            messageBox.focus();
        }
        
        // Save message
        function saveMessage() {
            const message = document.getElementById('love-message').value;
            localStorage.setItem('loveMessage', message);
            
            // Show notification
            showNotification('Mensagem salva com sucesso!', 'success');
        }
        
        // Load saved message
        function loadMessage() {
            const savedMessage = localStorage.getItem('loveMessage');
            if (savedMessage) {
                document.getElementById('love-message').value = savedMessage;
            }
        }
        
        // Countdown to anniversary (set your anniversary date here)
        function updateCountdown() {
            // Set your anniversary date (YYYY, MM-1, DD)
            const anniversaryDate = new Date(2024, 11, 25); // December 25, 2024
            const now = new Date();
            
            // If anniversary has passed this year, set for next year
            if (now > anniversaryDate) {
                anniversaryDate.setFullYear(now.getFullYear() + 1);
            }
            
            const diff = anniversaryDate - now;
            
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((diff % (1000 * 60)) / 1000);
            
            document.getElementById('countdown-days').textContent = days.toString().padStart(2, '0');
            document.getElementById('countdown-hours').textContent = hours.toString().padStart(2, '0');
            document.getElementById('countdown-minutes').textContent = minutes.toString().padStart(2, '0');
            document.getElementById('countdown-seconds').textContent = seconds.toString().padStart(2, '0');
            
            // Update anniversary text
            const options = { year: 'numeric', month: 'long', day: 'numeric' };
            document.getElementById('anniversary-text').textContent = `Nosso próximo aniversário: ${anniversaryDate.toLocaleDateString('pt-BR', options)}`;
        }
        
        // Show notification
        function showNotification(message, type = 'info') {
            const notification = document.createElement('div');
            notification.className = `fixed bottom-4 right-4 bg-white border-l-4 ${type === 'success' ? 'border-green-500' : 'border-blue-500'} p-4 rounded shadow-lg flex items-center transform translate-x-full transition-transform`;
            notification.innerHTML = `
                <i class="fas ${type === 'success' ? 'fa-check-circle text-green-500' : 'fa-info-circle text-blue-500'} mr-2"></i>
                <span>${message}</span>
            `;
            
            document.body.appendChild(notification);
            
            // Show notification
            setTimeout(() => {
                notification.classList.remove('translate-x-full');
                notification.classList.add('translate-x-0');
            }, 10);
            
            // Hide after 3 seconds
            setTimeout(() => {
                notification.classList.remove('translate-x-0');
                notification.classList.add('translate-x-full');
                
                // Remove after animation
                setTimeout(() => {
                    notification.remove();
                }, 300);
            }, 3000);
        }
        
        // Print love letter
        function printLetter() {
            const printContent = document.querySelector('.handwriting').parentElement.innerHTML;
            const originalContent = document.body.innerHTML;
            
            document.body.innerHTML = `
                <div style="padding: 40px; max-width: 800px; margin: 0 auto; font-family: 'Dancing Script', cursive; font-size: 18px;">
                    ${printContent}
                </div>
            `;
            
            window.print();
            document.body.innerHTML = originalContent;
            window.location.reload();
        }
        
        // Scroll to main content
        function scrollToContent() {
            document.getElementById('main-content').scrollIntoView({
                behavior: 'smooth'
            });
        }
        
        // Initialize
        window.onload = function() {
            createHearts();
            loadMessage();
            updateCountdown();
            setInterval(updateCountdown, 1000);
            
            // Set current year in footer
            document.getElementById('current-year').textContent = new Date().getFullYear();
        };
    </script>
</body>
</html>
