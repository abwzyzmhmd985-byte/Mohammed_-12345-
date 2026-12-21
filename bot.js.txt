// ===== نواة البوت: المؤشرات + 8 وكلاء (تداول ورقي فقط) =====
const DEFAULTS = {
  symbol: "BTCUSDT", timeframe: "4h", source: "binance",
  cash: 10000, fee: 0.001, slippage: 0.0005,
  wTrend: 0.35, wMomentum: 0.25, wMeanrev: 0.20, wSentiment: 0.20,
  entry: 0.25, exit: -0.15,
  risk: 0.01, atrMult: 2, rr: 2, maxPos: 0.95, dailyLoss: 0.03, maxDD: 0.30,
  useSentiment: false, window: 300, trendFilter: true, trail: false, mode: "trend", trendAtr: 3, trendRisk: 0.04,
};

const clip = (x, lo = -1, hi = 1) => Math.max(lo, Math.min(hi, x));

// ---------- المؤشرات ----------
const ind = {
  ema(v, n) { const k = 2 / (n + 1); let p = null; return v.map(x => (p = p === null ? x : x * k + p * (1 - k))); },
  rsi(c, n = 14) {
    if (c.length < n + 1) return 50;
    let g = 0, l = 0;
    for (let i = 1; i <= n; i++) { const d = c[i] - c[i - 1]; g += Math.max(d, 0); l += Math.max(-d, 0); }
    let ag = g / n, al = l / n;
    for (let i = n + 1; i < c.length; i++) {
      const d = c[i] - c[i - 1];
      ag = (ag * (n - 1) + Math.max(d, 0)) / n; al = (al * (n - 1) + Math.max(-d, 0)) / n;
    }
    return al === 0 ? 100 : 100 - 100 / (1 + ag / al);
  },
  tr(h, l, c) {
    const t = [h[0] - l[0]];
    for (let i = 1; i < c.length; i++) t.push(Math.max(h[i] - l[i], Math.abs(h[i] - c[i - 1]), Math.abs(l[i] - c[i - 1])));
    return t;
  },
  atr(h, l, c, n = 14) {
    const t = ind.tr(h, l, c);
    if (t.length < n) return t.reduce((a, b) => a + b, 0) / t.length;
    let a = t.slice(0, n).reduce((x, y) => x + y, 0) / n;
    for (let i = n; i < t.length; i++) a = (a * (n - 1) + t[i]) / n;
    return a;
  },
  macdHist(c) {
    const f = ind.ema(c, 12), s = ind.ema(c, 26);
    const line = f.map((x, i) => x - s[i]);
    const sig = ind.ema(line, 9);
    return line[line.length - 1] - sig[sig.length - 1];
  },
  boll(c, n = 20) {
    const w = c.slice(-n), mid = w.reduce((a, b) => a + b, 0) / w.length;
    const std = Math.sqrt(w.reduce((a, b) => a + (b - mid) ** 2, 0) / w.length);
    return { mid, std };
  },
  adx(h, l, c, n = 14) {
    if (c.length < 2 * n + 2) return 20;
    const pdm = [], mdm = [];
    for (let i = 1; i < c.length; i++) {
      const up = h[i] - h[i - 1], dn = l[i - 1] - l[i];
      pdm.push(up > dn && up > 0 ? up : 0); mdm.push(dn > up && dn > 0 ? dn : 0);
    }
    const tr = ind.tr(h, l, c).slice(1);
    const sum = a => a.reduce((x, y) => x + y, 0);
    let sT = sum(tr.slice(0, n)), sP = sum(pdm.slice(0, n)), sM = sum(mdm.slice(0, n));
    const dx = [];
    for (let i = n; i <= tr.length; i++) {
      if (i > n) { sT = sT - sT / n + tr[i - 1]; sP = sP - sP / n + pdm[i - 1]; sM = sM - sM / n + mdm[i - 1]; }
      if (sT === 0) { dx.push(0); continue; }
      const pdi = 100 * sP / sT, mdi = 100 * sM / sT;
      dx.push(pdi + mdi ? 100 * Math.abs(pdi - mdi) / (pdi + mdi) : 0);
    }
    if (dx.length < n) return 20;
    let a = sum(dx.slice(0, n)) / n;
    for (let i = n; i < dx.length; i++) a = (a * (n - 1) + dx[i]) / n;
    return a;
  },
};

