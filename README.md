import React, { useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  BarChart3,
  Bell,
  Brain,
  CheckCircle2,
  ChevronRight,
  Download,
  FileText,
  Flame,
  Network,
  RefreshCcw,
  RotateCcw,
  Search,
  Sparkles,
  Target,
  TrendingUp,
  UserCircle2,
  Wand2
} from "lucide-react";

const API_BASE_URL = "http://localhost:5000";

const BACKEND_CHAPTER_KEYS = {
  continuity: "Continuity",
  differentiation: "Differentiation",
  aod: "Applications of Derivatives",
  integrals: "Integrals",
  applications_integrals: "Applications of Integrals",
  differential_equations: "Differential Equations",
  matrices: "Matrices",
  determinants: "Determinants"
};

const FRONTEND_ID_FROM_BACKEND_NAME = Object.fromEntries(
  Object.entries(BACKEND_CHAPTER_KEYS).map(([id, name]) => [name, id])
);

const chapters = [
  { id: "continuity", name: "Continuity", unit: "Calculus", dependsOn: [], x: 34, y: 24 },
  { id: "differentiation", name: "Differentiation", unit: "Calculus", dependsOn: ["continuity"], x: 50, y: 42 },
  { id: "aod", name: "Applications of Derivatives", unit: "Calculus", dependsOn: ["differentiation"], x: 30, y: 68 },
  { id: "integrals", name: "Integrals", unit: "Calculus", dependsOn: ["differentiation"], x: 70, y: 68 },
  { id: "applications_integrals", name: "Applications of Integrals", unit: "Calculus", dependsOn: ["integrals"], x: 58, y: 88 },
  { id: "differential_equations", name: "Differential Equations", unit: "Calculus", dependsOn: ["integrals"], x: 84, y: 88 },
  { id: "matrices", name: "Matrices", unit: "Algebra", dependsOn: [], x: 16, y: 38 },
  { id: "determinants", name: "Determinants", unit: "Algebra", dependsOn: ["matrices"], x: 16, y: 68 }
];

const defaultScores = {
  continuity: 58,
  differentiation: 62,
  aod: 66,
  integrals: 54,
  applications_integrals: 71,
  differential_equations: 63,
  matrices: 82,
  determinants: 75
};

const scenarioPresets = {
  Demo: defaultScores,
  "Strong Student": {
    continuity: 82,
    differentiation: 78,
    aod: 76,
    integrals: 81,
    applications_integrals: 74,
    differential_equations: 79,
    matrices: 88,
    determinants: 84
  },
  "Calculus Weak": {
    continuity: 42,
    differentiation: 48,
    aod: 55,
    integrals: 45,
    applications_integrals: 64,
    differential_equations: 61,
    matrices: 80,
    determinants: 76
  },
  "Algebra Weak": {
    continuity: 74,
    differentiation: 70,
    aod: 68,
    integrals: 72,
    applications_integrals: 69,
    differential_equations: 67,
    matrices: 38,
    determinants: 58
  }
};

const chapterMap = Object.fromEntries(chapters.map((chapter) => [chapter.id, chapter]));

function round1(value) {
  return Math.round(value * 10) / 10;
}

function getDependents() {
  const graph = Object.fromEntries(chapters.map((chapter) => [chapter.id, []]));
  chapters.forEach((chapter) => chapter.dependsOn.forEach((base) => graph[base].push(chapter.id)));
  return graph;
}

function getStatus(score) {
  if (score < 50) return "Not Started";
  if (score < 60) return "Needs Review";
  if (score < 75) return "In Progress";
  return "Mastered";
}

function getStatusStyle(status) {
  if (status === "Mastered") return "bg-emerald-100 text-emerald-700 border-emerald-200";
  if (status === "In Progress") return "bg-blue-100 text-blue-700 border-blue-200";
  if (status === "Needs Review") return "bg-amber-100 text-amber-700 border-amber-200";
  return "bg-red-100 text-red-700 border-red-200";
}

function getNodeColor(score) {
  if (score >= 75) return "#38a169";
  if (score >= 60) return "#3182ce";
  if (score >= 50) return "#f59e0b";
  return "#e53e3e";
}

