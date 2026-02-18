[index.html](https://github.com/user-attachments/files/25383696/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0066FF">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="CutPro ">
    <meta name="description" content="Optimizador de cortes - Versión 2.1">
    
    <title>CutPro - </title>
    
    <link rel="manifest" href="data:application/json;base64,eyJuYW1lIjoiQ3V0UHJvIERlbW8iLCJzaG9ydF9uYW1lIjoiQ3V0UHJvIiwiZGVzY3JpcHRpb24iOiJPcHRpbWl6YWRvciBkZSBjb3J0ZXMgLSBWZXJzaW9uIERlbW8iLCJzdGFydF91cmwiOiIuIiwiZGlzcGxheSI6InN0YW5kYWxvbmUiLCJiYWNrZ3JvdW5kX2NvbG9yIjoiI2ZmZmZmZiIsInRoZW1lX2NvbG9yIjoiIzAwNjZGRiJ9">
    
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #0066FF;
            --primary-dark: #0052CC;
            --primary-light: #3385FF;
            --background: #FFFFFF;
            --surface: #F5F5F5;
            --text: #000000;
            --text-light: #666666;
            --text-inverse: #FFFFFF;
            --border: #E0E0E0;
            --error: #FF3B30;
            --success: #34C759;
            --warning: #FF9500;
            --gold: #FFD700;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        
        html { height: 100%; overflow: hidden; }
        
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: var(--background);
            color: var(--text);
            line-height: 1.5;
            -webkit-font-smoothing: antialiased;
            height: 100%;
            overflow: hidden;
            position: fixed;
            width: 100%;
        }
        
        #app {
            max-width: 480px;
            margin: 0 auto;
            height: 100vh;
            height: 100dvh;
            position: relative;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }
        
        .app-content {
            flex: 1;
            overflow-y: auto;
            overflow-x: hidden;
            -webkit-overflow-scrolling: touch;
            padding-bottom: 80px;
        }
        
        /* BANNER Cutpro 2.1*/
        .Cutpro 2.1-banner {
            background: linear-gradient(90deg, var(--gold), #FFA500);
            color: #333;
            padding: 10px 16px;
            text-align: center;
            font-size: 13px;
            font-weight: 600;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .Cutpro 2.1-banner a {
            color: #000;
            text-decoration: underline;
            margin-left: 8px;
        }
        
        /* LÍMITE DE PROYECTOS */
        .limit-box {
            background: var(--surface);
            border-radius: 12px;
            padding: 16px;
            margin: 16px;
            text-align: center;
            border: 2px dashed var(--primary);
        }
        
        .limit-box .count {
            font-size: 32px;
            font-weight: 700;
            color: var(--primary);
        }
        
        .limit-box .label {
            font-size: 14px;
            color: var(--text-light);
            margin-top: 4px;
        }
        
        .limit-box.full {
            border-color: var(--error);
            background: #FFF5F5;
        }
        
        .limit-box.full .count {
            color: var(--error);
        }
        
        /* UPGRADE CTA */
        .upgrade-card {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            border-radius: 16px;
            padding: 24px;
            margin: 16px;
            text-align: center;
        }
        
        .upgrade-card h3 {
            font-size: 20px;
            margin-bottom: 8px;
        }
        
        .upgrade-card p {
            font-size: 14px;
            opacity: 0.9;
            margin-bottom: 16px;
        }
        
        .upgrade-card .price {
            font-size: 36px;
            font-weight: 700;
            margin-bottom: 4px;
        }
        
        .upgrade-card .price-period {
            font-size: 14px;
            opacity: 0.8;
            margin-bottom: 16px;
        }
        
        .upgrade-card .features {
            text-align: left;
            font-size: 14px;
            margin-bottom: 20px;
        }
        
        .upgrade-card .features li {
            margin-bottom: 8px;
            list-style: none;
        }
        
        .upgrade-card .features li:before {
            content: "✓ ";
            font-weight: bold;
        }
        
        .btn-upgrade {
            background: white;
            color: var(--primary);
            padding: 16px 32px;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 700;
            border: none;
            cursor: pointer;
            width: 100%;
        }
        
        /* BOTONES DE PAGO */
        .payment-options {
            display: grid;
            gap: 12px;
            margin-top: 16px;
        }
        
        .btn-payment {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            padding: 16px;
            border-radius: 12px;
            border: none;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            text-decoration: none;
        }
        
        .btn-mercadopago {
            background: #00B1EA;
            color: white;
        }
        
        .btn-paypal {
            background: #0070BA;
            color: white;
        }
        
        .btn-whatsApp {
            background: #25D366;
            color: white;
        }
        
        /* MARCA DE AGUA PDF */
        .watermark {
            position: fixed;
            bottom: 60px;
            right: 10px;
            background: rgba(0,102,255,0.1);
            color: var(--primary);
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            z-index: 50;
        }
        
        /* NAV TABS */
        .nav-tabs {
            position: fixed;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100%;
            max-width: 480px;
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(10px);
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-around;
            padding: var(--spacing-sm) 0 calc(var(--spacing-sm) + env(safe-area-inset-bottom));
            z-index: 100;
        }
        
        .nav-tab {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            padding: 8px 16px;
            border: none;
            background: none;
            color: var(--text-light);
            cursor: pointer;
            font-size: 11px;
            font-weight: 500;
            transition: all 0.2s;
            flex: 1;
        }
        
        .nav-tab i { font-size: 22px; }
        .nav-tab.active { color: var(--primary); }
        
        /* SCREENS */
        .screen {
            display: none;
            animation: fadeIn 0.3s ease;
            min-height: 100%;
        }
        
        .screen.active { display: block; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .container { padding: 16px; padding-top: max(16px, env(safe-area-inset-top)); }
        
        .header { margin-bottom: 24px; }
        .header h1 { font-size: 26px; font-weight: 700; margin-bottom: 4px; }
        .header p { color: var(--text-light); font-size: 15px; }
        
        .header-with-action {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
        }
        
        .header-with-back {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 24px;
        }
        
        .header-with-back h1 { flex: 1; font-size: 20px; }
        
        /* BOTONES */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 14px 20px;
            border-radius: 12px;
            border: none;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            touch-action: manipulation;
        }
        
        .btn:active { transform: scale(0.98); }
        
        .btn-primary {
            background: var(--primary);
            color: white;
            box-shadow: 0 4px 14px rgba(0,102,255,0.4);
        }
        
        .btn-secondary { background: var(--surface); color: var(--text); }
        .btn-success { background: var(--success); color: white; }
        .btn-ghost { color: var(--text); padding: 8px; background: none; }
        .btn-icon { width: 48px; height: 48px; padding: 0; }
        .btn-large { padding: 16px 32px; font-size: 16px; }
        .btn-optimize { width: 100%; margin-bottom: 24px; }
        .btn-pdf { width: 100%; margin-top: 16px; background: var(--success); }
        .btn:disabled { opacity: 0.5; cursor: not-allowed; }
        
        /* CARDS */
        .hero-card {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            border-radius: 16px;
            padding: 24px;
            text-align: center;
            color: white;
            margin-bottom: 24px;
        }
        
        .hero-icon { font-size: 48px; margin-bottom: 16px; opacity: 0.9; }
        .hero-card h2 { font-size: 22px; margin-bottom: 8px; }
        .hero-card p { opacity: 0.9; margin-bottom: 20px; font-size: 15px; }
        
        .features-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin-bottom: 24px;
        }
        
        .feature-card {
            background: var(--surface);
            border-radius: 12px;
            padding: 20px;
        }
        
        .feature-icon {
            width: 48px;
            height: 48px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 12px;
            color: white;
            font-size: 20px;
        }
        
        .feature-icon.blue { background: var(--primary); }
        .feature-icon.green { background: var(--success); }
        .feature-card h3 { font-size: 15px; margin-bottom: 4px; }
        .feature-card p { font-size: 13px; color: var(--text-light); }
        
        /* FORMS */
        .form-section { margin-bottom: 24px; }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }
        
        .form-section h3 { font-size: 17px; font-weight: 600; }
        
        .input {
            width: 100%;
            padding: 14px 16px;
            border: 1px solid var(--border);
            border-radius: 12px;
            font-size: 16px;
            margin-bottom: 12px;
            font-family: inherit;
            background: var(--background);
            -webkit-appearance: none;
        }
        
        .input:focus { outline: none; border-color: var(--primary); }
        .textarea { resize: vertical; min-height: 80px; }
        
        .item-card {
            background: var(--surface);
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 12px;
            border: 1px solid var(--border);
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }
        
        .card-title { font-weight: 600; font-size: 15px; }
        .btn-remove { color: var(--error); cursor: pointer; font-size: 18px; }
        
        .row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(80px, 1fr));
            gap: 8px;
        }
        
        /* PROJECTS LIST */
        .projects-list { display: flex; flex-direction: column; gap: 12px; }
        
        .project-card {
            background: var(--surface);
            border-radius: 12px;
            padding: 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .project-card:active { transform: scale(0.98); background: var(--border); }
        
        .project-icon {
            width: 48px;
            height: 48px;
            background: var(--background);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 20px;
        }
        
        .project-info { flex: 1; min-width: 0; }
        .project-name { font-weight: 600; font-size: 15px; margin-bottom: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .project-date { font-size: 12px; color: var(--text-light); }
        .project-desc { font-size: 13px; color: var(--text-light); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        
        .empty-state { text-align: center; padding: 48px 24px; }
        .empty-state.hidden { display: none; }
        .empty-icon { font-size: 64px; color: var(--border); margin-bottom: 24px; }
        .empty-state h3 { font-size: 20px; margin-bottom: 8px; }
        .empty-state p { color: var(--text-light); margin-bottom: 24px; }
        
        /* STATS */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            margin-bottom: 24px;
        }
        
        .stat-card {
            background: var(--surface);
            border-radius: 12px;
            padding: 16px 8px;
            text-align: center;
        }
        
        .stat-card i { font-size: 22px; color: var(--primary); margin-bottom: 4px; }
        .stat-value { display: block; font-size: 22px; font-weight: 700; }
        .stat-label { font-size: 11px; color: var(--text-light); }
        
        /* DETAIL CARDS */
        .detail-card {
            background: var(--surface);
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 12px;
        }
        
        .detail-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
        }
        
        .badge {
            background: var(--primary);
            color: white;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }
        
        .detail-info { font-size: 14px; color: var(--text-light); }
        
        /* RESULTS */
        .result-summary {
            background: var(--surface);
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            border-left: 4px solid var(--success);
        }
        
        .result-summary p { margin-bottom: 8px; font-size: 15px; }
        
        /* CUT VISUALIZATION */
        .cut-sheet {
            background: var(--background);
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            border: 1px solid var(--border);
        }
        
        .sheet-header { margin-bottom: 16px; }
        .sheet-header h4 { font-size: 17px; margin-bottom: 4px; }
        .sheet-dims { color: var(--text-light); font-size: 14px; }
        
        .sheet-visual {
            background: var(--surface);
            border: 2px solid var(--border);
            position: relative;
            margin-bottom: 20px;
            overflow: hidden;
            border-radius: 8px;
        }
        
        .cut-piece {
            position: absolute;
            border: 2px solid var(--background);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 10px;
            font-weight: 600;
            color: white;
            text-shadow: 0 1px 2px rgba(0,0,0,0.3);
            border-radius: 2px;
        }
        
        .cut-piece .piece-dims { font-size: 8px; opacity: 0.9; font-weight: 400; }
        
        .sheet-legend { margin-top: 16px; }
        .sheet-legend h5 { font-size: 14px; margin-bottom: 12px; }
        
        .legend-item {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 8px;
            font-size: 13px;
            color: var(--text-light);
        }
        
        .legend-color { width: 16px; height: 16px; border-radius: 4px; flex-shrink: 0; }
        
        /* SETTINGS */
        .settings-section { margin-bottom: 24px; }
        
        .settings-section h3 {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            color: var(--text-light);
            margin-bottom: 12px;
        }
        
        .setting-item {
            display: flex;
            align-items: center;
            gap: 16px;
            padding: 16px;
            background: var(--surface);
            border-radius: 12px;
            margin-bottom: 8px;
            border: none;
            width: 100%;
            text-align: left;
            cursor: pointer;
            font-family: inherit;
        }
        
        .setting-item:active { background: var(--border); }
        
        .setting-icon {
            width: 40px;
            height: 40px;
            background: var(--background);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 18px;
        }
        
        .setting-content { flex: 1; }
        .setting-content h4 { font-size: 15px; font-weight: 600; margin-bottom: 2px; }
        .setting-content p { font-size: 13px; color: var(--text-light); }
        
        /* MODAL */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            padding: 24px;
            backdrop-filter: blur(4px);
        }
        
        .modal.hidden { display: none; }
        
        .modal-content {
            background: var(--background);
            border-radius: 20px;
            padding: 24px;
            max-width: 400px;
            width: 100%;
            animation: modalIn 0.3s ease;
        }
        
        @keyframes modalIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }
        
        .modal-content h3 { font-size: 20px; margin-bottom: 16px; }
        .modal-content p { color: var(--text-light); margin-bottom: 24px; line-height: 1.5; white-space: pre-line; }
        
        .modal-actions { display: flex; gap: 12px; justify-content: flex-end; }
        .modal-actions .btn { padding: 12px 24px; }
        
        /* PDF WINDOW */
        #pdf-window {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: white;
            z-index: 2000;
            overflow: auto;
            display: none;
        }
        
        #pdf-window.active { display: block; }
        
        #pdf-window .pdf-toolbar {
            position: sticky;
            top: 0;
            background: var(--primary);
            color: white;
            padding: 12px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 10;
        }
        
        #pdf-window .pdf-content {
            max-width: 800px;
            margin: 0 auto;
            padding: 30px;
            font-family: 'Inter', sans-serif;
        }
        
        #pdf-window h1 { font-size: 24px; margin-bottom: 8px; color: var(--primary); }
        #pdf-window h2 { font-size: 18px; margin-top: 24px; margin-bottom: 12px; border-bottom: 2px solid var(--primary); padding-bottom: 8px; }
        #pdf-window h3 { font-size: 16px; margin-top: 16px; margin-bottom: 8px; }
        
        #pdf-window table {
            width: 100%;
            border-collapse: collapse;
            margin: 16px 0;
            font-size: 12px;
        }
        
        #pdf-window th, #pdf-window td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        
        #pdf-window th { background: var(--primary); color: white; }
        #pdf-window tr:nth-child(even) { background: #f9f9f9; }
        
        #pdf-window .pdf-header {
            text-align: center;
            margin-bottom: 32px;
            padding-bottom: 16px;
            border-bottom: 3px solid var(--primary);
        }
        
        #pdf-window .pdf-info {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin-bottom: 24px;
            font-size: 14px;
        }
        
        #pdf-window .pdf-sheet { margin-bottom: 32px; page-break-inside: avoid; }
        
        #pdf-window .pdf-visual {
            width: 100%;
            height: 300px;
            background: #f5f5f5;
            border: 2px solid #333;
            position: relative;
            margin: 16px 0;
        }
        
        #pdf-window .pdf-piece {
            position: absolute;
            border: 1px solid white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10px;
            font-weight: bold;
            color: white;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        }
        
        #pdf-window .pdf-demo-watermark {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) rotate(-45deg);
            font-size: 48px;
            color: rgba(0,102,255,0.2);
            font-weight: bold;
            pointer-events: none;
        }
        
        #pdf-window .pdf-footer {
            margin-top: 48px;
            padding-top: 16px;
            border-top: 1px solid #ddd;
            text-align: center;
            font-size: 11px;
            color: #666;
        }
        
        @media print {
            #pdf-window .pdf-toolbar { display: none; }
            #pdf-window { position: static; display: block !important; }
            body > *:not(#pdf-window) { display: none; }
        }
        
        .hidden { display: none !important; }
        
        @media (max-width: 480px) {
            .container { padding: 16px; }
            .header h1 { font-size: 24px; }
            .features-grid { grid-template-columns: 1fr; }
            .stats-grid { grid-template-columns: repeat(3, 1fr); }
            .upgrade-card { margin: 16px; }
            #pdf-window .pdf-content { padding: 16px; }
            #pdf-window .pdf-info { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <!-- Banner Demo -->
    <div class="demo-banner">
        🎉 VERSIÓN DEMO - <a href="#" onclick="showUpgrade()">Actualizar a PRO</a>
    </div>

    <div id="app">
        <div class="app-content">
            <!-- Límite de proyectos -->
            <div class="limit-box" id="limit-box">
                <div class="count" id="project-count">0/3</div>
                <div class="label">Proyectos gratuitos</div>
            </div>

            <section id="home" class="screen active">
                <div class="container">
                    <header class="header">
                        <h1>CutPro Demo</h1>
                        <p>Prueba gratis con 3 proyectos</p>
                    </header>

                    <div class="hero-card">
                        <i class="fas fa-layer-group hero-icon"></i>
                        <h2>Prueba Gratis</h2>
                        <p>Crea hasta 3 proyectos completos. Luego actualiza a PRO.</p>
                        <button class="btn btn-primary btn-large" onclick="checkLimitAndCreate()">
                            <i class="fas fa-plus"></i>
                            Nuevo Proyecto
                        </button>
                    </div>

                    <div class="features-grid">
                        <div class="feature-card">
                            <div class="feature-icon blue">
                                <i class="fas fa-calculator"></i>
                            </div>
                            <h3>3 Proyectos</h3>
                            <p>Prueba completa sin costo</p>
                        </div>
                        <div class="feature-card">
                            <div class="feature-icon green">
                                <i class="fas fa-file-pdf"></i>
                            </div>
                            <h3>PDF con marca</h3>
                            <p>Exporta con watermark</p>
                        </div>
                    </div>
                </div>
            </section>

            <section id="projects" class="screen">
                <div class="container">
                    <header class="header-with-action">
                        <div>
                            <h1>Mis Proyectos</h1>
                            <p class="subtitle"><span id="list-count">0</span> de 3 usados</p>
                        </div>
                        <button class="btn btn-primary btn-icon" onclick="checkLimitAndCreate()">
                            <i class="fas fa-plus"></i>
                        </button>
                    </header>

                    <div id="projects-list" class="projects-list"></div>

                    <div id="empty-state" class="empty-state hidden">
                        <i class="fas fa-folder-open empty-icon"></i>
                        <h3>Sin proyectos</h3>
                        <p>Crea tu primer proyecto gratis</p>
                        <button class="btn btn-primary" onclick="checkLimitAndCreate()">
                            <i class="fas fa-plus"></i>
                            Crear Proyecto
                        </button>
                    </div>
                </div>
            </section>

            <section id="new-project" class="screen">
                <div class="container">
                    <header class="header-with-back">
                        <button class="btn btn-icon btn-ghost" onclick="navigateTo('projects')">
                            <i class="fas fa-arrow-left"></i>
                        </button>
                        <h1>Nuevo Proyecto</h1>
                        <button class="btn btn-primary" onclick="saveProject()">
                            <i class="fas fa-save"></i>
                            Guardar
                        </button>
                    </header>

                    <div class="form-section">
                        <h3>Información</h3>
                        <input type="text" id="project-name" class="input" placeholder="Nombre del proyecto">
                        <textarea id="project-description" class="input textarea" placeholder="Descripción (opcional)" rows="3"></textarea>
                    </div>

                    <div class="form-section">
                        <div class="section-header">
                            <h3>Materiales</h3>
                            <button class="btn btn-text" onclick="addMaterial()">
                                <i class="fas fa-plus"></i>
                                Agregar
                            </button>
                        </div>
                        <div id="materials-container"></div>
                    </div>

                    <div class="form-section">
                        <div class="section-header">
                            <h3>Piezas a Cortar</h3>
                            <button class="btn btn-text" onclick="addPiece()">
                                <i class="fas fa-plus"></i>
                                Agregar
                            </button>
                        </div>
                        <div id="pieces-container"></div>
                    </div>
                </div>
            </section>

            <section id="project-detail" class="screen">
                <div class="container">
                    <header class="header-with-back">
                        <button class="btn btn-icon btn-ghost" onclick="navigateTo('projects')">
                            <i class="fas fa-arrow-left"></i>
                        </button>
                        <div class="header-content">
                            <h1 id="detail-project-name">Proyecto</h1>
                            <p id="detail-project-desc" class="subtitle"></p>
                        </div>
                    </header>

                    <div class="stats-grid">
                        <div class="stat-card">
                            <i class="fas fa-box"></i>
                            <span class="stat-value" id="stat-materials">0</span>
                            <span class="stat-label">Materiales</span>
                        </div>
                        <div class="stat-card">
                            <i class="fas fa-cut"></i>
                            <span class="stat-value" id="stat-pieces">0</span>
                            <span class="stat-label">Piezas</span>
                        </div>
                        <div class="stat-card hidden" id="stat-waste-card">
                            <i class="fas fa-chart-line"></i>
                            <span class="stat-value" id="stat-waste">0%</span>
                            <span class="stat-label">Desperdicio</span>
                        </div>
                    </div>

                    <button class="btn btn-primary btn-large btn-optimize" onclick="runOptimization()">
                        <i class="fas fa-play"></i>
                        Optimizar Cortes
                    </button>

                    <div class="section">
                        <h3>Materiales</h3>
                        <div id="detail-materials"></div>
                    </div>

                    <div class="section">
                        <h3>Piezas</h3>
                        <div id="detail-pieces"></div>
                    </div>

                    <div class="section hidden" id="optimization-result">
                        <h3>Resultado Optimizado</h3>
                        <div class="result-summary">
                            <p>Láminas: <strong id="total-sheets">0</strong></p>
                            <p>Desperdicio: <strong id="avg-waste">0%</strong></p>
                        </div>
                        <div id="cut-visualizations"></div>
                        <button class="btn btn-success btn-large btn-pdf" onclick="generatePDF()">
                            <i class="fas fa-file-pdf"></i>
                            Descargar PDF (Demo)
                        </button>
                    </div>

                    <!-- Upgrade CTA en detalle -->
                    <div class="upgrade-card" style="margin-top: 24px;">
                        <h3>🚀 Desbloquea todo</h3>
                        <p>Proyectos ilimitados, sin marcas, soporte prioritario</p>
                        <div class="price">$9.99</div>
                        <div class="price-period">USD / mes</div>
                        <button class="btn-upgrade" onclick="showUpgrade()">
                            Actualizar a PRO
                        </button>
                    </div>
                </div>
            </section>

            <section id="settings" class="screen">
                <div class="container">
                    <header class="header">
                        <h1>Ajustes</h1>
                    </header>

                    <div class="settings-section">
                        <h3>Cuenta</h3>
                        <div class="setting-item" onclick="showUpgrade()">
                            <div class="setting-icon" style="background: var(--gold); color: #333;">
                                <i class="fas fa-crown"></i>
                            </div>
                            <div class="setting-content">
                                <h4>Plan Actual: DEMO</h4>
                                <p>3 proyectos - Toca para actualizar</p>
                            </div>
                            <i class="fas fa-chevron-right" style="color: var(--text-light);"></i>
                        </div>
                    </div>

                    <div class="settings-section">
                        <h3>General</h3>
                        <button class="setting-item" onclick="showAbout()">
                            <div class="setting-icon"><i class="fas fa-info-circle"></i></div>
                            <div class="setting-content">
                                <h4>Acerca de</h4>
                                <p>Información de la app</p>
                            </div>
                            <i class="fas fa-chevron-right" style="color: var(--text-light);"></i>
                        </button>
                        <button class="setting-item" onclick="showHelp()">
                            <div class="setting-icon"><i class="fas fa-question-circle"></i></div>
                            <div class="setting-content">
                                <h4>Ayuda</h4>
                                <p>Cómo usar la app</p>
                            </div>
                            <i class="fas fa-chevron-right" style="color: var(--text-light);"></i>
                        </button>
                    </div>

                    <!-- Upgrade en settings -->
                    <div class="upgrade-card">
                        <h3>¿Necesitas más proyectos?</h3>
                        <p>Actualiza a PRO y obtén:</p>
                        <ul class="features">
                            <li>✓ Proyectos ilimitados</li>
                            <li>✓ PDF sin marca de agua</li>
                            <li>✓ Soporte prioritario</li>
                            <li>✓ Exportar datos</li>
                        </ul>
                        <div class="price">$9.99</div>
                        <div class="price-period">USD / mes</div>
                        <button class="btn-upgrade" onclick="showUpgrade()">
                            Actualizar Ahora
                        </button>
                    </div>
                </div>
            </section>

            <!-- Modal Upgrade -->
            <div id="upgrade-modal" class="modal hidden">
                <div class="modal-content" style="max-width: 360px;">
                    <div style="text-align: center; margin-bottom: 20px;">
                        <div style="width: 60px; height: 60px; background: linear-gradient(135deg, #FFD700, #FFA500); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 16px; font-size: 28px;">
                            👑
                        </div>
                        <h3 style="font-size: 22px; margin-bottom: 8px;">CutPro PRO</h3>
                        <p style="color: var(--text-light); font-size: 14px;">Desbloquea todo el potencial</p>
                    </div>

                    <div style="background: var(--surface); border-radius: 12px; padding: 16px; margin-bottom: 20px;">
                        <div style="font-size: 32px; font-weight: 700; text-align: center; color: var(--primary);">$9.99</div>
                        <div style="text-align: center; color: var(--text-light); font-size: 14px; margin-bottom: 16px;">USD / mes</div>
                        
                        <ul style="list-style: none; font-size: 14px; line-height: 2;">
                            <li>✅ Proyectos ilimitados</li>
                            <li>✅ PDF sin marca de agua</li>
                            <li>✅ Soporte por WhatsApp</li>
                            <li>✅ Actualizaciones gratis</li>
                            <li>✅ Cancela cuando quieras</li>
                        </ul>
                    </div>

                    <div class="payment-options">
                        <a href="https://mpago.la/XXXXX" class="btn-payment btn-mercadopago" target="_blank">
                            <i class="fas fa-credit-card"></i>
                            Pagar con MercadoPago
                        </a>
                        <a href="https://paypal.me/tuusuario/9.99" class="btn-payment btn-paypal" target="_blank">
                            <i class="fab fa-paypal"></i>
                            Pagar con PayPal
                        </a>
                        <a href="https://wa.me/521XXXXXXXXXX?text=Hola,%20quiero%20actualizar%20a%20CutPro%20PRO" class="btn-payment btn-whatsApp" target="_blank">
                            <i class="fab fa-whatsapp"></i>
                            Contactar por WhatsApp
                        </a>
                    </div>

                    <button class="btn btn-secondary" onclick="closeUpgrade()" style="width: 100%; margin-top: 12px;">
                        Quizás luego
                    </button>
                </div>
            </div>
        </div>

        <nav class="nav-tabs">
            <button class="nav-tab active" data-tab="home" onclick="navigateTo('home')">
                <i class="fas fa-home"></i>
                <span>Inicio</span>
            </button>
            <button class="nav-tab" data-tab="projects" onclick="navigateTo('projects')">
                <i class="fas fa-folder-open"></i>
                <span>Proyectos</span>
            </button>
            <button class="nav-tab" data-tab="settings" onclick="navigateTo('settings')">
                <i class="fas fa-cog"></i>
                <span>Ajustes</span>
            </button>
        </nav>
    </div>

    <!-- Modal general -->
    <div id="modal" class="modal hidden">
        <div class="modal-content">
            <h3 id="modal-title">Título</h3>
            <p id="modal-message">Mensaje</p>
            <div class="modal-actions">
                <button id="modal-cancel" class="btn btn-secondary hidden">Cancelar</button>
                <button id="modal-confirm" class="btn btn-primary">Aceptar</button>
            </div>
        </div>
    </div>

    <!-- PDF Window -->
    <div id="pdf-window">
        <div class="pdf-toolbar">
            <h3><i class="fas fa-file-pdf"></i> Vista Previa - DEMO</h3>
            <div>
                <button class="btn btn-secondary" onclick="closePDF()" style="margin-right: 8px;">
                    <i class="fas fa-times"></i> Cerrar
                </button>
                <button class="btn btn-primary" onclick="printPDF()">
                    <i class="fas fa-print"></i> Guardar PDF
                </button>
            </div>
        </div>
        <div class="pdf-content" id="pdf-content"></div>
    </div>

    <script>
        // CONFIGURACIÓN DEMO
        const DEMO_LIMIT = 3;
        
        const state = {
            projects: JSON.parse(localStorage.getItem('cutpro_demo_projects') || '[]'),
            currentProject: null,
            materials: [],
            pieces: [],
            optimizationResult: null
        };

        const COLORS = ['#0066FF', '#34C759', '#FF9500', '#FF3B30', '#5856D6', '#FF2D55', '#00C7BE', '#FFD60A'];

        // Navegación
        function navigateTo(screen) {
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(screen).classList.add('active');
            document.querySelectorAll('.nav-tab').forEach(tab => {
                tab.classList.toggle('active', tab.dataset.tab === screen);
            });
            if (screen === 'projects') loadProjects();
            if (screen === 'home') updateLimitDisplay();
        }

        // Verificar límite
        function checkLimitAndCreate() {
            if (state.projects.length >= DEMO_LIMIT) {
                showAlert('Límite alcanzado', 'Has usado tus 3 proyectos gratis.\n\nActualiza a PRO para proyectos ilimitados.', () => {
                    showUpgrade();
                });
                return;
            }
            navigateTo('new-project');
            initNewProject();
        }

        // Actualizar display de límite
        function updateLimitDisplay() {
            const count = state.projects.length;
            const limitBox = document.getElementById('limit-box');
            const countEl = document.getElementById('project-count');
            
            countEl.textContent = `${count}/${DEMO_LIMIT}`;
            
            if (count >= DEMO_LIMIT) {
                limitBox.classList.add('full');
                limitBox.querySelector('.label').textContent = '¡Límite alcanzado! Actualiza a PRO';
            }
        }

        // Mostrar upgrade
        function showUpgrade() {
            document.getElementById('upgrade-modal').classList.remove('hidden');
        }

        function closeUpgrade() {
            document.getElementById('upgrade-modal').classList.add('hidden');
        }

        // Generar ID
        function generateId() {
            return Date.now().toString(36) + Math.random().toString(36).substr(2);
        }

        function saveToStorage() {
            localStorage.setItem('cutpro_demo_projects', JSON.stringify(state.projects));
        }

        // Cargar proyectos
        function loadProjects() {
            const container = document.getElementById('projects-list');
            const emptyState = document.getElementById('empty-state');
            const listCount = document.getElementById('list-count');
            
            listCount.textContent = state.projects.length;
            updateLimitDisplay();
            
            if (state.projects.length === 0) {
                container.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }
            
            emptyState.classList.add('hidden');
            
            container.innerHTML = state.projects.map(project => {
                const date = new Date(project.updatedAt).toLocaleDateString('es-ES', {
                    day: 'numeric', month: 'short', year: 'numeric'
                });
                
                return `
                    <div class="project-card" onclick="openProject('${project.id}')">
                        <div class="project-icon"><i class="fas fa-folder-open"></i></div>
                        <div class="project-info">
                            <div class="project-name">${escapeHtml(project.name)}</div>
                            <div class="project-date">${date}</div>
                        </div>
                        <div class="project-actions" onclick="event.stopPropagation()">
                            <div class="btn-delete" onclick="deleteProject('${project.id}', '${escapeHtml(project.name)}')">
                                <i class="fas fa-trash"></i>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function initNewProject() {
            state.materials = [{ name: '', length: '', width: '', thickness: '', quantity: '1', unit: 'mm' }];
            state.pieces = [{ name: '', length: '', width: '', quantity: '1' }];
            renderMaterials();
            renderPieces();
        }

        function renderMaterials() {
            const container = document.getElementById('materials-container');
            container.innerHTML = state.materials.map((mat, index) => `
                <div class="item-card">
                    <div class="card-header">
                        <span class="card-title">Material ${index + 1}</span>
                        ${state.materials.length > 1 ? `<span class="btn-remove" onclick="removeMaterial(${index})"><i class="fas fa-times"></i></span>` : ''}
                    </div>
                    <input type="text" class="input" placeholder="Nombre (ej: Tablero MDF)" 
                        value="${mat.name}" onchange="updateMaterial(${index}, 'name', this.value)">
                    <div class="row">
                        <input type="number" class="input" placeholder="Largo" 
                            value="${mat.length}" onchange="updateMaterial(${index}, 'length', this.value)">
                        <input type="number" class="input" placeholder="Ancho" 
                            value="${mat.width}" onchange="updateMaterial(${index}, 'width', this.value)">
                    </div>
                    <div class="row">
                        <input type="number" class="input" placeholder="Espesor" 
                            value="${mat.thickness}" onchange="updateMaterial(${index}, 'thickness', this.value)">
                        <input type="number" class="input" placeholder="Cantidad" 
                            value="${mat.quantity}" onchange="updateMaterial(${index}, 'quantity', this.value)">
                        <input type="text" class="input" placeholder="Unidad" 
                            value="${mat.unit}" onchange="updateMaterial(${index}, 'unit', this.value)">
                    </div>
                </div>
            `).join('');
        }

        function renderPieces() {
            const container = document.getElementById('pieces-container');
            container.innerHTML = state.pieces.map((piece, index) => `
                <div class="item-card">
                    <div class="card-header">
                        <span class="card-title">Pieza ${index + 1}</span>
                        ${state.pieces.length > 1 ? `<span class="btn-remove" onclick="removePiece(${index})"><i class="fas fa-times"></i></span>` : ''}
                    </div>
                    <input type="text" class="input" placeholder="Nombre (ej: Puerta)" 
                        value="${piece.name}" onchange="updatePiece(${index}, 'name', this.value)">
                    <div class="row">
                        <input type="number" class="input" placeholder="Largo" 
                            value="${piece.length}" onchange="updatePiece(${index}, 'length', this.value)">
                        <input type="number" class="input" placeholder="Ancho" 
                            value="${piece.width}" onchange="updatePiece(${index}, 'width', this.value)">
                        <input type="number" class="input" placeholder="Cantidad" 
                            value="${piece.quantity}" onchange="updatePiece(${index}, 'quantity', this.value)">
                    </div>
                </div>
            `).join('');
        }

        function addMaterial() {
            state.materials.push({ name: '', length: '', width: '', thickness: '', quantity: '1', unit: 'mm' });
            renderMaterials();
        }

        function removeMaterial(index) {
            state.materials.splice(index, 1);
            renderMaterials();
        }

        function updateMaterial(index, field, value) {
            state.materials[index][field] = value;
        }

        function addPiece() {
            state.pieces.push({ name: '', length: '', width: '', quantity: '1' });
            renderPieces();
        }

        function removePiece(index) {
            state.pieces.splice(index, 1);
            renderPieces();
        }

        function updatePiece(index, field, value) {
            state.pieces[index][field] = value;
        }

        function saveProject() {
            const name = document.getElementById('project-name').value.trim();
            if (!name) {
                showAlert('Error', 'Ingresa un nombre para el proyecto');
                return;
            }

            const validMaterials = state.materials.filter(m => 
                m.name && m.length && m.width && parseFloat(m.length) > 0 && parseFloat(m.width) > 0
            ).map(m => ({
                ...m,
                length: parseFloat(m.length),
                width: parseFloat(m.width),
                thickness: parseFloat(m.thickness) || 0,
                quantity: parseInt(m.quantity) || 1
            }));

            if (validMaterials.length === 0) {
                showAlert('Error', 'Agrega al menos un material válido');
                return;
            }

            const validPieces = state.pieces.filter(p => 
                p.name && p.length && p.width && parseFloat(p.length) > 0 && parseFloat(p.width) > 0
            ).map(p => ({
                ...p,
                length: parseFloat(p.length),
                width: parseFloat(p.width),
                quantity: parseInt(p.quantity) || 1
            }));

            if (validPieces.length === 0) {
                showAlert('Error', 'Agrega al menos una pieza válida');
                return;
            }

            const project = {
                id: generateId(),
                name,
                description: document.getElementById('project-description').value.trim(),
                materials: validMaterials,
                pieces: validPieces,
                createdAt: new Date().toISOString(),
                updatedAt: new Date().toISOString()
            };

            state.projects.push(project);
            saveToStorage();
            
            showAlert('¡Listo!', 'Proyecto guardado. Te quedan ' + (DEMO_LIMIT - state.projects.length) + ' proyectos gratis.', () => {
                openProject(project.id);
            });
        }

        function deleteProject(id, name) {
            showConfirm('Eliminar', `¿Eliminar "${name}"?`, () => {
                state.projects = state.projects.filter(p => p.id !== id);
                saveToStorage();
                loadProjects();
            });
        }

        function openProject(id) {
            const project = state.projects.find(p => p.id === id);
            if (!project) return;
            
            state.currentProject = project;
            
            document.getElementById('detail-project-name').textContent = project.name;
            document.getElementById('detail-project-desc').textContent = project.description || '';
            document.getElementById('stat-materials').textContent = project.materials.length;
            document.getElementById('stat-pieces').textContent = project.pieces.reduce((sum, p) => sum + p.quantity, 0);
            
            document.getElementById('detail-materials').innerHTML = project.materials.map(m => `
                <div class="detail-card">
                    <div class="detail-header">
                        <span class="card-title">${escapeHtml(m.name)}</span>
                        <span class="badge">×${m.quantity}</span>
                    </div>
                    <div class="detail-info">${m.length} × ${m.width} ${m.unit}</div>
                </div>
            `).join('');
            
            document.getElementById('detail-pieces').innerHTML = project.pieces.map(p => `
                <div class="detail-card">
                    <div class="detail-header">
                        <span class="card-title">${escapeHtml(p.name)}</span>
                        <span class="badge">×${p.quantity}</span>
                    </div>
                    <div class="detail-info">${p.length} × ${p.width}</div>
                </div>
            `).join('');
            
            document.getElementById('optimization-result').classList.add('hidden');
            document.getElementById('stat-waste-card').classList.add('hidden');
            
            navigateTo('project-detail');
        }

        function runOptimization() {
            const project = state.currentProject;
            if (!project) return;
            
            const result = optimizeCuts(project.materials, project.pieces);
            state.optimizationResult = result;
            
            document.getElementById('stat-waste-card').classList.remove('hidden');
            document.getElementById('stat-waste').textContent = result.wastePercentage.toFixed(1) + '%';
            document.getElementById('total-sheets').textContent = result.totalSheets;
            document.getElementById('avg-waste').textContent = result.wastePercentage.toFixed(1) + '%';
            
            const container = document.getElementById('cut-visualizations');
            container.innerHTML = result.sheets.map((sheet, index) => {
                const material = project.materials[0];
                return renderCutVisualization(sheet, material, index);
            }).join('');
            
            document.getElementById('optimization-result').classList.remove('hidden');
        }

        function optimizeCuts(materials, pieces) {
            const expandedPieces = [];
            pieces.forEach(piece => {
                for (let i = 0; i < piece.quantity; i++) {
                    expandedPieces.push({ ...piece, originalId: piece.name, id: `${piece.name}_${i}` });
                }
            });
            
            expandedPieces.sort((a, b) => (b.length * b.width) - (a.length * a.width));
            
            const sheets = [];
            
            function getNextSheet() {
                const material = materials[0];
                const existingCount = sheets.filter(s => s.materialId === material.name).length;
                if (existingCount < material.quantity) {
                    return {
                        sheetNumber: sheets.length + 1,
                        materialId: material.name,
                        cuts: [],
                        usedArea: 0,
                        totalArea: material.length * material.width,
                        width: material.width,
                        length: material.length,
                        wastePercentage: 100
                    };
                }
                return null;
            }
            
            let currentSheet = getNextSheet();
            if (!currentSheet) return { sheets: [], totalSheets: 0, wastePercentage: 0, unplacedPieces: pieces };
            
            for (const piece of expandedPieces) {
                let placed = false;
                while (!placed) {
                    const position = findPositionForPiece(piece, currentSheet.cuts, currentSheet.length, currentSheet.width);
                    if (position) {
                        currentSheet.cuts.push({
                            x: position.x, y: position.y,
                            length: position.length, width: position.width,
                            pieceId: piece.originalId, pieceName: piece.name, rotation: position.rotation
                        });
                        currentSheet.usedArea += position.length * position.width;
                        currentSheet.wastePercentage = ((currentSheet.totalArea - currentSheet.usedArea) / currentSheet.totalArea) * 100;
                        placed = true;
                    } else {
                        sheets.push(currentSheet);
                        const nextSheet = getNextSheet();
                        if (!nextSheet) { placed = true; }
                        else { currentSheet = nextSheet; }
                    }
                }
            }
            
            if (currentSheet.cuts.length > 0) sheets.push(currentSheet);
            
            const totalArea = sheets.reduce((sum, s) => sum + s.totalArea, 0);
            const usedArea = sheets.reduce((sum, s) => sum + s.usedArea, 0);
            const wastePercentage = totalArea > 0 ? ((totalArea - usedArea) / totalArea) * 100 : 0;
            
            return { sheets, totalSheets: sheets.length, wastePercentage, unplacedPieces: [] };
        }

        function findPositionForPiece(piece, existingCuts, sheetLength, sheetWidth) {
            const orientations = [
                { length: piece.length, width: piece.width, rotation: false },
                { length: piece.width, width: piece.length, rotation: true }
            ];
            
            for (const orientation of orientations) {
                if (orientation.length > sheetLength || orientation.width > sheetWidth) continue;
                const position = findFreePosition(orientation.length, orientation.width, existingCuts, sheetLength, sheetWidth);
                if (position) {
                    return { ...position, length: orientation.length, width: orientation.width, rotation: orientation.rotation };
                }
            }
            return null;
        }

        function findFreePosition(length, width, existingCuts, sheetLength, sheetWidth) {
            const candidates = [{ x: 0, y: 0 }];
            existingCuts.forEach(cut => {
                candidates.push({ x: cut.x + cut.length, y: cut.y });
                candidates.push({ x: cut.x, y: cut.y + cut.width });
            });
            candidates.sort((a, b) => a.y !== b.y ? a.y - b.y : a.x - b.x);
            
            for (const candidate of candidates) {
                if (candidate.x + length <= sheetLength && candidate.y + width <= sheetWidth &&
                    !hasOverlap(candidate.x, candidate.y, length, width, existingCuts)) {
                    return candidate;
                }
            }
            return null;
        }

        function hasOverlap(x, y, length, width, existingCuts) {
            for (const cut of existingCuts) {
                if (!(x + length <= cut.x || cut.x + cut.length <= x || y + width <= cut.y || cut.y + cut.width <= y)) {
                    return true;
                }
            }
            return false;
        }

        function renderCutVisualization(sheet, material, index) {
            const scale = Math.min(280 / material.length, 280 / material.width);
            const width = material.length * scale;
            const height = material.width * scale;
            
            const piecesHtml = sheet.cuts.map((cut, i) => {
                const color = COLORS[i % COLORS.length];
                const w = cut.length * scale;
                const h = cut.width * scale;
                const x = cut.x * scale;
                const y = cut.y * scale;
                
                return `
                    <div class="cut-piece" style="left: ${x}px; top: ${y}px; width: ${w}px; height: ${h}px; background: ${color}; font-size: ${Math.min(w,h) > 40 ? '10px' : '8px'};">
                        ${w > 40 && h > 20 ? `<span>${cut.pieceName}</span><span class="piece-dims">${cut.length}×${cut.width}</span>` : ''}
                    </div>
                `;
            }).join('');
            
            return `
                <div class="cut-sheet">
                    <div class="sheet-header">
                        <h4>Lámina ${sheet.sheetNumber}</h4>
                        <div class="sheet-dims">${material.length} × ${material.width} ${material.unit}</div>
                    </div>
                    <div class="sheet-visual" style="width: ${width}px; height: ${height}px;">${piecesHtml}</div>
                </div>
            `;
        }

        function generatePDF() {
            const project = state.currentProject;
            const result = state.optimizationResult;
            
            if (!project || !result) {
                showAlert('Error', 'No hay resultados para exportar');
                return;
            }

            const pdfContent = document.getElementById('pdf-content');
            
            let html = `
                <div class="pdf-header">
                    <h1>CutPro - DEMO</h1>
                    <p>${escapeHtml(project.name)}</p>
                    <div style="color: #FF9500; font-size: 14px; margin-top: 8px;">⚠ VERSIÓN DE PRUEBA - Actualiza a PRO</div>
                </div>
                
                <div class="pdf-info">
                    <div>
                        <strong>Proyecto:</strong> ${escapeHtml(project.name)}<br>
                        <strong>Fecha:</strong> ${new Date().toLocaleDateString('es-ES')}
                    </div>
                    <div>
                        <strong>Láminas:</strong> ${result.totalSheets}<br>
                        <strong>Desperdicio:</strong> ${result.wastePercentage.toFixed(1)}%
                    </div>
                </div>

                <div style="background: #FFF9E6; border: 2px dashed #FF9500; padding: 16px; border-radius: 8px; margin-bottom: 24px; text-align: center;">
                    <strong>🔒 PDF de Demostración</strong><br>
                    <span style="font-size: 13px; color: #666;">Actualiza a PRO para PDF sin marcas y proyectos ilimitados</span><br>
                    <a href="#" onclick="window.parent.showUpgrade(); return false;" style="color: var(--primary); font-weight: 600;">Actualizar ahora →</a>
                </div>

                <h2>Materiales</h2>
                <table>
                    <thead><tr><th>Nombre</th><th>Dimensiones</th><th>Cantidad</th></tr></thead>
                    <tbody>
                        ${project.materials.map(m => `<tr><td>${escapeHtml(m.name)}</td><td>${m.length} × ${m.width} ${m.unit}</td><td>${m.quantity}</td></tr>`).join('')}
                    </tbody>
                </table>

                <h2>Plan de Cortes</h2>
            `;

            result.sheets.forEach((sheet, idx) => {
                const material = project.materials[0];
                const scale = 400 / Math.max(material.length, material.width);
                
                html += `
                    <div class="pdf-sheet">
                        <h3>Lámina ${sheet.sheetNumber}</h3>
                        <div class="pdf-visual" style="height: ${material.width * scale}px;">
                            <div class="pdf-demo-watermark">DEMO</div>
                            ${sheet.cuts.map((cut, i) => {
                                const color = COLORS[i % COLORS.length];
                                const w = cut.length * scale;
                                const h = cut.width * scale;
                                const x = cut.x * scale;
                                const y = cut.y * scale;
                                return `<div class="pdf-piece" style="left: ${x}px; top: ${y}px; width: ${w}px; height: ${h}px; background: ${color};">${w > 50 ? cut.pieceName : ''}</div>`;
                            }).join('')}
                        </div>
                        <table>
                            <thead><tr><th>Pieza</th><th>X</th><th>Y</th><th>Largo</th><th>Ancho</th></tr></thead>
                            <tbody>
                                ${sheet.cuts.map(cut => `<tr><td>${escapeHtml(cut.pieceName)}</td><td>${cut.x}</td><td>${cut.y}</td><td>${cut.length}</td><td>${cut.width}</td></tr>`).join('')}
                            </tbody>
                        </table>
                    </div>
                `;
            });

            html += `
                <div style="background: #E8F4FD; border-radius: 12px; padding: 20px; text-align: center; margin-top: 32px;">
                    <h3 style="margin-bottom: 8px;">🚀 Desbloquea todo el potencial</h3>
                    <p style="margin-bottom: 16px;">Actualiza a PRO y obtén proyectos ilimitados, PDF sin marcas y soporte prioritario.</p>
                    <div style="font-size: 24px; font-weight: 700; color: var(--primary); margin-bottom: 4px;">$9.99 USD/mes</div>
                </div>
                <div class="pdf-footer">
                    <p>Generado con CutPro Demo - cutpro.app</p>
                </div>
            `;

            pdfContent.innerHTML = html;
            document.getElementById('pdf-window').classList.add('active');
        }

        function closePDF() {
            document.getElementById('pdf-window').classList.remove('active');
        }

        function printPDF() {
            window.print();
        }

        function showAbout() {
            showAlert('CutPro Demo', 'Versión de prueba gratuita.\n\n3 proyectos incluidos.\n\nActualiza a PRO para funciones ilimitadas.');
        }

        function showHelp() {
            showAlert('Ayuda', '1. Crea un proyecto (máx 3)\n2. Agrega materiales y piezas\n3. Optimiza y descarga PDF\n\n¿Pregunt? Contacta soporte.');
        }

        function showAlert(title, message, callback) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-message').textContent = message;
            document.getElementById('modal-cancel').classList.add('hidden');
            document.getElementById('modal').classList.remove('hidden');
            document.getElementById('modal-confirm').onclick = () => {
                document.getElementById('modal').classList.add('hidden');
                if (callback) callback();
            };
        }

        function showConfirm(title, message, onConfirm) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-message').textContent = message;
            document.getElementById('modal-cancel').classList.remove('hidden');
            document.getElementById('modal').classList.remove('hidden');
            document.getElementById('modal-confirm').onclick = () => {
                document.getElementById('modal').classList.add('hidden');
                onConfirm();
            };
            document.getElementById('modal-cancel').onclick = () => {
                document.getElementById('modal').classList.add('hidden');
            };
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // Inicializar
        document.addEventListener('DOMContentLoaded', () => {
            loadProjects();
        });
    </script>
</body>
</html>

