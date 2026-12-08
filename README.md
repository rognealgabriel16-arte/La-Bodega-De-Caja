<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<title>La Bodeguita De Caja</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script crossorigin src="https://unpkg.com/react@18.3.1/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone@7.25.6/babel.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<style>html,body{margin:0;padding:0;}#root{min-height:100vh;}</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel" data-presets="react">
const { useState, useEffect, useMemo, useRef } = React;
function Icon(props) {
  const { size = 16, color, style, className, children, viewBox = "0 0 24 24", ...rest } = props;
  return (
    <svg width={size} height={size} viewBox={viewBox} fill="none" stroke="currentColor" strokeWidth="2"
      strokeLinecap="round" strokeLinejoin="round" style={{ color: color, flexShrink: 0, ...style }} className={className} {...rest}>
      {children}
    </svg>
  );
}
const Package = (p) => <Icon {...p}><path d="M21 8l-9-5-9 5 9 5 9-5z"/><path d="M3 8v8l9 5 9-5V8"/><path d="M12 13v8"/></Icon>;
const ShoppingCart = (p) => <Icon {...p}><circle cx="9" cy="20" r="1.3"/><circle cx="18" cy="20" r="1.3"/><path d="M2 3h2l2.6 12.6a2 2 0 002 1.6h8.8a2 2 0 002-1.6L21 7H6"/></Icon>;
const Users = (p) => <Icon {...p}><circle cx="9" cy="8" r="3.5"/><path d="M2 20c0-3.5 3-6 7-6s7 2.5 7 6"/><circle cx="18" cy="9" r="3"/><path d="M15 14.5c2.8.5 5 2.7 5 5.5"/></Icon>;
const ClipboardList = (p) => <Icon {...p}><rect x="5" y="4" width="14" height="17" rx="2"/><rect x="9" y="2.5" width="6" height="3" rx="1"/><path d="M8.5 11h7M8.5 14.5h7M8.5 18h4"/></Icon>;
const Star = (p) => <Icon {...p}><path d="M12 2.5l2.9 6 6.6.9-4.8 4.6 1.2 6.5L12 17.6l-5.9 3.1 1.2-6.5-4.8-4.6 6.6-.9z"/></Icon>;
const BarChart3 = (p) => <Icon {...p}><path d="M4 20V10M12 20V4M20 20v-7"/><path d="M2 20h20"/></Icon>;
const Plus = (p) => <Icon {...p}><path d="M12 5v14M5 12h14"/></Icon>;
const Trash2 = (p) => <Icon {...p}><path d="M4 7h16M9 7V4.5A1.5 1.5 0 0110.5 3h3A1.5 1.5 0 0115 4.5V7M18.5 7l-.8 12a2 2 0 01-2 1.8H8.3a2 2 0 01-2-1.8L5.5 7"/><path d="M10 11v6M14 11v6"/></Icon>;
const Pencil = (p) => <Icon {...p}><path d="M14.5 4.5l5 5L8 21l-5 1 1-5z"/></Icon>;
const X = (p) => <Icon {...p}><path d="M5 5l14 14M19 5L5 19"/></Icon>;
const Check = (p) => <Icon {...p}><path d="M4 12l5 5 11-11"/></Icon>;
const Search = (p) => <Icon {...p}><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></Icon>;
const RefreshCw = (p) => <Icon {...p}><path d="M3 12a9 9 0 0115-6.7L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 01-15 6.7L3 16"/><path d="M3 21v-5h5"/></Icon>;
const Menu = (p) => <Icon {...p}><path d="M3 6h18M3 12h18M3 18h18"/></Icon>;
const Store = (p) => <Icon {...p}><path d="M3 9l1.5-5h15L21 9"/><path d="M4 9v10h16V9"/><path d="M4 9a2.5 2.5 0 005 0 2.5 2.5 0 005 0 2.5 2.5 0 005 0M9 19v-5h6v5"/></Icon>;
const CreditCard = (p) => <Icon {...p}><rect x="2.5" y="5" width="19" height="14" rx="2"/><path d="M2.5 10h19"/><path d="M6 15h4"/></Icon>;
const Eye = (p) => <Icon {...p}><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7z"/><circle cx="12" cy="12" r="3"/></Icon>;
const EyeOff = (p) => <Icon {...p}><path d="M3 3l18 18"/><path d="M10.6 5.2A10.4 10.4 0 0112 5c6.5 0 10 7 10 7a15.6 15.6 0 01-4.2 4.9M6.6 6.6C3.9 8.3 2 12 2 12s3.5 7 10 7a9.8 9.8 0 005.4-1.6"/><path d="M9.9 9.9a3 3 0 004.2 4.2"/></Icon>;
const Wallet = (p) => <Icon {...p}><path d="M3 7a2 2 0 012-2h13a1 1 0 011 1v3"/><path d="M3 7v11a2 2 0 002 2h14a1 1 0 001-1v-7a1 1 0 00-1-1H8a2 2 0 110-4h11"/><circle cx="16" cy="14" r="1"/></Icon>;
const ClipboardCheck = (p) => <Icon {...p}><rect x="5" y="4" width="14" height="17" rx="2"/><rect x="9" y="2.5" width="6" height="3" rx="1"/><path d="M9 13l2 2 4-4.5"/></Icon>;
const Settings = (p) => <Icon {...p}><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.7 1.7 0 00.3 1.9l.1.1a2 2 0 11-2.8 2.8l-.1-.1a1.7 1.7 0 00-1.9-.3 1.7 1.7 0 00-1 1.6v.2a2 2 0 11-4 0v-.1a1.7 1.7 0 00-1.1-1.6 1.7 1.7 0 00-1.9.3l-.1.1a2 2 0 11-2.8-2.8l.1-.1a1.7 1.7 0 00.3-1.9 1.7 1.7 0 00-1.6-1H4a2 2 0 110-4h.1A1.7 1.7 0 005.7 9a1.7 1.7 0 00-.3-1.9l-.1-.1a2 2 0 112.8-2.8l.1.1a1.7 1.7 0 001.9.3H10a1.7 1.7 0 001-1.6V2.8a2 2 0 114 0v.1a1.7 1.7 0 001 1.6 1.7 1.7 0 001.9-.3l.1-.1a2 2 0 112.8 2.8l-.1.1a1.7 1.7 0 00-.3 1.9V9a1.7 1.7 0 001.6 1h.2a2 2 0 110 4h-.1a1.7 1.7 0 00-1.6 1z"/></Icon>;
const LogOut = (p) => <Icon {...p}><path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4"/><path d="M16 17l5-5-5-5"/><path d="M21 12H9"/></Icon>;
const MessageCircle = (p) => <Icon {...p}><path d="M21 11.5a8.4 8.4 0 01-8.5 8.4 8.6 8.6 0 01-3.8-.9L3 21l1.9-5.6a8.3 8.3 0 01-1-4 8.4 8.4 0 018.5-8.4 8.4 8.4 0 018.6 8.5z"/></Icon>;
const Copy = (p) => <Icon {...p}><rect x="9" y="9" width="12" height="12" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></Icon>;
const FileText = (p) => <Icon {...p}><path d="M6 2h8l5 5v13a1 1 0 01-1 1H6a1 1 0 01-1-1V3a1 1 0 011-1z"/><path d="M14 2v5h5"/><path d="M8 13h8M8 17h8M8 9h3"/></Icon>;
const AlertTriangle = (p) => <Icon {...p}><path d="M10.3 3.9L1.8 18a2 2 0 001.7 3h17a2 2 0 001.7-3L13.7 3.9a2 2 0 00-3.4 0z"/><path d="M12 9v4M12 17h.01"/></Icon>;
const Lock = (p) => <Icon {...p}><rect x="4" y="11" width="16" height="10" rx="2"/><path d="M8 11V7a4 4 0 118 0v4"/></Icon>;
const RotateCcw = (p) => <Icon {...p}><path d="M3 12a9 9 0 109-9 9.8 9.8 0 00-7 3L3 8"/><path d="M3 3v5h5"/></Icon>;
const Minus = (p) => <Icon {...p}><path d="M5 12h14"/></Icon>;
const Sun = (p) => <Icon {...p}><circle cx="12" cy="12" r="4.5"/><path d="M12 2v2M12 20v2M4.2 4.2l1.4 1.4M18.4 18.4l1.4 1.4M2 12h2M20 12h2M4.2 19.8l1.4-1.4M18.4 5.6l1.4-1.4"/></Icon>;
const Moon = (p) => <Icon {...p}><path d="M20 14.5a8.5 8.5 0 11-9-11.5 7 7 0 009 11.5z"/></Icon>;
const Camera = (p) => <Icon {...p}><path d="M4 8a1 1 0 011-1h2l1.2-2h7.6L17 7h2a1 1 0 011 1v10a1 1 0 01-1 1H5a1 1 0 01-1-1z"/><circle cx="12" cy="13" r="3.5"/></Icon>;
const CalendarIcon = (p) => <Icon {...p}><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M16 3v4M8 3v4M3 10h18"/></Icon>;
const ImageOff = (p) => <Icon {...p}><path d="M3 3l18 18"/><path d="M21 15V5a1 1 0 00-1-1H8"/><path d="M3 7v12a1 1 0 001 1h12"/><circle cx="9" cy="9" r="1.7"/><path d="M4 17l4.5-5 3 3 2-2.3 2.8 3"/></Icon>;


const SUPABASE_URL = "https://zhxemnmnstvfhwykdwnj.supabase.co";
const SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InpoeGVtbm1uc3R2Zmh3eWtkd25qIiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTExMTY0MzgsImV4cCI6MjEwNjY5MjQzOH0.x-cCHd_-ilDHHER36UXSkoVH5_hX5k-QLEJA4_CiVmw";
const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

const K = { products: "products", clients: "clients", sales: "sales", counts: "counts", config: "app_config" };

// Fecha en que se completó el pago: venta pagada al momento = su fecha; venta a crédito = fecha del último abono.
const salePaidDate = (s) => {
  if (s.status === "pagado") return s.date;
  const dates = (s.payments || []).map((p) => p.date).filter(Boolean).sort();
  return dates.length ? dates[dates.length - 1] : s.date;
};
const pad2 = (n) => String(n).padStart(2, "0");
const dayKeyOf = (iso) => { const d = new Date(iso); return d.getFullYear() + "-" + pad2(d.getMonth() + 1) + "-" + pad2(d.getDate()); };
const fmtDay = (k) => k.split("-").reverse().join("/");
const MESES = ["enero", "febrero", "marzo", "abril", "mayo", "junio", "julio", "agosto", "septiembre", "octubre", "noviembre", "diciembre"];
const sortedItems = (items) => items.slice().sort((a, b) => a.name.localeCompare(b.name, "es"));
const uid = () => Math.random().toString(36).slice(2, 10) + Date.now().toString(36).slice(-4);
function mergeSaleItems(existing, additions) {
  const result = existing.map((i) => ({ ...i }));
  additions.forEach((add) => {
    const idx = result.findIndex((i) => i.productId === add.productId);
    if (idx >= 0) result[idx] = { ...result[idx], qty: result[idx].qty + add.qty, unitPriceUsd: add.unitPriceUsd, unitCostUsd: add.unitCostUsd, addedAt: add.addedAt, addedRate: add.addedRate };
    else result.push(add);
  });
  return result;
}
const nowIso = () => new Date().toISOString();
const today = () => new Date().toISOString().slice(0, 10);
const monthKey = (iso) => (iso || nowIso()).slice(0, 7);
const num = (v) => { const n = Number(v); return Number.isFinite(n) ? n : 0; };
const usd = (n) => "$" + num(n).toLocaleString("es-VE", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
const bs = (n) => num(n).toLocaleString("es-VE", { minimumFractionDigits: 2, maximumFractionDigits: 2 }) + " Bs";
const MONTHS = ["ene", "feb", "mar", "abr", "may", "jun", "jul", "ago", "sep", "oct", "nov", "dic"];
const fmtDateTime = (iso) => {
  if (!iso) return "—";
  const d = new Date(iso);
  const fecha = d.toLocaleDateString("es-VE", { day: "2-digit", month: "2-digit", year: "numeric" });
  const hora = d.toLocaleTimeString("es-VE", { hour: "2-digit", minute: "2-digit" });
  return fecha + " · " + hora;
};
const waPhone = (raw) => {
  let p = String(raw || "").replace(/\D/g, "");
  if (!p) return "";
  if (p.startsWith("0")) p = "58" + p.slice(1);
  else if (!p.startsWith("58") && p.length === 10) p = "58" + p;
  return p;
};

const isSettled = (s) => s.status === "pagado" || num(s.paidAmountUsd) >= num(s.totalUsd) - 0.005;

const parseVeNumber = (t) => {
  let x = String(t).replace(/[^\d.,]/g, "");
  if (x.indexOf(",") >= 0) x = x.replace(/\./g, "").replace(",", ".");
  return Number(x);
};
const parseBcvHtml = (html) => {
  let m = html.match(/id="dolar"[\s\S]*?<strong>\s*([\d.,]+)\s*<\/strong>/i);
  if (!m) m = html.match(/USD[\s\S]{0,400}?<strong>\s*([\d.,]+)\s*<\/strong>/i);
  return m ? parseVeNumber(m[1]) : 0;
};
const BCV_URL = "https://www.bcv.org.ve/";
const parseBcvDate = (html) => { const m = html.match(/date-display-single[^>]*>\s*([^<]+?)\s*</i); return m ? m[1] : ""; };
const parseBcvText = (t) => { const m = t.match(/USD\D{0,80}?(\d{1,3}(?:\.\d{3})*,\d{2,8}|\d+[.,]\d{2,8})/); return m ? parseVeNumber(m[1]) : 0; };
const jsonRate = (data) => {
  const keys = ["promedio", "price", "precio", "tasa", "venta", "valor", "usd", "USD", "rate"];
  const walk = (o, depth) => {
    if (!o || typeof o !== "object" || depth > 5) return 0;
    for (const k of keys) {
      if (k in o) {
        const v = o[k];
        const n = typeof v === "number" ? v : typeof v === "string" ? parseVeNumber(v) : typeof v === "object" ? walk(v, depth + 1) : 0;
        if (n > 1) return n;
      }
    }
    for (const k of Object.keys(o)) { if (o[k] && typeof o[k] === "object") { const n = walk(o[k], depth + 1); if (n > 1) return n; } }
    return 0;
  };
  return walk(data, 0);
};
const RATE_SOURCES = [
  { name: "BCV", type: "html", url: () => "https://api.allorigins.win/raw?disableCache=true&url=" + encodeURIComponent(BCV_URL) },
  { name: "BCV", type: "html", url: () => "https://corsproxy.io/?url=" + encodeURIComponent(BCV_URL) },
  { name: "BCV", type: "html", url: () => "https://api.codetabs.com/v1/proxy?quest=" + encodeURIComponent(BCV_URL) },
  { name: "BCV", type: "text", generic: true, url: () => "https://r.jina.ai/" + BCV_URL },
  { name: "DolarApi", type: "json", generic: true, url: () => "https://ve.dolarapi.com/v1/dolares/oficial?_=" + Date.now() },
  { name: "api-bcv", type: "json", generic: true, url: () => "https://api-bcv-sigma.vercel.app/api/tasa/USD" },
  { name: "pyDolarVE", type: "json", generic: true, url: () => "https://pydolarve.org/api/v2/dollar?page=bcv&monitor=usd" },
];
const reminderMessage = (config) => "Te saluda “" + config.businessName + "”\nRecordatorio de pago -Chucherias.\n¡Gracias por tu preferencia! Cualquier duda, aquí estoy. 😊";

// Persistencia en Supabase. Cada tabla (products, clients, sales, counts) guarda
// una fila por registro (columna jsonb "data"); app_config guarda una sola fila por usuario.
const savedRows = {}; // por tabla: id -> contenido (texto) tal como está guardado en la base de datos
const saveQueue = {};
// Si algo falla al cargar, se lanza un error: NUNCA se devuelve una lista vacía "por defecto".
async function loadTable(userId, table) {
  if (table === "app_config") {
    const { data, error } = await sb.from("app_config").select("data").eq("user_id", userId).maybeSingle();
    if (error) throw error;
    return data ? data.data : null;
  }
  const { data, error } = await sb.from(table).select("data").eq("user_id", userId);
  if (error || !data) throw (error || new Error("Respuesta vacía de la base de datos"));
  savedRows[table] = new Map(data.map((row) => [row.data && row.data.id, JSON.stringify(row.data)]));
  return data.map((row) => row.data);
}
// Guarda SOLO lo que cambió: envía únicamente los registros nuevos o modificados, y borra únicamente lo que tú eliminaste.
function saveTable(userId, table, value) {
  const run = async () => {
    try {
      if (table === "app_config") {
        const { error } = await sb.from("app_config").upsert({ user_id: userId, data: value, updated_at: new Date().toISOString() });
        if (error) console.error("no se pudo guardar la configuración", error);
        return;
      }
      const known = savedRows[table] || new Map();
      const curr = new Map(value.map((o) => [o.id, JSON.stringify(o)]));
      const changed = value.filter((o) => known.get(o.id) !== curr.get(o.id));
      const removed = [...known.keys()].filter((id) => !curr.has(id));
      if (known.size >= 3 && removed.length === known.size) { console.error("Se bloqueó un borrado total accidental en", table); return; }
      if (changed.length > 0) {
        const { error } = await sb.from(table).upsert(changed.map((obj) => ({ id: obj.id, user_id: userId, data: obj })), { onConflict: "id" });
        if (error) { console.error("no se pudo guardar", table, error); return; }
      }
      if (removed.length > 0) {
        const { error } = await sb.from(table).delete().eq("user_id", userId).in("id", removed);
        if (error) { console.error("no se pudo borrar", table, error); return; }
      }
      savedRows[table] = curr;
    } catch (e) { console.error("no se pudo guardar", table, e); }
  };
  saveQueue[table] = (saveQueue[table] || Promise.resolve()).then(run);
  return saveQueue[table];
}
// Copia de seguridad automática en este dispositivo (por si la base de datos llegara a aparecer vacía)
const snapKey = (uid) => "bodeguita_snapshot_" + uid;
const writeSnapshot = (uid, data) => {
  try {
    let s = JSON.stringify({ t: new Date().toISOString(), ...data });
    if (s.length > 3000000) s = JSON.stringify({ t: new Date().toISOString(), ...data, products: data.products.map((p) => ({ ...p, photo: "" })) });
    localStorage.setItem(snapKey(uid), s);
  } catch (e) { /* sin espacio: se omite */ }
};
const readSnapshot = (uid) => { try { const s = localStorage.getItem(snapKey(uid)); return s ? JSON.parse(s) : null; } catch (e) { return null; } };

function Field({ label, children }) {
  return (
    <label className="block mb-3">
      <span className="block text-xs mb-1" style={{ color: "var(--ink-soft)" }}>{label}</span>
      {children}
    </label>
  );
}

const inputCls = "w-full px-3 py-2 text-sm rounded-md outline-none";
const inputStyle = { background: "var(--cream)", border: "1px solid var(--kraft-dark)", color: "var(--ink)" };
function TextInput(props) {
  return <input {...props} className={inputCls + " " + (props.className || "")} style={{ ...inputStyle, ...(props.style || {}) }} />;
}
function Select(props) {
  return <select {...props} className={inputCls + " " + (props.className || "")} style={{ ...inputStyle, ...(props.style || {}) }} />;
}

function Btn({ children, variant = "ink", onClick, type, className = "", disabled, title }) {
  const styles = {
    ink: { background: "var(--ink)", color: "var(--cream)" },
    stamp: { background: "var(--stamp)", color: "#fff" },
    ghost: { background: "transparent", color: "var(--ink)", border: "1px solid var(--kraft-dark)" },
    danger: { background: "transparent", color: "var(--stamp)", border: "1px solid var(--stamp)" },
    limon: { background: "var(--limon)", color: "#fff" },
  };
  return (
    <button
      type={type || "button"} onClick={onClick} disabled={disabled} title={title}
      className={"px-3 py-2 rounded-md text-sm font-medium inline-flex items-center gap-1.5 transition active:scale-[0.97] disabled:opacity-40 " + className}
      style={styles[variant]}
    >
      {children}
    </button>
  );
}

function Modal({ title, onClose, children, wide }) {
  return (
    <div className="fixed inset-0 z-50 flex items-start md:items-center justify-center p-3 overflow-y-auto" style={{ background: "rgba(30,22,14,0.45)" }} onClick={onClose}>
      <div onClick={(e) => e.stopPropagation()} className={"w-full rounded-lg my-6 " + (wide ? "max-w-2xl" : "max-w-md")} style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <div className="flex items-center justify-between px-5 py-3" style={{ borderBottom: "1px solid var(--kraft-dark)" }}>
          <h3 style={{ fontFamily: "var(--font-display)" }} className="text-lg">{title}</h3>
          <button onClick={onClose} aria-label="Cerrar"><X size={18} /></button>
        </div>
        <div className="p-5">{children}</div>
      </div>
    </div>
  );
}

function StatCard({ label, value, sub, icon: Icon, tone, onClick, onToggleEye, eyeOn }) {
  const tones = { ink: "var(--ink)", stamp: "var(--stamp)", limon: "var(--limon)", caramel: "var(--caramel)" };
  return (
    <div
      className="rounded-lg p-4 text-left w-full"
      style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)", cursor: onClick ? "pointer" : "default", position: "relative" }}
      onClick={onClick}
      role={onClick ? "button" : undefined}
    >
      <div className="flex items-center justify-between mb-2">
        <span className="text-xs" style={{ color: "var(--ink-soft)" }}>{label}</span>
        {Icon && <Icon size={16} style={{ color: tones[tone] || "var(--ink-soft)" }} />}
      </div>
      <div className="text-xl" style={{ fontFamily: "var(--font-mono)", color: tones[tone] || "var(--ink)" }}>{value}</div>
      {sub && <div className="text-xs mt-1" style={{ color: "var(--ink-soft)", paddingRight: onToggleEye ? 30 : 0 }}>{sub}</div>}
      {onToggleEye && (
        <button onClick={(e) => { e.stopPropagation(); onToggleEye(); }} aria-label={eyeOn ? "Ocultar monto" : "Mostrar monto"} title={eyeOn ? "Ocultar monto" : "Mostrar monto"}
          style={{ position: "absolute", right: 10, bottom: 10, padding: 4, color: "var(--ink-soft)" }}>
          {eyeOn ? <Eye size={20} /> : <EyeOff size={20} />}
        </button>
      )}
    </div>
  );
}

function Empty({ text, cta, onClick }) {
  return (
    <div className="text-center py-14 rounded-lg" style={{ border: "1px dashed var(--kraft-dark)" }}>
      <p className="text-sm mb-3" style={{ color: "var(--ink-soft)" }}>{text}</p>
      {cta && <Btn variant="stamp" onClick={onClick}><Plus size={16} />{cta}</Btn>}
    </div>
  );
}