function calculateResults(scores) {
  const dependents = getDependents();
  const adjusted = { ...scores };
  const penalties = Object.fromEntries(chapters.map((chapter) => [chapter.id, 0]));
  const dependencyHits = [];

  chapters.forEach((chapter) => {
    const baseScore = Number(scores[chapter.id]) || 0;
    if (baseScore < 60) {
      const weakness = 100 - baseScore;
      const reduction = weakness * 0.2;
      dependents[chapter.id].forEach((child) => {
        adjusted[child] = Math.max(0, adjusted[child] - reduction);
        penalties[child] += reduction;
        dependencyHits.push({ from: chapter.id, to: child, baseScore, weakness: round1(weakness), reduction: round1(reduction) });
      });
    }
  });

  const rows = chapters.map((chapter) => {
    const original = Number(scores[chapter.id]) || 0;
    const finalScore = round1(adjusted[chapter.id]);
    const priority = round1(100 - finalScore + penalties[chapter.id] * 2 + chapter.dependsOn.length * 2);
    return { ...chapter, original, finalScore, penalty: round1(penalties[chapter.id]), priority, status: getStatus(finalScore), dependents: dependents[chapter.id] };
  });

  return { rows: rows.sort((a, b) => b.priority - a.priority), dependencyHits };
}

const logicTests = [
  { name: "Base ≥ 60 gives no reduction", scores: { ...defaultScores, continuity: 60, differentiation: 80 }, expected: { chapter: "differentiation", finalScore: 80, reductions: 0 } },
  { name: "Continuity < 60 reduces Differentiation", scores: { ...defaultScores, continuity: 58, differentiation: 80 }, expected: { chapter: "differentiation", finalScore: 71.6, reductions: 1 } },
  { name: "Differentiation reduces AOD and Integrals", scores: { ...defaultScores, differentiation: 50, aod: 80, integrals: 80 }, expected: { chapter: "aod", finalScore: 70, secondChapter: "integrals", secondFinalScore: 70, reductions: 2 } },
  { name: "Integrals reduces both dependent chapters", scores: { ...defaultScores, integrals: 54, applications_integrals: 80, differential_equations: 80 }, expected: { chapter: "applications_integrals", finalScore: 70.8, secondChapter: "differential_equations", secondFinalScore: 70.8, reductions: 2 } },
  { name: "Matrices reduces Determinants", scores: { ...defaultScores, matrices: 40, determinants: 80 }, expected: { chapter: "determinants", finalScore: 68, reductions: 1 } }
];

function runLogicTests() {
  return logicTests.map((test) => {
    const result = calculateResults(test.scores);
    const row = result.rows.find((item) => item.id === test.expected.chapter);
    const secondRow = test.expected.secondChapter ? result.rows.find((item) => item.id === test.expected.secondChapter) : null;
    const relatedReductions = result.dependencyHits.filter((hit) => hit.to === test.expected.chapter || hit.to === test.expected.secondChapter).length;
    const passed = row?.finalScore === test.expected.finalScore && (!secondRow || secondRow.finalScore === test.expected.secondFinalScore) && relatedReductions === test.expected.reductions;
    return { ...test, actualScore: row?.finalScore, actualSecondScore: secondRow?.finalScore, actualReductions: relatedReductions, passed };
  });
}

function normalizeBackendResult(data, fallbackScores) {
  if (!data || !data.success) return null;

  if (Array.isArray(data.rows) && Array.isArray(data.dependencyHits)) {
    return data;
  }

  const dependents = getDependents();
  const masteryScores = data.mastery_scores || {};
  const priorityScores = data.priority_scores || {};
  const propagationLog = data.propagation_log || [];

  const rows = chapters
    .map((chapter) => {
      const backendName = BACKEND_CHAPTER_KEYS[chapter.id];
      const original = Number(fallbackScores[chapter.id]) || 0;
      const finalScore = round1(Number(masteryScores[backendName] ?? original));
      const priority = round1(Number(priorityScores[backendName] ?? 0));
      const penalty = round1(Math.max(0, original - finalScore));

      return {
        ...chapter,
        original,
        finalScore,
        penalty,
        priority,
        status: getStatus(finalScore),
        dependents: dependents[chapter.id]
      };
    })
    .sort((a, b) => b.priority - a.priority || a.finalScore - b.finalScore);

  const dependencyHits = propagationLog
    .map((hit) => ({
      from: FRONTEND_ID_FROM_BACKEND_NAME[hit.from],
      to: FRONTEND_ID_FROM_BACKEND_NAME[hit.to],
      baseScore: hit.S_from,
      weakness: hit.weakness,
      reduction: hit.impact
    }))
    .filter((hit) => hit.from && hit.to);

  return { rows, dependencyHits };
}

