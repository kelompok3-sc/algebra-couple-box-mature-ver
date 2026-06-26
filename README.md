<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Algebra Couple Box - Premium Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;800;900&display=swap" rel="stylesheet">
    
    <!-- Chosen Palette: Neo-Brutalism (Slate-800, Rose-500, Emerald-500, Indigo-500, Amber-400) -->
    <!-- Application Structure Plan: Mengadopsi tata letak berbasis kartu yang kokoh (brutal-card). Alur dimulai dari Welcome Screen, lalu masuk ke antarmuka utama yang memiliki Navigasi Sticky di atas. Susunan komponen dipertahankan (Input -> Pusat Bahan -> Papan Ruas -> Papan Persamaan + Log -> Kontrol) namun disajikan dalam kontainer Neo-Brutalisme agar terlihat profesional, tegas, dan modern untuk siswa kelas 7 SMP. -->
    
    <style>
        body {
            font-family: 'Outfit', sans-serif;
            background-color: #f8fafc;
            background-image: radial-gradient(#cbd5e1 2px, transparent 2px);
            background-size: 24px 24px;
            color: #0f172a;
            overflow-x: hidden;
        }

        /* --- Neo-Brutalism Design System --- */
        .brutal-card {
            background-color: #ffffff;
            border: 3px solid #1e293b;
            border-radius: 1.5rem;
            box-shadow: 6px 6px 0px #1e293b;
            transition: all 0.2s ease-in-out;
        }
        
        .brutal-card:hover {
            transform: translate(-2px, -2px);
            box-shadow: 8px 8px 0px #1e293b;
        }

        .brutal-btn {
            border: 3px solid #1e293b;
            border-radius: 1rem;
            box-shadow: 4px 4px 0px #1e293b;
            font-weight: 800;
            transition: all 0.1s ease-in-out;
            cursor: pointer;
        }

        .brutal-btn:active {
            transform: translate(4px, 4px);
            box-shadow: 0px 0px 0px #1e293b;
        }

        .brutal-input {
            border: 3px solid #1e293b;
            border-radius: 0.75rem;
            font-weight: 800;
            color: #1e293b;
            outline: none;
            transition: all 0.2s;
        }

        .brutal-input:focus {
            box-shadow: 3px 3px 0px #1e293b;
            transform: translate(-1px, -1px);
        }

        .brutal-badge {
            border: 3px solid #1e293b;
            box-shadow: 3px 3px 0px #1e293b;
        }

        /* --- Animasi --- */
        .page-transition {
            animation: fadeIn 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .shape-enter {
            animation: popIn 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }
        @keyframes popIn {
            0% { transform: scale(0.5) rotate(-5deg); opacity: 0; }
            100% { transform: scale(1) rotate(0deg); opacity: 1; }
        }

        .shake-effect {
            animation: shake 0.4s ease-in-out;
        }
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-6px); }
            40%, 80% { transform: translateX(6px); }
        }

        .zero-pair-burst {
            font-size: 1.5rem;
            font-weight: 900;
            color: #f43f5e;
            text-shadow: 2px 2px 0px #1e293b, -2px -2px 0px #1e293b;
            animation: burstAnim 1s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
            pointer-events: none;
            position: absolute;
            z-index: 50;
        }
        @keyframes burstAnim {
            0% { transform: scale(0.5); opacity: 0; }
            20% { transform: scale(1.2); opacity: 1; }
            70% { transform: scale(1.1); opacity: 1; }
            100% { transform: scale(1.5); opacity: 0; }
        }

        .pending-ghost {
            opacity: 0.5;
            border-style: dashed !important;
            animation: pulse-border 1s infinite alternate;
        }
        @keyframes pulse-border {
            0% { transform: scale(0.95); }
            100% { transform: scale(1.03); }
        }

        /* --- Elemen Aljabar --- */
        .shape-container {
            display: flex;
            flex-wrap: wrap;
            align-content: flex-start;
            justify-content: center;
            gap: 0.5rem;
            min-height: 140px;
            transition: all 0.3s ease;
            position: relative;
        }

        .var-x {
            width: 44px; height: 44px; display: flex; align-items: center; justify-content: center;
            font-weight: 900; font-size: 1.15rem; border-radius: 12px; border: 3px solid #1e293b; color: white;
            transition: transform 0.2s;
        }
        .const-c {
            width: 44px; height: 44px; display: flex; align-items: center; justify-content: center;
            font-weight: 900; font-size: 1.15rem; border-radius: 50%; border: 3px solid #1e293b; color: white;
            transition: transform 0.2s;
        }
        
        .var-x:hover, .const-c:hover { transform: scale(1.1) rotate(5deg); }

        .bg-pos { background-color: #10b981; } 
        .bg-neg { background-color: #f43f5e; }

        .frac-label {
            position: absolute; z-index: 10; color: #1e293b; font-size: 0.8rem; font-weight: 900;
            text-shadow: 2px 2px 0px rgba(255,255,255,0.9), -2px -2px 0px rgba(255,255,255,0.9);
        }

        /* Custom Scrollbar for Log */
        .log-scroll::-webkit-scrollbar { width: 8px; }
        .log-scroll::-webkit-scrollbar-track { background: #e2e8f0; border-radius: 8px; }
        .log-scroll::-webkit-scrollbar-thumb { background: #94a3b8; border-radius: 8px; border: 2px solid #1e293b; }
        
        .modal-overlay { background-color: rgba(15, 23, 42, 0.7); backdrop-filter: blur(4px); }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center">

    <!-- ========================================== -->
    <!-- 1. HALAMAN SELAMAT DATANG (WELCOME SCREEN) -->
    <!-- ========================================== -->
    <div id="welcome-screen" class="w-full max-w-xl brutal-card p-8 md:p-12 text-center space-y-8 page-transition mx-4 relative overflow-hidden">
        <div class="space-y-3">
            <div class="inline-flex items-center justify-center w-20 h-20 bg-indigo-100 border-[3px] border-slate-800 rounded-2xl text-4xl mb-2 shadow-[4px_4px_0px_#1e293b] rotate-3">
                📐
            </div>
            <h1 class="text-3xl md:text-5xl font-black text-slate-800 tracking-tight leading-tight">
                Algebra<br><span class="text-indigo-600">Couple Box</span>
            </h1>
            <p class="text-md font-bold text-slate-500 max-w-sm mx-auto">Selesaikan Persamaan Linear Satu Variabel secara logis dan menyenangkan.</p>
        </div>

        <div class="space-y-4 max-w-sm mx-auto relative z-10">
            <div class="text-left space-y-2">
                <label for="username" class="block font-black text-slate-800 text-sm text-center">Tuliskan Namamu Sebelum Memulai:</label>
                <input type="text" id="username" class="w-full p-4 brutal-input bg-slate-50 text-center text-lg placeholder-slate-400" placeholder="Namamu yang hebat...">
            </div>
            <button onclick="startGame()" class="brutal-btn w-full bg-rose-500 text-white font-black text-xl py-4 hover:bg-rose-400">
                Mulai Eksplorasi 🚀
            </button>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- 2. APLIKASI UTAMA (MAIN APP CONTAINER)     -->
    <!-- ========================================== -->
    <div id="main-app" class="hidden w-full min-h-screen flex flex-col items-center page-transition">
        
        <!-- Sticky Navigation -->
        <nav class="w-full bg-white border-b-[3px] border-slate-800 p-4 sticky top-0 z-40 shadow-sm">
            <div class="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
                <div class="text-xl md:text-2xl font-black text-slate-800 tracking-tight flex items-center gap-2">
                    <span class="text-3xl">📐</span> Algebra Box
                </div>
                <div class="flex items-center gap-3">
                    <div class="hidden md:block font-bold text-slate-600 text-sm mr-2">
                        Halo, <span id="player-greeting" class="text-indigo-600 font-black">Sahabat</span>!
                    </div>
                    <button onclick="showHelpModal()" class="brutal-btn bg-amber-400 text-amber-950 px-4 py-2 text-sm hover:bg-amber-300">
                        📖 Panduan
                    </button>
                    <div class="bg-indigo-100 px-4 py-2 border-[3px] border-slate-800 rounded-xl text-sm font-black shadow-[2px_2px_0px_#1e293b]">
                        ⭐ <span id="level-display">Level 1</span>
                    </div>
                </div>
            </div>
        </nav>

        <main class="flex-grow p-4 md:p-8 max-w-5xl mx-auto w-full space-y-10 mb-12">
            
            <!-- SECTION: INPUT SOAL -->
            <section id="custom-input-section" class="brutal-card bg-rose-50 p-6 md:p-8 relative scroll-mt-24">
                <div class="absolute -top-5 left-1/2 transform -translate-x-1/2 bg-rose-500 text-white px-6 py-1.5 rounded-full font-black text-sm md:text-base brutal-badge whitespace-nowrap">
                    ✍️ Masukkan Soal Disini
                </div>
                
                <div class="flex flex-col md:flex-row justify-center items-center gap-4 md:gap-6 mt-4 text-sm">
                    <!-- Ruas Kiri -->
                    <div class="flex flex-wrap items-center justify-center gap-2 bg-white p-3 rounded-2xl border-[3px] border-slate-800 shadow-[4px_4px_0px_#1e293b] relative">
                        <span class="text-[10px] font-black text-slate-800 absolute -top-3 left-3 bg-white px-1 border-x-[3px] border-t-[3px] border-slate-800 rounded-t-lg">Ruas Kiri</span>
                        
                        <select id="custom-l-xop" class="brutal-input bg-slate-50 px-1.5 py-1">
                            <option value="+">+</option>
                            <option value="-">-</option>
                        </select>
                        <input type="text" id="custom-lx" class="w-16 p-1.5 brutal-input bg-white text-center" value="2" placeholder="e.g. 1/2">
                        <span class="font-black text-slate-800 text-lg mr-1">x</span>
                        
                        <select id="custom-l-op" class="brutal-input bg-slate-50 px-1.5 py-1">
                            <option value="+">+</option>
                            <option value="-">-</option>
                        </select>
                        <input type="text" id="custom-lc" class="w-16 p-1.5 brutal-input bg-white text-center" value="3" placeholder="e.g. 1.5">
                    </div>
                    
                    <span class="font-black text-3xl text-slate-800">=</span>
                    
                    <!-- Ruas Kanan -->
                    <div class="flex flex-wrap items-center justify-center gap-2 bg-white p-3 rounded-2xl border-[3px] border-slate-800 shadow-[4px_4px_0px_#1e293b] relative">
                         <span class="text-[10px] font-black text-slate-800 absolute -top-3 left-3 bg-white px-1 border-x-[3px] border-t-[3px] border-slate-800 rounded-t-lg">Ruas Kanan</span>
                         
                        <select id="custom-r-xop" class="brutal-input bg-slate-50 px-1.5 py-1">
                            <option value="+">+</option>
                            <option value="-">-</option>
                        </select>
                        <input type="text" id="custom-rx" class="w-16 p-1.5 brutal-input bg-white text-center" value="1">
                        <span class="font-black text-slate-800 text-lg mr-1">x</span>
                        
                        <select id="custom-r-op" class="brutal-input bg-slate-50 px-1.5 py-1">
                            <option value="+">+</option>
                            <option value="-">-</option>
                        </select>
                        <input type="text" id="custom-rc" class="w-16 p-1.5 brutal-input bg-white text-center" value="7" placeholder="e.g. 3/4">
                    </div>
                </div>

                <div class="text-center mt-8">
                    <button onclick="loadCustomLevel()" class="brutal-btn bg-slate-800 text-white px-8 py-3 text-sm md:text-base hover:bg-slate-700">
                        Terapkan & Mainkan Soal! ✨
                    </button>
                </div>
            </section>

            <!-- SECTION: PUSAT BAHAN / KOTAK AJAIB -->
            <section class="brutal-card bg-indigo-50 p-6 md:p-8 relative">
                <div class="absolute -top-5 left-1/2 transform -translate-x-1/2 bg-indigo-500 text-white px-6 py-1.5 rounded-full font-black text-sm md:text-base brutal-badge whitespace-nowrap">
                    📦 Kotak Ajaib (Pusat Bahan)
                </div>
                <p class="text-center text-slate-600 text-xs md:text-sm font-bold mb-6 mt-2">Tarik benda, atau gunakan tombol L/R untuk mengirim ke ruas.</p>
                
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                    <!-- +X -->
                    <div draggable="true" ondragstart="handleSourceDragStart(event, 'x', 'pos')" class="cursor-grab bg-white border-[3px] border-slate-800 rounded-2xl p-4 flex flex-col items-center justify-between shadow-[4px_4px_0px_#1e293b] hover:-translate-y-1 transition-transform">
                        <div class="flex flex-col items-center w-full">
                            <span class="text-[11px] font-black text-emerald-600 mb-1">Positif x</span>
                            <div class="flex items-center justify-center gap-1 mb-3 w-full">
                                <input type="text" id="custom-source-x-pos" class="w-12 p-1 text-xs text-center brutal-input bg-slate-50" value="1" oninput="updateSourceVisuals()">
                                <span class="font-black text-sm text-slate-800">x</span>
                            </div>
                        </div>
                        <div id="source-badge-x-pos" class="var-x bg-pos">x</div>
                        <div class="flex gap-2 mt-4 w-full">
                            <button onclick="sendFromSource('x', 'pos', 'left')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">👈 L</button>
                            <button onclick="sendFromSource('x', 'pos', 'right')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">R 👉</button>
                        </div>
                    </div>
                    
                    <!-- -X -->
                    <div draggable="true" ondragstart="handleSourceDragStart(event, 'x', 'neg')" class="cursor-grab bg-white border-[3px] border-slate-800 rounded-2xl p-4 flex flex-col items-center justify-between shadow-[4px_4px_0px_#1e293b] hover:-translate-y-1 transition-transform">
                        <div class="flex flex-col items-center w-full">
                            <span class="text-[11px] font-black text-rose-500 mb-1">Negatif x</span>
                            <div class="flex items-center justify-center gap-1 mb-3 w-full">
                                <input type="text" id="custom-source-x-neg" class="w-12 p-1 text-xs text-center brutal-input bg-slate-50" value="1" oninput="updateSourceVisuals()">
                                <span class="font-black text-sm text-slate-800">x</span>
                            </div>
                        </div>
                        <div id="source-badge-x-neg" class="var-x bg-neg">-x</div>
                        <div class="flex gap-2 mt-4 w-full">
                            <button onclick="sendFromSource('x', 'neg', 'left')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">👈 L</button>
                            <button onclick="sendFromSource('x', 'neg', 'right')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">R 👉</button>
                        </div>
                    </div>
                    
                    <!-- +1 -->
                    <div draggable="true" ondragstart="handleSourceDragStart(event, 'c', 'pos')" class="cursor-grab bg-white border-[3px] border-slate-800 rounded-2xl p-4 flex flex-col items-center justify-between shadow-[4px_4px_0px_#1e293b] hover:-translate-y-1 transition-transform">
                        <div class="flex flex-col items-center w-full">
                            <span class="text-[11px] font-black text-emerald-600 mb-1">Positif 1</span>
                            <div class="flex items-center justify-center gap-1 mb-3 w-full">
                                <span class="font-black text-sm text-slate-800">+</span>
                                <input type="text" id="custom-source-c-pos" class="w-12 p-1 text-xs text-center brutal-input bg-slate-50" value="1" oninput="updateSourceVisuals()">
                            </div>
                        </div>
                        <div id="source-badge-c-pos" class="const-c bg-pos">1</div>
                        <div class="flex gap-2 mt-4 w-full">
                            <button onclick="sendFromSource('c', 'pos', 'left')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">👈 L</button>
                            <button onclick="sendFromSource('c', 'pos', 'right')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">R 👉</button>
                        </div>
                    </div>
                    
                    <!-- -1 -->
                    <div draggable="true" ondragstart="handleSourceDragStart(event, 'c', 'neg')" class="cursor-grab bg-white border-[3px] border-slate-800 rounded-2xl p-4 flex flex-col items-center justify-between shadow-[4px_4px_0px_#1e293b] hover:-translate-y-1 transition-transform">
                        <div class="flex flex-col items-center w-full">
                            <span class="text-[11px] font-black text-rose-500 mb-1">Negatif 1</span>
                            <div class="flex items-center justify-center gap-1 mb-3 w-full">
                                <span class="font-black text-sm text-slate-800">-</span>
                                <input type="text" id="custom-source-c-neg" class="w-12 p-1 text-xs text-center brutal-input bg-slate-50" value="1" oninput="updateSourceVisuals()">
                            </div>
                        </div>
                        <div id="source-badge-c-neg" class="const-c bg-neg">-1</div>
                        <div class="flex gap-2 mt-4 w-full">
                            <button onclick="sendFromSource('c', 'neg', 'left')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">👈 L</button>
                            <button onclick="sendFromSource('c', 'neg', 'right')" class="flex-1 text-[11px] brutal-btn bg-slate-200 text-slate-800 py-1.5 hover:bg-slate-300">R 👉</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- SECTION: ARENA PERMAINAN (RUAS KIRI & KANAN) -->
            <section id="game-board" class="scroll-mt-24 space-y-6">
                
                <!-- Status Bar -->
                <div class="text-center">
                    <span id="balance-status" class="bg-rose-100 text-rose-700 border-[3px] border-slate-800 px-6 py-2.5 rounded-2xl font-black text-sm md:text-base inline-block shadow-[4px_4px_0px_#1e293b] transition-all">
                        ⚖️ Ruas Kiri & Kanan belum seimbang
                    </span>
                </div>

                <div id="ruas-container" class="flex flex-col md:flex-row gap-6 items-stretch">
                    <!-- Ruas Kiri -->
                    <div class="flex-1 brutal-card bg-white p-6 relative transition-colors duration-200" 
                         ondragover="handleDragOver(event)" 
                         ondragleave="handleDragLeave(event)" 
                         ondrop="handleDrop(event, 'left')">
                        <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 bg-slate-100 text-slate-800 font-black px-6 py-1 rounded-full border-[3px] border-slate-800 text-xs md:text-sm whitespace-nowrap">Ruas Kiri 👈</div>
                        <div id="left-box" class="shape-container mt-4 min-h-[180px]"></div>
                    </div>

                    <!-- Equal Sign -->
                    <div class="hidden md:flex flex-col justify-center items-center px-2">
                        <div class="font-black text-6xl text-slate-300 select-none">=</div>
                    </div>

                    <!-- Ruas Kanan -->
                    <div class="flex-1 brutal-card bg-white p-6 relative transition-colors duration-200"
                         ondragover="handleDragOver(event)" 
                         ondragleave="handleDragLeave(event)" 
                         ondrop="handleDrop(event, 'right')">
                        <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 bg-slate-100 text-slate-800 font-black px-6 py-1 rounded-full border-[3px] border-slate-800 text-xs md:text-sm whitespace-nowrap">👉 Ruas Kanan</div>
                        <div id="right-box" class="shape-container mt-4 min-h-[180px]"></div>
                    </div>
                </div>

                <!-- Equation & Log Board -->
                <div class="flex flex-col md:flex-row gap-6 items-stretch">
                    <!-- Equation Formal -->
                    <div class="flex-1 brutal-card bg-slate-800 p-6 flex items-center justify-center relative">
                        <div class="absolute top-2 left-4 text-[10px] text-slate-400 font-bold tracking-widest uppercase">Representasi Abstrak</div>
                        <div class="text-center font-mono text-3xl md:text-4xl text-emerald-400 tracking-wider font-black" id="equation-display">
                            <!-- Persamaan -->
                        </div>
                    </div>

                    <!-- Operation Log -->
                    <div class="flex-1 brutal-card bg-emerald-50 p-5 flex flex-col h-48 md:h-auto">
                        <h3 class="font-black text-emerald-800 text-sm mb-3 flex items-center gap-2 border-b-2 border-emerald-200 pb-2">
                            📝 Log Riwayat Langkah
                        </h3>
                        <div id="operation-log" class="flex-grow overflow-y-auto log-scroll space-y-2 font-bold text-xs md:text-sm text-slate-700 pr-2">
                            <!-- Logs -->
                        </div>
                    </div>
                </div>
            </section>

            <!-- SECTION: CONTROLS (Divide & Undo) -->
            <section id="controls" class="flex flex-col md:flex-row gap-6 justify-center items-stretch">
                <!-- Mantra Pembagian -->
                <div class="flex-[2] brutal-card bg-blue-50 p-6 flex flex-col md:flex-row justify-center items-center gap-4 relative">
                    <span class="font-black text-blue-800 text-md md:text-lg whitespace-nowrap">🪄 Mantra Pembagian:</span>
                    <div class="flex items-center gap-3">
                        <span class="font-bold text-blue-600 text-sm">Bagi kedua ruas dengan</span>
                        <input type="text" id="divide-val" class="w-16 p-2 brutal-input bg-white text-center" value="2">
                        <button onclick="applyDivision()" class="brutal-btn bg-blue-500 text-white px-6 py-2 text-sm hover:bg-blue-400">
                            Bagi!
                        </button>
                    </div>
                </div>

                <!-- Undo -->
                <div class="flex-1 brutal-card bg-amber-50 p-6 flex flex-col justify-center items-center gap-2">
                    <button id="undo-btn" onclick="triggerUndo()" class="brutal-btn w-full bg-white text-rose-600 px-6 py-3 font-black text-sm hover:bg-slate-50 disabled:opacity-50 disabled:pointer-events-none" disabled>
                        ↩️ Batalkan Langkah
                    </button>
                </div>
            </section>

            <!-- SECTION: SUCCESS PANEL -->
            <div id="success-panel" class="hidden text-center brutal-card bg-emerald-100 p-8 md:p-12 relative mt-8 page-transition">
                <div class="text-6xl mb-4 bounce-hover">🎉</div>
                <div id="hearts-container" class="text-3xl md:text-4xl mb-4 tracking-widest text-rose-500 animate-bounce">
                    💖 💖 💖 💖 💖
                </div>
                <h2 class="text-3xl md:text-4xl font-black text-emerald-800 mb-4">Hebat! Kamu Berhasil!</h2>
                <p id="encouraging-words" class="text-emerald-700 font-bold text-lg mb-6"></p>
                <p class="text-slate-800 mb-8 text-base md:text-lg font-bold">
                    Nilai yang ditemukan: <span class="bg-white px-4 py-2 rounded-xl brutal-badge text-2xl ml-2 text-emerald-600" id="final-answer">x = ?</span>
                </p>
                
                <div class="flex flex-wrap gap-4 justify-center">
                    <button onclick="resetActiveEquation()" class="brutal-btn bg-amber-400 text-amber-950 px-8 py-3 text-sm md:text-base hover:bg-amber-300">
                        Ulangi Soal Ini 🔁
                    </button>
                    <button onclick="scrollToInput()" class="brutal-btn bg-slate-800 text-white px-8 py-3 text-sm md:text-base hover:bg-slate-700">
                        Buat Soal Baru ✨
                    </button>
                </div>
            </div>

        </main>
    </div>

    <!-- ========================================== -->
    <!-- MODALS                                     -->
    <!-- ========================================== -->
    
    <!-- Help Modal -->
    <div id="help-modal" class="fixed inset-0 modal-overlay z-50 flex items-center justify-center hidden page-transition">
        <div class="brutal-card bg-white p-8 max-w-lg w-full relative m-4 max-h-[90vh] overflow-y-auto log-scroll">
            <button onclick="hideHelpModal()" class="absolute top-4 right-4 text-slate-800 text-2xl font-black hover:text-rose-500 transition">✕</button>
            <div class="text-center space-y-2 mb-6">
                <div class="text-5xl">📖</div>
                <h3 class="text-3xl font-black text-slate-800">Panduan Bermain</h3>
                <p class="text-sm text-slate-500 font-bold">Prinsip kesetaraan Persamaan Linear Satu Variabel</p>
            </div>
            <div class="space-y-4 text-sm text-slate-700 font-bold leading-relaxed border-t-2 border-slate-100 pt-6">
                <p class="flex items-start gap-3">
                    <span class="bg-indigo-100 text-indigo-700 rounded-lg w-7 h-7 flex items-center justify-center shrink-0 border-2 border-slate-800">1</span> 
                    <span><strong>Aturan Keseimbangan:</strong> Tarik benda dari Kotak Ajaib atau gunakan tombol L/R untuk memindahkannya ke dalam ruas.</span>
                </p>
                <p class="flex items-start gap-3">
                    <span class="bg-indigo-100 text-indigo-700 rounded-lg w-7 h-7 flex items-center justify-center shrink-0 border-2 border-slate-800">2</span> 
                    <span><strong>Aturan Keadilan:</strong> Tambahkan benda yang sama persis di ruas lainnya agar kondisi tetap adil. Sistem akan menolak operasi yang tidak adil.</span>
                </p>
                <p class="flex items-start gap-3">
                    <span class="bg-indigo-100 text-indigo-700 rounded-lg w-7 h-7 flex items-center justify-center shrink-0 border-2 border-slate-800">3</span> 
                    <span><strong>Peleburan (Zero Pair):</strong> Jika benda positif (<span class="text-emerald-500">Hijau</span>) dan negatif (<span class="text-rose-500">Merah</span>) berada di ruas yang sama, mereka akan melebur menjadi nol.</span>
                </p>
                <p class="flex items-start gap-3">
                    <span class="bg-indigo-100 text-indigo-700 rounded-lg w-7 h-7 flex items-center justify-center shrink-0 border-2 border-slate-800">4</span> 
                    <span><strong>Target Akhir:</strong> Sederhanakan kedua piringan hingga menyisakan tepat <strong>SATU kotak hijau (+x)</strong> sendirian di salah satu ruas.</span>
                </p>
            </div>
            <button onclick="hideHelpModal()" class="brutal-btn w-full bg-slate-800 text-white font-black text-sm py-3 mt-8 hover:bg-slate-700">
                Saya Mengerti, Mulai! 🌟
            </button>
        </div>
    </div>

    <!-- Alert Modal -->
    <div id="cute-alert" class="fixed inset-0 modal-overlay z-50 flex items-center justify-center hidden p-4">
        <div class="brutal-card bg-white p-6 max-w-sm w-full text-center space-y-4 shape-enter relative">
            <div class="text-4xl mb-2">💡</div>
            <h3 id="cute-alert-title" class="text-xl font-black text-rose-600">Pemberitahuan</h3>
            <p id="cute-alert-message" class="text-sm text-slate-600 font-bold leading-relaxed"></p>
            <button onclick="hideCuteAlert()" class="brutal-btn w-full bg-rose-500 text-white font-black text-sm py-3 mt-2 hover:bg-rose-400">
                Oke, Mengerti! 🌸
            </button>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- JAVASCRIPT LOGIC                           -->
    <!-- ========================================== -->
    <script>
        const defaultEquation = { left: { x: 2, c: 3 }, right: { x: 1, c: 7 } }; 

        let currentState = { left: { x: 0, c: 0 }, right: { x: 0, c: 0 } };
        let activeEquation = { left: { x: 0, c: 0 }, right: { x: 0, c: 0 } };
        let studentName = "Sahabat";
        let levelIsWon = false;
        let pendingAction = null;
        let stateHistory = [];

        const leftBox = document.getElementById('left-box');
        const rightBox = document.getElementById('right-box');
        const eqDisplay = document.getElementById('equation-display');
        const controls = document.getElementById('controls');
        const successPanel = document.getElementById('success-panel');
        const finalAnswer = document.getElementById('final-answer');
        const divError = document.getElementById('div-error');
        const balanceStatus = document.getElementById('balance-status');
        const undoBtn = document.getElementById('undo-btn');
        const ruasContainer = document.getElementById('ruas-container');
        const logContainer = document.getElementById('operation-log');

        const encouragingPhrases = [
            "Luar biasa! Matematika ada di genggamanmu! ✨",
            "Logikamu sekuat pahlawan super! Keren! 🚀",
            "Langkah yang sangat rapi dan brilian! 👑",
            "Aljabar berhasil ditaklukkan dengan gaya! 🎓",
            "Pemahaman konsep kesetaraanmu sangat tajam! 💡"
        ];

        // CRA Logging
        function clearLog() {
            logContainer.innerHTML = '';
        }
        function addLog(msg, type = 'normal') {
            const entry = document.createElement('div');
            let styles = 'pl-2 py-1 border-l-[3px] ';
            
            if(type === 'success') styles += 'border-emerald-500 text-emerald-700 bg-emerald-50/50';
            else if(type === 'warning') styles += 'border-rose-500 text-rose-700 bg-rose-50/50';
            else if(type === 'info') styles += 'border-blue-500 text-blue-700 bg-blue-50/50';
            else styles += 'border-slate-400 text-slate-700';

            entry.className = styles + ' rounded-r-md page-transition';
            entry.innerHTML = `> ${msg}`;
            logContainer.appendChild(entry);
            logContainer.scrollTop = logContainer.scrollHeight;
        }

        function parseRational(str) {
            if (typeof str !== 'string') return parseFloat(str) || 0;
            str = str.trim();
            if (!str) return 0;
            if (str.includes('/')) {
                const parts = str.split('/');
                if (parts.length === 2) {
                    const num = parseFloat(parts[0]);
                    const den = parseFloat(parts[1]);
                    if (!isNaN(num) && !isNaN(den) && den !== 0) return num / den;
                }
            }
            return parseFloat(str) || 0;
        }

        function decimalToFraction(decimal) {
            if (Math.abs(Math.round(decimal) - decimal) < 0.001) return Math.round(decimal).toString();
            let tolerance = 1.0E-6;
            let h1 = 1, h2 = 0, k1 = 0, k2 = 1;
            let b = Math.abs(decimal);
            do {
                let a = Math.floor(b);
                let aux = h1; h1 = a * h1 + h2; h2 = aux;
                aux = k1; k1 = a * k1 + k2; k2 = aux;
                b = 1 / (b - a);
            } while (Math.abs(Math.abs(decimal) - h1 / k1) > Math.abs(decimal) * tolerance);
            let sign = decimal < 0 ? "-" : "";
            return `${sign}${h1}/${k1}`;
        }

        // Helper string formatter yang AKURAT berdasarkan input spesifik pengguna
        function getDisplayValueString(type, value, showPlusSign = false) {
            const isPos = value > 0;
            const signStr = isPos ? (showPlusSign ? '+' : '') : '-';
            const absValStr = decimalToFraction(Math.abs(value));
            
            if (type === 'x') {
                const coeff = Math.abs(value) === 1 ? '' : absValStr;
                return `${signStr}${coeff}x`;
            } else {
                return `${signStr}${absValStr}`;
            }
        }

        // Modals
        function showHelpModal() { document.getElementById('help-modal').classList.remove('hidden'); }
        function hideHelpModal() { document.getElementById('help-modal').classList.add('hidden'); }
        function showCuteAlert(title, message) {
            document.getElementById('cute-alert-title').innerHTML = title;
            document.getElementById('cute-alert-message').innerHTML = message;
            document.getElementById('cute-alert').classList.remove('hidden');
        }
        function hideCuteAlert() { document.getElementById('cute-alert').classList.add('hidden'); }

        // Source Badges
        function updateSourceVisuals() {
            renderCustomInsideBadge(parseRational(document.getElementById('custom-source-x-pos').value) || 1, 'x', true, document.getElementById('source-badge-x-pos'));
            renderCustomInsideBadge(parseRational(document.getElementById('custom-source-x-neg').value) || 1, 'x', false, document.getElementById('source-badge-x-neg'));
            renderCustomInsideBadge(parseRational(document.getElementById('custom-source-c-pos').value) || 1, 'c', true, document.getElementById('source-badge-c-pos'));
            renderCustomInsideBadge(parseRational(document.getElementById('custom-source-c-neg').value) || 1, 'c', false, document.getElementById('source-badge-c-neg'));
        }

        function renderCustomInsideBadge(value, type, isPos, container) {
            container.innerHTML = '';
            const absVal = Math.abs(value);
            const label = type === 'x' ? (isPos ? 'x' : '-x') : (isPos ? '1' : '-1');
            
            if (absVal === 1) {
                container.textContent = label;
                container.style.background = '';
                container.style.border = '';
            } else {
                const fillPercent = Math.min(100, (absVal % 1 || 1) * 100).toFixed(1);
                const fillColor = isPos ? '#10b981' : '#f43f5e';
                const borderColor = '#1e293b'; 
                
                container.style.border = `3px solid ${borderColor}`;
                if (type === 'c') {
                    container.style.background = `conic-gradient(${fillColor} ${fillPercent}%, transparent 0)`;
                } else {
                    container.style.background = `linear-gradient(to top, ${fillColor} ${fillPercent}%, transparent 0)`;
                }

                const span = document.createElement('span');
                span.className = 'frac-label';
                span.textContent = decimalToFraction(absVal * (isPos ? 1 : -1));
                container.appendChild(span);
            }
        }

        function startGame() {
            const nameInput = document.getElementById('username').value.trim();
            if (nameInput) studentName = nameInput;
            document.getElementById('player-greeting').textContent = studentName;
            
            document.getElementById('welcome-screen').classList.add('hidden');
            document.getElementById('main-app').classList.remove('hidden');
            
            loadEquation(defaultEquation);
            updateSourceVisuals();
            setTimeout(showHelpModal, 300);
        }

        // History / Undo
        function saveToHistory() {
            stateHistory.push({
                state: JSON.parse(JSON.stringify(currentState)),
                pending: pendingAction ? JSON.parse(JSON.stringify(pendingAction)) : null
            });
            updateUndoButtonState();
        }

        function triggerUndo() {
            if (stateHistory.length > 0) {
                const previous = stateHistory.pop();
                currentState = previous.state;
                pendingAction = previous.pending;
                addLog("Membatalkan langkah terakhir...", "warning");
                updateUI();
                updateUndoButtonState();
            }
        }

        function updateUndoButtonState() {
            undoBtn.disabled = stateHistory.length === 0;
        }

        // Equation formatting
        function formatSide(state, sideName) {
            let xVal = state.x; let cVal = state.c;
            if (pendingAction && pendingAction.source === sideName) {
                if (pendingAction.type === 'x') xVal += pendingAction.value;
                if (pendingAction.type === 'c') cVal += pendingAction.value;
            }

            if (Math.abs(xVal) < 0.001 && Math.abs(cVal) < 0.001) return '0';
            let parts = [];
            if (Math.abs(xVal) >= 0.001) {
                parts.push(getDisplayValueString('x', xVal, false));
            }
            if (Math.abs(cVal) >= 0.001) {
                if (parts.length > 0) parts.push(cVal > 0 ? `+ ${decimalToFraction(cVal)}` : `- ${decimalToFraction(Math.abs(cVal))}`);
                else parts.push(`${decimalToFraction(cVal)}`);
            }
            return parts.join(' ');
        }

        function updateEquationDisplay() {
            eqDisplay.innerHTML = `${formatSide(currentState.left, 'left')} <span class="text-slate-500 mx-2">=</span> ${formatSide(currentState.right, 'right')}`;
        }

        function renderItems(value, type, container) {
            if (Math.abs(value) < 0.001) return;
            const isPos = value > 0;
            const absVal = Math.abs(value);
            const intPart = Math.floor(absVal + 0.001); 
            const fracPart = absVal - intPart;

            const baseClass = type === 'x' ? 'var-x' : 'const-c';
            const fillColor = isPos ? '#10b981' : '#f43f5e';
            const labelFull = type === 'x' ? (isPos ? 'x' : '-x') : (isPos ? '1' : '-1');

            for (let i = 0; i < intPart; i++) {
                const el = document.createElement('div');
                el.className = `${baseClass} ${isPos ? 'bg-pos' : 'bg-neg'} shape-enter`;
                el.textContent = labelFull;
                container.appendChild(el);
            }

            if (fracPart > 0.001) {
                const el = document.createElement('div');
                const fillPercent = (fracPart * 100).toFixed(1);
                el.className = `${baseClass} shape-enter`;
                el.style.border = `3px solid #1e293b`;
                
                if (type === 'c') el.style.background = `conic-gradient(${fillColor} ${fillPercent}%, transparent 0)`;
                else el.style.background = `linear-gradient(to top, ${fillColor} ${fillPercent}%, transparent 0)`;
                
                const span = document.createElement('span');
                span.className = 'frac-label';
                span.textContent = decimalToFraction(fracPart * (isPos ? 1 : -1)); 
                el.appendChild(span);
                container.appendChild(el);
            }
        }

        function updateScaleVisualization() {
            if (levelIsWon) {
                balanceStatus.textContent = "⚖️ PERSAMAAN SETARA (NILAI X DITEMUKAN!)";
                balanceStatus.className = "bg-emerald-100 text-emerald-800 border-[3px] border-slate-800 shadow-[4px_4px_0px_#1e293b] px-6 py-2.5 rounded-2xl font-black text-sm md:text-base inline-block transition duration-300";
            } else {
                if (pendingAction) {
                    const otherSide = pendingAction.source === 'left' ? 'Kanan' : 'Kiri';
                    const displayVal = getDisplayValueString(pendingAction.type, pendingAction.value, true);
                    balanceStatus.textContent = `⚠️ TIDAK ADIL! Tambah [ ${displayVal} ] ke Ruas ${otherSide}!`;
                    balanceStatus.className = "bg-rose-100 text-rose-700 border-[3px] border-slate-800 shadow-[4px_4px_0px_#1e293b] px-6 py-2.5 rounded-2xl font-black text-sm md:text-base inline-block animate-pulse";
                } else {
                    balanceStatus.textContent = "⚖️ PERSAMAAN ADIL (TERUSKAN ISOLASI X)";
                    balanceStatus.className = "bg-slate-100 text-slate-800 border-[3px] border-slate-800 shadow-[4px_4px_0px_#1e293b] px-6 py-2.5 rounded-2xl font-black text-sm md:text-base inline-block";
                }
            }
        }

        function playZeroPairAnim() {
            const burstL = document.createElement('div');
            burstL.className = 'zero-pair-burst inset-0 flex items-center justify-center';
            burstL.innerHTML = '0️⃣ MELEBUR!';
            const burstR = burstL.cloneNode(true);
            leftBox.appendChild(burstL); rightBox.appendChild(burstR);
            setTimeout(() => {
                if(leftBox.contains(burstL)) leftBox.removeChild(burstL);
                if(rightBox.contains(burstR)) rightBox.removeChild(burstR);
            }, 1000);
        }

        function updateUI(didZeroPairOccur = false) {
            leftBox.innerHTML = ''; rightBox.innerHTML = '';
            
            renderItems(currentState.left.x, 'x', leftBox);
            renderItems(currentState.left.c, 'c', leftBox);
            renderItems(currentState.right.x, 'x', rightBox);
            renderItems(currentState.right.c, 'c', rightBox);
            
            if (pendingAction) {
                const targetContainer = pendingAction.source === 'left' ? leftBox : rightBox;
                const ghostEl = document.createElement('div');
                const isPos = pendingAction.value > 0;
                const baseClass = pendingAction.type === 'x' ? 'var-x' : 'const-c';
                
                // Set text bayangan sesuai nilai input rasional (jika bukan 1 bulat)
                const label = getDisplayValueString(pendingAction.type, pendingAction.value, false);
                
                ghostEl.className = `${baseClass} ${isPos ? 'bg-pos' : 'bg-neg'} pending-ghost`;
                ghostEl.textContent = label;
                targetContainer.appendChild(ghostEl);

                const receiverContainer = pendingAction.source === 'left' ? rightBox : leftBox;
                const placeholder = document.createElement('div');
                placeholder.className = `${baseClass} border-[3px] border-dashed border-slate-400 bg-slate-100 flex items-center justify-center text-xs text-slate-500 font-bold animate-pulse`;
                placeholder.textContent = "?";
                placeholder.style.width = "44px"; placeholder.style.height = "44px";
                placeholder.style.borderRadius = pendingAction.type === 'c' ? "50%" : "12px";
                receiverContainer.appendChild(placeholder);
            }

            if (didZeroPairOccur) playZeroPairAnim();
            
            checkWinCondition();
            updateScaleVisualization();
            updateEquationDisplay();
        }

        // Drag & Drop
        function getCustomSourceValue(type, signOption) {
            let elementId = type === 'x' ? `custom-source-x-${signOption}` : `custom-source-c-${signOption}`;
            const parsedVal = Math.abs(parseRational(document.getElementById(elementId).value)) || 1;
            return signOption === 'pos' ? parsedVal : -parsedVal;
        }

        function handleSourceDragStart(e, type, signOption) {
            e.dataTransfer.setData('type', type);
            e.dataTransfer.setData('val', getCustomSourceValue(type, signOption).toString());
            e.dataTransfer.setData('fromSource', 'true');
        }

        function handleDragOver(e) {
            e.preventDefault();
            e.currentTarget.classList.add('bg-slate-50', 'border-dashed');
        }

        function handleDragLeave(e) {
            e.currentTarget.classList.remove('bg-slate-50', 'border-dashed');
        }

        function handleDrop(e, destSide) {
            e.preventDefault();
            e.currentTarget.classList.remove('bg-slate-50', 'border-dashed');
            if (e.dataTransfer.getData('fromSource') === 'true') {
                processInput(e.dataTransfer.getData('type'), parseFloat(e.dataTransfer.getData('val')), destSide);
            }
        }

        function sendFromSource(type, signOption, destSide) {
            processInput(type, getCustomSourceValue(type, signOption), destSide);
        }

        function triggerErrorShake() {
            ruasContainer.classList.add('shake-effect');
            setTimeout(() => ruasContainer.classList.remove('shake-effect'), 400);
        }

        function processInput(type, value, destSide) {
            saveToHistory();

            if (pendingAction === null) {
                pendingAction = { type, value, source: destSide };
                updateUI();
            } else {
                if (pendingAction.type === type && Math.abs(pendingAction.value - value) < 0.001 && pendingAction.source !== destSide) {
                    
                    const isZeroPairL = (currentState.left[type] * value < 0);
                    const isZeroPairR = (currentState.right[type] * value < 0);
                    const zeroPairTriggered = isZeroPairL || isZeroPairR;

                    currentState.left[type] += value;
                    currentState.right[type] += value;

                    if (Math.abs(currentState.left[type]) < 0.001) currentState.left[type] = 0;
                    if (Math.abs(currentState.right[type]) < 0.001) currentState.right[type] = 0;

                    pendingAction = null;

                    const displayVal = getDisplayValueString(type, value, true);
                    if (zeroPairTriggered) addLog(`Menambahkan ${displayVal} ke kedua ruas. Peleburan 0 (Zero-Pair)!`, 'info');
                    else addLog(`Menambahkan ${displayVal} ke kedua ruas secara adil.`, 'normal');

                    updateUI(zeroPairTriggered);
                } else {
                    stateHistory.pop();
                    updateUndoButtonState();
                    triggerErrorShake();

                    const otherSide = pendingAction.source === 'left' ? 'Kanan' : 'Kiri';
                    const pendingDisplayVal = getDisplayValueString(pendingAction.type, pendingAction.value, true);
                    showCuteAlert(
                        "⚠️ Operasi Belum Adil!",
                        `Halo <b>${studentName}</b>, kedua ruas harus diperlakukan secara ADIL!<br><br>Tambahkan benda yang sama <b>[ ${pendingDisplayVal} ]</b> di Ruas <b>${otherSide}</b> juga ya!`
                    );
                }
            }
        }

        function applyDivision() {
            if (pendingAction !== null) {
                showCuteAlert("🪄 Mantra Pembagian", `Seimbangkan kedua ruas terlebih dahulu sebelum membagi!`);
                return;
            }
            const inputValStr = document.getElementById('divide-val').value.trim();
            const val = parseRational(inputValStr);
            if (isNaN(val) || Math.abs(val) < 0.001) return;
            
            saveToHistory();
            currentState.left.x /= val;  currentState.left.c /= val;
            currentState.right.x /= val; currentState.right.c /= val;
            
            addLog(`Membagi seluruh isi kedua ruas dengan ${inputValStr}.`, 'info');
            updateUI();
        }

        function checkWinCondition() {
            if (pendingAction !== null) return;
            const left = currentState.left; const right = currentState.right;

            let won = false; let answer = '';
            if (Math.abs(left.x - 1) < 0.001 && Math.abs(left.c) < 0.001 && Math.abs(right.x) < 0.001) {
                won = true; answer = `x = ${decimalToFraction(right.c)}`;
            } else if (Math.abs(right.x - 1) < 0.001 && Math.abs(right.c) < 0.001 && Math.abs(left.x) < 0.001) {
                won = true; answer = `${decimalToFraction(left.c)} = x`;
            }

            if (won && !levelIsWon) {
                levelIsWon = true;
                addLog(`🎉 BERHASIL! Ditemukan nilai ${answer}`, 'success');
                document.getElementById('encouraging-words').innerText = encouragingPhrases[Math.floor(Math.random() * encouragingPhrases.length)];
                controls.classList.add('hidden');
                successPanel.classList.remove('hidden');
                finalAnswer.textContent = answer;
                setTimeout(() => successPanel.scrollIntoView({ behavior: 'smooth', block: 'center' }), 150);
            }
        }

        function loadEquation(eq) {
            levelIsWon = false; pendingAction = null; stateHistory = []; updateUndoButtonState();
            activeEquation = JSON.parse(JSON.stringify(eq));
            currentState = JSON.parse(JSON.stringify(activeEquation));
            clearLog(); addLog("Persamaan disiapkan. Mari kita pecahkan!", "success");
            resetUIState();
        }

        function resetActiveEquation() {
            levelIsWon = false; pendingAction = null; stateHistory = []; updateUndoButtonState();
            currentState = JSON.parse(JSON.stringify(activeEquation));
            clearLog(); addLog("Panggung persamaan diulang kembali.", "info");
            resetUIState();
            document.getElementById('game-board').scrollIntoView({ behavior: 'smooth' });
        }

        function scrollToInput() {
            document.getElementById('custom-input-section').scrollIntoView({ behavior: 'smooth' });
        }

        function loadCustomLevel() {
            const lx = (document.getElementById('custom-l-xop').value === '-' ? -1 : 1) * Math.abs(parseRational(document.getElementById('custom-lx').value));
            const lc = (document.getElementById('custom-l-op').value === '-' ? -1 : 1) * Math.abs(parseRational(document.getElementById('custom-lc').value));
            const rx = (document.getElementById('custom-r-xop').value === '-' ? -1 : 1) * Math.abs(parseRational(document.getElementById('custom-rx').value));
            const rc = (document.getElementById('custom-r-op').value === '-' ? -1 : 1) * Math.abs(parseRational(document.getElementById('custom-rc').value));

            loadEquation({ left: { x: lx, c: lc }, right: { x: rx, c: rc } });
            document.getElementById('game-board').scrollIntoView({ behavior: 'smooth' });
        }

        function resetUIState() {
            controls.classList.remove('hidden');
            successPanel.classList.add('hidden');
            updateUI();
        }
    </script>
</body>
</html>