const GlobalStyle = () => (
  <style>{`
    @import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@500;600&display=swap');
    :root{
      --pagebg:#FFFFFF; --cream:#F2EDE0; --cream-soft:#E4DCC8; --kraft:#E9E3D3; --kraft-dark:#DDD6C4;
      --ink:#14181F; --ink-soft:#5B6472;
      --chrometext:#E7EEFC; --chrometext-soft:#B7C6E8; --sidebarbg:#142850; --sidebar-active:#2F6FE0;
      --stamp:#E8752B; --limon:#219653; --caramel:#2F6FE0;
      --font-display:'Fraunces',serif; --font-body:'IBM Plex Sans',sans-serif; --font-mono:'IBM Plex Mono',monospace;
    }
    .ledger-row:nth-child(even){ background: rgba(120,120,120,0.045); }
    .ledger-row.low{ background: rgba(232,117,43,0.10) !important; }
    table.ledger td, table.ledger th{ padding:8px 10px; font-size:13px; }
    table.ledger th{ text-align:left; color:var(--ink-soft); font-weight:500; border-bottom:1px solid var(--kraft-dark); }
    table.ledger td{ border-bottom:1px solid var(--kraft-dark); }
    .invoice-print, .invoice-print table.ledger td, .invoice-print table.ledger th { font-weight:600; font-size:14.5px; }
    .invoice-print b, .invoice-print strong { font-weight:800; }
    h2{ color: var(--ink); font-size:1.6rem; font-weight:600; }
    .tab-btn{ display:flex; align-items:center; gap:10px; padding:11px 14px; border-radius:8px; font-size:15px; font-weight:500; color:var(--chrometext-soft); }
    .tab-btn.active{ background:var(--sidebar-active); color:#fff; }
    .tab-btn:not(.active):hover{ background:rgba(255,255,255,0.08); color:var(--chrometext); }
    .thumb{ width:40px; height:40px; border-radius:6px; object-fit:cover; border:1px solid var(--kraft-dark); flex-shrink:0; }
    .thumb-placeholder{ width:40px; height:40px; border-radius:6px; display:flex; align-items:center; justify-content:center; background:var(--kraft); flex-shrink:0; }
  `}</style>
);

// ---------------------------------------------------------------------------
// LOGIN GATE
// ---------------------------------------------------------------------------
function LoginGate({ children }) {
  const [session, setSession] = useState(undefined); // undefined = cargando, null = sin sesión, objeto = con sesión
  const [recovering, setRecovering] = useState(false);
  const [mode, setMode] = useState("login"); // login | create | forgot | code
  const [email, setEmail] = useState(""); const [p, setP] = useState(""); const [p2, setP2] = useState(""); const [code, setCode] = useState("");
  const [err, setErr] = useState(""); const [info, setInfo] = useState(""); const [busy, setBusy] = useState(false);

  useEffect(() => {
    sb.auth.getSession().then(({ data }) => setSession(data.session || null));
    const { data: sub } = sb.auth.onAuthStateChange((event, s) => {
      setSession(s);
      if (event === "PASSWORD_RECOVERY") setRecovering(true);
    });
    return () => sub.subscription.unsubscribe();
  }, []);

  if (session === undefined) {
    return <div className="flex items-center justify-center py-20" style={{ color: "var(--ink-soft)", background: "var(--kraft)", minHeight: "100vh" }}>Cargando…</div>;
  }
  if (session && !recovering) return children(session.user.id);

  const go = (m) => { setMode(m); setErr(""); setInfo(""); };
  const niceError = (error) => {
    const msg = String((error && error.message) || "");
    if (/rate|seconds|too many|limit/i.test(msg)) return "Espera un momento antes de pedir otro código e inténtalo de nuevo.";
    return msg || "Ocurrió un error. Inténtalo de nuevo.";
  };

  const submitCreate = async () => {
    setErr("");
    if (!email.trim() || p.length < 6) { setErr("Escribe un correo válido y una clave de al menos 6 caracteres."); return; }
    if (p !== p2) { setErr("Las claves no coinciden."); return; }
    setBusy(true);
    const { error } = await sb.auth.signUp({ email: email.trim(), password: p });
    setBusy(false);
    if (error) setErr(error.message);
  };
  const submitLogin = async () => {
    setErr("");
    setBusy(true);
    const { error } = await sb.auth.signInWithPassword({ email: email.trim(), password: p });
    setBusy(false);
    if (error) setErr("Correo o clave incorrectos.");
  };
  const sendCode = async () => {
    setErr(""); setInfo("");
    if (!email.trim()) { setErr("Escribe el correo con el que creaste tu cuenta."); return; }
    setBusy(true);
    const { error } = await sb.auth.resetPasswordForEmail(email.trim(), { redirectTo: window.location.href.split("#")[0].split("?")[0] });
    setBusy(false);
    if (error) { setErr(niceError(error)); return; }
    setMode("code");
    setInfo("Te enviamos un correo a " + email.trim() + ". Ábrelo y toca el enlace \"Reset password\": te llevará aquí para crear tu clave nueva. Revisa también la carpeta de spam. (Si tu correo trae un código en vez de enlace, escríbelo abajo.)");
  };
  const verifyCode = async () => {
    setErr("");
    if (!code.trim()) { setErr("Escribe el código que llegó a tu correo."); return; }
    setBusy(true);
    const { error } = await sb.auth.verifyOtp({ email: email.trim(), token: code.trim(), type: "recovery" });
    setBusy(false);
    if (error) { setErr("Código incorrecto o vencido. Pide uno nuevo."); return; }
    setRecovering(true);
  };
  const saveNewPassword = async () => {
    setErr("");
    if (p.length < 6) { setErr("La clave debe tener al menos 6 caracteres."); return; }
    if (p !== p2) { setErr("Las claves no coinciden."); return; }
    setBusy(true);
    const { error } = await sb.auth.updateUser({ password: p });
    setBusy(false);
    if (error) { setErr(niceError(error)); return; }
    setP(""); setP2(""); setCode("");
    setRecovering(false);
  };

  const title = recovering ? "Crea tu nueva clave" : mode === "login" ? "Inicia sesión para administrar tu negocio" : mode === "create" ? "Crea tu cuenta para empezar" : "Recupera tu clave";

  return (
    <div style={{ fontFamily: "var(--font-body)", background: "var(--kraft)", minHeight: "100vh", color: "var(--ink)" }} className="flex items-center justify-center p-4">
      <GlobalStyle />
      <div className="w-full max-w-sm rounded-lg p-6" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <div className="flex flex-col items-center mb-4">
          <div className="w-12 h-12 rounded-full flex items-center justify-center mb-2" style={{ background: "var(--ink)" }}>
            <Lock size={20} color="var(--cream)" />
          </div>
          <h1 style={{ fontFamily: "var(--font-display)" }} className="text-xl text-center">La Bodeguita De Caja</h1>
          <p className="text-xs text-center" style={{ color: "var(--ink-soft)" }}>{title}</p>
        </div>

        {recovering ? (
          <div>
            <Field label="Nueva clave (mínimo 6 caracteres)"><TextInput type="password" value={p} onChange={(e) => setP(e.target.value)} /></Field>
            <Field label="Confirmar nueva clave"><TextInput type="password" value={p2} onChange={(e) => setP2(e.target.value)} onKeyDown={(e) => e.key === "Enter" && saveNewPassword()} /></Field>
            {err && <p className="text-xs mb-2" style={{ color: "var(--stamp)" }}>{err}</p>}
            <Btn variant="stamp" disabled={busy} onClick={saveNewPassword} className="w-full justify-center"><Check size={16} />{busy ? "Guardando…" : "Guardar nueva clave y entrar"}</Btn>
          </div>
        ) : mode === "forgot" ? (
          <div>
            <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>Escribe tu correo y te enviaremos un enlace para crear una clave nueva.</p>
            <Field label="Correo"><TextInput type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="tucorreo@ejemplo.com" onKeyDown={(e) => e.key === "Enter" && sendCode()} /></Field>
            {err && <p className="text-xs mb-2" style={{ color: "var(--stamp)" }}>{err}</p>}
            <Btn variant="stamp" disabled={busy} onClick={sendCode} className="w-full justify-center"><Check size={16} />{busy ? "Enviando…" : "Enviarme el enlace"}</Btn>
            <button onClick={() => go("login")} className="text-xs mt-3 w-full text-center" style={{ color: "var(--ink-soft)" }}>Volver a iniciar sesión</button>
          </div>
        ) : mode === "code" ? (
          <div>
            {info && <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>{info}</p>}
            <Field label="Código (solo si tu correo trae uno)"><TextInput inputMode="numeric" value={code} onChange={(e) => setCode(e.target.value)} placeholder="123456" onKeyDown={(e) => e.key === "Enter" && verifyCode()} /></Field>
            {err && <p className="text-xs mb-2" style={{ color: "var(--stamp)" }}>{err}</p>}
            <Btn variant="stamp" disabled={busy} onClick={verifyCode} className="w-full justify-center"><Check size={16} />{busy ? "Verificando…" : "Verificar código"}</Btn>
            <button onClick={sendCode} disabled={busy} className="text-xs mt-3 w-full text-center" style={{ color: "var(--ink-soft)" }}>¿No llegó? Enviar otro correo</button>
            <button onClick={() => go("login")} className="text-xs mt-2 w-full text-center" style={{ color: "var(--ink-soft)" }}>Volver a iniciar sesión</button>
          </div>
        ) : (
          <div>
            <Field label="Correo"><TextInput type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="tucorreo@ejemplo.com" /></Field>
            <Field label="Clave (mínimo 6 caracteres)"><TextInput type="password" value={p} onChange={(e) => setP(e.target.value)} onKeyDown={(e) => e.key === "Enter" && (mode === "login" ? submitLogin() : submitCreate())} /></Field>
            {mode === "create" && <Field label="Confirmar clave"><TextInput type="password" value={p2} onChange={(e) => setP2(e.target.value)} /></Field>}
            {err && <p className="text-xs mb-2" style={{ color: "var(--stamp)" }}>{err}</p>}
            {mode === "login" ? (
              <Btn variant="stamp" disabled={busy} onClick={submitLogin} className="w-full justify-center"><Check size={16} />{busy ? "Entrando…" : "Iniciar sesión"}</Btn>
            ) : (
              <Btn variant="stamp" disabled={busy} onClick={submitCreate} className="w-full justify-center"><Check size={16} />{busy ? "Creando…" : "Crear cuenta y entrar"}</Btn>
            )}
            {mode === "login" && <button onClick={() => go("forgot")} className="text-sm mt-3 w-full text-center font-medium" style={{ color: "var(--stamp)" }}>¿Olvidaste tu clave?</button>}
            <button onClick={() => go(mode === "login" ? "create" : "login")} className="text-xs mt-3 w-full text-center" style={{ color: "var(--ink-soft)" }}>
              {mode === "login" ? "¿No tienes cuenta? Créala aquí" : "¿Ya tienes cuenta? Inicia sesión"}
            </button>
          </div>
        )}
      </div>
    </div>
  );
}

function Workspace({ userId }) {
  const [loading, setLoading] = useState(true);
  const [loadError, setLoadError] = useState("");
  const [attempt, setAttempt] = useState(0);
  const [restoreOffer, setRestoreOffer] = useState(null);
  const [config, setConfig] = useState({ businessName: "La Bodeguita De Caja", rateValue: 0, rateDate: today(), rateManual: true, theme: "light", nextInvoiceNumber: 1 });
  const [products, setProducts] = useState([]);
  const [clients, setClients] = useState([]);
  const [sales, setSales] = useState([]);
  const [counts, setCounts] = useState([]);
  const loaded = useRef(false);

  useEffect(() => {
    let cancelled = false;
    (async () => {
      setLoading(true); setLoadError("");
      try {
        const [p, c, s, ct, cfg] = await Promise.all([
          loadTable(userId, K.products), loadTable(userId, K.clients), loadTable(userId, K.sales), loadTable(userId, K.counts), loadTable(userId, K.config),
        ]);
        if (cancelled) return;
        const snap = readSnapshot(userId);
        const dbEmpty = p.length + c.length + s.length === 0;
        const snapHas = snap && ((snap.products || []).length + (snap.clients || []).length + (snap.sales || []).length > 0);
        setProducts(p); setClients(c); setSales(s); setCounts(ct);
        if (cfg) setConfig((prev) => ({ ...prev, ...cfg }));
        if (dbEmpty && snapHas) setRestoreOffer(snap); // no se guarda nada hasta que decidas
        else loaded.current = true;
        setLoading(false);
      } catch (e) {
        console.error("no se pudo cargar", e);
        if (!cancelled) { setLoadError(String((e && e.message) || e)); setLoading(false); }
      }
    })();
    return () => { cancelled = true; };
  }, [userId, attempt]);

  useEffect(() => { if (loaded.current) saveTable(userId, K.products, products); }, [products]);
  useEffect(() => { if (loaded.current) saveTable(userId, K.clients, clients); }, [clients]);
  useEffect(() => { if (loaded.current) saveTable(userId, K.sales, sales); }, [sales]);
  useEffect(() => { if (loaded.current) saveTable(userId, K.counts, counts); }, [counts]);
  useEffect(() => { if (loaded.current) saveTable(userId, K.config, config); }, [config]);
  useEffect(() => {
    if (loaded.current && products.length + clients.length + sales.length > 0) writeSnapshot(userId, { products, clients, sales, counts, config });
  }, [products, clients, sales, counts, config]);

  const logout = async () => {
    try { await sb.auth.signOut({ scope: "local" }); } catch (e) {}
    try { Object.keys(localStorage).filter((k) => k.indexOf("sb-") === 0).forEach((k) => localStorage.removeItem(k)); } catch (e) {}
    window.location.reload();
  };

  if (loading) {
    return <div className="flex items-center justify-center py-20" style={{ color: "var(--ink-soft)", background: "var(--kraft)", minHeight: "100vh" }}>Cargando tu negocio…</div>;
  }
  if (loadError) {
    return (
      <div className="flex items-center justify-center p-4" style={{ background: "var(--kraft)", minHeight: "100vh", color: "var(--ink)", fontFamily: "var(--font-body)" }}>
        <GlobalStyle />
        <div className="w-full max-w-sm rounded-lg p-6" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
          <h1 style={{ fontFamily: "var(--font-display)" }} className="text-xl mb-2">No se pudieron cargar tus datos</h1>
          <p className="text-sm mb-3">Tus datos <b>no se han borrado</b>: la app no guardará nada mientras no logre cargarlos. Revisa tu conexión e inténtalo de nuevo.</p>
          <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>Detalle: {loadError}</p>
          <Btn variant="stamp" onClick={() => setAttempt((n) => n + 1)} className="w-full justify-center mb-2"><RefreshCw size={16} />Reintentar</Btn>
          <Btn variant="ghost" onClick={logout} className="w-full justify-center"><LogOut size={16} />Cerrar sesión</Btn>
        </div>
      </div>
    );
  }
  if (restoreOffer) {
    const snap = restoreOffer;
    return (
      <div className="flex items-center justify-center p-4" style={{ background: "var(--kraft)", minHeight: "100vh", color: "var(--ink)", fontFamily: "var(--font-body)" }}>
        <GlobalStyle />
        <div className="w-full max-w-sm rounded-lg p-6" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
          <h1 style={{ fontFamily: "var(--font-display)" }} className="text-xl mb-2">La base de datos aparece vacía</h1>
          <p className="text-sm mb-3">Este dispositivo guarda una copia de tu negocio del <b>{fmtDateTime(snap.t)}</b>: {(snap.products || []).length} productos, {(snap.clients || []).length} clientes y {(snap.sales || []).length} ventas/deudas.</p>
          <Btn variant="stamp" className="w-full justify-center mb-2" onClick={() => {
            loaded.current = true;
            setProducts(snap.products || []); setClients(snap.clients || []); setSales(snap.sales || []); setCounts(snap.counts || []);
            if (snap.config) setConfig((prev) => ({ ...prev, ...snap.config }));
            setRestoreOffer(null);
          }}><Check size={16} />Restaurar esa copia</Btn>
          <Btn variant="ghost" className="w-full justify-center" onClick={() => { loaded.current = true; setRestoreOffer(null); }}>Empezar vacío</Btn>
        </div>
      </div>
    );
  }

  return (
    <App
      products={products} setProducts={setProducts}
      clients={clients} setClients={setClients}
      sales={sales} setSales={setSales}
      counts={counts} setCounts={setCounts}
      config={config} setConfig={setConfig}
      onLogout={logout}
    />
  );
}

function Root() {
  return <LoginGate>{(userId) => <Workspace userId={userId} />}</LoginGate>;
}

