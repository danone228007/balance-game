<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Баланс Мастері - Бухгалтерлік Ойын</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@500;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Rajdhani', sans-serif;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            min-height: 100vh;
            color: #fff;
            overflow-x: hidden;
        }
        
        .particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }
        
        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: #00d4ff;
            border-radius: 50%;
            animation: float 15s infinite;
            opacity: 0.6;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-100vh) rotate(720deg); opacity: 0; }
        }
        
        .container {
            position: relative;
            z-index: 1;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            text-align: center;
            padding: 40px 0;
            border-bottom: 3px solid #00d4ff;
            margin-bottom: 30px;
            position: relative;
        }
        
        h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 3.5rem;
            font-weight: 900;
            background: linear-gradient(45deg, #00d4ff, #7b2cbf, #ff006e);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-transform: uppercase;
            letter-spacing: 3px;
            animation: glow 2s ease-in-out infinite alternate;
        }
        
        @keyframes glow {
            from { filter: drop-shadow(0 0 20px #00d4ff); }
            to { filter: drop-shadow(0 0 40px #7b2cbf); }
        }
        
        .subtitle {
            font-size: 1.3rem;
            color: #a0a0a0;
            margin-top: 10px;
            letter-spacing: 2px;
        }
        
        .game-stats {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .stat-box {
            background: rgba(0, 212, 255, 0.1);
            border: 2px solid #00d4ff;
            border-radius: 15px;
            padding: 20px 40px;
            text-align: center;
            backdrop-filter: blur(10px);
            transform: perspective(500px) rotateX(10deg);
            transition: transform 0.3s;
        }
        
        .stat-box:hover {
            transform: perspective(500px) rotateX(0deg) scale(1.05);
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: #00d4ff;
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        
        .stat-value {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            font-weight: 700;
            color: #fff;
            margin-top: 5px;
        }
        
        .game-area {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin: 40px 0;
        }
        
        @media (max-width: 900px) {
            .game-area {
                grid-template-columns: 1fr;
            }
        }
        
        .balance-sheet {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(0, 212, 255, 0.3);
        }
        
        .section-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            color: #00d4ff;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .section-title::before {
            content: '▶';
            color: #ff006e;
            animation: pulse 1s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }
        
        .drop-zone {
            min-height: 300px;
            background: rgba(0, 0, 0, 0.3);
            border: 3px dashed #00d4ff;
            border-radius: 15px;
            padding: 20px;
            transition: all 0.3s;
        }
        
        .drop-zone.drag-over {
            background: rgba(0, 212, 255, 0.2);
            border-color: #ff006e;
            transform: scale(1.02);
        }
        
        .drop-zone-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 2px solid rgba(0, 212, 255, 0.3);
        }
        
        .drop-zone-title {
            font-size: 1.2rem;
            font-weight: 700;
            color: #fff;
        }
        
        .drop-zone-total {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.3rem;
            color: #00ff88;
        }
        
        .items-container {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            min-height: 100px;
        }
        
        .draggable-item {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 12px 20px;
            border-radius: 25px;
            cursor: move;
            font-size: 0.95rem;
            font-weight: 600;
            transition: all 0.3s;
            border: 2px solid transparent;
            user-select: none;
            position: relative;
            overflow: hidden;
        }
        
        .draggable-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            transition: left 0.5s;
        }
        
        .draggable-item:hover::before {
            left: 100%;
        }
        
        .draggable-item:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.5);
            border-color: #fff;
        }
        
        .draggable-item.dragging {
            opacity: 0.5;
            transform: scale(0.9);
        }
        
        .draggable-item.correct {
            background: linear-gradient(135deg, #00ff88 0%, #00d4ff 100%);
            animation: correctPulse 0.5s;
        }
        
        @keyframes correctPulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
        
        .draggable-item.wrong {
            background: linear-gradient(135deg, #ff006e 0%, #ff4444 100%);
            animation: shake 0.5s;
        }
        
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-10px); }
            75% { transform: translateX(10px); }
        }
        
        .items-bank {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 20px;
            padding: 30px;
            margin-top: 30px;
        }
        
        .items-bank-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.3rem;
            color: #ff006e;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .quiz-section {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 0, 110, 0.3);
        }
        
        .question-card {
            background: rgba(0, 0, 0, 0.4);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
            border-left: 5px solid #00d4ff;
        }
        
        .question-text {
            font-size: 1.2rem;
            margin-bottom: 20px;
            line-height: 1.6;
        }
        
        .options-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }
        
        .option-btn {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 255, 0.2);
            color: #fff;
            padding: 15px 20px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            font-family: 'Rajdhani', sans-serif;
            font-weight: 600;
            transition: all 0.3s;
            text-align: left;
        }
        
        .option-btn:hover {
            background: rgba(0, 212, 255, 0.2);
            border-color: #00d4ff;
            transform: translateX(5px);
        }
        
        .option-btn.correct {
            background: rgba(0, 255, 136, 0.3);
            border-color: #00ff88;
            animation: correctAnswer 0.5s;
        }
        
        .option-btn.wrong {
            background: rgba(255, 0, 110, 0.3);
            border-color: #ff006e;
            animation: wrongAnswer 0.5s;
        }
        
        @keyframes correctAnswer {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); background: rgba(0, 255, 136, 0.5); }
            100% { transform: scale(1); }
        }
        
        @keyframes wrongAnswer {
            0% { transform: translateX(0); }
            25% { transform: translateX(-10px); }
            75% { transform: translateX(10px); }
            100% { transform: translateX(0); }
        }
        
        .progress-bar {
            width: 100%;
            height: 10px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 5px;
            overflow: hidden;
            margin: 20px 0;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #00d4ff, #7b2cbf, #ff006e);
            width: 0%;
            transition: width 0.5s ease;
            border-radius: 5px;
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
            flex-wrap: wrap;
        }
        
        .btn {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.1rem;
            font-weight: 700;
            padding: 15px 40px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            text-transform: uppercase;
            letter-spacing: 2px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        
        .btn-primary {
            background: linear-gradient(45deg, #00d4ff, #7b2cbf);
            color: #fff;
            box-shadow: 0 10px 30px rgba(0, 212, 255, 0.4);
        }
        
        .btn-secondary {
            background: transparent;
            color: #00d4ff;
            border: 3px solid #00d4ff;
        }
        
        .btn:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 0 20px 40px rgba(0, 212, 255, 0.6);
        }
        
        .btn:active {
            transform: translateY(-2px);
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            backdrop-filter: blur(10px);
        }
        
        .modal-content {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            border: 3px solid #00d4ff;
            border-radius: 30px;
            padding: 50px;
            text-align: center;
            max-width: 600px;
            animation: modalPop 0.5s;
            position: relative;
            overflow: hidden;
        }
        
        .modal-content::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: conic-gradient(from 0deg, transparent, #00d4ff, transparent 30%);
            animation: rotate 4s linear infinite;
            opacity: 0.3;
        }
        
        @keyframes rotate {
            100% { transform: rotate(360deg); }
        }
        
        @keyframes modalPop {
            0% { transform: scale(0.5); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        
        .modal-inner {
            position: relative;
            z-index: 1;
        }
        
        .modal h2 {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: #00ff88;
        }
        
        .modal p {
            font-size: 1.3rem;
            margin-bottom: 30px;
            line-height: 1.6;
        }
        
        .score-display {
            font-family: 'Orbitron', sans-serif;
            font-size: 4rem;
            color: #00d4ff;
            margin: 20px 0;
            text-shadow: 0 0 30px #00d4ff;
        }
        
        .formula-box {
            background: rgba(0, 212, 255, 0.1);
            border: 2px solid #00d4ff;
            border-radius: 15px;
            padding: 20px;
            margin: 20px 0;
            text-align: center;
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            color: #00ff88;
        }
        
        .hint-box {
            background: rgba(255, 193, 7, 0.1);
            border-left: 4px solid #ffc107;
            padding: 15px;
            margin: 15px 0;
            border-radius: 0 10px 10px 0;
            font-size: 0.95rem;
            color: #ffc107;
        }
        
        .timer {
            font-family: 'Orbitron', sans-serif;
            font-size: 2rem;
            color: #ff006e;
            text-align: center;
            margin: 20px 0;
        }
        
        .level-indicator {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 20px 0;
        }
        
        .level-dot {
            width: 15px;
            height: 15px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.2);
            transition: all 0.3s;
        }
        
        .level-dot.active {
            background: #00d4ff;
            box-shadow: 0 0 20px #00d4ff;
            transform: scale(1.3);
        }
        
        .level-dot.completed {
            background: #00ff88;
        }
        
        .achievement {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: linear-gradient(135deg, #ffd700, #ffaa00);
            color: #000;
            padding: 20px 30px;
            border-radius: 15px;
            font-family: 'Orbitron', sans-serif;
            font-weight: 700;
            transform: translateX(400px);
            transition: transform 0.5s;
            z-index: 100;
            box-shadow: 0 10px 30px rgba(255, 215, 0, 0.5);
        }
        
        .achievement.show {
            transform: translateX(0);
        }
        
        .achievement-title {
            font-size: 0.9rem;
            text-transform: uppercase;
            opacity: 0.8;
        }
        
        .achievement-text {
            font-size: 1.2rem;
            margin-top: 5px;
        }
        
        @media (max-width: 600px) {
            h1 { font-size: 2rem; }
            .stat-box { padding: 15px 25px; }
            .options-grid { grid-template-columns: 1fr; }
            .modal-content { padding: 30px 20px; }
        }
    </style>
</head>
<body>
    <div class="particles" id="particles"></div>
    
    <div class="container">
        <header>
            <h1>⚖️ Баланс Мастері</h1>
            <p class="subtitle">Бухгалтерлік балансқа негізделген интерактивті ойын</p>
            <div class="level-indicator" id="levelIndicator"></div>
        </header>
        
        <div class="timer" id="timer">⏱️ 05:00</div>
        
        <div class="game-stats">
            <div class="stat-box">
                <div class="stat-label">Ұпай</div>
                <div class="stat-value" id="score">0</div>
            </div>
            <div class="stat-box">
                <div class="stat-label">Деңгей</div>
                <div class="stat-value" id="level">1</div>
            </div>
            <div class="stat-box">
                <div class="stat-label">Дұрыс жауап</div>
                <div class="stat-value" id="correct">0</div>
            </div>
        </div>
        
        <div class="progress-bar">
            <div class="progress-fill" id="progressFill"></div>
        </div>
        
        <div class="game-area" id="gameArea">
            <!-- Game content will be dynamically loaded -->
        </div>
        
        <div class="controls">
            <button class="btn btn-primary" onclick="game.checkAnswer()">✓ Тексеру</button>
            <button class="btn btn-secondary" onclick="game.showHint()">💡 Көмек</button>
            <button class="btn btn-secondary" onclick="game.resetLevel()">🔄 Қайта бастау</button>
        </div>
        
        <div class="formula-box">
            <strong>Негізгі формула:</strong> Актив = Меншікті капитал + Міндеттемелер
        </div>
    </div>
    
    <div class="modal" id="modal">
        <div class="modal-content">
            <div class="modal-inner">
                <h2 id="modalTitle">Құттықтаймыз!</h2>
                <div class="score-display" id="modalScore">0</div>
                <p id="modalText">Сіз деңгейді сәтті аяқтадыңыз!</p>
                <button class="btn btn-primary" onclick="game.nextLevel()">Келесі деңгей ▶</button>
            </div>
        </div>
    </div>
    
    <div class="achievement" id="achievement">
        <div class="achievement-title">Жетістік ашылды!</div>
        <div class="achievement-text" id="achievementText">Баланс сарайы</div>
    </div>

    <script>
        // Create floating particles
        function createParticles() {
            const container = document.getElementById('particles');
            for (let i = 0; i < 50; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 15 + 's';
                particle.style.animationDuration = (10 + Math.random() * 10) + 's';
                container.appendChild(particle);
            }
        }
        createParticles();
        
        // Game Data based on the textbook (Chapter 4: Бухгалтерлік баланс)
        const gameData = {
            levels: [
                {
                    type: 'drag',
                    title: 'Деңгей 1: Активтер мен Пассивтер',
                    description: 'Мәндерді дұрыс бағанаға сүйреңіз',
                    hint: 'Активтер - кәсіпорынның ресурстары, Пассивтер - кәсіпорынның міндеттемелері мен капиталы',
                    items: [
                        { text: 'Ақша қаражаттары', value: 780900, type: 'active', correct: true },
                        { text: 'Қысқа мерзімді банк несиесі', value: 250000, type: 'passive', correct: true },
                        { text: 'Негізгі құралдар', value: 850000, type: 'active', correct: true },
                        { text: 'Жарғылық капитал', value: 500000, type: 'passive', correct: true },
                        { text: 'Қорлар', value: 255000, type: 'active', correct: true },
                        { text: 'Резервтік капитал', value: 265600, type: 'passive', correct: true },
                        { text: 'Дебиторлық берешек', value: 325500, type: 'active', correct: true },
                        { text: 'Бөлінбеген пайда', value: 535800, type: 'passive', correct: true }
                    ]
                },
                {
                    type: 'quiz',
                    title: 'Деңгей 2: Баланс формуласы',
                    description: 'Дұрыс жауапты таңдаңыз',
                    hint: 'Екі жақтылық (екі жақтылық) қағидасы: Актив = Меншікті капитал + Міндеттемелер',
                    questions: [
                        {
                            question: 'Бухгалтерлік баланстың негізгі формуласы қандай?',
                            options: [
                                'Актив = Меншікті капитал - Міндеттемелер',
                                'Актив = Меншікті капитал + Міндеттемелер',
                                'Актив = Міндеттемелер - Капитал',
                                'Пассив = Актив + Капитал'
                            ],
                            correct: 1
                        },
                        {
                            question: 'Баланс валютасы дегеніміз не?',
                            options: [
                                'Активтер мен пассивтердің айырмасы',
                                'Активтер мен пассивтердің қорытындысы',
                                'Тек активтердің қорытындысы',
                                'Тек пассивтердің қорытындысы'
                            ],
                            correct: 1
                        },
                        {
                            question: 'Қысқа мерзімді активтерге не жатады?',
                            options: [
                                'Негізгі құралдар',
                                'Ақша қаражаттары',
                                'Жарғылық капитал',
                                'Ұзақ мерзімді банк несиесі'
                            ],
                            correct: 1
                        }
                    ]
                },
                {
                    type: 'drag',
                    title: 'Деңгей 3: Операциялардың балансқа әсері',
                    description: 'Операцияларды төрт типке бөлініз',
                    hint: '4.1-кестеге сәйкес: 1) Активтер құрамында, 2) Пассивтер құрамында, 3) Активтер мен пассивтердің көбеюінде, 4) Активтер мен пассивтердің азаюында',
                    items: [
                        { text: 'Кассаға ақша түсті (банктен)', value: 500000, type: 'active', correct: true },
                        { text: 'Резервтік капиталға пайда аударылады', value: 250000, type: 'passive', correct: true },
                        { text: 'Материалдар келіп түсті (жабдықтаушыдан)', value: 350000, type: 'both-plus', correct: true },
                        { text: 'Еңбек ақы төленді', value: 950000, type: 'both-minus', correct: true },
                        { text: 'Банктен несие алынды', value: 1000000, type: 'both-plus', correct: true },
                        { text: 'Дивидендтер төленді', value: 300000, type: 'both-minus', correct: true }
                    ]
                },
                {
                    type: 'quiz',
                    title: 'Деңгей 4: Баланс түрлері',
                    description: 'Кітаптағы 4.2-кестеге сәйкес жауап беріңіз',
                    hint: 'Баланс құрылу уақытына қарай: бастапқы, аралық, қорытынды баланс',
                    questions: [
                        {
                            question: 'Кәсіпорын алғаш құрылған кезде жасалған баланс қалай аталады?',
                            options: [
                                'Аралық баланс',
                                'Бастапқы баланс',
                                'Қорытынды баланс',
                                'Жылдық баланс'
                            ],
                            correct: 1
                        },
                        {
                            question: 'Қазақстанда қазіргі кезде қолданылатын бухгалтерлік баланс қай санатқа жатады?',
                            options: [
                                'Брутто-баланс',
                                'Нетто-баланс',
                                'Тазартылған баланс',
                                'Шоғырландырылған баланс'
                            ],
                            correct: 1
                        },
                        {
                            question: 'Баланстың актив бөлігі неше бөлімнен тұрады?',
                            options: [
                                '2 бөлімнен',
                                '3 бөлімнен',
                                '4 бөлімнен',
                                '5 бөлімнен'
                            ],
                            correct: 0
                        }
                    ]
                },
                {
                    type: 'challenge',
                    title: 'Деңгей 5: Баланс құру (Сұңқар ЖШС)',
                    description: 'Берілген мәліметтер бойынша баланс құрыңыз',
                    hint: '4.1-кестедегі мәліметтерді пайдаланыңыз. Активтер мен пассивтерді топтастырып, сомаларды есептеңіз',
                    data: {
                        assets: [
                            { name: 'Ұзақ мерзімді банк несиесі', value: 287060 },
                            { name: 'Ыдыс және ыдыстық материалдар', value: 12320 },
                            { name: 'Резервтік капитал', value: 127300 },
                            { name: 'Алдағы кезеңдердің шығыстары', value: 48950 },
                            { name: 'Лицензиялық келісімдер', value: 58790 },
                            { name: 'Ағымдағы банктік шоттардағы ақша қаражаттары', value: 341320 }
                        ],
                        liabilities: [
                            { name: 'Жарғылық капитал', value: 429700 },
                            { name: 'Қысқа мерзімді банк несиесі', value: 250000 },
                            { name: 'Кассадағы ақша қаражаттары', value: 1250 },
                            { name: 'Жабдықтаушылар алдындағы қарыз', value: 113200 }
                        ]
                    }
                }
            ]
        };
        
        class BalanceGame {
            constructor() {
                this.currentLevel = 0;
                this.score = 0;
                this.correctAnswers = 0;
                this.timeLeft = 300;
                this.timerInterval = null;
                this.achievements = [];
                this.init();
            }
            
            init() {
                this.updateStats();
                this.createLevelIndicator();
                this.loadLevel();
                this.startTimer();
            }
            
            createLevelIndicator() {
                const indicator = document.getElementById('levelIndicator');
                gameData.levels.forEach((_, i) => {
                    const dot = document.createElement('div');
                    dot.className = 'level-dot' + (i === 0 ? ' active' : '');
                    indicator.appendChild(dot);
                });
            }
            
            updateLevelIndicator() {
                const dots = document.querySelectorAll('.level-dot');
                dots.forEach((dot, i) => {
                    dot.className = 'level-dot';
                    if (i < this.currentLevel) dot.classList.add('completed');
                    if (i === this.currentLevel) dot.classList.add('active');
                });
            }
            
            loadLevel() {
                const level = gameData.levels[this.currentLevel];
                const gameArea = document.getElementById('gameArea');
                
                if (level.type === 'drag') {
                    this.loadDragLevel(level, gameArea);
                } else if (level.type === 'quiz') {
                    this.loadQuizLevel(level, gameArea);
                } else if (level.type === 'challenge') {
                    this.loadChallengeLevel(level, gameArea);
                }
                
                this.updateProgress();
            }
            
            loadDragLevel(level, container) {
                container.innerHTML = `
                    <div class="balance-sheet">
                        <h3 class="section-title">${level.title}</h3>
                        <p style="margin-bottom: 20px; color: #a0a0a0;">${level.description}</p>
                        <div class="drop-zone" id="activeZone" ondrop="game.drop(event, 'active')" ondragover="game.allowDrop(event)">
                            <div class="drop-zone-header">
                                <span class="drop-zone-title">🟦 АКТИВТЕР</span>
                                <span class="drop-zone-total" id="activeTotal">0 теңге</span>
                            </div>
                            <div class="items-container" id="activeItems"></div>
                        </div>
                    </div>
                    <div class="balance-sheet">
                        <h3 class="section-title" style="color: #ff006e;">ПАССИВТЕР</h3>
                        <div class="drop-zone" id="passiveZone" ondrop="game.drop(event, 'passive')" ondragover="game.allowDrop(event)">
                            <div class="drop-zone-header">
                                <span class="drop-zone-title">🟥 ПАССИВТЕР</span>
                                <span class="drop-zone-total" id="passiveTotal">0 теңге</span>
                            </div>
                            <div class="items-container" id="passiveItems"></div>
                        </div>
                    </div>
                    <div class="items-bank" style="grid-column: 1 / -1;">
                        <div class="items-bank-title">📦 Элементтер қоры</div>
                        <div class="items-container" id="itemsBank">
                            ${level.items.map((item, i) => `
                                <div class="draggable-item" draggable="true" ondragstart="game.drag(event)" 
                                     data-value="${item.value}" data-type="${item.type}" data-index="${i}" id="item-${i}">
                                    ${item.text}<br>
                                    <small style="opacity: 0.8;">${item.value.toLocaleString()} тг</small>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                `;
                
                this.draggedItems = { active: [], passive: [] };
            }
            
            loadQuizLevel(level, container) {
                const question = level.questions[0];
                container.innerHTML = `
                    <div class="quiz-section" style="grid-column: 1 / -1;">
                        <h3 class="section-title">${level.title}</h3>
                        <p style="margin-bottom: 20px; color: #a0a0a0;">${level.description}</p>
                        <div id="quizContainer">
                            <div class="question-card">
                                <div class="question-text" id="questionText">${question.question}</div>
                                <div class="options-grid" id="optionsGrid">
                                    ${question.options.map((opt, i) => `
                                        <button class="option-btn" onclick="game.selectQuizAnswer(${i})">${opt}</button>
                                    `).join('')}
                                </div>
                            </div>
                        </div>
                        <div style="text-align: center; margin-top: 20px;">
                            <span style="color: #00d4ff;">Сұрақ: <span id="qCurrent">1</span> / ${level.questions.length}</span>
                        </div>
                    </div>
                `;
                
                this.currentQuestion = 0;
                this.quizQuestions = level.questions;
                this.quizAnswers = [];
            }
            
            loadChallengeLevel(level, container) {
                container.innerHTML = `
                    <div class="balance-sheet" style="grid-column: 1 / -1;">
                        <h3 class="section-title">🏆 ${level.title}</h3>
                        <p style="margin-bottom: 20px; color: #a0a0a0;">${level.description}</p>
                        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 30px;">
                            <div>
                                <h4 style="color: #00d4ff; margin-bottom: 15px;">Активтер</h4>
                                <div id="challengeAssets"></div>
                            </div>
                            <div>
                                <h4 style="color: #ff006e; margin-bottom: 15px;">Пассивтер</h4>
                                <div id="challengeLiabilities"></div>
                            </div>
                        </div>
                        <div style="margin-top: 30px; text-align: center;">
                            <p style="font-size: 1.2rem; margin-bottom: 15px;">Баланс валютасын есептеңіз:</p>
                            <input type="number" id="balanceInput" placeholder="Соманы енгізіңіз" 
                                   style="padding: 15px; font-size: 1.2rem; border-radius: 10px; border: 2px solid #00d4ff; background: rgba(0,0,0,0.5); color: #fff; width: 300px; text-align: center;">
                        </div>
                    </div>
                `;
                
                // Calculate correct answer
                const totalAssets = level.data.assets.reduce((sum, item) => sum + item.value, 0);
                const totalLiabilities = level.data.liabilities.reduce((sum, item) => sum + item.value, 0);
                this.challengeAnswer = totalAssets; // In a real scenario, these should match
                
                // Display items
                document.getElementById('challengeAssets').innerHTML = level.data.assets.map(item => 
                    `<div style="padding: 10px; background: rgba(0,212,255,0.1); margin: 5px 0; border-radius: 8px; display: flex; justify-content: space-between;">
                        <span>${item.name}</span>
                        <span style="color: #00ff88;">${item.value.toLocaleString()} тг</span>
                    </div>`
                ).join('');
                
                document.getElementById('challengeLiabilities').innerHTML = level.data.liabilities.map(item => 
                    `<div style="padding: 10px; background: rgba(255,0,110,0.1); margin: 5px 0; border-radius: 8px; display: flex; justify-content: space-between;">
                        <span>${item.name}</span>
                        <span style="color: #ff006e;">${item.value.toLocaleString()} тг</span>
                    </div>`
                ).join('');
            }
            
            drag(ev) {
                ev.dataTransfer.setData("text", ev.target.id);
                ev.target.classList.add('dragging');
            }
            
            allowDrop(ev) {
                ev.preventDefault();
                ev.currentTarget.classList.add('drag-over');
            }
            
            drop(ev, zone) {
                ev.preventDefault();
                ev.currentTarget.classList.remove('drag-over');
                
                const data = ev.dataTransfer.getData("text");
                const element = document.getElementById(data);
                element.classList.remove('dragging');
                
                const targetContainer = zone === 'active' ? document.getElementById('activeItems') : document.getElementById('passiveItems');
                targetContainer.appendChild(element);
                
                this.updateTotals();
            }
            
            updateTotals() {
                const activeItems = document.querySelectorAll('#activeItems .draggable-item');
                const passiveItems = document.querySelectorAll('#passiveItems .draggable-item');
                
                let activeTotal = 0;
                let passiveTotal = 0;
                
                activeItems.forEach(item => {
                    activeTotal += parseInt(item.dataset.value);
                });
                
                passiveItems.forEach(item => {
                    passiveTotal += parseInt(item.dataset.value);
                });
                
                document.getElementById('activeTotal').textContent = activeTotal.toLocaleString() + ' теңге';
                document.getElementById('passiveTotal').textContent = passiveTotal.toLocaleString() + ' теңге';
                
                // Visual feedback if balanced
                if (activeTotal === passiveTotal && activeTotal > 0) {
                    document.getElementById('activeTotal').style.color = '#00ff88';
                    document.getElementById('passiveTotal').style.color = '#00ff88';
                }
            }
            
            selectQuizAnswer(index) {
                const buttons = document.querySelectorAll('.option-btn');
                buttons.forEach((btn, i) => {
                    btn.disabled = true;
                    if (i === this.quizQuestions[this.currentQuestion].correct) {
                        btn.classList.add('correct');
                    } else if (i === index && i !== this.quizQuestions[this.currentQuestion].correct) {
                        btn.classList.add('wrong');
                    }
                });
                
                const isCorrect = index === this.quizQuestions[this.currentQuestion].correct;
                this.quizAnswers.push(isCorrect);
                
                if (isCorrect) {
                    this.score += 100;
                    this.correctAnswers++;
                    this.showAchievement('Дұрыс жауап!', '+100 ұпай');
                }
                
                setTimeout(() => {
                    this.currentQuestion++;
                    if (this.currentQuestion < this.quizQuestions.length) {
                        this.loadNextQuizQuestion();
                    } else {
                        this.finishQuiz();
                    }
                }, 1500);
                
                this.updateStats();
            }
            
            loadNextQuizQuestion() {
                const question = this.quizQuestions[this.currentQuestion];
                document.getElementById('questionText').textContent = question.question;
                document.getElementById('optionsGrid').innerHTML = question.options.map((opt, i) => `
                    <button class="option-btn" onclick="game.selectQuizAnswer(${i})">${opt}</button>
                `).join('');
                document.getElementById('qCurrent').textContent = this.currentQuestion + 1;
            }
            
            finishQuiz() {
                const correctCount = this.quizAnswers.filter(a => a).length;
                if (correctCount === this.quizQuestions.length) {
                    this.showModal('Керемет!', this.score, 'Барлық сұраққа дұрыс жауап бердіңіз!');
                } else {
                    this.showModal('Деңгей аяқталды', this.score, `${correctCount}/${this.quizQuestions.length} дұрыс жауап`);
                }
            }
            
            checkAnswer() {
                const level = gameData.levels[this.currentLevel];
                
                if (level.type === 'drag') {
                    this.checkDragAnswer(level);
                } else if (level.type === 'challenge') {
                    this.checkChallengeAnswer();
                }
            }
            
            checkDragAnswer(level) {
                const activeItems = document.querySelectorAll('#activeItems .draggable-item');
                const passiveItems = document.querySelectorAll('#passiveItems .draggable-item');
                
                let correct = 0;
                let wrong = 0;
                
                activeItems.forEach(item => {
                    const itemType = item.dataset.type;
                    if (itemType === 'active' || itemType === 'both-plus' || itemType === 'both-minus') {
                        item.classList.add('correct');
                        correct++;
                    } else {
                        item.classList.add('wrong');
                        wrong++;
                    }
                });
                
                passiveItems.forEach(item => {
                    const itemType = item.dataset.type;
                    if (itemType === 'passive' || itemType === 'both-plus' || itemType === 'both-minus') {
                        item.classList.add('correct');
                        correct++;
                    } else {
                        item.classList.add('wrong');
                        wrong++;
                    }
                });
                
                // Check if totals match (balance equation)
                let activeTotal = 0, passiveTotal = 0;
                activeItems.forEach(item => activeTotal += parseInt(item.dataset.value));
                passiveItems.forEach(item => passiveTotal += parseInt(item.dataset.value));
                
                const isBalanced = activeTotal === passiveTotal;
                
                if (wrong === 0 && isBalanced) {
                    this.score += 200;
                    this.correctAnswers++;
                    this.showAchievement('Баланс теңдігі!', '+200 ұпай');
                    setTimeout(() => this.showModal('Құттықтаймыз!', this.score, 'Баланс дұрыс құрылды!'), 1000);
                } else {
                    if (!isBalanced) {
                        alert('Ескерту: Активтер мен пассивтер сомалары тең болуы керек!');
                    }
                }
                
                this.updateStats();
            }
            
            checkChallengeAnswer() {
                const input = document.getElementById('balanceInput');
                const userAnswer = parseInt(input.value);
                
                if (userAnswer === this.challengeAnswer) {
                    this.score += 500;
                    this.correctAnswers++;
                    this.showAchievement('Баланс мастері!', '+500 ұпай');
                    this.showModal('Тамаша!', this.score, 'Сіз бухгалтерлік балансты дұрыс құрдыңыз!');
                } else {
                    input.style.borderColor = '#ff006e';
                    alert(`Дұрыс жауап: ${this.challengeAnswer.toLocaleString()} теңге. Қайта көріңіз!`);
                }
                
                this.updateStats();
            }
            
            showHint() {
                const level = gameData.levels[this.currentLevel];
                const hintBox = document.createElement('div');
                hintBox.className = 'hint-box';
                hintBox.innerHTML = `💡 <strong>Көмек:</strong> ${level.hint}`;
                
                const existing = document.querySelector('.hint-box');
                if (existing) existing.remove();
                
                document.querySelector('.game-area').insertBefore(hintBox, document.querySelector('.game-area').firstChild);
                
                this.score = Math.max(0, this.score - 25);
                this.updateStats();
            }
            
            resetLevel() {
                this.loadLevel();
            }
            
            nextLevel() {
                document.getElementById('modal').style.display = 'none';
                this.currentLevel++;
                
                if (this.currentLevel >= gameData.levels.length) {
                    this.showFinalResults();
                } else {
                    this.updateLevelIndicator();
                    this.loadLevel();
                }
            }
            
            showFinalResults() {
                document.getElementById('gameArea').innerHTML = `
                    <div class="quiz-section" style="grid-column: 1 / -1; text-align: center; padding: 60px;">
                        <h2 style="font-family: Orbitron; font-size: 3rem; color: #00ff88; margin-bottom: 30px;">
                            🏆 ОЙЫН АЯҚТАЛДЫ!
                        </h2>
                        <div style="font-size: 5rem; margin: 30px 0; color: #00d4ff; font-family: Orbitron;">
                            ${this.score}
                        </div>
                        <p style="font-size: 1.5rem; margin-bottom: 30px;">
                            Дұрыс жауаптар: ${this.correctAnswers} / ${gameData.levels.length}
                        </p>
                        <div style="background: rgba(0,212,255,0.1); border-radius: 20px; padding: 30px; margin: 30px 0;">
                            <h3 style="color: #00d4ff; margin-bottom: 20px;">Қорытынды білім:</h3>
                            <ul style="text-align: left; line-height: 2; font-size: 1.1rem;">
                                <li>✓ Бухгалтерлік баланс - бұл кәсіпорынның қаржылық жағдайын көрсететін есеп</li>
                                <li>✓ Актив = Меншікті капитал + Міндеттемелер формуласы</li>
                                <li>✓ Активтер 2 бөлімнен, пассивтер 3 бөлімнен тұрады</li>
                                <li>✓ Шаруашылық операциялары 4 типке бөлінеді</li>
                                <li>✓ Қазақстанда нетто-баланс стандарты қолданылады</li>
                            </ul>
                        </div>
                        <button class="btn btn-primary" onclick="location.reload()">🔄 Қайта ойнау</button>
                    </div>
                `;
                document.querySelector('.controls').style.display = 'none';
            }
            
            showModal(title, score, text) {
                document.getElementById('modalTitle').textContent = title;
                document.getElementById('modalScore').textContent = score;
                document.getElementById('modalText').textContent = text;
                document.getElementById('modal').style.display = 'flex';
            }
            
            showAchievement(title, text) {
                const ach = document.getElementById('achievement');
                document.getElementById('achievementText').textContent = text;
                ach.querySelector('.achievement-title').textContent = title;
                ach.classList.add('show');
                setTimeout(() => ach.classList.remove('show'), 3000);
            }
            
            updateStats() {
                document.getElementById('score').textContent = this.score;
                document.getElementById('level').textContent = this.currentLevel + 1;
                document.getElementById('correct').textContent = this.correctAnswers;
            }
            
            updateProgress() {
                const progress = ((this.currentLevel) / gameData.levels.length) * 100;
                document.getElementById('progressFill').style.width = progress + '%';
            }
            
            startTimer() {
                this.timerInterval = setInterval(() => {
                    this.timeLeft--;
                    const minutes = Math.floor(this.timeLeft / 60);
                    const seconds = this.timeLeft % 60;
                    document.getElementById('timer').textContent = 
                        `⏱️ ${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
                    
                    if (this.timeLeft <= 0) {
                        clearInterval(this.timerInterval);
                        this.showModal('Уақыт аяқталды!', this.score, 'Ойынды аяқтауға болады');
                    }
                }, 1000);
            }
        }
        
        const game = new BalanceGame();
    </script>
</body>
</html>
