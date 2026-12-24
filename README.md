# -Our-Love-story-
index.html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fff0f5">
<title>A little secret for you ❤️</title>
<style>
:root{--pink:#e9a9c0;--deep:#a94368;--ink:#49333d;--paper:#fffafd}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;font-family:Tahoma,Arial,sans-serif;color:var(--ink);background:radial-gradient(circle at top,#fff 0,#fff0f5 48%,#f9dce7 100%);display:grid;place-items:center;padding:22px;overflow-x:hidden}
.wrap{width:min(100%,560px);position:relative}
.panel{background:rgba(255,255,255,.9);border:1px solid #f1c9d8;border-radius:28px;padding:clamp(24px,6vw,42px);box-shadow:0 18px 55px #a9436818;text-align:center;backdrop-filter:blur(8px);animation:fadeIn .35s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.hidden{display:none!important}
.kicker{color:#b96a88;letter-spacing:2px;font-size:12px;text-transform:uppercase}
h1{font-size:clamp(27px,7vw,39px);color:var(--deep);margin:12px 0}
p{font-size:17px;line-height:2;margin:12px 0;white-space:pre-line}
.small{font-size:13px;color:#a47a89}
.pass-wrap{position:relative;margin:18px 0}
input{width:100%;padding:16px 16px 16px 48px;border:1px solid #e8b5c8;border-radius:16px;font-size:19px;text-align:center;outline:none;background:#fff}
input:focus{border-color:#c96e91;box-shadow:0 0 0 3px #e9a9c040}
.toggle-pass{position:absolute;left:12px;top:50%;transform:translateY(-50%);background:none;box-shadow:none;padding:6px;color:#a94368;font-size:14px}
button{border:0;border-radius:999px;padding:14px 25px;background:linear-gradient(135deg,#e9a9c0,#c96e91);color:white;font-size:16px;font-weight:bold;cursor:pointer;box-shadow:0 8px 20px #c96e9130}
button:active{transform:scale(.98)}
.actions{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin-top:24px}
.ghost{background:#fff;color:var(--deep);border:1px solid #efc3d3;box-shadow:none}
.card{min-height:310px;display:flex;flex-direction:column;justify-content:center}
.card h2{color:var(--deep);font-size:24px;margin:10px 0}
.progress{height:5px;background:#f7dce6;border-radius:10px;margin:0 0 24px;overflow:hidden}
.progress span{display:block;height:100%;background:#cf7897;width:0;transition:width .3s}
.heart{font-size:35px;animation:pulse 1.5s infinite}
@keyframes pulse{50%{transform:scale(1.18)}}
#error{color:#bd456d;min-height:22px;font-size:14px}
footer{margin-top:18px;color:#b17c91;font-size:12px}
</style>
</head>
<body>
<main class="wrap">
  <section class="panel" id="lock">
    <div class="heart">💗</div>
    <div class="kicker">a little secret for you</div>
    <h1>A little world for you</h1>
    <p>في حكاية صغيرة مستخبية هنا… ومفيش غيرك المفروض يفتحها ❤️</p>
    <label for="password" class="small">Enter the password</label>
    <div class="pass-wrap">
      <input id="password" type="password" inputmode="numeric" placeholder="Your secret password" autocomplete="off">
      <button type="button" class="toggle-pass" id="togglePass" aria-label="إظهار كلمة المرور">👁️</button>
    </div>
    <button id="unlock">Unlock my heart ❤️</button>
    <div id="error"></div>
    <footer>Made with love, just for you</footer>
  </section>

  <section class="panel hidden" id="intro">
    <div class="heart">❤️</div>
    <div class="kicker">for Abdelrahman</div>
    <h1>رسالة ليك يا حبيبي</h1>
    <p>بحبك عشان أنت الوحيد اللي بتفهمني من غير ما أتكلم.
حنيتك وطيبتك هما اللي مخلييني متمسكة بيك لآخر يوم في عمري.</p>
    <button id="start">افتح حكايتنا ✨</button>
  </section>

  <section class="panel hidden" id="story">
    <div class="progress"><span id="bar"></span></div>
    <div class="card">
      <div class="kicker" id="count"></div>
      <div class="heart" id="emoji">💌</div>
      <h2 id="heading"></h2>
      <p id="message"></p>
    </div>
    <div class="actions">
      <button class="ghost" id="back">رجوع</button>
      <button id="next">Next ❤️</button>
    </div>
  </section>

  <section class="panel hidden" id="ending">
    <div class="heart">🎆❤️</div>
    <div class="kicker">a new chapter · 2027</div>
    <h1>سنة جديدة… وأنت حبيبي</h1>
    <p>يا عبد الرحمن، مع بداية سنة جديدة، كل اللي بتمناه إن ربنا يديمك في حياتي، ويكتب لنا أيام أحنّ وأجمل من كل اللي فات.

نفسي السنة دي نعيش ذكريات أكتر، نضحك أكتر، نتصالح أسرع، ونفضل سند وأمان لبعض. أتمنى أشوفك دايمًا مبسوط ومرتاح، وأكون أنا من الأسباب اللي بتخلي أيامك أحلى.

شكرًا على كل لحظة حلوة، وعلى كل مرة خفت عليا فيها، وعلى كل تفصيلة صغيرة خلتني أحبك أكتر.

كل سنة وأنت أقرب حد لقلبي، وكل سنة وإحنا بنختار بعض من جديد.

بحبك يا أحلى عبد الرحمن في الدنيا كلها. ❤️</p>
    <div class="heart">كل سنة وإنت حبيبي 💗</div>
    <button id="again">اقرأ ذكرياتنا تاني</button>
  </section>
</main>
<script>
const password = "2362005";
const memories = [
  ["The day I first saw you","فاكر أول مرة شوفتك؟ قلبي كان بيدق ساعتها، وكنت حاسة إن هيبقى في بينا حاجة… بس كنت شايفاك حاجة كبيرة جدًا عليا. ❤️","🌷"],
  ["The biggest Zbado bottle","فاكر لما طلبت منك عصير، ولقيتك جايبلي أكبر إزازة زبادو شفتها في حياتي؟ 😂❤️ يمكن كانت تفصيلة بسيطة، بس أنا عمري ما نسيتها.","🥤"],
  ["Our first fight","فاكر أول خناقة بينا لما تليفوني ضاع؟ أنت أول حد لجأتله، ولقيتك واقف جنبي وبتدور عليه معايا بجد، لدرجة إننا اتقابلنا تحت في الدخلي عشان تدور عليه. وقتها حسيت إني مش لوحدي.","📱"],
  ["Your jealousy","فاكر لما كنت هتضرب واحد عشان غيران عليا؟ 😂❤️ أنا فاكرة الموقف ده كويس، وفاكرة قد إيه كنت بتغير عليا.","🔥"],
  ["My jealousy","فاكر لما كنت بعيط من كتر غيرتي عليك؟ أصل أنت أكتر شخص بغير عليه، ونفسي يكون ليا لوحدي، ونفسي أفضل مميزة عندك.","🥺"],
  ["When we were apart","فاكر لما بعدنا عن بعض؟ أنا فاكرة قد إيه حياتي كانت ضلمة من غيرك. ساعتها فهمت قد إيه وجودك فارق معايا وقد إيه أنا متعلقة بيك.","🌧️"],
  ["Our first hug","فاكر أول حضن بينا في عناية B؟ جه بالصدفة من كتر ما كنا وحشين بعض… بس أنا عمري ما نسيت إحساسي وقتها.","🫂"],
  ["That special feeling","فاكر أول مرة حسينا إن نفسنا نبوس بعض؟ كان إحساس مختلف، ومن الذكريات اللي كل ما أفتكرها قلبي يبتسم.","💗"],
  ["You made me feel safe","فاكر لما غيرت عليا واتخانقت عشاني؟ وفاكر كل مرة خوفت عليا فيها؟ أنا أول مرة أحس إن حد خايف عليا بالشكل الفظيع ده. ربنا يديمك في حياتي.","🛡️"],
  ["The food you shared","فاكر لما ماكنتش أعرف إن الصوصة بتقفل يوم الحد، وأنت أكلتني من الفراخ والفاكهة بتاعتك، وكنا قاعدين عند سرير أربعة؟ أنا استجدعتك وقتها جدًا جدًا، ومش نسيت الموقف.","🍗"],
  ["Our mango juice","فاكر أول مرة دخت وطلبنا أكل من الصوصة لأول مرة في حياتي؟ كنا قاعدين جنب بعض، وجبتلي عصير مانجا معاك وقعدنا ناكل سوا.","🥭"],
  ["Feed me, please","فاكر آخر مرة جبتلي فراخ وأكلتني في بقي؟ أنا ببقى مبسوطة أوي لما تيجي تأكلني بإيدك. الحركة دي بتفرحني أكتر ما تتخيل.","🍗"],
  ["Take care of me","فاكر لما صباعي اتعور؟ فضلت تغسله وتلف عليه بلاستر وكنت قلقان عليا جدًا. أنا فاكرة اهتمامك قبل ما أفتكر الوجع نفسه.","🩹"],
  ["My personal nurse","فاكر لما تعبت وجيت علقتلي المحلول وحطيتلي فيتامينات فيه؟ حتى وأنا تعبانة، وجودك جنبي كان مطمني.","💉"],
  ["My favorite place","عارف إيه أكتر مكان بحبه؟ حضنك. كل مرة بكون في حضنك ببقى بجد مش عايزة أقوم. نفسي الوقت يقف شوية وإحنا كده.","🫂"],
  ["Ten little reasons","بحب إنك بتفهمني من غير ما أتكلم. بحب حنيتك وطيبتك، وخوفك عليا، واهتمامك بالتفاصيل. بحب ضحكتك، ووجودك، وطريقتك معايا. بحب إنك بقيت جزء من يومي ومن قلبي. وبحب كل حاجة بينا.","💞"],
  ["A little promise","لو رجع بيا الزمن لأول يوم شوفتك فيه، هختارك تاني. نفسي أفضل الشخص اللي تحكيله كل حاجة، ونفضل سند وأمان لبعض مهما الأيام اتغيرت.","🤍"],
  ["My prayer","ربنا يديمك في حياتي، ويحفظك من كل حاجة وحشة، ويفضل قلبك مرتاح. أنا مش بطلب من الدنيا كتير… بس نفسي أفضل أشوفك بخير وتفضل جنبي.","🤲"],
  ["My favorite person","يا أحلى عبد الرحمن في الدنيا كلها، أنا بحب كل حاجة بينا؛ ذكرياتنا وضحكنا وخناقاتنا واهتمامك بيا. أنا بحبك، أنا بحبك، أنا بحبك. ❤️","💌"]
];
let index = 0;
const $ = id => document.getElementById(id);

function show(id) {
  ["lock","intro","story","ending"].forEach(x => $(x).classList.toggle("hidden", x !== id));
}

function render() {
  const m = memories[index];
  $("count").textContent = `ذكرى ${index + 1} من ${memories.length}`;
  $("emoji").textContent = m[2];
  $("heading").textContent = m[0];
  $("message").textContent = m[1];
  $("bar").style.width = ((index + 1) / memories.length * 100) + "%";
  $("back").style.visibility = index === 0 ? "hidden" : "visible";
  $("next").textContent = index === memories.length - 1 ? "آخر رسالة ❤️" : "Next ❤️";
}

$("togglePass").onclick = () => {
  const input = $("password");
  input.type = input.type === "password" ? "text" : "password";
};

$("unlock").onclick = () => {
  if ($("password").value.trim() === password) {
    $("error").textContent = "";
    show("intro");
  } else {
    $("error").textContent = "الباسورد مش صح… جرّب تاني ❤️";
  }
};

$("password").addEventListener("keydown", e => {
  if (e.key === "Enter") $("unlock").click();
});

$("start").onclick = () => { index = 0; render(); show("story"); };
$("next").onclick = () => { if (index < memories.length - 1) { index++; render(); } else show("ending"); };
$("back").onclick = () => { if (index > 0) { index--; render(); } };
$("again").onclick = () => { index = 0; render(); show("story"); };
</script>
</body>
</html>
