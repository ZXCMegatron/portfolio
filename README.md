
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Портфолио</title>
    <style>
        :root {
            --bg-color: #121212;
            --card-bg: #1e1e1e;
            --text-main: #f5f5f5;
            --text-muted: #a0a0a0;
            --accent: #4a90e2;
            --tag-bg: #2a2a2a;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 40px 20px;
            line-height: 1.5;
        }

        .container {
            max-width: 700px;
            margin: 0 auto;
        }

        .category-title {
            font-size: 1.4rem;
            font-weight: 600;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1.5px;
            margin: 40px 0 20px 0;
            border-bottom: 1px solid #333;
            padding-bottom: 10px;
        }

        .category-title:first-child {
            margin-top: 0;
        }

        .track-card {
            background: var(--card-bg);
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s ease;
        }

        .track-card:hover {
            transform: translateY(-2px);
        }

        .track-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 15px;
        }

        .track-title {
            font-size: 1.2rem;
            font-weight: 500;
            margin: 0;
        }

        .role-tags {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .tag {
            background: var(--tag-bg);
            color: var(--text-muted);
            font-size: 0.75rem;
            padding: 4px 10px;
            border-radius: 12px;
            border: 1px solid #333;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        audio {
            width: 100%;
            height: 40px;
            border-radius: 4px;
            outline: none;
        }

        /* Небольшая стилизация стандартного плеера для хрома/сафари */
        audio::-webkit-media-controls-panel {
            background-color: #2a2a2a;
        }
        audio::-webkit-media-controls-current-time-display,
        audio::-webkit-media-controls-time-remaining-display {
            color: var(--text-main);
        }
    </style>
</head>
<body>
    <div class="container">
        
        <!-- Категория: Рок -->
        <div class="category-title">Легкий рок</div>

        <div class="track-card">
            <div class="track-header">
                <h3 class="track-title">Твоя Чёрная Кассета - Дура</h3>
                <div class="role-tags">
					<span class="tag">Запись</span>
                    <span class="tag">Сведение</span>
                    <span class="tag">Мастеринг</span>
                </div>
            </div>
            <audio controls preload="metadata">
                <source src="assets/audio/Твоя Чёрная Кассета - Дура.mp3" type="audio/mpeg">
            </audio>
        </div>

        <div class="track-card">
            <div class="track-header">
                <h3 class="track-title">Твоя Чёрная Кассета - В такт</h3>
                <div class="role-tags">
                    <span class="tag">Аранжировка барабанов</span>
                    <span class="tag">Запись</span>
                    <span class="tag">Сведение</span>
					<span class="tag">Мастеринг</span>
                </div>
            </div>
            <audio controls preload="metadata">
                <source src="assets/audio/Твоя Чёрная Кассета - В такт.mp3" type="audio/mpeg">
            </audio>
        </div>

		<div class="track-card">
            <div class="track-header">
                <h3 class="track-title">Рекурсия — Одеяло облаков</h3>
                <div class="role-tags">
                    <span class="tag">Аранжировка</span>
					<span class="tag">Сведение</span>
					<span class="tag">Мастеринг</span>
					<span class="tag">Продюсирование</span>
                </div>
            </div>
            <audio controls preload="metadata">
                <source src="assets/audio/Рекурсия - Одеяло облаков.mp3" type="audio/mpeg">
            </audio>
        </div>
		
        <!-- Категория: Металл -->
        <div class="category-title">Металл</div>
        
        <div class="track-card">
            <div class="track-header">
                <h3 class="track-title">Ishemia</h3>
                <div class="role-tags">
                    <span class="tag">Сведение</span>
                    <span class="tag">Мастеринг</span>
                </div>
            </div>
            <audio controls preload="metadata">
                <source src="assets/audio/Ishemia.mp3" type="audio/mpeg">
            </audio>
        </div>

        <!-- Категория: Электронная музыка -->
        <div class="category-title">Электронная музыка</div>
        
        <div class="track-card">
            <div class="track-header">
                <h3 class="track-title">ØV3RDRIV3</h3>
                <div class="role-tags">
                    <span class="tag">Аранжировка</span>
                    <span class="tag">Саунд-дизайн</span>
					<span class="tag">Сведение</span>
					<span class="tag">Мастеринг</span>
                </div>
            </div>
            <audio controls preload="metadata">
                <source src="assets/audio/ØV3RDRIV3.mp3" type="audio/mpeg">
            </audio>
        </div>

        <div class="track-card">
            <div class="track-header">
                <h3 class="track-title">Реактив - Маленький принц</h3>
                <div class="role-tags">
                    <span class="tag">Саунд-дизайн</span>
					<span class="tag">Сведение</span>
					<span class="tag">Мастеринг</span>
                </div>
            </div>
            <audio controls preload="metadata">
                <source src="assets/audio/Маленький принц.mp3" type="audio/mpeg">
            </audio>
        </div>

    </div>
</body>
</html>
