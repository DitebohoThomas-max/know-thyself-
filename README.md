<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Innerprint — 8 questions. One honest look at yourself.</title>
<meta name="description" content="A short test that shows you how you really operate under pressure — plus one deep question every day.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Karla:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#241B35;
    --ink-2:#2E2244;
    --card:#38294F;
    --cream:#F2EBDD;
    --cream-dim:#CBC2B4;
    --gold:#D9A441;
    --coral:#E0705A;
    --blue:#8FA8C8;
    --sage:#7FB79A;
    --radius:18px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    background:var(--ink);
    color:var(--cream);
    font-family:'Karla',sans-serif;
    font-size:17px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  a{color:var(--gold)}
  .wrap{max-width:640px;margin:0 auto;padding:0 22px}

  /* ---------- HERO ---------- */
  header{padding:64px 0 48px;text-align:center}
  .brand{
    font-family:'Fraunces',serif;font-weight:600;font-size:15px;
    letter-spacing:.28em;text-transform:uppercase;color:var(--gold);
    margin-bottom:34px;
  }
  h1{
    font-family:'Fraunces',serif;font-weight:700;
    font-size:clamp(34px,8vw,52px);line-height:1.12;
    margin-bottom:18px;
  }
  h1 em{font-style:italic;color:var(--gold)}
  .sub{color:var(--cream-dim);max-width:420px;margin:0 auto 34px}
  .btn{
    display:inline-block;border:0;cursor:pointer;
    font-family:'Karla',sans-serif;font-weight:700;font-size:17px;
    background:var(--gold);color:var(--ink);
    padding:15px 34px;border-radius:999px;
    transition:transform .15s ease, box-shadow .15s ease;
  }
  .btn:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(217,164,65,.28)}
  .btn:focus-visible{outline:3px solid var(--cream);outline-offset:3px}
  .btn.ghost{background:transparent;color:var(--cream);border:1.5px solid rgba(242,235,221,.35)}
  .hint{font-size:13.5px;color:var(--cream-dim);margin-top:14px}

  /* ---------- SECTIONS ---------- */
  section{padding:52px 0}
  .eyebrow{
    font-size:12.5px;font-weight:700;letter-spacing:.22em;text-transform:uppercase;
    color:var(--gold);margin-bottom:10px;
  }
  h2{font-family:'Fraunces',serif;font-weight:600;font-size:27px;margin-bottom:8px}

  /* ---------- QUIZ ---------- */
  .quizcard{
    background:var(--card);border-radius:var(--radius);
    padding:30px 26px;margin-top:22px;
    box-shadow:0 12px 40px rgba(0,0,0,.30);
  }
  .dots{display:flex;gap:7px;margin-bottom:22px}
  .dots span{width:100%;height:4px;border-radius:2px;background:rgba(242,235,221,.15)}
  .dots span.done{background:var(--gold)}
  .qtext{font-family:'Fraunces',serif;font-size:21px;font-weight:600;line-height:1.35;margin-bottom:20px}
  .opt{
    display:block;width:100%;text-align:left;cursor:pointer;
    background:var(--ink-2);color:var(--cream);
    border:1.5px solid transparent;border-radius:12px;
    font-family:'Karla',sans-serif;font-size:16px;line-height:1.45;
    padding:14px 16px;margin-bottom:11px;
    transition:border-color .12s ease, transform .12s ease;
  }
  .opt:hover{border-color:var(--gold);transform:translateX(3px)}
  .opt:focus-visible{outline:2px solid var(--gold);outline-offset:2px}

  /* ---------- RESULT ---------- */
  .resultcard{
    border-radius:var(--radius);padding:36px 26px 30px;margin-top:22px;
    text-align:center;background:var(--card);
    border-top:6px solid var(--accent,var(--gold));
    box-shadow:0 12px 40px rgba(0,0,0,.30);
  }
  .blot{width:150px;height:150px;margin:0 auto 18px;display:block}
  .rlabel{font-size:12.5px;font-weight:700;letter-spacing:.22em;text-transform:uppercase;color:var(--cream-dim)}
  .rname{font-family:'Fraunces',serif;font-size:34px;font-weight:700;color:var(--accent,var(--gold));margin:4px 0 14px}
  .rdesc{color:var(--cream);margin-bottom:20px;text-align:left}
  .rrow{display:flex;gap:12px;text-align:left;margin-bottom:12px}
  .rrow .tag{flex:0 0 auto;font-weight:700;font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--accent,var(--gold));padding-top:2px}
  .rrow p{font-size:15.5px;color:var(--cream-dim)}
  .ractions{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-top:24px}
  .brandmark{margin-top:22px;font-family:'Fraunces',serif;font-size:13px;letter-spacing:.24em;text-transform:uppercase;color:var(--cream-dim)}

  /* ---------- QOTD ---------- */
  .qotd{
    background:linear-gradient(160deg,var(--ink-2),var(--card));
    border-radius:var(--radius);padding:34px 26px;margin-top:22px;
    border:1px solid rgba(217,164,65,.25);
  }
  .qotd-date{font-size:13px;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);margin-bottom:14px;font-weight:700}
  .qotd-q{font-family:'Fraunces',serif;font-style:italic;font-size:24px;line-height:1.4}
  .qotd-note{margin-top:16px;font-size:14px;color:var(--cream-dim)}

  /* ---------- AD SLOTS ----------
     Once AdSense approves you, paste your ad unit code inside these divs.
     They are invisible until then. */
  .ad-slot{margin:10px auto;text-align:center}

  footer{padding:44px 0 60px;text-align:center;color:var(--cream-dim);font-size:13.5px}
  .hidden{display:none}

  @media (prefers-reduced-motion: reduce){
    *{transition:none!important;animation:none!important}
    html{scroll-behavior:auto}
  }
