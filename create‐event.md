from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>HCCGC Website Support Operations Guide</title>
<meta name="description" content="Detailed support operations reference guide for creating and maintaining HCCGC website events and RSVP forms." />
<style>
    :root{
        --bg:#fffaf3;
        --paper:#ffffff;
        --paper-2:#fff5e8;
        --ink:#2f2117;
        --muted:#745f50;
        --maroon:#7d2f17;
        --maroon-2:#5f2414;
        --saffron:#c96a1b;
        --saffron-2:#e38b2e;
        --gold:#e0a12d;
        --line:rgba(112,63,28,.16);
        --green:#2d7a54;
        --red:#a13b34;
        --shadow:0 18px 55px rgba(92,48,18,.12);
        --shadow-sm:0 8px 28px rgba(92,48,18,.09);
        --radius:22px;
        --max:1240px;
    }

    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
        margin:0;
        font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
        color:var(--ink);
        background:
            radial-gradient(circle at 5% 0%,rgba(224,161,45,.16),transparent 23%),
            radial-gradient(circle at 95% 5%,rgba(125,47,23,.08),transparent 20%),
            var(--bg);
        line-height:1.62;
    }

    a{color:inherit}
    img{max-width:100%;display:block}

    .top-strip{
        height:7px;
        background:linear-gradient(90deg,var(--maroon),var(--saffron),var(--gold),var(--saffron),var(--maroon));
    }

    .shell{
        width:min(calc(100% - 30px),var(--max));
        margin:0 auto;
    }

    .hero{
        padding:34px 0 24px;
    }

    .hero-card{
        position:relative;
        overflow:hidden;
        border-radius:34px;
        background:
            linear-gradient(135deg,rgba(82,28,11,.92),rgba(149,61,19,.92)),
            var(--maroon);
        color:#fff;
        box-shadow:var(--shadow);
        min-height:385px;
        border:1px solid rgba(255,255,255,.12);
    }

    .hero-card::before,
    .hero-card::after{
        content:"";
        position:absolute;
        border-radius:50%;
        border:1px solid rgba(255,255,255,.12);
    }

    .hero-card::before{width:420px;height:420px;right:-160px;top:-200px}
    .hero-card::after{width:280px;height:280px;right:40px;bottom:-180px}

    .hero-inner{
        position:relative;
        z-index:2;
        display:grid;
        grid-template-columns:1.35fr .65fr;
        gap:38px;
        align-items:center;
        padding:42px;
    }

    .brand-row{
        display:flex;
        align-items:center;
        gap:18px;
        margin-bottom:26px;
    }

    .logo-shell{
        width:92px;
        height:92px;
        background:#fff;
        border-radius:24px;
        display:grid;
        place-items:center;
        box-shadow:0 12px 30px rgba(0,0,0,.16);
        padding:9px;
        flex:0 0 auto;
    }

    .logo-shell img{
        max-width:100%;
        max-height:100%;
        object-fit:contain;
        border-radius:14px;
    }

    .logo-fallback{
        width:100%;
        height:100%;
        border-radius:16px;
        display:none;
        place-items:center;
        background:linear-gradient(145deg,#fff9ed,#ffe5bf);
        color:var(--maroon);
        text-align:center;
        font-family:Georgia,"Times New Roman",serif;
        font-weight:800;
        font-size:14px;
        line-height:1.05;
        letter-spacing:.04em;
    }

    .logo-fallback .om{
        display:block;
        font-size:35px;
        color:var(--saffron);
        line-height:1;
        margin-bottom:5px;
    }

    .brand-copy strong{
        display:block;
        font-size:1.08rem;
        letter-spacing:.015em;
    }

    .brand-copy span{
        color:rgba(255,255,255,.76);
        font-size:.92rem;
    }

    .eyebrow{
        display:inline-flex;
        align-items:center;
        gap:9px;
        background:rgba(255,255,255,.11);
        border:1px solid rgba(255,255,255,.17);
        border-radius:999px;
        padding:8px 13px;
        font-size:.78rem;
        font-weight:800;
        text-transform:uppercase;
        letter-spacing:.08em;
        margin-bottom:17px;
    }

    .hero h1{
        margin:0;
        max-width:800px;
        font-family:Georgia,"Times New Roman",serif;
        font-size:clamp(2.35rem,5vw,4.65rem);
        line-height:.98;
        letter-spacing:-.035em;
    }

    .hero .lead{
        max-width:780px;
        margin:22px 0 0;
        color:rgba(255,255,255,.87);
        font-size:1.06rem;
    }

    .quick-path{
        margin-top:26px;
        display:flex;
        gap:8px;
        flex-wrap:wrap;
        align-items:center;
    }

    .path-pill{
        background:#fff;
        color:var(--maroon);
        border-radius:999px;
        padding:9px 14px;
        font-weight:800;
        font-size:.89rem;
        box-shadow:0 8px 20px rgba(0,0,0,.08);
    }

    .path-arrow{
        color:#ffd99d;
        font-weight:900;
    }

    .hero-side{
        background:rgba(255,255,255,.10);
        border:1px solid rgba(255,255,255,.17);
        border-radius:27px;
        padding:23px;
        backdrop-filter:blur(8px);
    }

    .hero-side h2{
        margin:0 0 13px;
        font-size:1.05rem;
    }

    .hero-side ul{
        margin:0;
        padding:0;
        list-style:none;
        display:grid;
        gap:10px;
    }

    .hero-side li{
        display:flex;
        align-items:flex-start;
        gap:10px;
        color:rgba(255,255,255,.87);
        font-size:.92rem;
    }

    .hero-side li::before{
        content:"✓";
        width:22px;
        height:22px;
        border-radius:50%;
        background:rgba(255,255,255,.14);
        display:grid;
        place-items:center;
        flex:0 0 22px;
        font-size:.75rem;
        margin-top:1px;
    }

    .layout{
        display:grid;
        grid-template-columns:280px minmax(0,1fr);
        gap:28px;
        padding:22px 0 72px;
        align-items:start;
    }

    .sidebar{
        position:sticky;
        top:18px;
        background:rgba(255,255,255,.88);
        backdrop-filter:blur(10px);
        border:1px solid var(--line);
        box-shadow:var(--shadow-sm);
        border-radius:22px;
        padding:18px;
    }

    .sidebar h3{
        margin:0 0 10px;
        color:var(--maroon);
        font-size:.92rem;
        text-transform:uppercase;
        letter-spacing:.07em;
    }

    .sidebar nav{
        display:grid;
        gap:4px;
    }

    .sidebar a{
        text-decoration:none;
        color:var(--muted);
        padding:9px 10px;
        border-radius:11px;
        font-size:.9rem;
        font-weight:700;
    }

    .sidebar a:hover{
        background:var(--paper-2);
        color:var(--maroon);
    }

    .sidebar .tiny-note{
        margin-top:13px;
        padding-top:13px;
        border-top:1px solid var(--line);
        color:var(--muted);
        font-size:.76rem;
    }

    main{
        min-width:0;
    }

    .section{
        margin-bottom:26px;
        scroll-margin-top:22px;
    }

    .section-card{
        background:rgba(255,255,255,.95);
        border:1px solid var(--line);
        border-radius:var(--radius);
        box-shadow:var(--shadow-sm);
        overflow:hidden;
    }

    .section-head{
        padding:27px 30px 20px;
        border-bottom:1px solid var(--line);
        background:linear-gradient(180deg,#fff,#fffaf5);
    }

    .section-kicker{
        display:inline-flex;
        padding:6px 10px;
        border-radius:999px;
        background:rgba(201,106,27,.11);
        color:var(--saffron);
        font-weight:900;
        font-size:.73rem;
        letter-spacing:.08em;
        text-transform:uppercase;
    }

    .section-head h2{
        margin:11px 0 7px;
        color:var(--maroon);
        font-family:Georgia,"Times New Roman",serif;
        font-size:clamp(1.7rem,3vw,2.35rem);
        line-height:1.08;
    }

    .section-head p{
        margin:0;
        color:var(--muted);
        max-width:900px;
    }

    .section-body{
        padding:28px 30px 32px;
    }

    .flow-grid{
        display:grid;
        grid-template-columns:repeat(5,1fr);
        gap:12px;
    }

    .flow-step{
        position:relative;
        min-height:142px;
        background:linear-gradient(180deg,#fff9ef,#fff);
        border:1px solid var(--line);
        border-radius:17px;
        padding:18px;
    }

    .flow-step .num{
        width:36px;height:36px;border-radius:12px;
        display:grid;place-items:center;
        background:linear-gradient(135deg,var(--saffron),var(--gold));
        color:#fff;font-weight:900;
        margin-bottom:12px;
    }

    .flow-step strong{display:block;color:var(--maroon);font-size:.96rem}
    .flow-step span{display:block;color:var(--muted);font-size:.84rem;margin-top:6px;line-height:1.45}

    .callout{
        border-radius:17px;
        padding:18px 20px;
        margin:20px 0 0;
        border:1px solid;
    }

    .callout strong{display:block;margin-bottom:4px}
    .callout.info{background:#fff8eb;border-color:#efd2a5;color:#684521}
    .callout.warn{background:#fff2ef;border-color:#edc5be;color:#73382f}
    .callout.success{background:#eff8f3;border-color:#bfe0cd;color:#275c42}

    .screen-figure{
        margin:24px 0 0;
    }

    .screen-caption{
        display:flex;
        justify-content:space-between;
        align-items:center;
        gap:12px;
        flex-wrap:wrap;
        margin-bottom:10px;
    }

    .screen-caption strong{
        color:var(--maroon);
        font-size:.94rem;
    }

    .mock-badge{
        display:inline-flex;
        align-items:center;
        gap:6px;
        background:#fff4df;
        border:1px solid #eed2a8;
        color:#8d561b;
        font-size:.72rem;
        font-weight:900;
        padding:6px 10px;
        border-radius:999px;
        text-transform:uppercase;
        letter-spacing:.06em;
    }

    .screen{
        border-radius:18px;
        overflow:hidden;
        border:1px solid rgba(37,41,48,.16);
        background:#f5f6f8;
        box-shadow:0 16px 42px rgba(32,30,29,.13);
    }

    .browser-top{
        height:42px;
        display:flex;
        align-items:center;
        gap:8px;
        padding:0 14px;
        background:#eceef2;
        border-bottom:1px solid #dfe2e7;
    }

    .dot{width:10px;height:10px;border-radius:50%;background:#c8cbd0}
    .addressbar{
        margin-left:6px;
        height:24px;
        border-radius:8px;
        background:#fff;
        border:1px solid #d8dbe0;
        flex:1;
        color:#959aa3;
        display:flex;
        align-items:center;
        padding:0 10px;
        font-size:.68rem;
    }

    .admin-ui{
        min-height:360px;
        display:grid;
        grid-template-columns:190px 1fr;
        background:#f6f7f9;
    }

    .admin-side{
        background:#2f261f;
        color:#fff;
        padding:22px 14px;
    }

    .admin-logo{
        display:flex;align-items:center;gap:8px;
        font-weight:900;font-size:.82rem;
        padding:0 7px 17px;
        border-bottom:1px solid rgba(255,255,255,.1);
        margin-bottom:13px;
    }

    .admin-side .item{
        padding:10px;
        border-radius:9px;
        color:rgba(255,255,255,.72);
        font-size:.78rem;
        font-weight:700;
        margin-bottom:4px;
    }

    .admin-side .item.active{
        background:linear-gradient(135deg,var(--saffron),#a64d18);
        color:#fff;
    }

    .admin-main{
        padding:23px;
        min-width:0;
    }

    .admin-main h4{
        margin:0 0 17px;
        font-size:1.06rem;
        color:#32343a;
    }

    .toolbar{
        display:flex;
        justify-content:space-between;
        align-items:center;
        gap:10px;
        margin-bottom:15px;
    }

    .mock-btn{
        display:inline-flex;
        align-items:center;
        justify-content:center;
        padding:9px 13px;
        border-radius:9px;
        background:var(--saffron);
        color:#fff;
        font-size:.76rem;
        font-weight:900;
    }

    .mock-table{
        background:#fff;
        border:1px solid #e0e3e8;
        border-radius:12px;
        overflow:hidden;
    }

    .mock-row{
        display:grid;
        grid-template-columns:1.3fr .75fr .75fr .6fr;
        gap:8px;
        padding:12px;
        border-bottom:1px solid #eceef1;
        font-size:.72rem;
        color:#666c76;
    }
    .mock-row:last-child{border-bottom:none}
    .mock-row.header{background:#f7f8fa;font-weight:900;color:#444952}

    .mock-form{
        background:#fff;
        border:1px solid #e0e3e8;
        border-radius:14px;
        padding:18px;
    }

    .form-grid{
        display:grid;
        grid-template-columns:1fr 1fr;
        gap:12px;
    }

    .field{
        display:grid;
        gap:5px;
    }
    .field.full{grid-column:1/-1}
    .field label{
        font-size:.68rem;
        font-weight:900;
        color:#52565e;
    }
    .fieldbox{
        min-height:34px;
        background:#fbfbfc;
        border:1px solid #dfe2e7;
        border-radius:8px;
        padding:7px 9px;
        color:#9a9fa7;
        font-size:.69rem;
    }
    .fieldbox.large{min-height:70px}

    .google-ui{
        min-height:360px;
        background:#f7f4fb;
        padding:24px;
    }
    .google-card{
        width:min(100%,650px);
        margin:0 auto;
        background:#fff;
        border:1px solid #ddd8e8;
        border-radius:13px;
        overflow:hidden;
        box-shadow:0 8px 24px rgba(74,54,99,.1);
    }
    .purple-line{height:8px;background:#7048a8}
    .google-head{padding:20px;border-bottom:1px solid #ece8f1}
    .google-head h4{margin:0 0 6px;font-size:1.12rem;color:#2e2934}
    .google-head p{margin:0;color:#736d7b;font-size:.75rem}
    .q{padding:15px 20px;border-bottom:1px solid #eeeaf2}
    .q strong{display:block;font-size:.77rem;color:#403946;margin-bottom:8px}
    .line-input{height:20px;border-bottom:1px solid #c9c3cf;width:60%}
    .radio-line{display:flex;gap:8px;align-items:center;color:#7f7985;font-size:.72rem;margin-top:7px}
    .radio{width:13px;height:13px;border-radius:50%;border:1px solid #9992a1}

    .public-ui{
        min-height:350px;
        background:#fffaf3;
    }
    .public-nav{
        min-height:62px;
        padding:12px 22px;
        display:flex;
        align-items:center;
        justify-content:space-between;
        gap:15px;
        border-bottom:1px solid var(--line);
        background:#fff;
    }
    .public-brand{font-weight:900;color:var(--maroon);font-size:.78rem}
    .public-links{display:flex;gap:12px;color:#786455;font-size:.68rem;font-weight:700}
    .event-public-card{
        width:min(90%,650px);
        margin:28px auto;
        background:#fff;
        border:1px solid var(--line);
        border-radius:18px;
        padding:23px;
        box-shadow:var(--shadow-sm);
    }
    .event-public-card .tag{
        display:inline-flex;
        background:#fff0dc;
        color:var(--saffron);
        border-radius:999px;
        padding:5px 9px;
        font-size:.65rem;
        font-weight:900;
        text-transform:uppercase;
    }
    .event-public-card h4{margin:12px 0 7px;color:var(--maroon);font-size:1.3rem}
    .event-public-card p{margin:0 0 13px;color:#786455;font-size:.76rem}
    .event-meta{
        display:grid;
        grid-template-columns:repeat(3,1fr);
        gap:8px;
        margin:14px 0;
    }
    .meta{
        background:#fff8ee;
        border:1px solid var(--line);
        border-radius:10px;
        padding:10px;
        font-size:.68rem;
        color:#665244;
    }

    .two-col{
        display:grid;
        grid-template-columns:1fr 1fr;
        gap:18px;
    }

    .data-card{
        border:1px solid var(--line);
        border-radius:16px;
        padding:18px;
        background:linear-gradient(180deg,#fff,#fffaf5);
    }

    .data-card h3{
        margin:0 0 11px;
        color:var(--maroon);
        font-size:1rem;
    }

    .data-card p,
    .data-card li{
        color:var(--muted);
        font-size:.91rem;
    }

    .data-card ul,
    .data-card ol{
        margin:0;
        padding-left:20px;
    }

    .data-card li+li{margin-top:7px}

    .field-table{
        width:100%;
        border-collapse:separate;
        border-spacing:0;
        border:1px solid var(--line);
        border-radius:15px;
        overflow:hidden;
        margin-top:10px;
    }
    .field-table th,
    .field-table td{
        padding:12px 14px;
        text-align:left;
        vertical-align:top;
        border-bottom:1px solid var(--line);
        font-size:.87rem;
    }
    .field-table tr:last-child td{border-bottom:none}
    .field-table th{
        background:#fff3e3;
        color:var(--maroon);
        font-size:.78rem;
        text-transform:uppercase;
        letter-spacing:.05em;
    }
    .field-table td:first-child{font-weight:900;color:#513929;width:22%}
    .field-table td{color:var(--muted)}

    .checklist{
        display:grid;
        grid-template-columns:1fr 1fr;
        gap:10px 16px;
    }

    .check-item{
        display:flex;
        align-items:flex-start;
        gap:10px;
        padding:11px 12px;
        border:1px solid var(--line);
        border-radius:12px;
        background:#fffdf9;
        color:var(--muted);
        font-size:.87rem;
    }
    .check-item::before{
        content:"";
        width:17px;height:17px;
        border:2px solid #c9a782;
        border-radius:5px;
        flex:0 0 auto;
        margin-top:2px;
        background:#fff;
    }

    .code-template{
        background:#2b2420;
        color:#f7e9d7;
        border-radius:15px;
        padding:18px;
        overflow:auto;
        font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
        font-size:.82rem;
        line-height:1.6;
        white-space:pre-wrap;
    }

    details{
        border:1px solid var(--line);
        border-radius:14px;
        background:#fffdf9;
        overflow:hidden;
    }
    details+details{margin-top:10px}
    summary{
        cursor:pointer;
        padding:14px 16px;
        font-weight:900;
        color:var(--maroon);
        background:#fff8ee;
    }
    details .detail-body{
        padding:14px 16px 17px;
        color:var(--muted);
        font-size:.9rem;
    }

    .photo-strip{
        display:grid;
        grid-template-columns:repeat(3,1fr);
        gap:12px;
        margin-top:20px;
    }
    .photo{
        position:relative;
        min-height:180px;
        border-radius:16px;
        overflow:hidden;
        background:#eee;
        border:1px solid var(--line);
    }
    .photo img{
        width:100%;height:100%;object-fit:cover;
        position:absolute;inset:0;
    }
    .photo span{
        position:absolute;
        left:10px;bottom:10px;
        background:rgba(35,27,21,.73);
        color:#fff;
        border-radius:999px;
        padding:5px 9px;
        font-size:.68rem;
        font-weight:800;
        backdrop-filter:blur(4px);
    }

    .footer{
        padding:0 0 42px;
    }
    .footer-card{
        background:#30241d;
        color:#fff;
        border-radius:22px;
        padding:24px 26px;
        display:flex;
        justify-content:space-between;
        align-items:center;
        gap:18px;
        flex-wrap:wrap;
    }
    .footer-card strong{display:block}
    .footer-card span{color:rgba(255,255,255,.68);font-size:.82rem}

    .print-btn{
        appearance:none;
        border:1px solid rgba(255,255,255,.25);
        background:rgba(255,255,255,.1);
        color:#fff;
        border-radius:999px;
        padding:10px 14px;
        font-weight:800;
        cursor:pointer;
    }

    @media(max-width:1050px){
        .layout{grid-template-columns:1fr}
        .sidebar{position:relative;top:auto}
        .sidebar nav{grid-template-columns:repeat(3,1fr)}
        .hero-inner{grid-template-columns:1fr}
        .flow-grid{grid-template-columns:repeat(2,1fr)}
    }

    @media(max-width:760px){
        .hero-inner{padding:27px}
        .layout{padding-top:10px}
        .sidebar nav{grid-template-columns:1fr 1fr}
        .section-head,.section-body{padding-left:20px;padding-right:20px}
        .two-col,.checklist,.photo-strip{grid-template-columns:1fr}
        .flow-grid{grid-template-columns:1fr}
        .admin-ui{grid-template-columns:115px 1fr}
        .admin-side{padding:15px 8px}
        .admin-side .item{font-size:.64rem;padding:8px 6px}
        .admin-main{padding:14px}
        .form-grid{grid-template-columns:1fr}
        .field.full{grid-column:auto}
        .event-meta{grid-template-columns:1fr}
        .mock-row{grid-template-columns:1fr .7fr}
        .mock-row > :nth-child(3),
        .mock-row > :nth-child(4){display:none}
    }

    @media print{
        body{background:#fff}
        .top-strip,.sidebar,.print-btn{display:none!important}
        .shell{width:100%;max-width:none}
        .hero{padding:0 0 18px}
        .hero-card{box-shadow:none;border-radius:0}
        .layout{display:block;padding:0}
        .section-card{box-shadow:none;break-inside:avoid}
        .screen{box-shadow:none}
        a{text-decoration:none}
    }
</style>
</head>
<body>
<div class="top-strip"></div>

<header class="hero">
    <div class="shell">
        <section class="hero-card">
            <div class="hero-inner">
                <div>
                    <div class="brand-row">
                        <div class="logo-shell">
                            <img
                                src="https://www.hccgc.org/hccgc-logo.jpeg"
                                alt="HCCGC logo"
                                onerror="this.style.display='none';document.getElementById('logoFallback').style.display='grid';"
                            />
                            <div id="logoFallback" class="logo-fallback" aria-label="HCCGC logo fallback">
                                <div><span class="om">ॐ</span>HCCGC</div>
                            </div>
                        </div>
                        <div class="brand-copy">
                            <strong>Hindu Community Center of Greater Cincinnati</strong>
                            <span>Website Support Operations</span>
                        </div>
                    </div>

                    <div class="eyebrow">Internal Reference Guide · Event Operations</div>
                    <h1>Creating, publishing, and supporting HCCGC website events.</h1>
                    <p class="lead">
                        A step-by-step operating guide for the Website Management workflow, Event Single Occurrence setup,
                        Google Forms RSVP creation, publishing checks, updates, and troubleshooting.
                    </p>

                    <div class="quick-path" aria-label="Primary navigation path">
                        <span class="path-pill">Website Management</span>
                        <span class="path-arrow">→</span>
                        <span class="path-pill">Manage Events</span>
                        <span class="path-arrow">→</span>
                        <span class="path-pill">Add Event</span>
                        <span class="path-arrow">→</span>
                        <span class="path-pill">Event Single Occurrence</span>
                    </div>
                </div>

                <aside class="hero-side">
                    <h2>Minimum event information</h2>
                    <ul>
                        <li>Official event name and description</li>
                        <li>Event date and category</li>
                        <li>Start time and end time</li>
                        <li>Approved attendee cost</li>
                        <li>RSVP requirement and RSVP URL</li>
                        <li>Public-site verification after publishing</li>
                    </ul>
                </aside>
            </div>
        </section>
    </div>
</header>

<div class="shell layout">
    <aside class="sidebar">
        <h3>Guide Contents</h3>
        <nav>
            <a href="#workflow">1. Quick Workflow</a>
            <a href="#navigate">2. Manage Events</a>
            <a href="#single">3. Single Occurrence</a>
            <a href="#fields">4. Event Fields</a>
            <a href="#rsvp">5. RSVP / Google Form</a>
            <a href="#publish">6. Publish & Verify</a>
            <a href="#updates">7. Updates & Cancellations</a>
            <a href="#issues">8. Troubleshooting</a>
            <a href="#templates">9. Templates</a>
            <a href="#gaps">10. Items to Confirm</a>
        </nav>
        <div class="tiny-note">
            Interface mockups in this guide are illustrative and use only the workflow labels supplied for HCCGC support operations.
        </div>
    </aside>

    <main>
        <section class="section" id="workflow">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">01 · Workflow</span>
                    <h2>New Event — Start to Finish</h2>
                    <p>Use this sequence every time a new one-time HCCGC event must be created.</p>
                </div>
                <div class="section-body">
                    <div class="flow-grid">
                        <div class="flow-step"><div class="num">1</div><strong>Open Event Management</strong><span>Website Management → Manage Events.</span></div>
                        <div class="flow-step"><div class="num">2</div><strong>Add Event</strong><span>Click Add Event and use Event Single Occurrence for a one-time event.</span></div>
                        <div class="flow-step"><div class="num">3</div><strong>Enter Event Details</strong><span>Name, description, date, category, times, cost, and RSVP URL.</span></div>
                        <div class="flow-step"><div class="num">4</div><strong>Create RSVP</strong><span>If registration is required, create and test a Google Form respondent link.</span></div>
                        <div class="flow-step"><div class="num">5</div><strong>Publish & Test</strong><span>Save/publish, open the public event page, and test every detail and link.</span></div>
                    </div>

                    <div class="callout info">
                        <strong>Core support rule</strong>
                        Website information and the RSVP form must remain synchronized. Date, time, cost, registration instructions, and deadlines should not conflict.
                    </div>

                    <div class="photo-strip">
                        <div class="photo">
                            <img src="https://www.hccgc.org/big-room.jpeg" alt="HCCGC facility room" />
                            <span>HCCGC facility</span>
                        </div>
                        <div class="photo">
                            <img src="https://www.hccgc.org/shakha-room.jpeg" alt="HCCGC facility room" />
                            <span>HCCGC facility</span>
                        </div>
                        <div class="photo">
                            <img src="https://www.hccgc.org/room-2.jpeg" alt="HCCGC facility room" />
                            <span>HCCGC facility</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="navigate">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">02 · Navigation</span>
                    <h2>Website Management → Manage Events</h2>
                    <p>Begin in the HCCGC website administration area and navigate to event management.</p>
                </div>
                <div class="section-body">
                    <div class="two-col">
                        <div class="data-card">
                            <h3>Steps</h3>
                            <ol>
                                <li>Access the HCCGC website management/admin area.</li>
                                <li>Open the <strong>Website Management</strong> tab.</li>
                                <li>Click <strong>Manage Events</strong>.</li>
                                <li>Review existing events to avoid duplicates.</li>
                                <li>Click <strong>Add Event</strong>.</li>
                            </ol>
                        </div>
                        <div class="data-card">
                            <h3>Before clicking Add Event</h3>
                            <ul>
                                <li>Official event name</li>
                                <li>Description</li>
                                <li>Date and category</li>
                                <li>Start and end times</li>
                                <li>Approved cost</li>
                                <li>RSVP requirement</li>
                                <li>Existing RSVP URL, if one already exists</li>
                            </ul>
                        </div>
                    </div>

                    <figure class="screen-figure">
                        <div class="screen-caption">
                            <strong>Screen 1 — Manage Events navigation</strong>
                            <span class="mock-badge">Illustrative mockup</span>
                        </div>
                        <div class="screen">
                            <div class="browser-top">
                                <span class="dot"></span><span class="dot"></span><span class="dot"></span>
                                <div class="addressbar">HCCGC website administration</div>
                            </div>
                            <div class="admin-ui">
                                <div class="admin-side">
                                    <div class="admin-logo">ॐ HCCGC</div>
                                    <div class="item">Dashboard</div>
                                    <div class="item active">Website Management</div>
                                    <div class="item">Manage Events</div>
                                    <div class="item">Other Management</div>
                                </div>
                                <div class="admin-main">
                                    <div class="toolbar">
                                        <h4>Manage Events</h4>
                                        <span class="mock-btn">+ Add Event</span>
                                    </div>
                                    <div class="mock-table">
                                        <div class="mock-row header"><div>Event</div><div>Date</div><div>Category</div><div>Action</div></div>
                                        <div class="mock-row"><div>Existing Event</div><div>Event Date</div><div>Category</div><div>Edit</div></div>
                                        <div class="mock-row"><div>Existing Event</div><div>Event Date</div><div>Category</div><div>Edit</div></div>
                                        <div class="mock-row"><div>Existing Event</div><div>Event Date</div><div>Category</div><div>Edit</div></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </figure>
                </div>
            </div>
        </section>

        <section class="section" id="single">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">03 · Event Type</span>
                    <h2>Use Event Single Occurrence for a one-time event</h2>
                    <p>This workflow applies to events taking place on one specific date rather than a recurring series.</p>
                </div>
                <div class="section-body">
                    <div class="callout success">
                        <strong>Required event mode</strong>
                        For a one-time event, complete the event information under <strong>Event Single Occurrence</strong>.
                    </div>

                    <figure class="screen-figure">
                        <div class="screen-caption">
                            <strong>Screen 2 — Add Event / Event Single Occurrence</strong>
                            <span class="mock-badge">Illustrative mockup</span>
                        </div>
                        <div class="screen">
                            <div class="browser-top">
                                <span class="dot"></span><span class="dot"></span><span class="dot"></span>
                                <div class="addressbar">Website Management / Manage Events / Add Event</div>
                            </div>
                            <div class="admin-ui">
                                <div class="admin-side">
                                    <div class="admin-logo">ॐ HCCGC</div>
                                    <div class="item active">Manage Events</div>
                                    <div class="item">Event List</div>
                                    <div class="item">Add Event</div>
                                </div>
                                <div class="admin-main">
                                    <h4>Add Event · Event Single Occurrence</h4>
                                    <div class="mock-form">
                                        <div class="form-grid">
                                            <div class="field full"><label>Event Name</label><div class="fieldbox">Official public event name</div></div>
                                            <div class="field full"><label>Description</label><div class="fieldbox large">Public-facing event description</div></div>
                                            <div class="field"><label>Date</label><div class="fieldbox">Event date</div></div>
                                            <div class="field"><label>Category</label><div class="fieldbox">Select category</div></div>
                                            <div class="field"><label>Start Time</label><div class="fieldbox">Start time</div></div>
                                            <div class="field"><label>End Time</label><div class="fieldbox">End time</div></div>
                                            <div class="field"><label>Cost</label><div class="fieldbox">Approved cost</div></div>
                                            <div class="field"><label>RSVP URL</label><div class="fieldbox">Google Form respondent link</div></div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </figure>
                </div>
            </div>
        </section>

        <section class="section" id="fields">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">04 · Field Reference</span>
                    <h2>What to enter in every event field</h2>
                    <p>Use official organizer-provided information. Do not guess dates, times, prices, or categories.</p>
                </div>
                <div class="section-body">
                    <table class="field-table">
                        <thead><tr><th>Field</th><th>What to enter</th><th>Verification</th></tr></thead>
                        <tbody>
                            <tr>
                                <td>Event Name</td>
                                <td>Official, visitor-facing event title. Keep it short, clear, and consistently capitalized.</td>
                                <td>Check that the same event has not already been created under another name.</td>
                            </tr>
                            <tr>
                                <td>Description</td>
                                <td>Explain what the event is, who should attend, what will happen, cost, RSVP instructions, deadlines, and special requirements when applicable.</td>
                                <td>Remove internal notes and placeholders. Confirm it does not contradict the RSVP form.</td>
                            </tr>
                            <tr>
                                <td>Date</td>
                                <td>Official calendar date for the event.</td>
                                <td>Verify month, day, year, and day-of-week references in all materials.</td>
                            </tr>
                            <tr>
                                <td>Category</td>
                                <td>Select the category in the website interface that best represents the event.</td>
                                <td>The available category list has not been supplied; do not invent categories.</td>
                            </tr>
                            <tr>
                                <td>Start Time</td>
                                <td>Official attendee-facing event start time.</td>
                                <td>Verify AM/PM and match the RSVP form.</td>
                            </tr>
                            <tr>
                                <td>End Time</td>
                                <td>Official attendee-facing event end time.</td>
                                <td>Verify AM/PM, confirm it is after the start time, and match the RSVP form.</td>
                            </tr>
                            <tr>
                                <td>Cost</td>
                                <td>Approved event price. If the interface supports multiple attendee types, enter only organizer-approved prices.</td>
                                <td>Match website, RSVP form, and any payment instructions.</td>
                            </tr>
                            <tr>
                                <td>RSVP URL</td>
                                <td>Respondent-facing registration link, normally a Google Form when registration is required.</td>
                                <td>Test the link in a separate browser tab and confirm it is not an edit/admin/results URL.</td>
                            </tr>
                        </tbody>
                    </table>

                    <div class="callout warn">
                        <strong>Do not publish placeholders</strong>
                        A public event should not be created with guessed dates, guessed costs, guessed categories, internal planning text, or an untested RSVP link.
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="rsvp">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">05 · RSVP</span>
                    <h2>Create and connect a Google Form RSVP</h2>
                    <p>When registration is required, create a dedicated form, verify it, and place the respondent-facing URL in the event's RSVP URL field.</p>
                </div>
                <div class="section-body">
                    <div class="two-col">
                        <div class="data-card">
                            <h3>RSVP workflow</h3>
                            <ol>
                                <li>Determine whether registration is required.</li>
                                <li>Reuse an existing form only after confirming it belongs to the correct event.</li>
                                <li>If needed, create a new Google Form.</li>
                                <li>Add the approved registration questions.</li>
                                <li>Verify title, date, time, cost, and instructions.</li>
                                <li>Confirm the form is accepting responses.</li>
                                <li>Copy the respondent-facing share link.</li>
                                <li>Test it in a new browser tab.</li>
                                <li>Paste it into the website's RSVP URL field.</li>
                                <li>Test the public RSVP link again after publishing.</li>
                            </ol>
                        </div>
                        <div class="data-card">
                            <h3>Possible form fields</h3>
                            <p>Use only fields appropriate for the specific event and approved by the organizer.</p>
                            <ul>
                                <li>Full name</li>
                                <li>Email</li>
                                <li>Phone number</li>
                                <li>Number of attendees</li>
                                <li>Additional attendee names</li>
                                <li>Adult/child counts when relevant</li>
                                <li>Member status when relevant</li>
                                <li>Accessibility/accommodation request when relevant</li>
                                <li>Additional comments</li>
                            </ul>
                        </div>
                    </div>

                    <figure class="screen-figure">
                        <div class="screen-caption">
                            <strong>Screen 3 — Google Form RSVP</strong>
                            <span class="mock-badge">Illustrative mockup</span>
                        </div>
                        <div class="screen">
                            <div class="browser-top">
                                <span class="dot"></span><span class="dot"></span><span class="dot"></span>
                                <div class="addressbar">Google Forms · [Event Name] - RSVP</div>
                            </div>
                            <div class="google-ui">
                                <div class="google-card">
                                    <div class="purple-line"></div>
                                    <div class="google-head">
                                        <h4>[Event Name] - RSVP</h4>
                                        <p>Include confirmed event date, time, location, cost, deadline, and registration instructions.</p>
                                    </div>
                                    <div class="q"><strong>Full Name *</strong><div class="line-input"></div></div>
                                    <div class="q"><strong>Email Address *</strong><div class="line-input"></div></div>
                                    <div class="q"><strong>Number of Attendees *</strong><div class="radio-line"><span class="radio"></span> Event-specific response option</div></div>
                                    <div class="q"><strong>Additional Event-Specific Information</strong><div class="line-input"></div></div>
                                </div>
                            </div>
                        </div>
                    </figure>

                    <div class="callout info">
                        <strong>Use the respondent URL</strong>
                        Do not intentionally place a Google Forms edit URL, response spreadsheet URL, analytics/results URL, or unrelated form link in the RSVP URL field.
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="publish">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">06 · Publish</span>
                    <h2>Pre-publish review and public verification</h2>
                    <p>The event is not complete until the public page has been opened and checked after saving/publishing.</p>
                </div>
                <div class="section-body">
                    <h3 style="color:var(--maroon);margin-top:0;">Pre-publish checklist</h3>
                    <div class="checklist">
                        <div class="check-item">Event name is correct.</div>
                        <div class="check-item">Description is complete and public-facing.</div>
                        <div class="check-item">Event date is correct.</div>
                        <div class="check-item">Event category is selected.</div>
                        <div class="check-item">Start time is correct.</div>
                        <div class="check-item">End time is correct.</div>
                        <div class="check-item">Cost information is correct.</div>
                        <div class="check-item">RSVP requirement is clear.</div>
                        <div class="check-item">RSVP URL is entered when required.</div>
                        <div class="check-item">Website and Google Form information match.</div>
                        <div class="check-item">Google Form accepts responses.</div>
                        <div class="check-item">Respondent link opens successfully.</div>
                    </div>

                    <figure class="screen-figure">
                        <div class="screen-caption">
                            <strong>Screen 4 — Public event verification</strong>
                            <span class="mock-badge">Illustrative mockup</span>
                        </div>
                        <div class="screen">
                            <div class="browser-top">
                                <span class="dot"></span><span class="dot"></span><span class="dot"></span>
                                <div class="addressbar">hccgc.org · Upcoming Events</div>
                            </div>
                            <div class="public-ui">
                                <div class="public-nav">
                                    <div class="public-brand">HCCGC</div>
                                    <div class="public-links"><span>About</span><span>Initiatives</span><span>Upcoming Events</span><span>Contact</span></div>
                                </div>
                                <div class="event-public-card">
                                    <span class="tag">Event Category</span>
                                    <h4>Official Event Name</h4>
                                    <p>Public event description appears here. Confirm that it matches the approved event information and RSVP form.</p>
                                    <div class="event-meta">
                                        <div class="meta"><strong>Date</strong><br />Official event date</div>
                                        <div class="meta"><strong>Time</strong><br />Start – End</div>
                                        <div class="meta"><strong>Cost</strong><br />Approved cost</div>
                                    </div>
                                    <span class="mock-btn">RSVP / Register</span>
                                </div>
                            </div>
                        </div>
                    </figure>

                    <div class="callout warn">
                        <strong>Save/Publish label not documented</strong>
                        The exact final button name in the event-management interface has not been supplied. Use the available save/publish control, then verify the public event page.
                    </div>

                    <h3 style="color:var(--maroon);">Public-site verification</h3>
                    <div class="checklist">
                        <div class="check-item">Event appears in the expected public location.</div>
                        <div class="check-item">Title displays correctly.</div>
                        <div class="check-item">Description displays correctly.</div>
                        <div class="check-item">Date and times are correct.</div>
                        <div class="check-item">Category and cost are correct.</div>
                        <div class="check-item">RSVP link is visible when required.</div>
                        <div class="check-item">RSVP link opens the correct form.</div>
                        <div class="check-item">Desktop display is checked.</div>
                        <div class="check-item">Mobile display is checked when possible.</div>
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="updates">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">07 · Maintenance</span>
                    <h2>Updates, cancellations, and post-event maintenance</h2>
                    <p>When event information changes, update every public source that contains the changed information.</p>
                </div>
                <div class="section-body">
                    <div class="two-col">
                        <div class="data-card">
                            <h3>Update an existing event</h3>
                            <ol>
                                <li>Obtain the approved updated information.</li>
                                <li>Open Website Management → Manage Events.</li>
                                <li>Locate the existing event.</li>
                                <li>Use the available edit control.</li>
                                <li>Update only the fields that changed.</li>
                                <li>Update the Google Form when the same information appears there.</li>
                                <li>Save the changes.</li>
                                <li>Reopen the public page and verify.</li>
                            </ol>
                        </div>
                        <div class="data-card">
                            <h3>Cancellation</h3>
                            <ol>
                                <li>Confirm cancellation with the responsible event organizer.</li>
                                <li>Open the event in Manage Events.</li>
                                <li>Use the site's supported cancellation/unpublish/delete/status function according to HCCGC policy.</li>
                                <li>Update or close the RSVP form as appropriate.</li>
                                <li>Verify the public website reflects the cancellation.</li>
                            </ol>
                        </div>
                    </div>

                    <div class="callout warn">
                        <strong>Cancellation control is not yet documented</strong>
                        Insufficient data to verify whether the platform uses Cancel, Unpublish, Archive, Delete, or another event-status option.
                    </div>

                    <div class="data-card" style="margin-top:18px;">
                        <h3>After the event</h3>
                        <ul>
                            <li>Confirm whether the event should remain visible as a historical event.</li>
                            <li>Confirm whether the RSVP form should stop accepting responses.</li>
                            <li>Preserve registration responses according to HCCGC's data-retention process.</li>
                            <li>Remove or archive information only according to the organization's website policy.</li>
                            <li>Do not delete response data unless authorized.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="issues">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">08 · Support</span>
                    <h2>Common issues and resolution steps</h2>
                    <p>Use these checks before escalating an event or RSVP problem.</p>
                </div>
                <div class="section-body">
                    <details open>
                        <summary>RSVP link opens the wrong form</summary>
                        <div class="detail-body">Open the event in Manage Events, compare the RSVP URL with the correct respondent URL, replace the incorrect link, save the event, and retest from the public website.</div>
                    </details>
                    <details>
                        <summary>Google Form unexpectedly requires account access</summary>
                        <div class="detail-body">Review Google Forms access settings and confirm they match the intended audience and HCCGC's approved policy. The approved organization-wide access policy has not been supplied.</div>
                    </details>
                    <details>
                        <summary>Website and form show different dates or times</summary>
                        <div class="detail-body">Confirm the official event information with the organizer. Correct the website, correct the Google Form, check other public communications, and test again.</div>
                    </details>
                    <details>
                        <summary>Event cost is inconsistent</summary>
                        <div class="detail-body">Confirm the approved cost with the organizer, then update every public location that contains the price, including the website and RSVP form.</div>
                    </details>
                    <details>
                        <summary>Duplicate event appears</summary>
                        <div class="detail-body">Review Manage Events, identify the valid event record, and use the site's supported edit/delete/archive process. The exact duplicate-removal control is not documented.</div>
                    </details>
                    <details>
                        <summary>RSVP link does not work</summary>
                        <div class="detail-body">Open the URL directly, verify the form exists and accepts responses, check access permissions, replace the URL if needed, and retest from the public event page.</div>
                    </details>
                </div>
            </div>
        </section>

        <section class="section" id="templates">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">09 · Templates</span>
                    <h2>Reusable event and Google Form planning templates</h2>
                    <p>Collect information before entering it into production.</p>
                </div>
                <div class="section-body">
                    <h3 style="color:var(--maroon);">Event information template</h3>
                    <div class="code-template">Event Name:
Event Description:
Event Date:
Event Category:
Start Time:
End Time:

Cost:
- Attendee Type / Cost:
- Attendee Type / Cost:

RSVP Required: Yes / No
RSVP Form Name:
RSVP URL:
Registration Deadline:

Special Instructions:
Event Organizer:
Internal Contact:
Notes:</div>

                    <h3 style="color:var(--maroon);margin-top:24px;">Google Form planning template</h3>
                    <div class="code-template">Google Form Title:
[Event Name] - RSVP

Form Description:
Event:
Date:
Time:
Location:
Cost:
Registration Deadline:
Instructions:

Questions:
1. Full Name
2. Email
3. Phone Number
4. Number of Attendees
5. Additional Attendee Information
6. Other Event-Specific Questions

Confirmation Message:
[Approved HCCGC confirmation message]</div>

                    <div class="callout success">
                        <strong>Accuracy standard</strong>
                        Never guess an event date, time, cost, category, or registration link. Verify changes after editing and keep the website and RSVP form synchronized.
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="gaps">
            <div class="section-card">
                <div class="section-head">
                    <span class="section-kicker">10 · Documentation Gaps</span>
                    <h2>Platform details still requiring internal confirmation</h2>
                    <p>These items were not supplied in the current workflow and should be documented when confirmed.</p>
                </div>
                <div class="section-body">
                    <div class="checklist">
                        <div class="check-item">Exact website login URL</div>
                        <div class="check-item">User roles permitted to manage events</div>
                        <div class="check-item">Exact Save/Publish button name</div>
                        <div class="check-item">Event approval workflow</div>
                        <div class="check-item">Full list of event categories</div>
                        <div class="check-item">Rules for recurring events</div>
                        <div class="check-item">Supported cost/ticket structures</div>
                        <div class="check-item">Event image requirements</div>
                        <div class="check-item">Event location field requirements</div>
                        <div class="check-item">Cancellation workflow</div>
                        <div class="check-item">Archive/unpublish/delete policy</div>
                        <div class="check-item">Google Forms ownership policy</div>
                        <div class="check-item">Required RSVP questions</div>
                        <div class="check-item">HCCGC data-retention policy</div>
                        <div class="check-item">Who receives RSVP responses</div>
                        <div class="check-item">Whether confirmation emails are required</div>
                        <div class="check-item">Standard event naming convention</div>
                        <div class="check-item">Standard event description format</div>
                        <div class="check-item">Escalation contact for website issues</div>
                        <div class="check-item">Process for correcting production errors</div>
                    </div>

                    <div class="callout info">
                        <strong>Until confirmed</strong>
                        Do not invent platform-specific procedures for undocumented controls or policies.
                    </div>
                </div>
            </div>
        </section>
    </main>
</div>

<footer class="footer">
    <div class="shell">
        <div class="footer-card">
            <div>
                <strong>HCCGC Website Support Operations Guide</strong>
                <span>Event creation · RSVP · publishing · maintenance · troubleshooting</span>
            </div>
            <button class="print-btn" type="button" onclick="window.print()">Print / Save as PDF</button>
        </div>
    </div>
</footer>
</body>
</html>
'''

path = Path("/mnt/data/HCCGC_Website_Support_Operations_Guide.html")
path.write_text(html, encoding="utf-8")
print(f"Created: {path}")
print(f"Size: {path.stat().st_size:,} bytes")
