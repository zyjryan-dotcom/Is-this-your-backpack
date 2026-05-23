<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Atlas 的中文课：物品篇</title>
    <link href="https://fonts.googleapis.com/css2?family=Ma+Shan+Zheng&family=Noto+Sans+SC:wght@500;700&display=swap" rel="stylesheet">
    <style>
        :root { --p: #ff7043; --bg: #fffbf7; --txt: #2c3e50; }
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        body { margin: 0; background: var(--bg); font-family: 'Noto Sans SC', sans-serif; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        
        /* 唤醒遮罩 */
        #start-mask { position: fixed; inset: 0; background: linear-gradient(135deg, #ff7043, #ff5722); z-index: 1000; color: white; display: flex; flex-direction: column; align-items: center; justify-content: center; cursor: pointer; text-align: center; }
        
        .card { background: white; border-radius: 30px; box-shadow: 0 15px 35px rgba(255,112,67,0.1); width: 100%; max-width: 460px; padding: 25px; text-align: center; margin-top: 10px; }
        .emoji-box { font-size: 95px; margin-bottom: 10px; height: 130px; display: flex; align-items: center; justify-content: center; animation: float 4s ease-in-out infinite; }
        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }

        /* 单字点读样式 */
        .word-click-zone { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin: 15px 0; padding: 10px; background: #fff8f5; border-radius: 15px; border: 2px dashed #ffdcd0; }
        .char-btn { background: white; border: 2px solid #ffe5dd; border-radius: 12px; font-family: 'Ma Shan Zheng', cursive; font-size: 2.3rem; padding: 6px 12px; cursor: pointer; color: var(--txt); transition: all 0.15s; box-shadow: 0 3px 6px rgba(0,0,0,0.03); }
        .char-btn:active { background: #ff7043; color: white; border-color: #ff5722; transform: scale(0.9); }
        
        .q-en { color: #7f8c8d; font-size: 1.1rem; margin-bottom: 25px; font-weight: bold; }
        
        /* 答题选项 */
        .ans-list { display: flex; flex-direction: column; gap: 12px; }
        .ans-btn { background: #fdfefe; border: 2px solid #eedcd5; padding: 16px; border-radius: 18px; font-size: 1.5rem; font-family: 'Ma Shan Zheng', cursive; cursor: pointer; transition: 0.2s; color: var(--txt); text-align: center; }
        .ans-btn:active { transform: scale(0.97); }
        .ans-btn.selected { background: #4caf50; color: white; border-color: #388e3c; box-shadow: 0 5px 15px rgba(76,175,138,0.3); }

        .nav { margin-top: 25px; display: flex; gap: 20px; }
        .n-btn { padding: 14px 35px; border-radius: 50px; border: none; background: #34495e; color: white; font-weight: bold; font-size: 1rem; cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
        .prog { color: var(--p); font-weight: bold; margin-bottom: 5px; font-size: 1.2rem; background: #ffebe5; padding: 4px 15px; border-radius: 20px; }
        .hint { font-size: 0.85rem; color: #a0a0a0; margin-top: 5px; }
    </style>
</head>
<body>

    <div id="start-mask" onclick="startApp()">
        <span style="font-size: 5.5rem;">🎒</span>
        <h1 style="font-size: 2.2rem; margin: 15px 0 5px 0;">这是你的书包吗？</h1>
        <p style="font-size: 1.1rem; opacity: 0.9;">Is this your backpack?<br><br>👉 点击开始标准点读 👈</p>
    </div>

    <div class="prog" id="count">1 / 8</div>

    <div class="card">
        <div class="emoji-box" id="pic">🎒</div>
        
        <p class="hint">👇 小朋友可以点任意一个字听发音哦 👇</p>
        <div class="word-click-zone" id="char-container"></div>
        
        <div class="q-en" id="q-english">Is this your backpack?</div>
        
        <div class="ans-list" id="options"></div>
    </div>

    <div class="nav">
        <button class="n-btn" onclick="change(-1)">上一个</button>
        <button class="n-btn" style="background:var(--p)" onclick="change(1)">下一个</button>
    </div>

    <script>
        // 完全基于新图片配置的专属高频词汇与互动问答数据
        const data = [
            { q: "这是你的书包吗？", e: "Is this your backpack?", a: ["这是我的书包", "这不是我的书包"], im: "🎒" },
            { q: "这是你的玩具吗？", e: "Is this your toy?", a: ["这是我的玩具", "这不是我的玩具"], im: "🧸" },
            { q: "这是你的衣服吗？", e: "Is this your clothes?", a: ["这是我的衣服", "这不是我的衣服"], im: "👕" },
            { q: "这是你的书吗？", e: "Is this your book?", a: ["这是我的书", "这不是我的书"], im: "📖" },
            { q: "这是你的铅笔吗？", e: "Is this your pencil?", a: ["这是我的铅笔", "这不是我的铅笔"], im: "✏️" },
            { q: "这是你的鞋子吗？", e: "Are these your shoes?", a: ["这是我的鞋子", "这不是我的鞋子"], im: "👟" },
            { q: "这是你的手指头吗？", e: "Is this your finger?", a: ["这是我的手指头", "这是我的手"], im: "🖐️" },
            { q: "这是你的狗吗？", e: "Is this your dog?", a: ["这是我的狗", "这是一只可爱的狗"], im: "🐶" }
        ];

        let cur = 0;
        const s = window.speechSynthesis;

        function startApp() {
            // 一键解锁 iOS/Safari/Chrome 浏览器的音频锁
            s.speak(new SpeechSynthesisUtterance(""));
            document.getElementById('start-mask').style.display = 'none';
            render();
        }

        function render() {
            const item = data[cur];
            document.getElementById('count').textContent = `${cur + 1} / ${data.length}`;
            document.getElementById('pic').textContent = item.im;
            document.getElementById('q-english').textContent = item.e;
            
            // 核心改进：把完整句子拆解为单个汉字按钮，点哪个字读哪个字
            const charContainer = document.getElementById('char-container');
            charContainer.innerHTML = '';
            
            // 将句子拆分为单字数组（过滤掉标点符号）
            const chars = item.q.replace(/[？，。！\s]/g, '').split('');
            chars.forEach(char => {
                const cBtn = document.createElement('button');
                cBtn.className = 'char-btn';
                cBtn.textContent = char;
                cBtn.onclick = (e) => {
                    e.stopPropagation(); // 防止触发整句
                    speak(char, 0.65); // 单字朗读更慢更清晰，方便听清声调
                };
                charContainer.appendChild(cBtn);
            });

            // 渲染回答选项
            const list = document.getElementById('options');
            list.innerHTML = '';
            item.a.forEach(text => {
                const btn = document.createElement('button');
                btn.className = 'ans-btn';
                btn.textContent = text;
                btn.onclick = () => {
                    document.querySelectorAll('.ans-btn').forEach(b => b.classList.remove('selected'));
                    btn.classList.add('selected');
                    speak(text, 0.8); // 句子用正常的温和语速
                };
                list.appendChild(btn);
            });

            // 切换卡片后，首先自动慢速朗读一遍完整问题
            speak(item.q, 0.75);
        }

        // 终极发音引擎，确保发音连贯、清晰
        function speak(text, customRate) {
            s.cancel(); // 立即切断上一个未读完的音，防止重叠
            const m = new SpeechSynthesisUtterance(text);
            m.lang = 'zh-CN';
            m.rate = customRate || 0.8; // 默认采用适合少儿模仿的慢速
            
            // 自动筛选系统的优质中文女声（如 Xiaoxiao 或标准中文字包）
            const voices = s.getVoices();
            const bestVoice = voices.find(v => v.name.includes('Xiaoxiao') || v.name.includes('Huihui') || v.lang === 'zh-CN');
            if (bestVoice) m.voice = bestVoice;
            
            s.speak(m);
        }

        function change(d) {
            cur = (cur + d + data.length) % data.length;
            render();
        }

        // 语音库异步预载
        if (typeof speechSynthesis !== 'undefined' && speechSynthesis.onvoiceschanged !== undefined) {
            speechSynthesis.onvoiceschanged = () => s.getVoices();
        }
    </script>
</body>
</html>
