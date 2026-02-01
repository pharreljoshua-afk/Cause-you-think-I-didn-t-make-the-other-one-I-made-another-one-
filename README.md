<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#1e3799">
    <title>Ashlyn 💙 My Love</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>💙</text></svg>">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(135deg, #0c2461, #1e3799, #4a69bd);
            min-height: 100vh;
            min-height: -webkit-fill-available;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            color: white;
            position: relative;
            touch-action: manipulation;
            padding: 20px;
        }

        html {
            height: -webkit-fill-available;
        }

        .container {
            text-align: center;
            padding: 30px 25px;
            background-color: rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-radius: 30px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.4);
            position: relative;
            z-index: 10;
            max-width: 500px;
            width: 100%;
            border: 2px solid rgba(255, 255, 255, 0.15);
            margin: 10px 0 30px 0;
        }

        .main-title {
            font-family: 'Dancing Script', cursive;
            font-size: 3.2rem;
            margin-bottom: 25px;
            color: #ffffff;
            text-shadow: 0 0 15px rgba(255, 255, 255, 0.7);
            line-height: 1.2;
        }

        .ashlyn-name {
            color: #74b9ff;
            text-shadow: 0 0 15px #74b9ff;
            display: block;
            font-size: 3.8rem;
            margin: 10px 0;
            animation: nameGlow 2s infinite alternate;
        }

        @keyframes nameGlow {
            0% { text-shadow: 0 0 10px #74b9ff; }
            100% { text-shadow: 0 0 25px #74b9ff, 0 0 35px #74b9ff; }
        }

        .heart-container {
            font-size: 2.8rem;
            margin: 25px 0;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
        }

        .heart {
            color: #74b9ff;
            animation: heartbeat 1.8s infinite;
            text-shadow: 0 0 10px rgba(116, 185, 255, 0.7);
            display: inline-block;
        }

        .heart:nth-child(2) { animation-delay: 0.2s; color: #a29bfe; }
        .heart:nth-child(3) { animation-delay: 0.4s; color: #ff7675; }
        .heart:nth-child(4) { animation-delay: 0.6s; color: #55efc4; }

        @keyframes heartbeat {
            0% { transform: scale(1); }
            10% { transform: scale(1.2); }
            20% { transform: scale(1); }
            30% { transform: scale(1.3); }
            50% { transform: scale(1); }
            100% { transform: scale(1); }
        }

        .message-box {
            font-size: 1.5rem;
            line-height: 1.6;
            margin: 30px 0;
            color: #dfe6e9;
            font-weight: 300;
            background: rgba(0, 0, 0, 0.2);
            padding: 25px 20px;
            border-radius: 20px;
            border-left: 4px solid #74b9ff;
            text-align: left;
        }

        .floating-words {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin: 30px 0;
        }

        .floating-word {
            padding: 15px 20px;
            background: rgba(116, 185, 255, 0.25);
            border-radius: 15px;
            border: 1.5px solid rgba(116, 185, 255, 0.4);
            font-size: 1.3rem;
            font-weight: 500;
            animation: floatWord 5s ease-in-out infinite;
        }

        @keyframes floatWord {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(2deg); }
        }

        .love-quote {
            font-style: italic;
            font-size: 1.3rem;
            color: #dfe6e9;
            margin-top: 30px;
            padding: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.15);
            border-bottom: 1px solid rgba(255, 255, 255, 0.15);
            line-height: 1.5;
        }

        .forever {
            margin-top: 25px;
            font-size: 1.4rem;
            color: #a29bfe;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
        }

        .footer {
            margin-top: 30px;
            color: rgba(255, 255, 255, 0.7);
            font-size: 1rem;
            text-align: center;
            padding: 0 15px;
        }

        /* Moving background elements */
        .floating-hearts {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 1;
            pointer-events: none;
        }

        .floating-heart {
            position: absolute;
            font-size: 1.8rem;
            color: rgba(116, 185, 255, 0.3);
            animation: floatHeart linear infinite;
            opacity: 0;
        }

        @keyframes floatHeart {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.5;
            }
            90% {
                opacity: 0.5;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* Share button for iPhone */
        .share-btn {
            margin-top: 25px;
            padding: 18px 35px;
            background: linear-gradient(to right, #74b9ff, #0984e3);
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 1.3rem;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            box-shadow: 0 8px 20px rgba(116, 185, 255, 0.4);
            transition: transform 0.2s;
        }

        .share-btn:active {
            transform: scale(0.95);
        }

        /* iOS specific styles */
        @supports (-webkit-touch-callout: none) {
            .container {
                padding: 35px 25px;
            }
            
            .message-box {
                font-size: 1.4rem;
            }
        }

        /* Hide scrollbar */
        ::-webkit-scrollbar {
            display: none;
        }

        /* Safe area padding for iPhone X and newer */
        @supports (padding: max(0px)) {
            body {
                padding-left: max(20px, env(safe-area-inset-left));
                padding-right: max(20px, env(safe-area-inset-right));
                padding-top: max(20px, env(safe-area-inset-top));
                padding-bottom: max(20px, env(safe-area-inset-bottom));
            }
        }

        /* Responsive adjustments */
        @media (max-width: 380px) {
            .main-title {
                font-size: 2.8rem;
            }
            
            .ashlyn-name {
                font-size: 3.2rem;
            }
            
            .message-box {
                font-size: 1.3rem;
                padding: 20px 15px;
            }
            
            .floating-word {
                font-size: 1.2rem;
                padding: 12px 16px;
            }
        }

        /* Landscape mode */
        @media (max-height: 600px) and (orientation: landscape) {
            .container {
                padding: 20px;
                margin: 5px 0 15px 0;
            }
            
            .main-title {
                font-size: 2.5rem;
                margin-bottom: 15px;
            }
            
            .ashlyn-name {
                font-size: 2.8rem;
            }
            
            .message-box {
                margin: 15px 0;
                padding: 15px;
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Floating hearts background -->
    <div class="floating-hearts" id="floatingHearts"></div>
    
    <!-- Main content -->
    <div class="container">
        <div class="heart-container">
            <div class="heart">💙</div>
            <div class="heart">💕</div>
            <div class="heart">💖</div>
            <div class="heart">✨</div>
        </div>
        
        <h1 class="main-title">
            <span class="ashlyn-name">Ashlyn</span>
            is the Love of My Life
        </h1>
        
        <div class="heart-container">
            <div class="heart">🌹</div>
            <div class="heart">⭐</div>
            <div class="heart">💫</div>
            <div class="heart">🌹</div>
        </div>
        
        <div class="message-box">
            My dearest Ashlyn,<br><br>
            Every day with you is a beautiful adventure. Your smile lights up my world, your love gives me strength, and your presence makes everything better. You are my everything.
        </div>
        
        <div class="floating-words">
            <div class="floating-word" style="animation-delay: 0s;">My Sunshine ☀️</div>
            <div class="floating-word" style="animation-delay: 1s;">My Angel 👼</div>
            <div class="floating-word" style="animation-delay: 2s;">My Forever 💍</div>
        </div>
        
        <div class="love-quote">
            "I saw that you were perfect, and so I loved you. Then I saw that you were not perfect and I loved you even more." 
            <br>- Angelita Lim
        </div>
        
        <div class="forever">
            <i class="fas fa-infinity"></i>
            <span>For all eternity</span>
        </div>
        
        <!-- iPhone Share Button -->
        <button class="share-btn" id="shareBtn">
            <i class="fas fa-heart"></i>
            Share This Love
        </button>
    </div>
    
    <div class="footer">
        Made with endless love for the most amazing person in the world 💙
        <br><br>
        <small>Tap hearts to see them glow!</small>
    </div>

    <script>
        // Create floating hearts in background
        const floatingHearts = document.getElementById('floatingHearts');
        
        function createFloatingHeart() {
            const heart = document.createElement('div');
            heart.className = 'floating-heart';
            
            // Random heart character
            const hearts = ['💙', '💕', '💖', '💘', '💓', '💗', '💞'];
            heart.innerHTML = hearts[Math.floor(Math.random() * hearts.length)];
            
            // Random position and animation
            const left = Math.random() * 100;
            const duration = Math.random() * 15 + 10;
            const delay = Math.random() * 5;
            const fontSize = Math.random() * 1.5 + 1.2;
            const colorValue = Math.floor(Math.random() * 100 + 100);
            
            heart.style.left = `${left}vw`;
            heart.style.animationDuration = `${duration}s`;
            heart.style.animationDelay = `${delay}s`;
            heart.style.fontSize = `${fontSize}rem`;
            heart.style.color = `rgba(${colorValue - 50}, ${colorValue}, 255, 0.4)`;
            
            floatingHearts.appendChild(heart);
            
            // Remove after animation
            setTimeout(() => {
                if (heart.parentNode) {
                    heart.parentNode.removeChild(heart);
                }
            }, (duration + delay) * 1000);
        }
        
        // Create initial hearts
        for (let i = 0; i < 12; i++) {
            setTimeout(() => createFloatingHeart(), i * 500);
        }
        
        // Continue creating hearts
        setInterval(createFloatingHeart, 1500);
        
        // Make floating words have unique animations
        const floatingWords = document.querySelectorAll('.floating-word');
        floatingWords.forEach((word, index) => {
            // Create unique animation for each word
            const style = document.createElement('style');
            const floatHeight = Math.random() * 15 + 10;
            const rotation = Math.random() * 5 - 2.5;
            
            style.textContent = `
                @keyframes floatWord${index} {
                    0%, 100% { 
                        transform: translateY(0) rotate(${rotation}deg); 
                    }
                    50% { 
                        transform: translateY(-${floatHeight}px) rotate(${rotation + 3}deg); 
                    }
                }
            `;
            document.head.appendChild(style);
            
            word.style.animation = `floatWord${index} ${Math.random() * 3 + 4}s ease-in-out infinite`;
            
            // Add tap interaction
            word.addEventListener('click', function() {
                this.style.transform = 'scale(1.2)';
                this.style.transition = 'transform 0.2s';
                this.style.background = 'rgba(116, 185, 255, 0.4)';
                
                setTimeout(() => {
                    this.style.transform = '';
                    this.style.background = '';
                }, 300);
            });
        });
        
        // Make hearts interactive
        const hearts = document.querySelectorAll('.heart');
        hearts.forEach(heart => {
            heart.addEventListener('click', function() {
                const originalColor = this.style.color;
                const originalTransform = this.style.transform;
                
                // Make heart glow and grow
                this.style.transform = 'scale(1.5)';
                this.style.textShadow = '0 0 20px rgba(255, 255, 255, 0.9)';
                this.style.transition = 'all 0.3s';
                
                // Create a mini heart explosion
                createHeartExplosion(this.getBoundingClientRect().left + 15, this.getBoundingClientRect().top + 15);
                
                // Reset after animation
                setTimeout(() => {
                    this.style.transform = originalTransform;
                    this.style.textShadow = '';
                }, 500);
            });
        });
        
        // Create heart explosion effect
        function createHeartExplosion(x, y) {
            for (let i = 0; i < 5; i++) {
                setTimeout(() => {
                    const explosionHeart = document.createElement('div');
                    explosionHeart.innerHTML = '💙';
                    explosionHeart.style.position = 'fixed';
                    explosionHeart.style.left = `${x}px`;
                    explosionHeart.style.top = `${y}px`;
                    explosionHeart.style.fontSize = '1.5rem';
                    explosionHeart.style.zIndex = '100';
                    explosionHeart.style.pointerEvents = 'none';
                    explosionHeart.style.opacity = '1';
                    explosionHeart.style.transition = 'all 0.8s';
                    
                    document.body.appendChild(explosionHeart);
                    
                    // Random direction
                    const angle = Math.random() * Math.PI * 2;
                    const distance = Math.random() * 60 + 40;
                    const targetX = Math.cos(angle) * distance;
                    const targetY = Math.sin(angle) * distance;
                    
                    // Animate
                    setTimeout(() => {
                        explosionHeart.style.transform = `translate(${targetX}px, ${targetY}px)`;
                        explosionHeart.style.opacity = '0';
                    }, 10);
                    
                    // Remove after animation
                    setTimeout(() => {
                        if (explosionHeart.parentNode) {
                            explosionHeart.parentNode.removeChild(explosionHeart);
                        }
                    }, 1000);
                }, i * 100);
            }
        }
        
        // iPhone Share functionality
        const shareBtn = document.getElementById('shareBtn');
        shareBtn.addEventListener('click', function() {
            const shareText = "Ashlyn is the love of my life! 💙 Check out this beautiful message I made for her!";
            const shareUrl = window.location.href;
            
            if (navigator.share) {
                // Use Web Share API on iOS
                navigator.share({
                    title: 'For Ashlyn 💙',
                    text: shareText,
                    url: shareUrl
                })
                .then(() => {
                    // Success feedback
                    shareBtn.innerHTML = '<i class="fas fa-check"></i> Shared!';
                    shareBtn.style.background = 'linear-gradient(to right, #00b894, #55efc4)';
                    
                    setTimeout(() => {
                        shareBtn.innerHTML = '<i class="fas fa-heart"></i> Share This Love';
                        shareBtn.style.background = '';
                    }, 2000);
                })
                .catch(err => {
                    console.log('Error sharing:', err);
                    copyToClipboard();
                });
            } else {
                // Fallback: copy to clipboard
                copyToClipboard();
            }
        });
        
        function copyToClipboard() {
            const text = "Check out this beautiful message for Ashlyn: " + window.location.href;
            navigator.clipboard.writeText(text)
                .then(() => {
                    shareBtn.innerHTML = '<i class="fas fa-check"></i> Copied!';
                    shareBtn.style.background = 'linear-gradient(to right, #00b894, #55efc4)';
                    
                    setTimeout(() => {
                        shareBtn.innerHTML = '<i class="fas fa-heart"></i> Share This Love';
                        shareBtn.style.background = '';
                    }, 2000);
                })
                .catch(err => {
                    console.log('Failed to copy:', err);
                    shareBtn.innerHTML = '<i class="fas fa-exclamation"></i> Error';
                    setTimeout(() => {
                        shareBtn.innerHTML = '<i class="fas fa-heart"></i> Share This Love';
                    }, 2000);
                });
        }
        
        // Add gentle background animation
        let hue = 210;
        function animateBackground() {
            hue = (hue + 0.2) % 360;
            document.body.style.background = `linear-gradient(135deg, hsl(${hue}, 80%, 20%), hsl(${hue + 20}, 80%, 35%), hsl(${hue + 40}, 80%, 50%))`;
            requestAnimationFrame(animateBackground);
        }
        
        // Start background animation
        animateBackground();
        
        // Welcome message
        setTimeout(() => {
            const welcomeMsg = document.createElement('div');
            welcomeMsg.style.position = 'fixed';
            welcomeMsg.style.top = '50%';
            welcomeMsg.style.left = '50%';
            welcomeMsg.style.transform = 'translate(-50%, -50%)';
            welcomeMsg.style.background = 'rgba(0, 0, 0, 0.8)';
            welcomeMsg.style.color = 'white';
            welcomeMsg.style.padding = '20px';
            welcomeMsg.style.borderRadius = '15px';
            welcomeMsg.style.zIndex = '1000';
            welcomeMsg.style.textAlign = 'center';
            welcomeMsg.style.fontSize = '1.2rem';
            welcomeMsg.innerHTML = `
                <div style="font-size: 2rem; margin-bottom: 10px;">💙</div>
                <div>This message is for the most amazing person:<br><strong>Ashlyn</strong></div>
                <button id="closeWelcome" style="margin-top: 15px; padding: 10px 20px; background: #74b9ff; border: none; border-radius: 10px; color: white; font-weight: bold;">OK</button>
            `;
            
            document.body.appendChild(welcomeMsg);
            
            document.getElementById('closeWelcome').addEventListener('click', function() {
                document.body.removeChild(welcomeMsg);
            });
            
            // Auto-close after 5 seconds
            setTimeout(() => {
                if (document.body.contains(welcomeMsg)) {
                    document.body.removeChild(welcomeMsg);
                }
            }, 5000);
        }, 1000);
        
        // Prevent zoom on double-tap
        let lastTouchEnd = 0;
        document.addEventListener('touchend', function(event) {
            const now = Date.now();
            if (now - lastTouchEnd <= 300) {
                event.preventDefault();
            }
            lastTouchEnd = now;
        }, false);
        
        // Add to Home Screen prompt for iOS
        if (window.navigator.standalone === false) {
            setTimeout(() => {
                const addToHomeScreen = document.createElement('div');
                addToHomeScreen.style.position = 'fixed';
                addToHomeScreen.style.bottom = '20px';
                addToHomeScreen.style.left = '20px';
                addToHomeScreen.style.right = '20px';
                addToHomeScreen.style.background = 'rgba(0, 0, 0, 0.85)';
                addToHomeScreen.style.color = 'white';
                addToHomeScreen.style.padding = '15px';
                addToHomeScreen.style.borderRadius = '15px';
                addToHomeScreen.style.zIndex = '1000';
                addToHomeScreen.style.textAlign = 'center';
                addToHomeScreen.style.fontSize = '1rem';
                addToHomeScreen.style.border = '2px solid #74b9ff';
                addToHomeScreen.innerHTML = `
                    💡 <strong>Tip:</strong> Tap Share → "Add to Home Screen" to save this message!
                    <button id="closeTip" style="margin-left: 10px; padding: 5px 10px; background: transparent; border: 1px solid #74b9ff; border-radius: 8px; color: #74b9ff;">Got it</button>
                `;
                
                document.body.appendChild(addToHomeScreen);
                
                document.getElementById('closeTip').addEventListener('click', function() {
                    document.body.removeChild(addToHomeScreen);
                });
                
                // Auto-close after 8 seconds
                setTimeout(() => {
                    if (document.body.contains(addToHomeScreen)) {
                        document.body.removeChild(addToHomeScreen);
                    }
                }, 8000);
            }, 3000);
        }
    </script>
</body>
</html>
