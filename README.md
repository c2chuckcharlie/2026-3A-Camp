import { useState, useEffect } from "react";

// ── SDG DATA ───────────────────────────────────────────────────────────────────
const SDGs = [
  { id: 1,  color: "#E5243B", en: "No Poverty",                   zh: "終結貧窮",             env: "Urban Communities / Rural Settlements" },
  { id: 2,  color: "#DDA63A", en: "Zero Hunger",                  zh: "消除飢餓",             env: "Agriculture / Farming Area" },
  { id: 3,  color: "#4C9F38", en: "Good Health & Well-being",     zh: "健康與福祉",           env: "Urban / Rural Health Communities" },
  { id: 4,  color: "#C5192D", en: "Quality Education",            zh: "優質教育",             env: "Schools / Community Centers" },
  { id: 5,  color: "#FF3A21", en: "Gender Equality",              zh: "性別平權",             env: "Communities / Urban Environments" },
  { id: 6,  color: "#26BDE2", en: "Clean Water & Sanitation",     zh: "淨水及衛生",           env: "Watershed / River Basin / Rural Area" },
  { id: 7,  color: "#FCC30B", en: "Affordable Clean Energy",      zh: "可負擔的潔淨能源",     env: "Renewable Energy Sites / Off-grid Communities" },
  { id: 8,  color: "#A21942", en: "Decent Work & Growth",         zh: "合適的工作及經濟成長", env: "Urban Business Districts / Industrial Areas" },
  { id: 9,  color: "#FD6925", en: "Industry & Innovation",        zh: "工業化、創新及基礎建設", env: "Industrial Zone / Smart City" },
  { id: 10, color: "#DD1367", en: "Reduced Inequality",           zh: "減少不平等",           env: "Urban / Suburban Communities" },
  { id: 11, color: "#FD9D24", en: "Sustainable Cities",           zh: "永續城鄉",             env: "Urban City Environment" },
  { id: 12, color: "#BF8B2E", en: "Responsible Consumption",      zh: "責任消費及生產",       env: "Consumer Markets / Waste Management Sites" },
  { id: 13, color: "#3F7E44", en: "Climate Action",               zh: "氣候行動",             env: "Coastal Area / Forests / Urban Environment" },
  { id: 14, color: "#0A97D9", en: "Life Below Water",             zh: "保育海洋生態",         env: "Ocean / Coastal Area / Coral Reef Zone" },
  { id: 15, color: "#56C02B", en: "Life on Land",                 zh: "保育陸域生態",         env: "Forest / Wildlife Area / National Park" },
  { id: 16, color: "#00689D", en: "Peace & Justice",              zh: "和平、正義及健全制度", env: "Civic Centers / Government Areas" },
  { id: 17, color: "#19486A", en: "Partnerships",                 zh: "多元夥伴關係",         env: "Global / Multi-city Networks" },
];

const STEPS = [
  { key: 1, en: "SDG Research",       zh: "SDG 研究",       icon: "🌍" },
  { key: 2, en: "Impact Metrics",     zh: "影響力指標",     icon: "📊" },
  { key: 3, en: "Innovation Ideas",   zh: "創新解決方案",   icon: "💡" },
  { key: 4, en: "User Story",         zh: "使用者故事",     icon: "👤" },
  { key: 5, en: "Elevator Pitch",     zh: "電梯簡報",       icon: "🎤" },
  { key: 6, en: "Movie Script",       zh: "短片腳本設計",   icon: "🎬" },
  { key: 7, en: "Video Production",   zh: "影片製作指南",   icon: "📹" },
  { key: 8, en: "Publish Video",      zh: "影片發布",       icon: "📺" },
  { key: 9, en: "Final Presentation", zh: "最終成果展示",   icon: "🏆" },
];

// ── AI ─────────────────────────────────────────────────────────────────────────
async function callClaude(sys, user) {
  const r = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ model: "claude-sonnet-4-20250514", max_tokens: 1000, system: sys, messages: [{ role: "user", content: user }] }),
  });
  const d = await r.json();
  return d.content?.map(b => b.text || "").join("") || "";
}
async function callJSON(sys, user) {
  const text = await callClaude(sys, user);
  try { const m = text.match(/[\[{][\s\S]*[\]}]/); return JSON.parse(m ? m[0] : text.trim()); }
  catch { return null; }
}

// ── STEP COMPLETE CHECK ────────────────────────────────────────────────────────
function stepDone(key, data) {
  if (key === 1) return !!(data.s1.sdgId && data.s1.problem.trim());
  if (key === 2) return data.s2.indicators.some(i => i.metric.trim());
  if (key === 3) return !!data.s3.selected.trim();
  if (key === 4) return !!(data.s4.targetUser.trim() && data.s4.solution.trim());
  if (key === 5) return !!data.s5.for.trim();
  if (key === 6) return data.s6.scenes.some(s => s.description.trim());
  return true;
}

// ── TINY UI ATOMS ──────────────────────────────────────────────────────────────
const Spin = () => (
  <svg className="animate-spin" width={16} height={16} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2} strokeLinecap="round"><path d="M21 12a9 9 0 11-6.219-8.56"/></svg>
);
const ChevR = () => <svg width={18} height={18} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2.5} strokeLinecap="round"><path d="M9 18l6-6-6-6"/></svg>;
const ChevL = () => <svg width={18} height={18} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2.5} strokeLinecap="round"><path d="M15 18l-6-6 6-6"/></svg>;
const TrashI = () => <svg width={15} height={15} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2} strokeLinecap="round"><path d="M3 6h18M8 6V4h8v2M19 6l-1 14H6L5 6"/></svg>;
const PlusI  = () => <svg width={14} height={14} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2.5} strokeLinecap="round"><path d="M12 5v14M5 12h14"/></svg>;
const DlI    = () => <svg width={18} height={18} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2} strokeLinecap="round"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4M7 10l5 5 5-5M12 15V3"/></svg>;
const CopyI  = () => <svg width={13} height={13} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2} strokeLinecap="round"><path d="M8 4H6a2 2 0 00-2 2v14a2 2 0 002 2h12a2 2 0 002-2V6a2 2 0 00-2-2h-2M8 4a2 2 0 012-2h4a2 2 0 012 2M8 4h8"/></svg>;
const LockI  = () => <svg width={12} height={12} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2} strokeLinecap="round"><path d="M17 11H7a2 2 0 00-2 2v6a2 2 0 002 2h10a2 2 0 002-2v-6a2 2 0 00-2-2zM12 17a1 1 0 100-2 1 1 0 000 2zM8 11V7a4 4 0 018 0v4"/></svg>;
const StarI  = () => <svg width={14} height={14} viewBox="0 0 24 24" fill="currentColor" className="text-yellow-400"><path d="M9.813 15.904L9 18.75l-.813-2.846a4.5 4.5 0 00-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 003.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 003.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 00-3.09 3.09zM18.259 8.715L18 9.75l-.259-1.035a3.375 3.375 0 00-2.455-2.456L14.25 6l1.036-.259a3.375 3.375 0 002.455-2.456L18 2.25l.259 1.035a3.375 3.375 0 002.456 2.456L21.75 6l-1.035.259a3.375 3.375 0 00-2.456 2.456z"/></svg>;
const MsgI   = () => <svg width={16} height={16} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={2} strokeLinecap="round"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2v10z"/></svg>;
const PlayI  = () => <svg width={36} height={36} viewBox="0 0 24 24" fill="currentColor"><path d="M5 3l14 9-14 9V3z"/></svg>;

