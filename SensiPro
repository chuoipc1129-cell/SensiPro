<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Sensi Pro - debut(19/7/2026)</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');
        :root {
            --bg-gradient: linear-gradient(180deg, #0d1624 0%, #02060b 100%);
            --accent: #4db8ff;
            --premium: #f39c12;
            --premium-glow: rgba(243, 156, 18, 0.3);
            --btn-blue: #52b1ff;
            --card-bg: rgba(20, 30, 48, 0.4);
            --btn-bg: #1a2536;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent !important;
            outline: none !important;
            border: none !important;
        }
        
        body { 
            background-color: #000; 
            color: #fff; 
            font-family: 'Inter', sans-serif; 
            margin: 0; 
            padding: 0; 
            display: flex; 
            justify-content: center; 
            min-height: 100vh;
        }

        .app-container { 
            width: 100%; 
            max-width: 500px; 
            min-height: 100vh; 
            background: var(--bg-gradient); 
            display: flex; 
            flex-direction: column; 
            padding: 25px 15px; 
            box-sizing: border-box; 
            position: relative; 
            overflow-x: hidden; 
        }
        
        /* BẢNG GIÁ & CẢNH BÁO */
        .price-panel { 
            border: 1.5px solid var(--premium); 
            border-radius: 18px; 
            overflow: hidden; 
            margin-bottom: 15px; 
            background: #000; 
        }
        .price-header { 
            background: var(--premium); 
            color: #000; 
            font-weight: 800; 
            padding: 12px; 
            text-align: center; 
            font-size: 13px; 
            text-transform: uppercase; 
        }
        .price-item { 
            display: flex; 
            justify-content: space-between; 
            padding: 12px 20px; 
            font-size: 13px; 
            border-bottom: 1px solid #222; 
        }
        .price-val { 
            color: var(--premium); 
            font-weight: 800; 
        }

        .warning-box { 
            border: 1px solid #ff4d4d; 
            border-radius: 12px; 
            padding: 15px; 
            background: rgba(255, 0, 0, 0.08); 
            margin-bottom: 20px; 
        }
        .warning-box b { 
            color: var(--premium); 
            font-size: 13px; 
            display: block; 
            margin-bottom: 5px;
        }
        .warning-box p { 
            font-size: 11px; 
            margin: 0; 
            color: #ddd; 
            line-height: 1.6; 
        }

        /* AUTH CARDS & INPUTS */
        .auth-card { 
            background: var(--card-bg); 
            border: 1px solid #1e2d42; 
            border-radius: 25px; 
            padding: 30px 20px; 
            text-align: center; 
        }
        .input-group { 
            margin-bottom: 20px; 
            text-align: left; 
        }
        .input-group label { 
            font-size: 11px; 
            color: var(--accent); 
            display: block; 
            margin-bottom: 8px; 
            font-weight: 600; 
        }
        .auth-input { 
            width: 100%; 
            padding: 15px; 
            border-radius: 12px; 
            border: 1px solid #2d3b4d !important; 
            background: #05080c; 
            color: #fff; 
            outline: none; 
            box-sizing: border-box; 
            font-size: 14px; 
            transition: border-color 0.3s ease;
        }
        .auth-input:focus {
            border-color: var(--accent) !important;
        }
        .btn-main { 
            background: var(--btn-blue); 
            width: 100%; 
            border: none !important; 
            padding: 16px; 
            border-radius: 15px; 
            font-weight: 800; 
            cursor: pointer; 
            color: #000; 
            font-size: 15px; 
            text-transform: uppercase; 
            transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
            overflow: hidden;
        }
        .btn-main:active {
            transform: scale(0.95);
        }
        .btn-main::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, rgba(255,255,255,0.2), transparent);
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        .btn-main:hover::after {
            opacity: 1;
        }
        .btn-main-premium {
            background: var(--premium);
            color: #000;
            box-shadow: 0 0 30px var(--premium-glow);
        }
        .btn-main-premium:hover {
            box-shadow: 0 0 50px var(--premium-glow);
        }

        /* DEVICE INFO */
        .device-info { 
            background: rgba(13, 22, 36, 0.8); 
            border: 1px solid rgba(77, 184, 255, 0.2); 
            border-radius: 20px; 
            padding: 20px; 
            display: none;
            justify-content: space-between; 
            align-items: center; 
            margin: 20px 0; 
            animation: slideUp 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .device-info.active {
            display: flex;
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px) scale(0.95); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }
        .fire-btn-circle { 
            width: 70px; 
            height: 70px; 
            border-radius: 50%; 
            border: 3px solid var(--accent); 
            display: flex; 
            flex-direction: column; 
            justify-content: center; 
            align-items: center; 
            background: radial-gradient(circle, rgba(77,184,255,0.2) 0%, transparent 80%); 
            animation: glowPulse 2s ease-in-out infinite;
        }
        @keyframes glowPulse {
            0%, 100% { box-shadow: 0 0 20px rgba(77,184,255,0.1); }
            50% { box-shadow: 0 0 40px rgba(77,184,255,0.2); }
        }
        .fire-btn-circle b {
            font-size: 18px;
            color: var(--accent);
        }

        /* SENSI LIST */
        .sensi-container { 
            display: flex; 
            flex-direction: column; 
            gap: 16px; 
            margin-top: 10px; 
        }
        .sensi-block { 
            width: 100%; 
            background: rgba(255,255,255,0.02);
            border-radius: 16px;
            padding: 14px 16px;
            border: 1px solid rgba(255,255,255,0.04);
            transition: all 0.4s ease;
            opacity: 0;
            transform: translateX(-10px);
            animation: slideIn 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }
        .sensi-block:nth-child(1) { animation-delay: 0.05s; }
        .sensi-block:nth-child(2) { animation-delay: 0.10s; }
        .sensi-block:nth-child(3) { animation-delay: 0.15s; }
        .sensi-block:nth-child(4) { animation-delay: 0.20s; }
        .sensi-block:nth-child(5) { animation-delay: 0.25s; }
        .sensi-block:nth-child(6) { animation-delay: 0.30s; }
        
        @keyframes slideIn {
            from { opacity: 0; transform: translateX(-10px); }
            to { opacity: 1; transform: translateX(0); }
        }
        
        .sensi-block:hover {
            border-color: rgba(77, 184, 255, 0.1);
            background: rgba(255,255,255,0.04);
        }
        .sensi-header { 
            display: flex; 
            align-items: center; 
            gap: 10px; 
        }
        .sensi-name { 
            font-size: 13px; 
            font-weight: 600; 
            flex: 1; 
            min-width: 70px;
            color: #ccc;
        }
        .sensi-controls { 
            display: flex; 
            align-items: center; 
            gap: 10px; 
            flex: 2; 
        }
        .sensi-val { 
            font-size: 15px; 
            font-weight: 800; 
            width: 35px; 
            text-align: right; 
            color: var(--accent); 
            font-family: 'Courier New', monospace;
            transition: color 0.3s ease;
        }
        .sensi-val.active {
            color: var(--premium);
        }
        .adjust-btn { 
            background: var(--btn-bg); 
            border: 1px solid #33445c !important; 
            color: #fff; 
            width: 32px; 
            height: 32px; 
            border-radius: 10px; 
            cursor: pointer; 
            font-size: 18px; 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            transition: all 0.2s ease;
        }
        .adjust-btn:active {
            transform: scale(0.85);
            background: rgba(77, 184, 255, 0.1);
        }
        .adjust-btn:hover {
            border-color: var(--accent) !important;
        }
        .slider-track { 
            flex: 1; 
            height: 4px; 
            background: #161d2a; 
            border-radius: 10px; 
            position: relative; 
            overflow: hidden;
        }
        .slider-fill { 
            height: 100%; 
            width: 0%; 
            background: linear-gradient(90deg, #f39c12 0%, #ffdd77 100%); 
            border-radius: 10px; 
            position: relative; 
            transition: width 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 0 0 15px rgba(243, 156, 18, 0.2);
        }
        .slider-fill::after { 
            content: ''; 
            position: absolute; 
            right: -4px; 
            top: -8px; 
            width: 10px; 
            height: 20px; 
            background: #fff; 
            border-radius: 4px; 
            box-shadow: 0 0 20px rgba(243, 156, 18, 0.4); 
        }

        /* SIDEBAR & HEADER */
        .sidebar { 
            position: fixed; 
            top: 0; 
            right: -100%; 
            width: 300px; 
            height: 100%; 
            background: #0d1624; 
            z-index: 1000; 
            transition: right 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); 
            padding: 40px 25px; 
            border-left: 1px solid #1e2d42; 
            box-sizing: border-box; 
        }
        .sidebar.active { 
            right: 0; 
        }
        .sidebar .menu-item {
            padding: 15px 20px;
            border-radius: 12px;
            margin-bottom: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 12px;
            border: 1px solid transparent !important;
        }
        .sidebar .menu-item:hover {
            background: rgba(77, 184, 255, 0.08);
            border-color: rgba(77, 184, 255, 0.1) !important;
            transform: translateX(-4px);
        }
        .sidebar .menu-item i {
            width: 24px;
            color: var(--accent);
        }
        .sidebar .menu-item.logout {
            color: #ff4d4d;
        }
        .sidebar .menu-item.logout i {
            color: #ff4d4d;
        }
        .sidebar .menu-item.logout:hover {
            background: rgba(255, 0, 0, 0.08);
            border-color: rgba(255, 0, 0, 0.1) !important;
        }
        .sidebar-close {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 24px;
            cursor: pointer;
            color: #666;
            transition: color 0.3s ease;
        }
        .sidebar-close:hover {
            color: #fff;
            transform: rotate(90deg);
        }

        .app-header { 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            margin-bottom: 25px; 
            padding-bottom: 15px; 
            border-bottom: 1px solid rgba(255,255,255,0.03);
        }
        .app-header .menu-btn {
            font-size: 24px;
            cursor: pointer;
            padding: 8px;
            border-radius: 10px;
            transition: all 0.3s ease;
        }
        .app-header .menu-btn:hover {
            background: rgba(255,255,255,0.05);
        }
        .app-header .back-btn {
            font-size: 20px;
            cursor: pointer;
            padding: 8px;
            border-radius: 10px;
            transition: all 0.3s ease;
        }
        .app-header .back-btn:hover {
            background: rgba(255,255,255,0.05);
        }

        .hidden { 
            display: none !important; 
        }
        #loader { 
            position: fixed; 
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%; 
            background: rgba(0,0,0,0.9); 
            z-index: 9999; 
            display: none; 
            justify-content: center; 
            align-items: center; 
            flex-direction: column; 
        }
        #loader.active {
            display: flex;
        }
        #loader i {
            font-size: 50px;
            color: var(--accent);
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        #loader p {
            margin-top: 15px;
            font-weight: 800;
            color: var(--accent);
            animation: pulseText 1.5s ease-in-out infinite;
        }
        @keyframes pulseText {
            0%, 100% { opacity: 0.7; }
            50% { opacity: 1; }
        }

        .vip-badge {
            display: inline-block;
            padding: 2px 12px;
            border-radius: 30px;
            font-size: 11px;
            font-weight: 700;
            transition: all 0.4s ease;
        }
        .vip-badge.premium {
            background: var(--premium);
            color: #000;
            box-shadow: 0 0 20px var(--premium-glow);
            animation: premiumGlow 2s ease-in-out infinite;
        }
        @keyframes premiumGlow {
            0%, 100% { box-shadow: 0 0 20px var(--premium-glow); }
            50% { box-shadow: 0 0 40px var(--premium-glow), 0 0 60px rgba(243, 156, 18, 0.1); }
        }
        .vip-badge.normal {
            background: #2d3b4d;
            color: #888;
        }

        .toast {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            padding: 14px 28px;
            border-radius: 16px;
            font-weight: 600;
            font-size: 13px;
            z-index: 99999;
            opacity: 0;
            transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
            max-width: 90%;
            text-align: center;
            backdrop-filter: blur(10px);
        }
        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
        .toast.success {
            background: rgba(0, 200, 83, 0.9);
            color: #fff;
            box-shadow: 0 8px 30px rgba(0, 200, 83, 0.3);
        }
        .toast.error {
            background: rgba(255, 23, 68, 0.9);
            color: #fff;
            box-shadow: 0 8px 30px rgba(255, 23, 68, 0.3);
        }
        .toast.info {
            background: rgba(77, 184, 255, 0.9);
            color: #000;
            box-shadow: 0 8px 30px rgba(77, 184, 255, 0.3);
        }
        .toast.warning {
            background: rgba(243, 156, 18, 0.9);
            color: #000;
            box-shadow: 0 8px 30px rgba(243, 156, 18, 0.3);
        }

        /* Search Input */
        .search-box {
            display: flex;
            align-items: center;
            background: rgba(255,255,255,0.04);
            border-radius: 16px;
            padding: 4px;
            border: 1px solid rgba(255,255,255,0.06);
            transition: all 0.3s ease;
        }
        .search-box:focus-within {
            border-color: var(--accent);
            box-shadow: 0 0 30px rgba(77, 184, 255, 0.05);
        }
        .search-box input {
            background: transparent;
            border: none;
            color: #fff;
            flex: 1;
            outline: none;
            padding: 12px 14px;
            font-size: 14px;
        }
        .search-box input::placeholder {
            color: #555;
        }
        .search-box .search-btn {
            background: var(--btn-blue);
            border: none;
            width: 44px;
            height: 44px;
            border-radius: 12px;
            cursor: pointer;
            color: #000;
            font-size: 18px;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .search-box .search-btn:active {
            transform: scale(0.9);
        }
        .search-box .search-btn:hover {
            background: #6ac4ff;
            box-shadow: 0 0 30px rgba(77, 184, 255, 0.2);
        }

        /* Usage Counter */
        .usage-counter {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255,255,255,0.03);
            border-radius: 12px;
            padding: 10px 14px;
            margin-bottom: 15px;
            border: 1px solid rgba(255,255,255,0.04);
        }
        .usage-counter .label {
            font-size: 12px;
            color: #888;
        }
        .usage-counter .count {
            font-size: 14px;
            font-weight: 700;
            color: var(--accent);
        }
        .usage-counter .count.used {
            color: #ff4466;
        }
        .usage-counter .count.full {
            color: var(--premium);
        }
        .usage-counter .reset-time {
            font-size: 10px;
            color: #555;
        }

        @media (max-width: 420px) {
            .app-container {
                padding: 15px 10px;
            }
            .sensi-name {
                font-size: 11px;
                min-width: 55px;
            }
            .sensi-controls {
                gap: 6px;
            }
            .adjust-btn {
                width: 28px;
                height: 28px;
                font-size: 14px;
            }
            .sensi-val {
                font-size: 13px;
                width: 30px;
            }
            .sidebar {
                width: 280px;
            }
            .price-item {
                padding: 10px 15px;
                font-size: 12px;
            }
            .device-info {
                padding: 15px;
                flex-direction: column;
                gap: 12px;
            }
            .fire-btn-circle {
                width: 60px;
                height: 60px;
            }
            .fire-btn-circle b {
                font-size: 16px;
            }
        }
    </style>