function StatCard({ icon: Icon, title, value, caption }) {
  return (
    <div className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm transition hover:-translate-y-1 hover:shadow-md">
      <div className="flex items-center gap-3">
        <div className="rounded-xl bg-blue-50 p-3 text-blue-600"><Icon size={22} /></div>
        <div><p className="text-sm font-bold text-slate-800">{title}</p><p className="text-xs text-slate-500">{caption}</p></div>
      </div>
      <p className="mt-4 truncate text-3xl font-bold text-slate-900">{value}</p>
    </div>
  );
}

function ConceptGraph({ rows, selectedId, setSelectedId }) {
  const rowMap = Object.fromEntries(rows.map((row) => [row.id, row]));
  const edges = chapters.flatMap((chapter) => chapter.dependsOn.map((base) => ({ from: chapterMap[base], to: chapter })));
  return (
    <div className="relative h-[285px] rounded-xl bg-gradient-to-br from-blue-50 via-white to-slate-50">
      <svg className="absolute inset-0 h-full w-full">
        <defs><marker id="arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L0,6 L6,3 z" fill="#8aa8cf" /></marker></defs>
        {edges.map((edge) => {
          const active = selectedId === edge.from.id || selectedId === edge.to.id;
          return <line key={`${edge.from.id}-${edge.to.id}`} x1={`${edge.from.x}%`} y1={`${edge.from.y}%`} x2={`${edge.to.x}%`} y2={`${edge.to.y}%`} stroke={active ? "#2563eb" : "#9fb7d8"} strokeWidth={active ? "3" : "2"} markerEnd="url(#arrow)" />;
        })}
      </svg>
      {chapters.map((chapter) => {
        const row = rowMap[chapter.id];
        const active = selectedId === chapter.id;
        return (
          <button key={chapter.id} onClick={() => setSelectedId(chapter.id)} className={`absolute flex h-12 w-12 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full border-4 text-xs font-bold text-white shadow-md transition hover:scale-110 ${active ? "border-slate-900 ring-4 ring-blue-200" : "border-white"}`} style={{ left: `${chapter.x}%`, top: `${chapter.y}%`, backgroundColor: getNodeColor(row.finalScore) }}>
            {chapter.name.split(" ").map((word) => word[0]).join("").slice(0, 2)}
          </button>
        );
      })}
    </div>
  );
}

function TimelineChart({ rows, setSelectedId }) {
  return (
    <div className="relative h-[275px] rounded-xl bg-white px-5 py-6">
      <div className="absolute left-8 right-6 top-10 bottom-12 bg-[linear-gradient(to_bottom,#e2e8f0_1px,transparent_1px)] bg-[length:100%_52px]" />
      <svg className="absolute left-8 right-6 top-12 h-40 w-[calc(100%-56px)]" viewBox="0 0 600 160" preserveAspectRatio="none">
        <path d="M0 140 C90 70 150 90 230 72 C330 50 400 72 600 18" fill="none" stroke="#2b6cb0" strokeWidth="4" />
      </svg>
      <div className="absolute left-10 right-8 bottom-10 flex h-40 items-end gap-2">
        {rows.map((row, index) => (
          <button key={row.id} onClick={() => setSelectedId(row.id)} className="group flex flex-1 flex-col items-center gap-2">
            <motion.div initial={{ height: 0 }} animate={{ height: `${Math.max(18, row.finalScore * 1.45)}px` }} className="w-full rounded-t-md bg-gradient-to-t from-blue-500 to-emerald-400 group-hover:opacity-80" />
            <span className="text-[10px] font-semibold text-slate-500">{index + 1}</span>
          </button>
        ))}
      </div>
      <div className="absolute left-24 top-24 rounded bg-[#1f5c99] px-3 py-2 text-xs font-bold text-white shadow">Concept Input</div>
      <div className="absolute left-64 top-16 rounded bg-[#1f5c99] px-3 py-2 text-xs font-bold text-white shadow">Dependency Check</div>
      <div className="absolute right-28 top-10 rounded bg-[#1f5c99] px-3 py-2 text-xs font-bold text-white shadow">Priority Generated</div>
    </div>
  );
}