function App({ products, setProducts, clients, setClients, sales, setSales, counts, setCounts, config, setConfig, onLogout }) {
  const [tab, setTab] = useState("dashboard");
  const [mobileMenu, setMobileMenu] = useState(false);
  const [notice, setNotice] = useState(null);
  const [confirmDialog, setConfirmDialog] = useState(null); // { message, onConfirm }
  const notify = (msg) => setNotice(msg);
  const exportBackup = () => {
    const blob = new Blob([JSON.stringify({ app: "la-bodeguita", version: 1, fecha: new Date().toISOString(), products, clients, sales, counts, config }, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url; a.download = "respaldo-bodeguita-" + today() + ".json";
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 3000);
    setConfig((prev) => ({ ...prev, lastBackupAt: new Date().toISOString() }));
    notify("Respaldo descargado. Guárdalo en un lugar seguro (tu correo, Archivos o la nube).");
  };
  const [backupDismissed, setBackupDismissed] = useState(false);
  const backupHours = config.backupFreq === "daily" ? 20 : 150; // semanal por defecto
  const backupDue = config.backupFreq !== "off" && products.length + clients.length + sales.length > 0 && (!config.lastBackupAt || Date.now() - new Date(config.lastBackupAt).getTime() > backupHours * 3600000);
  const importBackup = async (file) => {
    try {
      const d = JSON.parse(await file.text());
      if (!d || !Array.isArray(d.products) || !Array.isArray(d.clients) || !Array.isArray(d.sales)) throw new Error("formato");
      askConfirm("Esto reemplazará los datos actuales por los del respaldo (" + d.products.length + " productos, " + d.clients.length + " clientes, " + d.sales.length + " ventas/deudas). ¿Continuar?", () => {
        setProducts(d.products); setClients(d.clients); setSales(d.sales); setCounts(d.counts || []);
        if (d.config) setConfig((prev) => ({ ...prev, ...d.config }));
        notify("Respaldo restaurado.");
      });
    } catch (e) { notify("El archivo no es un respaldo válido."); }
  };
  const askConfirm = (message, onConfirm) => setConfirmDialog({ message, onConfirm });

  const mKey = monthKey(nowIso());
  const salesThisMonth = useMemo(() => sales.filter((s) => monthKey(s.date) === mKey), [sales, mKey]);
  const settledThisMonth = useMemo(() => salesThisMonth.filter(isSettled), [salesThisMonth]);

  const costoInventario = useMemo(() => products.reduce((a, p) => a + num(p.stock) * num(p.costUsd), 0), [products]);
  const valorInventario = useMemo(() => products.reduce((a, p) => a + num(p.stock) * num(p.priceUsd), 0), [products]);
  const gananciaPotencial = valorInventario - costoInventario;

  const inversionMes = useMemo(() => settledThisMonth.reduce((a, s) => a + num(s.totalCostUsd), 0), [settledThisMonth]);
  const gananciaMes = useMemo(
    () => settledThisMonth.reduce((a, s) => a + (num(s.totalUsd) - num(s.totalCostUsd)), 0),
    [settledThisMonth]
  );
  const ventasMesTotal = useMemo(() => settledThisMonth.reduce((a, s) => a + num(s.totalUsd), 0), [settledThisMonth]);

  const balanceCaja = useMemo(
    () => sales.reduce((a, s) => a + (s.status === "pagado" ? num(s.totalUsd) : num(s.paidAmountUsd)), 0),
    [sales]
  );
  const ventasPagadas = useMemo(() => sales.filter(isSettled).sort((a, b) => new Date(salePaidDate(b)) - new Date(salePaidDate(a))), [sales]);

  const productoRanking = useMemo(() => {
    const acc = {};
    salesThisMonth.forEach((s) => s.items.forEach((it) => {
      acc[it.productId] = acc[it.productId] || { name: it.name, qty: 0, revenue: 0 };
      acc[it.productId].qty += num(it.qty);
      acc[it.productId].revenue += num(it.qty) * num(it.unitPriceUsd);
    }));
    return Object.values(acc).sort((a, b) => b.qty - a.qty);
  }, [salesThisMonth]);
  const productoEstrella = productoRanking[0] || null;

  const deudas = useMemo(() => sales
    .filter((s) => s.status === "credito")
    .map((s) => ({ ...s, remaining: num(s.totalUsd) - num(s.paidAmountUsd) }))
    .filter((s) => s.remaining > 0.005)
    .sort((a, b) => new Date(b.date) - new Date(a.date)), [sales]);

  const deudaTotal = useMemo(() => deudas.reduce((a, d) => a + d.remaining, 0), [deudas]);
  const stockBajo = useMemo(() => products.filter((p) => num(p.minStock) > 0 && num(p.stock) <= num(p.minStock)), [products]);

  const clientGroups = useMemo(() => {
    const map = new Map();
    sales.forEach((s) => {
      const key = s.clientId || ("occ-" + s.id);
      if (!map.has(key)) map.set(key, { key, clientId: s.clientId, clientName: s.clientName, clientPhone: s.clientPhone, sales: [] });
      map.get(key).sales.push(s);
    });
    return Array.from(map.values()).map((g) => {
      const sorted = g.sales.slice().sort((a, b) => new Date(b.date) - new Date(a.date));
      const totalUsd = sorted.reduce((a, s) => a + num(s.totalUsd), 0);
      const paidUsd = sorted.reduce((a, s) => a + num(s.paidAmountUsd), 0);
      return { ...g, sales: sorted, totalUsd, paidUsd, debt: Math.max(0, totalUsd - paidUsd), lastDate: sorted[0].date };
    }).sort((a, b) => new Date(b.lastDate) - new Date(a.lastDate));
  }, [sales]);
  const debtGroups = useMemo(() => clientGroups.filter((g) => g.debt > 0.005), [clientGroups]);
  const ventasGroups = useMemo(() => {
    const map = new Map();
    sales.filter(isSettled).forEach((s) => {
      const key = s.clientId || ("occ-" + s.id);
      if (!map.has(key)) map.set(key, { key, clientId: s.clientId, clientName: s.clientName, clientPhone: s.clientPhone, sales: [] });
      map.get(key).sales.push(s);
    });
    return Array.from(map.values()).map((g) => {
      const sorted = g.sales.slice().sort((a, b) => new Date(salePaidDate(b)) - new Date(salePaidDate(a)));
      const totalUsd = sorted.reduce((a, s) => a + num(s.totalUsd), 0);
      return { ...g, sales: sorted, totalUsd, paidUsd: totalUsd, debt: 0, lastDate: salePaidDate(sorted[0]) };
    }).sort((a, b) => new Date(b.lastDate) - new Date(a.lastDate));
  }, [sales]);

  const last6MonthsData = useMemo(() => {
    const out = []; const d = new Date();
    for (let i = 5; i >= 0; i--) {
      const dt = new Date(d.getFullYear(), d.getMonth() - i, 1);
      const key = dt.toISOString().slice(0, 7);
      const monthSales = sales.filter((s) => monthKey(s.date) === key && isSettled(s));
      const revenue = monthSales.reduce((a, s) => a + num(s.totalUsd), 0);
      const profit = monthSales.reduce((a, s) => a + (num(s.totalUsd) - num(s.totalCostUsd)), 0);
      out.push({ label: MONTHS[dt.getMonth()], ventas: Math.round(revenue * 100) / 100, ganancia: Math.round(profit * 100) / 100 });
    }
    return out;
  }, [sales]);

  const topProductosData = useMemo(() => {
    const acc = {};
    settledThisMonth.forEach((s) => s.items.forEach((it) => { acc[it.name] = (acc[it.name] || 0) + num(it.qty) * num(it.unitPriceUsd); }));
    return Object.entries(acc).map(([name, revenue]) => ({ name, revenue: Math.round(revenue * 100) / 100 })).sort((a, b) => b.revenue - a.revenue).slice(0, 5);
  }, [salesThisMonth]);

  // product CRUD
  const [productModal, setProductModal] = useState(null);
  const saveProduct = (data) => {
    if (data.id) setProducts((prev) => prev.map((p) => (p.id === data.id ? data : p)));
    else setProducts((prev) => [...prev, { ...data, id: uid() }]);
    setProductModal(null);
  };
  const deleteProduct = (id) => askConfirm("¿Eliminar este producto del inventario?", () => setProducts((prev) => prev.filter((p) => p.id !== id)));

  // client CRUD
  const [clientModal, setClientModal] = useState(null);
  const saveClient = (data) => {
    if (data.id) setClients((prev) => prev.map((c) => (c.id === data.id ? data : c)));
    else setClients((prev) => [...prev, { ...data, id: uid() }]);
    setClientModal(null);
  };
  const deleteClient = (id) => askConfirm("¿Eliminar este cliente?", () => setClients((prev) => prev.filter((c) => c.id !== id)));
  const clientDebt = (id) => deudas.filter((d) => d.clientId === id).reduce((a, d) => a + d.remaining, 0);
  const clientBought = (id) => sales.filter((s) => s.clientId === id).reduce((a, s) => a + num(s.totalUsd), 0);

  // sale registration
  const [saleModal, setSaleModal] = useState(false);
  const [saleClient, setSaleClient] = useState("");
  const [saleStatus, setSaleStatus] = useState("pagado");
  const [saleItems, setSaleItems] = useState([]);
  const [saleDescription, setSaleDescription] = useState("");
  const [saleTabTarget, setSaleTabTarget] = useState("");
  const openTabsForClient = useMemo(
    () => (saleClient ? sales.filter((s) => s.clientId === saleClient && s.status === "credito" && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005).sort((a, b) => new Date(b.date) - new Date(a.date)) : []),
    [saleClient, sales]
  );
  const openSaleModal = (defaultStatus) => { setSaleClient(""); setSaleStatus(defaultStatus || "pagado"); setSaleItems([]); setSaleTabTarget(""); setSaleDescription(""); setSaleDiscountEnabled(false); setSaleDiscountPercent(""); setSaleModal(true); };
  useEffect(() => {
    if (saleStatus === "credito" && openTabsForClient.length > 0) setSaleTabTarget(openTabsForClient[0].id);
    else setSaleTabTarget("");
  }, [saleClient, saleStatus]); // eslint-disable-line
  const setSaleProductQty = (product, newQty) => {
    let q = Math.round(num(newQty));
    if (q < 0) q = 0;
    if (q > num(product.stock)) q = num(product.stock);
    setSaleItems((prev) => {
      const idx = prev.findIndex((i) => i.productId === product.id);
      if (q === 0) return prev.filter((i) => i.productId !== product.id);
      const entry = { productId: product.id, name: product.name, qty: q, unitPriceUsd: num(product.priceUsd), unitCostUsd: num(product.costUsd) };
      if (idx >= 0) return prev.map((i, j) => (j === idx ? entry : i));
      return [...prev, entry];
    });
  };
  const [quickClientOpen, setQuickClientOpen] = useState(false);
  const quickAddClient = (data) => {
    const created = { ...data, id: uid() };
    setClients((prev) => [...prev, created]);
    setSaleClient(created.id);
    setQuickClientOpen(false);
  };
  const [saleDiscountEnabled, setSaleDiscountEnabled] = useState(false);
  const [saleDiscountPercent, setSaleDiscountPercent] = useState("");
  const saleTotal = saleItems.reduce((a, i) => a + i.qty * i.unitPriceUsd, 0);
  const discountPercent = saleDiscountEnabled ? num(saleDiscountPercent) : 0;
  const discountUsd = saleTotal * (discountPercent / 100);
  const finalTotal = Math.max(0, saleTotal - discountUsd);
  const confirmSale = () => {
    if (saleItems.length === 0) { notify("Agrega al menos un producto a la venta."); return; }
    const client = clients.find((c) => c.id === saleClient);
    const taggedItems = saleItems.map((i) => ({ ...i, addedAt: nowIso(), addedRate: num(config.rateValue) }));
    const noteText = saleDescription.trim();
    if (saleStatus === "credito" && saleTabTarget) {
      setSales((prev) => prev.map((s) => (s.id !== saleTabTarget ? s : {
        ...s,
        items: mergeSaleItems(s.items, taggedItems),
        totalUsd: num(s.totalUsd) + finalTotal,
        totalCostUsd: num(s.totalCostUsd) + taggedItems.reduce((a, i) => a + i.qty * i.unitCostUsd, 0),
        subtotalUsd: num(s.subtotalUsd || s.totalUsd) + saleTotal,
        discountUsd: num(s.discountUsd || 0) + discountUsd,
        notes: noteText ? [...(s.notes || []), { date: nowIso(), text: noteText }] : (s.notes || []),
      })));
    } else {
      const sale = {
        id: uid(), invoiceNumber: num(config.nextInvoiceNumber) || (sales.length + 1), date: nowIso(),
        clientId: saleClient || null, clientName: client ? client.name : "Cliente ocasional", clientPhone: client ? client.phone : "",
        items: taggedItems, totalUsd: finalTotal, totalCostUsd: taggedItems.reduce((a, i) => a + i.qty * i.unitCostUsd, 0),
        subtotalUsd: saleTotal, discountPercent, discountUsd,
        rateAtSale: num(config.rateValue), status: saleStatus, paidAmountUsd: saleStatus === "pagado" ? finalTotal : 0, payments: [],
        notes: noteText ? [{ date: nowIso(), text: noteText }] : [],
      };
      setSales((prev) => [sale, ...prev]);
      setConfig((prev) => ({ ...prev, nextInvoiceNumber: (num(prev.nextInvoiceNumber) || (sales.length + 1)) + 1 }));
    }
    setProducts((prev) => prev.map((p) => {
      const used = saleItems.filter((i) => i.productId === p.id).reduce((a, i) => a + i.qty, 0);
      return used ? { ...p, stock: num(p.stock) - used } : p;
    }));
    setSaleModal(false);
  };

  // payments
  const [payModal, setPayModal] = useState(null); // { type:'sale', sale } | { type:'client', clientId, clientName, totalDebt }
  const [payAmount, setPayAmount] = useState("");
  const applyPayment = (amount, matches) => {
    let remainingAmt = num(amount);
    if (remainingAmt <= 0) return;
    setSales((prev) => {
      const targets = prev.filter((s) => matches(s) && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005).sort((a, b) => new Date(a.date) - new Date(b.date));
      const updates = {};
      targets.forEach((s) => {
        if (remainingAmt <= 0) return;
        const owed = num(s.totalUsd) - num(s.paidAmountUsd);
        const pay = Math.min(owed, remainingAmt);
        remainingAmt -= pay;
        updates[s.id] = { newPaid: num(s.paidAmountUsd) + pay, delta: pay };
      });
      return prev.map((s) => (updates[s.id] ? { ...s, paidAmountUsd: updates[s.id].newPaid, payments: [...(s.payments || []), { date: nowIso(), amountUsd: updates[s.id].delta }] } : s));
    });
  };
  const registerPayment = () => {
    const amt = num(payAmount); if (amt <= 0) return;
    if (payModal.type === "sale") applyPayment(amt, (s) => s.id === payModal.sale.id);
    else applyPayment(amt, (s) => s.clientId === payModal.clientId && s.status === "credito");
    setPayModal(null); setPayAmount("");
  };

  // returns / devoluciones
  const [returnSale, setReturnSale] = useState(null);
  const [addToTab, setAddToTab] = useState(null); // group to add a product into
  const [editNoteSale, setEditNoteSale] = useState(null);
  const saveNote = (saleId, text) => {
    const clean = text.trim();
    setSales((prev) => prev.map((s) => (s.id !== saleId ? s : { ...s, notes: clean ? [{ date: nowIso(), text: clean }] : [] })));
    setEditNoteSale(null);
  };
  const [editDiscountSale, setEditDiscountSale] = useState(null);
  const saveDiscount = (saleId, enabled, percent) => {
    setSales((prev) => prev.map((s) => {
      if (s.id !== saleId) return s;
      const rawTotal = num(s.subtotalUsd != null ? s.subtotalUsd : num(s.totalUsd) + num(s.discountUsd || 0));
      const pct = enabled ? num(percent) : 0;
      const discUsd = rawTotal * (pct / 100);
      const newTotal = Math.max(0, rawTotal - discUsd);
      return { ...s, subtotalUsd: rawTotal, discountPercent: pct, discountUsd: discUsd, totalUsd: newTotal, paidAmountUsd: Math.min(num(s.paidAmountUsd), newTotal) };
    }));
    setEditDiscountSale(null);
  };
  const mergeItemsIntoSale = (saleId, items) => {
    const taggedItems = items.map((i) => ({ ...i, addedAt: nowIso(), addedRate: num(config.rateValue) }));
    setSales((prev) => prev.map((s) => (s.id !== saleId ? s : {
      ...s,
      items: mergeSaleItems(s.items, taggedItems),
      totalUsd: num(s.totalUsd) + items.reduce((a, i) => a + i.qty * i.unitPriceUsd, 0),
      totalCostUsd: num(s.totalCostUsd) + items.reduce((a, i) => a + i.qty * i.unitCostUsd, 0),
    })));
    setProducts((prev) => prev.map((p) => {
      const used = items.filter((i) => i.productId === p.id).reduce((a, i) => a + i.qty, 0);
      return used ? { ...p, stock: num(p.stock) - used } : p;
    }));
    setAddToTab(null);
  };
  const deleteSale = (saleId) => {
    askConfirm("¿Eliminar este registro de venta? Si tenía productos activos, esas unidades regresarán al inventario.", () => {
      setSales((prev) => {
        const sale = prev.find((s) => s.id === saleId);
        if (sale && sale.items.length > 0) {
          const restock = {};
          sale.items.forEach((it) => { restock[it.productId] = (restock[it.productId] || 0) + it.qty; });
          setProducts((pprev) => pprev.map((p) => (restock[p.id] ? { ...p, stock: num(p.stock) + restock[p.id] } : p)));
        }
        return prev.filter((s) => s.id !== saleId);
      });
    });
  };
  const confirmReturn = (saleId, qtyMap) => {
    const remaining = {}; Object.entries(qtyMap).forEach(([pid, q]) => { remaining[pid] = num(q); });
    if (Object.values(remaining).every((q) => q <= 0)) return;
    let refundTotal = 0, refundCostTotal = 0;
    const returnRecordItems = [];
    let shouldDelete = false;
    setSales((prev) => {
      const next = [];
      prev.forEach((s) => {
        if (s.id !== saleId) { next.push(s); return; }
        const newItems = [];
        s.items.forEach((it) => {
          const avail = remaining[it.productId] || 0;
          const q = Math.min(avail, it.qty);
          if (q > 0) {
            remaining[it.productId] = avail - q;
            refundTotal += q * num(it.unitPriceUsd);
            refundCostTotal += q * num(it.unitCostUsd);
            returnRecordItems.push({ productId: it.productId, name: it.name, qty: q, amountUsd: q * num(it.unitPriceUsd) });
          }
          const remainingQty = it.qty - q;
          if (remainingQty > 0) newItems.push({ ...it, qty: remainingQty });
        });
        if (newItems.length === 0) { shouldDelete = true; return; } // devolución total: la venta desaparece, no queda como "anulada"
        const newTotal = Math.max(0, num(s.totalUsd) - refundTotal);
        const newCost = Math.max(0, num(s.totalCostUsd) - refundCostTotal);
        const newPaid = s.status === "pagado" ? newTotal : Math.min(num(s.paidAmountUsd), newTotal);
        next.push({ ...s, items: newItems, totalUsd: newTotal, totalCostUsd: newCost, paidAmountUsd: newPaid });
      });
      return next;
    });
    const restockByProduct = {};
    returnRecordItems.forEach((it) => { restockByProduct[it.productId] = (restockByProduct[it.productId] || 0) + it.qty; });
    setProducts((prev) => prev.map((p) => (restockByProduct[p.id] ? { ...p, stock: num(p.stock) + restockByProduct[p.id] } : p)));
    setReturnSale(null);
    notify(shouldDelete ? "Devolución registrada. La venta se eliminó y el producto volvió al inventario." : "Devolución registrada y el producto volvió al inventario.");
  };

  // stock count
  const [countDraft, setCountDraft] = useState(null);
  const startCount = () => setCountDraft({ date: today(), note: "", items: products.map((p) => ({ productId: p.id, name: p.name, expected: num(p.stock), counted: num(p.stock) })) });
  const setCountedVal = (idx, val) => setCountDraft((prev) => { const items = [...prev.items]; items[idx] = { ...items[idx], counted: val }; return { ...prev, items }; });
  const saveCount = (adjust) => {
    const items = countDraft.items.map((it) => ({ ...it, diff: num(it.counted) - num(it.expected) }));
    setCounts((prev) => [{ id: uid(), date: countDraft.date, note: countDraft.note, items }, ...prev]);
    if (adjust) setProducts((prev) => prev.map((p) => { const it = items.find((i) => i.productId === p.id); return it ? { ...p, stock: num(it.counted) } : p; }));
    setCountDraft(null);
  };

  // exchange rate
  const [rateFetching, setRateFetching] = useState(false);
  const [rateError, setRateError] = useState("");
  const fetchRate = async (silent) => {
    setRateFetching(true); if (!silent) setRateError("");
    const current = num(configRef.current.rateValue);
    // consulta todas las fuentes a la vez y usa la primera (por prioridad) que responda bien
    const tries = RATE_SOURCES.map((src) => (async () => {
      const ctrl = new AbortController();
      const timer = setTimeout(() => ctrl.abort(), 9000);
      try {
        const res = await fetch(src.url(), { signal: ctrl.signal, cache: "no-store" });
        if (!res.ok) return null;
        let value = 0, fecha = "";
        if (src.type === "html") { const t = await res.text(); value = parseBcvHtml(t); fecha = parseBcvDate(t); }
        else if (src.type === "text") value = parseBcvText(await res.text());
        else value = jsonRate(await res.json());
        if (!(value > 1 && value < 10000000)) return null;
        if (src.generic && current > 0 && Math.abs(value / current - 1) > 0.06) return null;
        return { value, name: src.name, fecha };
      } catch (e) { return null; } finally { clearTimeout(timer); }
    })());
    let found = null;
    for (const t of tries) { const r = await t; if (r) { found = r; break; } }
    if (found) {
      setConfig((prev) => (num(prev.rateValue) === found.value && prev.rateAuto !== false ? prev : { ...prev, rateValue: found.value, rateDate: today(), rateManual: false, rateAuto: true, rateSource: found.name }));
      setRateError("");
      if (!silent) {
        const v = found.value.toLocaleString("es-VE", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        notify("Tasa actualizada: " + v + " Bs (" + found.name + (found.fecha ? " · valor " + found.fecha : "") + ")" + (found.name !== "BCV" ? ". No se pudo leer el BCV directo; esta fuente puede tardar en reflejar la tasa nueva. Si no coincide, usa el lápiz para escribirla." : ""));
      }
    } else if (!silent) {
      setRateError("No se pudo leer la tasa. Intenta de nuevo o escríbela con el lápiz.");
    }
    setRateFetching(false);
  };
  // Actualización automática: al abrir la app, cada 5 minutos y al volver a la pestaña
  const configRef = useRef(config); configRef.current = config;
  const fetchRateRef = useRef(null); fetchRateRef.current = fetchRate;
  const lastRateRun = useRef(0);
  useEffect(() => {
    const run = () => {
      if (configRef.current.rateAuto === false) return;
      if (Date.now() - lastRateRun.current < 60000) return;
      lastRateRun.current = Date.now();
      fetchRateRef.current(true);
    };
    run();
    const id = setInterval(run, 5 * 60 * 1000);
    const onVis = () => { if (document.visibilityState === "visible") run(); };
    document.addEventListener("visibilitychange", onVis);
    return () => { clearInterval(id); document.removeEventListener("visibilitychange", onVis); };
  }, []);

  // invoice viewer
  const [invoiceGroup, setInvoiceGroup] = useState(null);
  const openInvoiceForSale = (sale) => {
    const key = sale.clientId || ("occ-" + sale.id);
    const group = clientGroups.find((g) => g.key === key);
    setInvoiceGroup(group || { key, clientId: sale.clientId, clientName: sale.clientName, clientPhone: sale.clientPhone, sales: [sale], totalUsd: sale.totalUsd, paidUsd: sale.paidAmountUsd, debt: num(sale.totalUsd) - num(sale.paidAmountUsd) });
  };
  const openInvoiceSingle = (sale) => {
    setInvoiceGroup({ key: "single-" + sale.id, clientId: sale.clientId, clientName: sale.clientName, clientPhone: sale.clientPhone, sales: [sale], totalUsd: sale.totalUsd, paidUsd: sale.paidAmountUsd, debt: num(sale.totalUsd) - num(sale.paidAmountUsd) });
  };
  const [settingsOpen, setSettingsOpen] = useState(false);

  const NAV = [
    { id: "dashboard", label: "Resumen", icon: Store },
    { id: "inventario", label: "Inventario", icon: Package },
    { id: "catalogo", label: "Catálogo", icon: ClipboardList },
    { id: "ventas", label: "Ventas", icon: ShoppingCart },
    { id: "deudas", label: "Deudas", icon: CreditCard },
    { id: "clientes", label: "Clientes", icon: Users },
    { id: "conteo", label: "Conteo", icon: ClipboardCheck },
    { id: "estadisticas", label: "Estadísticas", icon: BarChart3 },
    { id: "balance", label: "Balance de caja", icon: Wallet },
  ];

  return (
    <div
      style={{
        fontFamily: "var(--font-body)", background: "var(--pagebg)", color: "var(--ink)", minHeight: "100vh", display: "flex", flexDirection: "column",
        ...(config.theme === "dark" ? {
          "--pagebg": "#0B1622", "--cream": "#16262E", "--cream-soft": "#1E323B", "--kraft": "#1C2E36", "--kraft-dark": "rgba(255,255,255,0.14)",
          "--ink": "#F3F6FA", "--ink-soft": "#93A5B8",
          "--chrometext": "#F3F6FA", "--chrometext-soft": "#9FB6C4", "--sidebarbg": "#10333A", "--sidebar-active": "#1B4E56",
          "--stamp": "#F2703A", "--limon": "#35C77D", "--caramel": "#4C8DF0",
        } : {
          "--pagebg": "#FFFFFF", "--cream": "#F2EDE0", "--cream-soft": "#E4DCC8", "--kraft": "#E9E3D3", "--kraft-dark": "#DDD6C4",
          "--ink": "#14181F", "--ink-soft": "#5B6472",
          "--chrometext": "#E7EEFC", "--chrometext-soft": "#B7C6E8", "--sidebarbg": "#142850", "--sidebar-active": "#2F6FE0",
          "--stamp": "#E8752B", "--limon": "#219653", "--caramel": "#2F6FE0",
        }),
      }}
      className="w-full"
    >
      <GlobalStyle />
      <div className="flex items-center justify-between px-4 md:px-6 py-4" style={{ borderBottom: "1px solid var(--kraft-dark)" }}>
        <div className="flex items-center gap-3">
          <button className="md:hidden" onClick={() => setMobileMenu((v) => !v)} aria-label="Menú" style={{ color: "var(--ink)" }}><Menu size={22} /></button>
          <div>
            <h1 style={{ fontFamily: "var(--font-display)", fontWeight: 600, color: "var(--ink)" }} className="text-xl leading-tight">{config.businessName}</h1>
            <p className="text-xs" style={{ color: "var(--ink-soft)" }}>{new Date().toLocaleDateString("es-VE", { weekday: "long", day: "numeric", month: "long" })}</p>
          </div>
        </div>
        <div className="flex items-center gap-3">
          <RateWidget config={config} setConfig={setConfig} fetchRate={() => fetchRate(false)} rateFetching={rateFetching} rateError={rateError} />
          <button onClick={() => setConfig((p) => ({ ...p, theme: p.theme === "dark" ? "light" : "dark" }))} aria-label="Cambiar tema" title="Cambiar tema claro/oscuro" style={{ color: "var(--ink-soft)" }}>{config.theme === "dark" ? <Sun size={19} /> : <Moon size={19} />}</button>
          <button onClick={() => setSettingsOpen(true)} aria-label="Ajustes" style={{ color: "var(--ink-soft)" }}><Settings size={19} /></button>
          <button onClick={onLogout} aria-label="Cerrar sesión" title="Cerrar sesión" style={{ color: "var(--ink-soft)" }}><LogOut size={19} /></button>
        </div>
      </div>

      <div className="flex" style={{ flex: 1 }}>
        <div className="hidden md:flex flex-col gap-1 p-3 w-56 shrink-0" style={{ background: "var(--sidebarbg)" }}>
          {NAV.map((n) => (
            <button key={n.id} className={"tab-btn text-left " + (tab === n.id ? "active" : "")} onClick={() => setTab(n.id)}><n.icon size={17} /> {n.label}</button>
          ))}
        </div>
        {mobileMenu && (
          <div className="fixed inset-0 z-40 md:hidden" style={{ background: "rgba(30,22,14,0.5)" }} onClick={() => setMobileMenu(false)}>
            <div className="w-64 h-full p-3 flex flex-col gap-1" style={{ background: "var(--sidebarbg)" }} onClick={(e) => e.stopPropagation()}>
              {NAV.map((n) => (
                <button key={n.id} className={"tab-btn text-left " + (tab === n.id ? "active" : "")} onClick={() => { setTab(n.id); setMobileMenu(false); }}><n.icon size={17} /> {n.label}</button>
              ))}
            </div>
          </div>
        )}

        <div className="flex-1 p-4 md:p-6 pb-24 md:pb-6 min-w-0">
        {backupDue && !backupDismissed && (
          <div className="rounded-lg p-3 mb-4 flex flex-wrap items-center justify-between gap-2" style={{ background: "var(--cream)", border: "1px solid var(--caramel)" }}>
            <div className="text-sm"><b>Hora de tu respaldo.</b> <span style={{ color: "var(--ink-soft)" }}>Último: {config.lastBackupAt ? fmtDateTime(config.lastBackupAt) : "nunca"}</span></div>
            <div className="flex gap-2">
              <Btn variant="stamp" onClick={exportBackup}>Descargar respaldo</Btn>
              <Btn variant="ghost" onClick={() => setBackupDismissed(true)}>Más tarde</Btn>
            </div>
          </div>
        )}
          {tab === "dashboard" && (
            <Dashboard
              costoInventario={costoInventario} valorInventario={valorInventario} gananciaPotencial={gananciaPotencial}
              gananciaMes={gananciaMes} ventasMesTotal={ventasMesTotal} balanceCaja={balanceCaja}
              productoEstrella={productoEstrella} productoRanking={productoRanking} totalReferencias={products.length} deudaTotal={deudaTotal}
              deudas={deudas.slice(0, 5)} ventasPagadas={ventasPagadas} config={config} stockBajo={stockBajo}
              onNuevaVenta={openSaleModal} onNuevoProducto={() => setProductModal({})} onVerFactura={openInvoiceForSale}
              onNavigate={setTab}
            />
          )}
          {tab === "inventario" && <Inventario products={products} onNew={() => setProductModal({})} onEdit={(p) => setProductModal(p)} onDelete={deleteProduct} config={config} />}
          {tab === "catalogo" && <Catalogo products={products} config={config} onToggleHidden={(p) => saveProduct({ ...p, hidden: !p.hidden })} notify={notify} />}
          {tab === "ventas" && <Ventas groups={ventasGroups} onNueva={openSaleModal} onAbono={(s) => setPayModal({ type: "sale", sale: s })} onVerFactura={openInvoiceForSale} onVerFacturaSingle={openInvoiceSingle} onDevolucion={(s) => setReturnSale(s)} onDeleteSale={deleteSale} onEditNote={(s) => setEditNoteSale(s)} onEditDiscount={(s) => setEditDiscountSale(s)} config={config} />}
          {tab === "deudas" && <Deudas groups={debtGroups} onAbono={(g) => setPayModal(g.clientId ? { type: "client", clientId: g.clientId, clientName: g.clientName, totalDebt: g.debt, openSales: g.sales.filter((s) => s.status === "credito" && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005) } : { type: "sale", sale: g.sales[0] })} onAbonoSale={(s) => setPayModal({ type: "sale", sale: s })} config={config} onVerFactura={openInvoiceForSale} onVerFacturaSingle={openInvoiceSingle} onDevolucion={(s) => setReturnSale(s)} onAddProduct={(g) => setAddToTab(g)} onNuevaDeuda={() => openSaleModal("credito")} onEditNote={(s) => setEditNoteSale(s)} onEditDiscount={(s) => setEditDiscountSale(s)} notify={notify} />}
          {tab === "clientes" && <Clientes config={config} clients={clients} onNew={() => setClientModal({})} onEdit={(c) => setClientModal(c)} onDelete={deleteClient} clientDebt={clientDebt} clientBought={clientBought} />}
          {tab === "conteo" && <Conteo counts={counts} countDraft={countDraft} onStart={startCount} setCountedVal={setCountedVal} onSave={saveCount} onCancel={() => setCountDraft(null)} setNote={(n) => setCountDraft((p) => ({ ...p, note: n }))} />}
          {tab === "balance" && <BalanceCaja sales={sales} config={config} />}
          {tab === "estadisticas" && <Estadisticas config={config} last6MonthsData={last6MonthsData} topProductosData={topProductosData} productoEstrella={productoEstrella} ventasMesCount={salesThisMonth.length} ventasMesSettledCount={settledThisMonth.length} ventasMesTotal={ventasMesTotal} inversionMes={inversionMes} gananciaMes={gananciaMes} />}
        </div>
      </div>

      <div className="md:hidden fixed bottom-0 left-0 right-0 flex justify-around py-2 z-30" style={{ background: "var(--sidebarbg)" }}>
        {NAV.filter((n) => ["dashboard", "inventario", "catalogo", "ventas", "deudas", "clientes"].indexOf(n.id) >= 0).map((n) => (
          <button key={n.id} onClick={() => setTab(n.id)} className="flex flex-col items-center gap-0.5 px-1" style={{ color: tab === n.id ? "var(--stamp)" : "var(--chrometext-soft)" }}>
            <n.icon size={20} /><span style={{ fontSize: 10.5, fontWeight: 500 }}>{n.label}</span>
          </button>
        ))}
      </div>

      {productModal && <ProductModal data={productModal} onSave={saveProduct} onClose={() => setProductModal(null)} notify={notify} />}
      {clientModal && <ClientModal data={clientModal} onSave={saveClient} onClose={() => setClientModal(null)} notify={notify} />}
      {quickClientOpen && <ClientModal data={{}} onSave={quickAddClient} onClose={() => setQuickClientOpen(false)} notify={notify} />}
      {saleModal && (
        <SaleModal
          products={products} clients={clients} saleClient={saleClient} setSaleClient={setSaleClient}
          saleStatus={saleStatus} setSaleStatus={setSaleStatus} saleItems={saleItems}
          setSaleProductQty={setSaleProductQty} saleTotal={saleTotal} config={config}
          openTabsForClient={openTabsForClient} saleTabTarget={saleTabTarget} setSaleTabTarget={setSaleTabTarget}
          saleDescription={saleDescription} setSaleDescription={setSaleDescription}
          saleDiscountEnabled={saleDiscountEnabled} setSaleDiscountEnabled={setSaleDiscountEnabled}
          saleDiscountPercent={saleDiscountPercent} setSaleDiscountPercent={setSaleDiscountPercent}
          discountUsd={discountUsd} finalTotal={finalTotal}
          onQuickAddClient={() => setQuickClientOpen(true)}
          onConfirm={confirmSale} onClose={() => setSaleModal(false)}
        />
      )}
      {payModal && (
        <Modal title={"Registrar abono — " + (payModal.type === "sale" ? payModal.sale.clientName : payModal.clientName)} onClose={() => setPayModal(null)}>
          <p className="text-sm mb-3" style={{ color: "var(--ink-soft)" }}>
            Deuda {payModal.type === "sale" ? "de esta venta" : "total del cliente"}: <b style={{ fontFamily: "var(--font-mono)" }}>{usd(payModal.type === "sale" ? num(payModal.sale.totalUsd) - num(payModal.sale.paidAmountUsd) : payModal.totalDebt)}</b> <span style={{ fontFamily: "var(--font-mono)", fontSize: 12 }}>({bs((payModal.type === "sale" ? num(payModal.sale.totalUsd) - num(payModal.sale.paidAmountUsd) : payModal.totalDebt) * num(config.rateValue))})</span>
          </p>
          <Field label="Monto del abono (USD)"><TextInput type="number" min="0" step="0.01" value={payAmount} onChange={(e) => setPayAmount(e.target.value)} placeholder="0.00" /></Field>
          {payModal.type === "client" && <p className="text-xs mb-2" style={{ color: "var(--ink-soft)" }}>El abono se aplicará primero a la compra más antigua pendiente.</p>}
          <div className="flex justify-end gap-2 mt-2">
            <Btn variant="ghost" onClick={() => setPayModal(null)}>Cancelar</Btn>
            <Btn variant="stamp" onClick={registerPayment}><Check size={16} />Registrar abono</Btn>
          </div>
        </Modal>
      )}
      {invoiceGroup && <InvoiceModal group={invoiceGroup} config={config} products={products} onClose={() => setInvoiceGroup(null)} notify={notify} />}
      {returnSale && <ReturnModal sale={returnSale} onConfirm={confirmReturn} onClose={() => setReturnSale(null)} />}
      {addToTab && <AddToTabModal group={addToTab} products={products} config={config} onConfirm={mergeItemsIntoSale} onClose={() => setAddToTab(null)} notify={notify} />}
      {editNoteSale && <EditNoteModal sale={editNoteSale} onSave={saveNote} onClose={() => setEditNoteSale(null)} />}
      {editDiscountSale && <EditDiscountModal sale={editDiscountSale} onSave={saveDiscount} onClose={() => setEditDiscountSale(null)} />}
      {settingsOpen && <SettingsModal config={config} setConfig={setConfig} onClose={() => setSettingsOpen(false)} onExport={exportBackup} onImport={importBackup} />}
      {notice && (
        <div className="fixed bottom-20 md:bottom-6 left-1/2 px-4 py-3 rounded-lg shadow-lg max-w-sm text-sm" style={{ background: "#111827", color: "#FFFFFF", border: "1px solid rgba(255,255,255,0.25)", transform: "translateX(-50%)", zIndex: 60 }}>
          <div className="flex items-center gap-3">
            <span>{notice}</span>
            <button onClick={() => setNotice(null)} aria-label="Cerrar aviso"><X size={14} /></button>
          </div>
        </div>
      )}
      {confirmDialog && (
        <Modal title="Confirmar" onClose={() => setConfirmDialog(null)}>
          <p className="text-sm mb-4">{confirmDialog.message}</p>
          <div className="flex justify-end gap-2">
            <Btn variant="ghost" onClick={() => setConfirmDialog(null)}>Cancelar</Btn>
            <Btn variant="stamp" onClick={() => { confirmDialog.onConfirm(); setConfirmDialog(null); }}><Check size={16} />Confirmar</Btn>
          </div>
        </Modal>
      )}
    </div>
  );
}

function VeFlagBadge() {
  return (
    <svg width="24" height="16" viewBox="0 0 36 24" style={{ borderRadius: 3, flexShrink: 0, display: "inline-block", verticalAlign: "middle" }}>
      <rect width="36" height="8" y="0" fill="#FFCC00" />
      <rect width="36" height="8" y="8" fill="#00247D" />
      <rect width="36" height="8" y="16" fill="#CF142B" />
      <text x="18" y="16" textAnchor="middle" dominantBaseline="middle" fontSize="9" fontWeight="800" fill="#FFFFFF" stroke="#00247D" strokeWidth="0.6" paintOrder="stroke" fontFamily="sans-serif">Ves</text>
    </svg>
  );
}

function RateWidget({ config, setConfig, fetchRate, rateFetching, rateError }) {
  const [editing, setEditing] = useState(false);
  const [val, setVal] = useState(config.rateValue);
  useEffect(() => setVal(config.rateValue), [config.rateValue]);
  return (
    <div className="text-right">
      <div className="text-xs font-semibold" style={{ color: "var(--ink-soft)" }}>Tasa del día</div>
      {!editing ? (
        <button onClick={() => setEditing(true)} className="flex items-center gap-2 justify-end" style={{ fontFamily: "var(--font-mono)" }}>
          <span className="text-base font-bold inline-flex items-center gap-1" style={{ color: "var(--ink)", whiteSpace: "nowrap" }}>1$ = <VeFlagBadge /> {num(config.rateValue).toLocaleString("es-VE", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} Bs</span>
          <Pencil size={12} style={{ color: "var(--ink-soft)" }} />
        </button>
      ) : (
        <div className="flex items-center gap-1.5 justify-end">
          <TextInput type="number" step="0.01" value={val} onChange={(e) => setVal(e.target.value)} style={{ width: 100 }} />
          <button onClick={() => { setConfig((p) => ({ ...p, rateValue: num(val), rateDate: today(), rateManual: true, rateAuto: false })); setEditing(false); }} aria-label="Guardar"><Check size={16} /></button>
          <button onClick={() => setEditing(false)} aria-label="Cancelar"><X size={16} /></button>
        </div>
      )}
      <button onClick={fetchRate} disabled={rateFetching} className="text-xs mt-0.5 inline-flex items-center gap-1 justify-end" style={{ color: "var(--ink-soft)" }}>
        <RefreshCw size={10} className={rateFetching ? "animate-spin" : ""} /> {rateFetching ? "buscando…" : (config.rateAuto === false ? "actualizar (manual)" : "actualizar · auto BCV")}
      </button>
      {rateError && <div className="text-xs mt-0.5" style={{ color: "var(--stamp)", maxWidth: 160 }}>{rateError}</div>}
    </div>
  );
}

function Dashboard(props) {
  const { costoInventario, valorInventario, gananciaPotencial, gananciaMes, ventasMesTotal, balanceCaja, productoEstrella, productoRanking, totalReferencias, deudaTotal, deudas, ventasPagadas, config, stockBajo, onNuevaVenta, onNuevoProducto, onVerFactura, onNavigate } = props;
  const balanceRef = useRef(null);
  const [showRanking, setShowRanking] = useState(false);
  const [eye, setEye] = useState({}); // siempre empieza oculto
  const toggleEye = (k) => setEye((prev) => ({ ...prev, [k]: !prev[k] }));
  const rateNow = num(config.rateValue);
  const scrollToBalance = () => balanceRef.current && balanceRef.current.scrollIntoView({ behavior: "smooth", block: "start" });
  return (
    <div>
      <div className="flex items-center justify-between mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Resumen del negocio</h2>
        <div className="flex gap-2">
          <Btn variant="limon" onClick={onNuevoProducto}><Plus size={16} />Producto</Btn>
          <Btn variant="stamp" onClick={onNuevaVenta}><ShoppingCart size={16} />Nueva venta</Btn>
        </div>
      </div>
      <div className="grid grid-cols-2 md:grid-cols-4 gap-3 mb-5">
        <StatCard label="Balance de caja" value={eye.balance ? usd(balanceCaja) : "$ ****"} sub={eye.balance ? bs(balanceCaja * rateNow) : "**** Bs"} icon={Wallet} tone="ink" onClick={() => onNavigate("balance")} onToggleEye={() => toggleEye("balance")} eyeOn={!!eye.balance} />
        <StatCard label="Ganancia del mes" value={eye.ganancia ? usd(gananciaMes) : "$ ****"} sub={eye.ganancia ? "cobrado: " + usd(ventasMesTotal) + " (" + bs(ventasMesTotal * rateNow) + ")" : "cobrado: **** (**** Bs)"} icon={Star} tone="limon" onClick={() => onNavigate("estadisticas")} onToggleEye={() => toggleEye("ganancia")} eyeOn={!!eye.ganancia} />
        <StatCard label="Costo del inventario" value={eye.costo ? usd(costoInventario) : "$ ****"} sub={eye.costo ? bs(costoInventario * rateNow) : "**** Bs"} icon={Package} tone="ink" onClick={() => onNavigate("inventario")} onToggleEye={() => toggleEye("costo")} eyeOn={!!eye.costo} />
        <StatCard label="Valor total con ganancia" value={eye.valor ? usd(valorInventario) : "$ ****"} sub={eye.valor ? bs(valorInventario * rateNow) + " · ganancia: " + usd(gananciaPotencial) : "**** Bs · ganancia: ****"} icon={BarChart3} tone="caramel" onClick={() => onNavigate("inventario")} onToggleEye={() => toggleEye("valor")} eyeOn={!!eye.valor} />
        <StatCard label="Producto estrella del mes" value={productoEstrella ? productoEstrella.name : "—"} sub={productoEstrella ? productoEstrella.qty + " unidades vendidas" : "aún sin ventas este mes"} icon={Star} tone="stamp" onClick={() => setShowRanking(true)} />
        <StatCard label="Referencias de productos" value={String(totalReferencias)} sub="productos distintos" icon={ClipboardList} tone="ink" onClick={() => onNavigate("inventario")} />
        <StatCard label="Deudas pendientes" value={eye.deudas ? usd(deudaTotal) : "$ ****"} sub={(eye.deudas ? bs(deudaTotal * rateNow) : "**** Bs") + " · " + deudas.length + " a crédito"} icon={CreditCard} tone="stamp" onClick={() => onNavigate("deudas")} onToggleEye={() => toggleEye("deudas")} eyeOn={!!eye.deudas} />
        <StatCard label="Stock bajo el mínimo" value={String(stockBajo.length)} sub="productos por reponer" icon={AlertTriangle} tone={stockBajo.length ? "stamp" : "ink"} onClick={() => onNavigate("inventario")} />
      </div>

      {stockBajo.length > 0 && (
        <div className="rounded-lg p-3 mb-5" style={{ background: "var(--cream)", border: "1px solid var(--stamp)" }}>
          <div className="flex items-center gap-2 mb-1"><AlertTriangle size={15} style={{ color: "var(--stamp)" }} /><span className="text-sm font-medium">Productos por debajo del mínimo</span></div>
          <p className="text-xs" style={{ color: "var(--ink-soft)" }}>{stockBajo.map((p) => p.name + " (" + p.stock + "/" + p.minStock + ")").join(" · ")}</p>
        </div>
      )}

      <div ref={balanceRef} className="rounded-lg p-4" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <h3 className="text-sm font-medium mb-2">Balance — últimas 10 ventas completadas</h3>
        {ventasPagadas.length === 0 ? <p className="text-xs" style={{ color: "var(--ink-soft)" }}>Todavía no tienes ventas pagadas.</p> : (
          <div className="flex flex-col gap-2">
            {ventasPagadas.slice(0, 10).map((s) => (
              <details key={s.id} className="rounded-md p-2" style={{ border: "1px solid var(--kraft-dark)" }}>
                <summary className="flex flex-wrap items-center justify-between gap-2 cursor-pointer text-sm">
                  <span><b>{s.clientName}</b> · pagó {fmtDateTime(salePaidDate(s))}</span>
                  <span className="flex items-center gap-2">
                    <span style={{ fontFamily: "var(--font-mono)" }}>{usd(s.totalUsd)}</span>
                    <button onClick={(e) => { e.preventDefault(); onVerFactura(s); }} title="Ver factura"><FileText size={15} /></button>
                  </span>
                </summary>
                <table className="ledger w-full mt-2">
                  <thead><tr><th>Producto</th><th>Cant.</th><th>Precio</th><th>Subtotal</th></tr></thead>
                  <tbody>{sortedItems(s.items).map((it, idx) => (<tr key={idx}><td>{it.name}</td><td>{it.qty}</td><td>{usd(it.unitPriceUsd)}</td><td>{usd(it.qty * it.unitPriceUsd)}</td></tr>))}</tbody>
                </table>
              </details>
            ))}
          </div>
        )}
      </div>
      {showRanking && (
        <Modal title="Productos estrella del mes" onClose={() => setShowRanking(false)}>
          {productoRanking.length === 0 ? <p className="text-sm" style={{ color: "var(--ink-soft)" }}>Todavía no hay ventas este mes.</p> : (
            <table className="ledger w-full">
              <thead><tr><th>#</th><th>Producto</th><th>Unidades vendidas</th><th>Ingresos</th></tr></thead>
              <tbody>
                {productoRanking.map((p, i) => (
                  <tr key={p.name + i}>
                    <td style={{ fontFamily: "var(--font-mono)" }}>{i + 1}</td>
                    <td>{p.name}</td>
                    <td style={{ fontFamily: "var(--font-mono)" }}>{p.qty}</td>
                    <td style={{ fontFamily: "var(--font-mono)" }}>{usd(p.revenue)}</td>
                  </tr>
                ))}
              </tbody>
            </table>
          )}
        </Modal>
      )}
    </div>
  );
}

function Inventario({ products, onNew, onEdit, onDelete, config }) {
  const [q, setQ] = useState("");
  const filtered = products.filter((p) => (p.name + " " + (p.category || "") + " " + (p.sku || "")).toLowerCase().includes(q.toLowerCase())).sort((a, b) => a.name.localeCompare(b.name, "es"));
  const totalStock = filtered.reduce((a, p) => a + num(p.stock), 0);
  const totalCost = filtered.reduce((a, p) => a + num(p.stock) * num(p.costUsd), 0);
  const totalValue = filtered.reduce((a, p) => a + num(p.stock) * num(p.priceUsd), 0);
  const rate = num(config.rateValue);
  return (
    <div>
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Inventario</h2>
        <div className="flex gap-2">
          <div className="flex items-center gap-2 px-3 rounded-md" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
            <Search size={14} style={{ color: "var(--ink-soft)" }} />
            <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Buscar producto" className="py-2 text-sm outline-none bg-transparent" />
          </div>
          <Btn variant="stamp" onClick={onNew}><Plus size={16} />Nuevo producto</Btn>
        </div>
      </div>
      {products.length === 0 ? <Empty text="Todavía no tienes productos registrados." cta="Agregar tu primer producto" onClick={onNew} /> : (
        <>
          {/* Vista de tarjetas — teléfono */}
          <div className="md:hidden flex flex-col gap-2">
            {filtered.map((p) => {
              const low = num(p.minStock) > 0 && num(p.stock) <= num(p.minStock);
              return (
                <div key={p.id} className="rounded-lg p-3 flex gap-3" style={{ background: "var(--cream)", border: "1px solid " + (low ? "var(--stamp)" : "var(--kraft-dark)") }}>
                  {p.photo ? <img src={p.photo} alt="" className="w-16 h-16 rounded-md object-cover flex-shrink-0" style={{ border: "1px solid var(--kraft-dark)" }} /> : <div className="w-16 h-16 rounded-md flex items-center justify-center flex-shrink-0" style={{ background: "var(--kraft)" }}><Package size={22} style={{ color: "var(--ink-soft)" }} /></div>}
                  <div className="flex-1 min-w-0">
                    <div className="flex items-start justify-between gap-2">
                      <div>
                        <div style={{ fontSize: 17, fontWeight: 700, lineHeight: 1.25 }}>{p.name}</div>
                        <div style={{ fontSize: 14, fontWeight: 500, color: "var(--ink-soft)" }}>{p.category || "—"} {p.sku ? "· " + p.sku : ""}</div>
                      </div>
                      <div className="flex gap-2 flex-shrink-0">
                        <button onClick={() => onEdit(p)} aria-label="Editar"><Pencil size={19} /></button>
                        <button onClick={() => onDelete(p.id)} aria-label="Eliminar" style={{ color: "var(--stamp)" }}><Trash2 size={19} /></button>
                      </div>
                    </div>
                    <div className="flex flex-wrap gap-x-4 gap-y-1 mt-2" style={{ fontFamily: "var(--font-mono)", fontSize: 14.5, fontWeight: 600 }}>
                      <span style={{ color: low ? "var(--stamp)" : "inherit", fontWeight: 700 }}>Stock: {p.stock}{num(p.minStock) > 0 ? " (mín. " + p.minStock + ")" : ""}</span>
                      <span>Costo: {usd(p.costUsd)} <span style={{ color: "var(--ink-soft)", fontWeight: 500 }}>({bs(num(p.costUsd) * rate)})</span></span>
                      <span>Precio: {usd(p.priceUsd)} <span style={{ color: "var(--ink-soft)", fontWeight: 500 }}>({bs(num(p.priceUsd) * rate)})</span></span>
                    </div>
                  </div>
                </div>
              );
            })}
            <div className="rounded-lg p-3 flex flex-wrap gap-x-4 gap-y-1" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)", fontFamily: "var(--font-mono)", fontSize: 14, fontWeight: 600 }}>
              <span>Stock total: {totalStock}</span>
              <span>Costo total: {usd(totalCost)} ({bs(totalCost * rate)})</span>
              <span>Valor total: {usd(totalValue)} ({bs(totalValue * rate)})</span>
            </div>
          </div>

          {/* Vista de tabla — PC */}
          <div className="hidden md:block rounded-lg overflow-x-auto" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
            <table className="ledger w-full">
              <thead><tr><th></th><th>Producto</th><th>Categoría</th><th>Ref</th><th>Stock</th><th>Mínimo</th><th>Costo unit.</th><th>Precio unit.</th><th>Valor costo</th><th>Valor venta</th><th></th></tr></thead>
              <tbody>
                {filtered.map((p) => {
                  const low = num(p.minStock) > 0 && num(p.stock) <= num(p.minStock);
                  return (
                    <tr key={p.id} className={"ledger-row" + (low ? " low" : "")}>
                      <td>{p.photo ? <img src={p.photo} alt="" className="thumb" /> : <div className="thumb-placeholder"><Package size={16} style={{ color: "var(--ink-soft)" }} /></div>}</td>
                      <td>{p.name}</td><td>{p.category || "—"}</td><td style={{ fontFamily: "var(--font-mono)" }}>{p.sku || "—"}</td>
                      <td style={{ fontFamily: "var(--font-mono)", color: low ? "var(--stamp)" : "inherit", fontWeight: low ? 600 : 400 }}>{p.stock}{low && <AlertTriangle size={11} style={{ display: "inline", marginLeft: 4, verticalAlign: -1 }} />}</td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{num(p.minStock) || "—"}</td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{usd(p.costUsd)}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(num(p.costUsd) * rate)}</div></td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{usd(p.priceUsd)}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(num(p.priceUsd) * rate)}</div></td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{usd(num(p.stock) * num(p.costUsd))}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(num(p.stock) * num(p.costUsd) * rate)}</div></td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{usd(num(p.stock) * num(p.priceUsd))}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(num(p.stock) * num(p.priceUsd) * rate)}</div></td>
                      <td><div className="flex gap-2"><button onClick={() => onEdit(p)} aria-label="Editar"><Pencil size={14} /></button><button onClick={() => onDelete(p.id)} aria-label="Eliminar" style={{ color: "var(--stamp)" }}><Trash2 size={14} /></button></div></td>
                    </tr>
                  );
                })}
              </tbody>
              <tfoot><tr style={{ fontWeight: 600 }}><td></td><td colSpan={3}>Totales</td><td style={{ fontFamily: "var(--font-mono)" }}>{totalStock}</td><td></td><td></td><td></td><td style={{ fontFamily: "var(--font-mono)" }}>{usd(totalCost)}<div style={{ fontSize: 11, fontWeight: 400, color: "var(--ink-soft)" }}>{bs(totalCost * rate)}</div></td><td style={{ fontFamily: "var(--font-mono)" }}>{usd(totalValue)}<div style={{ fontSize: 11, fontWeight: 400, color: "var(--ink-soft)" }}>{bs(totalValue * rate)}</div></td><td></td></tr></tfoot>
            </table>
          </div>
        </>
      )}
    </div>
  );
}