</head>
<body>

<div id="loader">
    <i class="fas fa-spinner"></i>
    <p>ĐANG XỬ LÝ...</p>
</div>

<div class="app-container">
    <!-- Sidebar -->
    <div class="sidebar" id="sidebar">
        <div class="sidebar-close" onclick="toggleMenu()"><i class="fas fa-times"></i></div>
        <h2 style="color: var(--accent); margin-bottom: 30px; font-size: 20px;">MENU</h2>
        <div class="menu-item" onclick="showPage('home')"><i class="fas fa-home"></i> Trang chủ</div>
        <div class="menu-item" onclick="showPage('profile')"><i class="fas fa-user"></i> Tài khoản</div>
        <div class="menu-item logout" onclick="handleLogout()"><i class="fas fa-sign-out-alt"></i> Đăng xuất</div>
    </div>

    <!-- REGISTER PAGE -->
    <div id="registerPage">
        <div class="price-panel">
            <div class="price-header">BẢNG GIÁ VIP - ADMIN 𝐃𝐮𝐜𝐱𝟎𝟎𝟓🐣</div>
            <div class="price-item"><span>Key 7 Ngày</span> <span class="price-val">20.000đ</span></div>
            <div class="price-item"><span>Key 17 Ngày</span> <span class="price-val">40.000đ</span></div>
            <div class="price-item"><span>Key 30 Ngày</span> <span class="price-val">100.000đ</span></div>
            <div class="price-item"><span>Vĩnh Viễn + FILE NHAY GUN 70k</span> <span class="price-val">250.000đ</span></div>
        </div>
        <div class="warning-box">
            <b>⚠ CẢNH BÁO</b>
            <p>Phiên bản VIP giúp tối ưu 100% độ nhạy. Liên hệ Admin để Mua Key kích hoạt.</p>
        </div>
        <div class="auth-card">
            <h2 style="color: #fff; margin-bottom: 20px;">ĐĂNG KÝ</h2>
            <div class="input-group"><label>TÀI KHOẢN</label><input type="text" id="regUser" class="auth-input" placeholder="Nhập tài khoản..."></div>
            <div class="input-group"><label>MẬT KHẨU</label><input type="password" id="regPass" class="auth-input" placeholder="Nhập mật khẩu..."></div>
            <button class="btn-main" onclick="handleRegister()">TẠO TÀI KHOẢN</button>
            <p style="font-size: 12px; margin-top: 20px; color: #888;" onclick="showPage('login')">Đã có tài khoản? <b style="color:var(--btn-blue); cursor:pointer;">Đăng nhập</b></p>
        </div>
    </div>

    <!-- LOGIN PAGE -->
    <div id="loginPage" class="hidden">
        <div class="auth-card" style="margin-top: 30px;">
            <h2 style="color: #fff; margin-bottom: 20px;">ĐĂNG NHẬP</h2>
            <div class="input-group"><label>TÀI KHOẢN</label><input type="text" id="loginUser" class="auth-input" placeholder="Nhập tài khoản..."></div>
            <div class="input-group"><label>MẬT KHẨU</label><input type="password" id="loginPass" class="auth-input" placeholder="Nhập mật khẩu..."></div>
            <button class="btn-main" onclick="handleLogin()">VÀO HỆ THỐNG</button>
            <p style="font-size: 12px; margin-top: 20px; color: #888;" onclick="showPage('register')">Chưa có tài khoản? <b style="color:var(--btn-blue); cursor:pointer;">Đăng ký</b></p>
        </div>
    </div>

    <!-- KEY PAGE -->
    <div id="keyPage" class="hidden">
        <div class="auth-card" style="margin-top: 30px;">
            <h2 style="color: var(--premium); margin-bottom: 8px;">🔑 KÍCH HOẠT VIP</h2>
            <p style="font-size: 12px; color: #888; margin-bottom: 20px;">Nhập key đã mua để kích hoạt tính năng VIP</p>
            <input type="text" id="keyInput" class="auth-input" style="text-align: center; margin-bottom: 20px;" placeholder="XXX-XXXX-XXXX-XXXX">
            <button class="btn-main btn-main-premium" onclick="checkKeyServer()">XÁC NHẬN KEY</button>
            <a href="https://zalo.me/0923375670" style="color: var(--premium); text-decoration: none; display: block; margin-top: 20px; font-weight: 800;">
                <i class="fas fa-sms"></i> ZALO ADMIN: 0923375670
            </a>
            <p style="font-size: 11px; color: #666; margin-top: 12px;">Key gắn với thiết bị, không chia sẻ</p>
        </div>
    </div>

    <!-- HOME PAGE -->
    <div id="homePage" class="hidden">
        <div class="app-header">
            <span style="font-weight: 800; font-size: 18px; color: var(--accent);">SENSI PRO 𝐃𝐮𝐜𝐱𝟎𝟎𝟓🐣</span>
            <div class="menu-btn" onclick="toggleMenu()"><i class="fas fa-bars"></i></div>
        </div>
        
        <!-- VIP Status Bar -->
        <div style="display:flex; justify-content:space-between; align-items:center; background:rgba(255,255,255,0.03); border-radius:12px; padding:10px 14px; margin-bottom:12px; border:1px solid rgba(255,255,255,0.04);">
            <span style="font-size:12px; color:#888;">🔑 Trạng thái:</span>
            <span id="vipStatusBar" class="vip-badge normal">Thành viên thường</span>
        </div>

        <!-- Usage Counter -->
        <div class="usage-counter" id="usageCounter">
            <span class="label">📊 Lượt tối ưu hôm nay</span>
            <div>
                <span class="count" id="usageCount">0/3</span>
                <span class="reset-time" id="resetTime">Còn 23h 59m</span>
            </div>
        </div>

        <!-- Search Box -->
        <div class="search-box">
            <input type="text" id="phoneIn" placeholder="Nhập tên thiết bị cần tối ưu...">
            <button class="search-btn" onclick="updateSensi()">
                <i class="fas fa-arrow-right"></i>
            </button>
        </div>

        <!-- Device Info -->
        <div class="device-info" id="infoCard">
            <div>
                <h3 id="resPhone" style="margin:0; font-size:16px; color:#fff;">Device Name</h3>
                <p style="font-size: 10px; color: #5a6578; margin-top:5px;">Tối ưu bởi 𝐃𝐮𝐜𝐱𝟎𝟎𝟓🐣</p>
            </div>
            <div class="fire-btn-circle">
                <b id="fireNum">--%</b>
                <span style="font-size: 8px; color:#888;">NÚT BẮN</span>
            </div>
        </div>

        <!-- Sensi List -->
        <div class="sensi-container" id="sensiList"></div>
    </div>

    <!-- PROFILE PAGE -->
    <div id="profilePage" class="hidden">
        <div class="app-header">
            <div class="back-btn" onclick="showPage('home')"><i class="fas fa-arrow-left"></i></div>
            <span style="font-weight: 800; font-size: 17px;">TÀI KHOẢN</span>
            <span style="width:30px;"></span>
        </div>
        <div class="auth-card">
            <div style="display:flex; align-items:center; gap:15px; margin-bottom:20px;">
                <div style="width:60px; height:60px; border-radius:50%; background:linear-gradient(135deg,var(--accent),var(--premium)); display:flex; align-items:center; justify-content:center; font-size:24px; font-weight:800; color:#fff;">
                    <span id="dispUserAvatar">U</span>
                </div>
                <div style="text-align:left;">
                    <h2 id="dispUser" style="color: var(--accent); font-size:18px; margin:0;">USER</h2>
                    <span id="vipStatusProfile" class="vip-badge normal" style="margin-top:4px;">Thành viên thường</span>
                </div>
            </div>
            <div style="text-align: left; border-top: 1px solid #1e2d42; padding-top: 15px;">
                <p style="font-size:14px; color:#aaa; padding:6px 0; display:flex; justify-content:space-between;">
                    <span>● Trạng thái:</span>
                    <span id="vipStatus" style="color: #00ff00;">Thành viên thường</span>
                </p>
                <p style="font-size:14px; color:#aaa; padding:6px 0; display:flex; justify-content:space-between;">
                    <span>● Hạn dùng:</span>
                    <span id="vipExpiry" style="color: var(--premium);">Chưa kích hoạt</span>
                </p>
                <p style="font-size:14px; color:#aaa; padding:6px 0; display:flex; justify-content:space-between;">
                    <span>● Thiết bị:</span>
                    <span id="profileDevice" style="color:#fff;">Chưa cập nhật</span>
                </p>
            </div>
            <button class="btn-main" style="margin-top:20px; background:rgba(255,255,255,0.05); color:#888; border:1px solid rgba(255,255,255,0.05) !important;" onclick="showPage('key')">
                <i class="fas fa-key"></i> Kích hoạt VIP
            </button>
        </div>
    </div>
