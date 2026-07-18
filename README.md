<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Riitiika - Friend Request</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            position: relative;
        }

        /* Floating Hearts Background */
        .heart-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        .heart {
            position: absolute;
            font-size: 2rem;
            animation: float 8s infinite ease-in;
            opacity: 0.8;
        }

        @keyframes float {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(-100vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* Main Container */
        .container {
            position: relative;
            z-index: 10;
            text-align: center;
            background: rgba(255, 255, 255, 0.95);
            padding: 40px 20px;
            border-radius: 30px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 90%;
            backdrop-filter: blur(10px);
            animation: slideIn 0.6s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: scale(0.8);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .title {
            font-size: 2.5rem;
            font-weight: 900;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 30px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
            letter-spacing: 2px;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.05);
            }
        }

        .subtitle {
            font-size: 1.2rem;
            color: #555;
            margin-bottom: 40px;
            font-weight: 600;
        }

        /* Button Container */
        .button-container {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 30px;
        }

        .btn {
            padding: 15px 40px;
            font-size: 1.3rem;
            font-weight: bold;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }

        .btn-yes {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            animation: bounce 2s infinite;
        }

        .btn-yes:hover {
            transform: scale(1.1);
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
        }

        .btn-yes:active {
            transform: scale(0.95);
        }

        @keyframes bounce {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-10px);
            }
        }

        .btn-no {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            position: relative;
        }

        /* Success Message */
        .success-message {
            display: none;
            text-align: center;
            z-index: 15;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 30px 80px rgba(0, 0, 0, 0.3);
            animation: popIn 0.5s ease-out;
        }

        @keyframes popIn {
            from {
                opacity: 0;
                transform: translate(-50%, -50%) scale(0);
            }
            to {
                opacity: 1;
                transform: translate(-50%, -50%) scale(1);
            }
        }

        .success-message.show {
            display: block;
        }

        .success-text {
            font-size: 2rem;
            font-weight: 900;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 20px;
            animation: bounce 1s infinite;
        }

        .dancing-gif {
            font-size: 5rem;
            margin: 20px 0;
            animation: dance 0.6s infinite;
        }

        @keyframes dance {
            0%, 100% {
                transform: rotate(-5deg) scale(1);
            }
            25% {
                transform: rotate(5deg) scale(1.1);
            }
            50% {
                transform: rotate(-5deg) scale(1);
            }
            75% {
                transform: rotate(5deg) scale(1.1);
            }
        }

        /* Graffiti Background */
        .graffiti {
            position: fixed;
            font-size: 3rem;
            font-weight: bold;
            opacity: 0.3;
            transform: rotate(-15deg);
            pointer-events: none;
            z-index: 5;
            animation: graffitiFade 1s ease-in;
        }

        @keyframes graffitiFade {
            from {
                opacity: 0;
                transform: rotate(-15deg) scale(0.5);
            }
            to {
                opacity: 0.3;
                transform: rotate(-15deg) scale(1);
            }
        }

        /* Mobile Responsive */
        @media (max-width: 600px) {
            .title {
                font-size: 1.8rem;
            }

            .subtitle {
                font-size: 1rem;
            }

            .btn {
                padding: 12px 30px;
                font-size: 1.1rem;
            }

            .container {
                padding: 30px 15px;
            }

            .success-text {
                font-size: 1.5rem;
            }

            .dancing-gif {
                font-size: 4rem;
            }
        }

        /* Overlay for success state */
        .overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.4);
            z-index: 12;
        }

        .overlay.show {
            display: block;
        }
    </style>