// ---------- 1) Data: بيانات تجريبية + Binance ----------
function mulberry32(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
function syntheticData(limit = 1500, seed = 7) {
  const r = mulberry32(seed), g = () => { let u = 0; while (!u) u = r(); return Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * r()); };
  let price = 30000, ts = Date.UTC(2025, 0, 1); const out = [];
  while (out.length < limit) {
    const drift = [0.0006, -0.0005, 0, 0][Math.floor(r() * 4)], vol = [0.004, 0.007, 0.012][Math.floor(r() * 3)];
    const len = 120 + Math.floor(r() * 200);
    for (let i = 0; i < len; i++) {
      const o = price, c = o * Math.exp(drift + g() * vol);
      const h = Math.max(o, c) * (1 + Math.abs(g() * vol / 2)), l = Math.min(o, c) * (1 - Math.abs(g() * vol / 2));
      out.push({ ts, o, h, l, c, v: 50 + r() * 450 }); price = c; ts += 3600000;
    }
  }
  return out.slice(0, limit);
}
async function binanceData(symbol, tf, limit = 1000) {
  const url = `https://data-api.binance.vision/api/v3/klines?symbol=${symbol}&interval=${tf}&limit=${limit + 1}`;
  const res = await fetch(url);
  if (!res.ok) throw new Error("HTTP " + res.status);
  const rows = await res.json();
  return rows.slice(0, -1).map(x => ({ ts: x[0], o: +x[1], h: +x[2], l: +x[3], c: +x[4], v: +x[5] }));
}

// ---------- 2-5) المحللون ----------
const arr = (cs, k) => cs.map(x => x[k]);
function trendAgent(cs) {
  const c = arr(cs, "c"), h = arr(cs, "h"), l = arr(cs, "l");
  if (c.length < 60) return { agent: "Trend", score: 0, conf: 0, note: "بيانات غير كافية", meta: {} };
  const ef = ind.ema(c, 20).at(-1), es = ind.ema(c, 50).at(-1), a = ind.atr(h, l, c) || 1e-9, adx = ind.adx(h, l, c);
  return { agent: "Trend", score: Math.tanh((ef - es) / a), conf: clip(adx / 40, 0, 1), note: `ADX ${adx.toFixed(0)}`, meta: { atr: a } };
}
function momentumAgent(cs) {
  const c = arr(cs, "c"), h = arr(cs, "h"), l = arr(cs, "l");
  if (c.length < 40) return { agent: "Momentum", score: 0, conf: 0, note: "بيانات غير كافية", meta: {} };
  const r = ind.rsi(c), a = ind.atr(h, l, c) || 1e-9;
  return { agent: "Momentum", score: 0.5 * clip((r - 50) / 25) + 0.5 * Math.tanh(ind.macdHist(c) / a * 2), conf: 0.7, note: `RSI ${r.toFixed(0)}`, meta: {} };
}
function meanRevAgent(cs) {
  const c = arr(cs, "c"), h = arr(cs, "h"), l = arr(cs, "l");
  if (c.length < 60) return { agent: "MeanReversion", score: 0, conf: 0, note: "بيانات غير كافية", meta: {} };
  const { mid, std } = ind.boll(c);
  if (!std) return { agent: "MeanReversion", score: 0, conf: 0, note: "", meta: {} };
  const z = (c.at(-1) - mid) / std, adx = ind.adx(h, l, c);
  return { agent: "MeanReversion", score: -Math.tanh(z / 1.5), conf: clip(1 - adx / 30, 0, 1), note: `z ${z.toFixed(2)}`, meta: {} };
}
function sentimentAgent(cs, sentimentValue) {
  if (sentimentValue == null) return { agent: "Sentiment", score: 0, conf: 0, note: "معطّل", meta: {} };
  return { agent: "Sentiment", score: clip(-(sentimentValue - 50) / 50), conf: 0.5, note: `خوف/طمع ${sentimentValue}`, meta: {} };
}