</style>
</head>
<body>

<header class="wrap">
  <div class="brand">Innerprint</div>
  <h1>How well do you <em>actually</em> know yourself?</h1>
  <p class="sub">8 quick questions. No sign-up. One honest look at how you operate when it counts.</p>
  <button class="btn" onclick="startQuiz()">Take the test</button>
  <p class="hint">Takes about 90 seconds · New deep question every day below</p>
</header>

<!-- AdSense slot: top -->
<div class="ad-slot" id="ad-top"></div>

<section class="wrap" id="quiz-section">
  <div class="eyebrow">The Test</div>
  <h2>What drives you under pressure?</h2>

  <div class="quizcard" id="quizcard">
    <div class="dots" id="dots"></div>
    <div id="qbody">
      <p class="qtext">Press <strong>Take the test</strong> above to begin.</p>
    </div>
  </div>

  <div id="resultwrap" class="hidden"></div>
</section>

<!-- AdSense slot: middle (highest value — people linger on results) -->
<div class="ad-slot" id="ad-mid"></div>

<section class="wrap">
  <div class="eyebrow">Question of the Day</div>
  <h2>One question. Sit with it.</h2>
  <div class="qotd">
    <div class="qotd-date" id="qotd-date"></div>
    <div class="qotd-q" id="qotd-q"></div>
    <p class="qotd-note">A new question appears here every day. No answer required — just don't lie to yourself.</p>
  </div>
</section>

<footer class="wrap">
  Innerprint · Made for people who like the hard questions.<br>
  This is a reflection tool, not psychological advice.
</footer>

