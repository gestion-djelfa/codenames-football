<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كود نيمز - نجوم كرة القدم</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #0f172a;
            --card-bg: #1e293b;
            --card-hover: #334155;
            --red-team: #e11d48;
            --blue-team: #2563eb;
            --neutral: #94a3b8;
            --assassin: #020617;
            --text-light: #f8fafc;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
            user-select: none;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-light);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }

        header {
            text-align: center;
            margin-bottom: 20px;
            width: 100%;
            max-width: 900px;
        }

        h1 {
            font-size: 2.2rem;
            font-weight: 900;
            margin-bottom: 15px;
            letter-spacing: -0.5px;
            background: linear-gradient(90deg, #38bdf8, #fb7185);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .scoreboard {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(30, 41, 59, 0.8);
            padding: 12px 24px;
            border-radius: 16px;
            margin-bottom: 15px;
            border: 1px solid #334155;
            flex-wrap: wrap;
            gap: 10px;
        }

        .score {
            font-size: 1.3rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .score.red { color: #fb7185; }
        .score.blue { color: #60a5fa; }

        .turn-indicator {
            font-size: 1.1rem;
            padding: 6px 16px;
            border-radius: 20px;
            font-weight: 700;
            background: #334155;
        }

        .controls {
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 20px;
        }

        button {
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
            color: white;
            background-color: #334155;
        }

        button:hover {
            transform: translateY(-2px);
            filter: brightness(1.1);
        }

        button.btn-primary { background-color: #10b981; }
        button.btn-spymaster { background-color: #f59e0b; color: #0f172a; }
        button.btn-spymaster.active { background-color: #ef4444; color: white; }

        .grid {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 12px;
            width: 100%;
            max-width: 900px;
        }

        .card {
            background-color: #f1f5f9;
            color: #0f172a;
            height: 100px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 10px;
            font-size: 1.15rem;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.25s ease;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
            position: relative;
            border: 3px solid transparent;
        }

        .card:hover:not(.revealed) {
            transform: translateY(-3px);
            background-color: #ffffff;
        }

        /* ألوان الكروت عند الكشف أو في وضع القائد */
        .card.revealed.red {
            background-color: var(--red-team);
            color: white;
        }
        .card.revealed.blue {
            background-color: var(--blue-team);
            color: white;
        }
        .card.revealed.neutral {
            background-color: #cbd5e1;
            color: #475569;
            opacity: 0.7;
        }
        .card.revealed.assassin {
            background-color: var(--assassin);
            color: #ef4444;
            border-color: #ef4444;
        }

        /* تنسيق وضع القائد (Spymaster) */
        .spymaster-mode .card:not(.revealed).red {
            border-color: var(--red-team);
            background-color: #ffe4e6;
            color: #9f1239;
        }
        .spymaster-mode .card:not(.revealed).blue {
            border-color: var(--blue-team);
            background-color: #dbeafe;
            color: #1e40af;
        }
        .spymaster-mode .card:not(.revealed).neutral {
            border-color: #94a3b8;
            background-color: #f1f5f9;
            color: #475569;
        }
        .spymaster-mode .card:not(.revealed).assassin {
            border-color: #020617;
            background-color: #1e293b;
            color: #f87171;
        }

        .card.revealed {
            cursor: default;
            transform: scale(0.97);
        }

        #message-banner {
            margin-top: 20px;
            font-size: 1.4rem;
            font-weight: 900;
            text-align: center;
            min-height: 40px;
        }

        @media (max-width: 768px) {
            .grid {
                grid-template-columns: repeat(5, 1fr);
                gap: 6px;
            }
            .card {
                height: 75px;
                font-size: 0.85rem;
                padding: 4px;
            }
            h1 { font-size: 1.6rem; }
        }
        @media (max-width: 480px) {
            .grid {
                grid-template-columns: repeat(3, 1fr);
            }
            .card {
                height: 80px;
                font-size: 0.95rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>كود نيمز ⚽ نجوم كرة القدم</h1>
        
        <div class="scoreboard">
            <div class="score red">🔴 الأحمر: <span id="red-score">0</span></div>
            <div class="turn-indicator" id="turn-text">اضغط على "لعبة جديدة"</div>
            <div class="score blue">🔵 الأزرق: <span id="blue-score">0</span></div>
        </div>

        <div class="controls">
            <button class="btn-primary" onclick="initGame()">🔄 لعبة جديدة</button>
            <button class="btn-spymaster" id="spymaster-btn" onclick="toggleSpymaster()">👁️ وضع القائد (كشف الألوان)</button>
        </div>
    </header>

    <div class="grid" id="board"></div>
    <div id="message-banner"></div>

    <script>
        // قائمة لاعبين حاليين وقدامى (يمكنك إضافة أو تعديل الأسماء هنا بسهولة)
        const playersList = [
            // أساطير وقدامى
            "بيليه", "مارادونا", "زين الدين زيدان", "رونالدو الظاهرة", "رونالدينيو",
            "باولو مالديني", "روبرتو كارلوس", "كافو", "تشافي", "إنييستا",
            "بويول", "بوفون", "كاسياس", "تيري هنري", "دينيس بيركامب",
            "ديدييه دروغبا", "فرانك لامبارد", "ستيفن جيرارد", "بول سكولز", "رايان غيغز",
            "واين روني", "راؤول غونزاليس", "روبرتو باجيو", "فرانشيسكو توتي", "أليساندرو ديل بييرو",
            "أندريا بيرلو", "ريكاردو كاكا", "صامويل إيتو", "أندريه شيفتشينكو", "ديفيد بيكهام",
            "لويس فيغو", "ريفالدو", "زلاتان إبراهيموفيتش", "سيرخيو أغويرو", "آريين روبن",
            "فرانك ريبيري", "فيليب لام", "باستيان شفاينشتايغر", "ميروسلاف كلوزه", "أوليفر كان",
            "يايا توريه", "غاريث بيل", "مارسيلو", "داني ألفيس", "سيرجيو بوسكيتس",
            "رياض محرز", "رابح ماجر", "لخضر بلومي", "أبو تريكة", "عصام الحضري",
            // لاعبين حاليين
            "ليونيل ميسي", "كريستيانو رونالدو", "كيليان مبابي", "إيرلينغ هالاند", "فينيسيوس جونيور",
            "جود بيلينغهام", "لامين يامال", "نيمار", "محمد صلاح", "كيفين دي بروين",
            "لوكا مودريتش", "توني كروس", "كريم بنزيما", "روبرت ليفاندوفسكي", "هاري كين",
            "لويس سواريز", "سيرجيو راموس", "مانويل نوير", "فيرجيل فان دايك", "رودري",
            "بيدري", "غافي", "بوكايو ساكا", "فيل فودين", "كول بالمر",
            "جوليان ألفاريز", "لاوتارو مارتينيز", "رافائيل لياو", "أشرف حكيمي", "بونو",
            "ساديو ماني", "نغولو كانتي", "تيبو كورتوا", "تير شتيغن", "برونو فرنانديز",
            "جمال موسيالا", "فلوريان فيرتز", "أنطوان غريزمان", "أوسمان ديمبيلي", "فيكتور أوسيمين"
        ];

        let cards = [];
        let redRemaining = 0;
        let blueRemaining = 0;
        let isSpymaster = false;
        let gameOver = false;

        function shuffle(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        function initGame() {
            gameOver = false;
            isSpymaster = false;
            document.getElementById('board').classList.remove('spymaster-mode');
            document.getElementById('spymaster-btn').classList.remove('active');
            document.getElementById('spymaster-btn').innerText = '👁️ وضع القائد (كشف الألوان)';
            document.getElementById('message-banner').innerText = '';

            // اختيار 25 لاعباً عشوائياً
            const selectedPlayers = shuffle([...playersList]).slice(0, 25);

            // تحديد الفريق الذي يبدأ (9 كروت للأول و8 للثاني)
            const redStarts = Math.random() < 0.5;
            const redCount = redStarts ? 9 : 8;
            const blueCount = redStarts ? 8 : 9;

            redRemaining = redCount;
            blueRemaining = blueCount;

            document.getElementById('turn-text').innerText = redStarts 
                ? "البداية عند الفريق الأحمر 🔴" 
                : "البداية عند الفريق الأزرق 🔵";

            // توزيع الأدوار (أحمر، أزرق، محايد، قاتل)
            let roles = [];
            for (let i = 0; i < redCount; i++) roles.push('red');
            for (let i = 0; i < blueCount; i++) roles.push('blue');
            for (let i = 0; i < 7; i++) roles.push('neutral');
            roles.push('assassin');
            roles = shuffle(roles);

            cards = selectedPlayers.map((name, index) => ({
                name,
                role: roles[index],
                revealed: false
            }));

            updateScores();
            renderBoard();
        }

        function renderBoard() {
            const board = document.getElementById('board');
            board.innerHTML = '';

            cards.forEach((card, index) => {
                const div = document.createElement('div');
                div.className = `card ${card.role}`;
                if (card.revealed) div.classList.add('revealed');
                div.innerText = card.name;
                div.onclick = () => revealCard(index);
                board.appendChild(div);
            });
        }

        function revealCard(index) {
            if (gameOver || cards[index].revealed) return;

            cards[index].revealed = true;
            const role = cards[index].role;

            if (role === 'red') redRemaining--;
            if (role === 'blue') blueRemaining--;

            updateScores();
            renderBoard();
            checkGameStatus(role);
        }

        function updateScores() {
            document.getElementById('red-score').innerText = redRemaining;
            document.getElementById('blue-score').innerText = blueRemaining;
        }

        function checkGameStatus(lastRole) {
            const banner = document.getElementById('message-banner');
            
            if (lastRole === 'assassin') {
                gameOver = true;
                banner.innerText = "💀 انتهت اللعبة! تم كشف البطاقة السوداء (القاتل).";
                banner.style.color = "#ef4444";
                revealAll();
            } else if (redRemaining === 0) {
                gameOver = true;
                banner.innerText = "🎉 مبروك! فاز الفريق الأحمر!";
                banner.style.color = "#fb7185";
                revealAll();
            } else if (blueRemaining === 0) {
                gameOver = true;
                banner.innerText = "🎉 مبروك! فاز الفريق الأزرق!";
                banner.style.color = "#60a5fa";
                revealAll();
            }
        }

        function revealAll() {
            isSpymaster = true;
            document.getElementById('board').classList.add('spymaster-mode');
        }

        function toggleSpymaster() {
            if (gameOver) return;
            isSpymaster = !isSpymaster;
            const board = document.getElementById('board');
            const btn = document.getElementById('spymaster-btn');
            
            if (isSpymaster) {
                board.classList.add('spymaster-mode');
                btn.classList.add('active');
                btn.innerText = '🙈 إخفاء وضع القائد';
            } else {
                board.classList.remove('spymaster-mode');
                btn.classList.remove('active');
                btn.innerText = '👁️ وضع القائد (كشف الألوان)';
            }
        }

        // تشغيل اللعبة عند فتح الصفحة
        initGame();
    </script>
</body>
</html>
