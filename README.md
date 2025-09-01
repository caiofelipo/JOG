<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Jogo da Memória – Respeito em Ação</title>
  <meta name="description" content="Jogo da memória educativo sobre respeito. Encontre pares e desbloqueie dicas de convivência." />
  <style>
    :root {
      --bg: #0f172a;           /* slate-900 */
      --panel: #111827;        /* gray-900 */
      --panel-2: #0b1220;      /* dark blue tint */
      --text: #e5e7eb;         /* gray-200 */
      --muted: #94a3b8;        /* slate-400 */
      --brand: #22c55e;        /* green-500 */
      --brand-2: #16a34a;      /* green-600 */
      --accent: #60a5fa;       /* blue-400 */
      --danger: #ef4444;       /* red-500 */
      --card: #0b1220;         /* card back */
      --card-front: #0b1324;   /* card front */
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 18px;
    }

    html, body { height: 100%; }
    body {
      margin: 0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, "Helvetica Neue", Arial, "Apple Color Emoji", "Segoe UI Emoji";
      background: radial-gradient(1200px 800px at 20% 0%, #0b1220, #0f172a 60%);
      color: var(--text);
      display: grid;
      grid-template-rows: auto 1fr auto;
      gap: 16px;
      min-height: 100vh;
    }

    header {
      padding: 18px clamp(16px, 4vw, 32px) 0;
    }
    .title {
      display: flex; align-items: center; gap: 12px;
      font-weight: 800; letter-spacing: .2px; font-size: clamp(20px, 4vw, 28px);
    }
    .title .logo {
      width: 40px; height: 40px; display: grid; place-items: center;
      background: linear-gradient(135deg, var(--brand), var(--accent));
      border-radius: 12px; box-shadow: var(--shadow);
      font-size: 22px;
    }

    .toolbar {
      margin-top: 12px;
      display: flex; flex-wrap: wrap; gap: 12px; align-items: center;
    }
    .panel {
      background: linear-gradient(180deg, rgba(255,255,255,0.03), rgba(0,0,0,0.15));
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255,255,255,.08);
      border-radius: var(--radius);
      padding: 10px 12px;
      box-shadow: var(--shadow);
    }
    .stats { display: flex; gap: 14px; align-items: center; }
    .stats .pill { background: rgba(255,255,255,.06); border-radius: 999px; padding: 6px 10px; font-size: 14px; color: var(--muted); }
    .stats strong { color: var(--text); }

    .controls { display: flex; gap: 8px; margin-left: auto; }
    button, select {
      background: #0f1a2e; color: var(--text); border: 1px solid rgba(255,255,255,.1);
      border-radius: 12px; padding: 10px 12px; font-weight: 600; cursor: pointer;
    }
    button:hover { filter: brightness(1.1); }
    .primary { background: linear-gradient(135deg, var(--brand), var(--brand-2)); border: none; }

    main {
      padding: 0 clamp(16px, 4vw, 32px) 24px;
      display: grid; grid-template-columns: 1fr; gap: 16px; align-content: start;
    }

    .game {
      display: grid;
      grid-template-columns: repeat(4, minmax(80px, 1fr));
      gap: clamp(10px, 2vw, 16px);
    }

    @media (min-width: 880px) {
      .game { grid-template-columns: repeat(6, minmax(90px, 1fr)); }
    }

    .card {
      perspective: 1000px; position: relative; height: 120px;
    }
    .card-inner {
      position: absolute; inset: 0; transition: transform .5s; transform-style: preserve-3d;
    }
    .card.flipped .card-inner { transform: rotateY(180deg); }
    .card.matched { pointer-events: none; }

    .face {
      position: absolute; inset: 0; display: grid; place-items: center; border-radius: 16px;
      backface-visibility: hidden; box-shadow: var(--shadow);
    }
    .front { background: linear-gradient(180deg, #0a1222, #0b1324); border: 1px solid rgba(255,255,255,.08); }
    .back {
      background: radial-gradient(400px 220px at 30% 10%, rgba(255,255,255,.06), rgba(0,0,0,.4)), linear-gradient(180deg, #0a1222, #0b1324);
      border: 1px solid rgba(255,255,255,.12);
      transform: rotateY(180deg);
    }

    .emoji { font-size: 40px; }
    .label { font-size: 12px; color: var(--muted); padding: 0 8px; text-align: center; line-height: 1.2; }

    .tip-area { margin-top: 8px; }
    .tip { display: none; }
    .tip.show { display: block; }
    .tip .bubble { background: rgba(34,197,94,.12); border: 1px solid rgba(34,197,94,.35); color: #cde8d6; padding: 10px 12px; border-radius: 12px; }

    footer { padding: 0 clamp(16px, 4vw, 32px) 24px; color: var(--muted); font-size: 13px; }

    .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0; }

    /* Modal */
    dialog { border: none; border-radius: 18px; padding: 0; background: #0b1324; color: var(--text); box-shadow: var(--shadow); }
    .modal { padding: 18px; min-width: min(480px, 90vw); }
    .modal h2 { margin: 0 0 10px; }
    .modal .row { display: flex; gap: 10px; flex-wrap: wrap; }
    .modal .kpi { background: rgba(255,255,255,.06); border: 1px solid rgba(255,255,255,.12); border-radius: 12px; padding: 10px 12px; }
    .modal .actions { display: flex; gap: 8px; justify-content: flex-end; margin-top: 12px; }
  </style>
</head>
<body>
  <header>
    <div class="title">
      <div class="logo" aria-hidden="true">🤝</div>
      <div>
        Jogo da Memória – <span style="color: var(--brand)">Respeito em Ação</span>
      </div>
    </div>

    <div class="toolbar">
      <div class="panel stats" aria-live="polite" aria-atomic="true">
        <div class="pill">Tempo: <strong id="tempo">00:00</strong></div>
        <div class="pill">Jogadas: <strong id="jogadas">0</strong></div>
        <div class="pill">Acertos: <strong id="acertos">0</strong></div>
      </div>
      <div class="controls">
        <label class="panel" for="nivel" style="display:flex; align-items:center; gap:8px;">
          <span class="sr-only">Nível</span>
          <select id="nivel" title="Nível de dificuldade">
            <option value="4">Fácil (4 pares)</option>
            <option value="6" selected>Médio (6 pares)</option>
            <option value="8">Difícil (8 pares)</option>
          </select>
        </label>
        <button id="btn-novo" class="primary" aria-label="Novo jogo">Novo jogo</button>
      </div>
    </div>
  </header>

  <main>
    <section class="panel">
      <div id="grid" class="game" role="grid" aria-label="Tabuleiro do jogo da memória"></div>
      <div class="tip-area">
        <div id="tip" class="tip"><p class="bubble" id="tipText"></p></div>
      </div>
    </section>
  </main>

  <footer>
    Feito para aprender e praticar o respeito no dia a dia. Dica: jogue em dupla e conversem sobre cada atitude encontrada.
  </footer>

  <dialog id="win">
    <div class="modal">
      <h2>🎉 Parabéns! Você completou o jogo</h2>
      <div class="row">
        <div class="kpi">Tempo: <strong id="win-tempo">00:00</strong></div>
        <div class="kpi">Jogadas: <strong id="win-jogadas">0</strong></div>
        <div class="kpi">Acertos: <strong id="win-acertos">0</strong></div>
      </div>
      <div class="actions">
        <button id="btn-share">Compartilhar resultado</button>
        <button class="primary" id="btn-restart">Jogar de novo</button>
      </div>
    </div>
  </dialog>

  <script>
    // ======= Conteúdo educativo: pares de respeito =======
    // Cada item tem: id, emoji (para não depender de imagens), label e uma dica exibida no acerto
    const BASE_PARES = [
      { id: 'idoso', emoji: '🧓', label: 'Respeitar os mais velhos', dica: 'Valorize a experiência: ofereça ajuda e escute com paciência.' },
      { id: 'diversidade', emoji: '🌎', label: 'Respeitar as diferenças', dica: 'Cada pessoa é única. Trate todas com igualdade e empatia.' },
      { id: 'ouvir', emoji: '👂', label: 'Ouvir com atenção', dica: 'Olhe nos olhos, não interrompa e tente compreender antes de responder.' },
      { id: 'natureza', emoji: '🌱', label: 'Cuidar da natureza', dica: 'Jogue lixo no lixo, economize água e recicle quando possível.' },
      { id: 'compartilhar', emoji: '🤲', label: 'Compartilhar', dica: 'Dividir o que temos fortalece amizades e cria confiança.' },
      { id: 'educacao', emoji: '🙏', label: 'Ser educado', dica: 'Palavras mágicas: por favor, obrigado, com licença e desculpa.' },
      { id: 'regras', emoji: '📏', label: 'Respeitar regras', dica: 'Regras existem para proteger todos. Cumpri-las é um ato de respeito.' },
      { id: 'animais', emoji: '🐾', label: 'Respeitar animais', dica: 'Cuidar, alimentar e nunca maltratar. Eles sentem e confiam na gente.' },
    ];

    // ======= Estado do jogo =======
    let gridEl = document.getElementById('grid');
    let tipEl = document.getElementById('tip');
    let tipTextEl = document.getElementById('tipText');
    let nivelEl = document.getElementById('nivel');
    let tempoEl = document.getElementById('tempo');
    let jogadasEl = document.getElementById('jogadas');
    let acertosEl = document.getElementById('acertos');
    let btnNovo = document.getElementById('btn-novo');

    let winDialog = document.getElementById('win');
    let winTempo = document.getElementById('win-tempo');
    let winJogadas = document.getElementById('win-jogadas');
    let winAcertos = document.getElementById('win-acertos');
    let btnRestart = document.getElementById('btn-restart');
    let btnShare = document.getElementById('btn-share');

    let firstClick = false;
    let timerInterval = null;
    let seconds = 0;
    let jogadas = 0;
    let acertos = 0;
    let travado = false;
    let abertos = [];
    let totalPares = 0;

    function fmtTime(s) {
      const m = Math.floor(s / 60).toString().padStart(2, '0');
      const r = (s % 60).toString().padStart(2, '0');
      return `${m}:${r}`;
    }

    function startTimer() {
      if (timerInterval) return;
      timerInterval = setInterval(() => {
        seconds++; tempoEl.textContent = fmtTime(seconds);
      }, 1000);
    }

    function stopTimer() { clearInterval(timerInterval); timerInterval = null; }

    function resetStats() {
      firstClick = false; seconds = 0; tempoEl.textContent = '00:00';
      jogadas = 0; jogadasEl.textContent = '0';
      acertos = 0; acertosEl.textContent = '0';
      tipEl.classList.remove('show'); tipTextEl.textContent = '';
      abertos = []; travado = false;
    }

    function shuffle(arr) {
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function criarDeck(qtdPares) {
      const pares = BASE_PARES.slice(0, qtdPares);
      totalPares = pares.length;
      const cards = pares.flatMap((p, idx) => {
        const base = { key: p.id, emoji: p.emoji, label: p.label, dica: p.dica };
        return [ { ...base, uid: `${p.id}-A` }, { ...base, uid: `${p.id}-B` } ];
      });
      return shuffle(cards);
    }

    function renderGrid(cards) {
      gridEl.innerHTML = '';
      cards.forEach((c, index) => {
        const card = document.createElement('button');
        card.className = 'card';
        card.setAttribute('role', 'gridcell');
        card.setAttribute('aria-label', 'Carta virada para baixo');
        card.dataset.key = c.key;
        card.dataset.uid = c.uid;
        card.innerHTML = `
          <div class="card-inner">
            <div class="face front" aria-hidden="true">
              <div class="emoji">🎴</div>
            </div>
            <div class="face back">
              <div>
                <div class="emoji" aria-hidden="true">${c.emoji}</div>
                <div class="label">${c.label}</div>
              </div>
            </div>
          </div>`;

        card.addEventListener('click', () => virarCarta(card, c));
        gridEl.appendChild(card);
      });
    }

    function virarCarta(cardEl, data) {
      if (travado) return;
      if (cardEl.classList.contains('flipped')) return;

      if (!firstClick) { firstClick = true; startTimer(); }

      cardEl.classList.add('flipped');
      abertos.push({ el: cardEl, data });

      if (abertos.length === 2) {
        travado = true;
        jogadas++; jogadasEl.textContent = String(jogadas);

        const [a, b] = abertos;
        if (a.data.key === b.data.key) {
          // Match!
          setTimeout(() => {
            a.el.classList.add('matched');
            b.el.classList.add('matched');
            acertos++; acertosEl.textContent = String(acertos);
            mostrarDica(a.data);
            abertos = []; travado = false;
            checarVitoria();
          }, 350);
        } else {
          // Not a match
          setTimeout(() => {
            a.el.classList.remove('flipped');
            b.el.classList.remove('flipped');
            abertos = []; travado = false;
          }, 700);
        }
      }
    }

    function mostrarDica(item) {
      tipTextEl.textContent = `Dica de respeito: ${item.dica}`;
      tipEl.classList.add('show');
    }

    function checarVitoria() {
      if (acertos === totalPares) {
        stopTimer();
        winTempo.textContent = fmtTime(seconds);
        winJogadas.textContent = String(jogadas);
        winAcertos.textContent = String(acertos);
        winDialog.showModal();
      }
    }

    function novoJogo() {
      stopTimer();
      resetStats();
      const qtd = parseInt(nivelEl.value, 10);
      const deck = criarDeck(qtd);
      renderGrid(deck);
    }

    btnNovo.addEventListener('click', novoJogo);
    nivelEl.addEventListener('change', novoJogo);

    btnRestart.addEventListener('click', () => { winDialog.close(); novoJogo(); });

    btnShare.addEventListener('click', async () => {
      const texto = `Joguei o Jogo da Memória – Respeito em Ação e finalizei em ${fmtTime(seconds)} com ${jogadas} jogadas!`;
      if (navigator.share) {
        try { await navigator.share({ title: 'Respeito em Ação', text: texto }); }
        catch (_) { /* usuário cancelou */ }
      } else {
        navigator.clipboard.writeText(texto);
        alert('Resultado copiado para a área de transferência!');
      }
    });

    // Inicializa
    novoJogo();

    // ======= Personalização rápida =======
    // Para incluir novos pares, adicione ao array BASE_PARES mantendo o formato.
    // Exemplo:
    // BASE_PARES.push({ id: 'gentileza', emoji: '💬', label: 'Falar com respeito', dica: 'Evite gritar e xingar. Use um tom calmo.' });
  </script>
</body>
</html>