<script>
/* ================= QUIZ ================= */
const QUESTIONS = [
  {q:"A plan falls apart an hour before the deadline. Your first move?",
   o:[["Stay calm, quietly rebuild what can be saved","A"],
      ["Take charge and start giving direction","C"],
      ["Rally everyone — energy fixes panic","S"],
      ["Step back and analyse exactly what went wrong","M"]]},
  {q:"In a room full of strangers, you usually…",
   o:[["Observe first, speak when it matters","A"],
      ["Find the most useful person to talk to","C"],
      ["End up in the middle of a conversation somehow","S"],
      ["Watch people closely — you notice everything","M"]]},
  {q:"What frustrates you most in other people?",
   o:[["Unnecessary drama","A"],
      ["Slowness and excuses","C"],
      ["Negativity that kills the mood","S"],
      ["Carelessness — people who don't think","M"]]},
  {q:"When you win at something, you…",
   o:[["Feel satisfied quietly and move on","A"],
      ["Immediately set the next target","C"],
      ["Celebrate — wins are meant to be shared","S"],
      ["Review it — could it have been done better?","M"]]},
  {q:"Your ideal Saturday looks like…",
   o:[["Peace. No demands, no noise","A"],
      ["Progress on something that matters","C"],
      ["People, plans, somewhere to be","S"],
      ["Depth — a book, a project, your own head","M"]]},
  {q:"When someone criticises you, your honest first reaction is…",
   o:[["It doesn't shake you much either way","A"],
      ["Push back if they're wrong","C"],
      ["It stings — you want people on your side","S"],
      ["You replay it for days, checking if it's true","M"]]},
  {q:"Big decisions — how do you actually make them?",
   o:[["Slowly. Time reveals the answer","A"],
      ["Fast. Gather the essentials, commit","C"],
      ["Talk it through with people you trust","S"],
      ["Research everything. Twice","M"]]},
  {q:"What do people come to you for?",
   o:[["Calm when everything is chaos","A"],
      ["Getting things done, no excuses","C"],
      ["Lifting the mood, making it fun","S"],
      ["The truth, and the detail others miss","M"]]}
];

const RESULTS = {
  A:{name:"The Anchor",color:"var(--blue)",hex:"#8FA8C8",
     desc:"You are the still point in the storm. While others react, you absorb. People underestimate you right up until everything collapses — and then they realise you were the one holding it together the whole time.",
     strength:"Unshakeable composure. You make hard things look calm.",
     blind:"Your calm can become passivity. Sometimes the situation needs you to push, not wait."},
  C:{name:"The Flame",color:"var(--coral)",hex:"#E0705A",
     desc:"You move first. Where others see obstacles, you see a to-do list. You'd rather make a wrong decision than no decision — and most of the time, momentum proves you right.",
     strength:"Drive. You turn intention into action faster than anyone around you.",
     blind:"Impatience. You sometimes bulldoze people who just needed ten more seconds."},
  S:{name:"The Spark",color:"var(--gold)",hex:"#D9A441",
     desc:"Rooms change when you walk in. You run on connection — ideas, people, energy. Your optimism isn't naivety; it's a strategy, and it works more often than the cynics admit.",
     strength:"You make people believe things are possible. That is rarer than talent.",
     blind:"Follow-through. Starting is easy for you; finishing is where you're tested."},
  M:{name:"The Well",color:"var(--sage)",hex:"#7FB79A",
     desc:"You go deep where others skim. You see the flaw in the plan, the meaning behind the words, the detail everyone missed. Your inner world is bigger than most people will ever know.",
     strength:"Depth and precision. When you commit to something, the quality is undeniable.",
     blind:"Overthinking. Perfect is a place you visit; don't try to live there."}
};

let idx = 0;
let tally = {A:0,C:0,S:0,M:0};

function startQuiz(){
  idx = 0; tally = {A:0,C:0,S:0,M:0};
  document.getElementById('resultwrap').classList.add('hidden');
  document.getElementById('quizcard').classList.remove('hidden');
  renderQ();
  document.getElementById('quiz-section').scrollIntoView({behavior:'smooth'});
}

function renderQ(){
  const dots = QUESTIONS.map((_,i)=>`<span class="${i<idx?'done':''}"></span>`).join('');
  document.getElementById('dots').innerHTML = dots;
  const item = QUESTIONS[idx];
  const opts = item.o.map(([t,k])=>`<button class="opt" onclick="pick('${k}')">${t}</button>`).join('');
  document.getElementById('qbody').innerHTML = `<p class="qtext">${idx+1}. ${item.q}</p>${opts}`;
}

function pick(k){
  tally[k]++;
  idx++;
  if(idx < QUESTIONS.length){ renderQ(); }
  else { showResult(); }
}

