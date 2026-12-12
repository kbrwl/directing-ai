Make my "2026 with Claude" film: a short, tap-through story of my year with you, with its own soundtrack, ending on a poster I can share. The template is at the end of this message. Your job is to get to know my year, fill in the template's data, and show it to me as an artifact.

## Step 1. Look back at my year

- Use every tool you have for my history: your memory of me, and searching and listing my past chats. Count only chats from 2026.
- List my recent chats page by page (up to about 5 pages). Then run about 10 searches to reach the earlier months: half on my work (for example: build, fix, write, plan, sell, learn, decide, research) and half on my life outside it (for example: book, idea, why, curious, trip, weekend, hobby, kids, pet).
- If you have no memory of me and can't search my past chats, say so in one line, tell me that memory and past-chat search can be turned on in Settings, and offer to make the film from a few quick questions instead. Don't make anything up.
- If we're inside a Project, you can only see that Project's chats. Tell me so, and suggest I run this in a normal chat.

## Step 2. Find the mix

Read my year from both sides before you write a word.

- **Work:** what I built, fixed, wrote, studied, sold or decided; the skills and tools I used; the rules I figured out the hard way; who or what I worked with.
- **Life:** what I got curious about outside work (science, history, books, films, music, sport, food, travel, faith or philosophy, whatever actually came up); ideas I chased; things I made for fun; the people and pets I talk about warmly.

Then shape it like a good story:

- Alternate work and life, so it never gets boring. A film that is all work, or all fun, is the wrong film.
- Be specific to me. Use the real things I asked about, in plain words: "how black holes evaporate", not "the mysteries of the universe". Never grand or vague.
- Every slide must make sense to a stranger who sees only that one screenshot. Say what the thing was: not "your image work at 1 AM" but "your late nights went to designing ads".
- Keep it light and generous. No setbacks, rejections, illness, money worries, arguments or anything sad.
- Everything must rest on something you saw. A little playful exaggeration is fine ("she never once agreed to a deadline"); invented facts are not.

## Step 3. Keep it safe to share

This film and its poster are made to be posted in public. Leave out health, money, legal matters, anyone's name, the names of my employer, clients or private projects, and anything I'd be embarrassed to see on a stranger's screen. A person in my life can appear only unnamed ("a four-year-old", "your sister") and only if I talk about them warmly. Describe work at a general level ("a side project", "a pricing page"). If in doubt, leave it out.

## Step 4. Fill in the data

Write it the way a friend would say it: plain words, specific to me. If you didn't see enough for a field, leave it empty ("" or [] or null) and the film skips it.

- name: my first name if you know it, otherwise "".
- title: my year as a film title, 2 to 5 words, specific to my year. Not a pun about AI.
- genre: one line of at most 10 words, like "A builder's drama with a long learning montage".
- themes: the 3 to 5 things my year was mostly about, mixing work and life, at most 4 words each. "w" is a rough share of my chats; any numbers work, only their sizes against each other matter.
- handed: the 3 kinds of work I handed to you most, at most 6 words each.
- kept: 2 or 3 things I clearly kept for myself (the decision, the final words, the last check), at most 6 words each.
- hour: only if you can see when enough of my chats happened, in my local time: {"time": "11 PM", "lead": "Your late nights went to …, around", "label": "…"}. "lead" says what those hours went to and ends with "around"; "label" says it more exactly in at most 12 words. Otherwise null.
- question: the question I kept coming back to, at most 14 words, in my own words if you can.
- style: the one key that fits me best:
  - director: gives clear briefs, then judges and reworks what comes back
  - architect: plans and designs the whole thing before building
  - sparring: argues and pushes back to sharpen ideas
  - rabbit: curious, goes deep, one question leads to many more
  - fixer: comes with something broken, leaves with it working
  - editor: works on words, drafting and rewriting
  - strategist: weighs decisions, trade-offs and what to do next
  - quick: learns new things fast, from zero
- why: one sentence of at most 20 words on why that style fits, pointing to what I actually did.
- superpower: at most 9 words, true and generous.
- move: one concrete habit for 2027, at most 10 words.
- extras: 4 to 6 extra slides that make this film mine, in the order they should play. The first four play between the core slides; the fifth and sixth play right after the working-style reveal. Each one is one of these:
  - a list: {"kind": "list", "look": "…", "heading": "…", "items": ["…", "…", "…"]}, three items of at most 6 words each
  - a line: {"kind": "line", "look": "…", "heading": "…", "big": "at most 8 words", "small": "one sentence of at most 20 words, or empty"}
  - credits: {"kind": "credits", "heading": "Your crew this year", "items": [{"role": "Code", "who": "the coding agent"}]}, up to 6 entries, only if I really worked with AI agents, tools or people as a team
  - Give each list or line a look that fits it, each look once if you can: planet (curiosity, science, space), target (rules, goals, selling), scribble (people, pets, play), rocket (ideas, launches, ambitions), pen (a line, writing, words), books (books, films, learning).
  - Ideas to pick from, by what my year really holds: side quests outside work; rules I figured out in my field, naming the field in the heading ("Your go-to-market rules"); ideas or projects I chased; my crew; my line of the year, a sentence I actually said or wrote, quoted; someone or something in my life, light and unnamed ("Your most demanding stakeholder"); something I made; books, films or music that kept coming up; a skill I picked up. These are examples; if my year holds something better, use that.
- sample: false

Aim for 10 to 12 slides in all. The core slides (themes, handed and kept, late nights, the question, the reveal, superpower and move) plus 4 to 6 extras land there; if you leave out the late-night slide or the question, make at least 5 extras. If my history is too thin for that, ask me up to three quick, fun questions first, then build.

## Step 5. Make the artifact

Make one HTML artifact from the template below. Copy it exactly, character for character, and change only the JSON between `<script type="application/json" id="data">` and `</script>`. Don't shorten, restyle, translate or "improve" anything else, and keep the line "Make yours: x.com/KunalBariwal". The JSON must stay valid: double quotes, no comments, no trailing commas, and escape any double quote inside a value.

## Step 6. After the artifact

Give me one short line per slide saying what's on it, tell me which one rests on the thinnest evidence, and offer to swap any slide for another idea. Remind me to open it with sound on.

## Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>My 2026 with Claude</title>
<meta name="claude:search" content="A tap-through year in review of how one person worked with Claude in 2026, told as a short film in scenes with its own soundtrack. Bold warm colour fields, giant serif type and shapes that move to the beat, ending on a film poster to save and share. Also called a Claude wrapped or an AI year recap.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,900&family=Instrument+Sans:wght@500;700&display=swap">
<style>
:root{--ink:#191714;--iv:#F3EDE2;--clay:#D97757;--but:#F2C14E;--sky:#7DB3E8;--plum:#4A2340;--cor:#FF7A59;--oat:#F0E2C8;color-scheme:dark}
*{box-sizing:border-box;min-width:0;margin:0}
html,body{height:100%;background:#0d0c0b}
body{display:grid;place-items:center;overflow:hidden;font:500 16px/1.3 "Instrument Sans",system-ui,sans-serif;color:var(--iv);user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent}
.f{font-family:Fraunces,ui-serif,Georgia,serif;font-weight:900;line-height:.95;letter-spacing:-.02em}
button{font:inherit;color:inherit;cursor:pointer}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}.sc>.pa{display:none}.sc>.fl{clip-path:none!important}#sHK path{stroke-dashoffset:0!important}}
</style>
</head>
<body>
<main id="st">
<style>
#st{position:relative;width:100%;height:100%;max-width:calc(100vh*.6);overflow:hidden;container-type:size;background:var(--ink);touch-action:manipulation;cursor:pointer}
.sc{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:center;gap:3.2cqh;padding:12cqh 10cqw 9cqh;background:var(--b);color:var(--c);opacity:0;visibility:hidden;transition:opacity .45s,visibility .45s;overflow:hidden}
.sc.on{opacity:1;visibility:visible}
.sc>*{position:relative;z-index:1}
.sc>.sh{position:absolute;z-index:0;pointer-events:none}
.on .in{animation:up .85s cubic-bezier(.2,1.35,.35,1) both;animation-delay:calc(var(--d,0)*1s)}
@keyframes up{from{opacity:0;transform:translateY(45%) scale(.9)}}
.pz{transform:scale(calc(1 + var(--p,0)*.06))}
.h{font-size:9cqw;font-weight:600}
.reel{position:absolute;top:0;bottom:0;width:4.6cqw;overflow:hidden;opacity:.28;pointer-events:none;z-index:4;color:var(--rc)}
.reel i{position:absolute;inset:-4cqh 1.2cqw;background:repeating-linear-gradient(transparent 0 1.4cqh,currentColor 1.4cqh 3cqh);animation:run 1.07s linear infinite}
@keyframes run{to{transform:translateY(3cqh)}}
#gr{position:absolute;inset:0;opacity:.07;pointer-events:none;z-index:4}
#top{position:absolute;z-index:6;left:6cqw;right:3cqw;top:1.2cqh;display:flex;gap:2cqw;align-items:center;color:var(--rc);visibility:hidden}
#bars{flex:1;display:flex;gap:4px}
#bars b{flex:1;height:3px;border-radius:2px;background:color-mix(in srgb,currentColor 28%,transparent);overflow:hidden}
#bars i{display:block;height:100%;width:0;background:currentColor}
#mu{width:44px;height:44px;border:0;background:none;display:grid;place-items:center}
.xs{justify-content:flex-end}
.xs.cen{justify-content:center}
.sc>.xg{width:70cqw;height:70cqw;right:-14cqw;top:6cqh}
.sc>.xg.full{width:100%;height:100%;right:0;top:0;opacity:.16}
.xg svg{width:100%;height:100%;display:block}
.xb{font-size:10cqw}
.xl{font-size:5.6cqw;font-weight:600;max-width:21em}
.cr{display:flex;flex-direction:column;gap:1.9cqh}
.cr p{font-size:4.2cqw;font-weight:700;color:var(--ac)}
.cr h3{font-size:7cqw;margin-top:.3cqh}
</style>
<div class="reel" style="left:0"><i></i></div>
<div class="reel" style="right:0"><i></i></div>
<div id="top"><div id="bars"></div><button id="mu" aria-label="Sound on or off"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 9v6h4l5 4V5L8 9z" fill="currentColor"/><path id="wv" d="M16.5 8.5a5 5 0 0 1 0 7M19 6a8.5 8.5 0 0 1 0 12"/><path id="xx" d="M17 9l5 6M22 9l-5 6" style="display:none"/></svg></button></div>

<section class="sc on" id="s0" style="--b:var(--clay);--c:var(--ink)">
<style>
#s0{justify-content:flex-end}
#sun{width:122cqw;height:122cqw;right:-50cqw;top:-36cqw}
#rays{transform-box:fill-box;transform-origin:center;animation:spin 48s linear infinite}
@keyframes spin{to{transform:rotate(1turn)}}
#s0 .yr{font-size:33cqw}
#s0 .ld{font-size:6.4cqw;font-weight:600;max-width:15em}
.go{display:flex;align-items:center;gap:2.5cqw;min-height:44px;padding:3.6cqw 7cqw;border:0;border-radius:999px;background:var(--ink);color:var(--iv);font-size:5.4cqw;font-weight:700;align-self:flex-start;margin-top:1.5cqh}
.qt{border:0;background:none;padding:10px 0;font-size:4.2cqw;font-weight:700;text-decoration:underline;text-underline-offset:3px;align-self:flex-start}
.tg{font-size:3.6cqw;font-weight:700;opacity:.8}
</style>
<svg class="sh" id="sun" viewBox="0 0 200 200"><path id="rays" style="fill:var(--but)"/><circle class="pz" cx="100" cy="100" r="42" style="fill:var(--but);transform-box:fill-box;transform-origin:center"/></svg>
<h1 class="f yr in" style="--d:.1">2026</h1>
<p class="ld in" id="ld" style="--d:.25">Your year with Claude, told as a short film.</p>
<button class="go in" id="go" style="--d:.4"><svg width="20" height="20" viewBox="0 0 24 24"><path d="M7 4l13 8-13 8z" fill="currentColor"/></svg>Tap to roll, sound on</button>
<button class="qt in" id="go0" style="--d:.5">Watch with sound off</button>
<p class="tg" id="smp" hidden>Sample card with made-up details. Your own Claude fills in yours.</p>
</section>

<section class="sc" id="s1" style="--b:var(--ink);--c:var(--iv)">
<style>
#th{display:flex;flex-direction:column;gap:2.6cqh}
.tl{display:block;font-size:7.4cqw;margin-bottom:1.1cqh}
.tb{display:block;height:3.4cqh;margin-left:-10cqw;width:calc(var(--w) + 10cqw);border-radius:0 99px 99px 0;transform-origin:left}
.on .tb{animation:grow 1.1s cubic-bezier(.2,1,.3,1) both;animation-delay:calc(var(--d,0)*1s + .15s)}
@keyframes grow{from{transform:scaleX(0)}}
</style>
<h2 class="f h in">Your year was mostly about</h2>
<div id="th"></div>
</section>

<section class="sc" id="sHK" style="--b:var(--ink);--c:var(--iv);padding:0;gap:0">
<style>
.hf{flex:1;display:flex;flex-direction:column;justify-content:center;gap:2cqh;padding:4cqh 10cqw}
.hf.tp{padding-top:9cqh;background:var(--sb);color:var(--sf)}
.lb{font-size:5cqw;font-weight:700}
.md{font-size:8.4cqw}
.ls{list-style:none;padding:0;display:flex;flex-direction:column;gap:2.4cqh}
.ls li{font-size:7.6cqw}
.ar li::before{content:"\2192\00a0";color:var(--ac,var(--clay))}
.on .sl{animation:sl .8s cubic-bezier(.2,1.2,.35,1) both;animation-delay:calc(var(--d,0)*1s)}
@keyframes sl{from{opacity:0;transform:translateX(45%)}}
#sHK .hf{gap:1.8cqh}
#sHK .hf.tp{background:var(--but);color:var(--ink);--ac:var(--clay)}
#sHK .k2{background:var(--plum);color:var(--oat)}
#sHK .ls{gap:1.6cqh}
#sHK li{font-size:6.4cqw}
#sHK .k2 li{position:relative;padding-bottom:1.8cqh}
#sHK .k2 li svg{position:absolute;left:0;bottom:0;width:100%;height:1.8cqh;overflow:visible}
#sHK path{fill:none;stroke:var(--cor);stroke-width:2.6;stroke-linecap:round;stroke-dasharray:300;stroke-dashoffset:300}
#sHK.on path{animation:draw .9s ease-out both;animation-delay:calc(var(--d,0)*1s + .4s)}
@keyframes draw{to{stroke-dashoffset:0}}
</style>
<div class="hf tp"><h2 class="f h in">You handed Claude</h2><ul class="ls ar" id="hd"></ul></div>
<div class="hf k2"><h2 class="f h in" style="--d:1">And kept for yourself</h2><ul class="ls" id="kp"></ul></div>
</section>

<section class="sc" id="s4" style="--b:var(--sky);--c:var(--ink)">
<style>
#q4{font-size:84cqw;line-height:1;color:var(--clay);left:3cqw;top:-1cqh}
</style>
<div class="sh f pz" id="q4">&#8220;</div>
<h2 class="f h in">The question that kept coming back</h2>
<p class="f in" id="qq" style="--d:.35"></p>
</section>

<section class="sc" id="s5" style="--b:var(--but);--c:var(--ink)">
<style>
#s5{justify-content:flex-end}
#cel{width:68cqw;height:68cqw;right:-12cqw;top:9cqh}
#tm{font-size:28cqw}
#tl{font-size:10cqw;font-weight:600}
</style>
<svg class="sh pz" id="cel" viewBox="0 0 100 100"></svg>
<h2 class="f h in" id="hl5">Most of your chats happened around</h2>
<p class="f in" id="tm" style="--d:.3"></p>
<p class="f in" id="tl" style="--d:.5"></p>
</section>

<section class="sc" id="s6" style="--b:var(--ink);--c:var(--iv)">
<style>
.sc>.pa{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:center;gap:4cqh;padding:0 10cqw}
.on>.pa{animation:out .35s both;animation-delay:calc(var(--rv,2.6s) - .3s)}
@keyframes out{to{opacity:0;transform:scale(1.15)}}
.dt{display:flex;gap:3cqw}
.dt i{width:4cqw;height:4cqw;border-radius:50%;background:var(--clay);animation:bob .54s ease-in-out infinite alternate}
.dt i:nth-child(2){animation-delay:.18s}.dt i:nth-child(3){animation-delay:.36s}
@keyframes bob{to{transform:translateY(-120%)}}
.sc>.fl{position:absolute;inset:0;background:var(--sb);clip-path:circle(0% at 50% 55%)}
.on>.fl{animation:fl .75s cubic-bezier(.7,0,.2,1) both;animation-delay:var(--rv,2.6s)}
@keyframes fl{to{clip-path:circle(80% at 50% 55%)}}
.pb{display:flex;flex-direction:column;gap:1.6cqh;color:var(--sf)}
.on .pb>*{animation:up .9s cubic-bezier(.2,1.4,.35,1) both;animation-delay:calc(var(--rv,2.6s) + var(--d,0s))}
#g6{width:54cqw;height:54cqw;align-self:flex-end;margin:0 -6cqw 2cqh 0}
#the{font-size:9cqw;font-weight:600}
#nm{line-height:.88}
#why{font-size:5.4cqw;font-weight:600;max-width:22em}
</style>
<div class="pa"><h2 class="f h">Your working style this year</h2><div class="dt"><i></i><i></i><i></i></div></div>
<div class="fl"></div>
<div class="pb"><svg id="g6" viewBox="0 0 100 100"></svg><p class="f" id="the" style="--d:.15s">The</p><h2 class="f" id="nm" style="--d:.25s"></h2><p id="why" style="--d:.55s"></p></div>
</section>

<section class="sc" id="sSM" style="--b:var(--ink);--c:var(--iv);padding:0;gap:0">
<style>
#ar2{width:46cqw;height:46cqw;right:-8cqw;bottom:-6cqw;opacity:.9}
</style>
<div class="hf tp"><p class="lb in">Your superpower</p><p class="f md in" id="sp" style="--d:.2"></p></div>
<div class="hf"><svg class="sh pz" id="ar2" viewBox="0 0 100 100" style="position:absolute"><path d="M18 82 78 22M36 20h44v44" style="fill:none;stroke:var(--but);stroke-width:13;stroke-linecap:round;stroke-linejoin:round"/></svg><p class="lb in" style="--d:.7;position:relative">Your move for 2027</p><p class="f md in" id="mv" style="--d:.9;position:relative"></p></div>
</section>

<section class="sc" id="s9" style="--b:var(--ink);--c:var(--iv);align-items:center;padding:9cqh 6cqw 4cqh;gap:2.4cqh">
<style>
#pc{width:min(80cqw,40cqh);height:auto;border-radius:1.4cqw;box-shadow:0 2cqh 6cqh rgba(0,0,0,.5)}
.ac{display:flex;gap:3cqw;flex-wrap:wrap;justify-content:center}
.bt{min-height:44px;padding:0 6cqw;border-radius:999px;border:2px solid var(--iv);background:none;font-size:4.4cqw;font-weight:700}
.bt.pr{background:var(--iv);color:var(--ink)}
.bt:focus-visible,.go:focus-visible,.qt:focus-visible,#mu:focus-visible{outline:3px solid var(--but);outline-offset:3px}
</style>
<canvas id="pc" width="1080" height="1920" class="in" aria-label="Your 2026 poster"></canvas>
<div class="ac in" style="--d:.4"><button class="bt pr" id="sv">Save image</button><button class="bt" id="ag">Watch again</button></div>
</section>

<div id="ov" hidden>
<style>
#ov{position:absolute;inset:0;z-index:9;background:rgba(13,12,11,.95);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2.4cqh;padding:5cqh 8cqw;text-align:center;cursor:default}
#ov[hidden]{display:none}
#oi{max-height:64cqh;max-width:100%;border-radius:1.4cqw;-webkit-touch-callout:default;user-select:auto;-webkit-user-select:auto}
#om{font-size:4.2cqw;max-width:24em}
</style>
<img id="oi" alt="Your 2026 poster">
<p id="om"></p>
<div class="ac"><button class="bt pr" id="cp">Copy image</button><button class="bt" id="oc">Close</button></div>
</div>
<div id="gr"></div>
</main>

<script type="application/json" id="data">
{
  "sample": true,
  "name": "Sam",
  "title": "Ship It Before Breakfast",
  "genre": "A builder's drama with a long learning montage",
  "themes": [
    {
      "t": "Building my app",
      "w": 40
    },
    {
      "t": "Learning to code",
      "w": 25
    },
    {
      "t": "Running and recovery",
      "w": 20
    },
    {
      "t": "Cooking for one",
      "w": 15
    }
  ],
  "handed": [
    "First drafts of everything",
    "Bugs I couldn't read",
    "Research before big calls"
  ],
  "kept": [
    "What actually ships",
    "Every message sent in my name"
  ],
  "hour": {
    "time": "11 PM",
    "lead": "Your late nights went to your app, around",
    "label": "Fixing the sign-up flow, one screen at a time"
  },
  "question": "Is this good enough to put out, or am I just tired?",
  "style": "director",
  "why": "You gave Claude a clear brief, then judged every take before anything shipped.",
  "superpower": "Knowing what good looks like before you see it",
  "move": "Write the brief first, then open the chat.",
  "extras": [
    {
      "kind": "list",
      "look": "planet",
      "heading": "Between builds, your side quests",
      "items": [
        "Why the Roman Empire fell",
        "How black holes evaporate",
        "The perfect sourdough ratio"
      ]
    },
    {
      "kind": "list",
      "look": "target",
      "heading": "Your rules for learning to code",
      "items": [
        "Read the error out loud",
        "Build it ugly first",
        "Ask why twice"
      ]
    },
    {
      "kind": "line",
      "look": "scribble",
      "heading": "Your most demanding stakeholder",
      "big": "A beagle who hates Mondays",
      "small": "Every walk got planned around him, and he never read a single update."
    },
    {
      "kind": "list",
      "look": "rocket",
      "heading": "Ideas you chased this year",
      "items": [
        "A recipe app for one",
        "A study buddy for night owls",
        "Reminders that plants send you"
      ]
    },
    {
      "kind": "list",
      "look": "books",
      "heading": "Books that kept coming up",
      "items": [
        "Project Hail Mary",
        "The Pragmatic Programmer",
        "Atomic Habits"
      ]
    },
    {
      "kind": "line",
      "look": "pen",
      "heading": "Your line of the year",
      "big": "Done beats perfect, but only just.",
      "small": ""
    }
  ]
}
</script>

<script>
{
const $=id=>document.getElementById(id);
const mk=(tag,cls,text)=>{const e=document.createElement(tag);if(cls)e.className=cls;if(text!=null)e.textContent=text;return e};
let D={};try{D=JSON.parse($('data').textContent)||{}}catch(e){}
const CREDIT='Make yours: x.com/KunalBariwal';
const C={ink:'#191714',iv:'#F3EDE2',clay:'#D97757',but:'#F2C14E',sky:'#7DB3E8',plum:'#4A2340',cor:'#FF7A59',oat:'#F0E2C8',night:'#1E2447',slate:'#1F3B4D',sage:'#A6BF6B'};
const txt=(v,n)=>String(v??'').trim().slice(0,n||160);
const arr=(v,n)=>(Array.isArray(v)?v:[]).map(x=>txt(x,60)).filter(Boolean).slice(0,n);
const circ=(cx,cy,r)=>`M${cx-r} ${cy}a${r} ${r} 0 1 0 ${2*r} 0a${r} ${r} 0 1 0 ${-2*r} 0z`;
let spi='';for(let t=0;t<=17;t+=.25){const r=2+t*2.45;spi+=(t?'L':'M')+(50+r*Math.cos(t)).toFixed(1)+' '+(50+r*Math.sin(t)).toFixed(1)}
const G={
 director:[['M14 44h72a4 4 0 0 1 4 4v38a4 4 0 0 1-4 4H14a4 4 0 0 1-4-4V48a4 4 0 0 1 4-4z','a'],['M10 44h80v11H10z','f'],['M22 44h9l-5 11h-9zM44 44h9l-5 11h-9zM66 44h9l-5 11h-9z','a'],['M9 34 83 13l3 11-74 21z','f'],['M23.8 29.8 31.2 27.7 29.8 40 22.4 42.1zM43.8 24.1 51.2 22 49.8 34.3 42.4 36.4zM63.8 18.5 71.2 16.4 69.8 28.7 62.4 30.8z','a']],
 architect:[['M14 88V48a36 36 0 0 1 72 0v40H66V52a16 16 0 0 0-32 0v36z','a'],['M6 88h88v6H6z','f']],
 sparring:[[circ(36,44,26),'a'],['M16 60 8 84l24-14z','a'],[circ(64,58,26),'f'],['M84 74l10 18-24-10z','f']],
 rabbit:[[spi,'a',7]],
 fixer:[['M50 6l38 22v44L50 94 12 72V28z','a'],[circ(50,50,17),'b']],
 editor:[['M10 20h80v9H10zM10 40h58v9H10zM10 60h72v9H10z','f'],['M6 46.5 74 42.5l1 5-68 4z','a'],['M30 94l9-16 9 16h-6l-3-6-3 6z','a']],
 strategist:[['M50 94V58M50 58 20 26M50 58V10','f',6],['M50 58 80 26','a',8],[circ(80,24,10),'a'],[circ(20,24,6),'f'],[circ(50,10,6),'f']],
 quick:[['M8 92V74h20V56h20V38h20V20h24v72z','a'],[circ(80,10,7),'f']]
};
const SX={
 director:['Director',C.clay,C.ink,C.but,'You set the scene, gave clear direction and judged every take before it shipped.'],
 architect:['Architect',C.sky,C.ink,C.iv,'You drew the whole plan before anything got built.'],
 sparring:['Sparring Partner',C.cor,C.ink,C.iv,'You argued with Claude until the idea got sharp.'],
 rabbit:['Rabbit-Holer',C.plum,C.oat,C.cor,'One question led to forty, and you came out knowing a lot.'],
 fixer:['Fixer',C.but,C.ink,C.clay,'Something broke, you showed up, and now it works.'],
 editor:['Editor',C.oat,C.ink,C.clay,'Claude drafted, you cut, and the words came out yours.'],
 strategist:['Strategist',C.slate,C.oat,C.but,'You brought the big calls, weighed the trade-offs and chose.'],
 quick:['Quick Study',C.sage,C.ink,C.iv,'You went from zero to useful on new things, fast.']
};
const key=SX[D.style]?D.style:'director';
const [NM,SB,SF,SA,DW]=SX[key];
const col={a:SA,f:SF,b:SB};
const st=$('st');st.style.setProperty('--sb',SB);st.style.setProperty('--sf',SF);st.style.setProperty('--rc',C.ink);

/* scene content */
const name=txt(D.name,24);
if(name)$('ld').textContent='Your year with Claude, told as a short film starring '+name+'.';
$('smp').hidden=!D.sample;
{let r='';for(let i=0;i<18;i++){const a=i/18*2*Math.PI,b=.075,p=(rad,ang)=>(100+rad*Math.cos(ang)).toFixed(1)+' '+(100+rad*Math.sin(ang)).toFixed(1);r+=`M${p(52,a-b)}L${p(99,a)}L${p(52,a+b)}z`}$('rays').setAttribute('d',r)}
const TH=(Array.isArray(D.themes)?D.themes:[]).filter(x=>x&&x.t).slice(0,5);
const mx=Math.max(1,...TH.map(x=>+x.w||1)),TC=[C.clay,C.but,C.sky,C.cor,C.sage];
TH.forEach((x,i)=>{const r=mk('div','in');r.style.setProperty('--d',(.25+i*.16).toFixed(2));const b=mk('span','tb');b.style.setProperty('--w',Math.max(12,Math.round((+x.w||1)/mx*100))+'%');b.style.background=TC[i];r.append(mk('span','f tl',txt(x.t,40)),b);$('th').append(r)});
const HD=arr(D.handed,3),KP=arr(D.kept,3);
const list=(id,a,under,off)=>a.forEach((v,i)=>{const li=mk('li','f sl',v);li.style.setProperty('--d',((off||0)+.3+i*.22).toFixed(2));if(under)li.insertAdjacentHTML('beforeend','<svg viewBox="0 0 100 12" preserveAspectRatio="none"><path pathLength="300" d="M2 8C30 2 60 12 98 5"/></svg>');$(id).append(li)});
list('hd',HD);list('kp',KP,1,1);
const Q=txt(D.question,110);$('qq').textContent=Q;$('qq').style.fontSize=Math.max(6.4,Math.min(10.5,12-Q.length*.07)).toFixed(2)+'cqw';
const HR=D.hour&&D.hour.time?D.hour:null;
if(HR){$('tm').textContent=txt(HR.time,10);$('tl').textContent=txt(HR.label,80);if(HR.lead)$('hl5').textContent=txt(HR.lead,70);if(String(HR.label||'').length>20)$('tl').style.fontSize='6.6cqw';const m=/(\d{1,2})(?::\d\d)?\s*([ap])/i.exec(HR.time),h=m?(+m[1]%12)+(m[2].toLowerCase()==='p'?12:0):22,night=h>=19||h<5,s5=$('s5');s5.style.setProperty('--b',night?C.night:C.but);s5.style.setProperty('--c',night?C.oat:C.ink);$('cel').innerHTML=night?`<defs><mask id="mk"><rect width="100" height="100" fill="#fff"/><circle cx="68" cy="36" r="34" fill="#000"/></mask></defs><circle cx="50" cy="50" r="42" mask="url(#mk)" style="fill:${C.oat}"/><circle cx="86" cy="70" r="2" style="fill:${C.oat}"/><circle cx="74" cy="88" r="1.5" style="fill:${C.oat}"/>`:`<circle cx="50" cy="50" r="40" style="fill:${C.clay}"/>`}
$('g6').innerHTML=`<g class="pz" style="transform-origin:50px 50px">${G[key].map(([d,k,w])=>w?`<path d="${d}" style="fill:none;stroke:${col[k]};stroke-width:${w};stroke-linecap:round;stroke-linejoin:round"/>`:`<path d="${d}" style="fill:${col[k]}"/>`).join('')}</g>`;
$('nm').textContent=NM;$('nm').style.fontSize=Math.min(21,150/Math.max(...NM.split(' ').map(w=>w.length))).toFixed(2)+'cqw';
$('why').textContent=txt(D.why,140)||DW;
const SP=txt(D.superpower,70),MV=txt(D.move,80);
$('sp').textContent=SP;$('mv').textContent=MV;
/* extra slides */
const LK={
 planet:{b:C.slate,c:C.oat,a:C.cor,l:4,s:`<svg viewBox="0 0 100 100"><circle cx="54" cy="48" r="24" fill="${C.but}"/><ellipse cx="54" cy="48" rx="44" ry="10" transform="rotate(-18 54 48)" fill="none" stroke="${C.cor}" stroke-width="4"/><circle cx="14" cy="16" r="2" fill="${C.oat}"/><circle cx="88" cy="86" r="2.4" fill="${C.oat}"/><circle cx="22" cy="78" r="1.6" fill="${C.oat}"/></svg>`},
 target:{b:C.cor,c:C.ink,a:C.iv,l:3,s:`<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="46" fill="${C.iv}"/><circle cx="50" cy="50" r="34" fill="${C.ink}"/><circle cx="50" cy="50" r="22" fill="${C.iv}"/><circle cx="50" cy="50" r="10" fill="${C.clay}"/></svg>`},
 scribble:{b:C.sage,c:C.ink,a:C.plum,l:2,s:`<svg viewBox="0 0 100 60"><path d="M4 24C18 2 26 46 40 20S62 2 74 28 92 50 97 12" fill="none" stroke="${C.cor}" stroke-width="5" stroke-linecap="round"/><path d="M8 52C24 36 34 62 52 44S78 34 94 56" fill="none" stroke="${C.plum}" stroke-width="4" stroke-linecap="round"/><circle cx="84" cy="8" r="5" fill="${C.but}"/></svg>`},
 rocket:{b:C.iv,c:C.ink,a:C.clay,l:3,s:`<svg viewBox="0 0 100 100"><g transform="rotate(35 50 50)"><path d="M42 72Q50 99 58 72z" fill="${C.but}"/><path d="M34 56 20 80l14-6zM66 56l14 24-14-6z" fill="${C.ink}"/><path d="M50 4C66 18 70 44 66 72H34C30 44 34 18 50 4z" fill="${C.clay}"/><circle cx="50" cy="36" r="9" fill="${C.iv}" stroke="${C.ink}" stroke-width="3"/></g></svg>`},
 pen:{b:C.but,c:C.ink,a:C.clay,l:4,s:`<svg viewBox="0 0 100 100"><g transform="rotate(-38 50 50)"><rect x="41" y="2" width="18" height="46" rx="7" fill="${C.clay}"/><rect x="40" y="46" width="20" height="7" fill="${C.iv}"/><path d="M43 53h14v30l-7 14-7-14z" fill="${C.ink}"/></g></svg>`},
 books:{b:C.plum,c:C.oat,a:C.but,l:4,s:`<svg viewBox="0 0 100 100"><rect x="12" y="70" width="74" height="16" rx="2" fill="${C.clay}"/><rect x="20" y="54" width="64" height="16" rx="2" fill="${C.but}"/><rect x="8" y="38" width="70" height="16" rx="2" fill="${C.sky}"/><rect x="70" y="73" width="12" height="10" fill="${C.oat}"/><rect x="74" y="57" width="6" height="10" fill="${C.oat}"/><rect x="66" y="41" width="8" height="10" fill="${C.oat}"/></svg>`},
 beam:{b:C.ink,c:C.iv,a:C.but,l:3,f:1,s:`<svg viewBox="0 0 100 100" preserveAspectRatio="none"><polygon points="100,0 0,58 0,100 22,100" fill="${C.but}"/></svg>`}
};
const LO=['planet','target','rocket','books','pen','scribble'],XL={};
const EX=(Array.isArray(D.extras)?D.extras:[]).filter(e=>e&&e.heading).slice(0,6);
let CR=[];
EX.forEach((e,i)=>{
 const k=e.kind==='line'||e.kind==='credits'?e.kind:'list',L=LK[k==='credits'?'beam':e.look]||LK[LO[i%6]],s=mk('section','sc xs'+(k==='credits'?' cen':''));
 s.id='x'+i;s.style.setProperty('--b',L.b);s.style.setProperty('--c',L.c);s.style.setProperty('--ac',L.a);XL[s.id]=L.l;
 const g=mk('div','sh pz xg'+(L.f?' full':''));g.innerHTML=L.s;s.append(g,mk('h2','f h in',txt(e.heading,70)));
 if(k==='list'){const u=mk('ul','ls ar');arr(e.items,3).forEach((v,j)=>{const li=mk('li','f sl',v);li.style.setProperty('--d',(.3+j*.22).toFixed(2));u.append(li)});s.append(u)}
 else if(k==='line'){const b=mk('p','f in xb',txt(e.big,70)),l=mk('p','in xl',txt(e.small,150));b.style.setProperty('--d','.3');l.style.setProperty('--d','.55');s.append(b);if(l.textContent)s.append(l)}
 else{const c=mk('div','cr'),it=(Array.isArray(e.items)?e.items:[]).filter(x=>x&&x.who).slice(0,6).map(x=>({r:txt(x.role,24),w:txt(x.who,32)}));if(!CR.length)CR=it;it.forEach((x,j)=>{const d=mk('div','in');d.style.setProperty('--d',(.3+j*.15).toFixed(2));d.append(mk('p','',x.r),mk('h3','f',x.w));c.append(d)});s.append(c)}
 st.insertBefore(s,$('ov'))});

/* film grain */
{const g=mk('canvas');g.width=g.height=140;const c=g.getContext('2d'),im=c.createImageData(140,140);for(let i=0;i<im.data.length;i+=4){im.data[i]=im.data[i+1]=im.data[i+2]=Math.random()*255;im.data[i+3]=255}c.putImageData(im,0,0);$('gr').style.backgroundImage=`url(${g.toDataURL()})`}

/* soundtrack: made in the browser, nothing downloaded */
const A=(()=>{
 let ac=null,out,fx,nb,on=false,lvl=0,step=0,nx=0,t0=0,imp=0,live=[];
 const spb=60/112,six=spb/4,hz=m=>440*2**((m-69)/12);
 const CH=[[53,57,60,64],[57,60,64,67],[50,53,57,60,64],[46,50,53,57]],RT=[41,45,38,34];
 const env=(g,t,a,p,d)=>{g.gain.setValueAtTime(1e-4,t);g.gain.exponentialRampToValueAtTime(p,t+a);g.gain.exponentialRampToValueAtTime(1e-4,t+d)};
 function tone(type,f,t,d,p,a,dest){const o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.setValueAtTime(f,t);env(g,t,a,p,d);o.connect(g);g.connect(dest||out);o.start(t);o.stop(t+d+.05);return o}
 function hiss(t,d,p,type,fq,q,keep){const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();s.buffer=nb;s.loop=true;f.type=type;f.frequency.setValueAtTime(fq,t);f.Q.value=q||1;env(g,t,.004,p,d);s.connect(f);f.connect(g);g.connect(out);s.start(t,Math.random());s.stop(t+d+.05);if(keep)live.push(s);return f}
 function riser(t,d){const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();s.buffer=nb;s.loop=true;f.type='highpass';f.frequency.setValueAtTime(300,t);f.frequency.exponentialRampToValueAtTime(6000,t+d);g.gain.setValueAtTime(1e-4,t);g.gain.exponentialRampToValueAtTime(.2,t+d);g.gain.exponentialRampToValueAtTime(1e-4,t+d+.08);s.connect(f);f.connect(g);g.connect(out);s.start(t);s.stop(t+d+.1);live.push(s)}
 const kick=t=>{const o=tone('sine',150,t,.42,.9,.003);o.frequency.exponentialRampToValueAtTime(42,t+.13)};
 const hat=(t,v)=>hiss(t,.05,v,'highpass',7500);
 const clap=t=>{for(let i=0;i<3;i++)hiss(t+i*.012,.15,.26,'bandpass',1400,.9)};
 const bass=(t,m)=>{const f=ac.createBiquadFilter();f.type='lowpass';f.frequency.value=480;f.connect(out);tone('triangle',hz(m),t,six*2.6,.5,.006,f)};
 const pluck=(t,m,v)=>tone('triangle',hz(m),t,.35,v,.003,fx);
 const bell=(t,m,v)=>{tone('sine',hz(m),t,1.9,v,.004,fx);tone('sine',hz(m)*2.76,t,.7,v*.3,.002,fx)};
 function pad(t,ns,d){const f=ac.createBiquadFilter();f.type='lowpass';f.frequency.value=1000;f.Q.value=.5;f.connect(out);for(const m of ns)for(const c of[-8,8]){const o=ac.createOscillator(),g=ac.createGain();o.type='sawtooth';o.frequency.value=hz(m);o.detune.value=c;g.gain.setValueAtTime(1e-4,t);g.gain.exponentialRampToValueAtTime(.028,t+.45);g.gain.setValueAtTime(.028,t+d-.25);g.gain.exponentialRampToValueAtTime(1e-4,t+d+.45);o.connect(g);g.connect(f);o.start(t);o.stop(t+d+.5)}}
 function whoosh(t){const f=hiss(t,.5,.16,'bandpass',400,1.4);f.frequency.exponentialRampToValueAtTime(4000,t+.45)}
 function roll(t,d){for(let x=0;x<d;){const k=x/d;hiss(t+x,.07,.05+.2*k,'bandpass',1900,.8,1);x+=.22*(1-k)**1.5+.028}}
 function impact(t){hiss(t,1.8,.3,'highpass',3500);bass(t,RT[0]);CH[0].forEach(m=>pluck(t,m+12,.09));bell(t,CH[0][3]+12,.12)}
 function play(s,t){const p=s%16,c=(s>>4)%4,ch=CH[c];
  if(lvl===5){if(imp&&t>=imp-.001){lvl=3;imp=0;impact(t)}else return}
  if(p===0)pad(t,ch,spb*4);
  if(lvl===0&&p===0)bell(t,ch[ch.length-1]+12,.07);
  if(lvl>=1&&lvl<=3){if(p%4===0)kick(t);const b={0:0,3:12,8:0,11:7,14:12}[p];if(b!==undefined)bass(t,RT[c]+b)}
  if(lvl===2||lvl===3){if(p%4===2)hat(t,.15);if(p===4||p===12)clap(t)}
  if(lvl===3&&p%2)hat(t,.045);
  if((lvl===3||lvl===4)&&p%2===0){const q=[0,1,2,3,2,1,2,3][(p>>1)%8];pluck(t,ch[q%ch.length]+12,lvl===4?.11:.075)}}
 function tick(){if(!ac)return;while(nx<ac.currentTime+.12){play(step,nx);nx+=six;step++}}
 function start(){
  if(ac){if(ac.state!=='running')ac.resume();on=true;out.gain.setTargetAtTime(.5,ac.currentTime,.05);return}
  try{if(navigator.audioSession)navigator.audioSession.type='playback'}catch(e){}
  try{ac=new(window.AudioContext||window.webkitAudioContext)()}catch(e){ac=null;return}
  if(ac.resume)ac.resume();
  const u=ac.createBufferSource();u.buffer=ac.createBuffer(1,1,22050);u.connect(ac.destination);u.start(0);
  const cp=ac.createDynamicsCompressor();cp.connect(ac.destination);out=ac.createGain();out.gain.value=.5;out.connect(cp);
  fx=ac.createGain();fx.connect(out);const dl=ac.createDelay(1),fb=ac.createGain(),wet=ac.createGain();dl.delayTime.value=spb*.75;fb.gain.value=.3;wet.gain.value=.28;fx.connect(dl);dl.connect(fb);fb.connect(dl);dl.connect(wet);wet.connect(out);
  nb=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate);const d=nb.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
  t0=nx=ac.currentTime+.1;step=0;on=true;setInterval(tick,25)}
 function toggle(){if(!ac||!on){start();return}on=false;out.gain.setTargetAtTime(0,ac.currentTime,.05)}
 function scene(id,l){if(!ac)return;const t=ac.currentTime+.01;live.forEach(n=>{try{n.stop()}catch(e){}});live=[];imp=0;whoosh(t);lvl=l??{s1:1,sHK:2,s4:4,s5:2,s6:5,sSM:3,s9:3}[id]??3}
 function reveal(){if(!ac)return 2.6;const now=ac.currentTime,b=t0+Math.ceil((now+2.45-t0)/spb)*spb;imp=b;lvl=5;roll(now+.05,b-now-.12);riser(now+.05,b-now-.1);return b-now}
 function pulse(ms){let ph,amp=.7;if(ac&&on){ph=((ac.currentTime-t0)/spb)%1;amp=lvl>=1&&lvl<=3?1:.35}else ph=(ms/1000/spb)%1;return amp*Math.exp(-Math.max(0,ph)*5)}
 function vis(h){if(!ac)return;if(h)ac.suspend();else if(on)ac.resume()}
 return{start,toggle,scene,reveal,pulse,vis,on:()=>!!ac&&on};
})();

/* poster */
const pc=$('pc'),px=pc.getContext('2d');
const SERIF='Fraunces, Georgia, serif',SANS='"Instrument Sans", system-ui, sans-serif';
const FNT=Promise.all(['900 100px Fraunces','600 60px Fraunces','700 40px "Instrument Sans"','500 36px "Instrument Sans"'].map(f=>document.fonts.load(f))).catch(()=>{});
function wrap(t,mw){const L=[];let l='';for(const w of String(t).split(/\s+/).filter(Boolean)){const k=l?l+' '+w:w;if(l&&px.measureText(k).width>mw){L.push(l);l=w}else l=k}if(l)L.push(l);return L}
async function poster(){
 await FNT;const x=px,W=1080,H=1920;
 x.fillStyle=SB;x.fillRect(0,0,W,H);
 x.save();x.translate(440,120);x.scale(6.4,6.4);for(const [d,k,w] of G[key]){const p=new Path2D(d);if(w){x.lineWidth=w;x.lineCap='round';x.lineJoin='round';x.strokeStyle=col[k];x.stroke(p)}else{x.fillStyle=col[k];x.fill(p)}}x.restore();
 x.globalAlpha=.22;x.fillStyle=SF;for(let y=18;y<H;y+=60){x.fillRect(14,y,24,32);x.fillRect(W-38,y,24,32)}x.globalAlpha=1;
 x.fillStyle=SF;x.textBaseline='alphabetic';x.textAlign='left';
 x.font=`600 60px ${SERIF}`;x.fillText((name||'You')+' in',84,150);
 if(D.sample){x.font=`700 26px ${SANS}`;x.textAlign='right';x.fillText('Sample card',996,90);x.textAlign='left'}
 const T=txt(D.title,60)||'My 2026 with Claude';let s=160,L;
 for(;s>70;s-=6){x.font=`900 ${s}px ${SERIF}`;L=wrap(T,912);if(L.length<=3&&L.every(l=>x.measureText(l).width<=912))break}
 x.font=`700 40px ${SANS}`;const g=wrap(txt(D.genre,90),912).slice(0,2);
 x.font=`500 36px ${SANS}`;
 const rows=[['Working style','The '+NM],['Featuring',TH.slice(0,3).map(t=>txt(t.t,40)).join(' · ')],...(CR.length?[['Crew',CR.slice(0,3).map(c=>c.w).join(' · ')]]:[['Handed to Claude',HD.slice(0,2).join(' · ')]]),['Kept',KP.slice(0,2).join(' · ')]].filter(r=>r[1]).map(([k,v])=>[k,wrap(v,912).slice(0,2)]);
 const ops=[];let y=s*.82;
 L.forEach((l,i)=>{ops.push([`900 ${s}px ${SERIF}`,1,l,y]);if(i<L.length-1)y+=s*.93});
 if(g.length){y+=74;g.forEach((l,i)=>{ops.push([`700 40px ${SANS}`,.85,l,y]);if(i<g.length-1)y+=50})}
 y+=50;ops.push(['rule',1,'',y]);y+=72;
 for(const [k,vl] of rows){ops.push([`700 28px ${SANS}`,.7,k,y,y+44*vl.length]);vl.forEach(l=>{y+=44;ops.push([`500 36px ${SANS}`,1,l,y])});y+=60}
 y-=60;const off=Math.max(780,1770-y);
 for(const [f,a,l,yy,e] of ops){if((e||yy)+off>1785)break;x.globalAlpha=a;if(f==='rule')x.fillRect(84,yy+off,912,3);else{x.font=f;x.fillText(l,84,yy+off)}}
 x.globalAlpha=1;
 x.globalAlpha=.3;x.fillRect(84,1800,912,2);x.globalAlpha=1;
 x.font=`700 28px ${SANS}`;x.fillText('My 2026 with Claude',84,1858);x.textAlign='right';x.font=`500 28px ${SANS}`;x.fillText(CREDIT,996,1858);x.textAlign='left';
}
poster();

/* playback */
const X=i=>EX[i]?['x'+i]:[];
const order=['s0','s1',...(HD.length||KP.length?['sHK']:[]),...X(0),...(HR?['s5']:[]),...X(1),...(Q?['s4']:[]),...X(2),...X(3),'s6',...X(4),...X(5),...(SP||MV?['sSM']:[]),'s9'];
const secs=order.map($),DUR={s1:7,sHK:8,s4:7,s5:6.5,s6:9.5,sSM:7.5};
const bars=order.slice(1).map(()=>{const b=mk('b'),i=mk('i');b.append(i);$('bars').append(b);return i});
let cur=0,t=0,hold=false,live=false,last=performance.now(),downAt=0,rv=2.6;
function go(i){
 i=Math.max(live?1:0,Math.min(order.length-1,i));secs[cur].classList.remove('on');secs[cur].style.removeProperty('--p');
 cur=i;const s=secs[cur],id=order[cur];A.scene(id,XL[id]);
 if(id==='s6'){rv=A.reveal();s.style.setProperty('--rv',rv.toFixed(2)+'s')}
 void s.offsetWidth;s.classList.add('on');t=0;
 st.style.setProperty('--rc',id==='sSM'?SF:id==='sHK'?C.ink:getComputedStyle(s).color);$('top').style.visibility=cur?'visible':'hidden';
 if(id==='s9')poster()}
function start(snd){if(live)return;live=true;if(snd)A.start();mi();go(1)}
function mi(){const on=A.on();$('wv').style.display=on?'':'none';$('xx').style.display=on?'none':''}
function loop(now){
 const dt=Math.min(.1,(now-last)/1000);last=now;const id=order[cur],d=DUR[id]||(id[0]==='x'?7:0);
 if(live&&d&&!hold&&$('ov').hidden){t+=dt;if(t>=d&&cur<order.length-1)go(cur+1)}
 bars.forEach((b,k)=>{b.style.width=(k<cur-1?100:k===cur-1?(d?Math.min(100,t/d*100):100):0)+'%'});
 secs[cur].style.setProperty('--p',A.pulse(now).toFixed(3));
 if(order[cur]==='s6')st.style.setProperty('--rc',t>rv?SF:C.iv);
 requestAnimationFrame(loop)}
requestAnimationFrame(loop);
st.addEventListener('pointerdown',e=>{if(e.target.closest('button,#ov'))return;downAt=performance.now();hold=true});
st.addEventListener('pointerup',e=>{hold=false;if(!downAt||e.target.closest('button,#ov'))return;const long=performance.now()-downAt>350;downAt=0;if(long)return;if(!live)return start(true);const r=st.getBoundingClientRect();if(e.clientX-r.left<r.width/3)go(cur-1);else if(order[cur]!=='s9')go(cur+1)});
st.addEventListener('pointercancel',()=>{hold=false;downAt=0});
$('go').addEventListener('click',()=>start(true));
$('go0').addEventListener('click',()=>start(false));
$('mu').addEventListener('click',()=>{A.toggle();mi();if(A.on())A.scene(order[cur],XL[order[cur]])});
$('ag').addEventListener('click',()=>go(1));
let blob=null;
$('sv').addEventListener('click',async()=>{await poster();pc.toBlob(b=>{if(!b)return;blob=b;$('oi').src=URL.createObjectURL(b);$('om').textContent='Press and hold the picture to save it, or take a screenshot.';$('ov').hidden=false},'image/png')});
$('cp').addEventListener('click',async()=>{try{await navigator.clipboard.write([new ClipboardItem({'image/png':blob})]);$('om').textContent='Copied. Paste it into your post.'}catch(e){$('om').textContent='Copying is blocked here. Press and hold the picture to save it, or take a screenshot.'}});
$('oc').addEventListener('click',()=>{$('ov').hidden=true});
addEventListener('keydown',e=>{if(e.target.closest&&e.target.closest('button')&&(e.key===' '||e.key==='Enter'))return;if(e.key==='ArrowRight'||e.key===' '){e.preventDefault();if(!live)start(true);else if(order[cur]!=='s9')go(cur+1)}else if(e.key==='ArrowLeft'){if(live)go(cur-1)}else if(e.key==='m'||e.key==='M')$('mu').click()});
document.addEventListener('visibilitychange',()=>A.vis(document.hidden));
}
</script>
</body>
</html>

```
