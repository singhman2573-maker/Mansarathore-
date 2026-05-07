<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>VibeNet - Mansingh</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root { --bg: #000; --text: #fff; --border: #262626; }
        body { background: var(--bg); color: var(--text); font-family: -apple-system, sans-serif; overflow: hidden; height: 100vh; }
        
        /* 1. REELS ENGINE */
        .reels-wrapper { height: calc(100vh - 65px); scroll-snap-type: y mandatory; overflow-y: scroll; scrollbar-width: none; display: none; }
        .reel-unit { height: calc(100vh - 65px); scroll-snap-align: start; position: relative; background: #000; width: 100vw; display: flex; align-items: center; justify-content: center; }
        .reel-video { width: 100%; height: 100%; object-fit: cover; }

        /* 2. NAVIGATION */
        .nav-bottom { position: fixed; bottom: 0; width: 100%; background: #000; border-top: 1px solid var(--border); display: flex; justify-content: space-around; padding: 15px 0; z-index: 1000; }
        
        /* 3. APP SECTIONS */
        .app-section { height: calc(100vh - 65px); overflow-y: auto; display: none; padding-bottom: 20px; }
        .active-tab { display: block !important; }

        /* ANIMATIONS */
        .like-heart { color: #ff3040; animation: pop 0.3s ease-out; }
        @keyframes pop { 0% { transform: scale(1); } 50% { transform: scale(1.3); } 100% { transform: scale(1); } }
    </style>
</head>
<body>

    <div id="auth-screen" class="fixed inset-0 bg-black z-[5000] flex flex-col items-center justify-center p-8 text-center">
        <h1 class="text-4xl font-black italic mb-2 text-blue-500">VibeNet</h1>
        <p class="text-gray-400 text-sm mb-8">Developed by Mansingh</p>
        <input type="text" id="user-input" placeholder="Username" class="w-full bg-[#121212] border border-[#333] p-3 rounded-md mb-4 text-sm outline-none">
        <button onclick="login()" class="w-full bg-[#0095f6] text-white font-bold py-2 rounded-md">Create Account</button>
    </div>

    <div id="home-feed" class="app-section active-tab">
        <div class="p-4 border-b border-gray-800 flex justify-between items-center sticky top-0 bg-black z-50">
            <h1 class="text-2xl font-black italic">VibeNet</h1>
            <i class="fab fa-facebook-messenger text-xl" onclick="showTab('chat-room')"></i>
        </div>

        <div class="mb-6 border-b border-gray-900 pb-4">
            <div class="flex items-center p-3 gap-3">
                <div class="w-8 h-8 rounded-full bg-blue-600 flex items-center justify-center font-bold text-xs border">MS</div>
                <span class="font-bold text-sm">Mansingh</span>
            </div>
            <img src="https://picsum.photos/600/600?trading" class="w-full aspect-square object-cover border-y border-gray-900">
            <div class="p-3">
                <div class="flex justify-between text-2xl mb-3">
                    <div class="flex gap-5">
                        <i class="far fa-heart" onclick="this.classList.toggle('fas'); this.classList.toggle('like-heart')"></i>
                        <i class="far fa-comment"></i>
                        <i class="fas fa-retweet text-gray-500" onclick="alert('Reposted!')"></i>
                        <i class="far fa-paper-plane"></i>
                    </div>
                    <i class="far fa-bookmark"></i>
                </div>
                <p class="text-sm font-bold">12,402 likes</p>
                <p class="text-sm"><span class="font-bold">Mansingh</span> Pure Price Action setup on Gold. Target hit! 🎯</p>
            </div>
        </div>
    </div>

    <div id="reels" class="reels-wrapper">
        <div class="reel-unit">
            <video class="reel-video" src="https://v.ftcdn.net/05/52/12/36/700_F_552123608_V9nIeH7L3uW0GZ4y5kPq1zYjVvF9kL2R_ST.mp4" loop autoplay muted playsinline></video>
            <div class="absolute bottom-10 left-4 z-20">
                <p class="font-bold">Mansingh • Follow</p>
                <p class="text-xs">Trading Lifestyle & Vision 2030... #VibeNet</p>
            </div>
            <div class="absolute bottom-20 right-4 flex flex-col gap-6 items-center z-20">
                <i class="fas fa-heart text-2xl" onclick="this.style.color='#ff3040'"></i>
                <i class="fas fa-comment text-2xl"></i>
                <i class="fas fa-share text-2xl"></i>
            </div>
        </div>
    </div>

    <div id="chat-room" class="app-section">
        <div class="p-4 flex items-center gap-4 border-b border-gray-800">
            <i class="fas fa-arrow-left" onclick="showTab('home-feed')"></i>
            <h2 class="font-bold">Global Community</h2>
        </div>
        <div id="chat-box" class="p-4 space-y-4 h-[70vh] overflow-y-auto text-xs">
            <div class="bg-gray-800 p-3 rounded-2xl w-fit">Welcome to Mansingh's VibeNet! 👋</div>
        </div>
        <div class="p-3 flex gap-2">
            <input id="chat-in" type="text" class="flex-1 bg-gray-900 rounded-full px-4 py-2 text-sm outline-none border border-gray-800" placeholder="Message...">
            <button onclick="sendMsg()" class="text-blue-500 font-bold px-2">Send</button>
        </div>
    </div>

    <div id="profile" class="app-section">
        <div class="p-6 text-center">
            <div class="w-24 h-24 bg-blue-600 rounded-full mx-auto flex items-center justify-center text-3xl font-black mb-4 border-4 border-gray-800">MS</div>
            <h2 id="display-name" class="text-xl font-bold">Mansingh</h2>
            <p class="text-gray-400 text-sm mt-1">Institutional Trader | CEO VibeNet</p>
            
            <div class="flex justify-around mt-8 border-y border-gray-800 py-4">
                <div><p class="font-bold">142</p><p class="text-[10px] text-gray-500">Posts</p></div>
                <div><p class="font-bold">10.5K</p><p class="text-[10px] text-gray-500">Followers</p></div>
            </div>

            <div class="mt-6 flex flex-col gap-3">
                <button onclick="togglePrivacy(this)" class="w-full bg-blue-600 py-2 rounded-md font-bold text-sm">Account: Public</button>
                <button class="w-full bg-gray-800 py-2 rounded-md font-bold text-sm">Edit Profile</button>
            </div>
        </div>
    </div>

    <div class="nav-bottom">
        <i class="fas fa-home text-2xl" onclick="showTab('home-feed')"></i>
        <i class="fas fa-play-circle text-2xl" onclick="showTab('reels')"></i>
        <i class="fas fa-user-circle text-2xl" onclick="showTab('profile')"></i>
    </div>

    <script>
        // 1. LOGIN LOGIC
        function login() {
            const user = document.getElementById('user-input').value;
            if(user) {
                document.getElementById('display-name').innerText = user;
                document.getElementById('auth-screen').style.display = 'none';
            } else { alert("Please enter a username"); }
        }

        // 2. TAB SWITCHING
        function showTab(id) {
            document.querySelectorAll('.app-section').forEach(s => s.classList.remove('active-tab'));
            const target = document.getElementById(id);
            target.classList.add('active-tab');
            
            // Special handling for Reels
            if(id === 'reels') {
                target.style.display = 'block';
                document.body.style.overflow = 'hidden';
            } else {
                document.getElementById('reels').style.display = 'none';
                document.body.style.overflow = 'auto';
            }
        }

        // 3. PRIVATE/PUBLIC TOGGLE
        let isPrivate = false;
        function togglePrivacy(btn) {
            isPrivate = !isPrivate;
            btn.innerText = isPrivate ? "Account: Private" : "Account: Public";
            btn.className = isPrivate ? "w-full bg-gray-600 py-2 rounded-md font-bold text-sm" : "w-full bg-blue-600 py-2 rounded-md font-bold text-sm";
            alert("Profile privacy updated!");
        }

        // 4. CHAT LOGIC
        function sendMsg() {
            const input = document.getElementById('chat-in');
            const box = document.getElementById('chat-box');
            if(input.value) {
                const msg = document.createElement('div');
                msg.className = "bg-blue-600 p-3 rounded-2xl w-fit ml-auto";
                msg.innerText = input.value;
                box.appendChild(msg);
                input.value = "";
                box.scrollTop = box.scrollHeight;
            }
        }

        // 5. AUTO-VIDEO PLAY
        document.addEventListener('click', () => {
            const videos = document.querySelectorAll('video');
            videos.forEach(v => v.play().catch(() => {}));
        }, {once: true});
    </script>
</body>
</html>
