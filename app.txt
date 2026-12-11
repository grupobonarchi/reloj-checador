/* Reloj Checador Bonarchi — versión con GPS (Supabase + GitHub Pages) */
(() => {
"use strict";
const CFG = window.CHECADOR_CONFIG || {};
const sb = (window.supabase && CFG.url && CFG.anonKey) ? window.supabase.createClient(CFG.url, CFG.anonKey) : null;

const EMPRESAS = ["Diseño arquitectónico","Estructuras metálicas","Construcción civil","Plenitud Desarrolladora"];
const TIPOS = {oficina:"Oficina", inmobiliaria:"Inmobiliaria", taller:"Taller", obra:"Obra"};
const ZONA_MZT = "America/Mazatlan";
const ZONAS = {"America/Mazatlan":"Hora de Mazatlán (Pacífico)", "America/Mexico_City":"Hora del centro (Durango, CDMX, Guadalajara)"};
const DIAS = ["domingo","lunes","martes","miércoles","jueves","viernes","sábado"];
const DIAS_CORTOS = ["Dom","Lun","Mar","Mié","Jue","Vie","Sáb"];
const tipoLbl = t => TIPOS[t] || "Obra";
const PLANTILLAS = {
  oficina:{entrada:"08:30",comidaSalida:"13:30",comidaRegreso:"15:00",salida:"18:30",sabEntrada:"08:30",sabSalida:"14:00",tolerancia:10},
  inmobiliaria:{entrada:"08:30",comidaSalida:"13:30",comidaRegreso:"15:00",salida:"18:30",sabEntrada:"08:30",sabSalida:"14:00",tolerancia:10},
  obra:{entrada:"08:00",comidaSalida:"13:00",comidaRegreso:"14:00",salida:"17:30",sabEntrada:"08:00",sabSalida:"13:30",tolerancia:10},
  taller:{entrada:"08:00",comidaSalida:"13:00",comidaRegreso:"14:00",salida:"17:30",sabEntrada:"08:00",sabSalida:"13:30",tolerancia:10}
};
const PRESETS = {
  noche:{ nombre:"Velador entre semana", turnos:[1,2,3,4,5].map(dia => ({dia, entrada:"17:30", salida:"07:30", despues:1})) },
  finde:{ nombre:"Velador de fin de semana", turnos:[{dia:6, entrada:"14:00", salida:"07:30", despues:2}] }
};
const topeSemanal = y => y <= 2026 ? 48 : y === 2027 ? 46 : y === 2028 ? 44 : y === 2029 ? 42 : 40;
const LS_CRED = "rc_cred_v1";

const S = {
  modo:null, cred:null, yo:null, companeros:[], admin:false,
  lugares:[], empleados:[], dias:{}, reportes:{}, pendienteReporte:false, gps:null, gpsErr:"", gpsWatch:null,
  tab:"checar", otroNum:"", lugarSel:"", tipoForzado:"", saving:false, pendiente:null,
  hoyFiltro:"", rep:{rango:"semana", desde:"", hasta:"", lugar:"", pago:"", filas:null, cargando:false},
  catTab:"empleados", hoyKey:"", cargado:false
};

/* ---------- helpers ---------- */
function h(tag, attrs, ...kids){
  const el = document.createElement(tag);
  if (attrs) for (const k in attrs){
    const v = attrs[k];
    if (v == null || v === false) continue;
    if (k === "class") el.className = v;
    else if (k === "style") el.setAttribute("style", v);
    else if (k.startsWith("on")) el.addEventListener(k.slice(2), v);
    else if (k === "value") el.value = v;
    else if (v === true) el.setAttribute(k, "");
    else el.setAttribute(k, v);
  }
  for (const c of kids.flat(9)){ if (c == null || c === false) continue; el.append(c instanceof Node ? c : document.createTextNode(String(c))); }
  return el;
}
function svg(markup){ const t = document.createElement("template"); t.innerHTML = markup.trim(); return t.content.firstChild; }
const ICON = {
  in:'<svg viewBox="0 0 24 24"><path d="M15 3h4a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-4M10 17l5-5-5-5M15 12H3"/></svg>',
  out:'<svg viewBox="0 0 24 24"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4M16 17l5-5-5-5M21 12H9"/></svg>',
  cam:'<svg viewBox="0 0 24 24"><path d="M3 8a2 2 0 0 1 2-2h2l2-2h6l2 2h2a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><circle cx="12" cy="13" r="3.5"/></svg>',
  pin:'<svg viewBox="0 0 24 24"><path d="M12 21s-7-6.2-7-11.5A7 7 0 0 1 19 9.5C19 14.8 12 21 12 21z"/><circle cx="12" cy="9.5" r="2.5"/></svg>'
};
const pad = n => String(n).padStart(2,"0");
const keyOf = d => `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
const parseKey = k => { const [y,m,d] = k.split("-").map(Number); return new Date(y, m-1, d); };
// zona: zona horaria del lugar (Durango va en hora del centro). Sin zona, la del celular.
const fmtHora = (ts, zona) => new Date(ts).toLocaleTimeString("es-MX", zona ? {hour:"numeric",minute:"2-digit",timeZone:zona} : {hour:"numeric",minute:"2-digit"});
const fmtHM = s => { if (!s) return "—"; const [a,b] = s.split(":").map(Number); const d = new Date(2000,0,1,a,b); return d.toLocaleTimeString("es-MX",{hour:"numeric",minute:"2-digit"}); };
const fmtFechaLarga = d => { const s = d.toLocaleDateString("es-MX",{weekday:"long",day:"numeric",month:"long"}); return s.charAt(0).toUpperCase()+s.slice(1); };
const fmtFechaCorta = k => parseKey(k).toLocaleDateString("es-MX",{weekday:"short",day:"numeric",month:"short"});
const fmtHrs = min => { min = Math.round(min||0); return `${Math.floor(min/60)}:${pad(min%60)}`; };
const fmtDist = m => m == null ? "" : m < 1000 ? `${m} m` : `${(m/1000).toFixed(1)} km`;
const hm = s => { if (!s) return null; const [a,b] = String(s).split(":").map(Number); return a*60+(b||0); };
const minsOfDay = (ts, zona) => {
  if (!zona){ const d = new Date(ts); return d.getHours()*60+d.getMinutes(); }
  const p = new Intl.DateTimeFormat("en-US",{hour:"2-digit",minute:"2-digit",hourCycle:"h23",timeZone:zona}).formatToParts(new Date(ts));
  const g = t => Number((p.find(x => x.type === t) || {}).value || 0);
  return (g("hour") % 24)*60 + g("minute");
};
const lugar = id => S.lugares.find(l => l.id === id);
// Obra e Inmobiliaria no tienen lugar fijo: la gente checa donde esté y se guarda el punto de cada checada
const sinLugarFijo = l => !!l && (l.lat == null || l.lng == null);
const mapaUrl = (lat, lng) => `https://www.google.com/maps?q=${lat},${lng}`;
const emp = id => S.empleados.find(e => e.id === id);
const activos = () => S.empleados.filter(e => e.activo !== false).sort((a,b)=>a.nombre.localeCompare(b.nombre,"es"));
const ordenTipo = {oficina:0,inmobiliaria:1,taller:2,obra:3};
const lugaresActivos = () => S.lugares.filter(l => l.activo !== false).sort((a,b)=> (ordenTipo[a.tipo]??3)-(ordenTipo[b.tipo]??3) || a.nombre.localeCompare(b.nombre,"es"));
const iniciales = n => n.split(/\s+/).filter(Boolean).slice(0,2).map(w=>w[0]).join("").toUpperCase();
const t5 = s => s ? String(s).slice(0,5) : "";
const val = id => document.getElementById(id).value;
const lsGet = k => { try { return JSON.parse(localStorage.getItem(k) || "null"); } catch(_){ return null; } };
const lsSet = (k,v) => { try { v == null ? localStorage.removeItem(k) : localStorage.setItem(k, JSON.stringify(v)); } catch(_){} };

function toast(msg){ const r = document.getElementById("toastRoot"); r.replaceChildren(h("div",{class:"toast",role:"status"},msg)); clearTimeout(toast._t); toast._t = setTimeout(()=>r.replaceChildren(),3800); }
function setDot(st){ document.getElementById("dot").className = "dot "+st; document.getElementById("connTxt").textContent = st==="ok"?"En línea":st==="warn"?"Conectando":"Sin conexión"; }
function distM(a, b, c, d){ const R = 6371000, r = x => x*Math.PI/180; const x = Math.sin(r(c-a)/2)**2 + Math.cos(r(a))*Math.cos(r(c))*Math.sin(r(d-b)/2)**2; return Math.round(2*R*Math.asin(Math.sqrt(x))); }

/* ---------- mapeo de filas ---------- */
const mapLugar = x => ({ id:x.id, nombre:x.nombre, tipo:x.tipo, lat:x.lat, lng:x.lng, radio:x.radio_m||150, zona:x.zona||ZONA_MZT,
  entrada:t5(x.entrada), comidaSalida:t5(x.comida_salida), comidaRegreso:t5(x.comida_regreso), salida:t5(x.salida),
  sabEntrada:t5(x.sab_entrada), sabSalida:t5(x.sab_salida), tolerancia:x.tolerancia ?? 10, activo:x.activo !== false });
const mapEmp = x => ({ id:x.id, numero:x.numero, nombre:x.nombre, puesto:x.puesto||"", empresa:x.empresa||"", lugarId:x.lugar_id,
  pago:x.pago||"semanal", horarioPropio:!!x.horario_propio, turnos:Array.isArray(x.turnos)?x.turnos:[], sinExtra:!!x.sin_extra,
  encargado:!!x.encargado, requiereReporte:x.requiere_reporte !== false, activo:x.activo !== false, creadoEn: x.creado_en ? Date.parse(x.creado_en) : 0,
  bloqueado: x.bloqueado_hasta && Date.parse(x.bloqueado_hasta) > Date.now() });
function diasDesde(rows, empIdFijo){
  const out = {};
  for (const c of rows){
    const empId = c.empleado_id || empIdFijo; const k = `${c.fecha}_${empId}`;
    (out[k] ||= { fecha:c.fecha, empleadoId:empId, marcas:[] }).marcas.push({
      tipo:c.tipo, ts:Date.parse(c.ts), lugarId:c.lugar_id, foto:c.foto_path||null, otro:!!c.registrada_por,
      dentro:c.dentro, distancia:c.distancia_m, lat:c.lat, lng:c.lng, precision:c.precision_m, tsCelular:c.ts_celular ? Date.parse(c.ts_celular) : null });
  }
  return out;
}
const diaDe = (empId, fecha) => S.dias[`${fecha}_${empId}`] || null;
const repDe = (empId, fecha) => S.reportes[`${fecha}_${empId}`] || null;
function reportesDesde(rows, empIdFijo){ const out = {}; for (const r of rows) out[`${r.fecha}_${r.empleado_id || empIdFijo}`] = { fecha:r.fecha, fotos: Array.isArray(r.fotos) ? r.fotos : [], n: Array.isArray(r.fotos) ? r.fotos.length : (r.fotos||0), ts:Date.parse(r.ts), nota:r.nota||"" }; return out; }

/* ---------- horarios ---------- */
function horario(l, d){
  if (!l) return null;
  if (d.getDay() === 0) return null;
  if (d.getDay() === 6) return (l.sabEntrada && l.sabSalida) ? { entrada:l.sabEntrada, salida:l.sabSalida, tol:Number(l.tolerancia)||0 } : null;
  if (!l.entrada || !l.salida) return null;
  return { entrada:l.entrada, comidaSalida:l.comidaSalida||"", comidaRegreso:l.comidaRegreso||"", salida:l.salida, tol:Number(l.tolerancia)||0 };
}
function horarioDe(e, d){
  if (e && e.horarioPropio && Array.isArray(e.turnos)){
    const t = e.turnos.find(x => x.dia === d.getDay());
    if (!t || !t.entrada || !t.salida) return null;
    const dur = hm(t.salida) - hm(t.entrada) + 1440*(Number(t.despues)||0);
    return { entrada:t.entrada, salida:t.salida, tol:10, dur: dur > 0 ? dur : dur + 1440, despues:Number(t.despues)||0 };
  }
  return horario(lugar(e?.lugarId), d);
}
function textoTurnos(e){
  if (!e.horarioPropio || !e.turnos.length) return "";
  const t = e.turnos[0]; const dias = e.turnos.map(x => DIAS_CORTOS[x.dia]).join(", ");
  const sale = t.despues ? DIAS_CORTOS[(t.dia + t.despues) % 7] + " " : "";
  return e.turnos.length > 1 ? `${dias} ${fmtHM(t.entrada)}–${fmtHM(t.salida)}` : `${DIAS_CORTOS[t.dia]} ${fmtHM(t.entrada)} a ${sale}${fmtHM(t.salida)}`;
}
function minEsperados(hr){
  if (!hr) return 0;
  if (hr.dur) return hr.dur;
  if (hr.comidaSalida && hr.comidaRegreso) return (hm(hr.comidaSalida)-hm(hr.entrada)) + (hm(hr.salida)-hm(hr.comidaRegreso));
  return hm(hr.salida)-hm(hr.entrada);
}
function textoHorario(l){
  let s = `L–V ${fmtHM(l.entrada)}–${l.comidaSalida ? fmtHM(l.comidaSalida)+" y "+fmtHM(l.comidaRegreso)+"–" : ""}${fmtHM(l.salida)}`;
  s += l.sabEntrada && l.sabSalida ? ` · Sáb ${fmtHM(l.sabEntrada)}–${fmtHM(l.sabSalida)}` : " · Sáb descanso";
  return s;
}
function horasSemana(l){ let t = 0; const base = new Date(2026,10,30); for (let i=0;i<7;i++){ const d = new Date(base); d.setDate(base.getDate()+i); t += minEsperados(horario(l,d)); } return t/60; }

function resumenDia(dia, e, fechaK){
  const marcas = (dia && Array.isArray(dia.marcas) ? dia.marcas.slice() : []).sort((a,b)=>a.ts-b.ts);
  let min = 0, abierta = null, primera = null, ultimaSalida = null; const entradas = [];
  for (const m of marcas){
    if (m.tipo === "entrada"){ entradas.push(m); if (!primera) primera = m; if (abierta == null) abierta = m.ts; }
    else if (m.tipo === "salida"){ if (abierta != null){ min += (m.ts-abierta)/60000; abierta = null; } ultimaSalida = m; }
  }
  const lug = lugar(primera?.lugarId) || lugar(e?.lugarId);
  const fecha = fechaK ? parseKey(fechaK) : (primera ? new Date(primera.ts) : new Date());
  const hr = e && e.horarioPropio ? horarioDe(e, fecha) : horario(lug, fecha);
  const zona = (lugar(e?.lugarId) || lug)?.zona || ZONA_MZT;
  let retardoMin = 0, comidaTardeMin = 0;
  if (primera && hr){ const llego = minsOfDay(primera.ts, zona); if (llego > hm(hr.entrada)+hr.tol) retardoMin = llego-hm(hr.entrada); }
  if (entradas[1] && hr && hr.comidaRegreso){ const reg = minsOfDay(entradas[1].ts, zona); if (reg > hm(hr.comidaRegreso)+hr.tol) comidaTardeMin = reg-hm(hr.comidaRegreso); }
  const fuera = marcas.filter(m => m.dentro === false).length;
  return { marcas, min, abierta, primera, ultimaSalida, lug, hr, zona, retardoMin, comidaTardeMin, entradas, fuera, sinSalida: abierta != null };
}
const esLaborable = (d, e) => !!horarioDe(e, d);
function siguienteAccion(r){
  const hr = r.hr, now = minsOfDay(Date.now(), r.zona);
  if (r.sinSalida){
    if (hr && hr.comidaSalida && r.entradas.length === 1 && now < hm(hr.comidaRegreso)) return {tipo:"salida", lbl:"Salida a comer"};
    return {tipo:"salida", lbl:"Salida"};
  }
  if (r.marcas.length && hr && hr.comidaRegreso && r.entradas.length === 1 && now < hm(hr.salida)) return {tipo:"entrada", lbl:"Regreso de comer"};
  return {tipo:"entrada", lbl:"Entrada"};
}
function lunes(d){ const x = new Date(d); x.setHours(0,0,0,0); x.setDate(x.getDate()-((x.getDay()+6)%7)); return x; }
function resumenActual(e){
  let r = resumenDia(diaDe(e.id, S.hoyKey), e, S.hoyKey); r.fecha = S.hoyKey;
  if (!r.marcas.length){ for (let i = 1; i <= 2; i++){ const ay = new Date(); ay.setDate(ay.getDate()-i); const f = keyOf(ay); const rr = resumenDia(diaDe(e.id, f), e, f); if (rr.sinSalida){ r = rr; r.fecha = f; break; } } }
  return r;
}
// ¿le falta el reporte de ese día? (solo si debía reportar y ya trabajó; hoy, solo después de su salida)
function faltaReporte(e, fecha, r){
  if (e.requiereReporte === false || !r.marcas.some(m => m.tipo === "entrada")) return false;
  if (repDe(e.id, fecha)) return false;
  if (fecha === keyOf(new Date()) && r.sinSalida) return false;
  return true;
}

/* ---------- errores ---------- */
const ERR = {
  PIN_INVALIDO:"Número o PIN incorrecto.", BLOQUEADO:"Demasiados intentos. Espera 15 minutos o pídele a Abel un PIN nuevo.",
  NO_ENCARGADO:"Solo el residente o encargado puede checar a otra persona.", EMPLEADO_NO_EXISTE:"Esa persona no está dada de alta.",
  LUGAR_INVALIDO:"Elige un lugar válido.", FOTO_INVALIDA:"El archivo no se pudo guardar. Intenta de nuevo.",
  ARCHIVO_GRANDE:"El PDF pesa más de 10 MB. Guárdalo más ligero e intenta de nuevo.", ARCHIVO_TIPO:"Solo se aceptan PDF o fotos."
};
const msgErr = e => { const m = (e && (e.message || e.error || e)) + ""; for (const k in ERR) if (m.includes(k)) return ERR[k]; return /fetch|network|Failed/i.test(m) ? "Sin conexión. Revisa tu internet e intenta de nuevo." : "Algo falló. Intenta de nuevo."; };

/* ---------- GPS ---------- */
function iniciarGPS(){
  if (S.gpsWatch != null || !navigator.geolocation) { if (!navigator.geolocation) S.gpsErr = "Este celular no tiene GPS disponible."; return; }
  S.gpsWatch = navigator.geolocation.watchPosition(
    p => { S.gps = { lat:p.coords.latitude, lng:p.coords.longitude, acc:Math.round(p.coords.accuracy), t:Date.now() }; S.gpsErr = ""; pintarGPS(); },
    err => { S.gpsErr = err.code === 1 ? "Permiso de ubicación negado. Actívalo en tu navegador para checar con GPS." : "No hay señal de GPS. Sal a cielo abierto un momento."; pintarGPS(); },
    { enableHighAccuracy:true, maximumAge:15000, timeout:20000 });
}
function pararGPS(){ if (S.gpsWatch != null && navigator.geolocation){ navigator.geolocation.clearWatch(S.gpsWatch); } S.gpsWatch = null; }
function posicionFresca(){
  if (S.gps && Date.now() - S.gps.t < 30000) return Promise.resolve(S.gps);
  return new Promise(res => {
    if (!navigator.geolocation) return res(null);
    navigator.geolocation.getCurrentPosition(p => { S.gps = { lat:p.coords.latitude, lng:p.coords.longitude, acc:Math.round(p.coords.accuracy), t:Date.now() }; res(S.gps); }, () => res(S.gps || null), { enableHighAccuracy:true, timeout:12000, maximumAge:30000 });
  });
}
function estadoGPS(l){
  if (S.gpsErr && !S.gps) return { cls:"bad", txt:S.gpsErr };
  if (!S.gps) return { cls:"wait", txt:"Buscando señal de GPS…" };
  if (!l) return { cls:"wait", txt:`GPS listo (±${S.gps.acc} m).` };
  if (sinLugarFijo(l)) return { cls:"ok", txt:`GPS listo (±${S.gps.acc} m). Se guarda el punto donde checas.` };
  const d = distM(S.gps.lat, S.gps.lng, l.lat, l.lng);
  const dentro = d <= l.radio + Math.min(S.gps.acc, 100);
  return { cls: dentro ? "ok" : "bad", txt: dentro ? `Estás en ${l.nombre} · a ${fmtDist(d)}` : `Estás a ${fmtDist(d)} de ${l.nombre}. Se guardará como fuera de lugar.` };
}
function pintarGPS(){ const el = document.getElementById("gpsChip"); if (!el) return; const e = empChecando(); const l = lugar(S.lugarSel || e?.lugarId); const g = estadoGPS(l); el.className = "gps "+g.cls; el.replaceChildren(svg(ICON.pin), h("span",{}, g.txt)); }

/* ---------- foto ---------- */
function compress(file, max = 720){
  return new Promise((res, rej) => {
    const url = URL.createObjectURL(file); const img = new Image();
    img.onload = () => {
      const sc = Math.min(1, max/Math.max(img.width, img.height));
      const c = document.createElement("canvas"); c.width = Math.round(img.width*sc); c.height = Math.round(img.height*sc);
      c.getContext("2d").drawImage(img,0,0,c.width,c.height); URL.revokeObjectURL(url);
      c.toBlob(b => b ? res(b) : rej(new Error("No se pudo leer la foto.")), "image/jpeg", 0.7);
    };
    img.onerror = () => { URL.revokeObjectURL(url); rej(new Error("No se pudo leer la foto.")); };
    img.src = url;
  });
}
document.getElementById("fileIn").addEventListener("change", async ev => {
  const f = ev.target.files && ev.target.files[0]; ev.target.value = "";
  const esReporte = S.pendienteReporte; S.pendienteReporte = false; S.pendiente = null;
  if (!f || !esReporte) return;
  try {
    const esPdf = f.type === "application/pdf" || /\.pdf$/i.test(f.name || "");
    if (esPdf){ if (f.size > 10*1024*1024) throw new Error(ERR.ARCHIVO_GRANDE); await subirReporte(f, "pdf"); }
    else if (/^image\//.test(f.type || "") || /\.(jpe?g|png|heic|heif|webp)$/i.test(f.name || "")) await subirReporte(await compress(f, 1600), "jpg");
    else throw new Error(ERR.ARCHIVO_TIPO);
  } catch(e){ toast(e.message || "No se pudo leer el archivo."); }
});

/* ---------- trabajador ---------- */
async function entrarTrabajador(numero, pin, silencioso){
  const { data, error } = await sb.rpc("entrar", { p_numero:Number(numero), p_pin:String(pin) });
  if (error || !data || data.error){ if (!silencioso) toast(msgErr(error || data)); if (data && data.error === "PIN_INVALIDO") lsSet(LS_CRED, null); return false; }
  S.modo = "trabajador"; S.cred = { numero:Number(numero), pin:String(pin) }; lsSet(LS_CRED, S.cred);
  S.lugares = (data.lugares || []).map(mapLugar);
  const y = data.empleado;
  S.yo = { id:y.id, numero:y.numero, nombre:y.nombre, puesto:y.puesto||"", lugarId:y.lugar_id, horarioPropio:!!y.horario_propio, turnos:y.turnos||[], encargado:!!y.encargado, requiereReporte:y.requiere_reporte !== false, activo:true, creadoEn: y.creado_en ? Date.parse(y.creado_en) : 0 };
  S.empleados = [S.yo];
  S.companeros = (data.companeros || []).map(c => ({ numero:c.numero, nombre:c.nombre, lugarId:c.lugar_id }));
  S.dias = diasDesde(data.checadas || [], y.id);
  S.reportes = reportesDesde(data.reportes || [], y.id);
  S.hoyKey = keyOf(new Date()); S.cargado = true; setDot("ok");
  return true;
}
function empChecando(){
  if (S.modo !== "trabajador") return null;
  if (S.otroNum){ const c = S.companeros.find(x => x.numero === Number(S.otroNum)); return c ? { id:"otro", nombre:c.nombre, lugarId:c.lugarId, numero:c.numero, turnos:[], horarioPropio:false } : null; }
  return S.yo;
}
function presionar(tipo){
  const e = empChecando();
  if (!e){ toast("Elige a la persona que va a checar."); return; }
  if (!lugar(S.lugarSel || e.lugarId)){ toast("Elige dónde estás."); return; }
  checar(tipo, null);
}
async function checar(tipo, foto){
  const e = empChecando(); if (!e) return;
  const lugId = S.lugarSel || e.lugarId;
  S.saving = true; render();
  try {
    const pos = await posicionFresca();
    let fotoPath = null;
    if (foto){
      const path = `checadas/${crypto.randomUUID()}.jpg`;
      const up = await sb.storage.from("fotos").upload(path, foto, { contentType:"image/jpeg", upsert:false });
      if (up.error) throw new Error("FOTO_INVALIDA");
      fotoPath = path;
    }
    const { data, error } = await sb.rpc("checar", {
      p_numero:S.cred.numero, p_pin:S.cred.pin, p_tipo:tipo, p_lugar_id:lugId,
      p_lat:pos ? pos.lat : null, p_lng:pos ? pos.lng : null, p_precision:pos ? pos.acc : null,
      p_ts_celular:new Date().toISOString(), p_foto_path:fotoPath, p_para_numero:S.otroNum ? Number(S.otroNum) : null });
    if (error || !data || data.error) throw (error || data);
    S.tipoForzado = "";
    try { navigator.vibrate && navigator.vibrate(60); } catch(_){}
    const lbl = tipo === "entrada" ? "Entrada" : "Salida";
    sello(tipo, lbl, Date.parse(data.ts), data.lugar, data.nombre, data.dentro, data.distancia_m);
    await entrarTrabajador(S.cred.numero, S.cred.pin, true);
    if (tipo === "salida" && !S.otroNum && S.yo.requiereReporte){
      const r = resumenActual(S.yo);
      if (!r.sinSalida && !repDe(S.yo.id, r.fecha) && !(r.hr && r.hr.comidaRegreso && r.entradas.length === 1)) setTimeout(pedirReporte, 2900);
    }
  } catch(err){ console.warn(err); toast(msgErr(err)); }
  S.saving = false; render();
}
// modo "pdf": abre los archivos del celular (PDF o foto guardada); modo "foto": abre la cámara trasera
function abrirReporte(modo){
  const inp = document.getElementById("fileIn"); S.pendienteReporte = true; S.pendiente = null;
  if (modo === "foto"){ inp.setAttribute("accept","image/*"); inp.setAttribute("capture","environment"); }
  else { inp.setAttribute("accept","application/pdf,.pdf,image/*"); inp.removeAttribute("capture"); }
  inp.click();
}
const botonesReporte = (cerrar, principal) => [
  h("button",{class:"btn "+(principal ? "sig" : ""),disabled:S.saving,onclick:()=>{ if (cerrar) cerrar(); abrirReporte("pdf"); }},"Subir PDF"),
  h("button",{class:"btn ghost",disabled:S.saving,onclick:()=>{ if (cerrar) cerrar(); abrirReporte("foto"); }},"Tomar foto")];
const nArch = n => `${n} ${n === 1 ? "archivo" : "archivos"}`;
function pedirReporte(){
  const close = openSheet("Reporte del día", "Falta un paso", h("div",{class:"stack"},
    h("p",{style:"margin:0"},"Sube tu reporte del día en PDF, o tómale una foto clara. Sin reporte, el día no cuenta como completo."),
    h("div",{class:"row"}, botonesReporte(() => close(), true)),
    h("button",{class:"btn ghost",onclick:()=>close()},"Lo subo más tarde")));
}
async function subirReporte(archivo, ext){
  S.saving = true; render();
  try {
    const path = `reportes/${crypto.randomUUID()}.${ext}`;
    const up = await sb.storage.from("fotos").upload(path, archivo, { contentType: ext === "pdf" ? "application/pdf" : "image/jpeg", upsert:false });
    if (up.error) throw new Error("FOTO_INVALIDA");
    const { data, error } = await sb.rpc("subir_reporte", { p_numero:S.cred.numero, p_pin:S.cred.pin, p_fotos:[path], p_nota:null, p_para_numero:S.otroNum ? Number(S.otroNum) : null });
    if (error || !data || data.error) throw (error || data);
    try { navigator.vibrate && navigator.vibrate(60); } catch(_){}
    toast(`Reporte recibido · ${data.nombre} · ${nArch(data.fotos)}`);
    await entrarTrabajador(S.cred.numero, S.cred.pin, true);
  } catch(err){ console.warn(err); toast(msgErr(err)); }
  S.saving = false; render();
}
function tarjetaReporte(e, fecha){
  const rep = S.otroNum ? null : repDe(e.id, fecha);
  return h("div",{class:"card stack",style:"margin-top:14px"},
    h("div",{class:"row",style:"justify-content:space-between"},
      h("div",{}, h("div",{class:"eyebrow"},"Reporte del día"), h("div",{style:"font-weight:700"}, S.otroNum ? `De ${e.nombre}` : rep ? `Entregado · ${nArch(rep.n)} · ${fmtHora(rep.ts)}` : "Pendiente")),
      S.otroNum ? null : h("span",{class:"pill "+(rep ? "p-in" : "p-sig")}, rep ? "Entregado" : "Pendiente")),
    rep ? h("p",{class:"small muted",style:"margin:0"},"¿Te faltó algo? Puedes agregar otro archivo.") : null,
    h("div",{class:"row"}, botonesReporte(null, !rep)),
    rep ? null : h("p",{class:"small muted",style:"margin:0"},"Súbelo al terminar tu jornada. Si no se entrega, el día no cuenta como completo."));
}
function sello(tipo, lbl, ts, lugarNom, nombre, dentro, dist){
  const r = document.getElementById("stampRoot");
  const close = () => r.replaceChildren();
  r.replaceChildren(h("div",{class:"stamp-bg",onclick:close,role:"status"},
    h("div",{class:"stamp"+(tipo==="salida"?" out":"")},
      h("div",{class:"w"}, lbl), h("div",{class:"t"}, fmtHora(ts)), h("div",{class:"p"}, `${nombre} · ${lugarNom}`),
      h("div",{class:"p",style:dentro === false ? "color:var(--bad)" : ""}, dentro === true ? `GPS ✓ a ${fmtDist(dist)}` : dentro === false ? `Fuera del lugar · a ${fmtDist(dist)}` : "Sin GPS"))));
  clearTimeout(sello._t); sello._t = setTimeout(close, 2800);
}
function salir(){
  pararGPS(); lsSet(LS_CRED, null);
  if (S.modo === "admin") sb.auth.signOut();
  Object.assign(S, { modo:null, cred:null, yo:null, admin:false, lugares:[], empleados:[], dias:{}, otroNum:"", lugarSel:"" });
  render();
}

/* ---------- pantallas comunes ---------- */
function saludo(){ const hh = new Date().getHours(); return hh < 12 ? "Buenos días" : hh < 19 ? "Buenas tardes" : "Buenas noches"; }
function vHero(nombre){
  const n = new Date(); const t = n.toLocaleTimeString("es-MX",{hour:"numeric",minute:"2-digit",hour12:true});
  const m = t.match(/^(\d{1,2}:\d{2})\s*(.*)$/); const ap = (m && m[2] || "").replace(/\./g,"").replace(/\s/g,"");
  return h("div",{class:"hero"},
    h("div",{class:"greet"}, saludo(), nombre ? [", ", h("b",{}, nombre.split(" ")[0])] : ""),
    h("div",{class:"clock"}, h("span",{id:"clkHM"}, m ? m[1] : t), h("span",{class:"s",id:"clkS"}, ":"+pad(n.getSeconds())), h("span",{class:"ap"}, ap)),
    h("div",{class:"date"}, fmtFechaLarga(n)));
}
setInterval(()=>{ const a = document.getElementById("clkHM"); if (!a) return; const n = new Date(); const t = n.toLocaleTimeString("es-MX",{hour:"numeric",minute:"2-digit",hour12:true}); const m = t.match(/^(\d{1,2}:\d{2})\s*(.*)$/); a.textContent = m ? m[1] : t; document.getElementById("clkS").textContent = ":"+pad(n.getSeconds()); }, 1000);

function vLogin(){
  const root = document.getElementById("v-login");
  const modoAdmin = S.loginAdmin;
  const out = [vHero("")];
  if (!sb){ out.push(h("div",{class:"banner bad",style:"margin-top:16px"},"Falta configurar la conexión (config.js).")); root.replaceChildren(...out); return; }
  if (!modoAdmin){
    out.push(h("form",{class:"card stack",style:"margin-top:18px",onsubmit:async ev=>{ ev.preventDefault(); const n = val("lgNum").trim(), p = val("lgPin").trim(); if (!n || !p){ toast("Escribe tu número y tu PIN."); return; } ev.submitter && (ev.submitter.disabled = true); const ok = await entrarTrabajador(n, p); if (ev.submitter) ev.submitter.disabled = false; if (ok) render(); }},
      h("h3",{},"Entrar a checar"),
      h("label",{},"Número de empleado", h("input",{type:"text",id:"lgNum",inputmode:"numeric",autocomplete:"username",pattern:"[0-9]*",placeholder:"Ej. 17"})),
      h("label",{},"PIN", h("input",{type:"password",id:"lgPin",inputmode:"numeric",autocomplete:"current-password",pattern:"[0-9]*",maxlength:"6",placeholder:"4 dígitos"})),
      h("button",{class:"btn sig",type:"submit"},"Entrar"),
      h("p",{class:"small muted",style:"margin:0"},"Tu número y tu PIN te los da Abel. El celular te los recuerda para la próxima.")));
    out.push(h("div",{style:"text-align:center;margin-top:14px"}, h("button",{class:"alt",onclick:()=>{S.loginAdmin=true;render();}},"Soy administrador")));
  } else {
    out.push(h("form",{class:"card stack",style:"margin-top:18px",onsubmit:async ev=>{ ev.preventDefault();
        const { error } = await sb.auth.signInWithPassword({ email:val("adEmail").trim(), password:val("adPass") });
        if (error){ toast("Correo o contraseña incorrectos."); return; } await entrarAdmin(); }},
      h("h3",{},"Administración"),
      h("label",{},"Correo", h("input",{type:"email",id:"adEmail",autocomplete:"email"})),
      h("label",{},"Contraseña", h("input",{type:"password",id:"adPass",autocomplete:"current-password"})),
      h("button",{class:"btn primary",type:"submit"},"Entrar")));
    out.push(h("div",{style:"text-align:center;margin-top:14px"}, h("button",{class:"alt",onclick:()=>{S.loginAdmin=false;render();}},"Volver a checar")));
  }
  root.replaceChildren(...out);
}

/* ---------- vista del trabajador ---------- */
function tarjeta(e, r){
  const hr = r.hr; const slots = [];
  if (hr){ slots.push(["Entrada", hr.entrada]); if (hr.comidaSalida){ slots.push(["Salida a comer", hr.comidaSalida]); slots.push(["Regreso de comer", hr.comidaRegreso]); } slots.push(["Salida", hr.salida]); }
  else slots.push(["Entrada",""],["Salida",""]);
  const rows = slots.map(([k, plan], i) => {
    const m = r.marcas[i]; const late = m && ((i === 0 && r.retardoMin) || (hr && hr.comidaRegreso && i === 2 && r.comidaTardeMin));
    return h("div",{class:"tc-row"}, h("span",{class:"k"}, k, m && m.dentro === false ? h("span",{class:"pill p-bad",style:"margin-left:6px"},"fuera") : null), h("span",{class:"plan"}, plan ? fmtHM(plan) : ""), h("span",{class:"st"+(m?(late?" late":""):" empty")}, m ? fmtHora(m.ts, r.zona) : "— : —"));
  });
  for (let i = slots.length; i < r.marcas.length; i++){ const m = r.marcas[i]; rows.push(h("div",{class:"tc-row"}, h("span",{class:"k"}, m.tipo==="entrada"?"Entrada extra":"Salida extra"), h("span",{class:"plan"},""), h("span",{class:"st"}, fmtHora(m.ts, r.zona)))); }
  const esp = minEsperados(hr); const trab = r.min + (r.sinSalida ? (Date.now()-r.abierta)/60000 : 0);
  const pct = esp ? Math.min(100, trab/esp*100) : 0;
  return h("div",{class:"tcard"},
    h("div",{class:"tc-head"}, h("div",{}, h("div",{class:"eyebrow"},"Tarjeta de hoy"), h("div",{class:"who"}, e.nombre))),
    rows,
    hr ? [h("div",{class:"bar"}, h("i",{style:`width:${pct.toFixed(1)}%`})), h("div",{class:"bar-l"}, h("span",{}, `${fmtHrs(trab)} h trabajadas`), h("span",{}, `de ${fmtHrs(esp)} h`))] : h("div",{class:"small muted",style:"margin-top:8px"},"Hoy no es día laboral para ti."),
    (r.retardoMin || r.comidaTardeMin) ? h("div",{class:"row",style:"margin-top:10px"}, r.retardoMin ? h("span",{class:"pill p-late"},`Retardo ${r.retardoMin} min`) : null, r.comidaTardeMin ? h("span",{class:"pill p-late"},`Regresó ${r.comidaTardeMin} min tarde de comer`) : null) : null);
}
function semanaStrip(e){
  const l0 = lunes(new Date()); const hoyK = keyOf(new Date()); const cells = [];
  for (let i=0;i<7;i++){
    const d = new Date(l0); d.setDate(l0.getDate()+i); const k = keyOf(d);
    const r = resumenDia(diaDe(e.id, k), e, k); const lab = esLaborable(d, e);
    const alta = e.creadoEn ? keyOf(new Date(e.creadoEn)) : "0000";
    let cls = "wd"; if (r.marcas.length) cls += r.retardoMin ? " late" : " ok"; else if (lab && k < hoyK && k >= alta) cls += " miss"; if (k === hoyK) cls += " today";
    cells.push(h("div",{class:cls}, h("div",{class:"n"}, DIAS_CORTOS[d.getDay()]), h("div",{class:"h"}, r.marcas.length ? fmtHrs(r.min) : (lab ? "–" : "·")), h("div",{class:"m"})));
  }
  return h("div",{}, h("div",{class:"eyebrow",style:"margin-top:18px"},"Mi semana"), h("div",{class:"week"}, cells));
}
function vChecar(){
  const root = document.getElementById("v-checar");
  const yo = S.yo; const e = empChecando();
  const out = [vHero(S.otroNum ? "" : yo.nombre)];
  if (yo.encargado){
    out.push(h("div",{class:"card stack",style:"margin-top:14px;padding:12px"},
      h("span",{class:"eyebrow"},"¿A quién vas a checar?"),
      h("select",{id:"selOtro","aria-label":"Persona",onchange:ev=>{S.otroNum=ev.target.value;S.lugarSel="";render();}},
        h("option",{value:""},`A mí (${yo.nombre})`), S.companeros.map(c => { const o = h("option",{value:String(c.numero)}, c.nombre); if (String(c.numero)===String(S.otroNum)) o.selected = true; return o; }))));
  }
  if (!e){ root.replaceChildren(...out); return; }
  const r = S.otroNum ? resumenDia(null, e, S.hoyKey) : resumenActual(e);
  const sig = siguienteAccion(r);
  const tipo = S.tipoForzado || sig.tipo;
  const lbl = S.tipoForzado ? (S.tipoForzado==="entrada"?"Entrada":"Salida") : sig.lbl;
  const sel = S.lugarSel || e.lugarId;
  out.push(h("div",{class:"place",role:"group","aria-label":"¿Dónde estás?"}, lugaresActivos().map(l => h("button",{class:"pl","aria-pressed":String(l.id===sel),onclick:()=>{S.lugarSel=l.id;render();}}, h("i",{}, tipoLbl(l.tipo)), l.nombre))));
  out.push(h("div",{id:"gpsChip",class:"gps wait"}));
  const btn = h("button",{class:"punch"+(tipo==="salida"?" out":"")+(S.saving?" busy":""),disabled:S.saving,onclick:()=>presionar(tipo),"aria-label":`Checar ${lbl}`},
    svg(tipo==="salida" ? ICON.out : ICON.in), h("span",{class:"lbl"}, S.saving ? "Guardando" : lbl), h("span",{class:"sub"}, S.saving ? "un momento" : "Toca y listo"));
  out.push(h("div",{class:"punch-wrap"}, btn));
  out.push(h("div",{style:"text-align:center;margin-bottom:14px"}, h("button",{class:"alt",onclick:()=>{ S.tipoForzado = tipo==="entrada"?"salida":"entrada"; render(); }}, tipo==="entrada" ? "¿Vas a checar salida?" : "¿Vas a checar entrada?")));
  if (e.requiereReporte !== false) out.push(tarjetaReporte(e, r.fecha || S.hoyKey));
  if (!S.otroNum){ out.push(tarjeta(e, r)); out.push(semanaStrip(e)); }
  out.push(h("div",{style:"text-align:center;margin-top:18px"}, h("button",{class:"alt",onclick:salir},`No soy ${yo.nombre.split(" ")[0]} · Salir`)));
  root.replaceChildren(...out);
  iniciarGPS(); pintarGPS();
  avisoNovedades();
}
// Aviso de cambios (dic 2026): sale una sola vez por persona en cada celular, hasta que toca "Entendido"
const AVISO_VER = "2026-12-ajustes";
function avisoNovedades(){
  const yo = S.yo; if (!yo || S.avisoMostrado) return;
  const k = `rc_aviso_${AVISO_VER}_${yo.numero}`;
  if (lsGet(k)) return;
  if (document.getElementById("sheetRoot").childElementCount) return;
  S.avisoMostrado = true;
  const movil = sinLugarFijo(lugar(yo.lugarId));
  const close = openSheet("Novedades del checador", "Léelo una vez", h("div",{class:"stack"},
    h("p",{style:"margin:0"}, h("b",{},"Ya no se toma foto para checar. "), "Solo toca el botón de entrada, comida o salida y listo."),
    h("p",{style:"margin:0"}, h("b",{},"Tu reporte del día "), "lo puedes subir en PDF o tomarle una foto, con los botones de abajo."),
    movil ? h("p",{style:"margin:0"}, h("b",{},"Checa donde estés "), "(en la obra o en la cita). Se guarda el lugar donde checas, así que deja prendida la ubicación del celular.") : null,
    h("button",{class:"btn sig",onclick:()=>{ lsSet(k, Date.now()); close(); }},"Entendido")));
}

/* ---------- administración: datos ---------- */
async function entrarAdmin(){
  const { data:es } = await sb.rpc("es_admin");
  if (!es){ toast("Tu usuario todavía no está activado como administrador."); await sb.auth.signOut(); return; }
  S.modo = "admin"; S.admin = true; S.tab = "hoy"; await cargarCatalogo(); await cargarHoy(); render();
}
const COLS_EMP = "id,numero,nombre,puesto,empresa,lugar_id,pago,horario_propio,turnos,sin_extra,encargado,requiere_reporte,bloqueado_hasta,activo,creado_en";
async function cargarCatalogo(){
  const [l, e] = await Promise.all([ sb.from("lugares").select("*").order("nombre"), sb.from("empleados").select(COLS_EMP).order("nombre") ]);
  if (l.error || e.error){ setDot("bad"); toast("No se pudo cargar el catálogo."); return; }
  S.lugares = l.data.map(mapLugar); S.empleados = e.data.map(mapEmp); S.cargado = true;
}
async function traerChecadas(desde, hasta){
  const filas = []; const paso = 1000;
  for (let i = 0; ; i += paso){
    const { data, error } = await sb.from("checadas").select("*").gte("fecha", desde).lte("fecha", hasta).order("ts").range(i, i+paso-1);
    if (error) throw error; filas.push(...data); if (data.length < paso) break;
  }
  return filas;
}
async function traerReportes(desde, hasta){
  const { data, error } = await sb.from("reportes").select("*").gte("fecha", desde).lte("fecha", hasta).limit(5000);
  if (error) throw error; return reportesDesde(data);
}
async function cargarHoy(){
  S.hoyKey = keyOf(new Date());
  const a = new Date(); a.setDate(a.getDate()-9);
  try { const [c, r] = await Promise.all([traerChecadas(keyOf(a), S.hoyKey), traerReportes(keyOf(a), S.hoyKey)]); S.dias = diasDesde(c); S.reportes = r; setDot("ok"); } catch(e){ console.warn(e); setDot("bad"); }
}
setInterval(async () => { if (S.modo === "admin" && S.tab === "hoy" && document.visibilityState === "visible"){ await cargarHoy(); render(); } }, 60000);

/* ---------- administración: Hoy ---------- */
function estadoHoy(e){
  const r = resumenActual(e); const hr = horarioDe(e, new Date());
  let st, color;
  if (!r.marcas.length){
    if (!hr){ st = "Descanso"; color = "none"; }
    else if (minsOfDay(Date.now(), r.zona) > hm(hr.entrada)+hr.tol){ st = "No ha llegado"; color = "bad"; }
    else { st = "Por llegar"; color = "none"; }
  } else if (r.sinSalida){ st = r.retardoMin ? "Llegó tarde" : "Trabajando"; color = r.retardoMin ? "late" : "in"; }
  else { const sig = siguienteAccion(r); st = sig.lbl === "Regreso de comer" ? "Comiendo" : "Ya salió"; color = sig.lbl === "Regreso de comer" ? "sig" : "out"; }
  return { r, st, color };
}
function anillo(parts, total){
  const R = 46, C = 2*Math.PI*R; let off = 0;
  const segs = parts.filter(p => p.n > 0).map(p => { const len = total ? C*p.n/total : 0; const s = `<circle cx="54" cy="54" r="${R}" fill="none" stroke="${p.c}" stroke-width="12" stroke-dasharray="${len} ${C-len}" stroke-dashoffset="${-off}"/>`; off += len; return s; }).join("");
  return svg(`<svg viewBox="0 0 108 108"><circle cx="54" cy="54" r="${R}" fill="none" stroke="var(--surface-2)" stroke-width="12"/>${segs}</svg>`);
}
function vHoy(){
  const root = document.getElementById("v-hoy");
  const out = [h("div",{class:"eyebrow",style:"margin-top:6px"}, fmtFechaLarga(new Date())), h("h2",{},"Tablero de hoy")];
  const todos = activos().map(e => ({e, ...estadoHoy(e)}));
  if (!todos.length){ out.push(h("div",{class:"card empty"}, h("b",{},"Sin personal"),"Da de alta a cada persona en la pestaña Personal.")); root.replaceChildren(...out); return; }
  const lugarDe = x => x.e.lugarId || x.r.lug?.id;
  const est = S.hoyFiltro ? todos.filter(x => lugarDe(x) === S.hoyFiltro) : todos;
  const cnt = c => est.filter(x => x.color === c).length;
  const presentes = est.filter(x => x.r.marcas.length).length;
  const labor = est.filter(x => x.color !== "none" || x.r.marcas.length).length;
  const fuera = est.filter(x => x.r.fuera).length;
  const sinRep = est.filter(x => faltaReporte(x.e, x.r.fecha, x.r)).length;
  out.push(h("div",{class:"card board"},
    h("div",{class:"ring"}, anillo([{n:cnt("in")+cnt("sig")+cnt("out"),c:"var(--in)"},{n:cnt("late"),c:"var(--late)"},{n:cnt("bad"),c:"var(--bad)"}], Math.max(labor,1)), h("div",{class:"c"}, h("div",{}, h("b",{}, `${presentes}/${labor}`), h("span",{},"llegaron")))),
    h("div",{class:"legend"},
      h("div",{class:"lg"}, h("span",{class:"pill p-late"},"Retardo"), h("b",{style:"color:var(--late)"}, est.filter(x=>x.r.retardoMin).length)),
      h("div",{class:"lg"}, h("span",{class:"pill p-bad"},"No ha llegado"), h("b",{style:"color:var(--bad)"}, cnt("bad"))),
      h("div",{class:"lg"}, h("span",{class:"pill p-sig"},"Checó fuera"), h("b",{}, fuera)),
      h("div",{class:"lg"}, h("span",{class:"pill p-sig"},"Sin reporte"), h("b",{}, sinRep)))));
  const lugs = lugaresActivos();
  if (lugs.length > 1){
    out.push(h("div",{class:"sites",style:"margin-top:12px"},
      h("button",{class:"site","aria-pressed":String(!S.hoyFiltro),onclick:()=>{S.hoyFiltro="";render();}}, h("div",{class:"t"},"Todo el grupo"), h("div",{class:"nm"},"Todos"), h("div",{class:"ct"}, `${todos.filter(x=>x.r.marcas.length).length} de ${todos.length} presentes`)),
      lugs.map(l => {
        const xs = todos.filter(x => lugarDe(x) === l.id); const n = xs.length || 1;
        const a = xs.filter(x => x.r.marcas.length && !x.r.retardoMin).length, t = xs.filter(x => x.r.retardoMin).length, f = xs.filter(x => x.color === "bad").length;
        return h("button",{class:"site","aria-pressed":String(S.hoyFiltro===l.id),onclick:()=>{S.hoyFiltro=l.id;render();}},
          h("div",{class:"t"}, tipoLbl(l.tipo)), h("div",{class:"nm"}, l.nombre),
          h("div",{class:"seg"}, h("i",{style:`width:${a/n*100}%;background:var(--in)`}), h("i",{style:`width:${t/n*100}%;background:var(--late)`}), h("i",{style:`width:${f/n*100}%;background:var(--bad)`})),
          h("div",{class:"ct"}, `${a+t} de ${xs.length} presentes`));
      })));
  }
  const orden = {bad:0,late:1,in:2,sig:3,out:4,none:5};
  est.sort((a,b)=> (orden[a.color]-orden[b.color]) || a.e.nombre.localeCompare(b.e.nombre,"es"));
  const avBg = {in:"var(--in-soft)",late:"var(--late-soft)",bad:"var(--bad-soft)",out:"var(--out-soft)",sig:"var(--signal-soft)",none:"var(--none-soft)"};
  const avFg = {in:"var(--in)",late:"var(--late)",bad:"var(--bad)",out:"var(--out)",sig:"var(--ink)",none:"var(--none)"};
  out.push(h("div",{class:"list",style:"margin-top:12px"}, est.map(x => {
    const ultima = x.r.marcas[x.r.marcas.length-1]; const f = x.r.marcas[0] ? x.r.marcas[0] && keyOf(new Date(x.r.marcas[0].ts)) : S.hoyKey;
    return h("button",{class:"item",onclick:()=>abrirDia(x.e, x.r.fecha, diaDe(x.e.id, x.r.fecha))},
      h("span",{class:"av",style:`background:${avBg[x.color]};color:${avFg[x.color]}`}, iniciales(x.e.nombre)),
      h("div",{class:"main"}, h("div",{class:"name"}, x.e.nombre, x.r.fuera ? h("span",{class:"pill p-bad",style:"margin-left:6px"},"fuera") : null), h("div",{class:"sub"}, [x.st, lugar(lugarDe(x))?.nombre, repDe(x.e.id, x.r.fecha) ? "Reporte ✓" : faltaReporte(x.e, x.r.fecha, x.r) ? "Sin reporte" : null].filter(Boolean).join(" · "))),
      h("div",{class:"tm"}, ultima ? fmtHora(ultima.ts, x.r.zona) : "—", h("small",{}, x.r.retardoMin ? `+${x.r.retardoMin} min` : x.r.min ? `${fmtHrs(x.r.min)} h` : "")));
  })));
  const moviles = est.filter(x => sinLugarFijo(lugar(x.e.lugarId)) && x.r.marcas.length);
  if (moviles.length) out.push(h("div",{class:"card stack",style:"margin-top:14px"},
    h("div",{class:"eyebrow"},"Dónde checaron hoy · sin lugar fijo"),
    moviles.map(x => h("div",{class:"stack",style:"gap:4px"},
      h("div",{style:"font-weight:700"}, x.e.nombre, h("span",{class:"small muted",style:"font-weight:400"}, ` · ${lugar(x.e.lugarId)?.nombre || ""}`)),
      x.r.marcas.map(m => h("div",{class:"small"}, `${m.tipo==="entrada" ? "Entrada" : "Salida"} ${fmtHora(m.ts, x.r.zona)} · `,
        m.lat != null ? h("a",{href:mapaUrl(m.lat, m.lng),target:"_blank",rel:"noopener"},"ver en el mapa") : h("span",{class:"muted"},"sin GPS")))))));
  root.replaceChildren(...out);
}
function diaFecha(e, r){ for (const k of Object.keys(S.dias)){ const d = S.dias[k]; if (d.empleadoId === e.id && d.marcas.some(m => r.marcas.includes(m))) return d.fecha; } return S.hoyKey; }
async function urlFoto(path){ const { data } = await sb.storage.from("fotos").createSignedUrl(path, 3600); return data ? data.signedUrl : ""; }
function abrirDia(e, fecha, dia){
  const r = resumenDia(dia, e, fecha);
  const rep = repDe(e.id, fecha);
  const repBox = e.requiereReporte === false && !rep ? null : h("div",{class:"card stack",style:"padding:12px"},
    h("div",{class:"row",style:"justify-content:space-between"}, h("span",{class:"eyebrow"},"Reporte del día"), rep ? h("span",{class:"pill p-in"},`Entregado ${fmtHora(rep.ts)}`) : h("span",{class:"pill "+(faltaReporte(e, fecha, r) ? "p-bad" : "p-sig")}, faltaReporte(e, fecha, r) ? "No entregado" : "Pendiente")),
    rep && rep.nota ? h("div",{class:"small"}, rep.nota) : null,
    rep ? h("div",{class:"row"}, rep.fotos.map((p, i) => {
      if (/\.pdf$/i.test(p)){ const a = h("a",{target:"_blank",rel:"noopener",class:"btn",style:"width:96px;height:128px;display:grid;place-items:center;text-align:center;border-radius:10px"}, h("span",{}, h("b",{style:"display:block;font-size:18px"},"PDF"), `Hoja ${i+1}`)); urlFoto(p).then(u => { if (u) a.href = u; }); return a; }
      const a = h("a",{target:"_blank",rel:"noopener"}, h("img",{alt:"Hoja del reporte",style:"width:96px;height:128px;object-fit:cover;border-radius:10px;border:1px solid var(--line)"})); urlFoto(p).then(u => { if (u){ a.href = u; a.firstChild.src = u; } }); return a; })) : null);
  const body = h("div",{class:"stack"}, repBox,
    h("div",{class:"row"}, h("span",{class:"pill p-out"},`${fmtHrs(r.min)} h de ${fmtHrs(minEsperados(r.hr))}`), r.retardoMin ? h("span",{class:"pill p-late"},`Retardo ${r.retardoMin} min`) : null, r.comidaTardeMin ? h("span",{class:"pill p-late"},`Comida +${r.comidaTardeMin} min`) : null, r.sinSalida ? h("span",{class:"pill p-in"},"Sin salida") : null),
    r.marcas.length ? h("div",{class:"marks"}, r.marcas.map(m => {
      // las checadas ya no llevan foto; solo las anteriores al cambio la tienen
      const img = m.foto ? h("img",{alt:"Foto de la checada",loading:"lazy"}) : null;
      if (m.foto) urlFoto(m.foto).then(u => { if (u) img.src = u; else img.replaceWith(h("div",{class:"nf"},"Foto no disponible")); });
      const desfase = m.tsCelular && Math.abs(m.tsCelular - m.ts) > 300000;
      return h("div",{class:"mk"}, img,
        h("div",{style:"min-width:0"},
          h("div",{class:"eyebrow"}, m.tipo==="entrada"?"Entrada":"Salida"), h("div",{class:"k"}, fmtHora(m.ts, r.zona), r.zona !== ZONA_MZT ? h("small",{class:"muted",style:"font-size:11px;margin-left:6px"},"hora del centro") : null),
          h("div",{class:"small muted"}, (lugar(m.lugarId)?.nombre || "Lugar borrado") + " · " + (m.otro ? "la registró el encargado" : "checó él mismo")),
          h("div",{class:"small",style:m.dentro === false ? "color:var(--bad);font-weight:700" : "color:var(--muted)"},
            m.dentro === true ? `GPS ✓ a ${fmtDist(m.distancia)} (±${Math.round(m.precision||0)} m)` : m.dentro === false ? `Fuera del lugar · a ${fmtDist(m.distancia)}` : m.lat != null ? `Checó en este punto (±${Math.round(m.precision||0)} m)` : "Sin GPS",
            m.lat != null ? [" · ", h("a",{href:`https://www.google.com/maps?q=${m.lat},${m.lng}`,target:"_blank",rel:"noopener"},"ver mapa")] : null),
          desfase ? h("div",{class:"small",style:"color:var(--bad);font-weight:700"}, `Ojo: el celular marcaba ${fmtHora(m.tsCelular, r.zona)}`) : null));
    })) : h("div",{class:"card empty"},"Sin checadas este día."));
  openSheet(e.nombre, fmtFechaCorta(fecha), body);
}
function openSheet(title, sub, body){
  const root = document.getElementById("sheetRoot");
  const close = () => root.replaceChildren();
  const bg = h("div",{class:"sheet-bg",onclick:ev=>{ if (ev.target===bg) close(); }},
    h("div",{class:"sheet",role:"dialog","aria-modal":"true"}, h("div",{class:"grab"}),
      h("div",{class:"hd"}, h("div",{}, sub ? h("div",{class:"eyebrow"}, sub) : null, h("h3",{}, title)), h("button",{class:"btn ghost",onclick:close},"Cerrar")), body));
  root.replaceChildren(bg);
  return close;
}

/* ---------- administración: Reporte ---------- */
function rangoFechas(){
  const t = new Date(); t.setHours(0,0,0,0); const R = S.rep;
  if (R.rango === "semana" || R.rango === "pasada"){ const d = lunes(t); if (R.rango === "pasada") d.setDate(d.getDate()-7); const f = new Date(d); f.setDate(f.getDate()+6); return [keyOf(d), keyOf(f)]; }
  if (R.rango === "quincena"){ const d = new Date(t.getFullYear(), t.getMonth(), t.getDate() <= 15 ? 1 : 16); const f = t.getDate() <= 15 ? new Date(t.getFullYear(), t.getMonth(), 15) : new Date(t.getFullYear(), t.getMonth()+1, 0); return [keyOf(d), keyOf(f)]; }
  if (R.rango === "mes") return [keyOf(new Date(t.getFullYear(), t.getMonth(), 1)), keyOf(new Date(t.getFullYear(), t.getMonth()+1, 0))];
  return [R.desde || keyOf(t), R.hasta || keyOf(t)];
}
async function cargarReporte(){
  const [a,b] = rangoFechas();
  S.rep.cargando = true; S.rep.filas = null; render();
  try {
    const [rows, reps] = await Promise.all([traerChecadas(a, b), traerReportes(a, b)]);
    Object.assign(S.reportes, reps);
    const dd = diasDesde(rows); const dias = {};
    for (const x of Object.values(dd)) (dias[x.empleadoId] ||= {})[x.fecha] = x;
    S.rep.dias = dias; S.rep.a = a; S.rep.b = b; S.rep.filas = calcularFilas(dias, a, b);
  } catch(e){ console.warn(e); toast("No se pudo cargar el reporte. Revisa tu internet."); S.rep.filas = []; }
  S.rep.cargando = false; render();
}
function calcularFilas(dias, a, b){
  const hoyK = keyOf(new Date());
  const fechas = []; for (let d = parseKey(a); keyOf(d) <= b; d.setDate(d.getDate()+1)) fechas.push(keyOf(d));
  const emps = S.empleados.filter(e => (e.activo !== false || dias[e.id]) && (!S.rep.pago || e.pago === S.rep.pago));
  return emps.filter(e => !S.rep.lugar || e.lugarId === S.rep.lugar)
    .map(e => {
      let min = 0, esp = 0, trab = 0, ret = 0, retMin = 0, faltas = 0, sinSal = 0, fuera = 0, sinRep = 0; const detalle = []; const porSemana = {};
      const alta = e.creadoEn ? keyOf(new Date(e.creadoEn)) : "0000";
      for (const f of fechas){
        const x = dias[e.id]?.[f]; const r = resumenDia(x, e, f); const d = parseKey(f); const hrA = horarioDe(e, d);
        if (f <= hoyK && f >= alta && e.activo !== false) esp += minEsperados(hrA);
        if (r.marcas.some(m => m.tipo === "entrada")){
          trab++; min += r.min; const wk = keyOf(lunes(d)); porSemana[wk] = (porSemana[wk]||0) + r.min; fuera += r.fuera;
          if (r.retardoMin || r.comidaTardeMin){ ret++; retMin += r.retardoMin + r.comidaTardeMin; }
          if (r.sinSalida && f !== hoyK && !(r.hr && r.hr.dur && parseKey(f).getTime() + (hm(r.hr.entrada) + r.hr.dur + 120)*60000 > Date.now())) sinSal++;
          if (f < hoyK && faltaReporte(e, f, r)) sinRep++;
        } else if (f < hoyK && f >= alta && e.activo !== false && hrA) faltas++;
        detalle.push({f, r, x});
      }
      let extra = 0; if (!e.sinExtra) for (const [wk, m] of Object.entries(porSemana)){ const tope = topeSemanal(parseKey(wk).getFullYear())*60; if (m > tope) extra += m - tope; }
      return { e, min, esp, trab, ret, retMin, faltas, sinSal, extra, fuera, sinRep, detalle };
    }).sort((x,y)=>x.e.nombre.localeCompare(y.e.nombre,"es"));
}
function vReporte(){
  const root = document.getElementById("v-reporte");
  const out = [h("div",{class:"eyebrow",style:"margin-top:6px"},"Asistencia y nómina"), h("h2",{},"Reporte")];
  const R = S.rep;
  const rangos = [["semana","Esta semana"],["pasada","Semana pasada"],["quincena","Quincena"],["mes","Este mes"],["otro","Otras fechas"]];
  out.push(h("div",{class:"chips"}, rangos.map(([k,t]) => h("button",{class:"chip","aria-pressed":String(R.rango===k),onclick:()=>{R.rango=k; if (k!=="otro") cargarReporte(); else render();}}, t))));
  if (R.rango === "otro"){
    out.push(h("div",{class:"grid2",style:"margin-top:10px"},
      h("label",{},"Desde", h("input",{type:"date",id:"repDesde",value:R.desde,onchange:ev=>{R.desde=ev.target.value;}})),
      h("label",{},"Hasta", h("input",{type:"date",id:"repHasta",value:R.hasta,onchange:ev=>{R.hasta=ev.target.value;}}))),
      h("button",{class:"btn primary",style:"margin-top:10px;width:100%",onclick:()=>{ if (!R.desde||!R.hasta||R.desde>R.hasta){toast("Revisa las fechas.");return;} cargarReporte(); }},"Ver reporte"));
  }
  const recalc = () => { if (R.dias){ R.filas = calcularFilas(R.dias,R.a,R.b); } render(); };
  out.push(h("div",{class:"chips",style:"margin-top:8px"}, [["","Toda la nómina"],["semanal","Pago semanal"],["quincenal","Pago quincenal"]].map(([v,t]) => h("button",{class:"chip","aria-pressed":String(R.pago===v),onclick:()=>{R.pago=v; if (v==="semanal" && R.rango==="quincena"){R.rango="semana"; cargarReporte(); return;} if (v==="quincenal" && (R.rango==="semana"||R.rango==="pasada")){R.rango="quincena"; cargarReporte(); return;} recalc();}}, t))));
  const lugs = lugaresActivos();
  if (lugs.length > 1) out.push(h("div",{class:"chips",style:"margin-top:8px"},
    h("button",{class:"chip","aria-pressed":String(!R.lugar),onclick:()=>{R.lugar=""; recalc();}},"Todos los lugares"),
    lugs.map(l => h("button",{class:"chip","aria-pressed":String(R.lugar===l.id),onclick:()=>{R.lugar=l.id; recalc();}}, l.nombre))));
  if (R.cargando){ out.push(h("div",{class:"card empty",style:"margin-top:12px"},"Calculando…")); root.replaceChildren(...out); return; }
  if (!R.filas){ root.replaceChildren(...out); return; }
  out.push(h("p",{class:"muted small",style:"margin:12px 0 8px"}, `Del ${fmtFechaCorta(R.a)} al ${fmtFechaCorta(R.b)}. Toca a una persona para ver cada día con su reporte y su ubicación.`));
  if (!R.filas.length){ out.push(h("div",{class:"card empty"}, h("b",{},"Sin registros"),"No hay checadas en estas fechas.")); root.replaceChildren(...out); return; }
  const tot = R.filas.reduce((s,f)=>({min:s.min+f.min, ret:s.ret+f.ret, fal:s.fal+f.faltas, ext:s.ext+f.extra, rep:s.rep+f.sinRep}),{min:0,ret:0,fal:0,ext:0,rep:0});
  out.push(h("div",{class:"tiles",style:"margin-bottom:12px"},
    h("div",{class:"tile"}, h("b",{}, fmtHrs(tot.min)), h("span",{},"Horas")),
    h("div",{class:"tile"}, h("b",{style:tot.ret?"color:var(--late)":""}, tot.ret), h("span",{},"Retardos")),
    h("div",{class:"tile"}, h("b",{style:tot.fal?"color:var(--bad)":""}, tot.fal), h("span",{},"Faltas")),
    h("div",{class:"tile"}, h("b",{style:tot.rep?"color:var(--bad)":""}, tot.rep), h("span",{},"Sin reporte"))));
  const maxMin = Math.max(...R.filas.map(f => Math.max(f.min, f.esp)), 1);
  out.push(h("div",{class:"tbl"}, h("table",{},
    h("thead",{}, h("tr",{}, h("th",{},"Persona"), h("th",{},"Días"), h("th",{},"Horas / plan"), h("th",{},"Retardos"), h("th",{},"Faltas"), h("th",{},"Sin reporte"), h("th",{},"Fuera"), h("th",{},"Extra"), h("th",{},"Sin salida"))),
    h("tbody",{}, R.filas.map(f => h("tr",{onclick:()=>abrirDetalle(f),tabindex:"0",onkeydown:ev=>{if(ev.key==="Enter")abrirDetalle(f);}},
      h("td",{}, h("div",{style:"font-weight:700"}, f.e.nombre), h("div",{class:"small muted"}, lugar(f.e.lugarId)?.nombre || "")),
      h("td",{}, f.trab),
      h("td",{}, h("div",{class:"hb"}, h("i",{style:`width:${Math.round(f.min/maxMin*60)}px`}), `${fmtHrs(f.min)} / ${fmtHrs(f.esp)}`)),
      h("td",{}, f.ret ? h("span",{class:"pill p-late"}, `${f.ret} · ${f.retMin}′`) : "0"),
      h("td",{}, f.faltas ? h("span",{class:"pill p-bad"}, f.faltas) : "0"),
      h("td",{}, f.e.requiereReporte === false ? h("span",{class:"small muted"},"No aplica") : f.sinRep ? h("span",{class:"pill p-bad"}, f.sinRep) : "0"),
      h("td",{}, f.fuera ? h("span",{class:"pill p-bad"}, f.fuera) : "0"),
      h("td",{}, f.e.sinExtra ? h("span",{class:"small muted"},"Acuerdo") : f.extra ? h("span",{class:"pill p-out"}, fmtHrs(f.extra)) : "0"),
      h("td",{}, f.sinSal ? h("span",{class:"pill p-sig"}, f.sinSal) : "0")))))));
  out.push(h("p",{class:"small muted"}, `Sin reporte: días trabajados sin reporte entregado (sin contar hoy). Horas extra (${fmtHrs(tot.ext)} en total): lo que pasa del tope semanal de la Ley Federal del Trabajo (${topeSemanal(new Date().getFullYear())} h en ${new Date().getFullYear()}).`));
  out.push(h("button",{class:"btn sig",style:"width:100%",onclick:descargarCSV},"Descargar para nómina (Excel)"));
  root.replaceChildren(...out);
}
function abrirDetalle(f){
  const body = h("div",{class:"list"}, f.detalle.slice().reverse().map(d => {
    const e = f.e, r = d.r; let pill;
    if (r.marcas.length && faltaReporte(e, d.f, r) && d.f < keyOf(new Date())) pill = h("span",{class:"pill p-bad"},"Sin reporte");
    else if (r.marcas.length) pill = (r.retardoMin||r.comidaTardeMin) ? h("span",{class:"pill p-late"},`+${r.retardoMin + r.comidaTardeMin}′`) : r.fuera ? h("span",{class:"pill p-bad"},"Fuera") : h("span",{class:"pill p-in"},"A tiempo");
    else pill = esLaborable(parseKey(d.f), e) && d.f < keyOf(new Date()) ? h("span",{class:"pill p-bad"},"Falta") : h("span",{class:"pill p-none"},"Descanso");
    return h("button",{class:"item",onclick:()=>abrirDia(e, d.f, d.x)},
      h("div",{class:"main"}, h("div",{class:"name",style:"text-transform:capitalize"}, fmtFechaCorta(d.f)), h("div",{class:"sub"}, r.marcas.length ? `${fmtHora(r.primera?.ts || r.marcas[0].ts)} – ${r.ultimaSalida && !r.sinSalida ? fmtHora(r.ultimaSalida.ts) : "sin salida"} · ${fmtHrs(r.min)} h` : "Sin checadas")), pill);
  }));
  openSheet(f.e.nombre, "Detalle por día", body);
}
function descargarCSV(){
  const R = S.rep; const q = v => `"${String(v ?? "").replace(/"/g,'""')}"`;
  const rows = [["Número","Persona","Puesto","Empresa","Lugar asignado","Pago","Fecha","Entrada","Salida a comer","Regreso de comer","Salida","Horas trabajadas","Horas del horario","Retardo (min)","Regreso tarde de comer (min)","Checadas fuera del lugar","Reporte","Estado","Dónde checó (mapa)"]];
  for (const f of R.filas) for (const d of f.detalle){
    const r = d.r; const lab = esLaborable(parseKey(d.f), f.e); const t = i => r.marcas[i] ? fmtHora(r.marcas[i].ts, r.zona) : "";
    const tieneComida = r.hr && r.hr.comidaSalida;
    const estado = r.marcas.length ? (r.sinSalida ? "Sin salida" : (r.retardoMin||r.comidaTardeMin) ? "Retardo" : "A tiempo") : (lab && d.f < keyOf(new Date()) ? "Falta" : "Descanso");
    rows.push([f.e.numero, f.e.nombre, f.e.puesto, f.e.empresa, lugar(f.e.lugarId)?.nombre||"", f.e.pago==="quincenal"?"Quincenal":"Semanal", d.f, t(0), tieneComida ? t(1) : "", tieneComida ? t(2) : "", r.ultimaSalida && !r.sinSalida ? fmtHora(r.ultimaSalida.ts, r.zona) : "", (r.min/60).toFixed(2), (minEsperados(horarioDe(f.e, parseKey(d.f)))/60).toFixed(2), r.retardoMin||0, r.comidaTardeMin||0, r.fuera, f.e.requiereReporte === false ? "No aplica" : repDe(f.e.id, d.f) ? "Entregado" : (r.marcas.length && d.f < keyOf(new Date()) ? "No entregado" : ""), estado,
      r.marcas.filter(m => m.lat != null).map(m => `${fmtHora(m.ts, r.zona)} ${mapaUrl(m.lat, m.lng)}`).join(" | ")]);
  }
  const blob = new Blob(["﻿" + rows.map(r => r.map(q).join(",")).join("\r\n")], { type:"text/csv;charset=utf-8" });
  const a = document.createElement("a"); a.href = URL.createObjectURL(blob); a.download = `asistencia_${R.pago ? R.pago+"_" : ""}${R.a}_a_${R.b}.csv`;
  document.body.append(a); a.click(); setTimeout(() => { URL.revokeObjectURL(a.href); a.remove(); }, 1000);
}

/* ---------- administración: Personal y lugares ---------- */
function vCatalogo(){
  const root = document.getElementById("v-catalogo");
  const out = [h("div",{class:"eyebrow",style:"margin-top:6px"},"Solo administradores"), h("h2",{},"Personal y lugares"),
    h("div",{class:"chips"},
      h("button",{class:"chip","aria-pressed":String(S.catTab==="empleados"),onclick:()=>{S.catTab="empleados";render();}},`Personal (${S.empleados.length})`),
      h("button",{class:"chip","aria-pressed":String(S.catTab==="lugares"),onclick:()=>{S.catTab="lugares";render();}},`Lugares (${S.lugares.length})`))];
  if (S.catTab === "lugares"){
    out.push(h("button",{class:"btn primary",style:"margin:12px 0;width:100%",onclick:()=>editarLugar(null)},"Agregar lugar"));
    out.push(h("div",{class:"list"}, lugaresActivos().concat(S.lugares.filter(l=>l.activo===false)).map(l => h("button",{class:"item",onclick:()=>editarLugar(l)},
      h("span",{class:"av",style:"background:var(--ink);color:var(--signal)"}, tipoLbl(l.tipo)[0]),
      h("div",{class:"main"}, h("div",{class:"name"}, l.nombre), h("div",{class:"sub",style:"white-space:normal"}, textoHorario(l)), h("div",{class:"sub"}, `${horasSemana(l).toFixed(1).replace(".0","")} h por semana · ${l.lat != null ? `radio ${l.radio} m` : "sin lugar fijo: se guarda dónde checan"}`)),
      l.activo === false ? h("span",{class:"pill p-none"},"Inactivo") : l.lat == null ? h("span",{class:"pill p-out"},"Sin lugar fijo") : h("span",{class:"pill p-in"},"GPS ✓")))));
  } else {
    out.push(h("button",{class:"btn primary",style:"margin:12px 0;width:100%",onclick:()=>editarEmpleado(null),disabled:!S.lugares.length},"Agregar persona"));
    if (!S.empleados.length) out.push(h("div",{class:"card empty"}, h("b",{},"Sin personal"),"Agrega a cada persona con su número y su PIN."));
    else out.push(h("div",{class:"list"}, S.empleados.slice().sort((a,b)=>a.numero-b.numero).map(e => h("button",{class:"item",onclick:()=>editarEmpleado(e)},
      h("span",{class:"av",style:"background:var(--surface-2);color:var(--ink);font-size:15px"}, String(e.numero)),
      h("div",{class:"main"}, h("div",{class:"name"}, e.nombre), h("div",{class:"sub"}, [e.puesto, lugar(e.lugarId)?.nombre, e.pago==="quincenal"?"Quincenal":"Semanal", textoTurnos(e) || null, e.sinExtra ? "Por acuerdo" : null, e.encargado ? "Encargado" : null].filter(Boolean).join(" · "))),
      e.activo === false ? h("span",{class:"pill p-none"},"Baja") : e.bloqueado ? h("span",{class:"pill p-bad"},"Bloqueado") : null))));
  }
  root.replaceChildren(...out);
}
function parseCoords(s){ const m = String(s).match(/(-?\d{1,2}\.\d+)\s*,\s*(-?\d{1,3}\.\d+)/); return m ? { lat:Number(m[1]), lng:Number(m[2]) } : null; }
function editarLugar(l){
  const base = l || {tipo:"obra", ...PLANTILLAS.obra, radio:150, activo:true};
  let close;
  const aplicarPlantilla = t => { const p = PLANTILLAS[t]; if (!p) return; const set = (id,v) => { document.getElementById(id).value = v; }; set("lEnt",p.entrada); set("lCs",p.comidaSalida); set("lCr",p.comidaRegreso); set("lSal",p.salida); set("lSe",p.sabEntrada||"08:00"); set("lSs",p.sabSalida||"13:00"); document.getElementById("lSab").checked = !!p.sabEntrada; set("lTol",p.tolerancia); };
  const verMapa = h("a",{href:"#",target:"_blank",rel:"noopener",class:"small",id:"lMapa"},"Ver en Google Maps");
  const actMapa = () => { const la = val("lLat"), ln = val("lLng"); verMapa.hidden = !(la && ln); verMapa.href = `https://www.google.com/maps?q=${la},${ln}`; };
  const body = h("form",{class:"stack",onsubmit:async ev=>{
    ev.preventDefault();
    const sab = document.getElementById("lSab").checked;
    const movil = document.getElementById("lMovil").checked;
    const lat = movil ? "" : val("lLat").trim(), lng = movil ? "" : val("lLng").trim();
    const d = { nombre:val("lNombre").trim(), tipo:val("lTipo"), entrada:val("lEnt")||null, comida_salida:val("lCs")||null, comida_regreso:val("lCr")||null, salida:val("lSal")||null,
      sab_entrada: sab ? val("lSe")||null : null, sab_salida: sab ? val("lSs")||null : null, tolerancia:Number(val("lTol"))||0, activo:document.getElementById("lAct").checked,
      lat: lat ? Number(lat) : null, lng: lng ? Number(lng) : null, radio_m: Math.max(20, Number(val("lRad"))||150), zona: val("lZona") || ZONA_MZT };
    if (!d.nombre){ toast("Ponle nombre."); return; }
    if (!d.entrada || !d.salida){ toast("Pon la hora de entrada y de salida."); return; }
    if (!!d.comida_salida !== !!d.comida_regreso){ toast("Pon la salida y el regreso de comer, o deja los dos vacíos."); return; }
    if ((lat && isNaN(d.lat)) || (lng && isNaN(d.lng)) || (!!lat !== !!lng)){ toast("Revisa la ubicación."); return; }
    const q = l ? sb.from("lugares").update(d).eq("id", l.id) : sb.from("lugares").insert(d);
    const { error } = await q; if (error){ toast("No se pudo guardar."); return; }
    await cargarCatalogo(); close(); render(); toast("Guardado.");
  }},
    h("label",{},"Nombre", h("input",{type:"text",id:"lNombre",value:base.nombre||"",placeholder:"Ej. Fraccionamiento Génova"})),
    h("label",{},"Tipo", h("select",{id:"lTipo",onchange:ev=>{ if (!l) aplicarPlantilla(ev.target.value); }}, Object.keys(TIPOS).map(t => { const o = h("option",{value:t}, TIPOS[t]); if (t===base.tipo) o.selected = true; return o; }))),
    h("label",{},"Zona horaria del horario", h("select",{id:"lZona"}, Object.keys(ZONAS).map(z => { const o = h("option",{value:z}, ZONAS[z]); if (z===(base.zona||ZONA_MZT)) o.selected = true; return o; }))),
    h("label",{class:"chk"}, h("input",{type:"checkbox",id:"lMovil",checked:!!(l && sinLugarFijo(l)),onchange:ev=>{ document.getElementById("lUbic").hidden = ev.target.checked; }}), "Sin lugar fijo: checan donde estén (obras, citas) y se guarda el punto de cada checada"),
    h("fieldset",{id:"lUbic",hidden:!!(l && sinLugarFijo(l))}, h("legend",{},"Ubicación para el GPS"),
      h("button",{class:"btn",type:"button",onclick:()=>{ toast("Buscando tu ubicación…"); navigator.geolocation.getCurrentPosition(p => { document.getElementById("lLat").value = p.coords.latitude.toFixed(6); document.getElementById("lLng").value = p.coords.longitude.toFixed(6); actMapa(); toast(`Ubicación tomada (±${Math.round(p.coords.accuracy)} m).`); }, () => toast("No se pudo leer tu ubicación."), { enableHighAccuracy:true, timeout:15000 }); }},"Usar mi ubicación actual (párate en el lugar)"),
      h("label",{},"O pega las coordenadas de Google Maps", h("input",{type:"text",id:"lPegar",placeholder:"23.2494, -106.4111",oninput:ev=>{ const c = parseCoords(ev.target.value); if (c){ document.getElementById("lLat").value = c.lat; document.getElementById("lLng").value = c.lng; actMapa(); } }})),
      h("div",{class:"grid2"}, h("label",{},"Latitud", h("input",{type:"text",id:"lLat",inputmode:"decimal",value:base.lat ?? "",oninput:actMapa})), h("label",{},"Longitud", h("input",{type:"text",id:"lLng",inputmode:"decimal",value:base.lng ?? "",oninput:actMapa}))),
      h("label",{},"Radio permitido (metros)", h("input",{type:"number",id:"lRad",min:"20",max:"5000",value:String(base.radio || 150)})),
      verMapa),
    h("fieldset",{}, h("legend",{},"Lunes a viernes"),
      h("div",{class:"grid2"}, h("label",{},"Entrada", h("input",{type:"time",id:"lEnt",value:base.entrada||""})), h("label",{},"Salida a comer", h("input",{type:"time",id:"lCs",value:base.comidaSalida||""}))),
      h("div",{class:"grid2"}, h("label",{},"Regreso de comer", h("input",{type:"time",id:"lCr",value:base.comidaRegreso||""})), h("label",{},"Salida", h("input",{type:"time",id:"lSal",value:base.salida||""})))),
    h("fieldset",{}, h("legend",{},"Sábado"),
      h("label",{class:"chk"}, h("input",{type:"checkbox",id:"lSab",checked:!!(base.sabEntrada && base.sabSalida)}), "Se trabaja el sábado"),
      h("div",{class:"grid2"}, h("label",{},"Entrada", h("input",{type:"time",id:"lSe",value:base.sabEntrada||base.entrada||"08:00"})), h("label",{},"Salida", h("input",{type:"time",id:"lSs",value:base.sabSalida||"13:00"})))),
    h("label",{},"Tolerancia (minutos)", h("input",{type:"number",id:"lTol",min:"0",max:"60",value:String(base.tolerancia ?? 10)})),
    h("label",{class:"chk"}, h("input",{type:"checkbox",id:"lAct",checked:base.activo!==false}), "Activo"),
    h("button",{class:"btn sig",type:"submit"},"Guardar"));
  close = openSheet(l ? l.nombre : "Nuevo lugar", l ? "Editar lugar" : "Al elegir el tipo se llena su horario", body);
  actMapa();
}
function editarEmpleado(e){
  let close;
  const sigNum = Math.max(0, ...S.empleados.map(x => x.numero)) + 1;
  const body = h("form",{class:"stack",onsubmit:async ev=>{
    ev.preventDefault();
    const hpOn = document.getElementById("eHpOn").checked;
    const turnos = []; for (let dia = 0; dia < 7; dia++){ if (document.getElementById("tOn"+dia).checked){ const en = val("tE"+dia), sa = val("tS"+dia); if (!en || !sa){ toast(`Pon la entrada y la salida del ${DIAS[dia]}.`); return; } turnos.push({dia, entrada:en, salida:sa, despues:Number(val("tD"+dia))||0}); } }
    if (hpOn && !turnos.length){ toast("Marca al menos un día de su turno."); return; }
    const pin = val("ePin").trim();
    if (pin && !/^\d{4,6}$/.test(pin)){ toast("El PIN debe ser de 4 a 6 números."); return; }
    if (!e && !pin){ toast("Ponle un PIN para que pueda checar."); return; }
    const d = { numero:Number(val("eNum")), nombre:val("eNombre").trim(), puesto:val("ePuesto").trim(), empresa:val("eEmp"), lugar_id:val("eLug")||null, pago:val("ePago"),
      activo:document.getElementById("eAct").checked, horario_propio:hpOn, turnos: hpOn ? turnos : [], sin_extra:document.getElementById("eSinExtra").checked };
    if (!d.numero || d.numero < 1){ toast("Pon un número de empleado."); return; }
    if (!d.nombre){ toast("Escribe el nombre."); return; }
    if (!d.lugar_id){ toast("Elige dónde trabaja."); return; }
    const res = e ? await sb.from("empleados").update(d).eq("id", e.id).select("id").single() : await sb.from("empleados").insert(d).select("id").single();
    if (res.error){ toast(/duplicate|unique/i.test(res.error.message) ? "Ese número de empleado ya existe." : "No se pudo guardar."); return; }
    if (pin){ const p = await sb.rpc("fijar_pin", { p_empleado: res.data.id, p_pin: pin }); if (p.error){ toast("Se guardó, pero el PIN no. Intenta de nuevo."); } }
    await cargarCatalogo(); close(); render(); toast(pin ? `Guardado. Su PIN: ${pin}` : "Guardado.");
  }},
    h("div",{class:"grid2"},
      h("label",{},"Número de empleado", h("input",{type:"number",id:"eNum",min:"1",value:String(e?.numero ?? sigNum)})),
      h("label",{}, e ? "PIN nuevo (opcional)" : "PIN", h("input",{type:"text",id:"ePin",inputmode:"numeric",maxlength:"6",placeholder: e ? "Déjalo vacío" : "4 dígitos",value: e ? "" : String(Math.floor(1000 + Math.random()*9000))}))),
    e?.bloqueado ? h("div",{class:"banner bad"},"Está bloqueado por intentos fallidos. Ponle un PIN nuevo para desbloquearlo.") : null,
    h("label",{},"Nombre completo", h("input",{type:"text",id:"eNombre",value:e?.nombre||""})),
    h("label",{},"Puesto", h("input",{type:"text",id:"ePuesto",value:e?.puesto||"",placeholder:"Ej. Oficial albañil, soldador, auxiliar"})),
    h("label",{},"Empresa", h("select",{id:"eEmp"}, EMPRESAS.map(x => { const o = h("option",{value:x}, x); if (x===(e?.empresa||EMPRESAS[2])) o.selected = true; return o; }))),
    h("label",{},"Trabaja en", h("select",{id:"eLug"}, h("option",{value:""},"Elige"), lugaresActivos().map(l => { const o = h("option",{value:l.id}, `${tipoLbl(l.tipo)} · ${l.nombre}`); if (l.id===e?.lugarId) o.selected = true; return o; }))),
    h("label",{},"Se le paga", h("select",{id:"ePago"}, [["semanal","Por semana"],["quincenal","Por quincena"]].map(([v,t]) => { const o = h("option",{value:v}, t); if (v===(e?.pago||"semanal")) o.selected = true; return o; }))),
    h("p",{class:"small muted",style:"margin:0"}, e?.encargado ? "Es encargado: puede checar a otras personas." : "Todos suben su reporte diario en PDF o con foto. Quién es encargado lo define la dirección."),
    h("fieldset",{}, h("legend",{},"Horario"),
      h("label",{class:"chk"}, h("input",{type:"checkbox",id:"eHpOn",checked:!!e?.horarioPropio,onchange:ev=>{ document.getElementById("eHpBox").hidden = !ev.target.checked; }}), "Tiene horario propio (velador u otro turno)"),
      h("div",{id:"eHpBox",class:"stack",hidden:!e?.horarioPropio},
        h("div",{class:"row"}, h("span",{class:"small muted"},"Llenar con:"), Object.values(PRESETS).map(pr => h("button",{class:"chip",type:"button",onclick:()=>{ for (let dia=0; dia<7; dia++){ const t = pr.turnos.find(x=>x.dia===dia); document.getElementById("tOn"+dia).checked = !!t; if (t){ document.getElementById("tE"+dia).value = t.entrada; document.getElementById("tS"+dia).value = t.salida; document.getElementById("tD"+dia).value = String(t.despues); } } document.getElementById("eSinExtra").checked = true; }}, pr.nombre))),
        [1,2,3,4,5,6,0].map(dia => { const t = (e?.turnos||[]).find(x => x.dia === dia);
          return h("div",{style:"display:grid;grid-template-columns:62px 1fr 1fr 1fr;gap:6px;align-items:center"},
            h("label",{class:"chk",style:"gap:6px"}, h("input",{type:"checkbox",id:"tOn"+dia,checked:!!t}), DIAS_CORTOS[dia]),
            h("input",{type:"time",id:"tE"+dia,value:t?.entrada||"","aria-label":`Entrada ${DIAS[dia]}`}),
            h("input",{type:"time",id:"tS"+dia,value:t?.salida||"","aria-label":`Salida ${DIAS[dia]}`}),
            h("select",{id:"tD"+dia,"aria-label":`Día de salida ${DIAS[dia]}`,style:"padding:11px 6px;font-size:14px"}, [["0","mismo día"],["1","día sig."],["2","2 días"]].map(([v,tx]) => { const o = h("option",{value:v}, tx); if (String(t?.despues||0)===v) o.selected = true; return o; }))); }),
        h("p",{class:"small muted",style:"margin:0"},"Marca el día en que ENTRA. Si sale al día siguiente o dos días después, elígelo en la última columna.")),
      h("label",{class:"chk"}, h("input",{type:"checkbox",id:"eSinExtra",checked:!!e?.sinExtra}), "Sueldo por acuerdo (no se cuentan horas extra)"),
      h("p",{class:"small muted",style:"margin:0"},"Si no tiene horario propio, usa el del lugar donde trabaja.")),
    h("label",{class:"chk"}, h("input",{type:"checkbox",id:"eAct",checked:e ? e.activo!==false : true}), "Activo (desmarca si se dio de baja)"),
    h("button",{class:"btn sig",type:"submit"},"Guardar"));
  close = openSheet(e ? e.nombre : "Nueva persona", e ? `Empleado ${e.numero}` : "Alta de personal", body);
}

/* ---------- shell ---------- */
function goTab(t){ S.tab = t; render(); window.scrollTo(0,0); if (t==="reporte" && !S.rep.filas && !S.rep.cargando) cargarReporte(); }
document.getElementById("tabs").addEventListener("click", ev => { const b = ev.target.closest("button[data-tab]"); if (!b) return; if (b.dataset.tab === "salir") salir(); else goTab(b.dataset.tab); });
function render(){
  const vistas = { login:!S.modo, checar:S.modo==="trabajador", hoy:S.modo==="admin" && S.tab==="hoy", reporte:S.modo==="admin" && S.tab==="reporte", catalogo:S.modo==="admin" && S.tab==="catalogo" };
  for (const [k, on] of Object.entries(vistas)) document.getElementById("v-"+k).hidden = !on;
  document.getElementById("tabbar").hidden = S.modo !== "admin";
  document.body.classList.toggle("con-tabs", S.modo === "admin");
  document.querySelectorAll("#tabs button[data-tab]").forEach(b => b.setAttribute("aria-selected", String(b.dataset.tab===S.tab)));
  if (S.modo !== "trabajador") pararGPS();
  if (!S.modo) vLogin(); else if (S.modo === "trabajador") vChecar(); else if (S.tab === "hoy") vHoy(); else if (S.tab === "reporte") vReporte(); else vCatalogo();
}
setInterval(() => { if (S.modo === "trabajador" && !S.saving && !document.getElementById("sheetRoot").childElementCount) render(); }, 60000);

(async () => {
  render();
  if (!sb){ setDot("bad"); return; }
  setDot("warn");
  const { data } = await sb.auth.getSession();
  if (data && data.session){ await entrarAdmin(); if (S.modo) return; }
  const cred = lsGet(LS_CRED);
  if (cred && cred.numero && cred.pin){ if (await entrarTrabajador(cred.numero, cred.pin, true)){ render(); return; } }
  setDot("ok"); render();
})();
})();
