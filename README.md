[index (2).html](https://github.com/user-attachments/files/35644793/index.2.html)<!DOCTYPE html>
<html lang="el">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Κέρινο Φως – Χειροποίητα κεριά</title>
<meta name="description" content="Χειροποίητα αρωματικά κεριά από φυσικά υλικά. Δωρεάν μεταφορικά άνω των 45 €.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,500;0,9..144,700;1,9..144,400&family=Figtree:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--cream:#f6efe2;--sand:#eadcc3;--honey:#c98a1b;--honey-d:#9a6510;--brown:#2b1d14;--mid:#6b5646;--line:#dccdb2;--ok:#2f6b3f;--err:#a3321f;
--serif:'Fraunces',Georgia,'Times New Roman',serif;--sans:'Figtree',system-ui,-apple-system,'Segoe UI',Arial,sans-serif}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{font-family:var(--sans);background:var(--cream);color:var(--brown);line-height:1.6;font-size:17px}
h1,h2,h3{font-family:var(--serif);line-height:1.15;font-weight:700}
a{color:inherit}
:focus-visible{outline:3px solid var(--honey);outline-offset:2px}
.wrap{max-width:1160px;margin:0 auto;padding:0 20px}
section{padding:76px 0}
h2{font-size:clamp(1.9rem,4vw,2.7rem);margin-bottom:10px}
.lead{color:var(--mid);max-width:60ch;margin-bottom:34px}
.btn{display:inline-block;border:0;cursor:pointer;background:var(--brown);color:var(--cream);padding:12px 22px;border-radius:999px;font:600 1rem var(--sans);text-decoration:none;transition:background .2s}
.btn:hover{background:var(--honey-d)}
.btn.alt{background:transparent;color:var(--brown);border:2px solid var(--brown)}
.btn.alt:hover{background:var(--brown);color:var(--cream)}
/* announcement */
#bar{background:var(--brown);color:var(--sand);text-align:center;font-size:.92rem;padding:8px 14px}
#bar b{color:#ffd37a}
/* header */
header{position:sticky;top:0;z-index:30;background:rgba(246,239,226,.95);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
.nav{display:flex;align-items:center;justify-content:space-between;height:68px;gap:16px}
.logo{font:700 1.5rem var(--serif);text-decoration:none;display:flex;align-items:center;gap:8px}
.logo svg{width:22px;height:30px}
nav ul{display:flex;gap:26px;list-style:none;padding:0}
nav a{text-decoration:none;font-weight:500}
nav a:hover{color:var(--honey-d)}
.tools{display:flex;gap:10px;align-items:center}
.cartbtn{position:relative;background:none;border:2px solid var(--brown);border-radius:999px;padding:7px 14px;cursor:pointer;font:600 .95rem var(--sans);color:var(--brown)}
.cartbtn span{background:var(--honey);color:#fff;border-radius:999px;padding:0 8px;margin-left:6px;font-size:.85rem}
#burger{display:none;background:none;border:0;font-size:1.7rem;cursor:pointer;color:var(--brown)}
@media(max-width:780px){#burger{display:block}nav{position:absolute;top:68px;left:0;right:0;background:var(--cream);border-bottom:1px solid var(--line);display:none;padding:10px 20px}nav.open{display:block}nav ul{flex-direction:column;gap:12px}}
/* hero */
.hero{padding:70px 0 60px;background:radial-gradient(ellipse at 80% 40%,#f6d58e 0,transparent 55%),var(--cream)}
.hero .wrap{display:grid;grid-template-columns:1.2fr 1fr;gap:40px;align-items:center}
.hero h1{font-size:clamp(2.4rem,6vw,4.4rem);letter-spacing:-.02em;margin-bottom:18px}
.hero h1 em{font-weight:400}
.hero p{color:var(--mid);max-width:46ch;margin-bottom:26px;font-size:1.1rem}
.badges{display:flex;flex-wrap:wrap;gap:10px;margin-top:22px}
.badge{background:var(--sand);border-radius:999px;padding:6px 14px;font-size:.9rem;font-weight:600}
.badge.hot{background:var(--honey);color:#fff}
.flame{animation:flick 2.4s ease-in-out infinite;transform-origin:50% 100%}
@keyframes flick{0%,100%{transform:scale(1) rotate(-1deg)}50%{transform:scale(1.06,1.12) rotate(2deg)}}
@media(max-width:780px){.hero .wrap{grid-template-columns:1fr}.hero svg.big{max-width:220px;margin:auto}}
@media(prefers-reduced-motion:reduce){.flame{animation:none}html{scroll-behavior:auto}}
/* products */
.filters{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:26px}
.filters button{border:1.5px solid var(--line);background:#fff8;border-radius:999px;padding:6px 16px;cursor:pointer;font:500 .95rem var(--sans);color:var(--brown)}
.filters button.on{background:var(--brown);color:var(--cream);border-color:var(--brown)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:24px}
.card{background:#fffaf0;border:1px solid var(--line);border-radius:18px;overflow:hidden;display:flex;flex-direction:column}
.ph{aspect-ratio:1/1;display:grid;place-items:center}
.ph svg{width:46%}
.cb{padding:16px 18px 20px;display:flex;flex-direction:column;gap:6px;flex:1}
.cb h3{font-size:1.2rem}
.cb p{color:var(--mid);font-size:.93rem;flex:1}
.price{font-weight:600;font-size:1.1rem}
.price s{color:var(--mid);font-weight:400;margin-right:8px}
.price .new{color:var(--honey-d)}
/* story */
.story{background:var(--brown);color:var(--sand)}
.story h2{color:var(--cream)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:44px}
.story h3{color:#ffd37a;font-size:1.4rem;margin-bottom:10px}
.vals{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:40px;border-top:1px solid #5a4636;padding-top:28px}
.vals b{color:var(--cream);font-family:var(--serif);font-size:1.15rem;display:block}
@media(max-width:780px){.two,.vals{grid-template-columns:1fr}}
/* reviews */
.avg{font:700 2.4rem var(--serif)}
.stars{color:var(--honey);letter-spacing:2px}
.revs{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:20px;margin-top:20px}
.rev{background:#fffaf0;border:1px solid var(--line);border-radius:14px;padding:18px}
.rev small{color:var(--mid)}
.note{font-size:.85rem;color:var(--mid);margin-top:16px}
/* checkout */
.chk{display:grid;grid-template-columns:1.4fr 1fr;gap:34px;align-items:start}
@media(max-width:900px){.chk{grid-template-columns:1fr}}
form,.sum{background:#fffaf0;border:1px solid var(--line);border-radius:18px;padding:24px}
.sum{position:sticky;top:90px}
fieldset{border:0;padding:0;margin:0 0 20px}
legend{font:700 1.2rem var(--serif);margin-bottom:10px;padding:0}
.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
@media(max-width:560px){.row{grid-template-columns:1fr}}
label{display:block;font-weight:500;font-size:.93rem;margin-bottom:10px}
input[type=text],input[type=email],input[type=tel],textarea,select{width:100%;margin-top:4px;padding:10px 12px;border:1.5px solid var(--line);border-radius:10px;font:inherit;background:#fff;color:var(--brown)}
input.bad,textarea.bad{border-color:var(--err)}
.err{color:var(--err);font-size:.82rem;display:block;min-height:0}
.chkl{display:flex;gap:10px;align-items:flex-start;font-weight:400}
.chkl input{margin-top:6px}
.hide{display:none}
.line{display:flex;justify-content:space-between;gap:10px;padding:5px 0}
.line.tot{border-top:2px solid var(--brown);margin-top:8px;padding-top:10px;font:700 1.25rem var(--serif)}
.disc{color:var(--ok);font-weight:600}
.msg{padding:12px 14px;border-radius:10px;margin-top:10px;font-size:.93rem}
.msg.ok{background:#e1f1e4;color:var(--ok)}.msg.no{background:#f7e0db;color:var(--err)}
.ret{display:flex;gap:8px;align-items:end}.ret label{flex:1;margin:0}
/* drawer */
#drawer{position:fixed;top:0;right:0;height:100%;width:min(420px,100%);background:var(--cream);z-index:50;transform:translateX(105%);transition:transform .3s;box-shadow:-8px 0 30px #0004;display:flex;flex-direction:column;padding:20px}
#drawer.open{transform:none}
#shade{position:fixed;inset:0;background:#0006;z-index:40;display:none}
#shade.open{display:block}
#items{flex:1;overflow:auto}
.it{display:flex;gap:10px;align-items:center;padding:10px 0;border-bottom:1px solid var(--line)}
.it .t{flex:1}
.qty{display:flex;align-items:center;gap:6px}
.qty button,.x{border:1.5px solid var(--line);background:#fff;border-radius:8px;width:28px;height:28px;cursor:pointer;font-size:1rem}
.bar{height:8px;background:var(--sand);border-radius:99px;overflow:hidden;margin:6px 0 4px}
.bar i{display:block;height:100%;background:var(--honey);transition:width .3s}
footer{background:#1d130d;color:var(--sand);padding:56px 0 24px}
footer .two{gap:30px}
footer h3{color:var(--cream);margin-bottom:10px}
footer a{color:#ffd37a}
.copy{border-top:1px solid #4a3828;margin-top:34px;padding-top:16px;font-size:.88rem;color:#a89480}
</style>
</head>
<body>

<!-- ΑΛΛΑΞΕ ΕΔΩ: όλες οι ρυθμίσεις του καταστήματος -->
<script>
const CONFIG = {
  SHOP_NAME: "Κέρινο Φως",
  PHONE: "+30 2610 000 000",            // ΑΛΛΑΞΕ: τηλέφωνο
  EMAIL: "info@kerinofos.gr",           // ΑΛΛΑΞΕ: email
  ADDRESS: "Οδός Παραδείγματος 10, Πάτρα, 26221", // ΑΛΛΑΞΕ: διεύθυνση
  HOURS: "Δευτέρα–Παρασκευή 10:00–20:00, Σάββατο 10:00–15:00", // ΑΛΛΑΞΕ: ωράριο
  FREE_SHIP_FROM: 45,                   // όριο δωρεάν μεταφορικών (€)
  SHIP_COST: 3.5,                       // κόστος αποστολής κάτω από το όριο (€)
  PROMO_PCT: 10,                        // έκπτωση περιόδου (%)
  PROMO_START: new Date(2026, 11, 10, 0, 0, 0),   // 10 Δεκεμβρίου 2026 (μήνας 11 = Δεκέμβριος)
  PROMO_END:   new Date(2026, 11, 15, 23, 59, 59),// 15 Δεκεμβρίου 2026
  RETURN_PCT: 5,                        // έκπτωση επιστρέφοντος (%)
  RETURN_MAX: 5,                        // ή 5 €, όποιο είναι μικρότερο
  // Για δοκιμή της προσφοράς ξε-σχολίασε και άλλαξε την ημερομηνία:
  // SIM_DATE: new Date(2026, 11, 12, 12, 0, 0),
  // Mock λίστα πελατών που έχουν ξαναπαραγγείλει (αντικατάστησέ την με πραγματικά δεδομένα/backend)
  RETURNING: ["test@example.com", "pelatis@example.com"]
};
// ΑΛΛΑΞΕ: προϊόντα (id, όνομα, κατηγορία, περιγραφή, τιμή, χρώμα placeholder)
// Για πραγματική φωτογραφία πρόσθεσε πεδίο img:"images/ονομα.jpg" και αντικατάστησε το placeholder στη renderProducts().
const PRODUCTS = [
  {id:1,n:"Βανίλια & Μέλι",c:"Γλυκά",d:"Ζεστή βανίλια με νότες μελιού. 180 γρ., ~40 ώρες.",p:14.9,col:"#f2c36b"},
  {id:2,n:"Λεβάντα Αιγαίου",c:"Βοτανικά",d:"Ήρεμο άρωμα λεβάντας για το βράδυ. 180 γρ.",p:15.5,col:"#b9a3d1"},
  {id:3,n:"Ξύλο Κέδρου",c:"Ξυλώδη",d:"Βαθύ, δασώδες άρωμα για χειμωνιάτικα απογεύματα.",p:16.9,col:"#a8764a"},
  {id:4,n:"Σύκο & Βότανα",c:"Βοτανικά",d:"Φρέσκο σύκο, φύλλα συκιάς και θυμάρι.",p:15.9,col:"#9fb68a"},
  {id:5,n:"Κανέλα & Πορτοκάλι",c:"Γλυκά",d:"Γιορτινό άρωμα με κανέλα και πορτοκάλι. 180 γρ.",p:14.5,col:"#e69a55"},
  {id:6,n:"Κεχριμπάρι & Μόσχος",c:"Ξυλώδη",d:"Σαγηνευτικό άρωμα, ιδανικό για δώρο.",p:18.9,col:"#c98a1b"},
  {id:7,n:"Θαλασσινό Αλάτι",c:"Φρέσκα",d:"Αύρα θάλασσας με νότες ξύλου και αλατιού.",p:15.2,col:"#8fb7c4"},
  {id:8,n:"Μίνι σετ τριών",c:"Σετ",d:"Τρία κεράκια 60 γρ. με αρώματα της εποχής.",p:22.0,col:"#d9b99b"}
];
const REVIEWS = [ // ενδεικτικές κριτικές – αντικατάστησέ τες με πραγματικές
  {n:"Μαρία Κ.",s:5,d:"12/11/2026",t:"Το άρωμα γέμισε όλο το σπίτι και κράτησε πολλές ώρες. Η συσκευασία ήταν πανέμορφη."},
  {n:"Νίκος Π.",s:5,d:"03/11/2026",t:"Το πήρα δώρο και ενθουσιάστηκαν. Γρήγορη παράδοση."},
  {n:"Ελένη Σ.",s:4,d:"28/10/2026",t:"Πολύ καλή ποιότητα, καίγεται ομοιόμορφα. Θα ήθελα περισσότερα αρώματα."},
  {n:"Γιώργος Δ.",s:5,d:"15/10/2026",t:"Το κέδρο είναι το αγαπημένο μου. Θα ξαναπαραγγείλω."},
  {n:"Αθηνά Μ.",s:5,d:"02/10/2026",t:"Φυσικά υλικά και αληθινό άρωμα, όχι τεχνητό."}
];
</script>

<div id="bar"></div>

<header>
  <div class="wrap nav">
    <a class="logo" href="#top" id="logo"></a>
    <nav id="menu" aria-label="Κύριο μενού">
      <ul>
        <li><a href="#proionta">Προϊόντα</a></li>
        <li><a href="#istoria">Η Ιστορία μας</a></li>
        <li><a href="#axiologiseis">Αξιολογήσεις</a></li>
        <li><a href="#epikoinonia">Επικοινωνία</a></li>
      </ul>
    </nav>
    <div class="tools">
      <button class="cartbtn" id="openCart" aria-label="Άνοιγμα καλαθιού">Καλάθι<span id="cnt">0</span></button>
      <button id="burger" aria-label="Μενού" aria-expanded="false">☰</button>
    </div>
  </div>
</header>

<main id="top">
<section class="hero">
  <div class="wrap">
    <div>
      <h1>Φως που <em>μυρίζει</em> σπίτι.</h1>
      <p>Χειροποίητα κεριά από φυσικό κερί και βαμβακερό φυτίλι, φτιαγμένα σε μικρές παρτίδες για να κρατούν περισσότερο και να μυρίζουν αληθινά.</p>
      <a class="btn" href="#proionta">Δες τα προϊόντα</a>
      <div class="badges" id="heroBadges"></div>
    </div>
    <svg class="big" viewBox="0 0 120 170" aria-hidden="true">
      <path class="flame" d="M60 8c14 20 20 30 20 42a20 20 0 0 1-40 0c0-12 6-22 20-42z" fill="#f6b73c"/>
      <path class="flame" d="M60 28c7 10 10 16 10 22a10 10 0 0 1-20 0c0-6 3-12 10-22z" fill="#fff1c4"/>
      <rect x="58" y="68" width="4" height="14" fill="#2b1d14"/>
      <rect x="22" y="80" width="76" height="82" rx="10" fill="#c98a1b"/>
      <rect x="22" y="80" width="76" height="14" rx="7" fill="#e3ad4a"/>
      <rect x="36" y="112" width="48" height="26" rx="4" fill="#f6efe2"/>
    </svg>
  </div>
</section>

<section id="proionta">
  <div class="wrap">
    <h2>Τα κεριά μας</h2>
    <p class="lead">Κάθε κερί χύνεται και συσκευάζεται στο εργαστήριο. Διάλεξε άρωμα ή φτιάξε σετ δώρου.</p>
    <div class="filters" id="filters" role="group" aria-label="Φίλτρο κατηγορίας"></div>
    <div class="grid" id="grid"></div>
  </div>
</section>

<section class="story" id="istoria">
  <div class="wrap">
    <h2>Η Ιστορία μας</h2>
    <div class="two">
      <div>
        <h3>Το εργαστήρι</h3>
        <!-- ΑΛΛΑΞΕ: βάλε την πραγματική ιστορία του μαγαζιού -->
        <p>Το [ΟΝΟΜΑ ΜΑΓΑΖΙΟΥ] ξεκίνησε σε μια μικρή κουζίνα, με ένα τσουκάλι κερί και την ανάγκη να γεμίσει το σπίτι με ζεστασιά. Φίλοι ζητούσαν κεριά για δώρα, και σιγά σιγά το χόμπι έγινε εργαστήριο. Σήμερα κάθε κερί χύνεται ακόμα στο χέρι, σε μικρές ποσότητες, με φυσικά υλικά και αρώματα που δοκιμάζουμε για εβδομάδες πριν φτάσουν σε εσένα.</p>
      </div>
      <div>
        <h3>Η παράδοση του κεριού</h3>
        <p>Τα πρώτα κεριά φτιάχτηκαν στην αρχαιότητα από ζωικό λίπος. Οι Ρωμαίοι έβαζαν φυτίλι από παπύρου, και στον Μεσαίωνα το κερί μέλισσας έγινε πολυτέλεια για ναούς και παλάτια, γιατί καίγεται καθαρά και μοσχοβολά. Στη χώρα μας το κερί συνόδευε πάντα τις γιορτές και τις προσευχές. Εμείς κρατάμε αυτή την παράδοση ζωντανή, με σύγχρονες φυτικές κηρούς και χειροποίητη φροντίδα.</p>
      </div>
    </div>
    <div class="vals">
      <div><b>Χειροποίητο</b>Κάθε παρτίδα χύνεται και ελέγχεται στο χέρι.</div>
      <div><b>Φυσικά υλικά</b>Φυτικός κηρός, βαμβακερό φυτίλι, αρώματα υψηλής ποιότητας.</div>
      <div><b>Βιώσιμο</b>Επαναχρησιμοποιήσιμα βάζα και ανακυκλώσιμη συσκευασία.</div>
    </div>
  </div>
</section>

<section id="axiologiseis">
  <div class="wrap">
    <h2>Τι λένε οι πελάτες μας</h2>
    <div><span class="avg" id="avg"></span> <span class="stars" id="avgStars"></span> <small id="avgN"></small></div>
    <div class="revs" id="revs"></div>
    <p class="note">Τα παραπάνω κείμενα είναι ενδεικτικά, μέχρι να προστεθούν πραγματικές αξιολογήσεις.</p>
  </div>
</section>

<section id="epikoinonia" style="background:var(--sand)">
  <div class="wrap">
    <h2>Ολοκλήρωση παραγγελίας</h2>
    <p class="lead">Συμπλήρωσε τα στοιχεία σου και θα επικοινωνήσουμε μαζί σου για την επιβεβαίωση.</p>
    <div class="chk">
      <form id="f" novalidate>
        <fieldset>
          <legend>Στοιχεία πελάτη</legend>
          <div class="row">
            <label>Όνομα *<input type="text" name="fn" autocomplete="given-name"><span class="err"></span></label>
            <label>Επώνυμο *<input type="text" name="ln" autocomplete="family-name"><span class="err"></span></label>
          </div>
          <div class="row">
            <label>Email *<input type="email" name="em" autocomplete="email"><span class="err"></span></label>
            <label>Τηλέφωνο *<input type="tel" name="ph" autocomplete="tel" placeholder="69XXXXXXXX ή 2610XXXXXX"><span class="err"></span></label>
          </div>
        </fieldset>
        <fieldset>
          <legend>Διεύθυνση αποστολής</legend>
          <div class="row">
            <label>Οδός και αριθμός *<input type="text" name="sa"><span class="err"></span></label>
            <label>Πόλη *<input type="text" name="sc"><span class="err"></span></label>
          </div>
          <label style="max-width:200px">Τ.Κ. *<input type="text" name="sz" inputmode="numeric"><span class="err"></span></label>
          <label class="chkl"><input type="checkbox" id="same" checked> Η διεύθυνση πληρωμής είναι ίδια</label>
          <div id="billBox" class="hide">
            <legend style="margin-top:8px">Διεύθυνση πληρωμής</legend>
            <div class="row">
              <label>Οδός και αριθμός *<input type="text" name="ba"><span class="err"></span></label>
              <label>Πόλη *<input type="text" name="bc"><span class="err"></span></label>
            </div>
            <label style="max-width:200px">Τ.Κ. *<input type="text" name="bz" inputmode="numeric"><span class="err"></span></label>
          </div>
        </fieldset>
        <fieldset>
          <legend>Δώρο</legend>
          <label class="chkl"><input type="checkbox" id="gift"> Είναι δώρο</label>
          <div id="giftBox" class="hide">
            <label>Όνομα παραλήπτη<input type="text" name="gn"></label>
            <label>Μήνυμα δώρου<textarea name="gm" rows="2"></textarea></label>
            <label class="chkl"><input type="checkbox" name="gw"> Συσκευασία δώρου</label>
          </div>
        </fieldset>
        <fieldset>
          <legend>Έχεις ξαναπαραγγείλει;</legend>
          <div class="ret">
            <label>Το email της προηγούμενης παραγγελίας<input type="email" id="retEmail"></label>
            <button type="button" class="btn alt" id="retBtn">Έλεγχος</button>
          </div>
          <div id="retMsg" aria-live="polite"></div>
        </fieldset>
        <label>Σχόλια (προαιρετικά)<textarea name="cm" rows="3"></textarea></label>
        <label class="chkl"><input type="checkbox" name="tc"> <span>Αποδέχομαι τους <a href="#">όρους χρήσης</a> και την <a href="#">πολιτική απορρήτου</a> *</span></label>
        <span class="err" id="tcErr"></span>
        <button class="btn" type="submit" style="margin-top:10px">Υποβολή παραγγελίας</button>
        <div id="result" aria-live="polite"></div>
      </form>
      <aside class="sum" aria-label="Περίληψη παραγγελίας">
        <h3 style="margin-bottom:10px">Περίληψη παραγγελίας</h3>
        <div id="sumItems"></div>
        <div id="sumTot"></div>
      </aside>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="wrap">
    <div class="two">
      <div>
        <h3 id="fName"></h3>
        <p>Χειροποίητα κεριά από φυσικά υλικά.</p>
      </div>
      <div>
        <h3>Επικοινωνία</h3>
        <p>Τηλέφωνο: <a id="fPh"></a><br>Email: <a id="fEm"></a><br>Διεύθυνση: <span id="fAd"></span><br>Ωράριο: <span id="fHr"></span></p>
        <p style="margin-top:8px"><!-- ΑΛΛΑΞΕ: links social --><a href="#">Instagram</a> · <a href="#">Facebook</a></p>
      </div>
    </div>
    <div class="copy">© <span id="yr"></span> <span id="fName2"></span>. Με επιφύλαξη παντός δικαιώματος.</div>
  </div>
</footer>

<div id="shade"></div>
<aside id="drawer" aria-label="Καλάθι" aria-hidden="true">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
    <h3>Το καλάθι σου</h3><button class="x" id="closeCart" aria-label="Κλείσιμο">✕</button>
  </div>
  <div id="items"></div>
  <div id="ship"></div>
  <div id="cartTot"></div>
  <a class="btn" href="#epikoinonia" id="toForm" style="text-align:center;margin-top:12px">Συνέχεια στην παραγγελία</a>
</aside>

<script>
// ---------- Βοηθητικά ----------
const $ = s => document.querySelector(s);
const eur = n => n.toLocaleString("el-GR",{minimumFractionDigits:2,maximumFractionDigits:2}) + " €";
const r2 = n => Math.round((n + Number.EPSILON) * 100) / 100;
const now = () => CONFIG.SIM_DATE || new Date();
const promoActive = () => now() >= CONFIG.PROMO_START && now() <= CONFIG.PROMO_END;
const daysToPromo = () => Math.ceil((CONFIG.PROMO_START - now()) / 864e5);
const candle = c => `<svg viewBox="0 0 100 120" aria-hidden="true"><path d="M50 4c8 12 12 18 12 25a12 12 0 0 1-24 0c0-7 4-13 12-25z" fill="#f6b73c"/><rect x="48.5" y="40" width="3" height="10" fill="#2b1d14"/><rect x="14" y="50" width="72" height="66" rx="9" fill="${c}"/><rect x="14" y="50" width="72" height="10" rx="5" fill="#fff4" /><rect x="28" y="76" width="44" height="20" rx="3" fill="#f6efe2"/></svg>`;

let cart = {};          // {id: ποσότητα} – κρατιέται στη μνήμη
let isReturning = false;
let cat = "Όλα";

// ---------- Σύνολα (ΣΕΙΡΑ: 1) έκπτωση περιόδου 2) έκπτωση επιστρέφοντος 3) μεταφορικά) ----------
function totals(){
  const sub = r2(Object.entries(cart).reduce((s,[id,q]) => s + PRODUCTS.find(p=>p.id==id).p * q, 0));
  const promo = promoActive() ? r2(sub * CONFIG.PROMO_PCT / 100) : 0;
  const after = r2(sub - promo);
  // Έκπτωση επιστρέφοντος: ΜΟΝΟ όταν η προσφορά περιόδου είναι ενεργή ΚΑΙ ο πελάτης έχει ξαναπαραγγείλει.
  // Ποσό = το μικρότερο από (5% του ποσού μετά την έκπτωση περιόδου) και 5 €.
  const ret = (isReturning && promoActive()) ? r2(Math.min(after * CONFIG.RETURN_PCT / 100, CONFIG.RETURN_MAX)) : 0;
  const goods = r2(after - ret);
  const ship = (sub === 0 || goods >= CONFIG.FREE_SHIP_FROM) ? 0 : CONFIG.SHIP_COST;
  return {sub, promo, ret, goods, ship, total: r2(goods + ship)};
}
function totalsHTML(t){
  const L = (a,b,c="") => `<div class="line ${c}"><span>${a}</span><span>${b}</span></div>`;
  return L("Υποσύνολο", eur(t.sub))
   + (t.promo ? L(`Έκπτωση ${CONFIG.PROMO_PCT}% (10–15 Δεκ.)`, "−"+eur(t.promo), "disc") : "")
   + (t.ret ? L("Έκπτωση επιστρέφοντος", "−"+eur(t.ret), "disc") : "")
   + L("Μεταφορικά", t.sub===0 ? "–" : (t.ship ? eur(t.ship) : "Δωρεάν"))
   + L("Σύνολο", eur(t.total), "tot");
}

// ---------- Εμφάνιση ----------
function setStatic(){
  const C = CONFIG;
  $("#logo").innerHTML = `<svg viewBox="0 0 22 30" aria-hidden="true"><path d="M11 0c3 4 4 6 4 8a4 4 0 0 1-8 0c0-2 1-4 4-8z" fill="#c98a1b"/><rect x="3" y="12" width="16" height="18" rx="3" fill="#2b1d14"/></svg>${C.SHOP_NAME}`;
  document.title = C.SHOP_NAME + " – Χειροποίητα κεριά";
  $("#fName").textContent = $("#fName2").textContent = C.SHOP_NAME;
  $("#fPh").textContent = C.PHONE; $("#fPh").href = "tel:" + C.PHONE.replace(/\s/g,"");
  $("#fEm").textContent = C.EMAIL; $("#fEm").href = "mailto:" + C.EMAIL;
  $("#fAd").textContent = C.ADDRESS; $("#fHr").textContent = C.HOURS;
  $("#yr").textContent = new Date().getFullYear();
  const free = `Δωρεάν μεταφορικά για παραγγελίες άνω των ${C.FREE_SHIP_FROM} €`;
  let bar = free, badges = `<span class="badge">${free}</span>`;
  if (promoActive()){
    bar += ` &nbsp;|&nbsp; <b>−${C.PROMO_PCT}% σε όλα τα προϊόντα, 10–15 Δεκεμβρίου</b>`;
    badges += `<span class="badge hot">−${C.PROMO_PCT}% έως 15 Δεκεμβρίου</span>`;
  } else if (now() < C.PROMO_START){
    const d = daysToPromo();
    bar += ` &nbsp;|&nbsp; <b>−${C.PROMO_PCT}% από 10 έως 15 Δεκεμβρίου (σε ${d} ${d==1?"μέρα":"μέρες"})</b>`;
    badges += `<span class="badge hot">−${C.PROMO_PCT}% στις 10–15 Δεκεμβρίου</span>`;
  }
  $("#bar").innerHTML = bar; $("#heroBadges").innerHTML = badges;
  const avg = REVIEWS.reduce((s,r)=>s+r.s,0)/REVIEWS.length;
  $("#avg").textContent = avg.toFixed(1).replace(".",",");
  $("#avgStars").textContent = "★".repeat(Math.round(avg)) + "☆".repeat(5-Math.round(avg));
  $("#avgN").textContent = `(${REVIEWS.length} αξιολογήσεις)`;
  $("#revs").innerHTML = REVIEWS.map(r => `<article class="rev"><div class="stars" aria-label="${r.s} στα 5">${"★".repeat(r.s)}${"☆".repeat(5-r.s)}</div><p>${r.t}</p><small><b>${r.n}</b> · ${r.d}</small></article>`).join("");
  const cats = ["Όλα", ...new Set(PRODUCTS.map(p=>p.c))];
  $("#filters").innerHTML = cats.map(c => `<button data-c="${c}" class="${c===cat?"on":""}">${c}</button>`).join("");
}
function renderProducts(){
  $("#grid").innerHTML = PRODUCTS.filter(p => cat==="Όλα" || p.c===cat).map(p => {
    const newP = promoActive() ? r2(p.p * (1 - CONFIG.PROMO_PCT/100)) : null;
    // ΑΛΛΑΞΕ: αντικατάστησε το placeholder (candle(p.col)) με <img src="..." alt="${p.n}"> για πραγματική φωτογραφία
    return `<article class="card"><div class="ph" style="background:${p.col}33">${candle(p.col)}</div>
      <div class="cb"><h3>${p.n}</h3><p>${p.d}</p>
      <div class="price">${newP ? `<s>${eur(p.p)}</s><span class="new">${eur(newP)}</span>` : eur(p.p)}</div>
      <button class="btn" data-add="${p.id}">Προσθήκη στο καλάθι</button></div></article>`;
  }).join("");
}
function renderCart(){
  const ids = Object.keys(cart), t = totals();
  $("#cnt").textContent = Object.values(cart).reduce((a,b)=>a+b,0);
  const lines = ids.map(id => { const p = PRODUCTS.find(x=>x.id==id);
    return `<div class="it"><div class="t"><b>${p.n}</b><br><small>${eur(p.p)}</small></div>
    <div class="qty"><button data-q="${id}" data-d="-1" aria-label="Λιγότερα">−</button><span>${cart[id]}</span><button data-q="${id}" data-d="1" aria-label="Περισσότερα">+</button></div>
    <button class="x" data-rm="${id}" aria-label="Αφαίρεση">✕</button></div>`; }).join("");
  $("#items").innerHTML = lines || "<p>Το καλάθι είναι άδειο.</p>";
  const missing = r2(CONFIG.FREE_SHIP_FROM - t.goods);
  $("#ship").innerHTML = ids.length ? `<div class="bar"><i style="width:${Math.min(100,t.goods/CONFIG.FREE_SHIP_FROM*100)}%"></i></div><small>${missing>0 ? `Σου λείπουν ${eur(missing)} για δωρεάν μεταφορικά` : "Έχεις δωρεάν μεταφορικά!"}</small>` : "";
  $("#cartTot").innerHTML = ids.length ? totalsHTML(t) : "";
  $("#sumItems").innerHTML = ids.length ? ids.map(id => {const p=PRODUCTS.find(x=>x.id==id);return `<div class="line"><span>${cart[id]} × ${p.n}</span><span>${eur(p.p*cart[id])}</span></div>`}).join("") : "<p>Πρόσθεσε προϊόντα για να δεις το σύνολο.</p>";
  $("#sumTot").innerHTML = ids.length ? totalsHTML(t) : "";
}
function drawer(open){
  $("#drawer").classList.toggle("open",open); $("#shade").classList.toggle("open",open);
  $("#drawer").setAttribute("aria-hidden", !open);
}

// ---------- Events ----------
document.addEventListener("click", e => {
  const t = e.target;
  if (t.dataset.add){ cart[t.dataset.add] = (cart[t.dataset.add]||0)+1; renderCart(); drawer(true); }
  if (t.dataset.q){ const id=t.dataset.q; cart[id]+=+t.dataset.d; if(cart[id]<=0) delete cart[id]; renderCart(); }
  if (t.dataset.rm){ delete cart[t.dataset.rm]; renderCart(); }
  if (t.dataset.c){ cat=t.dataset.c; setStatic(); renderProducts(); }
});
$("#openCart").onclick = () => drawer(true);
$("#closeCart").onclick = $("#shade").onclick = $("#toForm").onclick = () => drawer(false);
document.addEventListener("keydown", e => { if(e.key==="Escape") drawer(false); });
$("#burger").onclick = () => { const o=$("#menu").classList.toggle("open"); $("#burger").setAttribute("aria-expanded",o); };
$("#menu").onclick = () => $("#menu").classList.remove("open");
$("#same").onchange = e => $("#billBox").classList.toggle("hide", e.target.checked);
$("#gift").onchange = e => $("#giftBox").classList.toggle("hide", !e.target.checked);

// Έλεγχος επιστρέφοντος πελάτη
$("#retBtn").onclick = () => {
  const em = $("#retEmail").value.trim().toLowerCase(), m = $("#retMsg");
  if (!/^\S+@\S+\.\S+$/.test(em)){ m.innerHTML = `<div class="msg no">Γράψε ένα έγκυρο email.</div>`; return; }
  isReturning = CONFIG.RETURNING.includes(em);   // ΣΥΝΔΕΣΗ BACKEND: εδώ ελέγχεται η βάση πελατών
  if (!isReturning) m.innerHTML = `<div class="msg no">Δεν βρήκαμε προηγούμενη παραγγελία με αυτό το email.</div>`;
  else if (!promoActive()) m.innerHTML = `<div class="msg ok">Σε βρήκαμε. Η έκπτωση επιστρέφοντος πελάτη ισχύει στις 10–15 Δεκεμβρίου, μαζί με την προσφορά.</div>`;
  else m.innerHTML = `<div class="msg ok">Καλώς ξαναήρθες! Η έκπτωση επιστρέφοντος εφαρμόστηκε.</div>`;
  renderCart();
};

// ---------- Έλεγχος φόρμας ----------
const rules = {
  fn: v => v.trim().length>=2 || "Γράψε το όνομά σου.",
  ln: v => v.trim().length>=2 || "Γράψε το επώνυμό σου.",
  em: v => /^\S+@\S+\.\S+$/.test(v.trim()) || "Γράψε ένα έγκυρο email, π.χ. onoma@mail.gr.",
  ph: v => /^(\+30|0030)?\s?(69\d{8}|2\d{9})$/.test(v.replace(/[\s-]/g,"")) || "Γράψε έγκυρο ελληνικό τηλέφωνο (10 ψηφία).",
  sa: v => v.trim().length>=4 || "Γράψε οδό και αριθμό.",
  sc: v => v.trim().length>=2 || "Γράψε την πόλη.",
  sz: v => /^\d{5}$/.test(v.trim()) || "Ο Τ.Κ. έχει 5 ψηφία."
};
const billRules = {ba:rules.sa, bc:rules.sc, bz:rules.sz};
$("#f").addEventListener("submit", e => {
  e.preventDefault();
  const f = e.target; let ok = true;
  const all = {...rules, ...($("#same").checked ? {} : billRules)};
  Object.entries(all).forEach(([k,fn]) => {
    const inp = f.elements[k], res = fn(inp.value), span = inp.parentElement.querySelector(".err");
    inp.classList.toggle("bad", res!==true); span.textContent = res===true ? "" : res; if(res!==true) ok=false;
  });
  const tc = f.elements.tc.checked; $("#tcErr").textContent = tc ? "" : "Πρέπει να αποδεχτείς τους όρους."; if(!tc) ok=false;
  const r = $("#result");
  if (!Object.keys(cart).length){ r.innerHTML = `<div class="msg no">Το καλάθι είναι άδειο. Πρόσθεσε ένα προϊόν.</div>`; return; }
  if (!ok){ r.innerHTML = `<div class="msg no">Διόρθωσε τα πεδία που σημειώνονται με κόκκινο.</div>`; return; }
  // ΣΥΝΔΕΣΗ BACKEND: εδώ στέλνεις την παραγγελία (fetch προς server, Formspree, EmailJS κ.λπ.)
  const t = totals();
  r.innerHTML = `<div class="msg ok">Ευχαριστούμε, ${f.elements.fn.value.trim()}! Η παραγγελία σου καταχωρήθηκε (σύνολο ${eur(t.total)}). Θα επικοινωνήσουμε σύντομα στο ${f.elements.em.value.trim()}.</div>`;
  cart = {}; renderCart(); f.reset(); $("#billBox").classList.add("hide"); $("#giftBox").classList.add("hide");
  isReturning = false; $("#retMsg").innerHTML = "";
});

setStatic(); renderProducts(); renderCart();
</script>
</body>
</html>