async function loadImageEl(src) {
  return new Promise((resolve) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = () => resolve(null);
    img.src = src;
  });
}

async function buildCatalogImage(products, config) {
  const visible = products.filter((p) => !p.hidden).sort((a, b) => a.name.localeCompare(b.name, "es"));
  const cols = 3, cellW = 220, cellH = 260, pad = 24, headerH = 90;
  const rows = Math.max(1, Math.ceil(visible.length / cols));
  const width = cols * cellW + pad * 2;
  const height = headerH + rows * cellH + pad;
  const scale = 2;
  const canvas = document.createElement("canvas");
  canvas.width = width * scale; canvas.height = height * scale;
  const ctx = canvas.getContext("2d");
  ctx.scale(scale, scale);
  ctx.fillStyle = "#F6EFDF"; ctx.fillRect(0, 0, width, height);
  ctx.textBaseline = "top"; ctx.textAlign = "center";
  ctx.font = "bold 26px sans-serif"; ctx.fillStyle = "#2B2016";
  ctx.fillText(config.businessName, width / 2, 24);
  ctx.font = "13px sans-serif"; ctx.fillStyle = "#6B5A45";
  ctx.fillText("Catálogo de productos", width / 2, 56);

  const images = await Promise.all(visible.map((p) => (p.photo ? loadImageEl(p.photo) : Promise.resolve(null))));

  visible.forEach((p, i) => {
    const col = i % cols, row = Math.floor(i / cols);
    const x = pad + col * cellW, y = headerH + row * cellH;
    const photoSize = cellW - 24;
    ctx.fillStyle = "#E9E3D3";
    ctx.fillRect(x + 12, y, photoSize, photoSize);
    const img = images[i];
    const unavailable = num(p.stock) <= 0;
    if (img) { ctx.globalAlpha = unavailable ? 0.4 : 1; ctx.drawImage(img, x + 12, y, photoSize, photoSize); ctx.globalAlpha = 1; }
    ctx.textAlign = "left"; ctx.font = "bold 15px sans-serif"; ctx.fillStyle = "#2B2016";
    ctx.fillText(p.name.length > 22 ? p.name.slice(0, 20) + "…" : p.name, x + 12, y + photoSize + 10);
    if (unavailable) {
      ctx.font = "bold 13px sans-serif"; ctx.fillStyle = "#C6412B";
      ctx.fillText("No disponible", x + 12, y + photoSize + 32);
    } else {
      ctx.font = "bold 14px monospace"; ctx.fillStyle = "#2B2016";
      ctx.fillText(usd(p.priceUsd), x + 12, y + photoSize + 32);
    }
  });
  return canvas;
}

