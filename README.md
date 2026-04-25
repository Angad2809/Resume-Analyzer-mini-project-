import { useState, useRef } from "react";

/* ═══════════════════════════════════════════════════════
   DSA 1 — MAX-HEAP  (Priority Queue for candidate ranking)
═══════════════════════════════════════════════════════ */
class MaxHeap {
  constructor() { this.h = []; }
  push(item) { this.h.push(item); this._up(this.h.length - 1); }
  pop() {
    if (!this.h.length) return null;
    const top = this.h[0];
    const last = this.h.pop();
    if (this.h.length) { this.h[0] = last; this._down(0); }
    return top;
  }
  _up(i) {
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.h[p].score >= this.h[i].score) break;
      [this.h[p], this.h[i]] = [this.h[i], this.h[p]]; i = p;
    }
  }
  _down(i) {
    const n = this.h.length;
    while (true) {
      let m = i, l = 2*i+1, r = 2*i+2;
      if (l < n && this.h[l].score > this.h[m].score) m = l;
      if (r < n && this.h[r].score > this.h[m].score) m = r;
      if (m === i) break;
      [this.h[m], this.h[i]] = [this.h[i], this.h[m]]; i = m;
    }
  }
  sorted() {
    const tmp = new MaxHeap(); tmp.h = [...this.h];
    const out = [];
    while (tmp.h.length) out.push(tmp.pop());
    return out;
  }
}

/* ═══════════════════════════════════════════════════════
   DSA 2 — TRIE  (Skill autocomplete in O(L))
═══════════════════════════════════════════════════════ */
class Trie {
  constructor() { this.r = {}; }
  add(w) {
    let n = this.r;
    for (const c of w.toLowerCase()) { n[c] = n[c] || {}; n = n[c]; }
    n.$ = true;
  }
  suggest(pre) {
    let n = this.r;
    for (const c of pre.toLowerCase()) { if (!n[c]) return []; n = n[c]; }
    const res = []; this._dfs(n, pre.toLowerCase(), res); return res.slice(0,6);
  }
  _dfs(n, s, res) {
    if (n.$) res.push(s);
    for (const [c, ch] of Object.entries(n)) if (c !== "$") this._dfs(ch, s+c, res);
  }
}

/* ═══════════════════════════════════════════════════════
   DSA 3 — IN-MEMORY DATABASE  (SQL-like with inverted index)
═══════════════════════════════════════════════════════ */
class DB {
  constructor() { this.rows = new Map(); this.idx = new Map(); this.id = 1; }
  insert(r) {
    const row = { ...r, id: this.id++, ts: Date.now() };
    this.rows.set(row.id, row);
    (r.skills||[]).forEach(s => {
      const k = s.toLowerCase();
      if (!this.idx.has(k)) this.idx.set(k, new Set());
      this.idx.get(k).add(row.id);
    });
    return row;
  }
  query({ edu, exp, skills }) {
    const heap = new MaxHeap();
    const EDU = { "High School":1, Associate:2, Bachelor:3, Master:4, PhD:5 };
    this.rows.forEach(r => {
      if (edu && edu !== "Any" && (EDU[r.education]||0) < (EDU[edu]||0)) return;
      if (exp && exp !== "Any" && (r.experience||0) < parseInt(exp)) return;
      if (skills?.length) {
        const rs = (r.skills||[]).map(s=>s.toLowerCase());
        if (!skills.every(s => rs.includes(s.toLowerCase()))) return;
      }
      heap.push(r);
    });
    return heap.sorted();
  }
  all() { return new MaxHeap().constructor.prototype.sorted
    ? (() => { const h = new MaxHeap(); this.rows.forEach(r=>h.push(r)); return h.sorted(); })()
    : Array.from(this.rows.values()).sort((a,b)=>b.score-a.score); }
  size() { return this.rows.size; }
}

/* ═══════════════════════════════════════════════════════
   GLOBALS
═══════════════════════════════════════════════════════ */
const db = new DB();
const trie = new Trie();
const ALL_SKILLS = ["Python","JavaScript","React","Node.js","SQL","Java","C++","Machine Learning","AWS","Docker","Kubernetes","TypeScript","MongoDB","PostgreSQL","Redis","GraphQL","REST API","Git","Agile","Scrum","TensorFlow","PyTorch","Data Analysis","Communication","Leadership","Problem Solving","Excel","Power BI","Tableau","Swift","Kotlin","Flutter","Django","Flask","Spring Boot","Vue.js","Angular","Linux","DevOps","CI/CD","Cyber Security","Blockchain","AR/VR","NLP","Computer Vision"];
ALL_SKILLS.forEach(s => trie.add(s));