// ---------- 6) Strategist ----------
function strategist(cfg, signals, inPos) {
  const w = { Trend: cfg.wTrend, Momentum: cfg.wMomentum, MeanReversion: cfg.wMeanrev, Sentiment: cfg.wSentiment };
  let num = 0, den = 0;
  for (const s of signals) { num += (w[s.agent] || 0) * s.conf * s.score; den += w[s.agent] || 0; }
  const score = den ? num / den : 0;
  const action = !inPos && score >= cfg.entry ? "buy" : inPos && score <= cfg.exit ? "sell" : "hold";
  return { action, score };
}

// ---------- 7) Risk ----------
class Risk {
  constructor(cfg) { this.cfg = cfg; this.peak = cfg.cash; this.day = null; this.dayStart = cfg.cash; this.halted = false; this.dd = 0; }
  update(eq, ts) {
    this.peak = Math.max(this.peak, eq);
    const d = Math.floor(ts / 86400000);
    if (d !== this.day) { this.day = d; this.dayStart = eq; }
    this.dd = 1 - eq / this.peak;
    if (this.dd > this.cfg.maxDD) this.halted = true;
  }
  orderTrend(eq, cash, price, atr) {
    const c = this.cfg;
    if (this.halted) return null;
    const dist = atr * c.trendAtr;
    if (dist <= 0 || dist >= price) return null;
    const qty = Math.min(eq * c.trendRisk / dist, eq * c.maxPos / price, cash / (price * (1 + c.fee + c.slippage)));
    return qty > 0 ? { qty, price, stop: price - dist, tp: Infinity } : null;
  }
  order(eq, cash, price, atr) {
    const c = this.cfg;
    if (this.halted || eq < this.dayStart * (1 - c.dailyLoss)) return null;
    const dist = atr * c.atrMult;
    if (dist <= 0 || dist >= price) return null;
    const qty = Math.min(eq * c.risk / dist, eq * c.maxPos / price, cash / (price * (1 + c.fee + c.slippage)));
    return qty > 0 ? { qty, price, stop: price - dist, tp: price + dist * c.rr } : null;
  }
}

// ---------- 8) Execution (ورقي) ----------
class Exec {
  constructor(cfg) { this.cfg = cfg; this.cash = cfg.cash; this.pos = null; this.trades = []; }
  equity(p) { return this.cash + (this.pos ? this.pos.qty * p : 0); }
  open(o, ts) {
    const c = this.cfg, fill = o.price * (1 + c.slippage);
    this.cash -= o.qty * fill * (1 + c.fee);
    this.pos = { qty: o.qty, entry: fill, stop: o.stop, tp: c.trail || c.mode === "trend" ? Infinity : o.tp, ts, dist: o.price - o.stop, hh: fill };
  }
  close(price, ts, reason) {
    const c = this.cfg, p = this.pos, fill = price * (1 - c.slippage);
    const got = p.qty * fill * (1 - c.fee), pnl = got - p.qty * p.entry * (1 + c.fee);
    this.cash += got;
    this.trades.push({ ts, entry: p.entry, exit: fill, qty: p.qty, pnl, reason });
    this.pos = null;
  }
  checkExits(k) {
    const p = this.pos; if (!p) return;
    if (k.l <= p.stop) this.close(Math.min(p.stop, k.o), k.ts, "وقف الخسارة");
    else if (k.h >= p.tp) this.close(Math.max(p.tp, k.o), k.ts, "جني الأرباح");
    else if (this.cfg.mode === "trend") { p.hh = Math.max(p.hh, k.h); p.stop = Math.max(p.stop, p.hh - p.dist); }   // وقف متحرك من القمة
    else if (this.cfg.trail && k.h >= p.entry + p.dist) p.stop = Math.max(p.stop, k.h - p.dist);   // وقف متحرك بعد ربح 1R
  }
}