function Catalogo({ products, config, onToggleHidden, notify }) {
  const [generating, setGenerating] = useState(false);
  const [catalogImg, setCatalogImg] = useState(null);
  const shareCatalog = async () => {
    setGenerating(true);
    try {
      const canvas = await buildCatalogImage(products, config);
      await new Promise((resolve) => {
        canvas.toBlob(async (blob) => {
          const file = new File([blob], "catalogo.png", { type: "image/png" });
          if (navigator.share && navigator.canShare && navigator.canShare({ files: [file] })) {
            try { await navigator.share({ files: [file], title: config.businessName, text: "Catálogo de " + config.businessName }); }
            catch (e) { /* cerrado por el usuario */ }
          } else {
            setCatalogImg(canvas.toDataURL("image/png"));
          }
          resolve();
        }, "image/png", 1);
      });
    } catch (e) {
      notify("No se pudo generar la imagen del catálogo.");
    }
    setGenerating(false);
  };
  return (
    <div>
      <div className="flex items-center justify-between mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Catálogo virtual</h2>
        {products.length > 0 && <Btn variant="limon" disabled={generating} onClick={shareCatalog} className="text-base py-2.5 px-4"><Camera size={20} />{generating ? "Generando…" : "Compartir catálogo"}</Btn>}
      </div>
      {products.length === 0 ? <Empty text="Agrega productos en Inventario para verlos aquí." /> : (
        <div className="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-6 lg:grid-cols-8 gap-2">
          {products.slice().sort((a, b) => a.name.localeCompare(b.name, "es")).map((p) => {
            const unavailable = num(p.stock) <= 0;
            return (
              <div key={p.id} className="rounded-lg p-3 relative" style={{ background: p.hidden ? "rgba(43,32,22,0.05)" : "var(--cream)", border: "1px solid var(--kraft-dark)", opacity: p.hidden ? 0.55 : 1 }}>
                <button onClick={() => onToggleHidden(p)} className="absolute top-2 right-2" aria-label={p.hidden ? "Mostrar en catálogo" : "Ocultar del catálogo"}>{p.hidden ? <EyeOff size={14} /> : <Eye size={14} />}</button>
                <div className="w-full aspect-square rounded-md flex items-center justify-center mb-2 overflow-hidden" style={{ background: "var(--kraft)" }}>
                  {p.photo ? <img src={p.photo} alt={p.name} className="w-full h-full object-cover" style={{ opacity: unavailable ? 0.4 : 1 }} /> : <Package size={26} style={{ color: "var(--ink-soft)" }} />}
                </div>
                <div className="text-sm font-medium leading-tight">{p.name}</div>
                <div className="text-xs" style={{ color: "var(--ink-soft)" }}>{p.category || " "}</div>
                {unavailable ? (
                  <div className="text-xs mt-1 font-semibold" style={{ color: "var(--stamp)" }}>No disponible</div>
                ) : (
                  <div className="mt-1" style={{ fontFamily: "var(--font-mono)" }}>{usd(p.priceUsd)}</div>
                )}
              </div>
            );
          })}
        </div>
      )}
      {catalogImg && (
        <div className="mt-4 text-center">
          <img src={catalogImg} alt="Catálogo" className="w-full rounded-lg" style={{ border: "1px solid var(--kraft-dark)", maxWidth: 420, margin: "0 auto" }} />
          <p className="text-xs mt-2 font-medium" style={{ color: "var(--caramel)" }}>Mantén presionada la imagen y elige "Compartir" o "Enviar a WhatsApp".</p>
        </div>
      )}
    </div>
  );
}

function MonthCalendar({ cursor, setCursor, selectedDay, onSelectDay, dayData, renderBadge }) {
  const offset = (new Date(cursor.y, cursor.m, 1).getDay() + 6) % 7; // semana empieza en lunes
  const days = new Date(cursor.y, cursor.m + 1, 0).getDate();
  const todayKey = dayKeyOf(new Date().toISOString());
  const prev = () => setCursor(cursor.m === 0 ? { y: cursor.y - 1, m: 11 } : { y: cursor.y, m: cursor.m - 1 });
  const next = () => setCursor(cursor.m === 11 ? { y: cursor.y + 1, m: 0 } : { y: cursor.y, m: cursor.m + 1 });
  const cells = [];
  for (let i = 0; i < offset; i++) cells.push(null);
  for (let d = 1; d <= days; d++) cells.push(d);
  return (
    <div>
      <div className="flex items-center justify-between mb-2">
        <button onClick={prev} aria-label="Mes anterior" className="px-4 py-1 text-2xl">‹</button>
        <div className="font-semibold text-base" style={{ textTransform: "capitalize" }}>{MESES[cursor.m]} {cursor.y}</div>
        <button onClick={next} aria-label="Mes siguiente" className="px-4 py-1 text-2xl">›</button>
      </div>
      <div className="grid grid-cols-7 gap-1 text-center text-xs mb-1" style={{ color: "var(--ink-soft)" }}>
        {["L", "M", "M", "J", "V", "S", "D"].map((d, i) => <div key={i}>{d}</div>)}
      </div>
      <div className="grid grid-cols-7 gap-1">
        {cells.map((d, i) => {
          if (!d) return <div key={"e" + i} />;
          const key = cursor.y + "-" + pad2(cursor.m + 1) + "-" + pad2(d);
          const data = dayData.get(key);
          const selected = selectedDay === key;
          return (
            <button key={key} onClick={() => onSelectDay(key)} className="rounded-md flex flex-col items-center justify-center"
              style={{ minHeight: 48, border: "1px solid " + (key === todayKey ? "var(--stamp)" : "var(--kraft-dark)"), background: selected ? "var(--sidebar-active)" : data ? "var(--kraft)" : "transparent", color: selected ? "#FFFFFF" : "var(--ink)" }}>
              <span className="text-sm font-semibold">{d}</span>
              <span style={{ fontSize: 10, lineHeight: 1.1, minHeight: 11, fontWeight: 700, color: selected ? "#FFFFFF" : "var(--limon)" }}>{data ? renderBadge(data) : ""}</span>
            </button>
          );
        })}
      </div>
    </div>
  );
}

