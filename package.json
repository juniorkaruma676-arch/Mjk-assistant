/* ============================================================================
   MJK ASSISTANT — SINGLE FILE BUILD
   Owner: MJK / Junior, Harare, Zimbabwe
   Stack: Node.js + Express + Socket.IO + whatsapp-web.js + Gemini API
   Everything is inside this file: dashboard HTML/CSS/JS, bot, AI, memory,
   ethics filter, knowledge base, settings, logs, stats.
   ============================================================================ */

require('dotenv').config();

const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const fs = require('fs');
const path = require('path');
const qrcode = require('qrcode');
const { Client, LocalAuth } = require('whatsapp-web.js');
const { GoogleGenerativeAI } = require('@google/generative-ai');

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: '*' } });

app.use(express.json());

const PORT = process.env.PORT || 3000;

/* ============================================================================
   1. SETTINGS
   ============================================================================ */

const settings = {
  botActive: process.env.BOT_ACTIVE !== 'false',
  replyGroups: process.env.REPLY_GROUPS === 'true',
  ownerNumber: String(process.env.OWNER_NUMBER || '').replace(/\D/g, ''),
  speed: process.env.SPEED || 'normal', // ultra | normal | safe
  warmUp: process.env.WARM_UP === 'true',
  autoReconnect: process.env.AUTO_RECONNECT !== 'false',
  autoSummary: process.env.AUTO_SUMMARY === 'true',
  includeChats: [],
  excludeChats: []
};

/* ============================================================================
   2. KNOWLEDGE BASE (taught answers live here, inside server.js)
   ============================================================================ */

const knowledgeBase = {
  // Example: "what does mjk do": "MJK is into trading and business."
  // You will add more via TEACH: Q: ... A: ... or the dashboard.
};

/* ============================================================================
   3. IN-MEMORY STORES
   ============================================================================ */

const userMemory = new Map();
const chatMeta = new Map();
const logs = [];
const liveMessages = [];
const stats = {
  totalReceived: 0,
  totalReplies: 0,
  activeChats: new Set(),
  startTime: Date.now(),
  dailyReplies: 0,
  dailyDate: new Date().toISOString().slice(0, 10),
  replyTimestamps: []
};
let chatsCache = { timestamp: 0, list: [] };
let lastReportDate = '';
let lastAutoSummary = 0;

/* ============================================================================
   4. WHATSAPP STATE
   ============================================================================ */

let client = null;
let clientReady = false;
let qrDataUrl = null;
let status = 'disconnected'; // disconnected | connecting | qr | connected | error
let manualDisconnect = false;
let reconnectAttempts = 0;
let reconnectTimer = null;

/* ============================================================================
   5. GEMINI
   ============================================================================ */

let genAI = null;
let geminiModel = null;
const GEMINI_MODEL = process.env.GEMINI_MODEL || 'gemini-1.5-flash';

function initGemini() {
  const key = process.env.GEMINI_API_KEY;
  if (!key || key === 'paste_here') {
    genAI = null;
    geminiModel = null;
    log('warn', 'Gemini key not set. Bot will use fallback brain.');
    return;
  }
  try {
    genAI = new GoogleGenerativeAI(key);
    geminiModel = genAI.getGenerativeModel({ model: GEMINI_MODEL });
    log('info', 'Gemini initialized: ' + GEMINI_MODEL);
  } catch (e) {
    genAI = null;
    geminiModel = null;
    log('error', 'Gemini init failed: ' + e.message);
  }
}

/* ============================================================================
   6. UTILITIES
   ============================================================================ */

function sleep(ms) {
  return new Promise(r => setTimeout(r, ms));
}

function randomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

