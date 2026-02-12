# For-my-wifeyyy
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Surprise</title>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Soft Romantic Palette */
            --primary-rose: #f7a1b0;
            --deep-rose: #e56b81;
            --soft-blue: #b8c6db;
            --glass: rgba(255, 255, 255, 0.85);
            --text-main: #5a5a5a;
        }

        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            font-family: 'Quicksand', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            /* Soft gradient background */
            background: linear-gradient(135deg, #f5f7fa 0%, var(--soft-blue) 50%, #fbc2eb 100%);
            overflow-x: hidden;
        }

        .container {
            background: var(--glass);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            padding: 2.5rem;
            border-radius: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.08);
            text-align: center;
            width: 85%;
            max-width: 420px;
            border: 1px solid rgba(255,255,255,0.3);
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        h1, h2 { color: var(--text-main); margin-bottom: 1rem; }
        p { color: #777; line-height: 1.6; font-size: 0.95rem; }

        .btn {
            background: var(--primary-rose);
            color: white;
            border: none;
            padding: 14px 28px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 12px auto;
            display: block;
            width: 80%;
            box-shadow: 0 4px 15px rgba(247, 161, 176, 0.4);
        }

        .btn:hover {
            background: var(--deep-rose);
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(247, 161, 176, 0.6);
        }

        .hidden { display: none !important; }
        
        .fade-in {
            animation: fadeIn 0.6s forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .content-box {
            margin-top: 25px;
            padding: 20px;
            border-radius: 20px;
            background: rgba(255, 255, 255, 0.4);
            border: 1px dashed var(--primary-rose);
        }

        .favorite-pic {
            max-width: 100%;
            height: auto;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
            border: 4px solid white;
        }

        .surprise-list {
            text-align: left;
            display: inline-block;
            color: var(--text-main);
        }

        .surprise-list p {
            margin: 8px 0;
            font-weight: 600;
        }

        .emoji-header {
            font-size: 3rem;
            margin-bottom: 10px;
            display: block;
        }
    </style>
</head>
<body>

<div class="container" id="mainContainer">
    <div id="screen404">
        <span class="emoji-header">🔭</span>
        <h1>404</h1>
        <h2>Page Not Found</h2>
        <p>This page is currently lost in the clouds... or maybe it's just shy?</p>
        <button class="btn" onclick="showValentine()">Refresh Page</button>
    </div>

    <div id="screenValentine" class="hidden">
        <span class="emoji-header">💝</span>
        <h1>Happy Valentine's Day!</h1>
        <p>Since you're here, I have a few things for you:</p>
        
        <button class="btn" onclick="revealOption('pic')">1: Favorite Picture</button>
        <button class="btn" onclick="revealOption('msg')">2: Message</button>
        <button class="btn" onclick="revealOption('surprise')">3: Surprise</button>

        <div id="displayArea" class="content-box hidden">
            <div id="content-pic" class="hidden">
                <img src="https://images.unsplash.com/photo-1516589174184-c68526614480?q=80&w=500&auto=format&fit=crop" alt="Us" class="favorite-pic">
            </div>
            
            <div id="content-msg" class="hidden">
                <h2 style="color: var(--deep-rose); margin: 0;">"I love you"</h2>
            </div>

            <div id="content-surprise" class="hidden">
                <div class="surprise-list">
                    <p>✨ Unlimited cuddles</p>
                    <p>✨ Lifetime supply of bad puns</p>
                    <p>✨ Mutual pizza stealing rights</p>
                    <p style="margin-top: 15px; color: var(--deep-rose);">Effective immediately! 🚀</p>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    function showValentine() {
        document.getElementById('screen404').classList.add('hidden');
        const vScreen = document.getElementById('screenValentine');
        vScreen.classList.remove('hidden');
        vScreen.classList.add('fade-in');
    }

    function revealOption(type) {
        const displayArea = document.getElementById('displayArea');
        const contents = ['content-pic', 'content-msg', 'content-surprise'];
        
        displayArea.classList.remove('hidden');
        
        contents.forEach(id => {
            document.getElementById(id).classList.add('hidden');
        });

        const selected = document.getElementById('content-' + type);
        selected.classList.remove('hidden');
        
        // Trigger a fresh animation for the content
        selected.classList.remove('fade-in');
        void selected.offsetWidth; 
        selected.classList.add('fade-in');
    }
</script>

</body>
</html>