function BalanceCaja({ sales, config }) {
  const rate = num(config.rateValue);
  const [cursor, setCursor] = useState(() => { const d = new Date(); return { y: d.getFullYear(), m: d.getMonth() }; });
  const [selectedDay, setSelectedDay] = useState(null);
  // Cada cobro: venta pagada al momento (en su fecha) o abono a una deuda (en la fecha del abono)
  const events = useMemo(() => {
    const out = [];
    sales.forEach((s) => {
      if (s.status === "pagado") out.push({ date: s.date, amount: num(s.totalUsd), client: s.clientName, kind: "Venta pagada", inv: s.invoiceNumber });
      else (s.payments || []).forEach((pm) => { if (pm.date) out.push({ date: pm.date, amount: num(pm.amountUsd), client: s.clientName, kind: "Abono", inv: s.invoiceNumber }); });
    });
    return out.filter((e) => e.amount > 0).sort((a, b) => new Date(b.date) - new Date(a.date));
  }, [sales]);
  const monthKey = cursor.y + "-" + pad2(cursor.m + 1);
  const monthEvents = events.filter((e) => dayKeyOf(e.date).slice(0, 7) === monthKey);
  const dayTotals = new Map();
  monthEvents.forEach((e) => { const k = dayKeyOf(e.date); dayTotals.set(k, (dayTotals.get(k) || 0) + e.amount); });
  const monthTotal = monthEvents.reduce((a, e) => a + e.amount, 0);
  const lastDay = new Date(cursor.y, cursor.m + 1, 0).getDate();
  const shown = selectedDay ? monthEvents.filter((e) => dayKeyOf(e.date) === selectedDay) : monthEvents;
  const shownTotal = shown.reduce((a, e) => a + e.amount, 0);
  const groupsByDay = [];
  shown.forEach((e) => {
    const k = dayKeyOf(e.date);
    let g = groupsByDay.find((x) => x.key === k);
    if (!g) { g = { key: k, total: 0, items: [] }; groupsByDay.push(g); }
    g.total += e.amount; g.items.push(e);
  });
  return (
    <div>
      <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl mb-4">Balance de caja</h2>
      <div className="rounded-lg p-4 mb-4" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <div className="text-xs" style={{ color: "var(--ink-soft)", textTransform: "capitalize" }}>Balance de {MESES[cursor.m]} {cursor.y} (del 1 al {lastDay})</div>
        <div style={{ fontFamily: "var(--font-mono)", fontSize: 28, fontWeight: 700, color: "var(--limon)" }}>{usd(monthTotal)}</div>
        <div style={{ fontFamily: "var(--font-mono)", fontSize: 14, color: "var(--ink-soft)" }}>{bs(monthTotal * rate)} · {monthEvents.length} {monthEvents.length === 1 ? "cobro" : "cobros"}</div>
      </div>
      <div className="rounded-lg p-4 mb-4" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <MonthCalendar cursor={cursor} setCursor={(c) => { setCursor(c); setSelectedDay(null); }} selectedDay={selectedDay} dayData={dayTotals}
          renderBadge={(v) => "$" + v.toLocaleString("es-VE", { maximumFractionDigits: 0 })}
          onSelectDay={(k) => setSelectedDay(selectedDay === k ? null : k)} />
        <p className="text-xs mt-2" style={{ color: "var(--ink-soft)" }}>El monto en verde es lo cobrado ese día. Toca un día para ver sus cobros; tócalo otra vez para ver todo el mes.</p>
      </div>
      <div className="rounded-lg p-4" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <div className="flex items-center justify-between mb-2 flex-wrap gap-2">
          <h3 className="text-sm font-medium">{selectedDay ? "Cobros del " + fmtDay(selectedDay) : "Cobros del mes"}</h3>
          <span style={{ fontFamily: "var(--font-mono)", fontWeight: 700 }}>{usd(shownTotal)} <span style={{ fontSize: 12, fontWeight: 400, color: "var(--ink-soft)" }}>({bs(shownTotal * rate)})</span></span>
        </div>
        {groupsByDay.length === 0 ? <p className="text-xs" style={{ color: "var(--ink-soft)" }}>No hay cobros {selectedDay ? "ese día" : "este mes"}.</p> : (
          <div className="flex flex-col gap-3">
            {groupsByDay.map((g) => (
              <div key={g.key}>
                {!selectedDay && <div className="text-xs font-semibold mb-1" style={{ color: "var(--ink-soft)" }}>{fmtDay(g.key)} · {usd(g.total)}</div>}
                <table className="ledger w-full">
                  <tbody>
                    {g.items.map((e, i) => (
                      <tr key={i}>
                        <td><b>{e.client}</b><div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{e.kind} · factura #{e.inv} · {new Date(e.date).toLocaleTimeString("es-VE", { hour: "2-digit", minute: "2-digit" })}</div></td>
                        <td style={{ fontFamily: "var(--font-mono)", textAlign: "right", whiteSpace: "nowrap" }}>{usd(e.amount)}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(e.amount * rate)}</div></td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}

function Ventas({ groups, onNueva, onAbono, onVerFactura, onVerFacturaSingle, onDevolucion, onDeleteSale, onEditNote, onEditDiscount, config }) {
  const [q, setQ] = useState("");
  const [calOpen, setCalOpen] = useState(false);
  const [selectedDay, setSelectedDay] = useState(null);
  const [cursor, setCursor] = useState(() => { const d = new Date(); return { y: d.getFullYear(), m: d.getMonth() }; });
  const dayData = useMemo(() => {
    const m = new Map();
    groups.forEach((g) => g.sales.forEach((s) => { const k = dayKeyOf(salePaidDate(s)); m.set(k, (m.get(k) || 0) + 1); }));
    return m;
  }, [groups]);
  const byDay = selectedDay
    ? groups.map((g) => {
        const ss = g.sales.filter((s) => dayKeyOf(salePaidDate(s)) === selectedDay);
        if (ss.length === 0) return null;
        return { ...g, sales: ss, totalUsd: ss.reduce((a, s) => a + num(s.totalUsd), 0), lastDate: salePaidDate(ss[0]) };
      }).filter(Boolean).sort((a, b) => new Date(b.lastDate) - new Date(a.lastDate))
    : groups;
  const filtered = byDay.filter((g) => g.clientName.toLowerCase().includes(q.toLowerCase()));
  const dayCount = filtered.reduce((a, g) => a + g.sales.length, 0);
  const dayTotal = filtered.reduce((a, g) => a + num(g.totalUsd), 0);
  return (
    <div>
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Ventas</h2>
        <div className="flex gap-2 items-center">
          <div className="flex items-center gap-2 px-3 rounded-md" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)", flex: "1 1 0", minWidth: 0 }}>
            <Search size={14} style={{ color: "var(--ink-soft)" }} />
            <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Buscar cliente" className="py-2 text-sm outline-none bg-transparent" style={{ minWidth: 0, width: "100%" }} />
          </div>
          <Btn variant="ghost" onClick={() => setCalOpen(true)} title="Calendario de ventas"><CalendarIcon size={20} /></Btn>
          <Btn variant="stamp" onClick={onNueva}><Plus size={16} />Registrar venta</Btn>
        </div>
      </div>
      {selectedDay && (
        <div className="rounded-lg p-3 mb-3 flex items-center justify-between gap-2 flex-wrap" style={{ background: "var(--cream)", border: "1px solid var(--sidebar-active)" }}>
          <div className="text-sm"><b>Ventas completadas el {fmtDay(selectedDay)}</b><div className="text-xs" style={{ color: "var(--ink-soft)" }}>{dayCount} {dayCount === 1 ? "venta" : "ventas"} · {usd(dayTotal)} ({bs(dayTotal * num(config.rateValue))})</div></div>
          <Btn variant="ghost" onClick={() => setSelectedDay(null)}>Quitar filtro</Btn>
        </div>
      )}
      {calOpen && (
        <Modal title="Calendario de ventas" onClose={() => setCalOpen(false)}>
          <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>Toca un día para ver las ventas que se completaron (se pagaron) ese día. El número marca cuántas fueron.</p>
          <MonthCalendar cursor={cursor} setCursor={setCursor} selectedDay={selectedDay} dayData={dayData} renderBadge={(n) => String(n)}
            onSelectDay={(k) => { setSelectedDay(k); setCalOpen(false); }} />
          <div className="flex gap-2 justify-end mt-3">
            <Btn variant="ghost" onClick={() => { const d = new Date(); setCursor({ y: d.getFullYear(), m: d.getMonth() }); }}>Ir a hoy</Btn>
            <Btn variant="ghost" onClick={() => { setSelectedDay(null); setCalOpen(false); }}>Ver todas</Btn>
          </div>
        </Modal>
      )}
      {groups.length === 0 ? <Empty text="Aún no has registrado ninguna venta." cta="Registrar primera venta" onClick={onNueva} /> : (
        <div className="flex flex-col gap-2">
          {filtered.length === 0 && <p className="text-sm" style={{ color: "var(--ink-soft)" }}>No hay ventas completadas {selectedDay ? "ese día" : "con ese nombre"}.</p>}
          {filtered.map((g) => (
            <details key={g.key} className="rounded-lg p-3" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
              <summary className="flex flex-wrap items-center justify-between gap-2 cursor-pointer">
                <span className="text-base"><b>{g.clientName}</b>{g.sales.some((s) => num(s.discountPercent) > 0) && <span className="ml-1 px-1.5 py-0.5 rounded text-xs font-semibold" style={{ background: "var(--caramel)", color: "#fff" }}>% desc.</span>}{g.sales.length > 1 && " · " + g.sales.length + " compras"} · último pago: {fmtDateTime(g.lastDate)}</span>
                <span className="flex items-center gap-3">
                  <span style={{ fontFamily: "var(--font-mono)", fontSize: 16, fontWeight: 600 }}>{usd(g.totalUsd)} <span style={{ fontSize: 12, fontWeight: 400, color: "var(--ink-soft)" }}>({bs(g.totalUsd * num(config.rateValue))})</span></span>
                  <span style={{ color: g.debt > 0.005 ? "var(--stamp)" : "var(--limon)", fontSize: 13, fontWeight: 600 }}>{g.debt > 0.005 ? "debe " + usd(g.debt) : "al día"}</span>
                  <button onClick={(e) => { e.preventDefault(); onVerFactura(g.sales[0]); }} title="Ver factura"><FileText size={15} /></button>
                </span>
              </summary>
              <div className="flex flex-col gap-2 mt-2">
                {g.sales.map((s) => (
                  <div key={s.id} className="rounded-md p-2" style={{ border: "1px solid var(--kraft-dark)" }}>
                    <div className="flex flex-wrap items-center justify-between gap-2 mb-1">
                      <span className="text-xs" style={{ color: "var(--ink-soft)" }}>#{s.invoiceNumber} · pagó {fmtDateTime(salePaidDate(s))}</span>
                      <span className="flex items-center gap-2 flex-wrap">
                        <span style={{ fontFamily: "var(--font-mono)", fontSize: 13 }}>{usd(s.totalUsd)} <span style={{ fontSize: 11, color: "var(--ink-soft)" }}>({bs(s.totalUsd * num(config.rateValue))})</span></span>
                        {num(s.discountPercent) > 0 && <button onClick={() => onEditDiscount(s)} className="px-1.5 py-0.5 rounded" style={{ background: "var(--caramel)", color: "#fff", fontSize: 11, fontWeight: 600 }}>-{s.discountPercent}%</button>}
                        <span style={{ color: s.status === "pagado" ? "var(--limon)" : "var(--stamp)", fontSize: 11 }}>{s.status === "pagado" ? "pagado" : "crédito · debe " + usd(num(s.totalUsd) - num(s.paidAmountUsd))}</span>
                        {s.items.length > 0 && <button onClick={() => onDevolucion(s)} title="Registrar devolución" style={{ color: "var(--caramel)" }}><RotateCcw size={14} /></button>}
                        {s.status === "credito" && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005 && <Btn variant="ghost" onClick={() => onAbono(s)}>Abonar</Btn>}
                        <button onClick={() => onVerFacturaSingle(s)} title="Ver/compartir solo esta factura"><FileText size={14} /></button>
                        <button onClick={() => onDeleteSale(s.id)} title="Eliminar este registro de venta" style={{ color: "var(--stamp)" }}><Trash2 size={14} /></button>
                      </span>
                    </div>
                    <div className="flex items-center gap-2 mb-1">
                      <button onClick={() => onEditNote(s)} className="text-xs inline-flex items-center gap-1" style={{ color: "var(--caramel)" }}>
                        {s.notes && s.notes.length > 0 ? "📝 " + s.notes[s.notes.length - 1].text : "+ agregar descripción"} <Pencil size={11} />
                      </button>
                      {!(num(s.discountPercent) > 0) && <button onClick={() => onEditDiscount(s)} className="text-xs" style={{ color: "var(--ink-soft)" }}>+ descuento</button>}
                    </div>
                    <table className="ledger w-full">
                      <thead><tr><th>Producto</th><th>Cant.</th><th>Precio</th><th>Subtotal</th></tr></thead>
                      <tbody>{sortedItems(s.items).map((it, idx) => (<tr key={idx}><td>{it.name}</td><td>{it.qty}</td><td>{usd(it.unitPriceUsd)}</td><td>{usd(it.qty * it.unitPriceUsd)}</td></tr>))}</tbody>
                    </table>
                  </div>
                ))}
              </div>
            </details>
          ))}
        </div>
      )}
    </div>
  );
}

function Deudas({ groups, onAbono, onAbonoSale, config, onVerFactura, onVerFacturaSingle, onDevolucion, onAddProduct, onNuevaDeuda, onEditNote, onEditDiscount, notify }) {
  const [waGroup, setWaGroup] = useState(null);
  const [waBusy, setWaBusy] = useState(false);
  const [waPreview, setWaPreview] = useState(null);
  const pendingGroup = (g) => {
    const sales = g.sales.filter((s) => s.status === "credito" && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005);
    const totalUsd = sales.reduce((a, s) => a + num(s.totalUsd), 0);
    const paidUsd = sales.reduce((a, s) => a + num(s.paidAmountUsd), 0);
    return { ...g, sales, totalUsd, paidUsd, debt: Math.max(0, totalUsd - paidUsd) };
  };
  const sendReminder = (g) => {
    if (!waPhone(g.clientPhone)) { notify("Este cliente no tiene un número de teléfono registrado. Agrégalo en Clientes."); return; }
    setWaPreview(null);
    setWaGroup(g);
  };
  const sendWaText = (g) => {
    const msg = reminderMessage(config) + "\n\n" + buildInvoiceText(pendingGroup(g), config, "both", 0);
    window.open("https://wa.me/" + waPhone(g.clientPhone) + "?text=" + encodeURIComponent(msg), "_blank");
    setWaGroup(null);
  };
  const sendWaImage = async (g) => {
    setWaBusy(true);
    try {
      const canvas = buildInvoiceImage(pendingGroup(g), config, "both", 0);
      await new Promise((resolve) => {
        canvas.toBlob(async (blob) => {
          const file = new File([blob], "factura.png", { type: "image/png" });
          if (navigator.share && navigator.canShare && navigator.canShare({ files: [file] })) {
            try { await navigator.share({ files: [file], title: config.businessName, text: reminderMessage(config) }); setWaGroup(null); } catch (e) { /* cerrado por el usuario */ }
          } else {
            setWaPreview(canvas.toDataURL("image/png"));
          }
          resolve();
        }, "image/png", 1);
      });
    } catch (e) { notify("No se pudo generar la imagen de la factura."); }
    setWaBusy(false);
  };
  const [q, setQ] = useState("");
  const filtered = groups.filter((g) => g.clientName.toLowerCase().includes(q.toLowerCase()));
  const totalDeuda = groups.reduce((a, g) => a + num(g.debt), 0);
  return (
    <div>
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Deudas</h2>
        <div className="flex items-center gap-2 flex-wrap">
          <div className="flex items-center gap-2 px-3 rounded-md" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
            <Search size={14} style={{ color: "var(--ink-soft)" }} />
            <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Buscar cliente" className="py-2 text-sm outline-none bg-transparent" />
          </div>
          <Btn variant="stamp" onClick={onNuevaDeuda}><Plus size={16} />Nueva deuda</Btn>
        </div>
      </div>
      {waGroup && (
        <Modal title={"Enviar a " + waGroup.clientName} onClose={() => setWaGroup(null)}>
          <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>Se enviará este mensaje junto con la factura de lo que debe:</p>
          <div className="rounded-md p-3 mb-3 text-sm" style={{ background: "var(--kraft)", whiteSpace: "pre-line" }}>{reminderMessage(config)}</div>
          <div className="flex flex-col gap-2">
            <Btn variant="limon" disabled={waBusy} onClick={() => sendWaImage(waGroup)} className="w-full justify-center py-3"><Camera size={18} />{waBusy ? "Preparando…" : "Factura como imagen + mensaje"}</Btn>
            <p className="text-xs" style={{ color: "var(--ink-soft)" }}>Se abre el menú de compartir: elige WhatsApp y luego el chat del cliente.</p>
            <Btn variant="ghost" onClick={() => sendWaText(waGroup)} className="w-full justify-center py-3"><MessageCircle size={18} />Factura en texto + mensaje (directo al chat del cliente)</Btn>
          </div>
          {waPreview && (
            <div className="mt-3 text-center">
              <img src={waPreview} alt="Factura" className="w-full rounded-lg" style={{ border: "1px solid var(--kraft-dark)", maxWidth: 340, margin: "0 auto" }} />
              <p className="text-xs mt-2 font-medium" style={{ color: "var(--caramel)" }}>Mantén presionada la imagen y elige "Compartir" para enviarla por WhatsApp.</p>
            </div>
          )}
        </Modal>
      )}
      {groups.length > 0 && (
        <div className="rounded-lg p-3 mb-3 flex items-center justify-between gap-2 flex-wrap" style={{ background: "var(--cream)", border: "1px solid var(--stamp)" }}>
          <div>
            <div className="text-xs" style={{ color: "var(--ink-soft)" }}>Total en deudas pendientes · {groups.length} {groups.length === 1 ? "cliente" : "clientes"}</div>
            <div style={{ fontFamily: "var(--font-mono)", color: "var(--stamp)", fontSize: 24, fontWeight: 700 }}>{usd(totalDeuda)}</div>
          </div>
          <div style={{ fontFamily: "var(--font-mono)", fontSize: 16, fontWeight: 600, color: "var(--ink-soft)" }}>{bs(totalDeuda * num(config.rateValue))}</div>
        </div>
      )}
      {groups.length === 0 ? <Empty text="No tienes clientes con deudas pendientes." cta="Registrar una deuda" onClick={onNuevaDeuda} /> : (
        <div className="flex flex-col gap-2">
          {filtered.map((g) => {
            const credits = g.sales.filter((s) => s.status === "credito" && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005);
            return (
              <details key={g.key} className="rounded-lg p-3" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
                <summary className="flex flex-col gap-2 cursor-pointer">
                  <span className="text-base"><b>{g.clientName}</b>{credits.some((s) => num(s.discountPercent) > 0) && <span className="ml-1 px-1.5 py-0.5 rounded text-xs font-semibold" style={{ background: "var(--caramel)", color: "#fff" }}>% desc.</span>}</span>
                  <span className="flex items-center gap-2 flex-wrap">
                    <span style={{ fontFamily: "var(--font-mono)", color: "var(--stamp)", fontSize: 16, fontWeight: 600 }}>{usd(g.debt)} <span style={{ fontSize: 12, fontWeight: 400, color: "var(--ink-soft)" }}>({bs(g.debt * num(config.rateValue))})</span></span>
                    <Btn variant="ghost" onClick={(e) => { e.preventDefault(); onAbono(g); }}>Abonar completo</Btn>
                    <button onClick={(e) => { e.preventDefault(); onAddProduct(g); }} title="Agregar producto a esta cuenta" style={{ color: "var(--caramel)" }}><Plus size={22} /></button>
                    <button onClick={(e) => { e.preventDefault(); onVerFactura(g.sales[0]); }} title="Ver factura"><FileText size={15} /></button>
                    <button onClick={(e) => { e.preventDefault(); sendReminder(g); }} title="Enviar recordatorio por WhatsApp" style={{ color: "var(--limon)" }}><MessageCircle size={17} /></button>
                  </span>
                </summary>
                <div className="flex flex-col gap-2 mt-2">
                  {credits.map((s) => {
                    const debe = num(s.totalUsd) - num(s.paidAmountUsd);
                    const noteText = s.notes && s.notes.length > 0 ? s.notes[s.notes.length - 1].text : "";
                    return (
                      <details key={s.id} className="rounded-md p-2" style={{ border: "1px solid var(--kraft-dark)" }}>
                        <summary className="flex flex-wrap items-center justify-between gap-2 cursor-pointer text-xs">
                          <span style={{ color: "var(--ink-soft)" }}>
                            Factura #{s.invoiceNumber} · {fmtDateTime(s.date)}
                            <button onClick={(e) => { e.preventDefault(); onEditNote(s); }} className="ml-1 inline-flex items-center gap-1" style={{ color: "var(--caramel)", fontWeight: 500 }}>
                              {noteText ? "· " + noteText : "+ agregar descripción"} <Pencil size={11} />
                            </button>
                          </span>
                          <span className="flex items-center gap-2 flex-wrap">
                            <span style={{ fontFamily: "var(--font-mono)" }}>Total {usd(s.totalUsd)} <span style={{ color: "var(--ink-soft)" }}>({bs(s.totalUsd * num(config.rateValue))})</span></span>
                            {num(s.discountPercent) > 0 ? (
                              <button onClick={(e) => { e.preventDefault(); onEditDiscount(s); }} className="px-1.5 py-0.5 rounded" style={{ background: "var(--caramel)", color: "#fff", fontSize: 11, fontWeight: 600 }}>-{s.discountPercent}%</button>
                            ) : (
                              <button onClick={(e) => { e.preventDefault(); onEditDiscount(s); }} className="text-xs" style={{ color: "var(--ink-soft)" }}>+ descuento</button>
                            )}
                            <span style={{ fontFamily: "var(--font-mono)", color: debe > 0.005 ? "var(--stamp)" : "var(--limon)" }}>Debe {usd(debe)} <span style={{ color: "var(--ink-soft)" }}>({bs(debe * num(config.rateValue))})</span></span>
                            {debe > 0.005 && <Btn variant="ghost" onClick={(e) => { e.preventDefault(); onAbonoSale(s); }}>Abonar</Btn>}
                            {s.items.length > 0 && <button onClick={(e) => { e.preventDefault(); onDevolucion(s); }} title="Registrar devolución" style={{ color: "var(--caramel)" }}><RotateCcw size={14} /></button>}
                            <button onClick={(e) => { e.preventDefault(); onVerFacturaSingle(s); }} title="Ver/compartir solo esta factura"><FileText size={14} /></button>
                          </span>
                        </summary>
                        <table className="ledger w-full mt-1">
                          <thead><tr><th>Producto</th><th>Cant.</th><th>Precio</th><th>Subtotal</th></tr></thead>
                          <tbody>{sortedItems(s.items).map((it, idx) => (<tr key={idx}><td>{it.name}</td><td>{it.qty}</td><td>{usd(it.unitPriceUsd)}</td><td>{usd(it.qty * it.unitPriceUsd)}</td></tr>))}</tbody>
                        </table>
                      </details>
                    );
                  })}
                </div>
              </details>
            );
          })}
        </div>
      )}
    </div>
  );
}

function Clientes({ config, clients, onNew, onEdit, onDelete, clientDebt, clientBought }) {
  return (
    <div>
      <div className="flex items-center justify-between mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Clientes <span style={{ fontSize: 15, fontWeight: 500, color: "var(--ink-soft)", fontFamily: "var(--font-body)" }}>· {clients.length} {clients.length === 1 ? "cliente registrado" : "clientes registrados"}</span></h2>
        <Btn variant="stamp" onClick={onNew}><Plus size={16} />Nuevo cliente</Btn>
      </div>
      {clients.length === 0 ? <Empty text="Aún no registras clientes." cta="Agregar primer cliente" onClick={onNew} /> : (
        <div className="rounded-lg overflow-x-auto" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
          <table className="ledger w-full">
            <thead><tr><th>Nombre</th><th>Teléfono</th><th>Total comprado</th><th>Deuda actual</th><th></th></tr></thead>
            <tbody>
              {clients.slice().sort((a, b) => a.name.localeCompare(b.name, "es")).map((c) => (
                <tr key={c.id} className="ledger-row">
                  <td>{c.name}</td><td>{c.phone || "—"}</td>
                  <td style={{ fontFamily: "var(--font-mono)" }}>{usd(clientBought(c.id))}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(clientBought(c.id) * num(config.rateValue))}</div></td>
                  <td style={{ fontFamily: "var(--font-mono)", color: clientDebt(c.id) > 0 ? "var(--stamp)" : "inherit" }}>{usd(clientDebt(c.id))}<div style={{ fontSize: 11, color: "var(--ink-soft)" }}>{bs(clientDebt(c.id) * num(config.rateValue))}</div></td>
                  <td><div className="flex gap-2"><button onClick={() => onEdit(c)} aria-label="Editar"><Pencil size={14} /></button><button onClick={() => onDelete(c.id)} aria-label="Eliminar" style={{ color: "var(--stamp)" }}><Trash2 size={14} /></button></div></td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  );
}

function Conteo({ counts, countDraft, onStart, setCountedVal, onSave, onCancel, setNote }) {
  if (countDraft) {
    const diffs = countDraft.items.filter((i) => num(i.counted) !== num(i.expected));
    return (
      <div>
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl mb-1">Nuevo conteo — {countDraft.date}</h2>
        <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>Cuenta físicamente tu mercancía y compara con lo que el sistema tiene registrado.</p>
        <TextInput placeholder="Nota (opcional)" value={countDraft.note} onChange={(e) => setNote(e.target.value)} className="mb-3 max-w-sm" />
        <div className="rounded-lg overflow-x-auto" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
          <table className="ledger w-full">
            <thead><tr><th>Producto</th><th>Sistema</th><th>Contado</th><th>Diferencia</th></tr></thead>
            <tbody>
              {countDraft.items.map((it, idx) => {
                const diff = num(it.counted) - num(it.expected);
                return (<tr key={it.productId} className="ledger-row"><td>{it.name}</td><td style={{ fontFamily: "var(--font-mono)" }}>{it.expected}</td><td><TextInput type="number" value={it.counted} onChange={(e) => setCountedVal(idx, e.target.value)} style={{ width: 90 }} /></td><td style={{ fontFamily: "var(--font-mono)", color: diff === 0 ? "var(--ink-soft)" : diff > 0 ? "var(--limon)" : "var(--stamp)" }}>{diff > 0 ? "+" + diff : diff}</td></tr>);
              })}
            </tbody>
          </table>
        </div>
        <div className="flex flex-wrap gap-2 mt-4">
          <Btn variant="ghost" onClick={onCancel}>Cancelar</Btn>
          <Btn variant="ghost" onClick={() => onSave(false)}>Guardar solo el registro</Btn>
          <Btn variant="stamp" onClick={() => onSave(true)}><Check size={16} />Guardar y ajustar inventario ({diffs.length})</Btn>
        </div>
      </div>
    );
  }
  return (
    <div>
      <div className="flex items-center justify-between mb-4">
        <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl">Conteo de inventario</h2>
        <Btn variant="stamp" onClick={onStart}><Plus size={16} />Nuevo conteo</Btn>
      </div>
      {counts.length === 0 ? <Empty text="No has hecho ningún conteo de inventario todavía." cta="Iniciar primer conteo" onClick={onStart} /> : (
        <div className="flex flex-col gap-2">
          {counts.map((c) => {
            const diffs = c.items.filter((i) => i.diff !== 0);
            return (
              <details key={c.id} className="rounded-lg p-3" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
                <summary className="cursor-pointer text-sm">{c.date} — {diffs.length} diferencias {c.note ? "· " + c.note : ""}</summary>
                <table className="ledger w-full mt-2"><thead><tr><th>Producto</th><th>Sistema</th><th>Contado</th><th>Diferencia</th></tr></thead>
                  <tbody>{c.items.map((it, idx) => (<tr key={idx}><td>{it.name}</td><td>{it.expected}</td><td>{it.counted}</td><td style={{ color: it.diff === 0 ? "inherit" : it.diff > 0 ? "var(--limon)" : "var(--stamp)" }}>{it.diff > 0 ? "+" + it.diff : it.diff}</td></tr>))}</tbody>
                </table>
              </details>
            );
          })}
        </div>
      )}
    </div>
  );
}

function SimpleLineChart({ data, series }) {
  const w = 600, h = 260, padL = 40, padR = 10, padT = 10, padB = 36;
  const max = Math.max(1, ...data.flatMap((d) => series.map((s) => Number(d[s.key]) || 0)));
  const stepX = data.length > 1 ? (w - padL - padR) / (data.length - 1) : 0;
  const scaleY = (v) => h - padB - (v / max) * (h - padT - padB);
  const scaleX = (i) => padL + i * stepX;
  const ticks = [0, 0.25, 0.5, 0.75, 1].map((f) => Math.round(max * f));
  return (
    <div style={{ width: "100%" }}>
      <svg viewBox={"0 0 " + w + " " + h} style={{ width: "100%", height: 260 }}>
        {ticks.map((t, i) => (
          <g key={i}>
            <line x1={padL} x2={w - padR} y1={scaleY(t)} y2={scaleY(t)} stroke="var(--kraft-dark)" strokeDasharray="3 3" />
            <text x={padL - 6} y={scaleY(t)} fontSize="10" fill="var(--ink-soft)" textAnchor="end" dominantBaseline="middle">{t}</text>
          </g>
        ))}
        {data.map((d, i) => (
          <text key={i} x={scaleX(i)} y={h - padB + 16} fontSize="10" fill="var(--ink-soft)" textAnchor="middle">{d.label}</text>
        ))}
        {series.map((s) => (
          <polyline key={s.key} fill="none" stroke={s.color} strokeWidth="2"
            points={data.map((d, i) => scaleX(i) + "," + scaleY(Number(d[s.key]) || 0)).join(" ")} />
        ))}
        {series.map((s) => data.map((d, i) => (
          <circle key={s.key + i} cx={scaleX(i)} cy={scaleY(Number(d[s.key]) || 0)} r="3" fill={s.color} />
        )))}
      </svg>
      <div className="flex gap-4 justify-center mt-1">
        {series.map((s) => (
          <span key={s.key} className="text-xs flex items-center gap-1"><span style={{ width: 10, height: 10, background: s.color, borderRadius: 2, display: "inline-block" }} />{s.label}</span>
        ))}
      </div>
    </div>
  );
}

function SimpleBarChart({ data, valueKey, labelKey, color, formatValue }) {
  const max = Math.max(1, ...data.map((d) => Number(d[valueKey]) || 0));
  return (
    <div className="flex flex-col gap-3" style={{ paddingTop: 8 }}>
      {data.map((d, i) => {
        const pct = Math.max(2, (Number(d[valueKey]) || 0) / max * 100);
        return (
          <div key={i}>
            <div className="flex justify-between text-xs mb-1"><span>{d[labelKey]}</span><span style={{ fontFamily: "var(--font-mono)" }}>{formatValue ? formatValue(d[valueKey]) : d[valueKey]}</span></div>
            <div style={{ background: "var(--kraft)", borderRadius: 4, height: 10, width: "100%" }}>
              <div style={{ background: color, width: pct + "%", height: "100%", borderRadius: 4 }} />
            </div>
          </div>
        );
      })}
    </div>
  );
}

function Estadisticas({ config, last6MonthsData, topProductosData, productoEstrella, ventasMesCount, ventasMesSettledCount, ventasMesTotal, inversionMes, gananciaMes }) {
  return (
    <div>
      <h2 style={{ fontFamily: "var(--font-display)" }} className="text-2xl mb-4">Estadísticas</h2>
      <div className="grid grid-cols-2 gap-3 mb-3">
        <StatCard label="Inversión del mes" value={usd(inversionMes)} sub={bs(inversionMes * num(config.rateValue)) + " · costo de lo vendido y cobrado"} icon={Package} tone="ink" />
        <StatCard label="Ganancia del mes" value={usd(gananciaMes)} sub={bs(gananciaMes * num(config.rateValue)) + (inversionMes > 0 ? " · " + Math.round((gananciaMes / inversionMes) * 100) + "% sobre la inversión" : "")} icon={Star} tone="limon" />
      </div>
      <div className="grid grid-cols-2 md:grid-cols-4 gap-3 mb-5">
        <StatCard label="Ventas este mes" value={String(ventasMesCount)} icon={ShoppingCart} tone="ink" />
        <StatCard label="Ingresos del mes" value={usd(ventasMesTotal)} sub={bs(ventasMesTotal * num(config.rateValue)) + " · ya cobradas"} icon={Wallet} tone="limon" />
        <StatCard label="Ticket promedio" value={usd(ventasMesSettledCount ? ventasMesTotal / ventasMesSettledCount : 0)} icon={BarChart3} tone="caramel" />
        <StatCard label="Producto estrella" value={productoEstrella ? productoEstrella.name : "—"} icon={Star} tone="stamp" />
      </div>
      <div className="grid md:grid-cols-2 gap-4">
        <div className="rounded-lg p-4" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
          <h3 className="text-sm font-medium mb-2">Ventas y ganancia — últimos 6 meses</h3>
          <SimpleLineChart data={last6MonthsData} series={[{ key: "ventas", label: "Ventas", color: "var(--ink)" }, { key: "ganancia", label: "Ganancia", color: "var(--stamp)" }]} />
        </div>
        <div className="rounded-lg p-4" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
          <h3 className="text-sm font-medium mb-2">Top 5 productos del mes</h3>
          {topProductosData.length === 0 ? <p className="text-xs" style={{ color: "var(--ink-soft)" }}>Sin ventas registradas este mes.</p> : (
            <SimpleBarChart data={topProductosData} valueKey="revenue" labelKey="name" color="var(--caramel)" formatValue={usd} />
          )}
        </div>
      </div>
    </div>
  );
}

async function resizeImageFile(file, maxDim = 320, quality = 0.65) {
  const dataUrl = await new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result);
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
  return new Promise((resolve) => {
    const img = new Image();
    img.onload = () => {
      let w = img.width, h = img.height;
      if (w > h && w > maxDim) { h = Math.round((h * maxDim) / w); w = maxDim; }
      else if (h > maxDim) { w = Math.round((w * maxDim) / h); h = maxDim; }
      const canvas = document.createElement("canvas");
      canvas.width = w; canvas.height = h;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(img, 0, 0, w, h);
      resolve(canvas.toDataURL("image/jpeg", quality));
    };
    img.onerror = () => resolve(dataUrl);
    img.src = dataUrl;
  });
}

function ProductModal({ data, onSave, onClose, notify }) {
  const [f, setF] = useState({ name: "", category: "", sku: "", costUsd: "", priceUsd: "", stock: "", minStock: "", hidden: false, photo: "", ...data });
  const [uploading, setUploading] = useState(false);
  const set = (k) => (e) => setF((p) => ({ ...p, [k]: e.target.value }));
  const pickPhoto = async (e) => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    setUploading(true);
    try { const dataUrl = await resizeImageFile(file); setF((p) => ({ ...p, photo: dataUrl })); }
    catch (err) { notify("No se pudo cargar la foto."); }
    setUploading(false);
  };
  const submit = () => {
    if (!f.name.trim()) { notify("Ponle un nombre al producto."); return; }
    onSave({ ...f, costUsd: num(f.costUsd), priceUsd: num(f.priceUsd), stock: num(f.stock), minStock: num(f.minStock) });
  };
  return (
    <Modal title={data.id ? "Editar producto" : "Nuevo producto"} onClose={onClose}>
      <div className="flex items-center gap-3 mb-3">
        {f.photo ? <img src={f.photo} alt="" className="w-16 h-16 rounded-md object-cover" style={{ border: "1px solid var(--kraft-dark)" }} /> : <div className="w-16 h-16 rounded-md flex items-center justify-center" style={{ background: "var(--kraft)" }}><Camera size={22} style={{ color: "var(--ink-soft)" }} /></div>}
        <div>
          <label className="px-3 py-2 rounded-md text-sm font-medium inline-flex items-center gap-1.5 cursor-pointer" style={{ border: "1px solid var(--kraft-dark)" }}>
            <Camera size={15} />{uploading ? "Cargando…" : f.photo ? "Cambiar foto" : "Agregar foto"}
            <input type="file" accept="image/*" onChange={pickPhoto} className="hidden" />
          </label>
          {f.photo && <button onClick={() => setF((p) => ({ ...p, photo: "" }))} className="text-xs ml-2" style={{ color: "var(--stamp)" }}>Quitar</button>}
        </div>
      </div>
      <Field label="Nombre del producto"><TextInput value={f.name} onChange={set("name")} placeholder="Ej: Chicle Trident" /></Field>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Categoría"><TextInput value={f.category} onChange={set("category")} placeholder="Dulces" /></Field>
        <Field label="Referencia / SKU"><TextInput value={f.sku} onChange={set("sku")} placeholder="Opcional" /></Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Costo (USD)"><TextInput type="number" min="0" step="0.01" value={f.costUsd} onChange={set("costUsd")} placeholder="0.00" /></Field>
        <Field label="Precio de venta (USD)"><TextInput type="number" min="0" step="0.01" value={f.priceUsd} onChange={set("priceUsd")} placeholder="0.00" /></Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Stock disponible"><TextInput type="number" min="0" value={f.stock} onChange={set("stock")} placeholder="0" /></Field>
        <Field label="Stock mínimo"><TextInput type="number" min="0" value={f.minStock} onChange={set("minStock")} placeholder="0" /></Field>
      </div>
      <div className="flex justify-end gap-2 mt-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" onClick={submit}><Check size={16} />Guardar producto</Btn>
      </div>
    </Modal>
  );
}

function ClientModal({ data, onSave, onClose, notify }) {
  const [f, setF] = useState({ name: "", phone: "", note: "", ...data });
  const set = (k) => (e) => setF((p) => ({ ...p, [k]: e.target.value }));
  const submit = () => { if (!f.name.trim()) { notify("Ponle un nombre al cliente."); return; } onSave(f); };
  return (
    <Modal title={data.id ? "Editar cliente" : "Nuevo cliente"} onClose={onClose}>
      <Field label="Nombre"><TextInput value={f.name} onChange={set("name")} placeholder="Nombre del cliente" /></Field>
      <Field label="Teléfono (WhatsApp)"><TextInput value={f.phone} onChange={set("phone")} placeholder="Ej: 0412-1234567" /></Field>
      <Field label="Nota"><TextInput value={f.note} onChange={set("note")} placeholder="Opcional" /></Field>
      <div className="flex justify-end gap-2 mt-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" onClick={submit}><Check size={16} />Guardar cliente</Btn>
      </div>
    </Modal>
  );
}

function QtyStepper({ value, onChange, min = 1, max }) {
  const dec = () => onChange(Math.max(min, num(value) - 1));
  const inc = () => onChange(max != null ? Math.min(max, num(value) + 1) : num(value) + 1);
  return (
    <div className="flex items-center gap-1">
      <button type="button" onClick={dec} className="w-7 h-7 flex items-center justify-center rounded-md" style={{ border: "1px solid var(--kraft-dark)", background: "var(--cream)" }}><Minus size={13} /></button>
      <TextInput type="number" min={min} max={max} value={value} onChange={(e) => onChange(e.target.value)} style={{ width: 56, textAlign: "center", padding: "6px 4px" }} />
      <button type="button" onClick={inc} className="w-7 h-7 flex items-center justify-center rounded-md" style={{ border: "1px solid var(--kraft-dark)", background: "var(--cream)" }}><Plus size={13} /></button>
    </div>
  );
}

function ClientCombobox({ clients, value, onChange, onCreateNew }) {
  const [open, setOpen] = useState(false);
  const [q, setQ] = useState("");
  const selected = clients.find((c) => c.id === value);
  const filtered = clients.filter((c) => c.name.toLowerCase().includes(q.toLowerCase())).sort((a, b) => a.name.localeCompare(b.name, "es"));
  return (
    <div className="relative">
      <TextInput
        value={open ? q : (selected ? selected.name : "Cliente ocasional")}
        onFocus={() => { setOpen(true); setQ(""); }}
        onBlur={() => setTimeout(() => setOpen(false), 150)}
        onChange={(e) => setQ(e.target.value)}
        placeholder="Buscar cliente…"
      />
      {open && (
        <div className="absolute z-20 w-full mt-1 rounded-md overflow-y-auto" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)", maxHeight: 220 }}>
          <button onMouseDown={(e) => e.preventDefault()} onClick={() => { onChange(""); setOpen(false); }} className="block w-full text-left px-3 py-2 text-sm" style={{ borderBottom: "1px solid var(--kraft-dark)" }}>Cliente ocasional</button>
          {filtered.map((c) => (
            <button key={c.id} onMouseDown={(e) => e.preventDefault()} onClick={() => { onChange(c.id); setOpen(false); }} className="block w-full text-left px-3 py-2 text-sm">{c.name}</button>
          ))}
          <button onMouseDown={(e) => e.preventDefault()} onClick={() => { onCreateNew(); setOpen(false); }} className="block w-full text-left px-3 py-2 text-sm font-medium" style={{ color: "var(--limon)", borderTop: "1px solid var(--kraft-dark)" }}>+ Crear nuevo cliente</button>
        </div>
      )}
    </div>
  );
}

function ProductPicker({ products, quantities, onQtyChange, rate }) {
  const [q, setQ] = useState("");
  const filtered = products.filter((p) => p.name.toLowerCase().includes(q.toLowerCase())).sort((a, b) => a.name.localeCompare(b.name, "es"));
  return (
    <div>
      <div className="flex items-center gap-2 px-3 rounded-md mb-2" style={{ background: "var(--cream)", border: "1px solid var(--kraft-dark)" }}>
        <Search size={14} style={{ color: "var(--ink-soft)" }} />
        <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Buscar producto…" className="py-2 text-sm outline-none bg-transparent w-full" />
      </div>
      <div className="flex flex-col gap-2 pr-1" style={{ maxHeight: 320, overflowY: "auto" }}>
        {filtered.map((p) => {
          const qty = quantities[p.id] || 0;
          const remaining = Math.max(0, num(p.stock) - qty);
          const outOfStock = remaining <= 0 && qty === 0;
          return (
            <div key={p.id} className="rounded-lg p-2 flex items-center gap-3" style={{ background: "var(--cream)", border: "1px solid " + (qty > 0 ? "var(--limon)" : "var(--kraft-dark)"), opacity: outOfStock ? 0.5 : 1 }}>
              {p.photo ? <img src={p.photo} alt="" className="w-14 h-14 rounded-md object-cover flex-shrink-0" /> : <div className="w-14 h-14 rounded-md flex items-center justify-center flex-shrink-0" style={{ background: "var(--kraft)" }}><Package size={20} style={{ color: "var(--ink-soft)" }} /></div>}
              <div className="flex-1 min-w-0">
                <div className="text-sm font-medium truncate">{p.name}</div>
                <div className="text-xs font-medium" style={{ color: outOfStock ? "var(--stamp)" : remaining <= 0 ? "var(--stamp)" : "var(--ink-soft)" }}>{outOfStock ? "No disponible" : remaining + " disponibles"}</div>
                <div className="text-sm" style={{ fontFamily: "var(--font-mono)" }}>{usd(p.priceUsd)} <span style={{ fontSize: 11, color: "var(--ink-soft)" }}>({bs(p.priceUsd * rate)})</span></div>
              </div>
              <QtyStepper value={qty} onChange={(v) => onQtyChange(p, v)} min={0} max={num(p.stock)} />
            </div>
          );
        })}
        {filtered.length === 0 && <p className="text-xs text-center py-6" style={{ color: "var(--ink-soft)" }}>No se encontraron productos.</p>}
      </div>
    </div>
  );
}

function SaleModal(props) {
  const {
    products, clients, saleClient, setSaleClient, saleStatus, setSaleStatus, saleItems, setSaleProductQty, saleTotal, config,
    openTabsForClient, saleTabTarget, setSaleTabTarget, saleDescription, setSaleDescription,
    saleDiscountEnabled, setSaleDiscountEnabled, saleDiscountPercent, setSaleDiscountPercent, discountUsd, finalTotal,
    onQuickAddClient, onConfirm, onClose,
  } = props;
  const quantities = Object.fromEntries(saleItems.map((i) => [i.productId, i.qty]));
  const itemCount = saleItems.reduce((a, i) => a + i.qty, 0);
  return (
    <Modal title="Registrar venta" onClose={onClose} wide>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Cliente">
          <ClientCombobox clients={clients} value={saleClient} onChange={setSaleClient} onCreateNew={onQuickAddClient} />
        </Field>
        <Field label="Estado del pago">
          <Select value={saleStatus} onChange={(e) => setSaleStatus(e.target.value)}>
            <option value="pagado">Pagado ahora</option>
            <option value="credito">A crédito / fiado</option>
          </Select>
        </Field>
      </div>
      {saleStatus === "credito" && openTabsForClient.length > 0 && (
        <Field label="¿Dónde aplicar esta compra?">
          <Select value={saleTabTarget} onChange={(e) => setSaleTabTarget(e.target.value)}>
            {openTabsForClient.map((s) => <option key={s.id} value={s.id}>Agregar a la factura #{s.invoiceNumber} (debe {usd(num(s.totalUsd) - num(s.paidAmountUsd))})</option>)}
            <option value="">Crear una factura nueva</option>
          </Select>
          <span className="text-xs" style={{ color: "var(--ink-soft)" }}>Este cliente ya tiene una cuenta pendiente. Puedes sumarla ahí o abrir una nueva (por ejemplo, para otra quincena).</span>
        </Field>
      )}
      <Field label="Productos">
        <ProductPicker products={products} quantities={quantities} onQtyChange={setSaleProductQty} rate={num(config.rateValue)} />
      </Field>

      <div className="rounded-md p-3 mb-3" style={{ background: "var(--kraft)" }}>
        <label className="flex items-center gap-2 text-sm mb-2">
          <input type="checkbox" checked={saleDiscountEnabled} onChange={(e) => setSaleDiscountEnabled(e.target.checked)} />
          ¿Aplicar descuento?
        </label>
        {saleDiscountEnabled && (
          <div className="flex items-center gap-2 mb-2">
            <TextInput type="number" min="0" max="100" step="1" value={saleDiscountPercent} onChange={(e) => setSaleDiscountPercent(e.target.value)} placeholder="10" style={{ width: 90 }} />
            <span className="text-sm">% de descuento — se resta {usd(discountUsd)} del total</span>
          </div>
        )}
        <div className="flex items-center justify-between">
          <span className="text-sm">{itemCount} producto{itemCount === 1 ? "" : "s"} seleccionados</span>
          <div className="text-right">
            {saleDiscountEnabled && discountUsd > 0 && <div className="text-xs" style={{ color: "var(--ink-soft)", textDecoration: "line-through" }}>{usd(saleTotal)}</div>}
            <div style={{ fontFamily: "var(--font-mono)" }} className="text-lg">{usd(finalTotal)}</div>
            <div style={{ fontFamily: "var(--font-mono)", fontSize: 12, color: "var(--ink-soft)" }}>{bs(finalTotal * num(config.rateValue))}</div>
          </div>
        </div>
      </div>

      <Field label="Descripción (opcional)"><TextInput value={saleDescription} onChange={(e) => setSaleDescription(e.target.value)} placeholder="Ej: pagar el 15" /></Field>
      <div className="flex justify-end gap-2"><Btn variant="ghost" onClick={onClose}>Cancelar</Btn><Btn variant="stamp" onClick={onConfirm}><Check size={16} />Confirmar venta</Btn></div>
    </Modal>
  );
}

function buildInvoiceText(group, config, mode, groupDiscountPercent) {
  const lines = [];
  const sales = group.sales.slice().sort((a, b) => new Date(a.date) - new Date(b.date));
  const rate = num(config.rateValue);
  const fmt = (usdVal) => (mode === "usd" ? usd(usdVal) : mode === "bs" ? bs(usdVal * rate) : usd(usdVal) + " / " + bs(usdVal * rate));
  lines.push(config.businessName);
  lines.push(sales.length > 1 ? "Estado de cuenta" : "Factura #" + sales[0].invoiceNumber);
  lines.push("Generado: " + fmtDateTime(nowIso()));
  lines.push("Cliente: " + group.clientName);
  sales.forEach((sale) => {
    lines.push("");
    const pendiente = num(sale.totalUsd) - num(sale.paidAmountUsd) > 0.005;
    lines.push("— Factura #" + sale.invoiceNumber + " · " + fmtDateTime(sale.date) + " · Estado: " + (pendiente ? "Pendiente" : "Pagada"));
    sortedItems(sale.items).forEach((it) => {
      const sub = it.qty * it.unitPriceUsd;
      if (mode === "usd") lines.push(it.name + "  x" + it.qty + "  " + usd(it.unitPriceUsd) + "  =  " + usd(sub));
      else if (mode === "bs") lines.push(it.name + "  x" + it.qty + "  " + bs(it.unitPriceUsd * rate) + "  =  " + bs(sub * rate) + "  (" + usd(sub) + ")");
      else lines.push(it.name + "  x" + it.qty + "  =  " + usd(sub) + " / " + bs(sub * rate));
    });
    const rawTotal = num(sale.subtotalUsd != null ? sale.subtotalUsd : sale.totalUsd);
    lines.push("Subtotal: " + fmt(rawTotal));
    if (num(sale.discountUsd) > 0.005) lines.push("Descuento (" + sale.discountPercent + "%): -" + fmt(sale.discountUsd));
    lines.push("Total factura: " + fmt(sale.totalUsd));
    lines.push("Total abono: " + fmt(sale.paidAmountUsd));
    lines.push("Total a pagar: " + fmt(num(sale.totalUsd) - num(sale.paidAmountUsd)));
  });
  lines.push("");
  const gPct = num(groupDiscountPercent);
  const gDiscUsd = gPct > 0 ? num(group.totalUsd) * (gPct / 100) : 0;
  const gFinal = Math.max(0, num(group.totalUsd) - gDiscUsd);
  lines.push("TOTAL: " + fmt(group.totalUsd));
  if (gDiscUsd > 0.005) { lines.push("Descuento factura completa (" + gPct + "%): -" + fmt(gDiscUsd)); lines.push("TOTAL CON DESCUENTO: " + fmt(gFinal)); }
  lines.push("Total abono: " + fmt(group.paidUsd));
  lines.push("Total a pagar: " + fmt(Math.max(0, gFinal - num(group.paidUsd))));
  return lines.join("\n");
}

function buildInvoiceImage(group, config, mode, groupDiscountPercent) {
  const sales = group.sales.slice().sort((a, b) => new Date(a.date) - new Date(b.date));
  const rate = num(config.rateValue);
  const rows = [];
  sales.forEach((sale) => {
    const pendiente = num(sale.totalUsd) - num(sale.paidAmountUsd) > 0.005;
    rows.push({ header: true, text: "Factura #" + sale.invoiceNumber + " · " + fmtDateTime(sale.date), estado: pendiente ? "Pendiente" : "Pagada", estadoColor: pendiente ? "#C6412B" : "#2E7D45" });
    rows.push({ colHeads: true });
    sortedItems(sale.items).forEach((it) => {
      const priceLine = mode === "bs" ? bs(it.unitPriceUsd * rate) : usd(it.unitPriceUsd);
      const subLine = mode === "bs" ? bs(it.qty * it.unitPriceUsd * rate) : usd(it.qty * it.unitPriceUsd);
      rows.push({
        name: it.name, qty: it.qty, priceLine, subLine, both: mode === "both",
        bothPrice: bs(it.unitPriceUsd * rate), bothSub: bs(it.qty * it.unitPriceUsd * rate),
      });
    });
    if (num(sale.discountUsd) > 0.005) {
      const discLine = mode === "bs" ? bs(sale.discountUsd * rate) : usd(sale.discountUsd);
      rows.push({ discount: true, text: "Descuento (" + sale.discountPercent + "%): -" + discLine });
    }
    const rawTotal = num(sale.subtotalUsd != null ? sale.subtotalUsd : sale.totalUsd);
    const fmtLine = (v) => (mode === "bs" ? bs(v * rate) : usd(v));
    const porPagarSale = num(sale.totalUsd) - num(sale.paidAmountUsd);
    rows.push({ subtotal: true, text: "Subtotal: " + fmtLine(rawTotal) });
    rows.push({ saletotal: true, text: "Total factura: " + fmtLine(sale.totalUsd) });
    rows.push({ subtotal: true, text: "Total abono: " + fmtLine(sale.paidAmountUsd) });
    rows.push({ saletotal: true, text: "Total a pagar: " + fmtLine(porPagarSale), color: pendiente ? "#C6412B" : "#2E7D45" });
  });

  const width = 760, pad = 34, rowH = 70, sectionH = 40, colH = 36, discH = 30, subH = 30, totH = 34, headerH = 140, footerH = 230;
  const height = headerH + rows.reduce((a, r) => a + (r.header ? sectionH : r.colHeads ? colH : r.discount ? discH : r.subtotal ? subH : r.saletotal ? totH : rowH), 0) + footerH;
  const scale = 2; // dibuja al doble de resolución para que se vea nítida al compartir/hacer zoom
  const canvas = document.createElement("canvas");
  canvas.width = width * scale; canvas.height = Math.max(height, 300) * scale;
  const ctx = canvas.getContext("2d");
  ctx.scale(scale, scale);
  ctx.fillStyle = "#FFFFFF"; ctx.fillRect(0, 0, width, canvas.height / scale);
  ctx.textBaseline = "top";
  const SANS = "Helvetica, Arial, sans-serif", MONO = "Menlo, Consolas, 'Courier New', monospace";
  const fit = (text, maxW) => { let t = String(text); while (t.length > 1 && ctx.measureText(t).width > maxW) t = t.slice(0, -1); return t.length < String(text).length ? t.trim() + "…" : t; };

  ctx.textAlign = "center";
  ctx.font = "800 32px " + SANS; ctx.fillStyle = "#000000";
  ctx.fillText(config.businessName, width / 2, pad);
  ctx.font = "600 16px " + SANS; ctx.fillStyle = "#333333";
  ctx.fillText((sales.length > 1 ? "Estado de cuenta" : "Factura #" + sales[0].invoiceNumber) + " · generado " + fmtDateTime(nowIso()), width / 2, pad + 44);
  ctx.textAlign = "left";
  ctx.font = "800 21px " + SANS; ctx.fillStyle = "#000000";
  ctx.fillText("Cliente: " + group.clientName, pad, pad + 80);

  const colProducto = pad, colCant = width * 0.47, colPrecio = width * 0.6, colSubtotal = width - pad;

  let y = headerH;
  rows.forEach((r) => {
    if (r.header) {
      ctx.fillStyle = "#BBBBBB"; ctx.fillRect(pad, y, width - 2 * pad, 2);
      ctx.font = "800 17px " + SANS; ctx.fillStyle = "#222222"; ctx.textAlign = "left";
      ctx.fillText(r.text, pad, y + 12);
      ctx.textAlign = "right"; ctx.font = "800 17px " + SANS; ctx.fillStyle = r.estadoColor;
      ctx.fillText("Estado: " + r.estado, width - pad, y + 12);
      y += sectionH; return;
    }
    if (r.colHeads) {
      ctx.font = "800 15px " + SANS; ctx.fillStyle = "#333333";
      ctx.textAlign = "left"; ctx.fillText("Producto", colProducto, y);
      ctx.textAlign = "center"; ctx.fillText("Cant.", colCant, y);
      ctx.textAlign = "left"; ctx.fillText("Precio", colPrecio, y);
      ctx.textAlign = "right"; ctx.fillText("Subtotal", colSubtotal, y);
      y += colH;
      ctx.fillStyle = "#DDDDDD"; ctx.fillRect(pad, y - 6, width - 2 * pad, 1);
      return;
    }
    if (r.discount) {
      ctx.textAlign = "right"; ctx.font = "italic 700 16px " + SANS; ctx.fillStyle = "#9A5F10";
      ctx.fillText(r.text, colSubtotal, y + 4);
      y += discH; return;
    }
    if (r.subtotal) {
      ctx.textAlign = "right"; ctx.font = "700 17px " + SANS; ctx.fillStyle = "#333333";
      ctx.fillText(r.text, colSubtotal, y + 4);
      y += subH; return;
    }
    if (r.saletotal) {
      ctx.textAlign = "right"; ctx.font = "800 19px " + SANS; ctx.fillStyle = r.color || "#000000";
      ctx.fillText(r.text, colSubtotal, y + 4);
      y += totH; return;
    }
    ctx.font = "800 20px " + SANS; ctx.fillStyle = "#000000";
    ctx.textAlign = "left"; ctx.fillText(fit(r.name, colCant - 36 - colProducto), colProducto, y + 4);
    ctx.textAlign = "center"; ctx.font = "800 20px " + MONO; ctx.fillText(String(r.qty), colCant, y + 4);
    ctx.textAlign = "left"; ctx.font = "800 20px " + MONO; ctx.fillStyle = "#000000";
    ctx.fillText(r.priceLine, colPrecio, y + 4);
    ctx.textAlign = "right";
    ctx.fillText(r.subLine, colSubtotal, y + 4);
    if (r.both) {
      ctx.font = "700 16px " + MONO; ctx.fillStyle = "#333333";
      ctx.textAlign = "left"; ctx.fillText(r.bothPrice, colPrecio, y + 32);
      ctx.textAlign = "right"; ctx.fillText(r.bothSub, colSubtotal, y + 32);
    }
    y += rowH;
  });

  ctx.fillStyle = "#000000"; ctx.fillRect(pad, y + 6, width - 2 * pad, 3);
  y += 28;
  ctx.textAlign = "left";
  ctx.font = "900 26px " + SANS; ctx.fillStyle = "#000000";
  ctx.fillText("TOTAL", pad, y);
  ctx.textAlign = "right";
  ctx.font = "900 26px " + MONO;
  const totalLine = mode === "bs" ? bs(group.totalUsd * rate) : usd(group.totalUsd);
  ctx.fillText(totalLine, width - pad, y);
  if (mode === "both") { ctx.font = "800 18px " + MONO; ctx.fillStyle = "#333333"; ctx.fillText(bs(group.totalUsd * rate), width - pad, y + 34); }
  y += mode === "both" ? 66 : 42;
  const gPct = num(groupDiscountPercent);
  const gDiscUsd = gPct > 0 ? num(group.totalUsd) * (gPct / 100) : 0;
  const gFinal = Math.max(0, num(group.totalUsd) - gDiscUsd);
  if (gDiscUsd > 0.005) {
    ctx.textAlign = "right"; ctx.font = "italic 700 17px " + SANS; ctx.fillStyle = "#9A5F10";
    ctx.fillText("Descuento factura completa (" + gPct + "%): -" + (mode === "bs" ? bs(gDiscUsd * rate) : usd(gDiscUsd)), width - pad, y);
    y += 30;
    ctx.font = "900 21px " + SANS; ctx.fillStyle = "#000000";
    ctx.fillText("TOTAL CON DESCUENTO: " + (mode === "bs" ? bs(gFinal * rate) : usd(gFinal)), width - pad, y);
    y += 36;
  }
  ctx.textAlign = "left";
  ctx.font = "800 19px " + SANS; ctx.fillStyle = "#2E7D45";
  ctx.fillText("Total abono: " + (mode === "bs" ? bs(group.paidUsd * rate) : usd(group.paidUsd)), pad, y);
  y += 32;
  const porPagar = Math.max(0, gFinal - num(group.paidUsd));
  ctx.font = "900 22px " + SANS; ctx.fillStyle = porPagar > 0.005 ? "#C6412B" : "#2E7D45";
  ctx.fillText("Total a pagar: " + (mode === "bs" ? bs(porPagar * rate) : usd(porPagar)), pad, y);

  return canvas;
}

function InvoiceModal({ group, config, products, onClose, notify }) {
  const [mode, setMode] = useState("both"); // usd | bs | both
  const [groupDiscountEnabled, setGroupDiscountEnabled] = useState(false);
  const [groupDiscountPercent, setGroupDiscountPercent] = useState("");
  const groupDiscountUsd = groupDiscountEnabled ? num(group.totalUsd) * (num(groupDiscountPercent) / 100) : 0;
  const groupFinalTotal = Math.max(0, num(group.totalUsd) - groupDiscountUsd);
  const sales = group.sales.slice().sort((a, b) => new Date(a.date) - new Date(b.date));
  const text = buildInvoiceText(group, config, mode, groupDiscountEnabled ? groupDiscountPercent : 0);
  const rate = num(config.rateValue);
  const copy = async () => { try { await navigator.clipboard.writeText(text); notify("Factura copiada."); } catch (e) { notify("No se pudo copiar."); } };
  const sendWa = () => {
    const phone = waPhone(group.clientPhone);
    if (!phone) { notify("Este cliente no tiene teléfono registrado."); return; }
    window.open("https://wa.me/" + phone + "?text=" + encodeURIComponent(text), "_blank");
  };
  const [generating, setGenerating] = useState(false);
  const [invoiceImg, setInvoiceImg] = useState(null); // dataURL para vista previa si no hay menú de compartir
  const shareImage = async () => {
    setGenerating(true);
    try {
      const canvas = buildInvoiceImage(group, config, mode, groupDiscountEnabled ? groupDiscountPercent : 0);
      await new Promise((resolve) => {
        canvas.toBlob(async (blob) => {
          const file = new File([blob], "factura.png", { type: "image/png" });
          if (navigator.share && navigator.canShare && navigator.canShare({ files: [file] })) {
            try {
              await navigator.share({ files: [file], title: config.businessName, text: reminderMessage(config) });
            } catch (e) { /* el usuario cerró el menú de compartir, no hacemos nada más */ }
          } else {
            setInvoiceImg(canvas.toDataURL("image/png"));
          }
          resolve();
        }, "image/png", 1);
      });
    } catch (e) {
      notify("No se pudo generar la imagen de la factura.");
    }
    setGenerating(false);
  };
  return (
    <Modal title={sales.length > 1 ? "Estado de cuenta — " + group.clientName : "Factura #" + sales[0].invoiceNumber} onClose={onClose} wide>
      <div
        className="rounded-lg p-4 mb-3 invoice-print"
        style={{
          background: "#FFFFFF", border: "1px solid #DDDDDD", color: "#111111",
          "--ink": "#111111", "--ink-soft": "#555555", "--kraft-dark": "#DDDDDD", "--cream": "#FFFFFF",
        }}
      >
        <div className="text-center mb-3">
          <div style={{ fontFamily: "var(--font-display)", fontWeight: 600, color: "#000000" }} className="text-lg">{config.businessName}</div>
          <div className="text-xs" style={{ color: "var(--ink-soft)" }}>{sales.length > 1 ? sales.length + " compras registradas" : "Factura #" + sales[0].invoiceNumber} · generado {fmtDateTime(nowIso())}</div>
        </div>
        <div className="text-sm mb-3"><b>Cliente:</b> {group.clientName}</div>

        {sales.map((sale) => {
          const rawTotal = num(sale.subtotalUsd != null ? sale.subtotalUsd : sale.totalUsd);
          const fmtLine = (v) => (mode === "bs" ? bs(v * rate) : usd(v));
          const pendiente = num(sale.totalUsd) - num(sale.paidAmountUsd) > 0.005;
          return (
            <div key={sale.id} className="mb-3 pb-3" style={{ borderBottom: "1px dashed var(--kraft-dark)" }}>
              <div className="flex items-center justify-between text-xs mb-1" style={{ color: "var(--ink-soft)" }}>
                <span>Factura #{sale.invoiceNumber} · {fmtDateTime(sale.date)}</span>
                <span style={{ color: pendiente ? "var(--stamp)" : "var(--limon)", fontWeight: 600 }}>Estado: {pendiente ? "Pendiente" : "Pagada"}</span>
              </div>
              <table className="ledger w-full">
                <thead><tr><th>Producto</th><th>Cant.</th><th>Precio</th><th>Subtotal</th></tr></thead>
                <tbody>
                  {sortedItems(sale.items).map((it, idx) => (
                    <tr key={idx}>
                      <td>{it.name}</td><td>{it.qty}</td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{mode === "bs" ? bs(it.unitPriceUsd * rate) : usd(it.unitPriceUsd)}{mode === "both" && <div style={{ fontSize: 11, color: "var(--ink-soft)", whiteSpace: "nowrap" }}>{bs(it.unitPriceUsd * rate)}</div>}</td>
                      <td style={{ fontFamily: "var(--font-mono)" }}>{mode === "bs" ? bs(it.qty * it.unitPriceUsd * rate) : usd(it.qty * it.unitPriceUsd)}{mode === "both" && <div style={{ fontSize: 11, color: "var(--ink-soft)", whiteSpace: "nowrap" }}>{bs(it.qty * it.unitPriceUsd * rate)}</div>}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
              <div className="text-xs text-right mt-1">
                <div style={{ color: "var(--ink-soft)" }}>Subtotal: {fmtLine(rawTotal)}</div>
                {num(sale.discountUsd) > 0.005 && <div style={{ color: "var(--caramel)" }}>Descuento ({sale.discountPercent}%): -{fmtLine(sale.discountUsd)}</div>}
                <div className="font-semibold" style={{ color: "var(--ink)" }}>Total factura: {fmtLine(sale.totalUsd)}</div>
                <div style={{ color: "var(--limon)" }}>Total abono: {fmtLine(sale.paidAmountUsd)}</div>
                <div className="font-semibold" style={{ color: pendiente ? "var(--stamp)" : "var(--limon)" }}>Total a pagar: {fmtLine(num(sale.totalUsd) - num(sale.paidAmountUsd))}</div>
              </div>
            </div>
          );
        })}

        <div className="flex justify-between items-center pt-2" style={{ borderTop: "1px solid var(--kraft-dark)" }}>
          <span className="text-sm font-medium">Total</span>
          <div className="text-right" style={{ fontFamily: "var(--font-mono)" }}>
            {groupDiscountEnabled && groupDiscountUsd > 0 && <div className="text-xs" style={{ color: "var(--ink-soft)", textDecoration: "line-through" }}>{usd(group.totalUsd)}</div>}
            {mode !== "bs" && <div className="text-lg">{usd(groupFinalTotal)}</div>}
            {mode !== "usd" && <div style={{ fontSize: mode === "bs" ? 18 : 12, color: mode === "bs" ? "var(--ink)" : "var(--ink-soft)" }}>{bs(groupFinalTotal * rate)}</div>}
          </div>
        </div>
        {groupDiscountEnabled && groupDiscountUsd > 0 && (
          <div className="text-xs text-right" style={{ color: "var(--caramel)" }}>Descuento factura completa ({num(groupDiscountPercent)}%): -{mode === "bs" ? bs(groupDiscountUsd * rate) : usd(groupDiscountUsd)}</div>
        )}
        <div className="text-xs mt-2 text-right" style={{ color: "var(--limon)" }}>Total abono: {mode === "bs" ? bs(group.paidUsd * rate) : usd(group.paidUsd)}</div>
        <div className="text-xs mt-1 text-right font-semibold" style={{ color: group.debt > 0.005 ? "var(--stamp)" : "var(--limon)" }}>
          Total a pagar: {mode === "bs" ? bs(Math.max(0, groupFinalTotal - group.paidUsd) * rate) : usd(Math.max(0, groupFinalTotal - group.paidUsd))}
        </div>
      </div>

      <div className="rounded-md p-3 mb-3" style={{ background: "var(--kraft)", color: "var(--ink)" }}>
        <label className="flex items-center gap-2 text-sm mb-2">
          <input type="checkbox" checked={groupDiscountEnabled} onChange={(e) => setGroupDiscountEnabled(e.target.checked)} />
          ¿Aplicar descuento a la factura completa?
        </label>
        {groupDiscountEnabled && (
          <div className="flex items-center gap-2">
            <TextInput type="number" min="0" max="100" step="1" value={groupDiscountPercent} onChange={(e) => setGroupDiscountPercent(e.target.value)} placeholder="10" style={{ width: 90 }} />
            <span className="text-sm">% de descuento sobre el total general</span>
          </div>
        )}
      </div>

      <Field label="Moneda de la factura">
        <Select value={mode} onChange={(e) => setMode(e.target.value)}>
          <option value="usd">Solo dólares</option>
          <option value="bs">Solo bolívares (con referencia en USD)</option>
          <option value="both">Bolívares y dólares por separado</option>
        </Select>
      </Field>
      <div className="flex flex-wrap justify-end gap-3 mt-2">
        <Btn variant="ghost" onClick={copy} className="text-base py-2.5 px-4"><Copy size={20} />Copiar factura</Btn>
        <Btn variant="ghost" onClick={sendWa} className="text-base py-2.5 px-4"><MessageCircle size={20} />Enviar texto por WhatsApp</Btn>
        <Btn variant="limon" disabled={generating} onClick={shareImage} className="text-base py-2.5 px-4"><Camera size={20} />{generating ? "Generando…" : "Compartir imagen"}</Btn>
      </div>
      {invoiceImg && (
        <div className="mt-3 text-center">
          <img src={invoiceImg} alt="Factura" className="w-full rounded-lg" style={{ border: "1px solid var(--kraft-dark)", maxWidth: 340, margin: "0 auto" }} />
          <p className="text-xs mt-2 font-medium" style={{ color: "var(--caramel)" }}>Mantén presionada la imagen y elige "Compartir" o "Enviar a WhatsApp" — no hace falta descargarla.</p>
        </div>
      )}
    </Modal>
  );
}

function ReturnModal({ sale, onConfirm, onClose }) {
  const [qty, setQty] = useState(() => Object.fromEntries(sale.items.map((it) => [it.productId, 0])));
  const setQtyFor = (pid, max, val) => {
    let v = Math.round(num(val));
    if (v < 0) v = 0; if (v > max) v = max;
    setQty((prev) => ({ ...prev, [pid]: v }));
  };
  const totalRefund = sale.items.reduce((a, it) => a + num(qty[it.productId] || 0) * num(it.unitPriceUsd), 0);
  const anySelected = Object.values(qty).some((q) => num(q) > 0);
  return (
    <Modal title={"Registrar devolución — factura #" + sale.invoiceNumber} onClose={onClose} wide>
      <p className="text-xs mb-3" style={{ color: "var(--ink-soft)" }}>Indica cuántas unidades de cada producto devuelve el cliente. Esas unidades regresarán al inventario y se descontarán del monto de la venta.</p>
      <table className="ledger w-full mb-3">
        <thead><tr><th>Producto</th><th>Vendido</th><th>A devolver</th><th>Monto</th></tr></thead>
        <tbody>
          {sale.items.map((it) => (
            <tr key={it.productId}>
              <td>{it.name}</td>
              <td style={{ fontFamily: "var(--font-mono)" }}>{it.qty}</td>
              <td><TextInput type="number" min="0" max={it.qty} value={qty[it.productId]} onChange={(e) => setQtyFor(it.productId, it.qty, e.target.value)} style={{ width: 80 }} /></td>
              <td style={{ fontFamily: "var(--font-mono)" }}>{usd(num(qty[it.productId] || 0) * num(it.unitPriceUsd))}</td>
            </tr>
          ))}
        </tbody>
      </table>
      <div className="flex items-center justify-between p-3 rounded-md mb-3" style={{ background: "var(--kraft)" }}>
        <span className="text-sm">Monto a descontar</span>
        <span style={{ fontFamily: "var(--font-mono)" }} className="text-lg">{usd(totalRefund)}</span>
      </div>
      <div className="flex justify-end gap-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" disabled={!anySelected} onClick={() => onConfirm(sale.id, qty)}><RotateCcw size={16} />Confirmar devolución</Btn>
      </div>
    </Modal>
  );
}

function AddToTabModal({ group, products, config, onConfirm, onClose, notify }) {
  const openSales = group.sales.filter((s) => s.status === "credito" && num(s.totalUsd) - num(s.paidAmountUsd) > 0.005).sort((a, b) => new Date(b.date) - new Date(a.date));
  const [targetId, setTargetId] = useState(openSales[0] ? openSales[0].id : "");
  const [items, setItems] = useState([]);
  const quantities = Object.fromEntries(items.map((i) => [i.productId, i.qty]));
  const setQty = (product, newQty) => {
    let q = Math.round(num(newQty));
    if (q < 0) q = 0;
    if (q > num(product.stock)) q = num(product.stock);
    setItems((prev) => {
      const idx = prev.findIndex((i) => i.productId === product.id);
      if (q === 0) return prev.filter((i) => i.productId !== product.id);
      const entry = { productId: product.id, name: product.name, qty: q, unitPriceUsd: num(product.priceUsd), unitCostUsd: num(product.costUsd) };
      if (idx >= 0) return prev.map((i, j) => (j === idx ? entry : i));
      return [...prev, entry];
    });
  };
  const total = items.reduce((a, i) => a + i.qty * i.unitPriceUsd, 0);
  return (
    <Modal title={"Agregar producto — " + group.clientName} onClose={onClose} wide>
      {openSales.length > 1 && (
        <Field label="Agregar a la factura">
          <Select value={targetId} onChange={(e) => setTargetId(e.target.value)}>
            {openSales.map((s) => <option key={s.id} value={s.id}>Factura #{s.invoiceNumber} (debe {usd(num(s.totalUsd) - num(s.paidAmountUsd))})</option>)}
          </Select>
        </Field>
      )}
      <Field label="Productos">
        <ProductPicker products={products} quantities={quantities} onQtyChange={setQty} rate={num(config.rateValue)} />
      </Field>
      <div className="flex items-center justify-between p-3 rounded-md mb-3" style={{ background: "var(--kraft)" }}>
        <span className="text-sm">Se agregará a la deuda</span>
        <span className="text-right"><div style={{ fontFamily: "var(--font-mono)" }} className="text-lg">{usd(total)}</div><div style={{ fontFamily: "var(--font-mono)", fontSize: 12, color: "var(--ink-soft)" }}>{bs(total * num(config.rateValue))}</div></span>
      </div>
      <div className="flex justify-end gap-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" disabled={items.length === 0 || !targetId} onClick={() => onConfirm(targetId, items)}><Check size={16} />Guardar</Btn>
      </div>
    </Modal>
  );
}

function EditDiscountModal({ sale, onSave, onClose }) {
  const [enabled, setEnabled] = useState(num(sale.discountPercent) > 0);
  const [percent, setPercent] = useState(sale.discountPercent || "");
  return (
    <Modal title={"Descuento — Factura #" + sale.invoiceNumber} onClose={onClose}>
      <label className="flex items-center gap-2 text-sm mb-3">
        <input type="checkbox" checked={enabled} onChange={(e) => setEnabled(e.target.checked)} />
        ¿Aplicar descuento a esta factura?
      </label>
      {enabled && (
        <Field label="Porcentaje de descuento">
          <TextInput type="number" min="0" max="100" step="1" value={percent} onChange={(e) => setPercent(e.target.value)} placeholder="10" style={{ width: 100 }} />
        </Field>
      )}
      <div className="flex justify-end gap-2 mt-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" onClick={() => onSave(sale.id, enabled, percent)}><Check size={16} />Guardar</Btn>
      </div>
    </Modal>
  );
}

function EditNoteModal({ sale, onSave, onClose }) {
  const [text, setText] = useState(sale.notes && sale.notes.length > 0 ? sale.notes[sale.notes.length - 1].text : "");
  return (
    <Modal title={"Descripción — Factura #" + sale.invoiceNumber} onClose={onClose}>
      <Field label="Descripción"><TextInput value={text} onChange={(e) => setText(e.target.value)} placeholder="Ej: pagar el 15" /></Field>
      <div className="flex justify-end gap-2 mt-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" onClick={() => onSave(sale.id, text)}><Check size={16} />Guardar</Btn>
      </div>
    </Modal>
  );
}

function SettingsModal({ config, setConfig, onClose, onExport, onImport }) {
  const [name, setName] = useState(config.businessName);
  const save = () => {
    setConfig((prev) => ({ ...prev, businessName: name.trim() || prev.businessName }));
    onClose();
  };
  return (
    <Modal title="Ajustes del negocio" onClose={onClose}>
      <Field label="Nombre del negocio"><TextInput value={name} onChange={(e) => setName(e.target.value)} /></Field>
      <div className="rounded-md p-3 mb-3" style={{ background: "var(--kraft)" }}>
        <div className="text-sm font-medium mb-1">Respaldo de tus datos</div>
        <p className="text-xs mb-2" style={{ color: "var(--ink-soft)" }}>Descarga una copia de todo (productos, clientes, ventas y deudas) y guárdala en un lugar seguro, por ejemplo en tu correo o en la nube.</p>
        <Field label="Recordatorio de respaldo">
          <Select value={config.backupFreq || "weekly"} onChange={(e) => setConfig((p) => ({ ...p, backupFreq: e.target.value }))}>
            <option value="daily">Todos los días</option>
            <option value="weekly">Todas las semanas</option>
            <option value="off">No recordarme</option>
          </Select>
        </Field>
        <p className="text-xs mb-2" style={{ color: "var(--ink-soft)" }}>Último respaldo: {config.lastBackupAt ? fmtDateTime(config.lastBackupAt) : "nunca"}. Cuando toque, la app te mostrará un aviso arriba para descargarlo con un toque.</p>
        <div className="flex gap-2 flex-wrap">
          <Btn variant="ghost" onClick={onExport}>Descargar respaldo</Btn>
          <label className="px-3 py-2 rounded-md text-sm font-medium inline-flex items-center cursor-pointer" style={{ border: "1px solid var(--kraft-dark)" }}>Restaurar desde archivo<input type="file" accept="application/json,.json" className="hidden" onChange={(e) => { const f = e.target.files && e.target.files[0]; if (f) onImport(f); e.target.value = ""; }} /></label>
        </div>
      </div>
      <p className="text-xs mb-2" style={{ color: "var(--ink-soft)" }}>Para cambiar tu correo o clave de acceso, usa la opción "has olvidado tu contraseña" en la pantalla de inicio de sesión, o contáctame para agregar esa opción aquí.</p>
      <div className="flex justify-end gap-2 mt-2">
        <Btn variant="ghost" onClick={onClose}>Cancelar</Btn>
        <Btn variant="stamp" onClick={save}><Check size={16} />Guardar</Btn>
      </div>
    </Modal>
  );
}


ReactDOM.createRoot(document.getElementById("root")).render(<Root />);
</script>
</body>
</html>
