<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#143d30">
<meta name="description" content="University of Misan, College of Engineering, Petroleum Engineering — First Grade General Geology Term Project Registration.">
<title>General Geology — University of Misan</title>
<link rel="preload" href="https://misan-structural-geology-drfkjabbar-7707.vercel.app/assets/university-misan-logo.png" as="image" type="image/png">
<link rel="preload" href="https://misan-structural-geology-drfkjabbar-7707.vercel.app/assets/college-engineering-logo.png" as="image" type="image/png">
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Arabic:wght@400;500;600;700&display=swap');
:root{--forest:#123c2f;--pine:#19523e;--gold:#f5e4a6;--gold-dark:#d7b86a;--ground:#f3f6f1;--ink:#173a2b;--line:#dce6dc;--muted:#66766d;--danger:#a34b36}
*{box-sizing:border-box}
html{scroll-behavior:auto}
body{margin:0;background:var(--ground);color:var(--ink);font:14px/1.55 Inter,'Noto Sans Arabic',Tahoma,Arial,sans-serif}
.skip{position:absolute;top:-120px;left:12px;padding:9px 14px;background:#fff;color:#123b2f;z-index:500;border-radius:6px;text-decoration:none;font-weight:700}
.skip:focus{top:10px}

/* Sticky Portal Shell */
.site-shell{position:sticky;top:0;z-index:200;background:var(--forest);box-shadow:0 4px 16px #0003}
.identity{max-width:1430px;margin:auto;display:grid;grid-template-columns:130px minmax(0,1fr) 130px;gap:17px;align-items:center;min-height:141px;padding:9px 23px}
.logo-holder{width:122px;height:122px;display:flex;align-items:center;justify-content:center;overflow:hidden;padding:0;border-radius:16px;background:#fff;border:2px solid #e7ebd8;box-shadow:0 2px 12px #0004;position:relative}
.logo-holder.college{border-radius:50%}
.logo-holder img{display:block;width:100%;height:100%;max-width:100%;max-height:100%;object-fit:contain;opacity:1;visibility:visible;transform-origin:50% 50%}
.logo-holder.university img{transform:scale(1.36)}
.logo-holder.college img{transform:scale(1.035)}
.logo-fallback{display:none;width:100%;height:100%;align-items:center;justify-content:center;padding:4px;background:#fff}
.logo-fallback svg{width:100%;height:100%;display:block}
.branding{text-align:center;color:#fff;line-height:1.28;min-width:0}
.branding .university{display:block;font-size:clamp(19px,2.3vw,27px);font-weight:850;letter-spacing:.038em}
.branding .college{display:block;font-size:clamp(13px,1.6vw,18px);font-weight:700;color:#e5eddf;margin-top:3px}
.branding .department{display:block;font-size:clamp(12px,1.25vw,15px);font-weight:650;color:#dbe7dc;margin-top:2px}
.branding .course{display:block;font-size:clamp(15px,1.8vw,21px);font-weight:800;color:var(--gold);margin-top:2px}

/* Geological Banner */
.geo-banner{height:59px;position:relative;overflow:hidden;background:#36483c}
.geo-banner img{display:block;object-fit:cover;object-position:center 46%;width:100%;height:100%;filter:saturate(.85)}
.geo-banner:after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,#09291ddd 0%,#12362758 40%,#09291ddd 100%)}
.geo-label{position:absolute;inset:0;z-index:1;color:#fff;display:flex;align-items:center;justify-content:center;text-align:center;gap:13px;padding:6px 12px;text-shadow:0 2px 7px #000b;font-size:12px;letter-spacing:.09em;font-weight:750;text-transform:uppercase}
.geo-label .bar{background:var(--gold);width:25px;height:2px;flex-shrink:0;opacity:.85}

.course-banner{padding:9px 16px;text-align:center;background:#e7efe8;border-bottom:1px solid #d5e5d8;color:#275842;font-size:12px;font-weight:500}

/* Main Content Area */
main{max-width:1050px;margin:24px auto;padding:0 18px 40px;min-height:58vh}

.section-head{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;flex-wrap:wrap;margin-bottom:18px}
.section-head h2{font-size:22px;margin:0;color:var(--forest)}
.section-head p{margin:3px 0 0;color:var(--muted);font-size:14px}
.head-btn{display:inline-flex;align-items:center;gap:6px;padding:9px 14px;border-radius:8px;border:1px solid #bfd0c3;background:#fff;color:var(--forest);font:700 13px/1 Inter,Arial,sans-serif;cursor:pointer;transition:background .15s}
.head-btn:hover{background:#edf3ec}
.head-btn svg{width:15px;height:15px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}

.num{flex:0 0 34px;height:34px;border-radius:9px;background:#edf3ec;color:var(--pine);display:grid;place-items:center;font-weight:700;font-size:14px}

/* Registration Section Styles */
#status{font-size:13px;color:var(--muted);margin:8px 0 16px}
.notice{padding:12px 15px;border-radius:10px;background:#fff8e7;border:1px solid #e8d59c;margin-bottom:16px;font-size:13.5px}
.topic{background:#fff;border:1px solid var(--line);border-radius:13px;margin:0 0 14px;overflow:hidden;box-shadow:0 3px 12px #173a2b0b;transition:box-shadow .35s ease,border-color .35s ease}
.topic.highlight-glow{border-color:var(--gold-dark);box-shadow:0 0 0 4px rgba(215,184,106,.38),0 6px 20px rgba(18,60,47,.12)}
.topic-top{display:flex;gap:14px;align-items:flex-start;padding:17px 19px 12px}
.topic h3{font-size:17px;margin:1px 0 4px}
.count{font-size:12px;color:var(--muted)}
.topic-body{padding:0 19px 17px 67px}
.people{margin:4px 0 12px;padding-left:18px;color:#42574a;font-size:13.5px}
.people li{margin:3px 0}
.closed{color:var(--danger);font-size:12px;font-weight:700}
.formrow{display:grid;grid-template-columns:2fr 1fr 1.5fr auto;gap:8px}
.formrow input{min-width:0;padding:10px 11px;border:1px solid #cbd8ce;border-radius:8px;font:inherit}
.formrow button{border:0;border-radius:8px;background:var(--pine);color:#fff;padding:10px 16px;font-weight:700;cursor:pointer;transition:background .15s}
.formrow button:hover:not(:disabled){background:var(--forest)}
.formrow button:disabled{opacity:.45;cursor:not-allowed}
.empty{padding:25px;background:#fff;border:1px dashed #b9c9bd;border-radius:12px;text-align:center;color:var(--muted)}

/* Action Bar Beneath Each Group / Card */
.topic-actions{display:flex;align-items:center;gap:8px;flex-wrap:wrap;padding:10px 19px 10px 67px;border-top:1px solid var(--line);background:#fafcf9}
.act-btn{display:inline-flex;align-items:center;gap:6px;padding:7px 12px;border-radius:8px;border:1px solid var(--line);background:#fff;color:var(--forest);font:600 13px/1 Inter,Arial,sans-serif;cursor:pointer;transition:background .15s,border-color .15s,color .15s}
.act-btn:hover{background:#edf3ec;border-color:#bfd0c3;color:var(--pine)}
.act-btn:active{transform:translateY(1px)}
.act-btn svg{width:14px;height:14px;flex:0 0 14px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}

/* Modals */
.modal-backdrop{position:fixed;inset:0;background:rgba(18,60,47,.48);backdrop-filter:blur(2px);display:none;align-items:center;justify-content:center;padding:16px;z-index:1000}
.modal-backdrop.open{display:flex}
.modal{width:100%;max-width:640px;max-height:90vh;display:flex;flex-direction:column;background:#fff;border:1px solid var(--line);border-radius:14px;box-shadow:0 18px 48px rgba(18,60,47,.22);overflow:hidden}
.modal-head{display:flex;align-items:flex-start;justify-content:space-between;gap:12px;padding:16px 20px;background:var(--forest);color:#fff;border-bottom:3px solid var(--gold-dark)}
.modal-head h3{margin:0;font-size:17px;line-height:1.3}
.modal-head .modal-sub{font-size:12px;color:#dce8e0;margin-top:3px}
.modal-close{background:rgba(255,255,255,.12);border:0;color:#fff;width:30px;height:30px;border-radius:8px;cursor:pointer;font-size:18px;line-height:1;display:grid;place-items:center;flex:0 0 30px}
.modal-close:hover{background:rgba(255,255,255,.22)}
.modal-body{padding:18px 20px;overflow-y:auto}
.modal-feedback{padding:10px 12px;border-radius:8px;font-size:13px;margin-bottom:14px;display:none}
.modal-feedback.error{display:block;background:#fdf2f0;border:1px solid #ecc6be;color:var(--danger)}
.modal-feedback.success{display:block;background:#eef7f1;border:1px solid #c3dfc9;color:var(--pine)}

/* Edit Modal Rows */
.edit-card{border:1px solid var(--line);border-radius:10px;padding:12px;margin-bottom:10px;background:#fafcf9}
.edit-card:last-child{margin-bottom:0}
.edit-grid{display:grid;grid-template-columns:1.5fr 1fr 1.3fr;gap:8px;margin-bottom:10px}
.edit-field label{display:block;font-size:11px;font-weight:700;color:var(--muted);margin-bottom:4px;text-transform:uppercase;letter-spacing:.04em}
.edit-field input{width:100%;min-width:0;padding:8px 10px;border:1px solid #cbd8ce;border-radius:7px;font:13px/1.4 Inter,Arial,sans-serif;background:#fff;color:var(--ink)}
.edit-row-actions{display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap}
.edit-row-meta{font-size:11px;color:var(--muted)}
.edit-row-btns{display:flex;align-items:center;gap:8px}
.btn-save{border:0;border-radius:7px;background:var(--pine);color:#fff;padding:7px 14px;font:700 12px/1 Inter,Arial,sans-serif;cursor:pointer}
.btn-save:hover{background:var(--forest)}
.btn-save:disabled{opacity:.5;cursor:not-allowed}
.btn-remove{border:1px solid #e4c1b9;border-radius:7px;background:#fff;color:var(--danger);padding:7px 12px;font:700 12px/1 Inter,Arial,sans-serif;cursor:pointer}
.btn-remove:hover{background:#fdf2f0}
.btn-remove.confirming{background:var(--danger);border-color:var(--danger);color:#fff}
.btn-cancel-remove{border:1px solid var(--line);border-radius:7px;background:#fff;color:var(--muted);padding:7px 10px;font:600 12px/1 Inter,Arial,sans-serif;cursor:pointer}
.edit-empty{padding:20px;text-align:center;color:var(--muted);background:#fafcf9;border:1px dashed #c8d6cb;border-radius:10px;font-size:14px}

/* Share Modal */
.share-preview{width:100%;min-height:175px;padding:12px;border:1px solid #cbd8ce;border-radius:9px;background:#fafcf9;color:var(--ink);font:13px/1.55 Inter,Arial,sans-serif;resize:vertical;margin-bottom:14px}
.share-actions{display:flex;flex-wrap:wrap;gap:8px}
.share-btn{display:inline-flex;align-items:center;gap:6px;padding:9px 13px;border-radius:8px;border:1px solid var(--line);background:#fff;color:var(--forest);font:700 13px/1 Inter,Arial,sans-serif;text-decoration:none;cursor:pointer;transition:background .15s,border-color .15s}
.share-btn:hover{background:#edf3ec;border-color:#bfd0c3}
.share-btn.primary{background:var(--pine);border-color:var(--pine);color:#fff}
.share-btn.primary:hover{background:var(--forest)}
.share-btn svg{width:14px;height:14px;flex:0 0 14px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}

/* Footer */
footer{padding:18px 12px 26px;text-align:center;color:#637d6b;font-size:12px;border-top:1px solid #e1e9e2;margin-top:20px}
footer a{color:#355a46;text-decoration:none;margin:0 6px;font-weight:650;cursor:pointer}
footer a:hover{text-decoration:underline}

/* Toast Notification */
#toast{position:fixed;bottom:20px;right:20px;z-index:1100;background:var(--forest);color:#fff;padding:11px 16px;border-radius:10px;border-left:4px solid var(--gold-dark);box-shadow:0 8px 24px rgba(18,60,47,.25);font-size:13px;font-weight:600;max-width:340px;opacity:0;transform:translateY(10px);pointer-events:none;transition:opacity .2s ease,transform .2s ease}
#toast.show{opacity:1;transform:translateY(0)}
#toast.error{background:var(--danger);border-left-color:#fff}

/* Printable Sheet (Hidden on Screen) */
#print-sheet{display:none}

@media(max-width:850px){
  .identity{grid-template-columns:92px minmax(0,1fr) 92px;min-height:110px;gap:10px;padding:9px 11px}
  .logo-holder{width:88px;height:88px;border-radius:12px}
  .geo-banner{height:48px}
  .geo-label{font-size:10px;letter-spacing:.035em}
}
@media(max-width:700px){
  .formrow{grid-template-columns:1fr 1fr}
  .formrow input:first-child{grid-column:1/-1}
  .formrow button{grid-column:1/-1}
  .topic-body,.topic-actions{padding-left:19px}
  .edit-grid{grid-template-columns:1fr}
}
@media(max-width:490px){
  .identity{grid-template-columns:64px minmax(0,1fr) 64px;gap:6px;min-height:94px;padding:7px 7px}
  .logo-holder{width:62px;height:62px;border-width:1px}
  .branding .university{font-size:14px;letter-spacing:0}
  .branding .college{font-size:11px}
  .branding .department{font-size:10px}
  .branding .course{font-size:13px}
  .geo-banner{height:38px}
  .geo-label{font-size:10px}
  .geo-label .bar{width:15px}
}

/* Clean A4 Print Layout */
@media print{
  @page{size:A4;margin:16mm}
  body{background:#fff!important;color:#111!important;font:11.5pt/1.45 Inter,Arial,sans-serif}
  .site-shell,.course-banner,main,footer,.modal-backdrop,#toast,.skip{display:none!important}
  #print-sheet{display:block!important;color:#111}
  .ps-header{display:grid;grid-template-columns:64px 1fr 64px;align-items:center;gap:12px;border-bottom:2px solid #123c2f;padding-bottom:10px;margin-bottom:16px;text-align:center}
  .ps-logo{width:62px;height:62px;object-fit:contain;display:block;margin:auto}
  .ps-univ{font-size:10pt;text-transform:uppercase;letter-spacing:.08em;color:#19523e;font-weight:700}
  .ps-course{font-size:17pt;font-weight:700;color:#123c2f;margin:3px 0 2px}
  .ps-sub{font-size:10.5pt;color:#444}
  .ps-block{page-break-inside:avoid;margin-bottom:18px}
  .ps-meta{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;background:#f4f6f1;border:1px solid #dce6dc;border-radius:6px;padding:9px 12px;margin-bottom:10px;font-size:10.5pt}
  .ps-meta strong{color:#123c2f}
  .ps-table{width:100%;border-collapse:collapse;margin-bottom:12px;font-size:10pt}
  .ps-table th,.ps-table td{border:1px solid #b9c9bd;padding:7px 9px;text-align:left;vertical-align:top}
  .ps-table th{background:#edf3ec;color:#123c2f;font-weight:700}
  .ps-empty{padding:12px;border:1px dashed #b9c9bd;text-align:center;color:#555;margin-bottom:12px;font-size:10pt}
  .ps-footer{display:flex;justify-content:space-between;gap:12px;border-top:1px solid #ccc;padding-top:10px;margin-top:18px;font-size:9.5pt;color:#555}
}
</style>
<script>
function handleLogoError(img){
  const list = (img.dataset.fallbacks || "").split(",").filter(Boolean);
  if(list.length){
    const next = list.shift();
    img.dataset.fallbacks = list.join(",");
    img.src = next;
  } else {
    img.onerror = null;
    img.style.display = "none";
    if(img.nextElementSibling) img.nextElementSibling.style.display = "flex";
  }
}
</script>
</head>
<body>
<a class="skip" href="#main-content">Skip to course content</a>

<div class="site-shell">
  <header class="identity" aria-label="University and course information">
    <div class="logo-holder university">
      <img src="https://misan-structural-geology-drfkjabbar-7707.vercel.app/assets/university-misan-logo.png" data-fallbacks="/assets/university-misan-logo.png,./university-misan-logo.png" alt="University of Misan green shield logo" width="122" height="122" fetchpriority="high" decoding="async" onerror="handleLogoError(this)">
      <div class="logo-fallback" aria-hidden="true">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <rect width="120" height="120" fill="#ffffff"/>
          <!-- Outer Green Shield -->
          <path d="M23 16 Q60 28 97 16 L97 60 Q97 93 60 110 Q23 93 23 60 Z" fill="#ffffff" stroke="#4d8b55" stroke-width="4.2" stroke-linejoin="round"/>
          <!-- Top Green Arch & Atom Emblem -->
          <path d="M23 16 Q60 28 97 16 L93 24 Q60 35 23 27 Z" fill="#4d8b55"/>
          <path d="M23 29 Q60 39 95 25" fill="none" stroke="#ffffff" stroke-width="2.2"/>
          <g transform="translate(33,22)" stroke="#ffffff" fill="none" stroke-width="1">
            <ellipse rx="7.5" ry="3" transform="rotate(30)"/>
            <ellipse rx="7.5" ry="3" transform="rotate(-30)"/>
            <ellipse rx="7.5" ry="3" transform="rotate(90)"/>
            <circle r="1.9" fill="#ffffff" stroke="none"/>
          </g>
          <!-- Center Circular Calligraphic Seal -->
          <g transform="translate(60,47)">
            <circle r="16.5" fill="#f7faf7" stroke="#367141" stroke-width="1.4" stroke-dasharray="3.2 1.8"/>
            <path d="M-11 -4 C-8 -12, 8 -12, 11 -4 C13 4, 6 12, 0 11 C-7 11, -13 4, -11 -4 Z" fill="none" stroke="#2f6a3b" stroke-width="1.6"/>
            <path d="M-8 2 Q-2 -9 4 0 T10 -3 M-6 -5 Q0 5 7 -4 M-5 6 Q1 1 8 6 M-2 -10 L-2 8 M3 -9 L3 7" fill="none" stroke="#2f6a3b" stroke-width="1.45" stroke-linecap="round"/>
          </g>
          <!-- Open Book Ribbon (Grey & Green Layers) -->
          <path d="M18 58 Q40 58 60 68 Q80 58 102 58 L99 65 Q79 64 60 73 Q41 64 21 65 Z" fill="#b8beb9"/>
          <path d="M24 65 Q42 65 60 74 Q78 65 96 65 L94 71 Q78 70 60 78 Q42 70 26 71 Z" fill="#4d8b55"/>
          <!-- University Titles & Founding Year -->
          <text x="60" y="84" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2f6a3b" font-family="Noto Sans Arabic,Tahoma,sans-serif">جامعة</text>
          <text x="60" y="94.5" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2f6a3b" font-family="Noto Sans Arabic,Tahoma,sans-serif">ميســــان</text>
          <text x="60" y="101.5" text-anchor="middle" font-size="5.9" font-weight="700" fill="#2f6a3b" font-family="Inter,Arial,sans-serif">University of Misan</text>
          <text x="60" y="108" text-anchor="middle" font-size="6.4" font-weight="800" fill="#2f6a3b" font-family="Inter,Arial,sans-serif">2007</text>
        </svg>
      </div>
    </div>
    <div class="branding">
      <span class="university">UNIVERSITY OF MISAN</span>
      <span class="college">College of Engineering</span>
      <span class="department">Petroleum Engineering · First Grade</span>
      <span class="course">General Geology</span>
    </div>
    <div class="logo-holder college">
      <img src="https://misan-structural-geology-drfkjabbar-7707.vercel.app/assets/college-engineering-logo.png" data-fallbacks="/assets/college-engineering-logo.png,./college-engineering-logo.png" alt="College of Engineering gold circular logo" width="122" height="122" fetchpriority="high" decoding="async" onerror="handleLogoError(this)">
      <div class="logo-fallback" aria-hidden="true">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <radialGradient id="eng-gold" cx="50%" cy="50%" r="52%">
              <stop offset="0%" stop-color="#fffde0"/>
              <stop offset="72%" stop-color="#fff380"/>
              <stop offset="100%" stop-color="#f7dc59"/>
            </radialGradient>
            <path id="eng-top-arc" d="M 19,60 A 41,41 0 0,1 101,60"/>
          </defs>
          <!-- Outer Brown/Gold Ring -->
          <circle cx="60" cy="60" r="57" fill="#c8822b" stroke="#8f5314" stroke-width="2"/>
          <circle cx="60" cy="60" r="51" fill="url(#eng-gold)" stroke="#9e621c" stroke-width="1.5"/>
          <!-- Inner Gear Wheel -->
          <circle cx="60" cy="60" r="43" fill="none" stroke="#c58425" stroke-width="4.5" stroke-dasharray="5.5 4.2"/>
          <circle cx="60" cy="60" r="39.5" fill="none" stroke="#c58425" stroke-width="1.1"/>
          <!-- Top Curved English Title -->
          <text font-size="7.4" font-weight="800" fill="#2c55a8" font-family="Inter,Arial,sans-serif" letter-spacing="0.4">
            <textPath href="#eng-top-arc" startOffset="50%" text-anchor="middle">Engineering College</textPath>
          </text>
          <!-- Arabic College Title -->
          <text x="60" y="34.5" text-anchor="middle" font-size="10.5" font-weight="800" fill="#2c55a8" font-family="Noto Sans Arabic,Tahoma,sans-serif">كلية الهندسة</text>
          <!-- Central Arched Portal & Sun Rays -->
          <rect x="41" y="39" width="38" height="41" rx="1.5" fill="#e5972a" stroke="#b96d16" stroke-width="1.3"/>
          <path d="M46 80 L46 58 A14 14 0 0 1 74 58 L74 80 Z" fill="#fffbe0" stroke="#c77a1c" stroke-width="1"/>
          <g stroke="#e0a938" stroke-width="0.7" opacity="0.75">
            <line x1="60" y1="60" x2="47" y2="52"/><line x1="60" y1="60" x2="73" y2="52"/>
            <line x1="60" y1="60" x2="47" y2="66"/><line x1="60" y1="60" x2="73" y2="66"/>
            <line x1="60" y1="60" x2="60" y2="45"/><line x1="60" y1="60" x2="51" y2="75"/><line x1="60" y1="60" x2="69" y2="75"/>
          </g>
          <!-- Engineering Gear & Compass Centerpiece -->
          <circle cx="60" cy="59" r="7.5" fill="#fff7b8" stroke="#c99325" stroke-width="1.6" stroke-dasharray="2.5 1.5"/>
          <path d="M56 63 L63 54 M57 56 L64 62" stroke="#477a27" stroke-width="1.8" stroke-linecap="round"/>
          <!-- Open Book at Arch Base -->
          <path d="M46 77 Q53 73 60 77 Q67 73 74 77 L74 80 L46 80 Z" fill="#ffffff" stroke="#c77a1c" stroke-width="1"/>
          <!-- Years -->
          <text x="29" y="63" text-anchor="middle" font-size="7.6" font-weight="800" fill="#2c55a8" font-family="Inter,Arial,sans-serif">2012</text>
          <text x="91" y="63" text-anchor="middle" font-size="7.6" font-weight="800" fill="#2c55a8" font-family="Inter,Arial,sans-serif">1432</text>
          <!-- Bottom Horizontal Divider & University Name -->
          <line x1="20" y1="81" x2="100" y2="81" stroke="#b9751d" stroke-width="1.2"/>
          <text x="60" y="92.5" text-anchor="middle" font-size="9.5" font-weight="800" fill="#2c55a8" font-family="Noto Sans Arabic,Tahoma,sans-serif">جامعة ميسان</text>
          <text x="60" y="102" text-anchor="middle" font-size="7.4" font-weight="800" fill="#2c55a8" font-family="Inter,Arial,sans-serif">Misan University</text>
        </svg>
      </div>
    </div>
  </header>

  <div class="geo-banner" aria-label="General geology rock strata photograph">
    <img src="https://upload.wikimedia.org/wikipedia/commons/2/28/Sevehah_Cliff.jpg" alt="Layered geological rock strata" loading="eager" onerror="this.style.display='none'">
    <div class="geo-label"><span class="bar"></span>Minerals · Rocks · Earth Processes<span class="bar"></span></div>
  </div>
</div>

<div id="subtitle" class="course-banner" aria-live="polite">Term Project Registration — select a First Grade General Geology topic, register, edit, print or share your group.</div>

<main id="main-content">
  <!-- Term Project Registration (Live Supabase First Grade Topics) -->
  <section id="panel-registration" aria-labelledby="h-registration">
    <div class="section-head">
      <div>
        <h2 id="h-registration">Term Project Registration</h2>
        <p>Select a First Grade General Geology project topic and register your group members.</p>
      </div>
      <button type="button" class="head-btn" id="btn-print-all">
        <svg viewBox="0 0 24 24"><polyline points="6 9 6 2 18 2 18 9"/><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/><rect x="6" y="14" width="12" height="8"/></svg>
        Print All Groups (PDF)
      </button>
    </div>
    <div id="notice" class="notice" hidden></div>
    <div id="status">Loading First Grade project topics and registrations…</div>
    <div id="topics"></div>
  </section>
</main>

<footer>
  General Geology · First Grade · Course Instructor: Dr. Fadhil K. Jabbar
  <div style="margin-top:6px">
    <a id="footer-group-pdfs" href="#registration">Term Project Group PDFs</a>
  </div>
</footer>

<!-- Edit Group Modal -->
<div id="edit-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="edit-modal-title">
  <div class="modal">
    <div class="modal-head">
      <div>
        <h3 id="edit-modal-title">Edit Group Members</h3>
        <div id="edit-modal-sub" class="modal-sub"></div>
      </div>
      <button type="button" class="modal-close" data-close-modal="edit-modal" aria-label="Close">&times;</button>
    </div>
    <div class="modal-body">
      <div id="edit-feedback" class="modal-feedback"></div>
      <div id="edit-list"></div>
    </div>
  </div>
</div>

<!-- Share Group / Resource Modal -->
<div id="share-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="share-modal-title">
  <div class="modal">
    <div class="modal-head">
      <div>
        <h3 id="share-modal-title">Share</h3>
        <div id="share-modal-sub" class="modal-sub"></div>
      </div>
      <button type="button" class="modal-close" data-close-modal="share-modal" aria-label="Close">&times;</button>
    </div>
    <div class="modal-body">
      <textarea id="share-preview" class="share-preview" readonly></textarea>
      <div class="share-actions">
        <button type="button" class="share-btn primary" id="btn-copy-summary">
          <svg viewBox="0 0 24 24"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
          Copy Summary
        </button>
        <button type="button" class="share-btn" id="btn-copy-link">
          <svg viewBox="0 0 24 24"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/></svg>
          Copy Link
        </button>
        <a id="btn-share-wa" class="share-btn" target="_blank" rel="noopener noreferrer">
          <svg viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
          WhatsApp
        </a>
        <a id="btn-share-tg" class="share-btn" target="_blank" rel="noopener noreferrer">
          <svg viewBox="0 0 24 24"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
          Telegram
        </a>
        <button type="button" class="share-btn" id="btn-share-native" hidden>
          <svg viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
          More
        </button>
      </div>
    </div>
  </div>
</div>

<!-- Hidden Printable A4 Sheet -->
<div id="print-sheet" aria-hidden="true"></div>

<!-- Toast Notification -->
<div id="toast" role="status" aria-live="polite"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const db = supabase.createClient(
  "https://eiugjmthyggmqnkdlhku.supabase.co",
  "sb_publishable_xNJUb0NggfPR74ksk3W-KA_8XnUEDO2"
);
const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
const $ = id => document.getElementById(id);

let topics = [], registrations = [], settings = { registration_enabled: true };
let activeEditTopicId = null, activeSharePayload = null, hasScrolledToHash = false, toastTimer = null;

/* Utility Helpers */
function baghdad(v){
  return new Intl.DateTimeFormat("en-GB", { timeZone: "Asia/Baghdad", dateStyle: "medium", timeStyle: "short" }).format(new Date(v));
}

function currentState(){
  const now = Date.now();
  if(settings.registration_enabled === false) return "Registration is currently paused by the instructor.";
  if(settings.registration_opens_at && now < new Date(settings.registration_opens_at).getTime()) return "Registration opens on " + baghdad(settings.registration_opens_at) + " (Iraq time).";
  if(settings.registration_closes_at && now >= new Date(settings.registration_closes_at).getTime()) return "The registration deadline has passed.";
  return "";
}

function showToast(message, isError = false){
  const el = $("toast");
  el.textContent = message;
  el.classList.toggle("error", isError);
  el.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove("show"), 3200);
}

async function copyText(text, successMsg){
  try{
    if(navigator.clipboard && window.isSecureContext){
      await navigator.clipboard.writeText(text);
    } else {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.opacity = "0";
      document.body.appendChild(ta);
      ta.select();
      document.execCommand("copy");
      document.body.removeChild(ta);
    }
    showToast(successMsg);
  }catch(_){
    showToast("Unable to copy to clipboard.", true);
  }
}

function getTopicInfo(topicId){
  const idx = topics.findIndex(t => String(t.id) === String(topicId));
  if(idx === -1) return null;
  const topic = topics[idx];
  const people = registrations.filter(r => String(r.topic_id) === String(topic.id));
  return { topic, number: idx + 1, people };
}

function scrollToHashTopic(){
  const hash = window.location.hash;
  if(!hash || !hash.startsWith("#topic-")) return;
  const el = document.getElementById(hash.slice(1));
  if(!el) return;
  el.scrollIntoView({ behavior: "smooth", block: "center" });
  el.classList.remove("highlight-glow");
  void el.offsetWidth;
  el.classList.add("highlight-glow");
  setTimeout(() => el.classList.remove("highlight-glow"), 2800);
}

/* Load First Grade Supabase Data */
async function load(){
  const [t, r, s] = await Promise.all([
    db.from("first_grade_topics").select("id,title,is_open,sort_order").order("sort_order").order("title"),
    db.from("first_grade_registrations").select("id,topic_id,student_name,student_id,email,created_at").order("created_at"),
    db.from("first_grade_site_settings").select("registration_enabled,registration_opens_at,registration_closes_at").eq("id", 1).maybeSingle()
  ]);
  if(t.error || r.error || s.error){
    $("status").textContent = "Unable to load registrations: " + (t.error?.message || r.error?.message || s.error?.message);
    return;
  }
  topics = t.data || [];
  registrations = r.data || [];
  settings = s.data || settings;
  renderTopics();
  if(activeEditTopicId && $("edit-modal").classList.contains("open")) renderEditModal(activeEditTopicId);
  if(activeSharePayload?.topicId && $("share-modal").classList.contains("open")) openShareTopicModal(activeSharePayload.topicId);
  if(!hasScrolledToHash && window.location.hash.startsWith("#topic-")){
    hasScrolledToHash = true;
    setTimeout(scrollToHashTopic, 80);
  }
}

function renderTopics(){
  const msg = currentState();
  $("notice").hidden = !msg;
  $("notice").textContent = msg;
  $("status").textContent = topics.length + " First Grade project topics · maximum 4 students per topic";
  if(!topics.length){
    $("topics").innerHTML = '<div class="empty">No project topics are currently available.</div>';
    return;
  }
  $("topics").innerHTML = topics.map((t, i) => {
    const people = registrations.filter(r => r.topic_id === t.id);
    const closed = !t.is_open || !!msg || people.length >= 4;
    return '<section class="topic" id="topic-' + esc(t.id) + '">' +
      '<div class="topic-top">' +
        '<div class="num">' + (i + 1) + '</div>' +
        '<div style="flex:1">' +
          '<h3>' + esc(t.title) + '</h3>' +
          '<div class="count">' + people.length + ' / 4 students registered' + (!t.is_open ? ' · <span class="closed">Topic closed</span>' : '') + '</div>' +
        '</div>' +
      '</div>' +
      '<div class="topic-body">' +
        (people.length
          ? '<ul class="people">' + people.map(p => '<li>' + esc(p.student_name) + (p.student_id ? ' · ID: ' + esc(p.student_id) : '') + '</li>').join("") + '</ul>'
          : '<p class="count">No students registered yet.</p>') +
        (t.is_open
          ? '<form class="formrow" data-topic="' + esc(t.id) + '"><input name="student_name" placeholder="Student full name" required minlength="2" maxlength="160"><input name="student_id" placeholder="Student ID (optional)"><input name="email" type="email" placeholder="Email (optional)"><button type="submit" ' + (closed ? 'disabled' : '') + '>Registration</button></form>'
          : '<div class="closed">Registration for this topic is closed.</div>') +
      '</div>' +
      '<div class="topic-actions">' +
        '<button type="button" class="act-btn" data-action="edit" data-topic="' + esc(t.id) + '">' +
          '<svg viewBox="0 0 24 24"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>' +
          'Edit' +
        '</button>' +
        '<button type="button" class="act-btn" data-action="print" data-topic="' + esc(t.id) + '">' +
          '<svg viewBox="0 0 24 24"><polyline points="6 9 6 2 18 2 18 9"/><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/><rect x="6" y="14" width="12" height="8"/></svg>' +
          'Print' +
        '</button>' +
        '<button type="button" class="act-btn" data-action="share" data-topic="' + esc(t.id) + '">' +
          '<svg viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>' +
          'Share' +
        '</button>' +
      '</div>' +
    '</section>';
  }).join("");
}

/* Edit Modal Logic */
function setEditFeedback(message, type){
  const el = $("edit-feedback");
  if(!message){
    el.className = "modal-feedback";
    el.textContent = "";
    return;
  }
  el.className = "modal-feedback " + type;
  el.textContent = message;
}

function openEditModal(topicId){
  activeEditTopicId = topicId;
  setEditFeedback("");
  renderEditModal(topicId);
  $("edit-modal").classList.add("open");
}

function renderEditModal(topicId){
  const info = getTopicInfo(topicId);
  if(!info) return;
  $("edit-modal-title").textContent = "Topic " + info.number + ": " + info.topic.title;
  $("edit-modal-sub").textContent = info.people.length + " / 4 students registered";
  if(!info.people.length){
    $("edit-list").innerHTML = '<div class="edit-empty">No students are registered in this group yet.<br>Register students using the form on the topic card.</div>';
    return;
  }
  $("edit-list").innerHTML = info.people.map((p, idx) =>
    '<div class="edit-card" data-reg-id="' + esc(p.id) + '">' +
      '<div class="edit-grid">' +
        '<div class="edit-field"><label>Full Name</label><input type="text" name="student_name" value="' + esc(p.student_name) + '" required minlength="2" maxlength="160"></div>' +
        '<div class="edit-field"><label>Student ID</label><input type="text" name="student_id" value="' + esc(p.student_id || "") + '" placeholder="Optional"></div>' +
        '<div class="edit-field"><label>Email</label><input type="email" name="email" value="' + esc(p.email || "") + '" placeholder="Optional"></div>' +
      '</div>' +
      '<div class="edit-row-actions">' +
        '<span class="edit-row-meta">Member #' + (idx + 1) + (p.created_at ? ' · Registered ' + esc(baghdad(p.created_at)) : '') + '</span>' +
        '<div class="edit-row-btns">' +
          '<button type="button" class="btn-save" data-edit-save="' + esc(p.id) + '">Save</button>' +
          '<button type="button" class="btn-remove" data-edit-remove="' + esc(p.id) + '">Remove</button>' +
        '</div>' +
      '</div>' +
    '</div>'
  ).join("");
}

$("edit-list").addEventListener("click", async e => {
  const saveBtn = e.target.closest("button[data-edit-save]");
  if(saveBtn){
    const regId = saveBtn.dataset.editSave;
    const card = saveBtn.closest(".edit-card");
    const student_name = card.querySelector('input[name="student_name"]').value.trim();
    const student_id = card.querySelector('input[name="student_id"]').value.trim() || null;
    const email = card.querySelector('input[name="email"]').value.trim() || null;
    if(student_name.length < 2){
      setEditFeedback("Student full name must be at least 2 characters.", "error");
      return;
    }
    saveBtn.disabled = true;
    saveBtn.textContent = "Saving…";
    setEditFeedback("");
    const { error } = await db.from("first_grade_registrations").update({ student_name, student_id, email }).eq("id", regId);
    if(error){
      setEditFeedback("Unable to save changes: " + error.message, "error");
      showToast(error.message, true);
      saveBtn.disabled = false;
      saveBtn.textContent = "Save";
      return;
    }
    setEditFeedback("Student details updated successfully.", "success");
    showToast("Student details saved.");
    await load();
    return;
  }

  const cancelBtn = e.target.closest("button[data-edit-cancel]");
  if(cancelBtn){
    const rowBtns = cancelBtn.closest(".edit-row-btns");
    const remBtn = rowBtns.querySelector("button[data-edit-remove]");
    remBtn.classList.remove("confirming");
    remBtn.textContent = "Remove";
    cancelBtn.remove();
    return;
  }

  const removeBtn = e.target.closest("button[data-edit-remove]");
  if(removeBtn){
    const regId = removeBtn.dataset.editRemove;
    if(!removeBtn.classList.contains("confirming")){
      removeBtn.classList.add("confirming");
      removeBtn.textContent = "Confirm Remove";
      const cancel = document.createElement("button");
      cancel.type = "button";
      cancel.className = "btn-cancel-remove";
      cancel.dataset.editCancel = "1";
      cancel.textContent = "Cancel";
      removeBtn.insertAdjacentElement("afterend", cancel);
      return;
    }
    removeBtn.disabled = true;
    removeBtn.textContent = "Removing…";
    setEditFeedback("");
    const { error } = await db.from("first_grade_registrations").delete().eq("id", regId);
    if(error){
      setEditFeedback("Unable to remove student: " + error.message, "error");
      showToast(error.message, true);
      removeBtn.disabled = false;
      removeBtn.classList.remove("confirming");
      removeBtn.textContent = "Remove";
      const c = removeBtn.parentElement.querySelector("button[data-edit-cancel]");
      if(c) c.remove();
      return;
    }
    setEditFeedback("Student removed from group.", "success");
    showToast("Student removed.");
    await load();
  }
});

/* Print Single Group / All Groups / Course Item */
function buildGroupPrintBlock(info){
  const statusText = !info.topic.is_open ? "Closed" : (info.people.length >= 4 ? "Full (4/4)" : "Open (" + info.people.length + "/4)");
  const rows = info.people.map((p, i) =>
    '<tr>' +
      '<td>' + (i + 1) + '</td>' +
      '<td>' + esc(p.student_name) + '</td>' +
      '<td>' + esc(p.student_id || "—") + '</td>' +
      '<td>' + esc(p.email || "—") + '</td>' +
      '<td>' + (p.created_at ? esc(baghdad(p.created_at)) : "—") + '</td>' +
    '</tr>'
  ).join("");
  return '<div class="ps-block">' +
    '<div class="ps-meta">' +
      '<div><strong>Group / Topic #' + info.number + ':</strong> ' + esc(info.topic.title) + '</div>' +
      '<div><strong>Status:</strong> ' + esc(statusText) + '</div>' +
    '</div>' +
    (info.people.length
      ? '<table class="ps-table"><thead><tr><th style="width:38px">#</th><th>Full Name</th><th>Student ID</th><th>Email</th><th>Registered At (Baghdad)</th></tr></thead><tbody>' + rows + '</tbody></table>'
      : '<div class="ps-empty">No students registered for this group yet.</div>') +
  '</div>';
}

function renderPrintDocument(subtitle, bodyHtml){
  const univHolder = document.querySelector(".logo-holder.university");
  const collHolder = document.querySelector(".logo-holder.college");
  const getPrintLogo = holder => {
    const img = holder?.querySelector("img");
    if(img && img.style.display !== "none" && img.complete && img.naturalWidth > 0){
      return '<img class="ps-logo" src="' + esc(img.currentSrc || img.src) + '" alt="' + esc(img.alt) + '">';
    }
    const svg = holder?.querySelector(".logo-fallback svg");
    return svg ? '<div class="ps-logo">' + svg.outerHTML + '</div>' : '<div></div>';
  };
  const leftLogo = getPrintLogo(univHolder);
  const rightLogo = getPrintLogo(collHolder);
  $("print-sheet").innerHTML =
    '<div class="ps-header">' +
      leftLogo +
      '<div>' +
        '<div class="ps-univ">University of Misan · College of Engineering · Petroleum Engineering</div>' +
        '<div class="ps-course">General Geology — First Grade</div>' +
        '<div class="ps-sub">' + esc(subtitle) + '</div>' +
      '</div>' +
      rightLogo +
    '</div>' +
    bodyHtml +
    '<div class="ps-footer">' +
      '<div><strong>Course Instructor:</strong> Dr. Fadhil K. Jabbar</div>' +
      '<div>Printed: ' + esc(baghdad(Date.now())) + ' (Iraq Time)</div>' +
    '</div>';
  window.print();
}

function printGroup(topicId){
  const info = getTopicInfo(topicId);
  if(!info) return;
  renderPrintDocument("Official Term Project Group Registration Sheet", buildGroupPrintBlock(info));
}

function printAllGroups(){
  if(!topics.length){
    showToast("No project topics loaded to print.", true);
    return;
  }
  const blocks = topics.map(t => buildGroupPrintBlock(getTopicInfo(t.id))).join("");
  renderPrintDocument("All First Grade Term Project Groups (" + topics.length + " Topics)", blocks);
}

/* Share Modal Logic */
function openShareModalWithData(title, sub, summary, url, topicId = null){
  activeSharePayload = { title, sub, summary, url, topicId };
  $("share-modal-title").textContent = title;
  $("share-modal-sub").textContent = sub;
  $("share-preview").value = summary;
  $("btn-share-wa").href = "https://wa.me/?text=" + encodeURIComponent(summary);
  $("btn-share-tg").href = "https://t.me/share/url?url=" + encodeURIComponent(url) + "&text=" + encodeURIComponent(summary);
  $("btn-share-native").hidden = !navigator.share;
  $("share-modal").classList.add("open");
}

function openShareTopicModal(topicId){
  const info = getTopicInfo(topicId);
  if(!info) return;
  const url = window.location.origin + window.location.pathname + "#topic-" + info.topic.id;
  const members = info.people.length
    ? info.people.map((p, i) => (i + 1) + ". " + p.student_name + (p.student_id ? " (ID: " + p.student_id + ")" : "")).join("\n")
    : "No students registered yet.";
  const summary =
    "University of Misan · Petroleum Engineering · First Grade General Geology\n" +
    "Term Project Topic #" + info.number + ": " + info.topic.title + "\n" +
    "Registered Students (" + info.people.length + "/4):\n" +
    members + "\n\n" +
    "Direct Link: " + url;
  openShareModalWithData("Share Topic #" + info.number, info.topic.title, summary, url, topicId);
}

$("btn-copy-summary").addEventListener("click", () => {
  if(activeSharePayload) copyText(activeSharePayload.summary, "Summary copied to clipboard.");
});

$("btn-copy-link").addEventListener("click", () => {
  if(activeSharePayload) copyText(activeSharePayload.url, "Direct link copied to clipboard.");
});

$("btn-share-native").addEventListener("click", async () => {
  if(!activeSharePayload || !navigator.share) return;
  try{
    await navigator.share({
      title: "General Geology (First Grade) · " + activeSharePayload.title,
      text: activeSharePayload.summary,
      url: activeSharePayload.url
    });
  }catch(_){}
});

/* Print All Buttons */
$("btn-print-all").addEventListener("click", printAllGroups);
$("footer-group-pdfs").addEventListener("click", e => {
  e.preventDefault();
  printAllGroups();
});

/* Global Click Delegation for Modals, Group Actions & Course Item Actions */
function closeModal(id){
  $(id).classList.remove("open");
  if(id === "edit-modal") activeEditTopicId = null;
  if(id === "share-modal") activeSharePayload = null;
}

document.addEventListener("click", e => {
  const closeBtn = e.target.closest("[data-close-modal]");
  if(closeBtn){
    closeModal(closeBtn.dataset.closeModal);
    return;
  }
  if(e.target.classList.contains("modal-backdrop")){
    closeModal(e.target.id);
    return;
  }
  const actionBtn = e.target.closest("button[data-action]");
  if(actionBtn){
    const { action, topic } = actionBtn.dataset;
    if(action === "edit") openEditModal(topic);
    else if(action === "print") printGroup(topic);
    else if(action === "share") openShareTopicModal(topic);
  }
});

document.addEventListener("keydown", e => {
  if(e.key === "Escape"){
    if($("edit-modal").classList.contains("open")) closeModal("edit-modal");
    if($("share-modal").classList.contains("open")) closeModal("share-modal");
  }
});

window.addEventListener("hashchange", scrollToHashTopic);

/* Student Registration Submit Handler */
$("topics").addEventListener("submit", async e => {
  if(!e.target.matches("form[data-topic]")) return;
  e.preventDefault();
  const f = e.target, b = f.querySelector("button"), v = new FormData(f);
  b.disabled = true;
  b.textContent = "Submitting…";
  const { error } = await db.from("first_grade_registrations").insert({
    topic_id: f.dataset.topic,
    student_name: String(v.get("student_name")).trim(),
    student_id: String(v.get("student_id") || "").trim() || null,
    email: String(v.get("email") || "").trim() || null
  });
  if(error){
    showToast(error.message, true);
    b.disabled = false;
    b.textContent = "Registration";
    return;
  }
  showToast("Registration submitted.");
  await load();
});

/* Safe Realtime with Polling Fallback for Preview Sandboxes */
function startPollingFallback(){
  setInterval(() => {
    const editingModalOpen = $("edit-modal").classList.contains("open");
    const activeTag = document.activeElement?.tagName;
    const typingInForm = activeTag === "INPUT" || activeTag === "TEXTAREA";
    if(!editingModalOpen && !typingInForm) load();
  }, 15000);
}

function startRealtime(){
  const isRestrictedPreview = window.location.protocol === "blob:" || /usercontent\.goog$/i.test(window.location.hostname);
  if(typeof WebSocket === "undefined" || isRestrictedPreview){
    startPollingFallback();
    return;
  }
  try{
    const channel = db.channel("first-grade-public")
      .on("postgres_changes", { event: "*", schema: "public", table: "first_grade_registrations" }, load)
      .on("postgres_changes", { event: "*", schema: "public", table: "first_grade_topics" }, load)
      .on("postgres_changes", { event: "*", schema: "public", table: "first_grade_site_settings" }, load)
      .subscribe(status => {
        if(status === "CHANNEL_ERROR" || status === "TIMED_OUT"){
          try{ db.removeChannel(channel); }catch(_){}
          startPollingFallback();
        }
      });
  }catch(_){
    startPollingFallback();
  }
}

startRealtime();
load();
</script>
</body>
</html>