export default function CognitIQMapFrontend() {
  const [scores, setScores] = useState(defaultScores);
  const [activeTab, setActiveTab] = useState("Dashboard");
  const [selectedId, setSelectedId] = useState("integrals");
  const [filter, setFilter] = useState("All");
  const [query, setQuery] = useState("");
  const [activePreset, setActivePreset] = useState("Demo");
  const [backendStatus, setBackendStatus] = useState("Local engine active");
  const [backendData, setBackendData] = useState(null);

  const localResult = useMemo(() => calculateResults(scores), [scores]);
  const rows = backendData?.rows || localResult.rows;
  const dependencyHits = backendData?.dependencyHits || localResult.dependencyHits;

  const orderedRows = rows.slice().sort((a, b) => chapters.findIndex((c) => c.id === a.id) - chapters.findIndex((c) => c.id === b.id));
  const selected = rows.find((row) => row.id === selectedId) || rows[0];
  const testResults = useMemo(() => runLogicTests(), []);
  const testsPassed = testResults.filter((test) => test.passed).length;

  const mastered = rows.filter((row) => row.status === "Mastered").length;
  const inProgress = rows.filter((row) => row.status === "In Progress").length;
  const review = rows.filter((row) => row.status === "Needs Review").length;
  const notStarted = rows.filter((row) => row.status === "Not Started").length;
  const average = Math.round(rows.reduce((total, row) => total + row.finalScore, 0) / rows.length);
  const topFocus = rows[0];
  const riskScore = Math.min(100, Math.round((review + notStarted) * 18 + dependencyHits.length * 10));

  const filteredRows = rows.filter((row) => {
    const statusMatch = filter === "All" || row.status === filter;
    const searchMatch = row.name.toLowerCase().includes(query.toLowerCase());
    return statusMatch && searchMatch;
  });

  const updateScore = (id, value) => {
    setBackendData(null);
    const cleanValue = Math.max(0, Math.min(100, Number(value || 0)));
    setScores((prev) => ({ ...prev, [id]: cleanValue }));
  };

  const applyPreset = (preset) => {
    setBackendData(null);
    setActivePreset(preset);
    setScores(scenarioPresets[preset]);
    setSelectedId("integrals");
  };

  const runBackendAnalysis = async () => {
    try {
      setBackendStatus("Connecting to backend...");
      const backendScores = Object.fromEntries(
        Object.entries(scores).map(([id, score]) => [BACKEND_CHAPTER_KEYS[id], score])
      );

      const response = await fetch(`${API_BASE_URL}/analyze`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ scores: backendScores })
      });

      const data = await response.json();
      if (!response.ok || !data.success) throw new Error(data.message || "Backend returned an error");

      const normalized = normalizeBackendResult(data, scores);
      if (!normalized) throw new Error("Backend response format could not be normalized");

      setBackendData(normalized);
      setBackendStatus("Backend result loaded from Flask");
    } catch (error) {
      setBackendData(null);
      setBackendStatus("Backend unavailable, using local engine");
    }
  };

  const improveTopFocus = () => {
    setBackendData(null);
    setScores((prev) => ({ ...prev, [topFocus.id]: Math.min(100, prev[topFocus.id] + 10) }));
    setSelectedId(topFocus.id);
  };

  const navItems = ["Dashboard", "Concept Analysis", "Revision Suggestions", "Progress Overview", "Logic Tests"];

  return (
    <main className="min-h-screen bg-[#f4f7fb] text-slate-800">
      <nav className="sticky top-0 z-20 border-b border-slate-200 bg-[#243b58] px-8 py-4 text-white shadow-md">
        <div className="mx-auto flex max-w-7xl items-center justify-between">
          <div className="flex items-center gap-3"><div className="rounded-xl bg-cyan-400/20 p-2 text-cyan-300"><Brain size={28} /></div><h1 className="text-xl font-bold tracking-tight">CognitIQ Map</h1></div>
          <div className="hidden items-center gap-8 text-sm font-medium text-slate-200 md:flex">
            {navItems.map((item) => <button key={item} onClick={() => setActiveTab(item)} className={activeTab === item ? "border-b-2 border-white pb-2 text-white" : "pb-2 hover:text-white"}>{item}</button>)}
          </div>
          <div className="flex items-center gap-4"><Bell size={18} /><UserCircle2 size={28} /><span className="text-sm font-semibold">8D5A1</span></div>
        </div>
      </nav>

      <section className="mx-auto max-w-7xl px-6 py-8">
        <div className="mb-7 flex flex-col gap-4 border-b border-slate-200 pb-5 md:flex-row md:items-center md:justify-between">
          <div><h2 className="text-3xl font-bold text-[#243b58]">{activeTab}</h2><p className="mt-2 text-sm text-slate-500">Class 12 Maths only · 8 chapters · backend-ready dependency analytics</p></div>
          <div className="flex flex-wrap gap-2">
            {Object.keys(scenarioPresets).map((preset) => <button key={preset} onClick={() => applyPreset(preset)} className={`rounded-lg px-4 py-2 text-sm font-semibold ${activePreset === preset ? "bg-blue-600 text-white" : "bg-white text-slate-700 border border-slate-200"}`}>{preset}</button>)}
            <button onClick={runBackendAnalysis} className="rounded-lg bg-emerald-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-emerald-700">Run Backend</button>
            <button onClick={() => { setBackendData(null); setScores(defaultScores); }} className="flex items-center gap-2 rounded-lg bg-slate-900 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-slate-800"><RotateCcw size={16} /> Reset</button>
          </div>
        </div>

        {activeTab === "Dashboard" && <>
          <div className="mb-6 rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
            <div className="grid gap-6 lg:grid-cols-[1.1fr_0.9fr]">
              <div className="flex flex-col justify-center">
                <div className="mb-3 inline-flex w-fit items-center gap-2 rounded-full bg-blue-50 px-3 py-1 text-xs font-bold text-blue-600"><Sparkles size={14} /> {backendStatus}</div>
                <h1 className="text-3xl font-bold text-[#243b58]">Welcome to CognitIQ Map!</h1>
                <p className="mt-2 text-lg font-semibold text-blue-500">Analyze and improve Class 12 Mathematics proficiency</p>
                <p className="mt-3 max-w-xl text-sm leading-6 text-slate-500">The system models chapter dependencies, detects weak foundations, applies 20% weakness propagation, and generates revision priority in real time.</p>
                <div className="mt-5 flex flex-wrap gap-3">
                  <button onClick={() => setSelectedId(topFocus.id)} className="rounded-lg bg-blue-500 px-5 py-2 text-sm font-bold text-white shadow hover:bg-blue-600">Start Analysis</button>
                  <button onClick={improveTopFocus} className="rounded-lg border border-blue-200 bg-blue-50 px-5 py-2 text-sm font-bold text-blue-700 hover:bg-blue-100"><Wand2 className="mr-2 inline" size={16}/>Simulate +10</button>
                  <button onClick={() => window.print()} className="rounded-lg border border-slate-200 bg-white px-5 py-2 text-sm font-bold text-slate-700 hover:bg-slate-50"><Download className="mr-2 inline" size={16}/>Print Report</button>
                </div>
              </div>
              <div className="rounded-2xl bg-gradient-to-br from-blue-50 to-white p-5"><ConceptGraph rows={rows} selectedId={selectedId} setSelectedId={setSelectedId} /></div>
            </div>
          </div>
          <div className="grid gap-5 md:grid-cols-5">
            <StatCard icon={BarChart3} title="Average Mastery" value={`${average}%`} caption="After propagation" />
            <StatCard icon={Network} title="Active Reductions" value={dependencyHits.length} caption="Triggered links" />
            <StatCard icon={Target} title="Top Focus" value={topFocus.name} caption="Highest priority" />
            <StatCard icon={Flame} title="Risk Index" value={`${riskScore}%`} caption="Weakness pressure" />
            <StatCard icon={CheckCircle2} title="Tests Passed" value={`${testsPassed}/${testResults.length}`} caption="Logic verified" />
          </div>
        </>}

        {activeTab === "Concept Analysis" && <div className="grid gap-5 lg:grid-cols-[0.85fr_1.15fr]">
          <div className="rounded-xl border border-slate-200 bg-white shadow-sm"><div className="flex items-center justify-between border-b border-slate-200 px-5 py-4"><h3 className="font-bold text-[#243b58]">Concept Weakness Analysis</h3><Network size={18} className="text-blue-500" /></div><div className="p-5"><ConceptGraph rows={rows} selectedId={selectedId} setSelectedId={setSelectedId} /><div className="mt-4 rounded-lg bg-slate-50 p-4 text-sm"><p className="font-bold text-[#243b58]">Selected: {selected.name}</p><p className="mt-1 text-slate-600">Original {selected.original}% · Adjusted {selected.finalScore}% · Penalty {selected.penalty}%</p><p className="mt-1 text-slate-600">Depends on: {selected.dependsOn.length ? selected.dependsOn.map((id) => chapterMap[id].name).join(", ") : "None"}</p><p className="mt-1 text-slate-600">Controls: {selected.dependents.length ? selected.dependents.map((id) => chapterMap[id].name).join(", ") : "None"}</p></div></div></div>
          <div className="rounded-xl border border-slate-200 bg-white shadow-sm"><div className="flex items-center justify-between border-b border-slate-200 px-5 py-4"><h3 className="font-bold text-[#243b58]">Dependency Reduction Log</h3></div><div className="divide-y divide-slate-100">{dependencyHits.length ? dependencyHits.map((hit, i) => <div key={i} className="flex items-center justify-between px-5 py-4"><div className="flex items-center gap-3"><div className="rounded-lg bg-blue-50 p-2 text-blue-600"><FileText size={18}/></div><div><p className="font-semibold text-slate-800">{chapterMap[hit.from].name} → {chapterMap[hit.to].name}</p><p className="text-xs text-slate-500">Weakness {hit.weakness}; reduction {hit.reduction}</p></div></div><span className="text-xs text-slate-400">live</span></div>) : <p className="px-5 py-4 text-sm text-slate-500">No reductions triggered.</p>}</div></div>
        </div>}

        {activeTab === "Revision Suggestions" && <div className="grid gap-5 lg:grid-cols-[1.15fr_0.85fr]">
          <div className="rounded-xl border border-slate-200 bg-white shadow-sm"><div className="flex flex-wrap items-center justify-between gap-3 border-b border-slate-200 px-5 py-4"><h3 className="font-bold text-[#243b58]">Focus Areas for Revision</h3><div className="flex gap-2"><div className="relative"><Search className="absolute left-3 top-2.5 h-4 w-4 text-slate-400"/><input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Search chapter" className="rounded-md border border-slate-200 py-2 pl-9 pr-3 text-sm outline-none" /></div><select value={filter} onChange={(e) => setFilter(e.target.value)} className="rounded-md border border-slate-200 px-3 py-2 text-sm"><option>All</option><option>Mastered</option><option>In Progress</option><option>Needs Review</option><option>Not Started</option></select></div></div><div className="divide-y divide-slate-100">{filteredRows.map((row) => <button key={row.id} onClick={() => setSelectedId(row.id)} className={`flex w-full items-center justify-between gap-4 px-5 py-3 text-left hover:bg-slate-50 ${selectedId === row.id ? "bg-blue-50" : ""}`}><div><p className="font-semibold text-slate-800">{row.name}</p><p className="mt-1 text-xs text-slate-500">Original {row.original}% · Adjusted {row.finalScore}% · Priority {row.priority}</p></div><span className={`rounded-lg border px-3 py-1 text-xs font-bold ${getStatusStyle(row.status)}`}>{row.finalScore}</span></button>)}</div></div>
          <div className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm"><h3 className="font-bold text-[#243b58]">Revision Plan Generator</h3><div className="mt-4 grid gap-3">{rows.slice(0, 3).map((row, index) => <div key={row.id} className="rounded-lg border border-slate-200 bg-slate-50 p-4"><p className="text-xs font-bold text-blue-600">Step {index + 1}</p><h4 className="mt-1 font-bold text-slate-800">Revise {row.name}</h4><p className="mt-1 text-sm text-slate-500">Priority {row.priority}. Current adjusted mastery is {row.finalScore}%.</p></div>)}</div></div>
        </div>}

        {activeTab === "Progress Overview" && <div className="grid gap-5 lg:grid-cols-[1.35fr_0.65fr]">
          <div className="rounded-xl border border-slate-200 bg-white shadow-sm"><div className="flex items-center justify-between border-b border-slate-200 px-5 py-4"><h3 className="font-bold text-[#243b58]">Learning Timeline</h3><span className="rounded-full bg-blue-50 px-3 py-1 text-xs font-bold text-blue-600">Interactive</span></div><div className="p-5"><TimelineChart rows={orderedRows} setSelectedId={setSelectedId} /></div></div>
          <div className="rounded-xl border border-slate-200 bg-white shadow-sm"><div className="border-b border-slate-200 px-5 py-4"><h3 className="font-bold text-[#243b58]">Mastery Breakdown</h3></div><div className="p-5"><div className="mx-auto grid h-44 w-44 place-items-center rounded-full bg-[conic-gradient(#38a169_0_45%,#3182ce_45%_75%,#f59e0b_75%_90%,#e53e3e_90%_100%)] shadow-inner"><div className="grid h-24 w-24 place-items-center rounded-full bg-white text-center"><span className="text-2xl font-bold text-slate-800">{average}%</span></div></div><div className="mt-5 space-y-2 text-sm"><p><span className="mr-2 inline-block h-3 w-3 rounded-sm bg-emerald-500" /> Mastered: {mastered}</p><p><span className="mr-2 inline-block h-3 w-3 rounded-sm bg-blue-500" /> In Progress: {inProgress}</p><p><span className="mr-2 inline-block h-3 w-3 rounded-sm bg-amber-500" /> Needs Review: {review}</p><p><span className="mr-2 inline-block h-3 w-3 rounded-sm bg-red-500" /> Not Started: {notStarted}</p></div></div></div>
        </div>}

        {activeTab === "Logic Tests" && <div className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm"><h3 className="font-bold text-[#243b58]">Logic Test Suite</h3><div className="mt-4 grid gap-3 md:grid-cols-2">{testResults.map((test, index) => <div key={test.name} className="rounded-lg border border-slate-200 p-4"><div className="flex justify-between gap-3"><p className="font-semibold text-slate-800">Test {index + 1}: {test.name}</p><span className={`rounded-full px-3 py-1 text-xs font-bold ${test.passed ? "bg-emerald-100 text-emerald-700" : "bg-red-100 text-red-700"}`}>{test.passed ? "PASS" : "FAIL"}</span></div><p className="mt-2 text-xs text-slate-500">Expected: {test.expected.finalScore}% · Actual: {test.actualScore}% · Reductions: {test.actualReductions}</p></div>)}</div></div>}

        <div className="mt-6 rounded-xl border border-slate-200 bg-white shadow-sm">
          <div className="flex items-center justify-between border-b border-slate-200 px-5 py-4"><h3 className="font-bold text-[#243b58]">Student Score Input</h3><button onClick={() => { setBackendData(null); setScores(Object.fromEntries(chapters.map((c) => [c.id, 60]))); }} className="text-xs font-bold text-blue-600"><RefreshCcw className="mr-1 inline" size={14}/>Set all 60</button></div>
          <div className="grid gap-4 p-5 md:grid-cols-2 lg:grid-cols-4">{chapters.map((chapter) => <div key={chapter.id} className={selectedId === chapter.id ? "rounded-lg bg-blue-50 p-3" : "rounded-lg bg-slate-50 p-3"}><div className="mb-1 flex items-center justify-between text-sm"><button onClick={() => setSelectedId(chapter.id)} className="font-semibold text-slate-700 hover:text-blue-600">{chapter.name}</button><input type="number" min="0" max="100" value={scores[chapter.id]} onChange={(event) => updateScore(chapter.id, event.target.value)} className="w-16 rounded-md border border-slate-200 px-2 py-1 text-right text-sm" /></div><input type="range" min="0" max="100" value={scores[chapter.id]} onChange={(event) => updateScore(chapter.id, event.target.value)} className="w-full accent-blue-600" /></div>)}</div>
          </div>
      </section>
    </main>
  );
}
