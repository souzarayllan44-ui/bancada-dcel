<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>D-Cell Pro | Gestão de Bancada</title>
    <style>
        :root {
            --primary: #0056b3;
            --primary-dark: #004494;
            --secondary: #00a8e8;
            --bg: #f4f7f6;
            --surface: #ffffff;
            --text-main: #333;
            --text-muted: #666;
            --success: #28a745;
            --warning: #ffc107;
            --danger: #dc3545;
            --border: #dee2e6;
            --sidebar-width: 250px;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: var(--bg); color: var(--text-main); overflow-x: hidden; }

        /* --- Auth Screens --- */
        .auth-container {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            padding: 20px;
        }

        .auth-card {
            background: var(--surface);
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            width: 100%;
            max-width: 450px;
            padding: 2.5rem;
        }

        .auth-header { text-align: center; margin-bottom: 2rem; }
        .logo-icon {
            width: 60px; height: 60px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 12px;
            display: inline-flex; align-items: center; justify-content: center;
            color: white; font-weight: bold; font-size: 1.8rem;
            margin-bottom: 10px;
        }
        .auth-title { font-size: 1.5rem; color: var(--primary); font-weight: 700; }
        .auth-subtitle { color: var(--text-muted); font-size: 0.9rem; margin-top: 5px; }

        .form-group { margin-bottom: 1.2rem; }
        .form-group label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 0.4rem; color: var(--text-muted); }
        .form-control {
            width: 100%; padding: 0.8rem; border: 1px solid var(--border);
            border-radius: 8px; font-size: 1rem; transition: all 0.2s;
        }
        .form-control:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(0, 86, 179, 0.1); }

        .btn {
            padding: 0.8rem 1.5rem; border: none; border-radius: 8px;
            font-weight: 600; cursor: pointer; transition: all 0.2s;
            display: inline-flex; align-items: center; justify-content: center; gap: 8px;
            font-size: 1rem;
        }
        .btn-primary { background-color: var(--primary); color: white; width: 100%; }
        .btn-primary:hover { background-color: var(--primary-dark); transform: translateY(-1px); }
        .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text-muted); width: 100%; margin-top: 10px; }
        .btn-outline:hover { background: #f8f9fa; }

        .auth-switch { text-align: center; margin-top: 1.5rem; font-size: 0.9rem; color: var(--text-muted); }
        .auth-switch a { color: var(--primary); font-weight: 600; text-decoration: none; cursor: pointer; }

        /* --- Main App Layout --- */
        #app { display: none; min-height: 100vh; }
        
        .sidebar {
            width: var(--sidebar-width);
            background: var(--surface);
            border-right: 1px solid var(--border);
            position: fixed;
            top: 0; left: 0; bottom: 0;
            display: flex; flex-direction: column;
            z-index: 100;
        }

        .sidebar-header {
            padding: 1.5rem;
            border-bottom: 1px solid var(--border);
            display: flex; align-items: center; gap: 10px;
        }
        .sidebar-logo { width: 40px; height: 40px; background: var(--primary); color: white; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        .sidebar-title { font-weight: 700; color: var(--primary); }

        .sidebar-nav { flex: 1; padding: 1rem; }
        .nav-item {
            display: flex; align-items: center; gap: 10px;
            padding: 10px 15px; margin-bottom: 5px;
            border-radius: 8px; cursor: pointer; color: var(--text-muted);
            font-weight: 500; transition: all 0.2s;
        }
        .nav-item:hover, .nav-item.active { background-color: #eef4ff; color: var(--primary); }
        .nav-item svg { width: 20px; height: 20px; }

        .sidebar-footer { padding: 1.5rem; border-top: 1px solid var(--border); }
        .user-info { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
        .user-avatar { width: 40px; height: 40px; background: var(--secondary); color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        .user-details { font-size: 0.9rem; }
        .user-name { font-weight: 600; color: var(--text-main); }
        .user-plan { font-size: 0.8rem; color: var(--text-muted); }
        .btn-logout { background: transparent; border: none; color: var(--danger); cursor: pointer; font-size: 0.9rem; font-weight: 600; text-decoration: underline; }

        .main-content {
            margin-left: var(--sidebar-width);
            padding: 2rem;
            min-height: 100vh;
        }

        /* --- Dashboard Components --- */
        .dashboard-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 2rem; }
        .page-title { font-size: 1.8rem; font-weight: 700; color: var(--text-main); }
        .search-bar { position: relative; width: 300px; }
        .search-bar input { width: 100%; padding: 10px 15px 10px 40px; border: 1px solid var(--border); border-radius: 20px; font-size: 0.9rem; }
        .search-bar svg { position: absolute; left: 12px; top: 50%; transform: translateY(-50%); width: 18px; height: 18px; color: var(--text-muted); }

        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1.5rem; margin-bottom: 2rem; }
        .stat-card { background: var(--surface); padding: 1.5rem; border-radius: 12px; box-shadow: 0 2px 8px rgba(0,0,0,0.04); border-left: 4px solid var(--primary); }
        .stat-card.warning { border-left-color: var(--warning); }
        .stat-card.success { border-left-color: var(--success); }
        .stat-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
        .stat-icon { width: 40px; height: 40px; border-radius: 8px; background: #f0f4ff; display: flex; align-items: center; justify-content: center; color: var(--primary); }
        .stat-value { font-size: 1.8rem; font-weight: 700; color: var(--text-main); }
        .stat-label { font-size: 0.9rem; color: var(--text-muted); }

        .content-card { background: var(--surface); border-radius: 12px; box-shadow: 0 2px 8px rgba(0,0,0,0.04); overflow: hidden; }
        .content-header { padding: 1.5rem; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }
        .content-title { font-size: 1.2rem; font-weight: 600; }
        .btn-new { background: var(--primary); color: white; border: none; padding: 8px 16px; border-radius: 6px; cursor: pointer; font-weight: 600; }

        .table-container { overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; }
        th, td { padding: 12px 15px; text-align: left; border-bottom: 1px solid var(--border); font-size: 0.9rem; }
        th { background-color: #f8f9fa; font-weight: 600; color: var(--text-muted); text-transform: uppercase; font-size: 0.8rem; letter-spacing: 0.5px; }
        tr:hover { background-color: #f9fafb; }

        .badge { padding: 4px 10px; border-radius: 12px; font-size: 0.75rem; font-weight: 600; text-transform: uppercase; }
        .badge-entrada { background: #e3f2fd; color: #0d47a1; }
        .badge-conserto { background: #fff3e0; color: #ef6c00; }
        .badge-pronto { background: #e8f5e9; color: #1b5e20; }
        .badge-entregue { background: #e0e0e0; color: #212121; }

        .action-btn { background: none; border: none; cursor: pointer; padding: 5px; border-radius: 4px; transition: background 0.2s; }
        .action-btn:hover { background: #e9ecef; }
        .action-btn svg { width: 18px; height: 18px; color: var(--text-muted); }

        /* --- Modal --- */
        .modal-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 1000; align-items: center; justify-content: center; padding: 20px; }
        .modal { background: white; border-radius: 12px; width: 100%; max-width: 600px; max-height: 90vh; overflow-y: auto; box-shadow: 0 10px 40px rgba(0,0,0,0.2); }
        .modal-header { padding: 1.5rem; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }
        .modal-title { font-size: 1.2rem; font-weight: 600; }
        .modal-close { background: none; border: none; font-size: 1.5rem; cursor: pointer; color: var(--text-muted); }
        .modal-body { padding: 1.5rem; }
        .modal-footer { padding: 1.5rem; border-top: 1px solid var(--border); display: flex; justify-content: flex-end; gap: 10px; }
        .btn-secondary { background: var(--surface); border: 1px solid var(--border); color: var(--text-main); }

        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
        @media (max-width: 768px) {
            .sidebar { display: none; }
            .main-content { margin-left: 0; }
            .form-row { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- Auth Screen -->
    <div id="authScreen" class="auth-container">
        <div class="auth-card">
            <div class="auth-header">
                <div class="logo-icon">DC</div>
                <h1 class="auth-title">D-Cell Pro</h1>
                <p class="auth-subtitle">Gestão de Bancada Profissional</p>
            </div>

            <!-- Login Form -->
            <form id="loginForm" onsubmit="handleLogin(event)">
                <div class="form-group">
                    <label>E-mail</label>
                    <input type="email" id="loginEmail" class="form-control" placeholder="seu@email.com" required>
                </div>
                <div class="form-group">
                    <label>Senha</label>
                    <input type="password" id="loginPassword" class="form-control" placeholder="••••••••" required>
                </div>
                <button type="submit" class="btn btn-primary" id="loginBtn">Entrar na Plataforma</button>
            </form>

            <!-- Register Form (Hidden initially) -->
            <div id="registerForm" style="display: none;">
                <div class="form-group">
                    <label>Nome da Loja / Técnico</label>
                    <input type="text" id="regName" class="form-control" placeholder="Ex: D-Cell Assistência" required>
                </div>
                <div class="form-group">
                    <label>E-mail</label>
                    <input type="email" id="regEmail" class="form-control" placeholder="seu@email.com" required>
                </div>
                <div class="form-group">
                    <label>Senha</label>
                    <input type="password" id="regPassword" class="form-control" placeholder="Mínimo 6 caracteres" required>
                </div>
                <button type="button" class="btn btn-primary" onclick="handleRegister()">Criar Conta Grátis</button>
            </div>

            <div class="auth-switch">
                <span id="switchText">Não tem uma conta? <a onclick="toggleAuthMode()">Criar conta</a></span>
            </div>
        </div>
    </div>

    <!-- Main App -->
    <div id="app">
        <!-- Sidebar -->
        <aside class="sidebar">
            <div class="sidebar-header">
                <div class="sidebar-logo">DC</div>
                <div class="sidebar-title">D-Cell Pro</div>
            </div>
            <nav class="sidebar-nav">
                <div class="nav-item active">
                    <svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1
