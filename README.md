<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Скрипты подарков</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #0f0f0f, #1c1c1c);
      color: #f5f5f5;
    }
    header {
      background: #111;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid #f9ca24;
    }
    header h1 {
      font-size: 22px;
      color: #f9ca24;
    }
    nav {
      display: flex;
      gap: 20px;
    }
    nav button {
      background: none;
      border: none;
      color: #f5f5f5;
      font-size: 16px;
      cursor: pointer;
    }
    nav button:hover {
      color: #f9ca24;
    }
    .screen {
      display: none;
      padding: 40px 20px;
      text-align: center;
      animation: fadeIn 0.6s ease;
    }
    #welcome {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      flex-direction: column;
    }
    input, select {
      padding: 10px;
      margin: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      width: 250px;
      font-size: 16px;
    }
    button.main {
      margin: 15px;
      padding: 12px 25px;
      border: none;
      border-radius: 12px;
      font-size: 18px;
      cursor: pointer;
      background: linear-gradient(135deg, #f9ca24, #f39c12);
      color: black;
      font-weight: bold;
      transition: 0.3s;
    }
    button.main:hover {
      background: linear-gradient(135deg, #ffe97f, #f9ca24);
    }
    .card {
      background: #1e1e1e;
      border-radius: 15px;
      padding: 20px;
      margin: 20px auto;
      width: 400px;
      cursor: pointer;
      transition: 0.3s;
      box-shadow: 0 6px 15px rgba(0,0,0,0.6);
      text-align: left;
    }
    .card:hover { transform: scale(1.02); }
    .selected {
      border: 2px solid #f9ca24;
      box-shadow: 0 0 15px #f9ca24;
    }
    #result {
      margin-top: 30px;
      padding: 20px;
      background: #111;
      border-radius: 10px;
      display: none;
      white-space: pre-line;
      font-size: 16px;
      text-align: left;
    }
    #copyBtn, #tgBtn {
      display: none;
      margin: 10px;
      padding: 10px 20px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
      border: none;
    }
    #copyBtn { background: #2ecc71; color: white; }
    #tgBtn { background: #0088cc; color: white; }
    @keyframes fadeIn { from {opacity: 0;} to {opacity: 1;} }
  </style>
</head>
<body>

<header>
  <h1 id="title">Скрипты подарков</h1>
  <nav>
    <button onclick="showScreen('scripts')">⚡ <span data-lang="menu_scripts">Скрипты</span></button>
    <button onclick="showScreen('how')">ℹ <span data-lang="menu_how">Как работает</span></button>
    <button onclick="showScreen('support')">💬 <span data-lang="menu_support">Поддержка</span></button>
    <button onclick="toggleLang()">🌐 <span id="langBtn">EN</span></button>
  </nav>
</header>

<!-- Экран регистрации -->
<div id="welcome">
  <h2 data-lang="welcome">Добро пожаловать</h2>
  <p data-lang="register_text">Для продолжения войдите или зарегистрируйтесь</p>
  <input type="text" id="username" placeholder="Имя">
  <input type="password" id="password" placeholder="Пароль">
  <button class="main" onclick="login()" data-lang="btn_start">Начать</button>
</div>

<!-- Выбор скрипта -->
<div id="scripts" class="screen">
  <h2 data-lang="choose_script">Выберите скрипт</h2>
  <div id="scriptCards">
    <div class="card" data-name="Обычный" data-price="5000" data-full="Обычный скрипт проверяет подарки каждые 5 секунд и дольше (до бесконечности). Подходит для стабильной работы.">
      <h3>🎁 <span data-lang="script_basic">Обычный</span></h3>
      <p data-lang="script_basic_desc">Надёжный вариант для стабильной работы. Интервал проверки от 5 секунд до ∞.</p>
      <p><b>Цена: 5000₽ / 55$ / 4000⭐</b></p>
    </div>
    <div class="card" data-name="Премиум" data-price="13500" data-full="Премиум скрипт проверяет подарки с максимальной скоростью: от 0.2 секунд до бесконечности. Для тех, кто хочет преимущество.">
      <h3>💎 <span data-lang="script_premium">Премиум</span></h3>
      <p data-lang="script_premium_desc">Скоростной вариант для максимального преимущества. Интервал проверки от 0.2 секунд до ∞.</p>
      <p style="color:#f9ca24"><b>Цена: 13500₽ / 140$ / 12900⭐</b></p>
    </div>
  </div>
  <input type="text" id="account" placeholder="Ваш номер аккаунта">
  <select id="siteChoice">
    <option value="ready" data-lang="site_ready">Хочу готовый сайт</option>
    <option value="code" data-lang="site_code">Хочу получить код сайта</option>
  </select>
  <button class="main" onclick="showScreen('pay')" data-lang="btn_continue">Продолжить</button>
</div>

<!-- Оплата -->
<div id="pay" class="screen">
  <h2 data-lang="pay">Оплата</h2>
  <p data-lang="pay_text">Выберите валюту оплаты:</p>
  <div id="payments">
    <div class="card" data-method="₽">🇷🇺 Рубли (₽)</div>
    <div class="card" data-method="$">💵 Доллары ($)</div>
    <div class="card" data-method="⭐">⭐ Звёзды Telegram (⭐)</div>
  </div>
  <button class="main" onclick="showResult()" data-lang="btn_getmsg">Получить сообщение</button>
</div>