const Btn = ({ ch, onClick, disabled, color = "blue", size = "md", cls = "" }) => {
  const sz = { lg: "px-6 py-3 text-base", md: "px-4 py-2.5 text-sm", sm: "px-3 py-1.5 text-xs" }[size];
  const cl = {
    blue:   "bg-blue-500 hover:bg-blue-600 text-white shadow-md shadow-blue-200/60",
    green:  "bg-green-500 hover:bg-green-600 text-white shadow-md shadow-green-200/60",
    orange: "bg-orange-500 hover:bg-orange-600 text-white shadow-md shadow-orange-200/60",
    gray:   "bg-gray-100 hover:bg-gray-200 text-gray-700 border border-gray-200",
    white:  "bg-white hover:bg-gray-50 text-gray-700 border-2 border-gray-200",
  }[color];
  return (
    <button onClick={onClick} disabled={disabled}
      className={`inline-flex items-center gap-2 font-bold rounded-xl transition-all duration-200 disabled:opacity-40 disabled:cursor-not-allowed ${sz} ${cl} ${cls}`}>
      {ch}
    </button>
  );
};

const Card = ({ ch, cls = "" }) => (
  <div className={`bg-white rounded-2xl shadow-md border border-gray-100 p-5 md:p-6 ${cls}`}>{ch}</div>
);

const TA = ({ value, onChange, placeholder, rows = 4, cls = "" }) => (
  <textarea value={value} onChange={onChange} placeholder={placeholder} rows={rows}
    className={`w-full border-2 border-gray-200 rounded-xl p-3 text-gray-800 placeholder-gray-400 text-base focus:outline-none focus:border-blue-400 resize-none transition-colors bg-white ${cls}`}/>
);

const IN = ({ value, onChange, placeholder, cls = "" }) => (
  <input type="text" value={value} onChange={onChange} placeholder={placeholder}
    className={`w-full border-2 border-gray-200 rounded-xl p-3 text-gray-800 placeholder-gray-400 text-base focus:outline-none focus:border-blue-400 transition-colors bg-white ${cls}`}/>
);

const Lbl = ({ ch }) => <label className="block text-sm font-bold text-gray-500 uppercase tracking-wider mb-1.5">{ch}</label>;

const SynthBox = ({ label, value, onChange, placeholder, rows = 5, color = "blue" }) => {
  const bg = { blue: "bg-blue-50 border-blue-300", green: "bg-green-50 border-green-300", purple: "bg-purple-50 border-purple-300", orange: "bg-orange-50 border-orange-300", pink: "bg-pink-50 border-pink-300" }[color];
  return (
    <div className={`rounded-2xl border-2 p-4 ${bg}`}>
      <div className="flex flex-wrap items-center gap-2 mb-2">
        <StarI/><span className="text-sm font-bold text-gray-700">{label}</span>
        <span className="ml-auto text-xs text-gray-400 italic">Auto-compiled · Editable / 自動彙整 · 可編輯</span>
      </div>
      <TA value={value} onChange={onChange} placeholder={placeholder} rows={rows} cls="!border-gray-200 focus:!border-blue-400"/>
    </div>
  );
};

const Toast = ({ msg }) => msg ? (
  <div className="fixed bottom-6 left-1/2 -translate-x-1/2 bg-gray-900 text-white px-6 py-3 rounded-2xl text-sm font-bold shadow-2xl z-50">{msg}</div>
) : null;

