<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>DIL AutoLab — Автосервис | Philadelphia, PA</title>
  <meta name="description" content="DIL AutoLab — диагностика, ремонт, обслуживание авто. Русский/English. Запись по телефону и SMS." />
  <style>
    :root{
      --bg:#0b0d12; --card:#121624; --text:#e9ecf2; --muted:#a7afc1;
      --accent:#ff2e2e; --accent2:#ff6a00; --line:rgba(255,255,255,.08);
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:
      radial-gradient(1200px 700px at 10% -10%, rgba(255,46,46,.35), transparent 55%),
      radial-gradient(1000px 600px at 90% 0%, rgba(255,106,0,.25), transparent 55%),
      var(--bg);
      color:var(--text);
    }
    a{color:inherit}
    .wrap{max-width:1100px;margin:0 auto;padding:22px}
    .topbar{display:flex;align-items:center;justify-content:space-between;gap:16px;padding:10px 0;flex-wrap:wrap}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{
      width:44px;height:44px;border-radius:14px;
      background:linear-gradient(135deg,var(--accent),var(--accent2));
      box-shadow: var(--shadow); position:relative;overflow:hidden;
    }
    .logo:after{
      content:"";position:absolute;inset:-10px;
      background: repeating-linear-gradient(45deg, rgba(255,255,255,.25) 0 6px, transparent 6px 14px);
      opacity:.25; transform: rotate(8deg);
    }
    .brand h1{font-size:18px;margin:0;letter-spacing:.3px}
    .brand p{margin:0;color:var(--muted);font-size:12px}
    nav{display:flex;gap:10px;flex-wrap:wrap}
    nav a{font-size:13px;color:var(--muted);text-decoration:none;padding:8px 10px;border-radius:10px}
    nav a:hover{background:rgba(255,255,255,.06);color:var(--text)}
    .lang{display:flex;gap:8px;align-items:center}
    .pill{
      display:inline-flex;gap:8px;align-items:center;padding:8px 10px;border:1px solid var(--line);
      border-radius:999px;background:rgba(255,255,255,.03);color:var(--muted);font-size:12px
    }
    .btn{
      display:inline-flex;align-items:center;justify-content:center;gap:10px;
      padding:12px 14px;border-radius:14px;border:1px solid var(--line);
      background:rgba(255,255,255,.06); color:var(--text); text-decoration:none; cursor:pointer;
    }
    .btn:hover{background:rgba(255,255,255,.10)}
    .btn.primary{background:linear-gradient(135deg,var(--accent),var(--accent2)); border:0; box-shadow: var(--shadow);}
    .btn.primary:hover{filter:brightness(1.05)}
    .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:16px;margin-top:10px}
    @media (max-width: 860px){ .hero{grid-template-columns:1fr} }
    .card{border:1px solid var(--line); background:rgba(255,255,255,.04); border-radius:18px; padding:18px; box-shadow: var(--shadow);}
    .hero h2{margin:0 0 10px;font-size:34px;line-height:1.05}
    .lead{color:var(--muted);font-size:15px;line-height:1.45;margin:0 0 16px}
    .badges{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0 16px}
    .badge{font-size:12px;color:var(--muted);border:1px solid var(--line);padding:7px 10px;border-radius:999px;background:rgba(255,255,255,.03)}
    .cta{display:flex;flex-wrap:wrap;gap:10px}
    .grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    @media (max-width: 860px){ .grid3{grid-template-columns:1fr} }
    .kpi{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px}
    .kpi .item{padding:14px;border-radius:16px;border:1px solid var(--line);background:rgba(0,0,0,.18)}
    .kpi .num{font-size:22px;font-weight:700}
    .kpi .txt{color:var(--muted);font-size:12px;margin-top:4px}
    h3{margin:0 0 10px}
    .section{margin-top:18px}
    .list{display:grid;gap:10px}
    .row{display:grid;grid-template-columns:1fr auto;gap:10px;align-items:center}
    .price{font-weight:700}
    .small{color:var(--muted);font-size:12px;margin:6px 0 0}
    details{border:1px solid var(--line);border-radius:16px;padding:12px 14px;background:rgba(255,255,255,.03)}
    details summary{cursor:pointer;color:var(--text);font-weight:600}
    details p{color:var(--muted);margin:10px 0 0;line-height:1.45}
    input, textarea{
      width:100%;padding:12px;border-radius:14px;border:1px solid var(--line);
      background:rgba(0,0,0,.25);color:var(--text);outline:none;
    }
    textarea{min-height:96px;resize:vertical}
    .formgrid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    @media (max-width: 860px){ .formgrid{grid-template-columns:1fr} }
    footer{margin:22px 0;color:var(--muted);font-size:12px}
    iframe{width:100%;height:320px;border:0;border-radius:16px}
  </style>