// ---------- المنسّق ----------
class Bot {
  constructor(cfg) { this.cfg = cfg; this.risk = new Risk(cfg); this.ex = new Exec(cfg); this.curve = []; this.last = null; this.sentiment = null; }
  analyze(hist) {
    const w = hist.slice(-this.cfg.window);
    const signals = [trendAgent(w), momentumAgent(w), meanRevAgent(w), sentimentAgent(w, this.cfg.useSentiment ? this.sentiment : null)];
    let decision = strategist(this.cfg, signals, !!this.ex.pos);
    if (this.cfg.mode === "trend") {
      const cl = hist.slice(-300).map(x => x.c), px = cl[cl.length - 1];
      const e200 = ind.ema(cl, 200).at(-1), e20 = ind.ema(cl, 20).at(-1), e50 = ind.ema(cl, 50).at(-1);
      const up = px > e200 && e20 > e50, inPos = !!this.ex.pos;
      decision = { action: !inPos && up ? "buy" : inPos && px < e200 ? "sell" : "hold", score: up ? 1 : px < e200 ? -1 : 0 };
    }
    return { signals, decision };
  }
  step(hist) {
    const k = hist[hist.length - 1];
    this.ex.checkExits(k);
    const r = this.analyze(hist);
    const eq = this.ex.equity(k.c);
    this.risk.update(eq, k.ts);
    this.curve.push(eq);
    if (r.decision.action === "buy" && this.cfg.trendFilter && this.cfg.mode !== "trend") {
      const e = ind.ema(hist.slice(-300).map(x => x.c), 200).at(-1);
      if (k.c < e) r.decision = { ...r.decision, action: "hold" };   // فلتر الاتجاه
    }
    if (r.decision.action === "sell" && this.ex.pos) this.ex.close(k.c, k.ts, "إشارة خروج");
    else if (r.decision.action === "buy" && !this.ex.pos) {
      const atr = (r.signals.find(s => s.meta.atr) || { meta: { atr: 0 } }).meta.atr;
      const o = this.cfg.mode === "trend" ? this.risk.orderTrend(eq, this.ex.cash, k.c, atr) : this.risk.order(eq, this.ex.cash, k.c, atr);
      if (o) this.ex.open(o, k.ts);
    }
    this.last = r;
    return r;
  }
}

function backtest(cfg, data) {
  const bot = new Bot(cfg), warm = cfg.trendFilter ? 210 : 80;
  for (let i = warm; i < data.length; i++) bot.step(data.slice(0, i + 1));
  if (bot.ex.pos) bot.ex.close(data.at(-1).c, data.at(-1).ts, "نهاية الاختبار");
  const T = bot.ex.trades, wins = T.filter(t => t.pnl > 0), loss = T.filter(t => t.pnl <= 0);
  let peak = bot.curve[0], mdd = 0;
  for (const e of bot.curve) { peak = Math.max(peak, e); mdd = Math.max(mdd, 1 - e / peak); }
  const sum = a => a.reduce((x, y) => x + y, 0);
  return {
    final: bot.ex.cash, ret: bot.ex.cash / cfg.cash - 1, bh: data.at(-1).c / data[warm].c - 1, mdd,
    trades: T.length, win: T.length ? wins.length / T.length : 0,
    pf: loss.length && sum(loss.map(t => -t.pnl)) ? sum(wins.map(t => t.pnl)) / sum(loss.map(t => -t.pnl)) : null,
    curve: bot.curve, halted: bot.risk.halted, list: T,
  };
}

if (typeof module !== "undefined") module.exports = { DEFAULTS, Bot, backtest, syntheticData, ind };

