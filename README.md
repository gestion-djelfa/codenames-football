<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كود نيمز — نجوم كرة القدم (6×6)</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-900: #070d19;
            --bg-800: #0f172a;
            --glass: rgba(15, 23, 42, 0.72);
            --glass-border: rgba(148, 163, 184, 0.16);
            --red: #f43f5e;
            --red-dark: #9f1239;
            --blue: #3b82f6;
            --blue-dark: #1e40af;
            --neutral: #64748b;
            --assassin: #030712;
            --gold: #fbbf24;
            --emerald: #10b981;
            --text: #f8fafc;
            --muted: #94a3b8;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
            user-select: none;
        }

        body {
            min-height: 100vh;
            color: var(--text);
            background:
                radial-gradient(circle at 15% 10%, rgba(59, 130, 246, 0.16), transparent 40%),
                radial-gradient(circle at 85% 15%, rgba(244, 63, 94, 0.16), transparent 40%),
                radial-gradient(circle at 50% 100%, rgba(16, 185, 129, 0.10), transparent 50%),
                linear-gradient(180deg, var(--bg-900), var(--bg-800));
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 24px 16px 40px;
        }

        .container {
            width: 100%;
            max-width: 1120px;
        }

        header {
            text-align: center;
            margin-bottom: 18px;
        }

        .badge-top {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 5px 14px;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 700;
            color: var(--gold);
            background: rgba(251, 191, 36, 0.1);
            border: 1px solid rgba(251, 191, 36, 0.25);
            margin-bottom: 10px;
        }

        h1 {
            font-size: clamp(1.8rem, 3.5vw, 2.7rem);
            font-weight: 900;
            line-height: 1.2;
            background: linear-gradient(90deg, #ffffff 0%, #93c5fd 45%, #fda4af 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hud {
            display: grid;
            grid-template-columns: 1fr auto 1fr;
            align-items: center;
            gap: 12px;
            background: var(--glass);
            backdrop-filter: blur(14px);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            padding: 14px 20px;
            margin-bottom: 14px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
        }

        .team-box {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 10px 16px;
            border-radius: 14px;
            border: 1px solid transparent;
            transition: all 0.25s ease;
        }

        .team-box.red {
            background: rgba(244, 63, 94, 0.1);
            border-color: rgba(244, 63, 94, 0.25);
        }

        .team-box.blue {
            background: rgba(59, 130, 246, 0.1);
            border-color: rgba(59, 130, 246, 0.25);
        }

        .team-box.starter {
            box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.14), 0 10px 25px rgba(0, 0, 0, 0.25);
        }

        .team-name {
            font-weight: 800;
            font-size: 1.05rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .starter-pill {
            font-size: 0.72rem;
            padding: 2px 8px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.14);
            color: #fff;
        }

        .team-score {
            font-size: 1.65rem;
            font-weight: 900;
            line-height: 1;
        }

        .team-box.red .team-score { color: #fda4af; }
        .team-box.blue .team-score { color: #93c5fd; }

        .center-status {
            text-align: center;
            padding: 0 12px;
        }

        .turn-pill {
            display: inline-block;
            padding: 8px 18px;
            border-radius: 999px;
            font-weight: 800;
            font-size: 0.98rem;
            background: rgba(30, 41, 59, 0.95);
            border: 1px solid var(--glass-border);
        }

        .controls {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin-bottom: 18px;
        }

        button {
            border: 1px solid var(--glass-border);
            border-radius: 12px;
            padding: 10px 18px;
            font-size: 0.95rem;
            font-weight: 800;
            cursor: pointer;
            color: var(--text);
            background: rgba(30, 41, 59, 0.85);
            transition: transform 0.18s ease, box-shadow 0.18s ease, filter 0.18s ease;
        }

        button:hover {
            transform: translateY(-2px);
            filter: brightness(1.08);
        }

        button.primary {
            background: linear-gradient(135deg, #059669, #10b981);
            border-color: transparent;
            box-shadow: 0 8px 20px rgba(16, 185, 129, 0.25);
        }

        button.spymaster {
            background: linear-gradient(135deg, #d97706, #fbbf24);
            color: #0f172a;
            border-color: transparent;
        }

        button.spymaster.active {
            background: linear-gradient(135deg, #be123c, #f43f5e);
            color: #fff;
        }

        .legend {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 14px;
            font-size: 0.84rem;
            color: var(--muted);
            margin-bottom: 14px;
        }

        .legend span {
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            display: inline-block;
        }

        .dot.red { background: var(--red); }
        .dot.blue { background: var(--blue); }
        .dot.neutral { background: var(--neutral); }
        .dot.assassin { background: #020617; border: 1px solid #ef4444; }

        .board {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 10px;
            background: var(--glass);
            backdrop-filter: blur(12px);
            border: 1px solid var(--glass-border);
            border-radius: 22px;
            padding: 16px;
            box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
        }

        .card {
            position: relative;
            height: 92px;
            border-radius: 14px;
            background: linear-gradient(180deg, #f8fafc, #e2e8f0);
            color: #0f172a;
            border: 2px solid rgba(255, 255, 255, 0.65);
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 8px 6px;
            font-weight: 900;
            font-size: 0.98rem;
            line-height: 1.25;
            cursor: pointer;
            box-shadow: 0 6px 0 #cbd5e1, 0 10px 18px rgba(0, 0, 0, 0.25);
            transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.25s ease, color 0.25s ease;
        }

        .card::before {
            content: attr(data-num);
            position: absolute;
            top: 6px;
            inset-inline-start: 8px;
            font-size: 0.7rem;
            font-weight: 700;
            opacity: 0.45;
        }

        .card:hover:not(.revealed) {
            transform: translateY(-3px);
            background: #ffffff;
            box-shadow: 0 9px 0 #cbd5e1, 0 16px 24px rgba(0, 0, 0, 0.35);
        }

        /* وضع القائد */
        .spymaster-mode .card:not(.revealed).red {
            background: #ffe4e6;
            color: var(--red-dark);
            border-color: var(--red);
            box-shadow: 0 5px 0 #fda4af;
        }
        .spymaster-mode .card:not(.revealed).blue {
            background: #dbeafe;
            color: var(--blue-dark);
            border-color: var(--blue);
            box-shadow: 0 5px 0 #93c5fd;
        }
        .spymaster-mode .card:not(.revealed).neutral {
            background: #e2e8f0;
            color: #334155;
            border-color: #94a3b8;
        }
        .spymaster-mode .card:not(.revealed).assassin {
            background: #0f172a;
            color: #fca5a5;
            border-color: #ef4444;
            box-shadow: 0 5px 0 #020617;
        }

        /* البطاقات المكشوفة */
        .card.revealed {
            cursor: default;
            transform: translateY(2px);
            box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.35);
        }
        .card.revealed.red {
            background: linear-gradient(145deg, #fb7185, #be123c);
            color: #fff;
            border-color: rgba(255, 255, 255, 0.25);
        }
        .card.revealed.blue {
            background: linear-gradient(145deg, #60a5fa, #1d4ed8);
            color: #fff;
            border-color: rgba(255, 255, 255, 0.25);
        }
        .card.revealed.neutral {
            background: linear-gradient(145deg, #64748b, #334155);
            color: #e2e8f0;
            border-color: rgba(255, 255, 255, 0.14);
            opacity: 0.78;
        }
        .card.revealed.assassin {
            background: radial-gradient(circle at center, #1e293b, #020617);
            color: #fda4af;
            border-color: #ef4444;
        }

        .banner {
            margin-top: 18px;
            text-align: center;
            font-size: 1.35rem;
            font-weight: 900;
            min-height: 40px;
        }

        @media (max-width: 900px) {
            .hud {
                grid-template-columns: 1fr;
            }
            .board {
                grid-template-columns: repeat(4, 1fr);
                gap: 8px;
                padding: 12px;
            }
            .card {
                height: 82px;
                font-size: 0.88rem;
            }
        }

        @media (max-width: 520px) {
            .board {
                grid-template-columns: repeat(3, 1fr);
            }
            .card {
                height: 76px;
                font-size: 0.84rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="badge-top">⚽ لوحة 36 لاعباً • 6×6</div>
            <h1>كود نيمز — نجوم كرة القدم</h1>
        </header>

        <section class="hud">
            <div class="team-box red" id="red-box">
                <div class="team-name">
                    <span>🔴 الفريق الأحمر</span>
                    <span class="starter-pill" id="red-starter" style="display:none;">يبدأ</span>
                </div>
                <div class="team-score" id="red-score">0</div>
            </div>

            <div class="center-status">
                <div class="turn-pill" id="turn-text">جاهز للبدء</div>
            </div>

            <div class="team-box blue" id="blue-box">
                <div class="team-name">
                    <span>🔵 الفريق الأزرق</span>
                    <span class="starter-pill" id="blue-starter" style="display:none;">يبدأ</span>
                </div>
                <div class="team-score" id="blue-score">0</div>
            </div>
        </section>

        <div class="controls">
            <button class="primary" onclick="initGame()">🔄 جولة جديدة (36 لاعباً)</button>
            <button class="spymaster" id="spymaster-btn" onclick="toggleSpymaster()">👁️ وضع القائد</button>
            <button onclick="endTurn()">⏭️ إنهاء الدور</button>
        </div>

        <div class="legend">
            <span><i class="dot red"></i> أحمر</span>
            <span><i class="dot blue"></i> أزرق</span>
            <span><i class="dot neutral"></i> محايد (10)</span>
            <span><i class="dot assassin"></i> القاتل (1)</span>
        </div>

        <main class="board" id="board"></main>
        <div class="banner" id="banner"></div>
    </div>

    <script>
        const BOARD_SIZE = 36;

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
        let currentTurn = 'red';
        let isSpymaster = false;
        let gameOver = false;

        function shuffle(arr) {
            const copy = [...arr];
            for (let i = copy.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [copy[i], copy[j]] = [copy[j], copy[i]];
            }
            return copy;
        }

        function initGame() {
            gameOver = false;
            isSpymaster = false;
            document.getElementById('board').classList.remove('spymaster-mode');
            document.getElementById('spymaster-btn').classList.remove('active');
            document.getElementById('spymaster-btn').innerText = '👁️ وضع القائد';
            document.getElementById('banner').innerText = '';

            const selected = shuffle(playersList).slice(0, BOARD_SIZE);
            const redStarts = Math.random() < 0.5;
            currentTurn = redStarts ? 'red' : 'blue';

            // 13 + 12 + 10 + 1 = 36
            redRemaining = redStarts ? 13 : 12;
            blueRemaining = redStarts ? 12 : 13;

            document.getElementById('red-starter').style.display = redStarts ? 'inline-block' : 'none';
            document.getElementById('blue-starter').style.display = redStarts ? 'none' : 'inline-block';
            document.getElementById('red-box').classList.toggle('starter', redStarts);
            document.getElementById('blue-box').classList.toggle('starter', !redStarts);

            let roles = [
                ...Array(redRemaining).fill('red'),
                ...Array(blueRemaining).fill('blue'),
                ...Array(10).fill('neutral'),
                'assassin'
            ];
            roles = shuffle(roles);

            cards = selected.map((name, i) => ({
                name,
                role: roles[i],
                revealed: false
            }));

            updateHUD();
            renderBoard();
        }

        function updateHUD() {
            document.getElementById('red-score').innerText = redRemaining;
            document.getElementById('blue-score').innerText = blueRemaining;
            const turnEl = document.getElementById('turn-text');
            if (gameOver) return;
            turnEl.innerText = currentTurn === 'red' ? 'دور الفريق الأحمر 🔴' : 'دور الفريق الأزرق 🔵';
            turnEl.style.borderColor = currentTurn === 'red' ? 'rgba(244, 63, 94, 0.5)' : 'rgba(59, 130, 246, 0.5)';
        }

        function endTurn() {
            if (gameOver) return;
            currentTurn = currentTurn === 'red' ? 'blue' : 'red';
            updateHUD();
        }

        function renderBoard() {
            const board = document.getElementById('board');
            board.innerHTML = '';

            cards.forEach((card, index) => {
                const el = document.createElement('div');
                el.className = `card ${card.role}${card.revealed ? ' revealed' : ''}`;
                el.dataset.num = index + 1;
                el.innerText = card.name;
                el.onclick = () => revealCard(index);
                board.appendChild(el);
            });
        }

        function revealCard(index) {
            if (gameOver || cards[index].revealed) return;

            const card = cards[index];
            card.revealed = true;

            if (card.role === 'red') redRemaining--;
            if (card.role === 'blue') blueRemaining--;

            updateHUD();
            renderBoard();

            const banner = document.getElementById('banner');
            if (card.role === 'assassin') {
                gameOver = true;
                const winner = currentTurn === 'red' ? 'الأزرق 🔵' : 'الأحمر 🔴';
                banner.innerText = `💀 تم كشف القاتل! فاز الفريق ${winner}`;
                banner.style.color = '#fda4af';
                revealAll();
                return;
            }

            if (redRemaining === 0) {
                gameOver = true;
                banner.innerText = '🏆 انتهت الجولة! فاز الفريق الأحمر 🔴';
                banner.style.color = '#fda4af';
                revealAll();
                return;
            }

            if (blueRemaining === 0) {
                gameOver = true;
                banner.innerText = '🏆 انتهت الجولة! فاز الفريق الأزرق 🔵';
                banner.style.color = '#93c5fd';
                revealAll();
                return;
            }

            // إذا كشف الفريق بطاقة ليست له، ينتقل الدور تلقائياً
            if (card.role !== currentTurn) {
                endTurn();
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
            board.classList.toggle('spymaster-mode', isSpymaster);
            btn.classList.toggle('active', isSpymaster);
            btn.innerText = isSpymaster ? '🙈 إخفاء وضع القائد' : '👁️ وضع القائد';
        }

        initGame();
    </script>
</body>
</html>