// Seed candidates
[
  { name:"Arjun Sharma", email:"arjun@mail.com", phone:"9876543210", education:"Master", experience:5, skills:["Python","Machine Learning","TensorFlow","SQL","Data Analysis","Git"], summary:"Senior ML engineer with 5 years building production AI pipelines and data infrastructure.", strengths:["Deep ML expertise","Research background","Strong Python"], weaknesses:["Limited frontend exposure"], score:88, fitScore:88, recommendation:"Strong Yes", tags:["AI","Backend","Data"] },
  { name:"Priya Nair", email:"priya@mail.com", phone:"9123456789", education:"Bachelor", experience:3, skills:["React","JavaScript","TypeScript","Node.js","REST API","Git","Agile"], summary:"Frontend developer specializing in React ecosystems with a flair for pixel-perfect UIs.", strengths:["Modern UI skills","Fast learner","Great team player"], weaknesses:["No mobile dev","Limited DevOps"], score:75, fitScore:75, recommendation:"Yes", tags:["Frontend","Web"] },
  { name:"Rohan Mehta", email:"rohan@mail.com", phone:"9988776655", education:"PhD", experience:8, skills:["Python","Research","Data Analysis","Machine Learning","Leadership","Communication","NLP"], summary:"PhD researcher with 8 years bridging academia and industry in NLP and applied AI.", strengths:["Deep expertise","Leadership","Published researcher"], weaknesses:["Industry transition curve"], score:93, fitScore:93, recommendation:"Strong Yes", tags:["Research","AI","NLP"] },
  { name:"Sneha Patel", email:"sneha@mail.com", phone:"9456789012", education:"Bachelor", experience:1, skills:["Java","Spring Boot","SQL","Git","Agile"], summary:"Motivated fresh graduate with solid Java fundamentals and a passion for backend systems.", strengths:["Quick learner","Solid CS basics","Motivated"], weaknesses:["Limited experience","No production projects yet"], score:62, fitScore:62, recommendation:"Maybe", tags:["Backend","Java"] },
  { name:"Vikram Singh", email:"vikram@mail.com", phone:"9321654987", education:"Master", experience:6, skills:["AWS","Docker","Kubernetes","DevOps","CI/CD","Linux","Python","Terraform"], summary:"Cloud architect with 6 years engineering scalable DevOps pipelines on AWS and GCP.", strengths:["Cloud mastery","Automation expert","Scalability focus"], weaknesses:["Limited ML","Average written communication"], score:86, fitScore:86, recommendation:"Strong Yes", tags:["DevOps","Cloud","AWS"] },
  { name:"Anjali Rao", email:"anjali@mail.com", phone:"9654321078", education:"Associate", experience:2, skills:["Excel","Power BI","Tableau","SQL","Communication"], summary:"Business analyst with 2 years translating data into executive dashboards.", strengths:["Data visualization","Stakeholder comms","Detail-oriented"], weaknesses:["No coding background","Limited scale experience"], score:58, fitScore:58, recommendation:"Maybe", tags:["Analytics","Business"] },
].forEach(r => db.insert(r));

/* ═══════════════════════════════════════════════════════
   AI ANALYSIS  (Neural Engine — no vendor branding)
═══════════════════════════════════════════════════════ */
async function analyzeResume(text, jd = "") {
  const prompt = `You are an expert senior HR recruiter and talent analyst. Analyze the resume below thoroughly and return ONLY a raw JSON object — no markdown, no backticks, no explanation.

RESUME:
${text}

${jd ? `JOB DESCRIPTION:\n${jd}` : ""}

Return exactly this JSON (all fields required):
{
  "name": "full name or Unknown",
  "email": "email or empty string",
  "phone": "phone or empty string",
  "education": "highest level — exactly one of: PhD / Master / Bachelor / Associate / High School",
  "experience": <integer years>,
  "skills": ["skill1", "skill2", ...],
  "summary": "2-sentence professional summary",
  "strengths": ["s1", "s2", "s3"],
  "weaknesses": ["w1", "w2"],
  "score": <integer 0-100>,
  "fitScore": <integer 0-100, same as score if no JD>,
  "recommendation": "Strong Yes / Yes / Maybe / No",
  "tags": ["tag1", "tag2"]
}`;

  const res = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1000,
      messages: [{ role: "user", content: prompt }]
    })
  });
  const data = await res.json();
  const raw = (data.content || []).map(b => b.text || "").join("");
  try { return JSON.parse(raw.replace(/```json|```/g, "").trim()); }
  catch { return null; }
}