// ===================== تشغيل الخادم (ورقي) + تيليغرام =====================
if (typeof require !== "undefined" && require.main === module) {
  const fs = require("fs");
  const SYMBOL = process.env.SYMBOL || "BTCUSDT", TF = process.env.TF || "4h", CASH = +(process.env.CASH || 1000);
  const FILE = "state.json";
  let S = {};
  const fm = n => Number(n).toLocaleString("en-US", { maximumFractionDigits: 2 });

  async function tg(text) {
    const token = process.env.TELEGRAM_TOKEN;
    if (!token) { console.log("[telegram]", text); return; }
    let chat = process.env.TELEGRAM_CHAT_ID || S.chat;
    if (!chat) {
      const r = await (await fetch(`https://api.telegram.org/bot${token}/getUpdates`)).json();
      chat = (r.result || []).map(u => u.message && u.message.chat && u.message.chat.id).filter(Boolean).pop();
      if (chat) S.chat = chat;
    }
    if (!chat) { console.log("لا يوجد chat id: أرسل /start لبوت تيليغرام ثم أعد التشغيل"); return; }
    await fetch(`https://api.telegram.org/bot${token}/sendMessage`, { method: "POST", headers: { "content-type": "application/json" }, body: JSON.stringify({ chat_id: chat, text }) });
  }

  (async () => {
    const cfg = { ...DEFAULTS, symbol: SYMBOL, timeframe: TF, cash: CASH, source: "binance" };
    const bot = new Bot(cfg);
    if (fs.existsSync(FILE)) S = JSON.parse(fs.readFileSync(FILE, "utf8"));
    const data = await binanceData(SYMBOL, TF, 400);
    const last = data[data.length - 1];
    const save = () => fs.writeFileSync(FILE, JSON.stringify(S, null, 1));

    if (!S.lastTs) {
      S.lastTs = last.ts; S.cash = CASH; S.pos = null; S.trades = []; S.risk = {};
      await tg(`✅ بدأ البوت (تداول ورقي)\n${SYMBOL} · ${TF} · نمط تتبع الاتجاه\nالرصيد الابتدائي: ${fm(CASH)}\nسأخبرك عند كل صفقة، وبملخص يومي.`);
      save(); return;
    }
    // استعادة الحالة
    bot.ex.cash = S.cash; bot.ex.trades = S.trades || [];
    bot.ex.pos = S.pos ? { ...S.pos, tp: S.pos.tp == null ? Infinity : S.pos.tp } : null;
    Object.assign(bot.risk, S.risk || {});
    if (S.risk && S.risk.peak == null) bot.risk.peak = CASH;

    for (const c of data.filter(x => x.ts > S.lastTs)) {
      const hist = data.slice(0, data.indexOf(c) + 1), nT = bot.ex.trades.length, had = !!bot.ex.pos;
      bot.step(hist);
      for (const t of bot.ex.trades.slice(nT))
        await tg(`${t.pnl >= 0 ? "🟢" : "🔴"} إغلاق صفقة (${t.reason})\nدخول ${fm(t.entry)} ← خروج ${fm(t.exit)}\nالربح/الخسارة: ${t.pnl >= 0 ? "+" : ""}${fm(t.pnl)}`);
      if (bot.ex.pos && (!had || bot.ex.trades.length > nT)) {
        const p = bot.ex.pos;
        await tg(`📈 فتح صفقة شراء (ورقي)\nالسعر ${fm(p.entry)}\nالكمية ${p.qty.toFixed(5)}\nالوقف المبدئي ${fm(p.stop)}`);
      }
      S.lastTs = c.ts;
    }
    if (bot.risk.halted && !S.haltNotified) { S.haltNotified = true; await tg("⛔ تفعّل قاطع الأمان (تراجع 30%). توقف البوت عن فتح صفقات جديدة."); }

    const eq = bot.ex.equity(last.c), today = new Date().toISOString().slice(0, 10);
    if (new Date().getUTCHours() >= 5 && S.summaryDay !== today) {
      S.summaryDay = today;
      const p = bot.ex.pos;
      await tg(`📊 ملخص ${today}\nسعر ${SYMBOL}: ${fm(last.c)}\nالرصيد: ${fm(eq)} (${((eq / CASH - 1) * 100).toFixed(2)}%)\nالصفقات المغلقة: ${bot.ex.trades.length}\nالمركز: ${p ? `مفتوح من ${fm(p.entry)} (وقف ${fm(p.stop)})` : "لا يوجد"}`);
    }
    S.cash = bot.ex.cash; S.pos = bot.ex.pos; S.trades = bot.ex.trades;
    S.risk = { peak: bot.risk.peak, day: bot.risk.day, dayStart: bot.risk.dayStart, halted: bot.risk.halted, dd: bot.risk.dd };
    save();
    console.log("ok", new Date().toISOString(), "equity", eq.toFixed(2), "lastTs", S.lastTs);
  })().catch(e => { console.error(e); process.exit(1); });
}