</head>

<body>
  <div class="wrap">
    <header class="topbar">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <div>
          <h1>DIL AutoLab</h1>
          <p data-i18n="tagline">Диагностика • Ремонт • Обслуживание</p>
        </div>
      </div>

      <nav>
        <a href="#services" data-i18n="nav_services">Услуги</a>
        <a href="#prices" data-i18n="nav_prices">Цены</a>
        <a href="#booking" data-i18n="nav_booking">Запись</a>
        <a href="#faq" data-i18n="nav_faq">FAQ</a>
        <a href="#contact" data-i18n="nav_contacts">Контакты</a>
      </nav>

      <div class="lang">
        <span class="pill" data-i18n="lang_label">Язык:</span>
        <button class="btn" type="button" id="btnRU">RU</button>
        <button class="btn" type="button" id="btnEN">EN</button>
      </div>
    </header>

    <main>
      <section class="hero">
        <div class="card">
          <h2 data-i18n="hero_title">Автосервис, где делают нормально.</h2>
          <p class="lead" data-i18n="hero_lead">
            Диагностика и ремонт легковых авто. Честное объяснение проблемы, прозрачные цены,
            запись по телефону/SMS. Русский и английский.
          </p>

          <div class="badges">
            <span class="badge" data-i18n="b1">🔧 Диагностика</span>
            <span class="badge" data-i18n="b2">🛠️ Тормоза / Подвеска</span>
            <span class="badge" data-i18n="b3">⚡ Электрика</span>
            <span class="badge" data-i18n="b4">🧰 ТО и расходники</span>
            <span class="badge" data-i18n="b5">🇺🇸/🇷🇺 English / Русский</span>
          </div>

          <div class="cta">
            <!-- ВСТАВЬ СВОЙ НОМЕР -->
            <a class="btn primary" href="tel:+19296220482" data-i18n="call_btn">📞 Позвонить: (929) 622-0482</a>
            <a class="btn" id="smsLink" href="#" data-i18n="sms_btn">💬 SMS</a>
            <a class="btn" id="waLink" href="#" data-i18n="wa_btn">🟢 WhatsApp</a>
            <a class="btn" id="dirLink" href="#" data-i18n="dir_btn">🧭 Маршрут</a>
          </div>

          <div class="kpi">
            <div class="item">
              <div class="num" data-i18n="k1_t">Быстро</div>
              <div class="txt" data-i18n="k1_d">Диагностика и план ремонта без “воды”.</div>
            </div>
            <div class="item">
              <div class="num" data-i18n="k2_t">Честно</div>
              <div class="txt" data-i18n="k2_d">Согласование цены до начала работ.</div>
            </div>
          </div>

          <p class="small" data-i18n="price_note">
            *Цены зависят от модели авто и состояния. Точную стоимость говорим после осмотра/диагностики.
          </p>
        </div>

        <aside class="card">
          <h3 data-i18n="urgent_title">Срочно?</h3>
          <p class="lead" style="margin-top:0" data-i18n="urgent_lead">
            Напиши марку/модель/год, что случилось, и где находится машина. Отвечу и скажу, когда могу принять.
          </p>

          <div class="section">
            <div class="pill"><span data-i18n="reply_label">⏱️ Ответ обычно:</span> <span>15–60 min</span></div>
          </div>

          <div class="section">
            <h3 style="margin-bottom:8px" data-i18n="msg_title">Что прислать в сообщении</h3>
            <div class="list">
              <div class="badge" data-i18n="m1">1) Марка/модель/год</div>
              <div class="badge" data-i18n="m2">2) Симптом (стук/дым/не заводится)</div>
              <div class="badge" data-i18n="m3">3) Ошибки (если есть)</div>
              <div class="badge" data-i18n="m4">4) Адрес / район</div>
            </div>
          </div>
        </aside>
      </section>

      <section id="services" class="section">
        <div class="card">
          <h3 data-i18n="services_title">Услуги</h3>
          <div class="grid3">
            <div class="card" style="box-shadow:none">
              <h3 data-i18n="s1_t">Диагностика</h3>
              <p class="small" data-i18n="s1_d">Компьютерная диагностика, поиск причин “crank no start”, пропуски, ошибки, датчики.</p>
            </div>
            <div class="card" style="box-shadow:none">
              <h3 data-i18n="s2_t">Тормоза / Подвеска</h3>
              <p class="small" data-i18n="s2_d">Колодки, диски, суппорта, стойки, рычаги, рулевые тяги/наконечники.</p>
            </div>
            <div class="card" style="box-shadow:none">
              <h3 data-i18n="s3_t">ТО</h3>
              <p class="small" data-i18n="s3_d">Масло, фильтры, свечи, ремни, охлаждающая жидкость, мелкий ремонт.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="prices" class="section">
        <div class="card">
          <h3 data-i18n="prices_title">Ориентировочные цены</h3>

          <div class="list">
            <div class="row">
              <div>
                <strong data-i18n="p1_t">Диагностика</strong>
                <div class="small" data-i18n="p1_d">Сканер + проверка по симптомам</div>
              </div>
              <div class="price">$—</div>
            </div>

            <div class="row">
              <div>
                <strong data-i18n="p2_t">Выезд (минимум)</strong>
                <div class="small" data-i18n="p2_d">Зависит от расстояния и погоды</div>
              </div>
              <div class="price">$300</div>
            </div>

            <div class="row">
              <div>
                <strong data-i18n="p3_t">Тормоза (работа)</strong>
                <div class="small" data-i18n="p3_d">Колодки/диски — цена зависит от оси и модели</div>
              </div>
              <div class="price">$—</div>
            </div>

            <div class="row">
              <div>
                <strong data-i18n="p4_t">Стартер/генератор (работа)</strong>
                <div class="small" data-i18n="p4_d">Снятие/установка + проверка</div>
              </div>
              <div class="price">$—</div>
            </div>
          </div>

          <p class="small" data-i18n="prices_note" style="margin-top:12px">
            Хочешь — сделаю отдельную страницу “Прайс” с таблицей и кнопкой “получить точную цену”.
          </p>
        </div>
      </section>

      <section id="booking" class="section">
        <div class="card">
          <h3 data-i18n="booking_title">Запись онлайн</h3>
          <p class="small" data-i18n="booking_lead">
            Заполни форму — и отправь заявку через SMS или Email.
          </p>

          <form id="leadForm" class="section" style="margin-top:10px">
            <div class="formgrid">
              <div>
                <label class="small" data-i18n="f_name">Имя</label>
                <input name="name" placeholder="Ваше имя" required />
              </div>
              <div>
                <label class="small" data-i18n="f_phone">Телефон</label>
                <input name="phone" placeholder="(_) __-___" required />
              </div>
              <div>
                <label class="small" data-i18n="f_car">Авто</label>
                <input name="car" placeholder="Напр. BMW 325i 2006" />
              </div>
              <div>
                <label class="small" data-i18n="f_loc">Где находится</label>
                <input name="location" placeholder="Район / адрес (примерно)" />
              </div>
            </div>

            <div style="margin-top:10px">
              <label class="small" data-i18n="f_issue">Что случилось</label>
              <textarea name="issue" placeholder="Опиши проблему. Если есть ошибки/коды — напиши." required></textarea>
            </div>

            <div class="cta" style="margin-top:12px">
              <button class="btn primary" type="submit" data-i18n="f_save">Сохранить заявку</button>
              <button class="btn" type="button" id="sendSms" data-i18n="f_sms">Отправить через SMS</button>
              <button class="btn" type="button" id="sendEmail" data-i18n="f_email">Отправить на Email</button>
            </div>

            <p class="small" id="status" style="margin-top:10px"></p>
          </form>
        </div>
      </section>

      <section id="faq" class="section">
        <div class="card">
          <h3 data-i18n="faq_title">FAQ</h3>
          <div class="list">
            <details>
              <summary data-i18n="q1">Вы работаете на выезде?</summary>
              <p data-i18n="a1">Да, но не все работы удобно делать на улице. Минимальный выезд — от $300 (зависит от расстояния и условий).</p>
            </details>
            <details>
              <summary data-i18n="q2">Можно со своими запчастями?</summary>
              <p data-i18n="a2">Можно, но я не отвечаю за качество ваших деталей. Лучше — я сам подберу правильную запчасть.</p>
            </details>
            <details>
              <summary data-i18n="q3">Как быстро можно записаться?</summary>
              <p data-i18n="a3">Напиши/позвони. Если срочно — постараюсь найти окно в тот же день или на следующий.</p>
            </details>
            <details>
              <summary data-i18n="q4">Вы говорите по-русски?</summary>
              <p data-i18n="a4">Да. Можно общаться на русском или английском.</p>
            </details>
          </div>
        </div>
      </section>

      <section id="contact" class="section">
        <div class="card">
          <h3 data-i18n="contact_title">Контакты</h3>
          <div class="grid3">
            <div class="card" style="box-shadow:none">
              <h3 data-i18n="c_phone_t">Телефон</h3>
              <p class="small">
                <a href="tel:+19296220482">(929) 622-0482</a><br/>
                <a id="smsLink2" href="#">SMS</a> • <a id="waLink2" href="#">WhatsApp</a>
              </p>
            </div>

            <div class="card" style="box-shadow:none">
              <h3 data-i18n="c_addr_t">Адрес</h3>
              <p class="small" id="addrText"></p>
              <p class="small"><a id="dirLink2" href="#" data-i18n="dir_btn2">Открыть в Google Maps</a></p>
            </div>

            <div class="card" style="box-shadow:none">
              <h3 data-i18n="c_hours_t">Часы</h3>
              <p class="small" data-i18n="c_hours_d">Пн–Сб: 10:00–19:00<br/>Вс: по договоренности</p>
            </div>
          </div>

          <div class="section">
            <h3 data-i18n="map_title">Карта</h3>
            <iframe
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              src="https://www.google.com/maps?q=10085%20Sandmeyer%20Ln%2C%20Philadelphia%2C%20PA%2019116&output=embed">
            </iframe>
            <p class="small" data-i18n="map_note">Если хочешь — я сделаю кнопку “Парковка/въезд” и добавлю фото входа.</p>
          </div>
        </div>
      </section>

      <footer>
        © <span id="year"></span> DIL AutoLab. <span data-i18n="footer_rights">Все права защищены.</span>
      </footer>
    </main>
  </div>

  <script>
    // ====== SETTINGS (EDIT IF NEEDED) ======
    const PHONE = "+19296220482";
    const EMAIL = "your-email@example.com"; // <-- поменяй на свой email
    const PLACE_NAME = "DIL AvtoLab";
    const ADDRESS = "10085 Sandmeyer Ln, Philadelphia, PA 19116";
    const MAPS_URL = "https://maps.google.com/?q=" + encodeURIComponent(PLACE_NAME + ", " + ADDRESS);

    // links
    function setLinks(lang){
      const smsText = lang === "en"
        ? "Hi! I’d like to book an appointment at DIL AutoLab. Make/Model/Year, what’s the issue?"
        : "Здравствуйте! Хочу записаться в DIL AutoLab. Марка/модель/год, что случилось?";

      const waText = lang === "en"
        ? "Hi! I’d like to book an appointment at DIL AutoLab. Make/Model/Year, what’s the issue?"
        : "Здравствуйте! Хочу записаться в DIL AutoLab. Марка/модель/год, что случилось?";

      const smsHref = "sms:" + PHONE + "?&body=" + encodeURIComponent(smsText);
      const waHref  = "https://wa.me/" + PHONE.replace("+","") + "?text=" + encodeURIComponent(waText);

      document.getElementById("smsLink").href = smsHref;
      document.getElementById("smsLink2").href = smsHref;
      document.getElementById("waLink").href = waHref;
      document.getElementById("waLink2").href = waHref;

      document.getElementById("dirLink").href = MAPS_URL;
      document.getElementById("dirLink2").href = MAPS_URL;
      document.getElementById("dirLink").target = "_blank";
      document.getElementById("dirLink2").target = "_blank";
    }

    // year
    document.getElementById("year").textContent = new Date().getFullYear();

    // address text
    document.getElementById("addrText").textContent = ADDRESS;

    // ====== i18n ======
    const i18n = {
      ru: {
        tagline:"Диагностика • Ремонт • Обслуживание",
        lang_label:"Язык:",
        nav_services:"Услуги", nav_prices:"Цены", nav_booking:"Запись", nav_faq:"FAQ", nav_contacts:"Контакты",
        hero_title:"Автосервис, где делают нормально.",
        hero_lead:"Диагностика и ремонт легковых авто. Честное объяснение проблемы, прозрачные цены, запись по телефону/SMS. Русский и английский.",
        b1:"🔧 Диагностика", b2:"🛠️ Тормоза / Подвеска", b3:"⚡ Электрика", b4:"🧰 ТО и расходники", b5:"🇺🇸/🇷🇺 English / Русский",
        call_btn:"📞 Позвонить: (929) 622-0482", sms_btn:"💬 SMS", wa_btn:"🟢 WhatsApp", dir_btn:"🧭 Маршрут",
        k1_t:"Быстро", k1_d:"Диагностика и план ремонта без “воды”.",
        k2_t:"Честно", k2_d:"Согласование цены до начала работ.",
        price_note:"*Цены зависят от модели авто и состояния. Точную стоимость говорим после осмотра/диагностики.",
        urgent_title:"Срочно?", urgent_lead:"Напиши марку/модель/год, что случилось, и где находится машина. Отвечу и скажу,告诉 когда могу принять.",
        reply_label:"⏱️ Ответ обычно:",
        msg_title:"Что прислать в сообщении",
        m1:"1) Марка/модель/год", m2:"2) Симптом (стук/дым/не заводится)", m3:"3) Ошибки (если есть)", m4:"4) Адрес / район",
        services_title:"Услуги",
        s1_t:"Диагностика", s1_d:"Компьютерная диагностика, поиск причин “crank no start”, пропуски, ошибки, датчики.",
        s2_t:"Тормоза / Подвеска", s2_d:"Колодки, диски, суппорта, стойки, рычаги, рулевые тяги/наконечники.",
        s3_t:"ТО", s3_d:"Масло, фильтры, свечи, ремни, охлаждающая жидкость, мелкий ремонт.",
        prices_title:"Ориентировочные цены",
        p1_t:"Диагностика", p1_d:"Сканер + проверка по симптомам",
        p2_t:"Выезд (минимум)", p2_d:"Зависит от расстояния и погоды",
        p3_t:"Тормоза (работа)", p3_d:"Колодки/диски — цена зависит от оси и модели",
        p4_t:"Стартер/генератор (работа)", p4_d:"Снятие/установка + проверка",
        prices_note:"Хочешь — сделаю отдельную страницу “Прайс” с таблицей и кнопкой “получить точную цену”.",
        booking_title:"Запись онлайн",
        booking_lead:"Заполни форму — и отправь заявку через SMS или Email.",
        f_name:"Имя", f_phone:"Телефон", f_car:"Авто", f_loc:"Где находится", f_issue:"Что случилось",
        f_save:"Сохранить заявку", f_sms:"Отправить через SMS", f_email:"Отправить на Email",
        faq_title:"FAQ",
        q1:"Вы работаете на выезде?", a1:"Да, но не все работы удобно делать на улице. Минимальный выезд — от $300 (зависит от расстояния и условий).",
        q2:"Можно со своими запчастями?", a2:"Можно, но я не отвечаю за качество ваших деталей. Лучше — я сам подберу правильную запчасть.",
        q3:"Как быстро можно записаться?", a3:"Напиши/позвони. Если срочно — постараюсь найти окно в тот же день или на следующий.",
        q4:"Вы говорите по-русски?", a4:"Да. Можно общаться на русском или английском.",
        contact_title:"Контакты",
        c_phone_t:"Телефон", c_addr_t:"Адрес", c_hours_t:"Часы", c_hours_d:"Пн–Сб: 10:00–19:00\nВс: по договоренности",
        dir_btn2:"Открыть в Google Maps",
        map_title:"Карта", map_note:"Если хочешь — я сделаю кнопку “Парковка/въезд” и добавлю фото входа.",
        footer_rights:"Все права защищены."
      },
      en: {
        tagline:"Diagnostics • Repair • Maintenance",
        lang_label:"Language:",
        nav_services:"Services", nav_prices:"Pricing", nav_booking:"Booking", nav_faq:"FAQ", nav_contacts:"Contacts",
        hero_title:"A shop that actually fixes it right.",
        hero_lead:"Diagnostics and repair for passenger cars. Clear explanation, transparent pricing, booking by call/SMS. Russian & English.",
        b1:"🔧 Diagnostics", b2:"🛠️ Brakes / Suspension", b3:"⚡ Electrical", b4:"🧰 Maintenance", b5:"🇺🇸/🇷🇺 English / Русский",
        call_btn:"📞 Call: (929) 622-0482", sms_btn:"💬 Text (SMS)", wa_btn:"🟢 WhatsApp", dir_btn:"🧭 Directions",
        k1_t:"Fast", k1_d:"Quick diagnosis and a clear repair plan.",
        k2_t:"Honest", k2_d:"Price approved before work starts.",
        price_note:"*Pricing depends on the vehicle and condition. Final quote after inspection/diagnostics.",
        urgent_title:"Need it ASAP?",
        urgent_lead:"Text make/model/year, what’s going on, and where the car is located. I’ll reply with the soonest opening.",
        reply_label:"⏱️ Typical reply:",
        msg_title:"What to include in your message",
        m1:"1) Make/Model/Year", m2:"2) Symptoms (noise/smoke/no start)", m3:"3) Codes (if any)", m4:"4) Address / area",
        services_title:"Services",
        s1_t:"Diagnostics", s1_d:"Computer diagnostics, crank-no-start, misfires, sensors, trouble codes.",
        s2_t:"Brakes / Suspension", s2_d:"Pads, rotors, calipers, struts, arms, tie rods/ends.",
        s3_t:"Maintenance", s3_d:"Oil, filters, plugs, belts, coolant service, minor repairs.",
        prices_title:"Estimated pricing",
        p1_t:"Diagnostics", p1_d:"Scan + symptom-based checks",
        p2_t:"Mobile visit (minimum)", p2_d:"Depends on distance and conditions",
        p3_t:"Brakes (labor)", p3_d:"Pads/rotors — depends on axle and model",
        p4_t:"Starter/Alternator (labor)", p4_d:"Remove/install + checks",
        prices_note:"If you want, I can make a separate “Pricing” page with a full table and a “Get an exact quote” button.",
        booking_title:"Online booking",
        booking_lead:"Fill the form and send it via SMS or Email.",
        f_name:"Name", f_phone:"Phone", f_car:"Vehicle", f_loc:"Location", f_issue:"Issue",
        f_save:"Save request", f_sms:"Send via SMS", f_email:"Send via Email",
        faq_title:"FAQ",
        q1:"Do you do mobile service?", a1:"Yes, but not all repairs are practical outside. Minimum mobile visit starts at $300 (distance/conditions).",
        q2:"Can I bring my own parts?", a2:"Yes, but I’m not responsible for the quality of customer-supplied parts. I can source the correct part for you.",
        q3:"How soon can I book?", a3:"Call or text. If it’s urgent, I’ll try to fit you in today or tomorrow.",
        q4:"Do you speak Russian?", a4:"Yes. Russian and English are both OK.",
        contact_title:"Contacts",
        c_phone_t:"Phone", c_addr_t:"Address", c_hours_t:"Hours", c_hours_d:"Mon–Sat: 10:00–19:00\nSun: by appointment",
        dir_btn2:"Open in Google Maps",
        map_title:"Map", map_note:"If you want, I can add a “Parking/Entrance” button and a photo of the entrance.",
        footer_rights:"All rights reserved."
      }
    };

    function applyLang(lang){
      document.documentElement.lang = (lang === "en") ? "en" : "ru";
      document.querySelectorAll("[data-i18n]").forEach(el=>{
        const key = el.getAttribute("data-i18n");
        if(i18n[lang] && i18n[lang][key]){
          // keep <br> for hours text
          const val = i18n[lang][key];
          el.textContent = val;
          if(val.includes("\n")) el.innerHTML = val.replaceAll("\n","<br/>");
        }
      });
      setLinks(lang);
      localStorage.setItem("lang", lang);
    }

    // form actions
    function buildMessage(fd, lang){
      const name = fd.get("name") || "";
      const phone = fd.get("phone") || "";
      const car = fd.get("car") || "";
      const location = fd.get("location") || "";
      const issue = fd.get("issue") || "";
      if(lang === "en"){
        return DIL AutoLab request:\nName: ${name}\nPhone: ${phone}\nVehicle: ${car}\nLocation: ${location}\nIssue: ${issue};
      }
      return Заявка DIL AutoLab:\nИмя: ${name}\nТел: ${phone}\nАвто: ${car}\nГде: ${location}\nПроблема: ${issue};
    }

    const form = document.getElementById("leadForm");
    const statusEl = document.getElementById("status");

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      statusEl.style.color = "#a7afc1";
      statusEl.textContent = (localStorage.getItem("lang")==="en")
        ? "Saved. Use SMS or Email buttons to send."
        : "Сохранено. Нажми «SMS» или «Email», чтобы отправить.";
    });

    document.getElementById("sendSms").addEventListener("click", () => {
      const lang = localStorage.getItem("lang") || "ru";
      const fd = new FormData(form);
      const body = buildMessage(fd, lang);
      window.location.href = sms:${PHONE}?&body=${encodeURIComponent(body)};
    });

    document.getElementById("sendEmail").addEventListener("click", () => {
      const lang = localStorage.getItem("lang") || "ru";
      const fd = new FormData(form);
      const body = buildMessage(fd, lang);
      const subject = (lang === "en") ? "Request — DIL AutoLab" : "Заявка — DIL AutoLab";
      window.location.href = mailto:${EMAIL}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)};
    });

    // language buttons
    document.getElementById("btnRU").addEventListener("click", ()=>applyLang("ru"));
    document.getElementById("btnEN").addEventListener("click", ()=>applyLang("en"));

    // init
    const saved = localStorage.getItem("lang") || "ru";
    applyLang(saved);
  </script>
</body>
</html>