</head>
<body>
    <!-- Floating Hearts -->
    <div class="heart-container" id="heartContainer"></div>

    <!-- Main Container -->
    <div class="container">
        <h1 class="title">❤️ Riitiika ❤️</h1>
        <p class="subtitle">Will You Be My Friend?</p>

        <div class="button-container">
            <button class="btn btn-yes" id="yesBtn">YES</button>
            <button class="btn btn-no" id="noBtn">NO</button>
        </div>
    </div>

    <!-- Success Message -->
    <div class="overlay" id="overlay"></div>
    <div class="success-message" id="successMessage">
        <div class="success-text">I KNEW YOU WILL ACCEPT IT! 🎉</div>
        <div class="dancing-gif">🕺</div>
        <div class="success-text" style="font-size: 1.5rem;">We're Best Friends Now!</div>
    </div>

    <script>
        // Generate floating hearts
        function generateHearts() {
            const container = document.getElementById('heartContainer');
            const hearts = ['❤️', '💕', '💖', '💗', '💝'];

            for (let i = 0; i < 20; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
                heart.style.left = Math.random() * 100 + '%';
                heart.style.animationDelay = Math.random() * 8 + 's';
                heart.style.animationDuration = (Math.random() * 4 + 8) + 's';
                container.appendChild(heart);

                // Restart animation
                setTimeout(() => {
                    generateHearts();
                }, 12000);
            }
        }

        // Generate graffiti text
        function generateGraffiti() {
            const graffitiBg = document.body;
            const graffiteTexts = ['FRIENDS! 🌟', 'AWESOME!', '✨ YES!', 'YEAH! 🎉', 'COOL 😎', 'AMAZING!'];

            for (let i = 0; i < 8; i++) {
                const graffiti = document.createElement('div');
                graffiti.className = 'graffiti';
                graffiti.textContent = graffiteTexts[Math.floor(Math.random() * graffiteTexts.length)];
                graffiti.style.top = Math.random() * 100 + '%';
                graffiti.style.left = Math.random() * 100 + '%';
                graffiti.style.fontSize = (Math.random() * 3 + 2) + 'rem';
                graffiti.style.color = ['#667eea', '#764ba2', '#f093fb', '#f5576c', '#ff6b6b'][Math.floor(Math.random() * 5)];
                graffiti.style.transform = `rotate(${Math.random() * 40 - 20}deg)`;
                graffiti.style.opacity = Math.random() * 0.4 + 0.1;
                graffitiBg.appendChild(graffiti);
            }
        }

        // NO Button Logic - Move away from cursor/touch
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');

        function moveNoButton(e) {
            const noBtnRect = noBtn.getBoundingClientRect();
            const noBtnCenterX = noBtnRect.left + noBtnRect.width / 2;
            const noBtnCenterY = noBtnRect.top + noBtnRect.height / 2;

            const mouseX = e.clientX || e.touches?.[0]?.clientX;
            const mouseY = e.clientY || e.touches?.[0]?.clientY;

            const distance = Math.hypot(mouseX - noBtnCenterX, mouseY - noBtnCenterY);

            if (distance < 150) {
                const angle = Math.atan2(noBtnCenterY - mouseY, noBtnCenterX - mouseX);
                const newX = noBtnCenterX + Math.cos(angle) * 200 - noBtnRect.width / 2;
                const newY = noBtnCenterY + Math.sin(angle) * 200 - noBtnRect.height / 2;

                // Keep button within viewport
                const boundedX = Math.max(10, Math.min(window.innerWidth - noBtnRect.width - 10, newX));
                const boundedY = Math.max(10, Math.min(window.innerHeight - noBtnRect.height - 10, newY));

                noBtn.style.position = 'fixed';
                noBtn.style.left = boundedX + 'px';
                noBtn.style.top = boundedY + 'px';
            }
        }

        // Prevent clicking NO button
        noBtn.addEventListener('click', (e) => {
            e.preventDefault();
            e.stopPropagation();
            moveNoButton(e);
        });

        // Move NO button on mouse move and touch
        document.addEventListener('mousemove', moveNoButton);
        document.addEventListener('touchmove', moveNoButton);

        // Move NO button on hover
        noBtn.addEventListener('mouseenter', moveNoButton);
        noBtn.addEventListener('touchstart', moveNoButton);

        // YES Button - Show success message
        yesBtn.addEventListener('click', () => {
            document.getElementById('overlay').classList.add('show');
            document.getElementById('successMessage').classList.add('show');
            generateGraffiti();

            // Celebrate with more hearts
            const container = document.getElementById('heartContainer');
            container.innerHTML = '';
            for (let i = 0; i < 50; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.textContent = '❤️';
                heart.style.left = Math.random() * 100 + '%';
                heart.style.fontSize = (Math.random() * 2 + 1) + 'rem';
                heart.style.animationDuration = (Math.random() * 3 + 4) + 's';
                container.appendChild(heart);
            }
        });

        // Initialize
        generateHearts();
    </script>
</body>
</html>