/* ═══════════════════════════════════════════════════════
   DESIGN TOKENS
═══════════════════════════════════════════════════════ */
const C = {
  bg: "#06080f",
  surface: "#0d1117",
  card: "#111827",
  border: "#1f2937",
  accent: "#10b981",
  accentDim: "#10b98122",
  accentBorder: "#10b98144",
  purple: "#8b5cf6",
  yellow: "#f59e0b",
  red: "#ef4444",
  blue: "#3b82f6",
  text: "#f1f5f9",
  muted: "#94a3b8",
  faint: "#334155",
};

/* ═══════════════════════════════════════════════════════
   SMALL COMPONENTS
═══════════════════════════════════════════════════════ */
const ScoreRing = ({ score }) => {
  const color = score >= 85 ? C.accent : score >= 70 ? C.yellow : score >= 50 ? "#f97316" : C.red;
  const r = 22, circ = 2 * Math.PI * r;
  const dash = (score / 100) * circ;
  return (
    <div style={{ position:"relative", width:60, height:60, flexShrink:0 }}>
      <svg width="60" height="60" style={{ transform:"rotate(-90deg)" }}>
        <circle cx="30" cy="30" r={r} fill="none" stroke="#1f2937" strokeWidth="4"/>
        <circle cx="30" cy="30" r={r} fill="none" stroke={color} strokeWidth="4"
          strokeDasharray={`${dash} ${circ}`} strokeLinecap="round"/>
      </svg>
      <div style={{ position:"absolute", inset:0, display:"flex", alignItems:"center", justifyContent:"center", fontSize:13, fontWeight:800, color, fontFamily:"'JetBrains Mono',monospace" }}>{score}</div>
    </div>
  );
};

const Badge = ({ rec }) => {
  const map = { "Strong Yes":[C.accent,"🚀"], "Yes":["#34d399","✅"], "Maybe":[C.yellow,"⚡"], "No":[C.red,"✗"] };
  const [col, icon] = map[rec] || [C.muted, "?"];
  return <span style={{ background:`${col}18`, color:col, border:`1px solid ${col}44`, borderRadius:6, padding:"2px 9px", fontSize:11, fontWeight:700, letterSpacing:0.5 }}>{icon} {rec}</span>;
};

const Pill = ({ text, glow }) => (
  <span style={{ background: glow ? "#10b98118" : "#1f2937", color: glow ? C.accent : C.muted, border:`1px solid ${glow ? C.accentBorder : "#2d3748"}`, borderRadius:4, padding:"3px 9px", fontSize:11, fontWeight:500 }}>{text}</span>
);

const KPI = ({ icon, label, val, color }) => (
  <div style={{ background:C.card, border:`1px solid ${C.border}`, borderRadius:14, padding:"18px 20px", flex:1, minWidth:130 }}>
    <div style={{ fontSize:22 }}>{icon}</div>
    <div style={{ fontSize:30, fontWeight:900, color: color||C.text, fontFamily:"'JetBrains Mono',monospace", marginTop:4 }}>{val}</div>
    <div style={{ fontSize:11, color:C.muted, marginTop:3, textTransform:"uppercase", letterSpacing:1 }}>{label}</div>
  </div>
);