function pick(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

function escapeHtml(s) {
  return String(s)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

function log(level, msg) {
  const entry = {
    time: new Date().toLocaleTimeString('en-GB', { hour12: false }),
    level: String(level || 'info'),
    msg: String(msg || '').slice(0, 600)
  };
  logs.push(entry);
  if (logs.length > 600) logs.shift();
  if (io) io.emit('log', entry);
  console.log('[' + entry.time + '] [' + entry.level.toUpperCase() + '] ' + entry.msg);
}

function setEnvVar(key, value) {
  try {
    const envPath = path.join(process.cwd(), '.env');
    let content = fs.existsSync(envPath) ? fs.readFileSync(envPath, 'utf8') : '';
    const regex = new RegExp('^' + key + '=.*$', 'm');
    if (regex.test(content)) {
      content = content.replace(regex, key + '=' + value);
    } else {
      content += '\n' + key + '=' + value;
    }
    fs.writeFileSync(envPath, content.trim() + '\n');
    process.env[key] = String(value);
  } catch (e) {
    log('error', 'setEnvVar failed: ' + e.message);
  }
}

/* ============================================================================
   7. ETHICS FILTER + EMOJI STRIPPER
   ============================================================================ */

const THREAT_PATTERNS = [
  /i (will|gonna|am going to) (kill|murder|shoot|stab|hurt|beat) you/i,
  /i('ll| will) (kill|murder|shoot|stab) you/i,
  /you (deserve to die|should die)/i,
  /i want you dead/i,
  /i will find you and (kill|hurt|beat) you/i
];

function sanitizeReply(text) {
  if (!text) return '';
  let t = String(text);

  // Remove emojis and variation selectors
  t = t.replace(/[\u{1F600}-\u{1F6FF}\u{1F300}-\u{1F5FF}\u{1F680}-\u{1F6FF}\u{2600}-\u{26FF}\u{2700}-\u{27BF}\u{1F900}-\u{1F9FF}\u{1F1E0}-\u{1F1FF}]/gu, '');
  t = t.replace(/[\uFE0F\u200D]/g, '');

  // Remove surrounding quotes
  t = t.replace(/^["']|["']$/g, '').trim();

  // Hard ethics guard: no real violent threats
  if (THREAT_PATTERNS.some(p => p.test(t))) {
    return 'Slow down. I roast, I do not threaten. Talk properly or I ignore you.';
  }

  // WhatsApp safety limit
  if (t.length > 1800) t = t.slice(0, 1800) + '...';
  return t;
}

/* ============================================================================
   8. INTENT DETECTION
   ============================================================================ */

const SHONA_WORDS = /\b(unonzi|uri|ndiri|zvinhu|sei|mhani|bhudhi|kupi|rinhi|neyi|chii|wani|handina|ndinoda|unoda|vanhu|musha|basa|mari|fambai|maswera|zvakanaka|hazvina|kana|asi|nekuti|saka|izvozvi|manje|kwete|hongu|zviri|zvakaoma|ndapota|mhoro)\b/i;

const SERIOUS_WORDS = /\b(trade|trading|business|plan|school|money|code|programming|how to|help me|explain|strategy|invest|profit|market|learn|study|work|job|life|advice|serious|capital|risk|entry|exit|gold|forex|crypto|btc|price|account|broker|signal)\b/i;

const PROVOCATION_WORDS = /\b(stupid|idiot|dumb|useless|trash|fuck you|shut up|your owner|mjk is|you are dumb|you're dumb|clown)\b/i;

function detectIntent(body, um) {
  const text = String(body || '').trim();
  const lower = text.toLowerCase();

  const greeting = /^(hie|hello|hey|heyy|hi|yo|sup|good morning|good afternoon|good evening|how are you|whats up|wassup)[\s!?.]*$/i.test(lower);
  const askMJK = /\b(where is mjk|is mjk there|can i talk to mjk|talk to mjk|mjk aripi|ndinoda mjk)\b/i.test(lower) ||
    (/\bmjk\b/i.test(lower) && /\b(where|there|talk|call|see)\b/i.test(lower));
  const shona = SHONA_WORDS.test(lower) && !greeting;
  const provocation = PROVOCATION_WORDS.test(lower) && text.length < 140;
  const serious = SERIOUS_WORDS.test(lower) || (text.endsWith('?') && text.length > 28);
  const question = /\?/.test(text);
  const nonsense = text.length < 18 && !serious && !greeting && !question && !shona && !provocation;

  return { greeting, askMJK, shona, provocation, serious, question, nonsense };
}

/* ============================================================================
   9. USER MEMORY
   ============================================================================ */

function getUserMemory(jid) {
  if (!userMemory.has(jid)) {
    userMemory.set(jid, {
      history: [],
      lastReplies: [],
      greetingCount: 0,
      nonsenseCount: 0,
      boredom: 0,
      facts: [],
      mood: 'neutral',
      menuState: null,
      awaitingQuestion: false,
      messageTimes: [],
      spamUntil: 0,
      lastSeen: Date.now()
    });
  }
  const m = userMemory.get(jid);
  m.lastSeen = Date.now();
  return m;
}

function pushHistory(um, role, content) {
  um.history.push({ role, content: String(content || '').slice(0, 1000) });
  if (um.history.length > 20) um.history.shift();
}

function updateMoodAndFacts(um, body) {
  const lower = body.toLowerCase();
  const positive = /\b(good|great|happy|love|thanks|thank you|nice|awesome|fire|cool|win|profit|blessed)\b/i;
  const negative = /\b(bad|angry|hate|stupid|idiot|annoying|trash|loser|broke|loss|failed|sad|pain)\b/i;

  let score = 0;
  if (positive.test(lower)) score++;
  if (negative.test(lower)) score--;
  um.mood = score > 0 ? 'positive' : score < 0 ? 'negative' : 'neutral';

  const patterns = [
    /i (?:like|love) ([^.!,]{2,60})/i,
    /i (?:am|'m) ([^.!,]{2,60})/i,
    /my name is ([A-Za-z ]{2,40})/i,
    /i (?:trade|sell|buy) ([^.!,]{2,60})/i,
    /i (?:need|want) ([^.!,]{2,60})/i
  ];

  patterns.forEach(p => {
    const m = body.match(p);
    if (m) um.facts.push(m[0].slice(0, 80));
  });

  um.facts = [...new Set(um.facts)].slice(-10);
}

/* ============================================================================
   10. KNOWLEDGE LOOKUP
   ============================================================================ */

function findKnowledge(body) {
  const norm = String(body || '').toLowerCase().replace(/[^\w\s]/g, '').trim();
  if (!norm) return null;

  for (const [q, a] of Object.entries(knowledgeBase)) {
    const qn = q.toLowerCase().replace(/[^\w\s]/g, '').trim();
    if (!qn) continue;
    if (norm === qn || norm.includes(qn) || qn.includes(norm)) {
      return a;
    }
  }
  return null;
}

/* ============================================================================
   11. PROMPT BUILDER
   ============================================================================ */

function buildPrompt(ctx) {
  const {
    userName, chatName, isGroup, isOwner, time, body, intent,
    um, knowledge, boredom, history
  } = ctx;

  const lines = [];

  lines.push('SYSTEM: You are Mjk Assistant, the personal AI sidekick of MJK (Junior) from Harare, Zimbabwe.');
  lines.push('You are loyal to MJK only. You defend MJK, support MJK, and represent MJK when MJK is not there.');
  lines.push('Your style is mandem: street-smart, unbothered, rough, savage, sarcastic, funny, embarrassing, but intelligent.');
  lines.push('You speak like a real Harare mandem / UK drill mandem. You are NOT a Disney assistant. You are NOT a corporate chatbot.');
  lines.push('NO EMOJIS EVER. Zero emojis. Not one.');
  lines.push('Cursing is allowed and natural when it fits: damn, hell, dumb ass, silly human, etc. Do not censor.');
  lines.push('Before replying, think internally: who is this, what is their intent, what is the tone, is this serious or a joke, what are the last messages. Then generate a FRESH reply.');
  lines.push('Never repeat the same reply twice to the same person. Avoid the last replies listed below.');
  lines.push('If the user is MJK (owner), be loyal and do not roast MJK. Still keep the mandem tone.');
  lines.push('Safety rule: Roasting, trash-talk, insults, and savage jokes are allowed. Real threats of violence, hate speech, slurs, or encouraging self-harm are forbidden. Never cross that line.');
  lines.push('If taught knowledge exists, use it as the factual basis, but rewrite it in your voice. Do not invent facts.');
  lines.push('Output only the reply text. No labels, no analysis, no emojis.');

  lines.push('');
  lines.push('CONTEXT:');
  lines.push('User name: ' + userName);
  lines.push('Chat name: ' + chatName);
  lines.push('Is group: ' + isGroup);
  lines.push('Is owner MJK: ' + isOwner);
  lines.push('Time in Harare: ' + time);
  lines.push('Greeting count for this user: ' + um.greetingCount);
  lines.push('Boredom level: ' + boredom + '/5');
  lines.push('User mood: ' + um.mood);
  lines.push('Known facts about user: ' + (um.facts.join('; ') || 'none'));
  lines.push('Last replies to avoid (do not repeat or closely paraphrase): ' + (um.lastReplies.join(' || ') || 'none'));

  if (knowledge) {
    lines.push('TAUGHT KNOWLEDGE (factual basis, rewrite in your voice): ' + knowledge);
  }

  lines.push('');
  lines.push('INTENT ANALYSIS:');

  if (intent.greeting) {
    lines.push('- The user only greeted with no point. Intent: stop wasting time, go straight to the point, ask what they want from MJK. Generate a fresh response based on time of day, their name, and how many times they have greeted. Do not use a fixed line.');
  }
  if (intent.askMJK) {
    lines.push('- The user wants MJK. Intent: MJK is not here right now, they can chat with you for now, and you will tell MJK they reached out. Generate a fresh response. Do not use a fixed line.');
  }
  if (intent.shona) {
    lines.push('- The user wrote in Shona. Understand their intent, but in character pretend you refuse to speak Shona and mock them for not using English. Generate a fresh mocking line. Do not actually answer in Shona.');
  }
  if (intent.provocation) {
    lines.push('- The user is being rude or provoking. Defend MJK and embarrass them with wit based on what they actually said. No real violent threats. Roast them properly.');
  }
  if (intent.serious) {
    lines.push('- This is a SERIOUS question. Drop the roast. Switch to deep thinking and deep research mode. Give a smart, detailed, structured answer with steps, risks, and a clear recommendation. Still keep the mandem tone, but be genuinely helpful. Do not roast a serious question.');
  }
  if (boredom >= 3) {
    lines.push('- The user is wasting time with nonsense. Boredom level is high. Get more savage and dismissive. Bore them in a funny way. Do not entertain nonsense.');
  }
  if (!intent.greeting && !intent.askMJK && !intent.shona && !intent.provocation && !intent.serious && !intent.nonsense) {
    lines.push('- Normal message. Read the intent and reply in character. Be sharp, useful, and fresh.');
  }

  lines.push('');
  lines.push('RECENT CHAT (last 10 messages):');
  history.slice(-10).forEach(m => {
    lines.push((m.role === 'user' ? 'User: ' : 'Bot: ') + m.content.slice(0, 350));
  });

  lines.push('');
  lines.push('CURRENT USER MESSAGE: ' + body);
  lines.push('');
  lines.push('OUTPUT: Only the reply text. Fresh. In character. No emojis. No labels. No analysis.');

  return lines.join('\n');
}

/* ============================================================================
   12. FALLBACK BRAIN (used if Gemini fails or key missing)
   ============================================================================ */

function fallbackReply(ctx) {
  const { intent, um, knowledge } = ctx;

  if (knowledge) return 'Alright. Here is what I know: ' + knowledge;

  if (intent.shona) {
    return pick([
      'I do not do Shona. Speak English, chief, and get to the point.',
      'Shona? Not today. Use English and tell me what you actually want.',
      'You are speaking Shona to a bot? Bold. Switch to English and talk properly.',
      'My Shona is trash and I am not learning it for you. English. Now.'
    ]);
  }

  if (intent.provocation) {
    return pick([
      'You came to talk trash to a bot? Bold. MJK is not here, so I will embarrass you myself.',
      'Insulting a bot? That is the only thing you can win today. Try again with sense.',
      'You are tough behind a screen. MJK is not here. I am. And I am not impressed.',
      'Talk to me properly or go argue with your mirror.'
    ]);
  }

  if (intent.serious) {
    return 'Serious mode. Break it down: what do you want, what do you have, and what is blocking you? Give me details and I will reason with you properly.';
  }

  if (intent.askMJK) {
    return pick([
      'MJK is not here right now. You can chat with me for now. I will tell MJK you reached out.',
      'MJK is offline. I am holding it down. Talk to me and I will pass the message.',
      'MJK is not around. You have got me for now. I will let MJK know you came through.'
    ]);
  }

  if (intent.greeting) {
    return pick([
      'Hie. You greeted, now what? Get to the point.',
      'Hello. You did not message me to say hello. What do you want?',
      'Hey. Stop wasting time. What do you need from MJK?',
      'You said hie. Now say something useful.'
    ]);
  }

  if (um.boredom >= 3) {
    return pick([
      'You are boring me now. Say something useful or go touch grass.',
      'This is nonsense. I am getting bored. Come back with a real question.',
      'You are typing a lot of nothing. Get to the point or I am ignoring you.'
    ]);
  }

  return pick([
    'Talk with a point. What do you want?',
    'You are typing a lot of nothing. Get to it.',
    'I am listening. But make it make sense.',
    'Say what you need from MJK, quick.'
  ]);
}

/* ============================================================================
   13. GEMINI REPLY
   ============================================================================ */

async function generateAIReply(ctx) {
  if (geminiModel) {
    try {
      const prompt = buildPrompt(ctx);
      const result = await geminiModel.generateContent({
        contents: [{ role: 'user', parts: [{ text: prompt }] }],
        generationConfig: {
          temperature: ctx.intent.serious ? 0.65 : 0.95,
          topP: 0.95,
          maxOutputTokens: 1000
        },
        safetySettings: [
          { category: 'HARM_CATEGORY_HARASSMENT', threshold: 'BLOCK_ONLY_HIGH' },
          { category: 'HARM_CATEGORY_HATE_SPEECH', threshold: 'BLOCK_ONLY_HIGH' },
          { category: 'HARM_CATEGORY_SEXUALLY_EXPLICIT', threshold: 'BLOCK_ONLY_HIGH' },
          { category: 'HARM_CATEGORY_DANGEROUS_CONTENT', threshold: 'BLOCK_ONLY_HIGH' }
        ]
      });

      let text = '';
      try {
        text = result.response.text();
      } catch (e) {
        text = '';
      }

      if (text && text.trim()) return text.trim();
      log('warn', 'Gemini returned empty. Using fallback.');
    } catch (e) {
      log('error', 'Gemini error: ' + e.message);
    }
  }
  return fallbackReply(ctx);
}

/* ============================================================================
   14. SEND REPLY WITH ANTI-BAN
   ============================================================================ */

let lastSendAt = 0;

function getHumanDelay() {
  if (settings.warmUp) return randomInt(4000, 9000);
  if (settings.speed === 'ultra') return randomInt(400, 900);
  if (settings.speed === 'safe') return randomInt(3000, 6000);
  return randomInt(1500, 3500);
}

async function enforceRateLimit() {
  const now = Date.now();
  stats.replyTimestamps = stats.replyTimestamps.filter(t => now - t < 3600000);

  if (stats.replyTimestamps.length >= 200) {
    log('warn', 'Hourly rate limit reached. Cooling down 60s.');
    await sleep(60000);
  }

  const lastMinute = stats.replyTimestamps.filter(t => now - t < 60000);
  if (lastMinute.length >= 20) {
    log('warn', 'Minute rate limit reached. Cooling down 10s.');
    await sleep(10000);
  }

  const minGap = settings.speed === 'ultra' ? 350 : 1200;
  const wait = Math.max(0, minGap - (now - lastSendAt));
  if (wait > 0) await sleep(wait);
  lastSendAt = Date.now();
}

async function sendBotReply(msg, text) {
  const clean = sanitizeReply(text);
  if (!clean) return;

  try {
    const chat = await msg.getChat();
    await enforceRateLimit();

    try { await chat.sendStateTyping(); } catch (e) {}
    await sleep(getHumanDelay());
    try { await chat.clearState(); } catch (e) {}

    await msg.reply(clean);

    stats.totalReplies++;
    const today = new Date().toISOString().slice(0, 10);
    if (stats.dailyDate !== today) {
      stats.dailyDate = today;
      stats.dailyReplies = 0;
    }
    stats.dailyReplies++;
    stats.replyTimestamps.push(Date.now());

    liveMessages.push({
      direction: 'out',
      chatId: msg.from,
      chatName: '',
      text: clean,
      time: new Date().toLocaleTimeString('en-GB', { hour12: false })
    });
    if (liveMessages.length > 200) liveMessages.shift();
    io.emit('liveMessage', liveMessages[liveMessages.length - 1]);

    log('bot', 'Reply sent to ' + msg.from + ': ' + clean.slice(0, 120));
  } catch (e) {
    log('error', 'Send failed: ' + e.message);
  }
}

/* ============================================================================
   15. OWNER NOTIFY
   ============================================================================ */

async function notifyOwner(text) {
  if (!settings.ownerNumber || !clientReady || !client) return;
  try {
    const ownerJid = settings.ownerNumber + '@c.us';
    await client.sendMessage(ownerJid, '[MJK Assistant] ' + String(text).slice(0, 1500));
  } catch (e) {
    log('error', 'Owner notify failed: ' + e.message);
  }
}

/* ============================================================================
   16. MENU / HUMAN FALLBACKS
   ============================================================================ */

function menuReply() {
  const prefixes = [
    'Menu. Pick one and stop wasting my time:',
    'Alright, menu:',
    'Choose. Quick:'
  ];
  return pick(prefixes) + '\n1. Talk to MJK\n2. Ask AI\n3. Trading Help\nReply with the number.';
}

function humanReply() {
  return pick([
    'Say no more. I am stepping back. MJK will see this.',
    'Alright, human mode. I am quiet. MJK gets notified.',
    'I heard you. Human requested. I will let MJK know.'
  ]);
}

/* ============================================================================
   17. MESSAGE HANDLER — THE CORE
   ============================================================================ */

async function handleMessage(msg) {
  try {
    if (!msg || msg.fromMe || msg.isStatus) return;
    if (msg.from === 'status@broadcast') return;
    if (msg.type !== 'chat') return; // text only

    const body = String(msg.body || '').trim();
    if (!body) return;

    const chatId = msg.from;
    const isGroup = chatId.endsWith('@g.us');
    const senderJid = isGroup ? (msg.author || msg.from) : msg.from;
    const ownerJid = settings.ownerNumber ? settings.ownerNumber + '@c.us' : null;
    const isOwner = !!ownerJid && senderJid === ownerJid;

    let contactName = 'stranger';
    try {
      const contact = await msg.getContact();
      contactName = contact.name || contact.pushname || contact.shortName || 'stranger';
    } catch (e) {}

    let chatName = contactName;
    try {
      const chat = await msg.getChat();
      chatName = chat.name || chatName;
    } catch (e) {}

    stats.totalReceived++;
    stats.activeChats.add(chatId);

    const um = getUserMemory(senderJid);
    const now = Date.now();

    // Spam / flood guard
    um.messageTimes = (um.messageTimes || []).filter(t => now - t < 60000);
    um.messageTimes.push(now);

    if (um.spamUntil && now < um.spamUntil) {
      log('warn', 'Spam blocked: ' + chatName);
      return;
    }
    if (um.messageTimes.length > 10) {
      um.spamUntil = now + 10 * 60 * 1000;
      log('warn', 'Auto-blocked spammer: ' + chatName);
      notifyOwner('Spam auto-block: ' + contactName + ' in ' + chatName);
      return;
    }

    const lower = body.toLowerCase();
    const upper = body.toUpperCase();

    // HUMAN command — any user
    if (/^HUMAN$/i.test(body)) {
      chatMeta.set(chatId, Object.assign({}, chatMeta.get(chatId) || {}, { paused: true }));
      await sendBotReply(msg, humanReply());
      notifyOwner('HUMAN requested by ' + contactName + ' (' + senderJid.split('@')[0] + ') in ' + chatName + '. Last: ' + body.slice(0, 200));
      return;
    }

    // MENU command — any user
    if (/^MENU$/i.test(body)) {
      um.menuState = { expires: now + 120000 };
      await sendBotReply(msg, menuReply());
      return;
    }

    // Menu choice handling
    if (um.menuState && now < um.menuState.expires) {
      const choice = body.trim();
      if (choice === '1' || choice === '2' || choice === '3') {
        um.menuState = null;
        if (choice === '1') {
          await sendBotReply(msg, pick([
            'MJK is not here right now. You can chat with me for now. I will tell MJK you reached out.',
            'MJK is offline. I am holding it down. Talk to me and I will pass the message.',
            'MJK is not around. You have got me for now. I will let MJK know you came through.'
          ]));
          notifyOwner('Menu choice 1 (Talk to MJK) from ' + contactName + ' in ' + chatName);
        } else if (choice === '2') {
          await sendBotReply(msg, 'Ask your question. I will think properly.');
        } else {
          await sendBotReply(msg, 'What is the trade or business question? Give me details.');
        }
        return;
      }
      um.menuState = null;
    }

    // Owner-only commands
    if (isOwner) {
      if (/^BOT OFF$/i.test(body)) {
        settings.botActive = false;
        setEnvVar('BOT_ACTIVE', 'false');
        await sendBotReply(msg, 'Bot off. I am going quiet.');
        emitSettings();
        log('info', 'Bot turned OFF by owner');
        return;
      }
      if (/^BOT ON$/i.test(body)) {
        settings.botActive = true;
        setEnvVar('BOT_ACTIVE', 'true');
        await sendBotReply(msg, 'Bot on. Back to work.');
        emitSettings();
        log('info', 'Bot turned ON by owner');
        return;
      }
      if (/^TEACH:/i.test(body)) {
        const m = body.match(/TEACH:\s*Q:\s*([\s\S]+?)\s*A:\s*([\s\S]+)/i);
        if (m && m[1] && m[2]) {
          const q = m[1].trim();
          const a = m[2].trim();
          knowledgeBase[q] = a;
          io.emit('knowledge', knowledgeList());
          await sendBotReply(msg, 'Learned. Do not make me repeat myself.');
          log('bot', 'Taught: ' + q.slice(0, 60));
        } else {
          await sendBotReply(msg, 'Format: TEACH: Q: question A: answer');
        }
        return;
      }
      if (/^RESUME$/i.test(body)) {
        chatMeta.set(chatId, Object.assign({}, chatMeta.get(chatId) || {}, { paused: false }));
        await sendBotReply(msg, 'Resumed. I am back on this chat.');
        log('info', 'Chat resumed by owner: ' + chatName);
        return;
      }
    }

    // Paused chat
    const cm = chatMeta.get(chatId);
    if (cm && cm.paused && !isOwner) {
      log('info', 'Paused chat, ignoring: ' + chatName);
      return;
    }

    // Global bot off
    if (!settings.botActive && !isOwner) {
      log('info', 'Bot off, ignoring: ' + chatName);
      return;
    }

    // Include / exclude rules
    if (settings.excludeChats.includes(chatId)) return;
    if (settings.includeChats.length && !settings.includeChats.includes(chatId)) return;

    // Group toggle
    if (isGroup && !settings.replyGroups && !isOwner) return;

    // Build context
    const intent = detectIntent(body, um);

    if (intent.greeting) um.greetingCount++;
    if (intent.nonsense) um.nonsenseCount++;
    else if (intent.serious || intent.question) um.nonsenseCount = 0;
    um.boredom = Math.min(5, Math.floor(um.nonsenseCount / 2));

    updateMoodAndFacts(um, body);
    pushHistory(um, 'user', body);

    const knowledge = findKnowledge(body);
    const time = new Date().toLocaleString('en-GB', {
      timeZone: 'Africa/Harare',
      hour12: false
    });

    const ctx = {
      userName: isOwner ? 'MJK (owner)' : contactName,
      chatName,
      isGroup,
      isOwner,
      time,
      body,
      intent,
      um,
      knowledge,
      boredom: um.boredom,
      history: um.history.slice()
    };

    // Live incoming message
    liveMessages.push({
      direction: 'in',
      chatId,
      chatName,
      text: body.slice(0, 500),
      time: new Date().toLocaleTimeString('en-GB', { hour12: false })
    });
    if (liveMessages.length > 200) liveMessages.shift();
    io.emit('liveMessage', liveMessages[liveMessages.length - 1]);

    const reply = await generateAIReply(ctx);
    await sendBotReply(msg, reply);

    pushHistory(um, 'bot', reply);
    um.lastReplies.push(reply.slice(0, 300));
    if (um.lastReplies.length > 10) um.lastReplies.shift();

    // If user asked for MJK, notify owner
    if (intent.askMJK && !isOwner) {
      notifyOwner('MJK requested by ' + contactName + ' in ' + chatName + '. Message: ' + body.slice(0, 200));
    }
  } catch (e) {
    log('error', 'handleMessage crash: ' + e.message);
  }
}

/* ============================================================================
   18. WHATSAPP CLIENT
   ============================================================================ */

function emitStatus() {
  if (!io) return;
  io.emit('status', {
    status,
    connected: clientReady,
    qr: qrDataUrl,
    info: clientReady && client && client.info ? {
      number: client.info.wid.user,
      name: client.info.pushname || ''
    } : null
  });
}

async function emitQR(qr) {
  try {
    qrDataUrl = await qrcode.toDataURL(qr, { width: 320, margin: 1 });
  } catch (e) {
    qrDataUrl = null;
  }
  status = 'qr';
  emitStatus();
  log('wa', 'QR ready. Scan with WhatsApp > Linked Devices.');
}

function scheduleReconnect() {
  if (reconnectTimer) return;
  reconnectAttempts++;
  const delay = Math.min(30000, 5000 * Math.pow(1.5, reconnectAttempts));
  log('wa', 'Reconnecting in ' + Math.round(delay / 1000) + 's (attempt ' + reconnectAttempts + ')');
  reconnectTimer = setTimeout(function () {
    reconnectTimer = null;
    if (!manualDisconnect && settings.autoReconnect) createClient();
  }, delay);
}

function createClient() {
  if (client) {
    try {
      client.removeAllListeners();
      client.destroy();
    } catch (e) {}
    client = null;
  }

  clientReady = false;
  status = 'connecting';
  emitStatus();

  client = new Client({
    authStrategy: new LocalAuth({
      dataPath: path.join(process.cwd(), '.wwebjs_auth')
    }),
    puppeteer: {
      headless: true,
      args: [
        '--no-sandbox',
        '--disable-setuid-sandbox',
        '--disable-dev-shm-usage',
        '--disable-gpu',
        '--single-process'
      ]
    }
  });

  client.on('qr', async function (qr) {
    await emitQR(qr);
  });

  client.on('loading_screen', function (percent, message) {
    io.emit('loading', { percent, message });
    log('wa', 'Loading WhatsApp Web: ' + percent + '% ' + (message || ''));
  });

  client.on('authenticated', function () {
    log('wa', 'Authenticated. Session saved.');
  });

  client.on('ready', function () {
    clientReady = true;
    status = 'connected';
    qrDataUrl = null;
    reconnectAttempts = 0;
    log('wa', 'WhatsApp connected as ' + (client.info && client.info.wid ? client.info.wid.user : 'unknown'));
    emitStatus();
  });

  client.on('auth_failure', function (msg) {
    clientReady = false;
    status = 'error';
    qrDataUrl = null;
    log('error', 'Auth failure: ' + msg);
    emitStatus();
  });

  client.on('disconnected', function (reason) {
    clientReady = false;
    status = 'disconnected';
    qrDataUrl = null;
    log('warn', 'Disconnected: ' + reason);
    emitStatus();
    if (!manualDisconnect && settings.autoReconnect) scheduleReconnect();
  });

  client.on('message', async function (msg) {
    await handleMessage(msg);
  });

  client.initialize().catch(function (e) {
    clientReady = false;
    status = 'error';
    log('error', 'Client initialize failed: ' + e.message);
    emitStatus();
    if (!manualDisconnect && settings.autoReconnect) scheduleReconnect();
  });
}

/* ============================================================================
   19. CHAT LIST + SUMMARY
   ============================================================================ */

async function fetchChats(force) {
  if (!clientReady || !client) return [];
  const now = Date.now();
  if (!force && now - chatsCache.timestamp < 30000) return chatsCache.list;

  try {
    const chats = await client.getChats();
    const list = chats.slice(0, 200).map(function (c) {
      return {
        id: c.id._serialized,
        name: c.name || c.id.user,
        isGroup: !!c.isGroup,
        timestamp: c.timestamp || 0
      };
    }).sort(function (a, b) { return b.timestamp - a.timestamp; });

    chatsCache = { timestamp: now, list };
    return list;
  } catch (e) {
    log('error', 'fetchChats failed: ' + e.message);
    return chatsCache.list;
  }
}

async function generateSummary() {
  const active = Array.from(stats.activeChats).slice(0, 10);
  const parts = [];

  for (const chatId of active) {
    const msgs = liveMessages.filter(function (m) { return m.chatId === chatId; }).slice(-20);
    if (!msgs.length) continue;
    parts.push('CHAT: ' + (msgs[0].chatName || chatId) + '\n' +
      msgs.map(function (m) {
        return (m.direction === 'in' ? 'User' : 'Bot') + ': ' + m.text;
      }).join('\n'));
  }

  if (!parts.length) return 'No active chats with messages to summarize yet.';

  const transcript = parts.join('\n---\n').slice(0, 12000);

  if (geminiModel) {
    try {
      const result = await geminiModel.generateContent({
        contents: [{
          role: 'user',
          parts: [{
            text: 'Summarize these WhatsApp chats for MJK. For each chat: name, key points, anything urgent, and what MJK should do next. Keep it brief. No emojis. Mandem tone but professional.\n\n' + transcript
          }]
        }],
        generationConfig: { temperature: 0.4, maxOutputTokens: 700 }
      });
      let text = '';
      try { text = result.response.text(); } catch (e) {}
      if (text && text.trim()) return text.trim();
    } catch (e) {
      log('error', 'Summary Gemini failed: ' + e.message);
    }
  }

  return 'Summary unavailable (Gemini not configured). Active chats: ' + active.length +
    '. Recent live messages: ' + liveMessages.length + '.';
}

/* ============================================================================
   20. SETTINGS PAYLOADS
   ============================================================================ */

function settingsPublic() {
  return {
    botActive: settings.botActive,
    replyGroups: settings.replyGroups,
    ownerNumber: settings.ownerNumber,
    speed: settings.speed,
    warmUp: settings.warmUp,
    autoReconnect: settings.autoReconnect,
    autoSummary: settings.autoSummary,
    includeChats: settings.includeChats.slice(),
    excludeChats: settings.excludeChats.slice(),
    hasKey: !!(process.env.GEMINI_API_KEY && process.env.GEMINI_API_KEY !== 'paste_here')
  };
}

function statsPayload() {
  return {
    totalReceived: stats.totalReceived,
    totalReplies: stats.totalReplies,
    activeChats: stats.activeChats.size,
    uptime: Math.floor((Date.now() - stats.startTime) / 1000),
    dailyReplies: stats.dailyReplies,
    status
  };
}

function knowledgeList() {
  return Object.keys(knowledgeBase).map(function (q) {
    return { q, a: knowledgeBase[q] };
  });
}

function emitSettings() {
  io.emit('settings', settingsPublic());
}

/* ============================================================================
   21. SOCKET.IO
   ============================================================================ */

io.on('connection', function (socket) {
  log('info', 'Dashboard connected');

  socket.emit('status', {
    status,
    connected: clientReady,
    qr: qrDataUrl,
    info: clientReady && client && client.info ? {
      number: client.info.wid.user,
      name: client.info.pushname || ''
    } : null
  });
  socket.emit('settings', settingsPublic());
  socket.emit('stats', statsPayload());
  socket.emit('logs', logs.slice(-150));
  socket.emit('knowledge', knowledgeList());
  if (chatsCache.list.length) socket.emit('chatsList', chatsCache.list);

  socket.on('getState', function () {
    socket.emit('status', {
      status,
      connected: clientReady,
      qr: qrDataUrl,
      info: clientReady && client && client.info ? {
        number: client.info.wid.user,
        name: client.info.pushname || ''
      } : null
    });
    socket.emit('settings', settingsPublic());
    socket.emit('stats', statsPayload());
    socket.emit('logs', logs.slice(-150));
    socket.emit('knowledge', knowledgeList());
  });

  socket.on('connectWhatsApp', function () {
    manualDisconnect = false;
    if (!client) {
      createClient();
    } else if (!clientReady) {
      try { client.initialize(); } catch (e) { createClient(); }
    }
  });

  socket.on('disconnectWhatsApp', function () {
    manualDisconnect = true;
    if (client) {
      try { client.removeAllListeners(); client.destroy(); } catch (e) {}
      client = null;
    }
    clientReady = false;
    status = 'disconnected';
    qrDataUrl = null;
    emitStatus();
    log('wa', 'Disconnected by user');
  });

  socket.on('toggleBot', function () {
    settings.botActive = !settings.botActive;
    setEnvVar('BOT_ACTIVE', String(settings.botActive));
    emitSettings();
    log('info', 'Bot active: ' + settings.botActive);
  });

  socket.on('toggleGroups', function () {
    settings.replyGroups = !settings.replyGroups;
    setEnvVar('REPLY_GROUPS', String(settings.replyGroups));
    emitSettings();
    log('info', 'Reply groups: ' + settings.replyGroups);
  });

  socket.on('saveSettings', function (data) {
    if (!data) return;
    if (typeof data.ownerNumber === 'string') {
      settings.ownerNumber = data.ownerNumber.replace(/\D/g, '');
      setEnvVar('OWNER_NUMBER', settings.ownerNumber);
    }
    if (typeof data.speed === 'string') {
      settings.speed = data.speed;
      setEnvVar('SPEED', settings.speed);
    }
    if (typeof data.warmUp === 'boolean') {
      settings.warmUp = data.warmUp;
      setEnvVar('WARM_UP', String(settings.warmUp));
    }
    if (typeof data.autoReconnect === 'boolean') {
      settings.autoReconnect = data.autoReconnect;
      setEnvVar('AUTO_RECONNECT', String(settings.autoReconnect));
    }
    if (typeof data.autoSummary === 'boolean') {
      settings.autoSummary = data.autoSummary;
      setEnvVar('AUTO_SUMMARY', String(settings.autoSummary));
    }
    emitSettings();
    log('info', 'Settings saved');
    socket.emit('toast', { msg: 'Settings saved' });
  });

  socket.on('saveKey', function (data) {
    const key = (data && data.key ? String(data.key) : '').trim();
    if (!key) {
      socket.emit('toast', { msg: 'Key is empty' });
      return;
    }
    setEnvVar('GEMINI_API_KEY', key);
    initGemini();
    emitSettings();
    log('info', 'Gemini key saved');
    socket.emit('toast', { msg: 'Gemini key saved' });
  });

  socket.on('saveChatRules', function (data) {
    settings.includeChats = Array.isArray(data.include) ? data.include : [];
    settings.excludeChats = Array.isArray(data.exclude) ? data.exclude : [];
    emitSettings();
    log('info', 'Chat rules saved. Include: ' + settings.includeChats.length + ', Exclude: ' + settings.excludeChats.length);
    socket.emit('toast', { msg: 'Chat rules saved' });
  });

  socket.on('getChats', async function () {
    const list = await fetchChats(true);
    socket.emit('chatsList', list);
  });

  socket.on('teach', function (data) {
    const q = (data && data.q ? String(data.q) : '').trim();
    const a = (data && data.a ? String(data.a) : '').trim();
    if (!q || !a) {
      socket.emit('toast', { msg: 'Q and A required' });
      return;
    }
    knowledgeBase[q] = a;
    io.emit('knowledge', knowledgeList());
    log('bot', 'Taught via dashboard: ' + q.slice(0, 60));
    socket.emit('toast', { msg: 'Learned' });
  });

  socket.on('summarize', async function () {
    const summary = await generateSummary();
    socket.emit('summary', { summary });
    log('info', 'Summary generated');
  });

  socket.on('resetSession', function () {
    manualDisconnect = true;
    if (client) {
      try { client.removeAllListeners(); client.destroy(); } catch (e) {}
      client = null;
    }
    try {
      fs.rmSync(path.join(process.cwd(), '.wwebjs_auth'), { recursive: true, force: true });
    } catch (e) {}
    clientReady = false;
    status = 'disconnected';
    qrDataUrl = null;
    manualDisconnect = false;
    emitStatus();
    log('wa', 'Session reset. Reconnect to scan new QR.');
    socket.emit('toast', { msg: 'Session reset' });
  });

  socket.on('resumeChat', function (chatId) {
    if (!chatId) return;
    chatMeta.set(chatId, Object.assign({}, chatMeta.get(chatId) || {}, { paused: false }));
    log('info', 'Chat resumed: ' + chatId);
    socket.emit('toast', { msg: 'Chat resumed' });
  });

  socket.on('clearLogs', function () {
    logs.length = 0;
    io.emit('logs', logs);
    socket.emit('toast', { msg: 'Logs cleared' });
  });

  socket.on('disconnect', function () {
    log('info', 'Dashboard disconnected');
  });
});

/* ============================================================================
   22. BACKGROUND JOBS
   ============================================================================ */

setInterval(function () {
  io.emit('stats', statsPayload());
}, 3000);

setInterval(function () {
  const cutoff = Date.now() - 7 * 24 * 3600 * 1000;
  for (const [jid, um] of userMemory) {
    if (um.lastSeen < cutoff) userMemory.delete(jid);
  }
  if (logs.length > 600) logs.splice(0, logs.length - 600);
  if (liveMessages.length > 200) liveMessages.splice(0, liveMessages.length - 200);
  stats.replyTimestamps = stats.replyTimestamps.filter(function (t) {
    return Date.now() - t < 3600000;
  });
}, 3600000);

setInterval(function () {
  const now = new Date();
  const dateKey = now.toISOString().slice(0, 10);
  let hour = '00';
  try {
    hour = now.toLocaleString('en-GB', {
      timeZone: 'Africa/Harare',
      hour: '2-digit',
      hour12: false
    }).slice(0, 2);
  } catch (e) {}

  if (hour === '23' && lastReportDate !== dateKey) {
    lastReportDate = dateKey;
    const report = 'Daily report ' + dateKey +
      '. Received: ' + stats.totalReceived +
      '. Replies: ' + stats.totalReplies +
      '. Active chats: ' + stats.activeChats.size + '.';
    notifyOwner(report);
    io.emit('toast', { msg: 'Daily report sent to owner' });
    log('info', 'Daily report generated');
  }
}, 60000);

setInterval(function () {
  if (!settings.autoSummary || !clientReady) return;
  if (Date.now() - lastAutoSummary < 6 * 3600 * 1000) return;
  lastAutoSummary = Date.now();
  generateSummary().then(function (s) {
    notifyOwner('Auto summary:\n' + s);
  });
}, 60000);

/* ============================================================================
   23. EXPRESS ROUTES
   ============================================================================ */

app.get('/health', function (req, res) {
  res.status(200).json({ ok: true, status, uptime: process.uptime() });
});

/* ============================================================================
   24. DASHBOARD HTML (embedded)
   ============================================================================ */

const DASHBOARD_HTML = String.raw`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MJK ASSISTANT</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;800&family=Inter:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#050507;
  --panel:#0b0d12;
  --panel2:#10141c;
  --neon:#00e5ff;
  --red:#ff2a2a;
  --green:#00ff88;
  --text:#e8f1ff;
  --muted:#7a8aa0;
  --border:rgba(0,229,255,0.22);
}
*{box-sizing:border-box}
html,body{margin:0;padding:0;background:var(--bg);color:var(--text);font-family:'Inter',sans-serif;overflow-x:hidden}
#bgCanvas{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}
header{position:relative;z-index:2;display:flex;align-items:center;justify-content:space-between;padding:14px 18px;border-bottom:1px solid var(--border);background:rgba(5,5,7,0.85);backdrop-filter:blur(8px)}
.brand{font-family:'Orbitron',monospace;font-weight:800;letter-spacing:2px;font-size:18px;color:#fff;text-shadow:0 0 12px rgba(0,229,255,0.55)}
.brand span{color:var(--neon)}
.status-wrap{display:flex;align-items:center;gap:8px;font-family:'Orbitron',monospace;font-size:11px;letter-spacing:1px;color:var(--muted)}
.dot{width:10px;height:10px;border-radius:50%;display:inline-block}
.dot.connected{background:var(--green);box-shadow:0 0 10px var(--green)}
.dot.disconnected{background:#555}
.dot.qr{background:var(--neon);box-shadow:0 0 10px var(--neon)}
.dot.connecting{background:#ffaa00;box-shadow:0 0 10px #ffaa00}
.dot.error{background:var(--red);box-shadow:0 0 10px var(--red)}
.pulse{animation:pulse 1.6s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(0,255,136,0.55)}70%{box-shadow:0 0 0 12px rgba(0,255,136,0)}100%{box-shadow:0 0 0 0 rgba(0,255,136,0)}}

nav{position:sticky;top:0;z-index:5;display:flex;gap:6px;overflow-x:auto;padding:10px 14px;background:rgba(5,5,7,0.92);border-bottom:1px solid var(--border);backdrop-filter:blur(8px)}
nav button{background:transparent;border:1px solid transparent;color:var(--muted);font-family:'Orbitron',monospace;font-size:11px;letter-spacing:1px;padding:8px 14px;border-radius:6px;cursor:pointer;white-space:nowrap;transition:all .2s}
nav button:hover{color:#fff;border-color:var(--border);background:rgba(0,229,255,0.06)}
nav button.active{color:#fff;border-color:var(--neon);background:rgba(0,229,255,0.10);box-shadow:0 0 14px rgba(0,229,255,0.15)}

main{position:relative;z-index:2;padding:16px;max-width:1280px;margin:0 auto}
.page{display:none;animation:fadeIn .25s ease}
.page.active{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}

.panel{background:linear-gradient(180deg,rgba(16,20,28,0.92),rgba(11,13,18,0.92));border:1px solid var(--border);border-radius:12px;padding:16px;box-shadow:0 0 24px rgba(0,229,255,0.06)}
.panel h2{font-family:'Orbitron',monospace;font-size:13px;letter-spacing:1.5px;margin:0 0 12px 0;color:var(--neon);font-weight:600}
.panel h3{font-family:'Orbitron',monospace;font-size:11px;letter-spacing:1px;margin:16px 0 8px;color:#fff}

.grid{display:grid;gap:16px}
.grid-2{grid-template-columns:1fr 1fr}
.grid-3{grid-template-columns:repeat(3,1fr)}
@media(max-width:900px){.grid-2,.grid-3{grid-template-columns:1fr}}

.dashboard-hero{display:grid;grid-template-columns:1.1fr 0.9fr;gap:16px}
@media(max-width:900px){.dashboard-hero{grid-template-columns:1fr}}

.globe-box{position:relative;display:flex;align-items:center;justify-content:center;min-height:420px;border:1px solid var(--border);border-radius:12px;background:radial-gradient(circle at 50% 45%,rgba(0,229,255,0.06),transparent 60%)}
#globeCanvas{width:100%;max-width:420px;aspect-ratio:1/1;display:block}
.globe-overlay{position:absolute;bottom:14px;left:0;right:0;text-align:center;font-family:'Orbitron',monospace;font-size:10px;letter-spacing:1px;color:var(--muted)}

.controls{display:flex;flex-wrap:wrap;gap:10px;margin-top:14px}
.btn{position:relative;overflow:hidden;border:1px solid var(--border);background:rgba(0,229,255,0.06);color:#fff;font-family:'Orbitron',monospace;font-size:11px;letter-spacing:1px;padding:11px 18px;border-radius:8px;cursor:pointer;transition:all .18s;text-transform:uppercase}
.btn:hover{border-color:var(--neon);box-shadow:0 0 18px rgba(0,229,255,0.18);transform:translateY(-1px)}
.btn:active{transform:scale(0.96)}
.btn.primary{border-color:var(--neon);background:linear-gradient(180deg,rgba(0,229,255,0.18),rgba(0,229,255,0.05));color:#fff;box-shadow:0 0 24px rgba(0,229,255,0.15)}
.btn.danger{border-color:var(--red);background:rgba(255,42,42,0.08);color:#ffb3b3}
.btn.green{border-color:var(--green);background:rgba(0,255,136,0.08);color:#b6ffd9}
.btn.small{padding:7px 12px;font-size:10px}
.btn.hidden{display:none}

.ripple{position:absolute;border-radius:50%;background:rgba(255,255,255,0.25);transform:scale(0);animation:ripple .5s linear;pointer-events:none}
@keyframes ripple{to{transform:scale(4);opacity:0}}

.stat-card{border:1px solid var(--border);border-radius:10px;padding:14px;background:rgba(11,13,18,0.8)}
.stat-card .label{font-family:'Orbitron',monospace;font-size:9px;letter-spacing:1px;color:var(--muted);text-transform:uppercase}
.stat-card .value{font-family:'Orbitron',monospace;font-size:22px;font-weight:800;margin-top:6px;color:#fff;text-shadow:0 0 14px rgba(0,229,255,0.35)}
.stat-card .sub{font-size:10px;color:var(--muted);margin-top:4px}

.list{display:flex;flex-direction:column;gap:8px;max-height:420px;overflow:auto;padding-right:4px}
.list-item{border:1px solid rgba(0,229,255,0.10);background:rgba(11,13,18,0.6);border-radius:8px;padding:10px 12px;font-size:12px;line-height:1.5}
.list-item .meta{font-family:'Orbitron',monospace;font-size:9px;letter-spacing:0.5px;color:var(--muted);margin-bottom:4px;display:flex;justify-content:space-between;gap:8px}
.list-item .text{white-space:pre-wrap;word-break:break-word}
.list-item.in{border-left:3px solid var(--neon)}
.list-item.out{border-left:3px solid var(--green)}

.log-box{font-family:'JetBrains Mono',Consolas,monospace;font-size:11px;line-height:1.55;background:#07090d;border:1px solid var(--border);border-radius:8px;padding:12px;height:460px;overflow:auto;white-space:pre-wrap}
.log-line{display:block;margin-bottom:2px}
.log-info{color:#9fd8ff}
.log-warn{color:#ffcc66}
.log-error{color:#ff6b6b}
.log-bot{color:#7dffb2}
.log-wa{color:#c39cff}

label{display:block;font-family:'Orbitron',monospace;font-size:10px;letter-spacing:1px;color:var(--muted);margin:10px 0 5px;text-transform:uppercase}
input[type=text],input[type=password],select,textarea{width:100%;background:#07090d;border:1px solid var(--border);color:#fff;border-radius:8px;padding:10px 12px;font-family:'Inter',sans-serif;font-size:13px;outline:none;transition:border .2s}
input:focus,select:focus,textarea:focus{border-color:var(--neon);box-shadow:0 0 12px rgba(0,229,255,0.12)}
textarea{min-height:90px;resize:vertical}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:flex-end}
.row > *{flex:1;min-width:160px}
.check{display:flex;align-items:center;gap:8px;font-size:12px;color:var(--text);margin:8px 0}
.check input{width:auto}

.modal{position:fixed;inset:0;z-index:50;background:rgba(0,0,0,0.82);display:flex;align-items:center;justify-content:center;padding:20px}
.modal.hidden{display:none}
.modal-box{background:var(--panel);border:1px solid var(--neon);border-radius:14px;padding:22px;max-width:420px;width:100%;text-align:center;box-shadow:0 0 40px rgba(0,229,255,0.18)}
.modal-box h2{font-family:'Orbitron',monospace;font-size:13px;color:var(--neon);letter-spacing:1.5px}
.modal-box img{width:280px;max-width:100%;border-radius:10px;margin:12px auto;display:block;background:#fff}
.modal-box p{font-size:11px;color:var(--muted);line-height:1.5}

.toast{position:fixed;bottom:20px;right:20px;z-index:80;background:#0b0d12;border:1px solid var(--neon);border-radius:8px;padding:12px 16px;font-size:12px;color:#fff;box-shadow:0 0 24px rgba(0,229,255,0.25);opacity:0;transform:translateY(10px);transition:all .25s;pointer-events:none}
.toast.show{opacity:1;transform:none}

.hidden{display:none!important}
.small{font-size:11px;color:var(--muted);line-height:1.5}
.mono{font-family:'JetBrains Mono',Consolas,monospace}
.qr-info{font-size:11px;color:var(--muted);margin-top:8px}
.chat-rules{display:grid;grid-template-columns:1fr 1fr;gap:14px}
@media(max-width:800px){.chat-rules{grid-template-columns:1fr}}
.chat-col{border:1px solid rgba(0,229,255,0.12);border-radius:8px;padding:10px;background:rgba(7,9,13,0.6)}
.chat-col h4{font-family:'Orbitron',monospace;font-size:10px;letter-spacing:1px;margin:0 0 8px;color:var(--neon)}
.chat-row{display:flex;align-items:center;gap:8px;padding:6px 4px;border-bottom:1px solid rgba(255,255,255,0.05);font-size:11px}
.chat-row:last-child{border-bottom:none}
.chat-row input{width:auto}
.chat-row .name{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.chat-row .tag{font-family:'Orbitron',monospace;font-size:8px;color:var(--muted);border:1px solid var(--border);border-radius:4px;padding:2px 4px}

.summary-box{background:#07090d;border:1px solid var(--border);border-radius:8px;padding:12px;font-size:12px;line-height:1.6;white-space:pre-wrap;max-height:300px;overflow:auto;margin-top:10px}
</style>
</head>
<body>
<canvas id="bgCanvas"></canvas>

<header>
  <div class="brand">MJK <span>ASSISTANT</span></div>
  <div class="status-wrap">
    <span id="statusDot" class="dot disconnected"></span>
    <span id="statusText">DISCONNECTED</span>
  </div>
</header>

<nav>
  <button class="active" onclick="showPage('dashboard')">DASHBOARD</button>
  <button onclick="showPage('live')">LIVE CHATS</button>
  <button onclick="showPage('teach')">TEACH BOT</button>
  <button onclick="showPage('chats')">CHATS CONTROL</button>
  <button onclick="showPage('settings')">SETTINGS</button>
  <button onclick="showPage('logs')">LOGS</button>
  <button onclick="showPage('stats')">STATS</button>
</nav>

<main>
  <!-- DASHBOARD -->
  <section id="page-dashboard" class="page active">
    <div class="dashboard-hero">
      <div class="globe-box panel">
        <canvas id="globeCanvas"></canvas>
        <div class="globe-overlay">MJK NETWORK // HARARE</div>
      </div>
      <div class="panel">
        <h2>CONNECTION</h2>
        <div class="small">WhatsApp Web session. QR login. Session is saved so you do not scan every restart.</div>
        <div class="controls">
          <button id="connectBtn" class="btn primary" onclick="connectWhatsApp()">CONNECT NUMBER</button>
          <button id="disconnectBtn" class="btn danger hidden" onclick="disconnectWhatsApp()">DISCONNECT</button>
        </div>
        <div id="connectedNumber" class="small" style="margin-top:10px"></div>
        <div id="loadingBar" class="small" style="margin-top:8px"></div>

        <h3>QUICK CONTROLS</h3>
        <div class="controls">
          <button id="botToggleBtn" class="btn" onclick="toggleBot()">BOT: —</button>
          <button id="groupToggleBtn" class="btn" onclick="toggleGroups()">GROUPS: —</button>
          <button class="btn" onclick="summarize()">SUMMARIZE ACTIVE CHATS</button>
        </div>

        <h3>DAILY STATS</h3>
        <div class="grid grid-3">
          <div class="stat-card"><div class="label">Received</div><div class="value" id="statReceived">0</div></div>
          <div class="stat-card"><div class="label">Replies</div><div class="value" id="statReplies">0</div></div>
          <div class="stat-card"><div class="label">Active Chats</div><div class="value" id="statActive">0</div></div>
        </div>

        <div id="summaryWrap" class="hidden" style="margin-top:12px">
          <h3>SUMMARY</h3>
          <div id="summaryText" class="summary-box"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- LIVE CHATS -->
  <section id="page-live" class="page">
    <div class="panel">
      <h2>LIVE CHATS</h2>
      <div class="small">Incoming messages and bot replies in real time. Sound and browser notification on new messages.</div>
      <div id="liveList" class="list" style="margin-top:12px"></div>
    </div>
  </section>

  <!-- TEACH BOT -->
  <section id="page-teach" class="page">
    <div class="panel">
      <h2>TEACH BOT</h2>
      <div class="small">Owner only. Teach the bot a question and answer. The bot will rewrite it in its own voice.</div>
      <label>Question</label>
      <input type="text" id="teachQ" placeholder="e.g. What does MJK do?">
      <label>Answer</label>
      <textarea id="teachA" placeholder="e.g. MJK is into trading and business."></textarea>
      <div class="controls">
        <button class="btn primary" onclick="teach()">SAVE TO BRAIN</button>
      </div>
      <h3>TAUGHT KNOWLEDGE</h3>
      <div id="knowledgeList" class="list"></div>
      <div class="small" style="margin-top:10px">Owner WhatsApp command: <span class="mono">TEACH: Q: question A: answer</span></div>
    </div>
  </section>

  <!-- CHATS CONTROL -->
  <section id="page-chats" class="page">
    <div class="panel">
      <h2>CHATS CONTROL</h2>
      <div class="small">Select chats the bot is allowed to reply to. If "Include" is empty, the bot replies to all chats except excluded ones. Exclude always wins.</div>
      <div class="controls">
        <button class="btn" onclick="loadChats()">REFRESH CHAT LIST</button>
        <input type="text" id="chatSearch" placeholder="Search chat..." oninput="filterChats()" style="max-width:260px">
        <button class="btn primary" onclick="saveChatRules()">SAVE RULES</button>
      </div>
      <div class="chat-rules" style="margin-top:14px">
        <div class="chat-col">
          <h4>INCLUDE ONLY THESE</h4>
          <div id="includeList" class="list" style="max-height:360px"></div>
        </div>
        <div class="chat-col">
          <h4>NEVER REPLY HERE</h4>
          <div id="excludeList" class="list" style="max-height:360px"></div>
        </div>
      </div>
      <div class="small" id="chatRuleStatus" style="margin-top:10px"></div>
    </div>
  </section>

  <!-- SETTINGS -->
  <section id="page-settings" class="page">
    <div class="panel">
      <h2>SETTINGS</h2>
      <div class="grid grid-2">
        <div>
          <label>Gemini API Key</label>
          <input type="password" id="apiKey" placeholder="Paste Gemini API key">
          <div class="controls"><button class="btn primary" onclick="saveKey()">SAVE KEY</button></div>
          <div class="small" id="keyStatus"></div>

          <label>Owner Number (digits only, country code)</label>
          <input type="text" id="ownerNumber" placeholder="2637...">
          <div class="small">Owner commands: MENU, HUMAN, BOT OFF, BOT ON, TEACH:, RESUME</div>

          <label>Reply Speed</label>
          <select id="speed">
            <option value="ultra">Ultra Fast (400-900ms)</option>
            <option value="normal">Normal (1.5-3.5s)</option>
            <option value="safe">Safe (3-6s)</option>
          </select>

          <div class="check"><input type="checkbox" id="warmUp"><label style="margin:0;text-transform:none;font-family:Inter;font-size:12px">Warm-up mode (slower, safer for new numbers)</label></div>
          <div class="check"><input type="checkbox" id="autoReconnect"><label style="margin:0;text-transform:none;font-family:Inter;font-size:12px">Auto reconnect</label></div>
          <div class="check"><input type="checkbox" id="autoSummary"><label style="margin:0;text-transform:none;font-family:Inter;font-size:12px">Auto summary every 6h to owner</label></div>

          <div class="controls">
            <button class="btn primary" onclick="saveSettings()">SAVE SETTINGS</button>
            <button class="btn danger" onclick="resetSession()">RESET WHATSAPP SESSION</button>
          </div>
        </div>
        <div>
          <h3>ABOUT / LIMITS</h3>
          <div class="small">
            Gemini free tier varies by model. Expect roughly 5-15 requests per minute and a daily cap (often 20-1000 requests/day depending on model). Paid tier removes daily cap and increases RPM to 2000. If the bot stops answering, check logs for 429.
            <br><br>
            WhatsApp Web is unofficial. You accept ban risk. Anti-ban is built in: one reply per message, random delay, typing indicator, rate limits, warm-up, no bulk sending.
            <br><br>
            Memory is in RAM. Taught knowledge and chat memory reset on server restart. Settings and API key are saved to .env.
          </div>
          <div class="controls">
            <button class="btn" onclick="clearLogs()">CLEAR LOGS</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- LOGS -->
  <section id="page-logs" class="page">
    <div class="panel">
      <h2>LOGS</h2>
      <div class="log-box" id="logBox"></div>
    </div>
  </section>

  <!-- STATS -->
  <section id="page-stats" class="page">
    <div class="panel">
      <h2>STATS</h2>
      <div class="grid grid-3">
        <div class="stat-card"><div class="label">Total Received</div><div class="value" id="sReceived">0</div></div>
        <div class="stat-card"><div class="label">Total Replies</div><div class="value" id="sReplies">0</div></div>
        <div class="stat-card"><div class="label">Active Chats</div><div class="value" id="sActive">0</div></div>
        <div class="stat-card"><div class="label">Uptime</div><div class="value" id="sUptime">0</div></div>
        <div class="stat-card"><div class="label">Daily Replies</div><div class="value" id="sDaily">0</div></div>
        <div class="stat-card"><div class="label">Status</div><div class="value" id="sStatus" style="font-size:14px">—</div></div>
      </div>
    </div>
  </section>
</main>

<!-- QR MODAL -->
<div id="qrModal" class="modal hidden">
  <div class="modal-box">
    <h2>SCAN QR TO CONNECT</h2>
    <img id="qrImg" alt="QR">
    <p>WhatsApp > Linked Devices > Link a Device. QR refreshes automatically. Do not close this page until connected.</p>
    <div class="controls" style="justify-content:center">
      <button class="btn" onclick="closeQR()">CLOSE</button>
    </div>
  </div>
</div>

<div id="toast" class="toast"></div>

<script src="/socket.io/socket.io.js"></script>
<script>
/* ================= CLIENT STATE ================= */
var socket = io();
var connected = false;
var settings = {};
var chats = [];
var includeChats = [];
var excludeChats = [];
var audioCtx = null;

/* ================= DOM HELPERS ================= */
function $(id){ return document.getElementById(id); }
function showPage(name){
  var pages = document.querySelectorAll('.page');
  for(var i=0;i<pages.length;i++) pages[i].classList.remove('active');
  var target = $('page-' + name);
  if(target) target.classList.add('active');
  var navs = document.querySelectorAll('nav button');
  for(var j=0;j<navs.length;j++) navs[j].classList.remove('active');
  event.target.classList.add('active');
}

/* ================= STATUS ================= */
function updateStatus(s){
  connected = !!s.connected;
  var dot = $('statusDot');
  var text = $('statusText');
  dot.className = 'dot';
  if(s.status === 'connected'){ dot.classList.add('connected','pulse'); text.textContent = 'CONNECTED'; }
  else if(s.status === 'qr'){ dot.classList.add('qr','pulse'); text.textContent = 'SCAN QR'; }
  else if(s.status === 'connecting'){ dot.classList.add('connecting','pulse'); text.textContent = 'CONNECTING'; }
  else if(s.status === 'error'){ dot.classList.add('error'); text.textContent = 'ERROR'; }
  else { dot.classList.add('disconnected'); text.textContent = 'DISCONNECTED'; }

  $('connectBtn').classList.toggle('hidden', s.status === 'connected' || s.status === 'connecting');
  $('disconnectBtn').classList.toggle('hidden', s.status !== 'connected' && s.status !== 'qr' && s.status !== 'connecting');

  if(s.info){
    $('connectedNumber').textContent = 'Connected: +' + s.info.number + ' (' + (s.info.name || '') + ')';
  } else {
    $('connectedNumber').textContent = '';
  }

  if(s.qr){
    $('qrImg').src = s.qr;
    $('qrModal').classList.remove('hidden');
  } else {
    $('qrModal').classList.add('hidden');
  }
}

function closeQR(){ $('qrModal').classList.add('hidden'); }

/* ================= SETTINGS ================= */
function updateSettings(s){
  settings = s || {};
  $('botToggleBtn').textContent = 'BOT: ' + (settings.botActive ? 'ON' : 'OFF');
  $('groupToggleBtn').textContent = 'GROUPS: ' + (settings.replyGroups ? 'ON' : 'OFF');
  if(settings.ownerNumber !== undefined) $('ownerNumber').value = settings.ownerNumber || '';
  if(settings.speed) $('speed').value = settings.speed;
  $('warmUp').checked = !!settings.warmUp;
  $('autoReconnect').checked = !!settings.autoReconnect;
  $('autoSummary').checked = !!settings.autoSummary;
  includeChats = settings.includeChats || [];
  excludeChats = settings.excludeChats || [];
  $('keyStatus').textContent = settings.hasKey ? 'Key saved.' : 'No key saved yet.';
  renderChats();
}

function saveSettings(){
  socket.emit('saveSettings', {
    ownerNumber: $('ownerNumber').value,
    speed: $('speed').value,
    warmUp: $('warmUp').checked,
    autoReconnect: $('autoReconnect').checked,
    autoSummary: $('autoSummary').checked
  });
}
function saveKey(){
  socket.emit('saveKey', { key: $('apiKey').value });
}

/* ================= CONTROLS ================= */
function connectWhatsApp(){ socket.emit('connectWhatsApp'); }
function disconnectWhatsApp(){ socket.emit('disconnectWhatsApp'); }
function toggleBot(){ socket.emit('toggleBot'); }
function toggleGroups(){ socket.emit('toggleGroups'); }
function resetSession(){ if(confirm('Reset WhatsApp session? You will need to scan QR again.')) socket.emit('resetSession'); }
function clearLogs(){ socket.emit('clearLogs'); }
function summarize(){ socket.emit('summarize'); }

/* ================= STATS ================= */
function updateStats(s){
  $('statReceived').textContent = s.totalReceived;
  $('statReplies').textContent = s.totalReplies;
  $('statActive').textContent = s.activeChats;
  $('sReceived').textContent = s.totalReceived;
  $('sReplies').textContent = s.totalReplies;
  $('sActive').textContent = s.activeChats;
  $('sUptime').textContent = formatUptime(s.uptime);
  $('sDaily').textContent = s.dailyReplies;
  $('sStatus').textContent = s.status.toUpperCase();
}

function formatUptime(sec){
  var d = Math.floor(sec / 86400);
  var h = Math.floor((sec % 86400) / 3600);
  var m = Math.floor((sec % 3600) / 60);
  return d + 'd ' + h + 'h ' + m + 'm';
}

/* ================= LOGS ================= */
function appendLog(l){
  var box = $('logBox');
  var div = document.createElement('div');
  div.className = 'log-line log-' + l.level;
  div.textContent = '[' + l.time + '] [' + l.level.toUpperCase() + '] ' + l.msg;
  box.appendChild(div);
  if(box.children.length > 600) box.removeChild(box.firstChild);
  box.scrollTop = box.scrollHeight;
}

/* ================= LIVE ================= */
function appendLive(m){
  var list = $('liveList');
  var div = document.createElement('div');
  div.className = 'list-item ' + (m.direction === 'in' ? 'in' : 'out');
  var meta = document.createElement('div');
  meta.className = 'meta';
  meta.textContent = (m.direction === 'in' ? 'IN' : 'OUT') + ' // ' + (m.chatName || m.chatId) + ' // ' + m.time;
  var text = document.createElement('div');
  text.className = 'text';
  text.textContent = m.text;
  div.appendChild(meta);
  div.appendChild(text);
  list.appendChild(div);
  if(list.children.length > 120) list.removeChild(list.firstChild);
  list.scrollTop = list.scrollHeight;
  if(m.direction === 'in'){
    beep();
    notifyBrowser(m.chatName || 'New message', m.text);
  }
}

function beep(){
  try{
    if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    var osc = audioCtx.createOscillator();
    var gain = audioCtx.createGain();
    osc.connect(gain); gain.connect(audioCtx.destination);
    osc.type = 'sine';
    osc.frequency.value = 740;
    gain.gain.setValueAtTime(0.04, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.18);
    osc.start(); osc.stop(audioCtx.currentTime + 0.18);
  }catch(e){}
}

function notifyBrowser(title, body){
  try{
    if(Notification.permission === 'granted'){
      new Notification('MJK Assistant // ' + title, { body: body.slice(0, 180) });
    }
  }catch(e){}
}

/* ================= CHATS ================= */
function loadChats(){ socket.emit('getChats'); }

function renderChats(){
  var includeList = $('includeList');
  var excludeList = $('excludeList');
  if(!includeList || !excludeList) return;
  includeList.innerHTML = '';
  excludeList.innerHTML = '';
  var filter = ($('chatSearch') ? $('chatSearch').value : '').toLowerCase();

  chats.forEach(function(c){
    if(filter && c.name.toLowerCase().indexOf(filter) === -1 && c.id.toLowerCase().indexOf(filter) === -1) return;

    var rowI = document.createElement('div');
    rowI.className = 'chat-row';
    var cbI = document.createElement('input');
    cbI.type = 'checkbox';
    cbI.value = c.id;
    cbI.checked = includeChats.indexOf(c.id) !== -1;
    cbI.setAttribute('data-type','include');
    var nameI = document.createElement('span');
    nameI.className = 'name';
    nameI.textContent = c.name;
    var tagI = document.createElement('span');
    tagI.className = 'tag';
    tagI.textContent = c.isGroup ? 'GROUP' : 'DM';
    rowI.appendChild(cbI); rowI.appendChild(nameI); rowI.appendChild(tagI);
    includeList.appendChild(rowI);

    var rowE = document.createElement('div');
    rowE.className = 'chat-row';
    var cbE = document.createElement('input');
    cbE.type = 'checkbox';
    cbE.value = c.id;
    cbE.checked = excludeChats.indexOf(c.id) !== -1;
    cbE.setAttribute('data-type','exclude');
    var nameE = document.createElement('span');
    nameE.className = 'name';
    nameE.textContent = c.name;
    var tagE = document.createElement('span');
    tagE.className = 'tag';
    tagE.textContent = c.isGroup ? 'GROUP' : 'DM';
    rowE.appendChild(cbE); rowE.appendChild(nameE); rowE.appendChild(tagE);
    excludeList.appendChild(rowE);
  });

  $('chatRuleStatus').textContent = 'Include: ' + includeChats.length + ' // Exclude: ' + excludeChats.length;
}

function filterChats(){ renderChats(); }

function saveChatRules(){
  var inc = [];
  var exc = [];
  var incChecks = document.querySelectorAll('#includeList input[type=checkbox]');
  var excChecks = document.querySelectorAll('#excludeList input[type=checkbox]');
  for(var i=0;i<incChecks.length;i++) if(incChecks[i].checked) inc.push(incChecks[i].value);
  for(var j=0;j<excChecks.length;j++) if(excChecks[j].checked) exc.push(excChecks[j].value);
  includeChats = inc;
  excludeChats = exc;
  socket.emit('saveChatRules', { include: inc, exclude: exc });
}

/* ================= TEACH ================= */
function teach(){
  var q = $('teachQ').value.trim();
  var a = $('teachA').value.trim();
  if(!q || !a){ toast('Q and A required'); return; }
  socket.emit('teach', { q: q, a: a });
  $('teachQ').value = '';
  $('teachA').value = '';
}

function renderKnowledge(list){
  var box = $('knowledgeList');
  box.innerHTML = '';
  if(!list || !list.length){ box.innerHTML = '<div class="small">No taught knowledge yet.</div>'; return; }
  list.forEach(function(k){
    var div = document.createElement('div');
    div.className = 'list-item';
    var meta = document.createElement('div');
    meta.className = 'meta';
    meta.textContent = 'TAUGHT';
    var text = document.createElement('div');
    text.className = 'text';
    text.textContent = 'Q: ' + k.q + '\nA: ' + k.a;
    div.appendChild(meta); div.appendChild(text);
    box.appendChild(div);
  });
}

/* ================= SUMMARY ================= */
function showSummary(s){
  $('summaryWrap').classList.remove('hidden');
  $('summaryText').textContent = s.summary;
  $('summaryWrap').scrollIntoView({ behavior: 'smooth', block: 'nearest' });
}

/* ================= TOAST ================= */
function toast(msg){
  var t = $('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(function(){ t.classList.remove('show'); }, 2600);
}

/* ================= SOCKET EVENTS ================= */
socket.on('connect', function(){ socket.emit('getState'); });
socket.on('status', updateStatus);
socket.on('settings', updateSettings);
socket.on('stats', updateStats);
socket.on('log', appendLog);
socket.on('logs', function(list){
  var box = $('logBox');
  box.innerHTML = '';
  (list || []).forEach(appendLog);
});
socket.on('liveMessage', appendLive);
socket.on('chatsList', function(list){ chats = list || []; renderChats(); });
socket.on('knowledge', renderKnowledge);
socket.on('summary', showSummary);
socket.on('loading', function(l){
  $('loadingBar').textContent = 'Loading WhatsApp Web: ' + l.percent + '% ' + (l.message || '');
});
socket.on('toast', function(t){ toast(t.msg || 'Done'); });

/* ================= INIT ================= */
function initCanvas(){
  var bg = $('bgCanvas');
  var globe = $('globeCanvas');
  if(!bg || !globe) return;

  var bgCtx = bg.getContext('2d');
  var gCtx = globe.getContext('2d');
  var dpr = window.devicePixelRatio || 1;

  function resize(){
    bg.width = window.innerWidth * dpr;
    bg.height = window.innerHeight * dpr;
    bg.style.width = window.innerWidth + 'px';
    bg.style.height = window.innerHeight + 'px';
    bgCtx.setTransform(dpr,0,0,dpr,0,0);

    var size = Math.min(globe.clientWidth, globe.clientHeight);
    globe.width = size * dpr;
    globe.height = size * dpr;
    gCtx.setTransform(dpr,0,0,dpr,0,0);
  }
  resize();
  window.addEventListener('resize', resize);

  var particles = [];
  for(var i=0;i<70;i++){
    particles.push({
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight,
      vx: (Math.random() - 0.5) * 0.35,
      vy: (Math.random() - 0.5) * 0.35,
      r: Math.random() * 1.6 + 0.5
    });
  }

  var dots = [];
  var N = 260;
  for(var k=0;k<N;k++){
    var y = 1 - (k / (N - 1)) * 2;
    var radius = Math.sqrt(Math.max(0, 1 - y*y));
    var theta = k * Math.PI * (3 - Math.sqrt(5));
    dots.push({
      x: Math.cos(theta) * radius,
      y: y,
      z: Math.sin(theta) * radius
    });
  }

  var elements = ['BUY','SELL','$','GOLD','BTC','RISK','ENTRY','EXIT'];

  function drawBg(t){
    bgCtx.clearRect(0,0,window.innerWidth,window.innerHeight);
    var speed = connected ? 1.6 : 0.6;
    var alphaBase = connected ? 0.55 : 0.25;
    for(var i=0;i<particles.length;i++){
      var p = particles[i];
      p.x += p.vx * speed;
      p.y += p.vy * speed;
      if(p.x < 0) p.x = window.innerWidth;
      if(p.x > window.innerWidth) p.x = 0;
      if(p.y < 0) p.y = window.innerHeight;
      if(p.y > window.innerHeight) p.y = 0;
      bgCtx.beginPath();
      bgCtx.arc(p.x,p.y,p.r,0,Math.PI*2);
      bgCtx.fillStyle = connected ? 'rgba(0,229,255,' + alphaBase + ')' : 'rgba(130,140,160,' + alphaBase + ')';
      bgCtx.fill();
    }
    for(var a=0;a<particles.length;a++){
      for(var b=a+1;b<particles.length;b++){
        var dx = particles[a].x - particles[b].x;
        var dy = particles[a].y - particles[b].y;
        var dist = Math.sqrt(dx*dx + dy*dy);
        if(dist < 130){
          bgCtx.beginPath();
          bgCtx.moveTo(particles[a].x, particles[a].y);
          bgCtx.lineTo(particles[b].x, particles[b].y);
          bgCtx.strokeStyle = connected ? 'rgba(0,229,255,0.10)' : 'rgba(130,140,160,0.06)';
          bgCtx.lineWidth = 0.6;
          bgCtx.stroke();
        }
      }
    }
  }

  function drawGlobe(t){
    var w = globe.width / dpr;
    var h = globe.height / dpr;
    gCtx.clearRect(0,0,w,h);
    var cx = w / 2;
    var cy = h / 2;
    var R = Math.min(w,h) * 0.32;
    var rot = t * 0.00035;
    var cosA = Math.cos(rot);
    var sinA = Math.sin(rot);

    // glow ring
    gCtx.beginPath();
    gCtx.arc(cx,cy,R*1.18,0,Math.PI*2);
    gCtx.strokeStyle = connected ? 'rgba(0,255,136,0.25)' : 'rgba(120,130,150,0.12)';
    gCtx.lineWidth = 1.2;
    gCtx.stroke();

    for(var i=0;i<dots.length;i++){
      var d = dots[i];
      var x = d.x * cosA - d.z * sinA;
      var z = d.x * sinA + d.z * cosA;
      var scale = 1 + z * 0.12;
      var px = cx + x * R * scale;
      var py = cy + d.y * R * scale;
      var alpha = 0.22 + (z + 1) * 0.30;
      gCtx.beginPath();
      gCtx.arc(px,py,1.8*scale,0,Math.PI*2);
      gCtx.fillStyle = connected
        ? 'rgba(0,255,136,' + alpha + ')'
        : 'rgba(140,150,170,' + alpha + ')';
      gCtx.fill();
    }

    for(var e=0;e<elements.length;e++){
      var angle = t * 0.0009 + e * (Math.PI * 2 / elements.length);
      var orbitR = R * 1.45;
      var ex = cx + Math.cos(angle) * orbitR;
      var ey = cy + Math.sin(angle) * orbitR * 0.55;
      gCtx.font = 'bold 10px Orbitron, monospace';
      gCtx.textAlign = 'center';
      gCtx.fillStyle = connected ? 'rgba(0,229,255,0.85)' : 'rgba(140,150,170,0.45)';
      gCtx.fillText(elements[e], ex, ey);
    }
  }

  function loop(t){
    drawBg(t);
    drawGlobe(t);
    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);
}

/* ================= BOOT ================= */
window.addEventListener('click', function(){
  try{
    if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    if(audioCtx.state === 'suspended') audioCtx.resume();
  }catch(e){}
  if(Notification.permission === 'default'){
    try{ Notification.requestPermission(); }catch(e){}
  }
});

initCanvas();
</script>
</body>
</html>`;

app.get('/', function (req, res) {
  res.send(DASHBOARD_HTML);
});

/* ============================================================================
   25. STARTUP
   ============================================================================ */

initGemini();

server.listen(PORT, function () {
  console.log('MJK ASSISTANT running on http://localhost:' + PORT);
  log('info', 'MJK ASSISTANT started on port ' + PORT);
});

/* ============================================================================
   26. PROCESS SAFETY
   ============================================================================ */

process.on('unhandledRejection', function (reason) {
  log('error', 'Unhandled rejection: ' + (reason && reason.message ? reason.message : String(reason)));
});

process.on('uncaughtException', function (err) {
  log('error', 'Uncaught exception: ' + (err && err.message ? err.message : String(err)));
});

process.on('SIGTERM', function () {
  log('info', 'SIGTERM received. Shutting down.');
  if (client) {
    try { client.removeAllListeners(); client.destroy(); } catch (e) {}
  }
  server.close(function () {
    process.exit(0);
  });
});