// ── EXPORT PDF ─────────────────────────────────────────────────────────────────
function buildPDF(team, data, lang, sdg) {
  const ytUrl = (() => { const m = data.s8.videoUrl.match(/(?:youtu\.be\/|watch\?v=|embed\/)([^#&?]{11})/); return m ? `https://www.youtube.com/embed/${m[1]}` : null; })();
  const sdgLabel = sdg ? `SDG ${sdg.id}: ${lang==="zh"?sdg.zh:sdg.en}` : "—";
  const indRows = data.s2.indicators.map(i => `<tr><td style="padding:6px 10px;border:1px solid #e5e7eb;color:#6b7280;font-size:13px">${i.cat}</td><td style="padding:6px 10px;border:1px solid #e5e7eb;font-size:13px">${i.metric}</td><td style="padding:6px 10px;border:1px solid #e5e7eb;font-size:13px">${i.value}</td></tr>`).join("");
  const scenes = data.s6.scenes.map((s,i) => `<div style="margin-bottom:14px;padding:12px;background:#f9fafb;border-radius:8px;border-left:3px solid #8b5cf6"><strong style="color:#5b21b6">Scene ${i+1}: ${s.title}</strong><p style="margin:4px 0 0;color:#374151;font-size:13px">${s.description}</p><p style="margin:4px 0 0;color:#6b7280;font-size:13px;font-style:italic">Narration: ${s.narration}</p></div>`).join("");
  const html = `<!DOCTYPE html><html><head><meta charset="UTF-8"/><title>${team.name||"SDG Innovation"} — Final Report</title>
  <style>*{box-sizing:border-box}body{font-family:system-ui,sans-serif;margin:0;padding:32px;color:#1f2937;line-height:1.6;background:#fff}
  .header{background:linear-gradient(135deg,#2563eb,#16a34a);color:#fff;padding:24px 32px;border-radius:12px;margin-bottom:24px;text-align:center}
  .header h1{margin:0 0 4px;font-size:26px}.header p{margin:0;opacity:.9;font-size:14px}
  h2{font-size:18px;color:#1d4ed8;margin:24px 0 8px;border-bottom:2px solid #dbeafe;padding-bottom:6px}
  .box{background:#f0fdf4;border-left:4px solid #10b981;padding:12px 16px;border-radius:0 8px 8px 0;margin:8px 0;font-size:14px;white-space:pre-wrap}
  .box-blue{background:#eff6ff;border-left-color:#3b82f6}.box-purple{background:#faf5ff;border-left-color:#8b5cf6}.box-orange{background:#fff7ed;border-left-color:#f97316}
  table{width:100%;border-collapse:collapse;margin:8px 0}td,th{padding:8px 12px;border:1px solid #e5e7eb;text-align:left;font-size:13px}th{background:#f3f4f6;font-weight:700}
  .meta{color:#6b7280;font-size:13px;margin-bottom:4px}a{color:#2563eb}
  @media print{body{padding:12px}.header{border-radius:0}}</style></head><body>
  <div class="header"><h1>🏆 ${team.name||"SDG Innovation Project"}</h1><p>${data.s3.selected?data.s3.selected.split("\n")[0].replace(/^Idea \d+:\s*/,""):"Innovation Concept"}</p></div>
  <p class="meta">📚 <strong>${team.school||""}</strong> &nbsp;|&nbsp; 👥 ${team.members||""} &nbsp;|&nbsp; 🌍 ${team.city||""}, ${team.country||""} &nbsp;|&nbsp; 👩‍🏫 ${team.instructor||""} &nbsp;|&nbsp; 📅 ${new Date().toLocaleDateString()}</p>
  <h2>1. 🌍 SDG Research / SDG 研究</h2><p><strong>SDG:</strong> ${sdgLabel}</p><div class="box">${data.s1.synthesis||data.s1.problem||"—"}</div>
  <h2>2. 📊 Impact Indicators / 影響力指標</h2><table><thead><tr><th>Category</th><th>Metric</th><th>Target Value</th></tr></thead><tbody>${indRows||"<tr><td colspan='3'>—</td></tr>"}</tbody></table>
  <h2>3. 💡 Innovation Ideas / 創新解決方案</h2><p style="font-size:13px;color:#6b7280"><strong>Environment:</strong> ${data.s3.environment}</p><div class="box">${data.s3.selected||"—"}</div>
  <h2>4. 👤 User Story / 使用者故事</h2><div class="box box-blue">${data.s4.synthesis||"—"}</div>
  <h2>5. 🎤 Elevator Pitch / 電梯簡報</h2><div class="box box-orange">${data.s5.synthesis||"—"}</div>
  <h2>6. 🎬 Movie Script / 短片腳本</h2>${scenes||"<p>—</p>"}
  <h2>7. 📹 Video Production Notes / 影片製作筆記</h2><div class="box box-purple">${data.s7.synthesis||data.s7.notes||"—"}</div>
  <h2>8. 📺 Final Video / 最終影片</h2><p>${data.s8.videoUrl?`<a href="${data.s8.videoUrl}">${data.s8.videoUrl}</a>`:"—"}</p>
  </body></html>`;
  const blob = new Blob([html], { type: "text/html" });
  const url  = URL.createObjectURL(blob);
  const a    = document.createElement("a");
  a.href = url; a.download = `${team.name||"SDG_Innovation"}_Final_Report.html`; a.click();
  URL.revokeObjectURL(url);
}

// ══════════════════════════════════════════════════════════════════════════════
export default function App() {
  const [lang, setLang]       = useState("en");
  const [screen, setScreen]   = useState("landing");
  const [mode, setMode]       = useState("student");
  const [step, setStep]       = useState(1);
  const [maxStep, setMaxStep] = useState(1);
  const [loading, setLoading] = useState(false);
  const [toast, setToast]     = useState(null);
  const [feedback, setFeedback] = useState("");
  const [copied, setCopied]   = useState(false);
  const [team, setTeam] = useState({ name: "", school: "", members: "", country: "", city: "", instructor: "" });

  const [data, setData] = useState({
    s1: { sdgId: null, problem: "", why: "", synthesis: "" },
    s2: { indicators: [{ cat: "Economic", metric: "", value: "" }, { cat: "Social", metric: "", value: "" }, { cat: "Environmental", metric: "", value: "" }] },
    s3: { environment: "", ideas: [], selected: "", synthesis: "" },
    s4: { targetUser: "", problem: "", solution: "", valueProp: "", impact: "", synthesis: "" },
    s5: { for: "", who: "", is: "", that: "", unlike: "", better: "", synthesis: "" },
    s6: { scenes: [
      { title: "Scene 1 – Hook / Introduction (0-7s)",   description: "", visual: "", narration: "" },
      { title: "Scene 2 – SDG Problem (7-20s)",           description: "", visual: "", narration: "" },
      { title: "Scene 3 – Tech Solution (20-45s)",        description: "", visual: "", narration: "" },
      { title: "Scene 4 – Future Vision (45-60s)",        description: "", visual: "", narration: "" },
    ], synthesis: "" },
    s7: { prompt: "", notes: "", synthesis: "" },
    s8: { videoUrl: "" },
  });

  const t   = (en, zh) => lang === "zh" ? zh : en;
  const sdg = SDGs.find(s => s.id === data.s1.sdgId);
  const upd = (sec, field, val) => setData(p => ({ ...p, [sec]: { ...p[sec], [field]: val } }));
  const showToast = (m) => { setToast(m); setTimeout(() => setToast(null), 3000); };

  // Auto-fill environment from SDG
  useEffect(() => {
    if (data.s1.sdgId) {
      const found = SDGs.find(s => s.id === data.s1.sdgId);
      if (found) upd("s3", "environment", found.env);
    }
  }, [data.s1.sdgId]);

  // Auto-synthesis s1
  useEffect(() => {
    if (data.s1.problem || data.s1.why) {
      upd("s1", "synthesis", `SDG ${data.s1.sdgId||"—"} — ${sdg ? (lang==="zh"?sdg.zh:sdg.en) : ""}\n\n${t("Problem","問題")}:\n${data.s1.problem}\n\n${t("Why It Matters","為什麼重要")}:\n${data.s1.why}`);
    }
  }, [data.s1.problem, data.s1.why, data.s1.sdgId, lang]);

  // Auto-synthesis s4
  useEffect(() => {
    if (data.s4.targetUser || data.s4.solution) {
      upd("s4", "synthesis", lang==="zh"
        ? `作為 ${data.s4.targetUser||"___"}，面臨 ${data.s4.problem||"___"}。\n透過 ${data.s4.solution||"___"}，可帶來 ${data.s4.valueProp||"___"}，最終實現 ${data.s4.impact||"___"}。`
        : `As a ${data.s4.targetUser||"___"}, I face ${data.s4.problem||"___"}.\nUsing ${data.s4.solution||"___"}, it provides ${data.s4.valueProp||"___"}, leading to ${data.s4.impact||"___"}.`);
    }
  }, [data.s4.targetUser, data.s4.problem, data.s4.solution, data.s4.valueProp, data.s4.impact, lang]);

  // Auto-synthesis s5
  useEffect(() => {
    if (data.s5.for || data.s5.is) {
      upd("s5", "synthesis", `For ${data.s5.for||"___"}, who ${data.s5.who||"___"}, our product is ${data.s5.is||"___"} that ${data.s5.that||"___"}. Unlike ${data.s5.unlike||"___"}, our product ${data.s5.better||"___"}.`);
    }
  }, [data.s5.for, data.s5.who, data.s5.is, data.s5.that, data.s5.unlike, data.s5.better]);

  // Auto-synthesis s6
  useEffect(() => {
    if (data.s6.scenes.some(s => s.description)) {
      upd("s6", "synthesis", data.s6.scenes.map((s,i) =>
        `[${t("Scene","場景")} ${i+1}] ${s.title}\n${t("Desc","描述")}: ${s.description}\n${t("Visual","視覺")}: ${s.visual}\n${t("Narration","旁白")}: ${s.narration}`).join("\n\n"));
    }
  }, [data.s6.scenes, lang]);

  // Auto-synthesis s7
  useEffect(() => {
    if (data.s7.prompt || data.s7.notes) {
      upd("s7", "synthesis", `${t("AI Video Prompt","AI影片提示詞")}:\n${data.s7.prompt}\n\n${t("Production Notes","製作筆記")}:\n${data.s7.notes}`);
    }
  }, [data.s7.prompt, data.s7.notes, lang]);

  const goStep = (s) => { setStep(s); if (s > maxStep) setMaxStep(s); window.scrollTo(0,0); };
  const handleNext = () => {
    if (!stepDone(step, data)) { showToast(t("Please fill in the required fields first ✏️","請先填寫必填欄位 ✏️")); return; }
    if (step < 9) goStep(step + 1);
  };

  // AI GENERATORS
  const genImpact = async () => {
    if (!data.s1.sdgId) return showToast(t("Please select an SDG first","請先選擇一項 SDG"));
    setLoading(true);
    const r = await callJSON("Return ONLY valid JSON array, no markdown.", `Generate 6 measurable impact indicators for a drone+AI project addressing SDG ${sdg.en}. Problem: ${data.s1.problem}. Return: [{cat:"Economic"|"Social"|"Environmental", metric:"string", value:"string"}]`);
    if (r) upd("s2","indicators",r); else showToast("Retry — parse error");
    setLoading(false);
  };

  const genIdeas = async () => {
    if (!data.s1.sdgId) return showToast(t("Please select an SDG first","請先選擇一項 SDG"));
    setLoading(true);
    const r = await callJSON("Return ONLY valid JSON array, no markdown.", `Generate 5 creative drone+AI innovation ideas for SDG ${sdg.en}. Environment: ${data.s3.environment}. Problem: ${data.s1.problem}. Return: [{name:"string", description:"2-3 sentences"}]`);
    if (r && r.length) {
      upd("s3","ideas", r);
      upd("s3","selected", r.map((idea,i) => `Idea ${i+1}: ${idea.name}\n${idea.description}`).join("\n\n"));
    } else showToast("Retry — parse error");
    setLoading(false);
  };

  const genUserStory = async () => {
    if (!data.s3.selected) return showToast(t("Please enter an idea first","請先輸入創新方案"));
    setLoading(true);
    const r = await callJSON("Return ONLY valid JSON object, no markdown.", `User story for: "${data.s3.selected.slice(0,200)}". SDG: ${sdg?.en}. Return: {targetUser:"string", problem:"string", solution:"string", valueProp:"string", impact:"string"}`);
    if (r) setData(p => ({ ...p, s4: { ...p.s4, ...r } })); else showToast("Retry");
    setLoading(false);
  };

  const genPitch = async () => {
    if (!data.s3.selected) return showToast(t("Please enter an idea first","請先輸入創新方案"));
    setLoading(true);
    const r = await callJSON("Return ONLY valid JSON object, no markdown.", `Elevator pitch for: "${data.s3.selected.slice(0,200)}". User: ${data.s4.targetUser}. Return: {for:"string", who:"string", is:"string", that:"string", unlike:"string", better:"string"}`);
    if (r) setData(p => ({ ...p, s5: { ...p.s5, ...r } })); else showToast("Retry");
    setLoading(false);
  };

  const genStoryboard = async () => {
    if (!data.s3.selected) return showToast(t("Please enter an idea first","請先輸入創新方案"));
    setLoading(true);
    const r = await callJSON("Return ONLY valid JSON array of exactly 4 objects, no markdown.", `4-scene storyboard for: "${data.s3.selected.slice(0,200)}". Pitch: ${data.s5.synthesis.slice(0,200)}. Return [{title:"string",description:"string",visual:"string",narration:"string"}]`);
    if (r && r.length >= 4) upd("s6","scenes",r); else showToast("Retry");
    setLoading(false);
  };

  const genMoviePrompt = async () => {
    if (!data.s3.selected) return showToast(t("Please enter an idea first","請先輸入創新方案"));
    setLoading(true);
    const r = await callClaude("You are a creative director. Write a detailed CapCut AI video prompt only.", `Idea: "${data.s3.selected.slice(0,200)}". User: ${data.s4.targetUser}. Problem: ${data.s4.problem}. Solution: ${data.s4.solution}. Include: concept, scenes, visual style, narration tone, music style.`);
    upd("s7","prompt",r);
    setLoading(false);
  };

  const getYT = (url) => { const m = url.match(/(?:youtu\.be\/|watch\?v=|embed\/)([^#&?]{11})/); return m ? `https://www.youtube.com/embed/${m[1]}` : null; };
  const pct = Math.round((STEPS.filter(s => stepDone(s.key, data)).length / 9) * 100);

  // ── STEP RENDERS ────────────────────────────────────────────────────────────

  const Step1 = () => (
    <div className="space-y-5">
      <Card ch={<>
        <h3 className="text-lg font-black text-gray-800 mb-1">🌍 {t("Select Your SDG","選擇您的 SDG")}</h3>
        <p className="text-gray-500 text-sm mb-4">{t("Choose one of the 17 UN Sustainable Development Goals","選擇 17 項聯合國永續發展目標之一")}</p>
        <div className="grid grid-cols-4 sm:grid-cols-6 lg:grid-cols-9 gap-1.5">
          {SDGs.map(s => (
            <button key={s.id} onClick={() => upd("s1","sdgId",s.id)} title={lang==="zh"?s.zh:s.en}
              className="relative flex flex-col items-center p-1.5 rounded-xl border-2 transition-all hover:scale-105"
              style={{ borderColor: data.s1.sdgId===s.id ? s.color : "#e5e7eb", background: data.s1.sdgId===s.id ? `${s.color}22` : "#fff" }}>
              <span className="text-base font-black" style={{color:s.color}}>{s.id}</span>
              <span className="text-[9px] text-center leading-tight text-gray-500 line-clamp-2">{lang==="zh"?s.zh:s.en}</span>
              {data.s1.sdgId===s.id && <span className="absolute -top-1 -right-1 w-4 h-4 rounded-full text-white text-[9px] flex items-center justify-center" style={{background:s.color}}>✓</span>}
            </button>
          ))}
        </div>
        {sdg && <div className="mt-4 flex items-center gap-2 px-4 py-2.5 rounded-xl text-white font-bold text-sm" style={{background:sdg.color}}>✓ SDG {sdg.id}: {lang==="zh"?sdg.zh:sdg.en}</div>}
      </>}/>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-5">
        <Card ch={<>
          <Lbl ch={t("Problem Description / 問題描述","問題描述")}/>
          <TA value={data.s1.problem} onChange={e=>upd("s1","problem",e.target.value)} placeholder={t("Describe the SDG problem your team wants to solve...","描述您的團隊想要解決的SDG問題...")} rows={4}/>
          <div className="mt-4">
            <Lbl ch={t("Why This SDG Matters / 為什麼選擇此SDG","為什麼選擇此SDG")}/>
            <TA value={data.s1.why} onChange={e=>upd("s1","why",e.target.value)} placeholder={t("Why is this important and urgent?","為什麼這很重要且緊迫？")} rows={3}/>
          </div>
        </>}/>
        <SynthBox label={t("Research Synthesis / 研究總結","研究總結")} value={data.s1.synthesis} onChange={e=>upd("s1","synthesis",e.target.value)} placeholder={t("Your research summary will auto-compile here...","您的研究摘要將自動彙整於此...")} rows={9} color="blue"/>
      </div>
    </div>
  );

  const Step2 = () => (
    <div className="space-y-5">
      <Card ch={<>
        <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h3 className="text-lg font-black text-gray-800">📊 {t("Impact Indicators Table","影響力指標表")}</h3>
            <p className="text-gray-500 text-sm">{t("Define measurable targets for your project","為您的專案定義可量化的目標")}</p>
          </div>
          <Btn ch={[loading?<Spin key="s"/>:<StarI key="i"/>, t("Generate with AI","AI 生成指標")]} onClick={genImpact} disabled={loading||!data.s1.sdgId} color="blue"/>
        </div>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead><tr className="bg-gray-50">
              <th className="text-left p-3 font-bold text-gray-600 w-36 rounded-l-xl">{t("Category","類別")}</th>
              <th className="text-left p-3 font-bold text-gray-600">{t("Metric","指標")}</th>
              <th className="text-left p-3 font-bold text-gray-600 w-36">{t("Target","目標值")}</th>
              <th className="p-3 w-10 rounded-r-xl"></th>
            </tr></thead>
            <tbody className="divide-y divide-gray-100">
              {data.s2.indicators.map((ind, i) => {
                const catCls = {Economic:"text-yellow-700 bg-yellow-50",Social:"text-orange-700 bg-orange-50",Environmental:"text-green-700 bg-green-50"}[ind.cat]||"";
                return (
                  <tr key={i} className="hover:bg-gray-50/70 transition-colors">
                    <td className="p-2"><select value={ind.cat} onChange={e=>{const a=[...data.s2.indicators];a[i]={...a[i],cat:e.target.value};upd("s2","indicators",a);}} className={`px-2 py-1.5 rounded-lg text-sm font-bold border-0 focus:outline-none ${catCls}`}>
                      <option value="Economic">Economic</option><option value="Social">Social</option><option value="Environmental">Environmental</option>
                    </select></td>
                    <td className="p-2"><IN value={ind.metric} onChange={e=>{const a=[...data.s2.indicators];a[i]={...a[i],metric:e.target.value};upd("s2","indicators",a);}} placeholder={t("e.g. Jobs created","例如：創造就業機會")} cls="!text-sm !py-2"/></td>
                    <td className="p-2"><IN value={ind.value} onChange={e=>{const a=[...data.s2.indicators];a[i]={...a[i],value:e.target.value};upd("s2","indicators",a);}} placeholder="e.g. 500" cls="!text-sm !py-2"/></td>
                    <td className="p-2 text-center"><button onClick={()=>upd("s2","indicators",data.s2.indicators.filter((_,j)=>j!==i))} className="text-gray-300 hover:text-red-400 transition-colors"><TrashI/></button></td>
                  </tr>
                );
              })}
            </tbody>
          </table>
        </div>
        <button onClick={()=>upd("s2","indicators",[...data.s2.indicators,{cat:"Social",metric:"",value:""}])} className="mt-3 flex items-center gap-1.5 text-sm text-blue-500 hover:text-blue-700 font-bold transition-colors"><PlusI/>{t("Add Indicator","新增指標")}</button>
      </>}/>
    </div>
  );

  const Step3 = () => (
    <div className="space-y-5">
      <Card ch={<>
        <h3 className="text-lg font-black text-gray-800 mb-1">💡 {t("Target Environment / 目標環境","目標環境")}</h3>
        <p className="text-sm text-gray-500 mb-3">{t("Auto-filled from your SDG selection — you can edit it freely","根據您的SDG選擇自動填充 — 您可以自由編輯")}</p>
        <IN value={data.s3.environment} onChange={e=>upd("s3","environment",e.target.value)} placeholder={t("e.g. Ocean / Coastal Area","例如：海洋/沿海地區")}/>
      </>}/>

      <Card ch={<>
        <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h3 className="text-lg font-black text-gray-800">{t("Innovation Ideas Generator","創新想法生成器")}</h3>
            <p className="text-sm text-gray-500">{t("AI generates ideas, then they auto-fill below for you to curate","AI生成想法，然後自動填入下方供您挑選")}</p>
          </div>
          <Btn ch={[loading?<Spin key="s"/>:<StarI key="i"/>, t("Generate 5 Ideas","生成 5 個想法")]} onClick={genIdeas} disabled={loading||!data.s1.sdgId} color="blue"/>
        </div>
        {data.s3.ideas.length > 0 && (
          <div className="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-4">
            {data.s3.ideas.map((idea, i) => (
              <div key={i} className="flex items-start gap-2 p-3 bg-blue-50 rounded-xl border border-blue-100">
                <span className="w-6 h-6 rounded-full bg-blue-500 text-white text-xs font-black flex items-center justify-center flex-shrink-0 mt-0.5">{i+1}</span>
                <div><p className="font-bold text-gray-800 text-sm leading-snug">{idea.name}</p><p className="text-gray-500 text-xs mt-0.5 leading-snug">{idea.description}</p></div>
              </div>
            ))}
          </div>
        )}
      </>}/>

      <SynthBox
        label={t("✏️ Selected Idea / Solution — Your Curated Final Ideas (Editable)","✏️ 選定的解決方案 — 您精選的最終想法（可編輯）")}
        value={data.s3.selected}
        onChange={e=>upd("s3","selected",e.target.value)}
        placeholder={t("Click 'Generate 5 Ideas' above — all ideas will fill here.\nDelete what you don't want, keep and edit what you like!\nOr type your own ideas directly.","點擊上方「生成 5 個想法」——所有想法將填入此處。\n刪除不需要的，保留並編輯您喜歡的！\n或直接輸入您自己的想法。")}
        rows={10} color="green"
      />
    </div>
  );

  const Step4 = () => (
    <div className="space-y-5">
      <Card ch={<>
        <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h3 className="text-lg font-black text-gray-800">👤 {t("User Story Builder","使用者故事建立")}</h3>
            <p className="text-sm text-gray-500">{t("Define who you are helping and the impact you will create","定義您要幫助的對象及影響")}</p>
          </div>
          <Btn ch={[loading?<Spin key="s"/>:<StarI key="i"/>, t("Generate with AI","AI 生成故事")]} onClick={genUserStory} disabled={loading||!data.s3.selected} color="blue"/>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          {[
            ["targetUser", t("Target User / 目標使用者","目標使用者"),     t("e.g. Small farmers in drought regions","例如：乾旱地區的小農")],
            ["problem",    t("Problem / Pain Point / 問題痛點","問題痛點"), t("What struggle do they face?","他們面臨什麼困難？")],
            ["solution",   t("Proposed Solution / 解決方案","解決方案"),   t("How does your innovation help?","您的創新如何幫助？")],
            ["valueProp",  t("Value Proposition / 價值主張","價值主張"),   t("What unique value does it deliver?","它提供哪些獨特價值？")],
            ["impact",     t("Expected Impact / 預期影響","預期影響"),     t("What measurable change?","有什麼可量化的改變？")],
          ].map(([f,lbl,ph]) => (
            <div key={f} className={f==="targetUser"?"md:col-span-2":""}>
              <Lbl ch={lbl}/><TA value={data.s4[f]} onChange={e=>upd("s4",f,e.target.value)} placeholder={ph} rows={f==="targetUser"?2:3}/>
            </div>
          ))}
        </div>
      </>}/>
      <SynthBox label={t("User Story Synthesis / 使用者故事總結 (Editable)","使用者故事總結（可編輯）")} value={data.s4.synthesis} onChange={e=>upd("s4","synthesis",e.target.value)} placeholder={t("Fill fields above — your story will auto-compile here","填寫上方欄位——您的故事將自動彙整於此")} rows={5} color="purple"/>
    </div>
  );

  const Step5 = () => (
    <div className="space-y-5">
      <Card ch={<>
        <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h3 className="text-lg font-black text-gray-800">🎤 {t("Elevator Pitch Template","電梯簡報模板")}</h3>
            <p className="text-sm text-gray-500">{t("Create a compelling 30-60 second pitch","創建引人入勝的30-60秒簡報")}</p>
          </div>
          <Btn ch={[loading?<Spin key="s"/>:<StarI key="i"/>, t("Generate with AI","AI 生成簡報")]} onClick={genPitch} disabled={loading||!data.s3.selected} color="blue"/>
        </div>
        <div className="space-y-3">
          {[["for","For",t("target customer or user segment","目標顧客或使用者族群")],["who","Who",t("have a problem with existing solutions","對現有解決方案感到不滿")],["is","Our product is",t("product category / type of solution","產品類別或解決方案類型")],["that","That",t("delivers the key benefit","提供關鍵效益")],["unlike","Unlike",t("the current alternative","現有競品或替代方案")],["better","Our product",t("explains how it solves the problem better","說明如何更好地解決問題")]].map(([f,lbl,ph]) => (
            <div key={f} className="flex flex-col sm:flex-row sm:items-center gap-2">
              <span className="font-black text-gray-400 w-32 flex-shrink-0 text-sm">{lbl}</span>
              <IN value={data.s5[f]} onChange={e=>upd("s5",f,e.target.value)} placeholder={ph}/>
            </div>
          ))}
        </div>
      </>}/>
      <SynthBox label={t("📣 Pitch Preview / 電梯簡報預覽 (Editable)","📣 電梯簡報預覽（可編輯）")} value={data.s5.synthesis} onChange={e=>upd("s5","synthesis",e.target.value)} placeholder={t("Fill template above — your pitch will appear here","填寫上方模板——您的簡報將出現在此")} rows={5} color="orange"/>
    </div>
  );

  const Step6 = () => (
    <div className="space-y-5">
      <Card ch={<>
        <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h3 className="text-lg font-black text-gray-800">🎬 {t("Video Storyboard","影片腳本")}</h3>
            <p className="text-sm text-gray-500">{t("Design a cinematic 1-minute storyboard","設計一分鐘的電影感腳本")}</p>
          </div>
          <Btn ch={[loading?<Spin key="s"/>:<StarI key="i"/>, t("Generate Storyboard","AI 生成腳本")]} onClick={genStoryboard} disabled={loading||!data.s3.selected} color="blue"/>
        </div>
        <div className="space-y-4">
          {data.s6.scenes.map((sc, i) => (
            <div key={i} className="bg-gray-50 rounded-2xl border border-gray-200 p-4">
              <div className="flex items-center gap-2 mb-3">
                <div className="w-7 h-7 rounded-full bg-purple-500 text-white flex items-center justify-center font-black text-sm flex-shrink-0">{i+1}</div>
                <input value={sc.title} onChange={e=>{const a=[...data.s6.scenes];a[i]={...a[i],title:e.target.value};upd("s6","scenes",a);}} className="font-bold text-gray-800 bg-transparent border-none focus:outline-none flex-1 text-base"/>
              </div>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
                {[["description",t("Description","場景描述"),""],["visual",t("Visual","視覺描述"),""],["narration",t("Narration","旁白"),"!bg-purple-50 !border-purple-200 focus:!border-purple-400"]].map(([f,lbl,c]) => (
                  <div key={f}><Lbl ch={lbl}/><TA value={sc[f]} onChange={e=>{const a=[...data.s6.scenes];a[i]={...a[i],[f]:e.target.value};upd("s6","scenes",a);}} rows={3} cls={c}/></div>
                ))}
              </div>
            </div>
          ))}
        </div>
      </>}/>
      <SynthBox label={t("🎬 Script Synthesis / 腳本總結 (Editable)","🎬 腳本總結（可編輯）")} value={data.s6.synthesis} onChange={e=>upd("s6","synthesis",e.target.value)} placeholder={t("Fill in scenes above — the script will auto-compile here","填寫上方場景——腳本將自動彙整於此")} rows={8} color="purple"/>
    </div>
  );

  const Step7 = () => (
    <div className="space-y-5">
      <div className="grid grid-cols-1 md:grid-cols-2 gap-5">
        <Card ch={<>
          <div className="flex items-center justify-between mb-3">
            <h3 className="text-lg font-black text-gray-800">📹 CapCut AI Prompt</h3>
            <div className="flex gap-2">
              <Btn ch={[loading?<Spin key="s"/>:<StarI key="i"/>, t("Generate","生成")]} onClick={genMoviePrompt} disabled={loading||!data.s3.selected} color="blue" size="sm"/>
              <Btn ch={[<CopyI key="c"/>, copied?t("Copied!","已複製！"):t("Copy","複製")]} onClick={()=>{navigator.clipboard.writeText(data.s7.prompt);setCopied(true);setTimeout(()=>setCopied(false),2000);}} color="gray" size="sm"/>
            </div>
          </div>
          <TA value={data.s7.prompt} onChange={e=>upd("s7","prompt",e.target.value)} placeholder={t("Click Generate above to create an AI video prompt...","點擊上方生成按鈕創建AI影片提示詞...")} rows={8} cls="font-mono text-xs"/>
        </>}/>
        <Card ch={<>
          <h3 className="text-lg font-black text-gray-800 mb-3">✈️ {t("Drone Filming Tips","空拍機拍攝技巧")}</h3>
          <ul className="space-y-2 text-sm text-gray-600 mb-4">
            {[t("Keep movements smooth and slow","保持運鏡平穩緩慢"),t("Use golden hour lighting (sunrise/sunset)","善用黃金時刻光線（日出/日落）"),t("Frame using the rule of thirds","使用三分法則構圖"),t("Ensure safe and legal flying practices","確保安全合法的飛行操作")].map((tip,i)=><li key={i} className="flex items-start gap-2"><span className="text-blue-500 font-bold flex-shrink-0">{i+1}.</span>{tip}</li>)}
          </ul>
          <Lbl ch={t("Video Notes / Draft Link","影片筆記/草稿連結")}/>
          <TA value={data.s7.notes} onChange={e=>upd("s7","notes",e.target.value)} placeholder={t("Paste CapCut or Google Drive link, or add notes...","貼上CapCut或Google Drive連結，或添加製作筆記...")} rows={5}/>
        </>}/>
      </div>
      <SynthBox label={t("📹 Production Synthesis / 製作總結 (Editable)","📹 製作總結（可編輯）")} value={data.s7.synthesis} onChange={e=>upd("s7","synthesis",e.target.value)} placeholder={t("Your production notes and AI prompt will compile here...","您的製作筆記和AI提示詞將彙整於此...")} rows={5} color="blue"/>
    </div>
  );

  const Step8 = () => {
    const ytUrl = getYT(data.s8.videoUrl);
    return (
      <div className="space-y-5 max-w-2xl mx-auto">
        <Card ch={<div className="text-center">
          <div className="w-20 h-20 rounded-full bg-red-100 flex items-center justify-center mx-auto mb-4"><PlayI/></div>
          <h3 className="text-2xl font-black text-gray-800 mb-2">📺 {t("Publish Your Video","發布您的影片")}</h3>
          <p className="text-gray-500 mb-5 text-sm">{t("Upload to YouTube and paste your link below","上傳到YouTube並在下方貼上連結")}</p>
          <ol className="text-left space-y-2 text-sm text-gray-600 mb-5 bg-gray-50 rounded-xl p-4">
            {[t("Export and download your video from CapCut","從CapCut匯出並下載您的影片"),t("Upload to your YouTube channel","上傳到您的YouTube頻道"),t("Set visibility to Public or Unlisted","將可見性設定為公開或不公開"),t("Copy the link and paste it below","複製連結並貼到下方")].map((s,i)=>(
              <li key={i} className="flex items-start gap-2"><span className="w-5 h-5 rounded-full bg-red-500 text-white text-xs font-bold flex items-center justify-center flex-shrink-0 mt-0.5">{i+1}</span>{s}</li>
            ))}
          </ol>
          <Lbl ch="YouTube URL"/>
          <IN value={data.s8.videoUrl} onChange={e=>upd("s8","videoUrl",e.target.value)} placeholder="https://www.youtube.com/watch?v=..."/>
          {data.s8.videoUrl && !ytUrl && <p className="text-red-500 text-xs mt-1">{t("Invalid YouTube URL","無效的YouTube連結")}</p>}
        </div>}/>
        {ytUrl && <div className="rounded-2xl overflow-hidden border-2 border-gray-200 aspect-video shadow-xl"><iframe width="100%" height="100%" src={ytUrl} title="Video" frameBorder="0" allowFullScreen/></div>}
      </div>
    );
  };

  const Step9 = () => {
    const ytUrl = getYT(data.s8.videoUrl);
    return (
      <div className="space-y-5">
        <div className="flex flex-wrap items-center justify-between gap-4">
          <h2 className="text-2xl font-black text-gray-800">🏆 {t("Final Presentation","最終成果展示")}</h2>
          <Btn ch={[<DlI key="d"/>, t("Export Report (HTML→PDF)","匯出報告 (HTML→PDF)")]} onClick={()=>{buildPDF(team,data,lang,sdg);showToast(t("Downloaded! Open in browser → Print → Save as PDF","已下載！在瀏覽器開啟 → 列印 → 另存為PDF"));}} color="orange" size="lg"/>
        </div>

        <div className="bg-white rounded-2xl shadow-lg border border-gray-100 overflow-hidden">
          <div className="bg-gradient-to-r from-blue-600 to-green-500 p-7 text-white text-center">
            <h1 className="text-2xl md:text-3xl font-black mb-1">{team.name||"SDG Innovation Project"}</h1>
            <p className="text-blue-100 text-base">{data.s3.selected ? data.s3.selected.split("\n")[0].replace(/^Idea \d+:\s*/,"") : t("Innovation Concept","創新方案")}</p>
            <div className="flex flex-wrap justify-center gap-4 mt-3 text-sm text-blue-100">
              <span>👥 {team.members||t("Team","團隊")}</span><span>🏫 {team.school||t("School","學校")}</span>
              <span>🌍 {[team.city,team.country].filter(Boolean).join(", ")||t("Location","地點")}</span>
              <span>📅 {new Date().toLocaleDateString()}</span>
            </div>
          </div>

          <div className="p-6 md:p-8 space-y-7">
            {[
              { title:`1. 🌍 ${t("SDG Research","SDG研究")}`, content: data.s1.synthesis||data.s1.problem, color:"blue", extra: sdg && <div className="flex items-center gap-2 mb-2 px-3 py-2 rounded-lg text-white text-sm font-bold inline-flex" style={{background:sdg.color}}>SDG {sdg.id}: {lang==="zh"?sdg.zh:sdg.en}</div> },
              { title:`3. 💡 ${t("Innovation Ideas","創新解決方案")}`, content: data.s3.selected, color:"green", extra:<p className="text-gray-400 text-xs mb-1"><strong>Env:</strong> {data.s3.environment}</p> },
              { title:`4. 👤 ${t("User Story","使用者故事")}`, content: data.s4.synthesis, color:"purple" },
              { title:`5. 🎤 ${t("Elevator Pitch","電梯簡報")}`, content: data.s5.synthesis, color:"orange" },
              { title:`6. 🎬 ${t("Movie Script","短片腳本")}`, content: data.s6.synthesis, color:"pink" },
              { title:`7. 📹 ${t("Video Production","影片製作")}`, content: data.s7.synthesis||data.s7.notes, color:"blue" },
            ].map(({title,content,color,extra}) => {
              const bgs = {blue:"bg-blue-50 border-blue-200",green:"bg-green-50 border-green-200",purple:"bg-purple-50 border-purple-200",orange:"bg-orange-50 border-orange-200",pink:"bg-pink-50 border-pink-200"};
              return (
                <section key={title}>
                  <h2 className="text-base font-black text-gray-800 mb-2">{title}</h2>
                  {extra}
                  {content ? <div className={`${bgs[color]} border rounded-xl p-4 text-gray-700 text-sm leading-relaxed whitespace-pre-wrap`}>{content}</div>
                  : <p className="text-gray-400 italic text-sm">{t("Not completed yet","尚未填寫")}</p>}
                </section>
              );
            })}

            <section>
              <h2 className="text-base font-black text-gray-800 mb-2">2. 📊 {t("Impact Indicators","影響力指標")}</h2>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
                {["Economic","Social","Environmental"].map(cat => {
                  const items = data.s2.indicators.filter(i=>i.cat===cat);
                  const c = {Economic:"bg-yellow-50 border-yellow-200 text-yellow-700",Social:"bg-orange-50 border-orange-200 text-orange-700",Environmental:"bg-green-50 border-green-200 text-green-700"}[cat];
                  return (
                    <div key={cat} className={`rounded-xl border-2 p-4 ${c}`}>
                      <p className="font-black text-xs uppercase tracking-wider mb-2">{cat}</p>
                      {items.length ? items.map((ind,i)=><div key={i} className="mb-1 border-b border-current/20 pb-1 last:border-0"><p className="text-sm font-bold text-gray-800">{ind.metric}</p><p className="text-xs text-gray-500">→ {ind.value}</p></div>)
                      : <p className="text-xs italic opacity-60">{t("None added","未添加")}</p>}
                    </div>
                  );
                })}
              </div>
            </section>

            {data.s8.videoUrl && ytUrl && (
              <section>
                <h2 className="text-base font-black text-gray-800 mb-2">8. 📺 {t("Final Video","最終影片")}</h2>
                <a href={data.s8.videoUrl} className="text-blue-500 text-xs underline break-all">{data.s8.videoUrl}</a>
                <div className="mt-2 rounded-xl overflow-hidden aspect-video border border-gray-200">
                  <iframe width="100%" height="100%" src={ytUrl} title="Video" frameBorder="0" allowFullScreen/>
                </div>
              </section>
            )}
          </div>
        </div>
      </div>
    );
  };

  const COMPS = [null, Step1, Step2, Step3, Step4, Step5, Step6, Step7, Step8, Step9];
  const StepComp = COMPS[step];

  // ── LANDING ────────────────────────────────────────────────────────────────────
  if (screen === "landing") {
    return (
      <div className="min-h-screen flex items-center justify-center p-4"
        style={{background:"linear-gradient(135deg,#e0f2fe 0%,#d1fae5 50%,#e0f7fa 100%)"}}>
        <div className="w-full max-w-lg">
          <div className="text-center mb-7">
            <div className="flex justify-center items-center gap-3 mb-4 text-4xl">💡<span className="text-gray-400 font-black text-3xl">×</span>✈️<span className="text-gray-400 font-black text-3xl">×</span>🌿</div>
            <h1 className="text-2xl md:text-3xl font-black text-gray-800 leading-tight">AI × Drone × SDG<br/><span className="text-blue-600">Innovation Lab</span></h1>
            <p className="text-gray-500 mt-1 text-sm">AI × 空拍機 × 永續發展創新實驗室</p>
            <div className="flex justify-center mt-3">
              <div className="flex bg-white border border-gray-200 rounded-xl p-1 text-sm shadow-sm">
                {["en","zh"].map(l => <button key={l} onClick={()=>setLang(l)} className={`px-4 py-1.5 rounded-lg font-bold transition-all ${lang===l?"bg-blue-500 text-white":"text-gray-500 hover:text-gray-800"}`}>{l==="en"?"English":"繁體中文"}</button>)}
              </div>
            </div>
          </div>
          <div className="bg-white rounded-3xl shadow-xl border border-gray-100 p-6">
            <h2 className="text-lg font-black text-gray-800 mb-4">👥 {t("Team Setup / 團隊設定","團隊設定")}</h2>
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
              {[["name",t("Team Name* / 團隊名稱*","團隊名稱*"),t("e.g. Green Pioneers","例如：綠色先鋒")],["school",t("School Name* / 學校名稱*","學校名稱*"),t("e.g. Taipei High School","例如：台北中學")],["members",t("Team Members / 團隊成員","團隊成員"),"Alice, Bob, Charlie..."],["instructor",t("Instructor / 指導老師","指導老師"),t("Teacher's name","老師姓名")],["country",t("Country / 國家","國家"),t("e.g. Taiwan","例如：台灣")],["city",t("City / 城市","城市"),t("e.g. Taipei","例如：台北")]].map(([f,lbl,ph]) => (
                <div key={f} className={f==="members"||f==="instructor"?"sm:col-span-2":""}>
                  <label className="block text-xs font-bold text-gray-500 mb-1">{lbl}</label>
                  <IN value={team[f]} onChange={e=>setTeam({...team,[f]:e.target.value})} placeholder={ph}/>
                </div>
              ))}
            </div>
            <button onClick={() => { if (!team.name||!team.school) return showToast(t("Please fill Team Name and School Name","請填寫團隊名稱和學校名稱")); setScreen("app"); }}
              className="w-full mt-4 bg-green-500 hover:bg-green-600 text-white font-black py-3.5 rounded-2xl flex items-center justify-center gap-2 transition-all shadow-lg text-lg">
              🚀 {t("Start Project","開始專案")} <ChevR/>
            </button>
          </div>
        </div>
        <Toast msg={toast}/>
      </div>
    );
  }

  // ── MAIN APP ───────────────────────────────────────────────────────────────────
  return (
    <div className="min-h-screen flex flex-col md:flex-row" style={{background:"linear-gradient(135deg,#f0f9ff 0%,#f0fdf4 100%)"}}>

      {/* SIDEBAR */}
      <div className="w-full md:w-64 bg-white border-b md:border-b-0 md:border-r border-gray-200 shadow-md flex flex-col md:min-h-screen flex-shrink-0">
        <div className="p-4 bg-gradient-to-r from-blue-600 to-green-500 text-white">
          <div className="flex items-center gap-2 mb-3">
            <span className="text-xl">✈️</span>
            <div className="min-w-0"><p className="font-black text-sm truncate">{team.name}</p><p className="text-blue-100 text-xs truncate">{team.school}</p></div>
          </div>
          <div className="flex items-center justify-between mb-1">
            <span className="text-xs text-blue-100 font-semibold">{t("Project Progress","專案進度")}</span>
            <span className="text-xs font-black">{pct}%</span>
          </div>
          <div className="h-2 bg-white/30 rounded-full overflow-hidden">
            <div className="h-full bg-white rounded-full transition-all duration-700" style={{width:`${pct}%`}}/>
          </div>
        </div>

        <nav className="flex md:flex-col overflow-x-auto md:overflow-visible flex-1 py-2 px-2 gap-1">
          {STEPS.map(s => {
            const done   = stepDone(s.key, data);
            const active = step === s.key;
            const locked = s.key > maxStep + 1;
            return (
              <button key={s.key}
                onClick={() => locked ? showToast(t("Complete previous steps first","請先完成前面的步驟")) : goStep(s.key)}
                className={`flex-shrink-0 md:flex-shrink text-left px-3 py-2 md:py-2.5 rounded-xl flex items-center gap-2 transition-all text-sm font-bold whitespace-nowrap md:whitespace-normal
                  ${active?"bg-blue-500 text-white shadow-md":done?"bg-green-50 text-green-700 border border-green-200 hover:bg-green-100":locked?"text-gray-300 cursor-not-allowed":"text-gray-600 hover:bg-gray-100 border border-transparent"}`}>
                <span className="text-base flex-shrink-0">{s.icon}</span>
                <span className="hidden md:inline truncate text-xs">{lang==="zh"?s.zh:s.en}</span>
                <span className="ml-auto flex-shrink-0 text-xs">
                  {done ? "✓" : locked ? <LockI/> : null}
                </span>
              </button>
            );
          })}
        </nav>

        <div className="hidden md:block p-3 border-t border-gray-100 space-y-2">
          <div className="flex bg-gray-100 rounded-xl p-1 text-xs">
            {["student","teacher"].map(m => <button key={m} onClick={()=>setMode(m)} className={`flex-1 py-1.5 rounded-lg font-bold transition-all ${mode===m?"bg-white text-gray-800 shadow-sm":"text-gray-400 hover:text-gray-600"}`}>{m==="student"?(lang==="zh"?"學生":"Student"):(lang==="zh"?"老師":"Teacher")}</button>)}
          </div>
          <div className="flex bg-gray-100 rounded-xl p-1 text-xs">
            {["en","zh"].map(l => <button key={l} onClick={()=>setLang(l)} className={`flex-1 py-1.5 rounded-lg font-bold transition-all ${lang===l?"bg-blue-500 text-white":"text-gray-400 hover:text-gray-600"}`}>{l==="en"?"EN":"中文"}</button>)}
          </div>
        </div>
      </div>

      {/* MAIN */}
      <div className="flex-1 flex flex-col min-h-screen overflow-hidden">
        <header className="bg-white border-b border-gray-200 px-4 md:px-6 py-3.5 flex items-center justify-between sticky top-0 z-10 shadow-sm">
          <div className="flex items-center gap-3">
            <span className="text-2xl">{STEPS[step-1].icon}</span>
            <div>
              <h1 className="font-black text-gray-800 text-base md:text-lg leading-tight">
                {t(`Step ${step}: ${STEPS[step-1].en}`,`步驟 ${step}：${STEPS[step-1].zh}`)}
              </h1>
              <p className="text-xs text-gray-400">{t("Step","步驟")} {step}/9 — {stepDone(step,data)?<span className="text-green-600 font-bold">✓ {t("Completed","已完成")}</span>:<span className="text-orange-500 font-bold">{t("In Progress","進行中")}</span>}</p>
            </div>
          </div>
          <div className="flex items-center gap-2">
            {sdg && <div className="hidden sm:flex items-center px-2.5 py-1 rounded-lg text-white text-xs font-bold" style={{background:sdg.color}}>SDG {sdg.id}</div>}
            <div className="flex md:hidden gap-1">
              <button onClick={()=>setLang(lang==="en"?"zh":"en")} className="text-xs bg-gray-100 hover:bg-gray-200 px-2 py-1 rounded-lg font-bold text-gray-600">{lang==="en"?"中文":"EN"}</button>
              <button onClick={()=>setMode(mode==="student"?"teacher":"student")} className="text-xs bg-gray-100 hover:bg-gray-200 px-2 py-1 rounded-lg font-bold text-gray-600">{mode==="student"?"👩‍🏫":"👤"}</button>
            </div>
          </div>
        </header>

        {mode==="teacher" && (
          <div className="bg-purple-50 border-b border-purple-200 px-4 md:px-6 py-2.5">
            <div className="flex items-start gap-2 max-w-4xl mx-auto">
              <MsgI/><textarea value={feedback} onChange={e=>setFeedback(e.target.value)} placeholder={t("Instructor mode — leave feedback for the team here...","指導老師模式 — 在此留下評語...")} rows={2} className="flex-1 bg-transparent border-none text-sm text-purple-800 placeholder-purple-400 focus:outline-none resize-none"/>
            </div>
          </div>
        )}
        {mode==="student" && feedback && (
          <div className="bg-yellow-50 border-b border-yellow-200 px-4 md:px-6 py-2.5">
            <div className="flex items-start gap-2 max-w-4xl mx-auto"><MsgI/><p className="text-sm text-yellow-800 font-medium">{feedback}</p></div>
          </div>
        )}

        <main className="flex-1 overflow-y-auto p-4 md:p-7">
          <div className="max-w-4xl mx-auto">{StepComp && <StepComp/>}</div>
        </main>

        <footer className="bg-white border-t border-gray-200 px-4 md:px-6 py-3.5 flex items-center justify-between sticky bottom-0 shadow-lg z-10">
          <Btn ch={[<ChevL key="l"/>, t("Previous","上一步")]} onClick={()=>goStep(step-1)} disabled={step===1} color="white"/>
          <div className="hidden sm:flex gap-1.5 items-center">
            {STEPS.map(s => {
              const done = stepDone(s.key, data);
              const active = step===s.key;
              return <button key={s.key} onClick={()=>s.key<=maxStep+1&&goStep(s.key)} className={`w-2.5 h-2.5 rounded-full transition-all duration-300 ${active?"bg-blue-500 scale-125":done?"bg-green-400":"bg-gray-200"}`}/>;
            })}
          </div>
          {step < 9
            ? <Btn ch={[stepDone(step,data)?t("Next Step ✓","下一步 ✓"):t("Next Step","下一步"), <ChevR key="r"/>]} onClick={handleNext} color={stepDone(step,data)?"green":"gray"}/>
            : <Btn ch={[<DlI key="d"/>, t("Export Report","匯出報告")]} onClick={()=>{buildPDF(team,data,lang,sdg);showToast(t("Downloaded! Open in browser → Print → Save as PDF","已下載！在瀏覽器開啟→列印→另存為PDF"));}} color="orange"/>
          }
        </footer>
      </div>
      <Toast msg={toast}/>
    </div>
  );
}