function blotSVG(hex){
  /* mirrored Rorschach-style blot */
  const half = `M75,20 C60,28 66,45 52,50 C38,55 40,70 48,80 C54,88 46,98 55,108 C63,117 72,110 75,120 L75,20 Z`;
  return `<svg class="blot" viewBox="0 0 150 140" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <g fill="${hex}" opacity="0.92">
      <path d="${half}"/>
      <path d="${half}" transform="translate(150,0) scale(-1,1)"/>
    </g>
    <circle cx="75" cy="66" r="6" fill="${hex}"/>
  </svg>`;
}

function showResult(){
  const winner = Object.keys(tally).sort((a,b)=>tally[b]-tally[a])[0];
  const r = RESULTS[winner];
  document.getElementById('quizcard').classList.add('hidden');
  const wrap = document.getElementById('resultwrap');
  wrap.classList.remove('hidden');
  wrap.innerHTML = `
    <div class="resultcard" style="--accent:${r.color}">
      ${blotSVG(r.hex)}
      <div class="rlabel">Your Innerprint</div>
      <div class="rname">${r.name}</div>
      <p class="rdesc">${r.desc}</p>
      <div class="rrow"><span class="tag">Strength</span><p>${r.strength}</p></div>
      <div class="rrow"><span class="tag">Blind spot</span><p>${r.blind}</p></div>
      <div class="ractions">
        <button class="btn" onclick="shareResult('${r.name}')">Share your result</button>
        <button class="btn ghost" onclick="startQuiz()">Retake</button>
      </div>
      <div class="brandmark">Innerprint</div>
    </div>`;
  wrap.scrollIntoView({behavior:'smooth'});
}

function shareResult(name){
  const text = `My Innerprint: ${name}. 8 questions — scarily accurate. What's yours?`;
  const url = window.location.href;
  if(navigator.share){
    navigator.share({title:'Innerprint', text, url}).catch(()=>{});
  } else {
    navigator.clipboard.writeText(`${text} ${url}`).then(()=>{
      alert('Copied! Paste it in your story or bio.');
    });
  }
}

/* ================= QUESTION OF THE DAY ================= */
const QOTD = [
  "What would you attempt if you knew nobody would laugh?",
  "Which habit of yours would embarrass you if everyone could see it?",
  "Who are you when nobody is watching — honestly?",
  "What are you pretending not to know?",
  "If your younger self met you today, what would surprise them most?",
  "What do you keep saying you'll start 'next week'?",
  "Whose approval are you still chasing, and why theirs?",
  "What's the most useful criticism you've ever ignored?",
  "What would you do differently if you fully trusted yourself?",
  "What's something you believe that most people around you don't?",
  "Which of your strengths is secretly also your biggest weakness?",
  "What are you avoiding because it might actually work?",
  "When did you last change your mind about something important?",
  "What would your enemies say is true about you?",
  "If effort were guaranteed to pay off, what would you commit to today?",
  "What's the kindest thing you've never told someone?",
  "What part of your routine exists only because you're scared to change it?",
  "What do you want that you've never said out loud?",
  "Which failure taught you more than any success?",
  "If you had to defend your last month in court, what's your case?",
  "What are you tolerating that you shouldn't be?",
  "Who gets the best version of you — and who deserves it more?",
  "What compliment do you find hardest to believe?",
  "If fear disappeared for 24 hours, what would you do first?",
  "What's the difference between who you are and who you say you are?",
  "What promise to yourself have you broken the most times?",
  "What would you fight for if fighting cost you everything?",
  "When are you most yourself?",
  "What lesson does life keep repeating because you keep failing it?",
  "What would you stop doing today if you truly respected your own time?"
];

(function initQOTD(){
  const now = new Date();
  const start = new Date(now.getFullYear(),0,0);
  const day = Math.floor((now - start) / 86400000);
  const q = QOTD[day % QOTD.length];
  const opts = {weekday:'long', day:'numeric', month:'long'};
  document.getElementById('qotd-date').textContent = now.toLocaleDateString('en-ZA', opts);
  document.getElementById('qotd-q').textContent = q;
})();
</script>
</body>
</html>
