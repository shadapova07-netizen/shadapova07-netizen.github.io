<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Приглашение на встречу</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Segoe UI', Tahoma, sans-serif;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 20px;
  }

  .card {
    background: #fff;
    border-radius: 24px;
    padding: 48px 40px;
    max-width: 520px;
    width: 100%;
    text-align: center;
    box-shadow: 0 25px 60px rgba(0, 0, 0, 0.3);
    animation: appear 0.6s ease;
  }

  @keyframes appear {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .envelope { font-size: 56px; margin-bottom: 12px; }

  h1 { font-size: 30px; color: #333; margin-bottom: 8px; }

  .subtitle { color: #888; font-size: 16px; margin-bottom: 28px; }

  .details {
    background: #f7f7fb;
    border-radius: 16px;
    padding: 22px;
    margin-bottom: 30px;
  }

  .detail {
    display: flex;
    align-items: center;
    text-align: left;
    padding: 9px 6px;
    border-bottom: 1px solid #eee;
  }

  .detail:last-child { border-bottom: none; }

  .detail .icon { font-size: 22px; margin-right: 14px; }

  .detail .label {
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: #999;
  }

  .detail .value { font-size: 16px; font-weight: 600; color: #444; }

  .question {
    font-size: 20px;
    font-weight: 700;
    color: #333;
    margin-bottom: 16px;
  }

  .btn {
    display: block;
    width: 100%;
    padding: 14px;
    margin: 10px 0;
    font-size: 16px;
    font-weight: 600;
    border: 2px solid #e3e3ef;
    border-radius: 14px;
    background: #fff;
    color: #444;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .btn:hover:not(:disabled) {
    border-color: #764ba2;
    color: #764ba2;
    transform: translateY(-2px);
  }

  .btn:disabled { opacity: 0.45; cursor: default; }

  .btn.selected {
    background: #764ba2;
    border-color: #764ba2;
    color: #fff;
    opacity: 1;
    transform: none;
  }

  .thanks {
    display: none;
    margin-top: 14px;
    color: #4a9d5b;
    font-size: 15px;
    font-weight: 600;
  }

  .thanks.visible { display: block; animation: appear 0.4s ease; }

  .footer {
    margin-top: 26px;
    font-size: 14px;
    color: #999;
  }

  /* Конфетти */
  .confetti {
    position: fixed;
    top: -30px;
    font-size: 24px;
    pointer-events: none;
    animation: fall 3s linear forwards;
    z-index: 10;
  }

  @keyframes fall {
    to { transform: translateY(110vh) rotate(720deg); opacity: 0.3; }
  }
</style>
</head>
<body>

<div class="card">
  <div class="envelope">💌</div>
  <h1>Вас приглашают на встречу!</h1>
  <p class="subtitle">Уютная беседа в хорошей компании</p>

  <div class="details">
    <div class="detail"><span class="icon">📅</span>
      <div><div class="label">Когда</div><div class="value">5 декабря, суббота, 14:00</div></div>
    </div>
    <div class="detail"><span class="icon">📍</span>
      <div><div class="label">Где</div><div class="value">Том Ям, ул. Толстого, 23</div></div>
    </div>
    <div class="detail"><span class="icon">🎉</span>
      <div><div class="label">Повод</div><div class="value">Уютная беседа</div></div>
    </div>
    <div class="detail"><span class="icon">🧑‍💼</span>
      <div><div class="label">Кто зовёт</div><div class="value">Александра</div></div>
    </div>
  </div>

  <p class="question">Придёте?</p>
  <div id="rsvp">
    <button class="btn" data-answer="✅ Конечно, буду!">✅ Конечно, буду!</button>
    <button class="btn" data-answer="🤔 Постараюсь прийти">🤔 Постараюсь прийти</button>
    <button class="btn" data-answer="😔 Увы, не смогу">😔 Увы, не смогу</button>
  </div>

  <p class="question" style="margin-top: 26px;">Что буду есть?</p>
  <div id="food">
    <button class="btn" data-food="🍜 Том Ям">🍜 Том Ям</button>
    <button class="btn" data-food="🍤 Пад Тай">🍤 Пад Тай</button>
    <button class="btn" data-food="🌶 Пад Капао">🌶 Пад Капао</button>
    <button class="btn" data-food="🤔 Ещё не решил(а)">🤔 Ещё не решил(а)</button>
  </div>

  <p class="thanks" id="thanks">Спасибо, ответ записан!</p>

  <p class="footer">До встречи! Если что — напишите Александре лично 😉</p>
</div>

<script>
  // Выбор одного варианта внутри группы, кнопки гаснут после ответа
  function setupGroup(groupId, key, onlyYesConfetti) {
    const group = document.getElementById(groupId);
    group.addEventListener('click', (e) => {
      const btn = e.target.closest('.btn');
      if (!btn) return;
      group.querySelectorAll('.btn').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      group.querySelectorAll('.btn').forEach(b => { if (b !== btn) b.disabled = true; });
      if (!onlyYesConfetti || btn.dataset.answer.includes('буду')) {
        document.getElementById('thanks').classList.add('visible');
      }
      if (onlyYesConfetti && btn.dataset.answer.includes('буду')) {
        confetti();
      }
    });
  }

  setupGroup('rsvp', 'answer', true);
  setupGroup('food', 'food', false);

  // Конфетти за ответ «буду!»
  function confetti() {
    const emojis = ['🎉', '🎊', '🥳', '✨', '💜'];
    for (let i = 0; i < 40; i++) {
      const c = document.createElement('div');
      c.className = 'confetti';
      c.textContent = emojis[Math.floor(Math.random() * emojis.length)];
      c.style.left = Math.random() * 100 + 'vw';
      c.style.animationDelay = Math.random() * 0.8 + 's';
      document.body.appendChild(c);
      setTimeout(() => c.remove(), 4000);
    }
  }
</script>

</body>
</html>