<!-- Итог -->
<div id="result" class="screen"></div>
<button id="copyBtn" onclick="copyText()">Скопировать</button>
<a id="tgBtn" href="https://t.me/arh_h" target="_blank">Перейти в Telegram</a>

<!-- Как работает -->
<div id="how" class="screen">
  <h2 data-lang="how_title">Как всё работает</h2>
  <p data-lang="how_text">
  1️⃣ Вы регистрируетесь и выбираете скрипт.<br>
  2️⃣ Указываете свой номер аккаунта.<br>
  3️⃣ Выбираете: готовый сайт или код сайта.<br>
  4️⃣ Указываете валюту оплаты.<br>
  5️⃣ Получаете сообщение и отправляете его владельцу (@arh_h).<br>
  6️⃣ После оплаты получаете доступ.<br><br>
  📌 Личный сайт позволяет управлять вашим скриптом: включать/выключать его и отслеживать работу в удобном интерфейсе.
  </p>
</div>

<!-- Поддержка -->
<div id="support" class="screen">
  <h2 data-lang="support_title">Поддержка</h2>
  <p>Telegram: <a href="https://t.me/juilly" target="_blank">@juilly</a></p>
</div>

<script>
  let user = null;
  let selectedScript = null;
  let selectedPayment = null;

  // регистрация / вход
  function login() {
    let name = document.getElementById("username").value.trim();
    let pass = document.getElementById("password").value.trim();
    if (!name || !pass) { alert("Введите имя и пароль"); return; }
    user = {name, pass};
    localStorage.setItem("user", JSON.stringify(user));
    showScreen('scripts');
  }
  window.onload = () => {
    let saved = localStorage.getItem("user");
    if (saved) { user = JSON.parse(saved); showScreen('scripts'); }
  };

  // переключение экранов
  function showScreen(id) {
    document.getElementById("welcome").style.display = "none";
    document.querySelectorAll(".screen").forEach(s => s.style.display = "none");
    let el = document.getElementById(id);
    if (el) el.style.display = "block";
  }

  // выбор скрипта
  document.querySelectorAll("#scriptCards .card").forEach(card => {
    card.addEventListener("click", () => {
      document.querySelectorAll("#scriptCards .card").forEach(c => c.classList.remove("selected"));
      card.classList.add("selected");
      selectedScript = {
        name: card.dataset.name,
        price: card.dataset.price,
        desc: card.dataset.full
      };
    });
  });

  // выбор валюты
  document.querySelectorAll("#payments .card").forEach(card => {
    card.addEventListener("click", () => {
      document.querySelectorAll("#payments .card").forEach(c => c.classList.remove("selected"));
      card.classList.add("selected");
      selectedPayment = card.dataset.method;
    });
  });

  // итоговое сообщение
  function showResult() {
    if (!selectedScript || !selectedPayment) { alert("Выберите скрипт и валюту"); return; }
    let acc = document.getElementById("account").value.trim();
    if (!acc) { alert("Введите номер аккаунта"); return; }
    let siteChoice = document.getElementById("siteChoice").value;

    let msg = `Выбран скрипт: ${selectedScript.name}\nОписание: ${selectedScript.desc}\nАккаунт: ${acc}\nФормат: ${siteChoice === "ready" ? "Готовый сайт" : "Код сайта"}\nОплата: ${selectedPayment}\nЦена: ${selectedScript.price}${selectedPayment}\n\n👉 Скопируйте это сообщение и отправьте владельцу: @arh_h`;

    document.getElementById("result").style.display = "block";
    document.getElementById("result").innerText = msg;
    document.getElementById("copyBtn").style.display = "inline-block";
    document.getElementById("tgBtn").style.display = "inline-block";
    showScreen("result");
  }

  function copyText() {
    navigator.clipboard.writeText(document.getElementById("result").innerText).then(()=>alert("Скопировано ✅"));
  }

  // языки
  const dict = {
    "EN": {
      "welcome":"Welcome",
      "register_text":"Please register or log in",
      "btn_start":"Start",
      "menu_scripts":"Scripts",
      "menu_how":"How it works",
      "menu_support":"Support",
      "choose_script":"Choose a script",
      "script_basic":"Basic",
      "script_basic_desc":"Reliable option for stable work. Check interval 5s - ∞.",
      "script_premium":"Premium",
      "script_premium_desc":"Fastest option for maximum advantage. Check interval 0.2s - ∞.",
      "btn_continue":"Continue",
      "pay":"Payment",
      "pay_text":"Choose payment currency:",
      "btn_getmsg":"Get message",
      "how_title":"How it works",
      "how_text":"1. Register and choose a script.\n2. Enter your account number.\n3. Choose ready-made site or code.\n4. Select payment method.\n5. Copy message and send to owner (@arh_h).\n6. After payment, get access.\n\n📌 Personal site lets you control script on/off and monitor performance.",
      "support_title":"Support",
      "site_ready":"I want a ready-made site",
      "site_code":"I want site code"
    }
  };
  let currentLang = "RU";
  function toggleLang() {
    currentLang = currentLang === "RU" ? "EN" : "RU";
    document.getElementById("langBtn").innerText = currentLang === "RU" ? "EN" : "RU";
    if (currentLang === "RU") location.reload();
    else {
      document.querySelectorAll("[data-lang]").forEach(el=>{
        let key=el.dataset.lang;
        if(dict.EN[key]) el.innerText=dict.EN[key];
      });
    }
  }
</script>
</body>
</html>
