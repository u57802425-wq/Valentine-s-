<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Heart for You</title>
    <style>
        :root {
            --bg-color: #fff0f3;
            --primary-red: #ff4d6d;
            --dark-red: #800f2f;
            --gold: #ffb703;
        }

        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle, #fff0f3 0%, #ffccd5 100%);
            font-family: 'Georgia', serif;
            overflow: hidden;
            color: var(--dark-red);
        }

        /* Floating particles effect */
        .sparkle {
            position: absolute;
            background: white;
            border-radius: 50%;
            opacity: 0.5;
            animation: float 10s infinite linear;
        }

        @keyframes float {
            0% { transform: translateY(100vh) scale(0); opacity: 0; }
            50% { opacity: 0.8; }
            100% { transform: translateY(-10vh) scale(1); opacity: 0; }
        }

        .container {
            z-index: 10;
            text-align: center;
            background: rgba(255, 255, 255, 0.3);
            padding: 40px;
            border-radius: 30px;
            backdrop-filter: blur(10px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        #timer {
            font-size: 3.5rem;
            letter-spacing: 2px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            margin: 20px 0;
            color: var(--primary-red);
        }

        /* The Heart */
        .heart-wrapper {
            display: none;
            position: relative;
            margin-bottom: 60px;
        }

        .heart {
            background-color: var(--primary-red);
            height: 120px;
            width: 120px;
            transform: rotate(-45deg);
            position: relative;
            animation: beat 0.8s infinite alternate cubic-bezier(0.215, 0.61, 0.355, 1);
            box-shadow: 0 0 40px rgba(255, 77, 109, 0.5);
        }

        .heart::before, .heart::after {
            content: "";
            background-color: var(--primary-red);
            border-radius: 50%;
            height: 120px;
            width: 120px;
            position: absolute;
        }

        .heart::before { top: -60px; left: 0; }
        .heart::after { left: 60px; top: 0; }

        @keyframes beat {
            to { transform: scale(1.2) rotate(-45deg); }
        }

        h1 {
            font-size: 3rem;
            margin: 0;
            display: none;
            animation: fadeIn 2s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <script>
        for (let i = 0; i < 30; i++) {
            let div = document.createElement('div');
            div.className = 'sparkle';
            div.style.left = Math.random() * 100 + 'vw';
            div.style.width = div.style.height = Math.random() * 5 + 3 + 'px';
            div.style.animationDelay = Math.random() * 10 + 's';
            document.body.appendChild(div);
        }
    </script>

    <div class="container">
        <div id="waiting-area">
            <h2 style="font-weight: normal; font-style: italic;">Counting down the seconds until you're mine...</h2>
            <div id="timer">00:00:00:00</div>
        </div>

        <div class="heart-wrapper" id="heart-wrapper">
            <div class="heart"></div>
        </div>
        <h1 id="message">You are my whole world. <br>Happy Valentine's Day! ❤️</h1>
    </div>

    <script>
        const targetDate = new Date("February 14, 2026 00:00:00").getTime();

        const countdown = setInterval(function() {
            const now = new Date().getTime();
            const distance = targetDate - now;

            const d = Math.floor(distance / (1000 * 60 * 60 * 24));
            const h = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const m = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const s = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("timer").innerHTML = `${d}d ${h}h ${m}m ${s}s`;

            if (distance < 0) {
                clearInterval(countdown);
                document.getElementById("waiting-area").style.display = "none";
                document.getElementById("heart-wrapper").style.display = "block";
                document.getElementById("message").style.display = "block";
                document.body.style.background = "radial-gradient(circle, #ffccd5 0%, #ff4d6d 100%)";
            }
        }, 1000);
    </script>
</body>
</html>
