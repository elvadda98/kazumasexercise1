<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Vocab Practice</title>
    <style>
        :root {
            --primary-color: #2e5a88;
            --secondary-color: #4a90e2;
            --accent-color: #50e3c2;
            --light-bg: #f4f7f9;
            --dark-text: #2c3e50;
            --success-color: #2ecc71;
            --warning-color: #f1c40f;
            --error-color: #e74c3c;
        }

        body { font-family: 'Segoe UI', Arial, sans-serif; background: var(--light-bg); color: var(--dark-text); line-height: 1.6; margin: 0; }
        header { background: var(--primary-color); color: white; padding: 20px; text-align: center; position: relative; }
        .score-display { position: absolute; top: 20px; right: 20px; background: rgba(255,255,255,0.2); padding: 5px 15px; border-radius: 20px; font-weight: bold; }
        .container { max-width: 900px; margin: 20px auto; padding: 0 20px; }
        
        .nav-buttons { display: flex; gap: 10px; margin-bottom: 25px; }
        .nav-button { flex: 1; padding: 12px; border: none; border-radius: 5px; background: #d1d8e0; cursor: pointer; font-weight: bold; }
        .nav-button.active { background: var(--secondary-color); color: white; }

        .exercise-section { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
        .word-bank { display: flex; flex-wrap: wrap; gap: 10px; background: #eef2f7; padding: 15px; border-radius: 8px; margin-bottom: 20px; border: 2px dashed var(--secondary-color); }
        .word-bank-item { background: white; padding: 6px 12px; border-radius: 4px; font-weight: bold; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }

        .vocab-item { display: flex; align-items: center; gap: 20px; padding: 15px 0; border-bottom: 1px solid #eee; }
        .word-cell { flex: 0 0 160px; font-weight: bold; color: var(--primary-color); }

        .gap-sentence { margin: 15px 0; font-size: 1.05em; }
        .gap-input { border: none; border-bottom: 2px solid var(--secondary-color); width: 140px; text-align: center; font-size: inherit; outline: none; }
        
        /* Feedback Colors */
        .status-green { color: var(--success-color); font-weight: bold; }
        .status-yellow { color: var(--warning-color); font-weight: bold; font-size: 0.9em; }
        .status-red { color: var(--error-color); font-weight: bold; }

        .speaker-btn, .mic-btn { background: none; border: 1px solid #ddd; border-radius: 50%; width: 35px; height: 35px; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; }
        .action-btn { background: var(--success-color); color: white; border: none; padding: 10px 25px; border-radius: 5px; cursor: pointer; margin-top: 15px; }
    </style>
</head>
<body>

<header>
    <h1>Smart Vocab Practice</h1>
    <div class="score-display">Score: <span id="score-val">0</span></div>
</header>

<div class="container">
    <div class="nav-buttons">
        <button class="nav-button active" onclick="switchTab(0)">1. Study</button>
        <button class="nav-button" onclick="switchTab(1)">2. Writing</button>
        <button class="nav-button" onclick="switchTab(3)">3. Speaking</button>
    </div>

    <div id="tab-0" class="exercise-section">
        <h2>📚 Vocabulary List</h2>
        <div id="vocab-list"></div>
    </div>

    <div id="tab-1" class="exercise-section" style="display:none">
        <h2>✍️ Writing Practice</h2>
        <div id="writing-bank" class="word-bank"></div>
        <div id="writing-content"></div>
        <button class="action-btn" onclick="checkWriting()">Check Answers</button>
    </div>

    <div id="tab-3" class="exercise-section" style="display:none">
        <h2>🗣️ Pronunciation Practice</h2>
        <div id="pron-bank" class="word-bank"></div>
        <div id="pron-content"></div>
    </div>
</div>

<script>
    const data = [
        { word: "miss-out", def: "To fail to use an opportunity.", sent: "Don't ___ on the discount!", pron: "I don't want to ___ on the fun." },
        { word: "overpraise", def: "To praise someone excessively.", sent: "It's easy to ___ children.", pron: "Try not to ___ the new intern." },
        { word: "jot down", def: "To write something quickly.", sent: "Let me ___ your email.", pron: "Could you ___ the main points?" },
        { word: "wealth disparity", def: "Income gap between rich and poor.", sent: "The city has a huge ___.", pron: "We discussed the effects of ___." },
        { word: "easy going", def: "Relaxed and tolerant.", sent: "My roommate is very ___.", pron: "He is an ___ person to work with." }
    ];

    let score = 0;

    // Levenshtein Distance for "Fuzzy Matching"
    function getEditDistance(a, b) {
        if (a.length === 0) return b.length; 
        if (b.length === 0) return a.length;
        var matrix = [];
        for (var i = 0; i <= b.length; i++) { matrix[i] = [i]; }
        for (var j = 0; j <= a.length; j++) { matrix[0][j] = j; }
        for (i = 1; i <= b.length; i++) {
            for (j = 1; j <= a.length; j++) {
                if (b.charAt(i - 1) == a.charAt(j - 1)) { matrix[i][j] = matrix[i-1][j-1]; } 
                else { matrix[i][j] = Math.min(matrix[i-1][j-1] + 1, Math.min(matrix[i][j-1] + 1, matrix[i-1][j] + 1)); }
            }
        }
        return matrix[b.length][a.length];
    }

    function shuffle(a) { return [...a].sort(() => Math.random() - 0.5); }
    function speak(t) { window.speechSynthesis.speak(new SpeechSynthesisUtterance(t)); }

    function switchTab(idx) {
        document.querySelectorAll('.exercise-section').forEach((s, i) => s.style.display = i === idx || (idx === 3 && i === 2) ? 'block' : 'none');
        document.querySelectorAll('.nav-button').forEach((b, i) => b.classList.toggle('active', (idx === 3 ? i === 2 : i === idx)));
    }

    function init() {
        const list = document.getElementById('vocab-list');
        data.forEach(item => {
            list.innerHTML += `<div class="vocab-item"><div class="word-cell">${item.word}</div><button class="speaker-btn" onclick="speak('${item.word}')">🔊</button><div>${item.def}</div></div>`;
        });

        const wordsOnly = data.map(d => d.word);
        document.getElementById('writing-bank').innerHTML = shuffle(wordsOnly).map(w => `<div class="word-bank-item">${w}</div>`).join('');
        document.getElementById('pron-bank').innerHTML = shuffle(wordsOnly).map(w => `<div class="word-bank-item">${w}</div>`).join('');

        const wCont = document.getElementById('writing-content');
        data.forEach((item, i) => {
            wCont.innerHTML += `<div class="gap-sentence">${item.sent.replace('___', `<input type="text" class="gap-input" id="w-in-${i}">`)} <div id="w-fb-${i}"></div></div>`;
        });

        const pCont = document.getElementById('pron-content');
        data.forEach((item, i) => {
            pCont.innerHTML += `<div class="gap-sentence">${item.pron.replace(item.word, '_____')} <button class="mic-btn" onclick="testSpeech('${item.word}', ${i})">🎤</button> <div id="p-fb-${i}" style="color:#888">Guess and speak!</div></div>`;
        });
    }

    function checkWriting() {
        data.forEach((item, i) => {
            const val = document.getElementById(`w-in-${i}`).value.trim().toLowerCase();
            const target = item.word.toLowerCase();
            const fb = document.getElementById(`w-fb-${i}`);
            const dist = getEditDistance(val, target);

            if (val === target) {
                fb.innerHTML = `<span class="status-green">✅ Perfect!</span>`;
                score += 1;
            } else if (dist <= 2 || val.includes(target.replace('-', ''))) {
                fb.innerHTML = `<span class="status-yellow">⚠️ Close! The correct form is "${item.word}"</span>`;
                score += 0.5;
            } else {
                fb.innerHTML = `<span class="status-red">❌ Not quite.</span>`;
            }
        });
        document.getElementById('score-val').innerText = Math.floor(score);
    }

    function testSpeech(word, idx) {
        const rec = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
        rec.lang = 'en-US'; rec.start();
        document.getElementById(`p-fb-${idx}`).innerText = "Listening...";
        rec.onresult = (e) => {
            const heard = e.results[0][0].transcript.toLowerCase();
            const fb = document.getElementById(`p-fb-${idx}`);
            const dist = getEditDistance(heard, word.toLowerCase());

            if (heard.includes(word.toLowerCase().replace('-', ' '))) {
                fb.innerHTML = `<span class="status-green">✅ Correct!</span>`;
                score += 1;
            } else if (dist <= 3) {
                fb.innerHTML = `<span class="status-yellow">⚠️ Almost! You said "${heard}". Correct: "${word}"</span>`;
                score += 0.5;
            } else {
                fb.innerHTML = `<span class="status-red">❌ Try again! Heard: "${heard}"</span>`;
            }
            document.getElementById('score-val').innerText = Math.floor(score);
        };
    }

    window.onload = init;
</script>
</body>
</html>