/* ═══════════════════════════════════════════════════════
   MAIN APP
═══════════════════════════════════════════════════════ */
export default function App() {
  const [page, setPage] = useState("dash");
  const [rows, setRows] = useState(db.all());
  const [filtered, setFiltered] = useState(null);
  const [detail, setDetail] = useState(null);
  const [filters, setFilters] = useState({ edu:"Any", exp:"Any", skills:[] });
  const [skillQ, setSkillQ] = useState("");
  const [sugg, setSugg] = useState([]);
  const [resumeText, setResumeText] = useState("");
  const [jdText, setJdText] = useState("");
  const [busy, setBusy] = useState(false);
  const [drop, setDrop] = useState(false);
  const [toast, setToast] = useState(null);

  const pop = (msg, t="ok") => { setToast({ msg, t }); setTimeout(()=>setToast(null),3200); };

  const list = filtered || rows;
  const shortlisted = list.filter(r => r.recommendation==="Strong Yes"||r.recommendation==="Yes");
  const avg = rows.length ? Math.round(rows.reduce((a,r)=>a+r.score,0)/rows.length) : 0;

  const runFilters = () => {
    const res = db.query({ edu:filters.edu, exp:filters.exp, skills:filters.skills });
    setFiltered(res);
    pop(`${res.length} candidate${res.length!==1?"s":""} found`);
  };

  const clearFilters = () => { setFilters({edu:"Any",exp:"Any",skills:[]}); setFiltered(null); };

  const onSkillType = v => { setSkillQ(v); setSugg(v.length>1 ? trie.suggest(v) : []); };
  const addSkill = s => {
    const k = s.trim();
    if (k && !filters.skills.includes(k)) setFilters(f=>({...f,skills:[...f.skills,k]}));
    setSkillQ(""); setSugg([]);
  };
  const rmSkill = s => setFilters(f=>({...f,skills:f.skills.filter(x=>x!==s)}));

  const submitResume = async () => {
    if (!resumeText.trim()) { pop("Paste resume text first","err"); return; }
    setBusy(true);
    pop("🔍 Neural engine analyzing resume...","info");
    const result = await analyzeResume(resumeText, jdText);
    if (result) {
      const entry = db.insert(result);
      (result.skills||[]).forEach(s=>trie.add(s));
      setRows(db.all()); setFiltered(null);
      setResumeText(""); setJdText("");
      pop(`✅ ${result.name} · Score: ${result.score}`);
      setPage("dash");
    } else pop("Analysis failed — check resume text","err");
    setBusy(false);
  };

  const handleDrop = async e => {
    e.preventDefault(); setDrop(false);
    const file = e.dataTransfer.files[0];
    if (file?.type==="text/plain") setResumeText(await file.text());
    else pop("Drop a .txt resume file","err");
  };

  /* ── CSS ── */
  const SS = {
    page: { minHeight:"100vh", background:C.bg, color:C.text, fontFamily:"'Sora',system-ui,sans-serif", display:"flex" },
    sidebar: { width:230, background:C.surface, borderRight:`1px solid ${C.border}`, padding:"0", display:"flex", flexDirection:"column", position:"fixed", top:0, left:0, height:"100vh", zIndex:50 },
    main: { marginLeft:230, flex:1, padding:"36px 40px", minHeight:"100vh" },
    nav: active => ({ display:"flex", alignItems:"center", gap:10, padding:"11px 22px", cursor:"pointer", fontSize:13, fontWeight: active?600:400, color: active?C.accent:C.muted, background: active?C.accentDim:"transparent", borderLeft:`3px solid ${active?C.accent:"transparent"}`, transition:"all 0.15s" }),
    card: { background:C.card, border:`1px solid ${C.border}`, borderRadius:16, padding:22, marginBottom:18 },
    btn: v => ({ background: v==="primary"?"linear-gradient(135deg,#10b981,#059669)": v==="ghost"?"transparent":"#1f2937", color: v==="primary"?"#fff":C.muted, border: v==="ghost"?`1px solid ${C.border}`:"none", borderRadius:8, padding:"9px 18px", cursor:"pointer", fontSize:13, fontWeight:600, display:"inline-flex", alignItems:"center", gap:6, transition:"opacity 0.15s" }),
    input: { background:"#0d1117", border:`1px solid ${C.border}`, borderRadius:8, padding:"10px 13px", color:C.text, fontSize:13, outline:"none", width:"100%", fontFamily:"inherit" },
    sel: { background:"#0d1117", border:`1px solid ${C.border}`, borderRadius:8, padding:"9px 13px", color:C.text, fontSize:13, outline:"none" },
  };

  /* ── CANDIDATE CARD ── */
  const CCard = ({ r, rank }) => (
    <div onClick={()=>{ setDetail(r); setPage("detail"); }}
      style={{ ...SS.card, cursor:"pointer", transition:"border-color 0.2s, transform 0.15s", position:"relative" }}
      onMouseEnter={e=>{ e.currentTarget.style.borderColor=C.accentBorder; e.currentTarget.style.transform="translateY(-1px)"; }}
      onMouseLeave={e=>{ e.currentTarget.style.borderColor=C.border; e.currentTarget.style.transform="translateY(0)"; }}>
      {rank && <div style={{ position:"absolute", top:16, right:16, background:"#1f2937", color:C.muted, borderRadius:6, padding:"2px 10px", fontSize:11, fontWeight:700, fontFamily:"'JetBrains Mono',monospace" }}>#{rank}</div>}
      <div style={{ display:"flex", gap:16, alignItems:"flex-start" }}>
        <ScoreRing score={r.score} />
        <div style={{ flex:1 }}>
          <div style={{ display:"flex", alignItems:"center", gap:8, flexWrap:"wrap", marginBottom:5 }}>
            <span style={{ fontWeight:700, fontSize:16 }}>{r.name}</span>
            <Badge rec={r.recommendation} />
          </div>
          <div style={{ fontSize:12, color:C.muted, marginBottom:8 }}>
            {r.email}{r.phone?` · ${r.phone}`:""} · {r.experience}yr exp · {r.education}
          </div>
          <p style={{ margin:"0 0 10px", fontSize:13, color:"#64748b", lineHeight:1.6 }}>{r.summary}</p>
          <div style={{ display:"flex", flexWrap:"wrap", gap:5 }}>
            {(r.skills||[]).slice(0,6).map(sk=><Pill key={sk} text={sk} glow={filters.skills.includes(sk)} />)}
            {(r.skills||[]).length>6 && <span style={{ fontSize:11, color:C.faint, alignSelf:"center" }}>+{r.skills.length-6}</span>}
          </div>
        </div>
      </div>
    </div>
  );

  return (
    <div style={SS.page}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;700&display=swap');
        *{box-sizing:border-box;margin:0;padding:0}
        ::-webkit-scrollbar{width:5px}::-webkit-scrollbar-track{background:${C.bg}}::-webkit-scrollbar-thumb{background:#1f2937;border-radius:3px}
        input::placeholder,textarea::placeholder{color:#334155}
        select option{background:#0d1117}
        @keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
        @keyframes spin{to{transform:rotate(360deg)}}
        @keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
        .anim{animation:fadeUp 0.3s ease forwards}
        textarea{resize:vertical}
      `}</style>

      {/* TOAST */}
      {toast && (
        <div style={{ position:"fixed", top:20, right:20, zIndex:999, background: toast.t==="err"?"#ef444418":toast.t==="info"?"#3b82f618":"#10b98118", border:`1px solid ${toast.t==="err"?C.red:toast.t==="info"?C.blue:C.accent}55`, borderRadius:10, padding:"11px 18px", color: toast.t==="err"?C.red:toast.t==="info"?C.blue:C.accent, fontWeight:600, fontSize:13, animation:"fadeUp 0.25s ease", boxShadow:"0 12px 40px rgba(0,0,0,0.5)" }}>
          {toast.msg}
        </div>
      )}

      {/* SIDEBAR */}
      <div style={SS.sidebar}>
        <div style={{ padding:"24px 22px 20px", borderBottom:`1px solid ${C.border}` }}>
          <div style={{ fontSize:18, fontWeight:800, color:C.accent, letterSpacing:-0.5 }}>◈ HireIQ</div>
          <div style={{ fontSize:10, color:C.faint, marginTop:3, textTransform:"uppercase", letterSpacing:2 }}>Resume Intelligence</div>
        </div>

        <nav style={{ marginTop:12, flex:1 }}>
          {[["dash","⬡","Dashboard"],["upload","⊕","Upload Resume"],["candidates","◎","All Candidates"],["shortlist","★","Shortlisted"],["analytics","◈","Analytics"]].map(([id,ic,lb])=>(
            <div key={id} style={SS.nav(page===id||page==="detail"&&id==="dash")} onClick={()=>setPage(id)}>{ic} {lb}</div>
          ))}
        </nav>

        <div style={{ padding:"16px 22px", borderTop:`1px solid ${C.border}` }}>
          <div style={{ fontSize:10, color:C.faint, textTransform:"uppercase", letterSpacing:1.5 }}>Neural Engine</div>
          <div style={{ fontSize:11, color:"#10b98188", marginTop:3 }}>DSA-Powered · v2.0</div>
        </div>
      </div>

      {/* MAIN */}
      <div style={SS.main}>

        {/* ──────── DASHBOARD ──────── */}
        {page==="dash" && (
          <div className="anim">
            <div style={{ marginBottom:28 }}>
              <h1 style={{ fontSize:34, fontWeight:800, letterSpacing:-1.5, lineHeight:1 }}>Dashboard</h1>
              <p style={{ color:C.muted, marginTop:8, fontSize:14 }}>Neural-powered candidate ranking & intelligence</p>
            </div>

            {/* KPIs */}
            <div style={{ display:"flex", gap:14, marginBottom:24, flexWrap:"wrap" }}>
              <KPI icon="📄" label="Total Resumes" val={rows.length} color={C.purple} />
              <KPI
