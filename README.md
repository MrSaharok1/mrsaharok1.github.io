# MrSaharok — Анимированный ник

Пиксельная сетка с пошаговым появлением ника **MrSaharok**.

## Код (скопируй и вставь в свой HTML)

```html
<!-- HTML контейнер -->
<div class="relative w-full overflow-x-auto no-scrollbar flex justify-center bg-transparent border border-white/[0.05] rounded-2xl p-4 min-h-[160px] items-center">
    <div id="pixel-grid" class="contrib-grid scale-90 sm:scale-100 origin-center"></div>
</div>

<!-- CSS -->
<style>
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    .contrib-grid {
        display: grid;
        grid-template-columns: repeat(44, 10px);
        grid-template-rows: repeat(9, 10px);
        grid-auto-flow: column;
        gap: 3px;
        width: max-content;
        min-height: 114px;
        flex-shrink: 0;
    }

    .pixel-cell {
        width: 10px; height: 10px;
        min-width: 10px; min-height: 10px;
        flex-shrink: 0;
        border-radius: 2.5px;
        background-color: rgba(26, 17, 12, 0.35);
        border: 1px solid rgba(255, 243, 230, 0.04);
        box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.02);
        transition: background-color 0.3s ease, 
                    transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), 
                    box-shadow 0.3s ease, 
                    opacity 0.3s ease;
    }

    @media (min-width: 640px) {
        .contrib-grid {
            grid-template-columns: repeat(44, 12px);
            grid-template-rows: repeat(9, 12px);
            gap: 3px;
            min-height: 132px;
        }
        .pixel-cell {
            width: 12px; height: 12px;
            min-width: 12px; min-height: 12px;
            border-radius: 3px;
        }
    }

    .nick-pixel {
        background-color: #ffffff !important;
        box-shadow: 0 0 10px rgba(255,255,255,0.85), 0 0 4px #fbbf24, inset 0 1px 0 rgba(255,255,255,0.9);
        transform: scale(1.12);
        border-radius: 3px !important;
        z-index: 5;
    }
</style>

<!-- JS -->
<script>
    document.addEventListener('DOMContentLoaded', () => {
        const COLS = 44, ROWS = 9;
        const gridEl = document.getElementById('pixel-grid');

        const letterPatterns = {
            'M': [
                {c: 3, r: 3}, {c: 3, r: 4}, {c: 3, r: 5}, {c: 3, r: 6}, {c: 3, r: 7},
                {c: 4, r: 4}, {c: 5, r: 5}, {c: 6, r: 4},
                {c: 7, r: 3}, {c: 7, r: 4}, {c: 7, r: 5}, {c: 7, r: 6}, {c: 7, r: 7}
            ],
            'r': [
                {c: 9, r: 4}, {c: 9, r: 5}, {c: 9, r: 6}, {c: 9, r: 7},
                {c: 10, r: 4}, {c: 11, r: 4}, {c: 11, r: 5}
            ],
            'S': [
                {c: 13, r: 3}, {c: 14, r: 3}, {c: 15, r: 3},
                {c: 13, r: 4}, {c: 13, r: 5},
                {c: 14, r: 5}, {c: 15, r: 5},
                {c: 15, r: 6}, {c: 15, r: 7},
                {c: 13, r: 7}, {c: 14, r: 7}
            ],
            'a': [
                {c: 17, r: 4}, {c: 18, r: 4}, {c: 19, r: 4},
                {c: 17, r: 5}, {c: 19, r: 5},
                {c: 17, r: 6}, {c: 18, r: 6}, {c: 19, r: 6},
                {c: 17, r: 7}, {c: 19, r: 7}
            ],
            'h': [
                {c: 21, r: 3}, {c: 21, r: 4}, {c: 21, r: 5}, {c: 21, r: 6}, {c: 21, r: 7},
                {c: 22, r: 5}, {c: 23, r: 5},
                {c: 23, r: 4}, {c: 23, r: 6}, {c: 23, r: 7}
            ],
            'a2': [
                {c: 25, r: 4}, {c: 26, r: 4}, {c: 27, r: 4},
                {c: 25, r: 5}, {c: 27, r: 5},
                {c: 25, r: 6}, {c: 26, r: 6}, {c: 27, r: 6},
                {c: 25, r: 7}, {c: 27, r: 7}
            ],
            'r2': [
                {c: 29, r: 4}, {c: 29, r: 5}, {c: 29, r: 6}, {c: 29, r: 7},
                {c: 30, r: 4}, {c: 31, r: 4}, {c: 31, r: 5}
            ],
            'o': [
                {c: 33, r: 4}, {c: 34, r: 4}, {c: 35, r: 4},
                {c: 33, r: 5}, {c: 35, r: 5},
                {c: 33, r: 6}, {c: 35, r: 6},
                {c: 33, r: 7}, {c: 34, r: 7}, {c: 35, r: 7}
            ],
            'k': [
                {c: 37, r: 3}, {c: 37, r: 4}, {c: 37, r: 5}, {c: 37, r: 6}, {c: 37, r: 7},
                {c: 38, r: 5},
                {c: 39, r: 3}, {c: 39, r: 4},
                {c: 39, r: 6}, {c: 39, r: 7}
            ]
        };

        const letterOrder = ['M', 'r', 'S', 'a', 'h', 'a2', 'r2', 'o', 'k'];
        let fullNickPattern = [];
        letterOrder.forEach(letter => {
            fullNickPattern = fullNickPattern.concat(letterPatterns[letter] || []);
        });

        function initGrid() {
            if (!gridEl) return;
            gridEl.innerHTML = '';
            const cells = [];
            for (let c = 0; c < COLS; c++) {
                cells[c] = [];
                for (let r = 0; r < ROWS; r++) {
                    const cell = document.createElement('div');
                    cell.className = 'pixel-cell';
                    gridEl.appendChild(cell);
                    cells[c][r] = cell;
                }
            }

            const revealOrder = [...fullNickPattern].sort((a, b) => {
                if (a.c !== b.c) return a.c - b.c;
                return a.r - b.r;
            });

            revealOrder.forEach((pt, idx) => {
                const cell = cells[pt.c] && cells[pt.c][pt.r];
                if (!cell) return;
                const delay = idx * 22;
                setTimeout(() => {
                    cell.classList.add('nick-pixel');
                }, delay);
            });
        }

        initGrid();
    });
</script>