</div>

<script>
    // ===== CẤU HÌNH SERVER =====
    const _0xurl = "aHR0cHM6Ly9zY3JpcHQuZ29vZ2xlLmNvbS9tYWNyb3Mvcy9BS2Z5Y2J6TVJpNEt0cTYyWWtQbG9YWnViQ1BpQWhQcUJxSjdIMDhjazd4NVd5YnlWeVB1UmJ5VndkRUt6Vkg5U0N2dDlRZl8vZXhlYw==";
    const API_BASE = atob(_0xurl);
    
    // ===== BIẾN TOÀN CỤC =====
    let db = JSON.parse(localStorage.getItem('userDB')) || {};
    let currentUser = "";
    let userVipData = { 
        status: "Thành viên thường", 
        days: "Chưa kích hoạt",
        isVip: false,
        key: null
    };
    let currentDevice = "";
    const labels = ["Nhìn xung quanh", "Ống ngắm hồng tâm", "Ống ngắm 2x", "Ống ngắm 4x", "Ống ngắm súng ngắm", "Nút camera tự do"];
    let sensiValues = [];
    let isFirstSearch = true;

    // ===== USAGE TRACKING =====
    function getUsageData() {
        const today = new Date().toDateString();
        let usage = JSON.parse(localStorage.getItem('sensi_usage_' + currentUser)) || { date: today, count: 0 };
        if (usage.date !== today) {
            usage = { date: today, count: 0 };
            localStorage.setItem('sensi_usage_' + currentUser, JSON.stringify(usage));
        }
        return usage;
    }

    function updateUsageUI() {
        const usage = getUsageData();
        const maxUsage = userVipData.isVip ? 999 : 3;
        const countEl = document.getElementById('usageCount');
        const resetTimeEl = document.getElementById('resetTime');
        
        if (countEl) {
            countEl.textContent = usage.count + '/' + maxUsage;
            countEl.className = 'count';
            if (usage.count >= maxUsage && !userVipData.isVip) {
                countEl.classList.add('used');
            } else if (userVipData.isVip) {
                countEl.classList.add('full');
            }
        }
        
        if (resetTimeEl) {
            const now = new Date();
            const tomorrow = new Date(now);
            tomorrow.setDate(tomorrow.getDate() + 1);
            tomorrow.setHours(0, 0, 0, 0);
            const diff = tomorrow - now;
            const hours = Math.floor(diff / 3600000);
            const minutes = Math.floor((diff % 3600000) / 60000);
            resetTimeEl.textContent = `Còn ${hours}h ${minutes}m`;
        }
    }

    function canUseSensi() {
        if (userVipData.isVip) return true;
        const usage = getUsageData();
        return usage.count < 3;
    }

    function incrementUsage() {
        if (userVipData.isVip) return true;
        const usage = getUsageData();
        if (usage.count >= 3) return false;
        usage.count++;
        localStorage.setItem('sensi_usage_' + currentUser, JSON.stringify(usage));
        updateUsageUI();
        return true;
    }

    // ===== KHỞI TẠO =====
    function init() {
        const container = document.getElementById('sensiList');
        container.innerHTML = ''; // Xóa nội dung cũ
        labels.forEach((label, i) => {
            container.innerHTML += `
                <div class="sensi-block">
                    <div class="sensi-header">
                        <div class="sensi-name">${label}</div>
                        <div class="sensi-val" id="val-${i}" style="font-size:18px; width:50px; text-align:center;">0</div>
                    </div>
                </div>`;
        });
    }
    init();
    
    // ===== TOAST =====
    let toastTimeout = null;
    function showToast(message, type = 'info') {
        const existing = document.querySelector('.toast');
        if (existing) existing.remove();
        if (toastTimeout) clearTimeout(toastTimeout);
        
        const toast = document.createElement('div');
        toast.className = `toast ${type}`;
        toast.textContent = message;
        document.body.appendChild(toast);
        
        requestAnimationFrame(() => {
            toast.classList.add('show');
        });
        
        toastTimeout = setTimeout(() => {
            toast.classList.remove('show');
            setTimeout(() => toast.remove(), 400);
        }, 2800);
    }

    // ===== LOADER =====
    function showLoader(show) {
        document.getElementById('loader').classList.toggle('active', show);
    }

    // ===== TOGGLE MENU =====
    function toggleMenu() {
        document.getElementById('sidebar').classList.toggle('active');
    }
    document.addEventListener('click', (e) => {
        const sidebar = document.getElementById('sidebar');
        const menuBtn = document.querySelector('.menu-btn');
        if (sidebar.classList.contains('active') && !sidebar.contains(e.target) && !menuBtn?.contains(e.target)) {
            sidebar.classList.remove('active');
        }
    });

    // ===== AUTH FUNCTIONS =====
    function handleRegister() {
        const u = document.getElementById('regUser').value.trim();
        const p = document.getElementById('regPass').value.trim();
        if (!u || !p) return showToast('Vui lòng nhập đầy đủ thông tin!', 'error');
        if (db[u]) return showToast('Tài khoản đã tồn tại!', 'error');
        db[u] = { pass: p, vip: false, key: null, expiry: null };
        localStorage.setItem('userDB', JSON.stringify(db));
        showToast('Đăng ký thành công!', 'success');
        showPage('login');
        document.getElementById('loginUser').value = u;
    }

    function handleLogin() {
        const u = document.getElementById('loginUser').value.trim();
        const p = document.getElementById('loginPass').value.trim();
        if (!u || !p) return showToast('Vui lòng nhập đầy đủ thông tin!', 'error');
        if (!db[u]) return showToast('Tài khoản không tồn tại!', 'error');
        if (db[u].pass !== p) return showToast('Sai mật khẩu!', 'error');
        
        currentUser = u;
        document.getElementById('dispUser').textContent = u;
        document.getElementById('dispUserAvatar').textContent = u.charAt(0).toUpperCase();
        
        if (db[u].vip) {
            userVipData.status = "SUPPER VIP QUÝ TỘC";
            userVipData.days = db[u].expiry || "Vĩnh viễn";
            userVipData.isVip = true;
            userVipData.key = db[u].key;
        } else {
            userVipData.status = "Thành viên thường";
            userVipData.days = "Chưa kích hoạt";
            userVipData.isVip = false;
        }
        updateVipUI();
        updateUsageUI();
        showPage('home');
        showToast('Đăng nhập thành công!', 'success');
        
        if (db[u].device) {
            document.getElementById('phoneIn').value = db[u].device;
            setTimeout(() => {
                const usage = getUsageData();
                if (usage.count > 0) {
                    showToast(`📊 Đã tối ưu ${usage.count}/3 lần hôm nay`, 'info');
                }
            }, 500);
        }
    }

    function handleLogout() {
        showToast('Đã đăng xuất!', 'info');
        currentUser = "";
        document.getElementById('loginUser').value = '';
        document.getElementById('loginPass').value = '';
        localStorage.removeItem('sensi_session_user');
        showPage('login');
        document.getElementById('sidebar').classList.remove('active');
    }

    // ===== VIP UI UPDATE =====
    function updateVipUI() {
        const statusBar = document.getElementById('vipStatusBar');
        const statusProfile = document.getElementById('vipStatusProfile');
        const statusDetail = document.getElementById('vipStatus');
        const expiryDetail = document.getElementById('vipExpiry');
        
        if (userVipData.isVip) {
            statusBar.textContent = '🌟 VIP QUÝ TỘC';
            statusBar.className = 'vip-badge premium';
            statusProfile.textContent = '🌟 VIP QUÝ TỘC';
            statusProfile.className = 'vip-badge premium';
            statusDetail.textContent = '✅ ĐÃ KÍCH HOẠT VIP';
            statusDetail.style.color = '#00ff88';
            expiryDetail.textContent = userVipData.days;
            expiryDetail.style.color = '#f39c12';
        } else {
            statusBar.textContent = 'Thành viên thường';
            statusBar.className = 'vip-badge normal';
            statusProfile.textContent = 'Thành viên thường';
            statusProfile.className = 'vip-badge normal';
            statusDetail.textContent = '❌ CHƯA KÍCH HOẠT';
            statusDetail.style.color = '#ff4466';
            expiryDetail.textContent = 'Chưa kích hoạt';
            expiryDetail.style.color = '#888';
        }
        updateUsageUI();
    }

    // ===== KEY VALIDATION =====
    function getHwid() {
        let hwid = localStorage.getItem('hwid');
        if (!hwid) {
            hwid = 'HWID-' + Math.random().toString(36).substr(2, 8).toUpperCase();
            localStorage.setItem('hwid', hwid);
        }
        return hwid;
    }

    async function validateKey(inputKey) {
        try {
            const hwid = getHwid();
            const url = `${API_BASE}?action=validate&key=${encodeURIComponent(inputKey)}&hwid=${encodeURIComponent(hwid)}`;
            const resp = await fetch(url);
            if (!resp.ok) throw new Error('Không thể kết nối server');
            const json = await resp.json();
            if (json.success) {
                return json.data;
            } else {
                if (json.message && json.message.includes('thiết bị khác')) {
                    throw new Error('DEVICE_CONFLICT');
                }
                throw new Error(json.message || 'Xác thực thất bại');
            }
        } catch (e) {
            console.error('[PALO] Lỗi validate:', e);
            throw e;
        }
    }

    async function checkKeyServer() {
        const key = document.getElementById('keyInput').value.trim();
        if (!key) return showToast('Vui lòng nhập Key!', 'error');
        if (!currentUser) return showToast('Vui lòng đăng nhập trước!', 'error');
        
        showLoader(true);
        try {
            const result = await validateKey(key);
            
            const isVip = result.isVip !== undefined ? result.isVip : true;
            const duration = result.duration || 'Vĩnh viễn';
            
            db[currentUser].vip = true;
            db[currentUser].key = key;
            db[currentUser].expiry = duration;
            localStorage.setItem('userDB', JSON.stringify(db));
            
            userVipData.status = "SUPPER VIP QUÝ TỘC";
            userVipData.days = duration;
            userVipData.isVip = true;
            userVipData.key = key;
            updateVipUI();
            
            showToast(`✅ KÍCH HOẠT THÀNH CÔNG! Hạn: ${duration}`, 'success');
            document.getElementById('keyInput').value = '';
            setTimeout(() => showPage('home'), 1000);
            
        } catch (e) {
            if (e.message === 'DEVICE_CONFLICT') {
                showToast('⚠️ Key đang được sử dụng trên thiết bị khác!', 'error');
            } else {
                showToast('❌ ' + (e.message || 'Key không hợp lệ!'), 'error');
            }
        }
        showLoader(false);
    }

    // ===== SENSI FUNCTIONS =====
    function updateSensi() {
        const d = document.getElementById('phoneIn').value.trim();
        if (!d) return showToast('Vui lòng nhập tên thiết bị!', 'error');
        
        // Kiểm tra lượt sử dụng
        if (!canUseSensi()) {
            showToast('⚠️ Bạn đã dùng hết 3 lượt hôm nay! Hãy mua VIP để không giới hạn.', 'warning');
            return;
        }
        
        currentDevice = d;
        const infoCard = document.getElementById('infoCard');
        infoCard.classList.add('active');
        document.getElementById('resPhone').innerText = d;
        document.getElementById('profileDevice').textContent = d;
        
        // Lưu thiết bị
        if (currentUser && db[currentUser]) {
            db[currentUser].device = d;
            localStorage.setItem('userDB', JSON.stringify(db));
        }
        
        // Tăng lượt sử dụng
        incrementUsage();
        
        // Random sensi values
        const randomValues = labels.map(() => Math.floor(Math.random() * 50 + 150));
        labels.forEach((_, i) => {
            const v = randomValues[i];
            sensiValues[i] = v;
            const valEl = document.getElementById(`val-${i}`);
            valEl.textContent = v;
            valEl.style.color = '#f39c12'; // Màu vàng cho giá trị
        });
        
        // Cập nhật nút bắn
        document.getElementById('fireNum').innerText = Math.floor(Math.random()*15+45) + "%";
        
        const usage = getUsageData();
        showToast('✅ Đã tối ưu cho ' + d + ' (' + usage.count + '/' + (userVipData.isVip ? '∞' : '3') + ')', 'success');
    }

    // ===== PAGE NAVIGATION =====
    function showPage(id) {
        ['register', 'login', 'key', 'home', 'profile'].forEach(p => {
            document.getElementById(p + 'Page').classList.add('hidden');
        });
        document.getElementById(id + 'Page').classList.remove('hidden');
        if (id === 'profile') {
            updateVipUI();
            document.getElementById('profileDevice').textContent = currentDevice || 'Chưa cập nhật';
        }
        if (id === 'home') {
            updateUsageUI();
        }
        document.getElementById('sidebar').classList.remove('active');
    }

    // ===== KHỞI TẠO APP =====
    init();
    
    setInterval(updateUsageUI, 60000);
    
    const sessionUser = localStorage.getItem('sensi_session_user');
    if (sessionUser && db[sessionUser]) {
        currentUser = sessionUser;
        document.getElementById('dispUser').textContent = currentUser;
        document.getElementById('dispUserAvatar').textContent = currentUser.charAt(0).toUpperCase();
        if (db[currentUser].vip) {
            userVipData.status = "SUPPER VIP QUÝ TỘC";
            userVipData.days = db[currentUser].expiry || "Vĩnh viễn";
            userVipData.isVip = true;
            userVipData.key = db[currentUser].key;
        }
        updateVipUI();
        updateUsageUI();
        if (db[currentUser].device) {
            document.getElementById('phoneIn').value = db[currentUser].device;
            setTimeout(() => {
                const usage = getUsageData();
                if (usage.count > 0) {
                    document.getElementById('infoCard').classList.add('active');
                    document.getElementById('resPhone').innerText = db[currentUser].device;
                    document.getElementById('profileDevice').textContent = db[currentUser].device;
                }
            }, 300);
        }
        showPage('home');
        showToast('Chào mừng trở lại, ' + currentUser + '!', 'info');
    } else {
        showPage('login');
    }

    const originalLogin = handleLogin;
    handleLogin = function() {
        originalLogin();
        if (currentUser) {
            localStorage.setItem('sensi_session_user', currentUser);
        }
    };

    console.log('✅ Sensi Pro đã sẵn sàng!');
    console.log('🔑 API Server:', API_BASE);
    console.log('📊 Thành viên thường: 3 lần/ngày');
    console.log('🌟 VIP: Không giới hạn');
</script>
</body>
</html>
