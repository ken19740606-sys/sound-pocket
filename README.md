<!DOCTYPE html>
<html lang="ja" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" content="#0f172a">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="SoundPocket">
    <title>SoundPocket - オフライン音楽プレイヤー</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts (Noto Sans JP & Inter) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- jsmediatags (ID3 / M4A メタデータ・アートワーク解析用) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jsmediatags/3.9.5/jsmediatags.min.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Inter"', '"Noto Sans JP"', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                        },
                        surface: {
                            800: '#1e293b',
                            900: '#0f172a',
                            950: '#020617',
                        }
                    },
                    padding: {
                        'safe-top': 'env(safe-area-inset-top)',
                        'safe-bottom': 'env(safe-area-inset-bottom)',
                    }
                }
            }
        };
    </script>

    <style>
        /* カスタムスクロールバーとモバイル最適化 */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: none;
            user-select: none;
        }

        /* スライダー（シークバー・音量）のカスタマイズ */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: transparent;
            cursor: pointer;
        }
        input[type="range"]::-webkit-slider-runnable-track {
            height: 5px;
            border-radius: 999px;
            background: rgba(148, 163, 184, 0.3);
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background: #38bdf8;
            margin-top: -4.5px;
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.5);
            transition: transform 0.1s ease;
        }
        input[type="range"]:active::-webkit-slider-thumb {
            transform: scale(1.3);
        }

        /* フルスクリーンプレイヤーのスライドアニメーション */
        .player-sheet {
            transition: transform 0.35s cubic-bezier(0.32, 0.72, 0, 1);
        }
        .player-sheet.closed {
            transform: translateY(100%);
        }
        .player-sheet.open {
            transform: translateY(0);
        }

        /* 再生中イコライザーアニメーション */
        @keyframes eqBar {
            0%, 100% { height: 25%; }
            50% { height: 100%; }
        }
        .eq-bar-1 { animation: eqBar 0.8s ease-in-out infinite; }
        .eq-bar-2 { animation: eqBar 0.6s ease-in-out infinite 0.2s; }
        .eq-bar-3 { animation: eqBar 0.9s ease-in-out infinite 0.4s; }

        /* カスタムスクロールバー非表示（スッキリしたモバイルUI用） */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-surface-950 text-slate-100 h-[100dvh] antialiased overflow-hidden">

    <!-- アプリルートコンテナ（スマホ幅で厳密に中央配置） -->
    <div id="app-shell" class="w-full max-w-[430px] mx-auto h-full bg-surface-950 border-x border-slate-900 flex flex-col overflow-hidden relative shadow-2xl">

    <!-- ==========================================
         ヘッダー領域
         ========================================== -->
    <header class="pt-safe-top bg-surface-900/90 backdrop-blur-md border-b border-slate-800/80 px-3 py-2.5 flex items-center justify-between gap-2 z-20 shrink-0 w-full">
        <div class="flex items-center gap-2 min-w-0">
            <div class="w-8 h-8 rounded-xl bg-gradient-to-tr from-sky-500 to-indigo-500 flex items-center justify-center shadow-lg shadow-sky-500/20 shrink-0">
                <i data-lucide="headphones" class="w-4 h-4 text-white"></i>
            </div>
            <div class="min-w-0">
                <h1 class="font-bold text-sm tracking-tight leading-tight truncate">SoundPocket</h1>
                <div class="flex items-center gap-1 text-[10px] text-slate-400">
                    <span id="network-dot" class="w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
                    <span id="network-status" class="truncate">オフライン再生準備OK</span>
                </div>
            </div>
        </div>

        <div class="flex items-center gap-1.5 shrink-0">
            <!-- PWAインストールボタン（対応ブラウザで表示） -->
            <button id="btn-pwa-install" class="hidden px-2 py-1.5 rounded-xl bg-sky-500/15 text-sky-400 border border-sky-500/30 text-[11px] font-medium flex items-center gap-1 active:scale-95 transition">
                <i data-lucide="download" class="w-3.5 h-3.5"></i>
                <span>アプリ化</span>
            </button>
            <!-- PCからの転送ガイドボタン -->
            <button onclick="openModal('modal-guide')" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 active:scale-95 transition" title="PCからの転送ガイド">
                <i data-lucide="help-circle" class="w-4 h-4"></i>
            </button>
            <!-- 曲を取り込むボタン -->
            <button onclick="openModal('modal-import')" class="px-2.5 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-xs flex items-center gap-1 shadow-md shadow-sky-500/20 active:scale-95 transition">
                <i data-lucide="folder-plus" class="w-4 h-4"></i>
                <span>追加</span>
            </button>
        </div>
    </header>

    <!-- ==========================================
         メインコンテンツ領域（タブ切り替え）
         ========================================== -->
    <main class="flex-1 overflow-y-auto overflow-x-hidden no-scrollbar relative pb-36 w-full" id="main-scroll">
        
        <!-- 検索バー（全曲・プレイリスト詳細で活用） -->
        <div class="sticky top-0 z-10 bg-surface-950/90 backdrop-blur-md px-3 py-2 border-b border-slate-900 w-full">
            <div class="relative w-full">
                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
                <input type="text" id="search-input" placeholder="曲名・アーティストで検索..." 
                    class="w-full bg-slate-900 border border-slate-800 rounded-xl pl-9 pr-8 py-2 text-xs text-slate-100 placeholder-slate-500 focus:outline-none focus:border-sky-500 transition">
                <button id="btn-clear-search" onclick="clearSearch()" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white">
                    <i data-lucide="x-circle" class="w-4 h-4"></i>
                </button>
            </div>
        </div>

        <!-- ビュー1: ライブラリ（全曲一覧） -->
        <section id="view-library" class="px-3 pt-2.5 w-full">
            <div class="flex items-center justify-between gap-2 mb-2.5">
                <div class="flex items-center gap-1.5 min-w-0">
                    <h2 class="text-xs font-bold text-slate-300 truncate">保存済みの楽曲</h2>
                    <span id="song-count-badge" class="px-2 py-0.5 rounded-full bg-slate-800 text-[11px] text-slate-400 font-medium shrink-0">0曲</span>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                    <button id="btn-clear-library-header" onclick="openModal('modal-confirm-clear')" class="hidden px-2 py-1.5 rounded-lg bg-rose-500/10 hover:bg-rose-500/20 text-[11px] text-rose-400 font-medium flex items-center gap-1 active:scale-95 transition" title="ライブラリを空にする">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        <span>全削除</span>
                    </button>
                    <button onclick="playAllSongs(true)" class="px-2 py-1.5 rounded-lg bg-slate-800/80 hover:bg-slate-800 text-[11px] text-sky-400 font-medium flex items-center gap-1 active:scale-95 transition">
                        <i data-lucide="shuffle" class="w-3.5 h-3.5"></i>
                        <span>シャッフル</span>
                    </button>
                </div>
            </div>

            <!-- 空状態（曲がまだない時） -->
            <div id="empty-library" class="hidden flex-col items-center justify-center text-center py-10 px-3 bg-slate-900/50 border border-slate-800/80 rounded-2xl mt-2">
                <div class="w-14 h-14 rounded-2xl bg-slate-800 flex items-center justify-center mb-3 text-sky-400">
                    <i data-lucide="music" class="w-7 h-7"></i>
                </div>
                <h3 class="font-bold text-sm mb-1">まだ曲が取り込まれていません</h3>
                <p class="text-[11px] text-slate-400 leading-relaxed mb-4">
                    スマホ内の音楽ファイル（M4A / MP3 / WAV / FLAC）やiTunesのフォルダを読み込んで、オフラインで再生できます。
                </p>
                <div class="flex flex-col gap-2 w-full">
                    <button onclick="openModal('modal-import')" class="w-full py-2.5 px-3 rounded-xl bg-sky-500 text-slate-950 font-bold text-xs flex items-center justify-center gap-1.5 shadow-lg shadow-sky-500/20 active:scale-95 transition">
                        <i data-lucide="plus-circle" class="w-4 h-4"></i>
                        <span>音楽ファイルを取り込む</span>
                    </button>
                    <button onclick="openModal('modal-guide')" class="w-full py-2.5 px-3 rounded-xl bg-slate-800 text-slate-200 font-medium text-xs flex items-center justify-center gap-1.5 active:scale-95 transition">
                        <i data-lucide="smartphone" class="w-4 h-4 text-sky-400"></i>
                        <span>PCのiTunesから転送する方法</span>
                    </button>
                </div>
            </div>

            <!-- 曲リストコンテナ -->
            <div id="song-list" class="space-y-1.5 w-full"></div>
        </section>

        <!-- ビュー2: プレイリスト -->
        <section id="view-playlists" class="hidden px-3 pt-2.5 w-full">
            <!-- プレイリスト一覧モード -->
            <div id="playlist-overview" class="w-full">
                <div class="flex items-center justify-between mb-3">
                    <h2 class="text-xs font-bold text-slate-300">マイプレイリスト</h2>
                    <button onclick="openModal('modal-create-playlist')" class="px-2.5 py-1.5 rounded-xl bg-sky-500/15 text-sky-400 border border-sky-500/30 text-xs font-bold flex items-center gap-1 active:scale-95 transition">
                        <i data-lucide="plus" class="w-3.5 h-3.5"></i>
                        <span>新規作成</span>
                    </button>
                </div>
                <div id="playlist-grid" class="grid grid-cols-2 gap-2.5 w-full"></div>
            </div>

            <!-- プレイリスト詳細モード -->
            <div id="playlist-detail" class="hidden w-full">
                <button onclick="closePlaylistDetail()" class="mb-2.5 text-xs text-sky-400 flex items-center gap-1 font-medium py-1">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i>
                    <span>プレイリスト一覧に戻る</span>
                </button>
                <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-3 mb-3 flex items-center justify-between gap-2">
                    <div class="min-w-0 flex-1">
                        <h3 id="detail-playlist-name" class="font-bold text-base truncate">プレイリスト名</h3>
                        <p id="detail-playlist-count" class="text-xs text-slate-400 mt-0.5">0曲</p>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button onclick="deleteCurrentPlaylist()" class="p-2 rounded-xl bg-rose-500/10 text-rose-400 hover:bg-rose-500/20 active:scale-95 transition" title="プレイリスト削除">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                        <button onclick="playCurrentPlaylist()" class="px-3 py-2 rounded-xl bg-sky-500 text-slate-950 font-bold text-xs flex items-center gap-1 active:scale-95 transition">
                            <i data-lucide="play" class="w-3.5 h-3.5 fill-current"></i>
                            <span>再生</span>
                        </button>
                    </div>
                </div>
                <div id="playlist-song-list" class="space-y-1.5 w-full"></div>
            </div>
        </section>

        <!-- ビュー3: ストレージ管理・設定 -->
        <section id="view-settings" class="hidden px-3 pt-2.5 space-y-3 w-full">
            <h2 class="text-xs font-bold text-slate-300">データ管理・オフライン設定</h2>

            <!-- ローカル保存容量カード -->
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-3.5 space-y-3">
                <div class="flex items-center gap-2.5">
                    <div class="p-2 rounded-xl bg-sky-500/15 text-sky-400 shrink-0">
                        <i data-lucide="hard-drive" class="w-5 h-5"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="font-bold text-xs truncate">端末内ローカルデータベース</h3>
                        <p class="text-[11px] text-slate-400 truncate">IndexedDBに音声データを永続保存</p>
                    </div>
                </div>
                <div class="bg-slate-950 rounded-xl p-3 border border-slate-800/80 space-y-2">
                    <div class="flex justify-between text-xs">
                        <span class="text-slate-400">保存曲数</span>
                        <span id="stat-total-songs" class="font-bold text-slate-200">0 曲</span>
                    </div>
                    <div class="flex justify-between text-xs">
                        <span class="text-slate-400">アプリ使用容量（概算）</span>
                        <span id="stat-app-size" class="font-bold text-sky-400">0 MB</span>
                    </div>
                    <div class="flex justify-between text-xs">
                        <span class="text-slate-400">端末の空き容量目安</span>
                        <span id="stat-quota-free" class="font-medium text-slate-300">計算中...</span>
                    </div>
                </div>
                <button onclick="openModal('modal-confirm-clear')" class="w-full py-2.5 rounded-xl bg-rose-500/10 hover:bg-rose-500/20 border border-rose-500/30 text-rose-400 text-xs font-bold flex items-center justify-center gap-1.5 active:scale-95 transition">
                    <i data-lucide="trash" class="w-4 h-4"></i>
                    <span>すべての保存データを削除して初期化</span>
                </button>
            </div>

            <!-- iTunes転送＆PWAガイドカード -->
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-3.5 space-y-2.5">
                <h3 class="font-bold text-xs flex items-center gap-1.5">
                    <i data-lucide="smartphone" class="w-4 h-4 text-sky-400"></i>
                    <span>便利な使い方ガイド</span>
                </h3>
                <button onclick="openModal('modal-guide')" class="w-full p-2.5 rounded-xl bg-slate-800/80 hover:bg-slate-800 flex items-center justify-between gap-2 text-left transition">
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-slate-100 truncate">PCのiTunesからスマホへ曲を入れる方法</div>
                        <div class="text-[10px] text-slate-400 mt-0.5 truncate">USBケーブル / Googleドライブ / Wi-Fi共有の手順</div>
                    </div>
                    <i data-lucide="chevron-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
                </button>
                <div class="p-2.5 rounded-xl bg-slate-800/40 border border-slate-800 text-xs text-slate-300 space-y-1 leading-relaxed">
                    <div class="font-bold text-sky-400 flex items-center gap-1.5 text-[11px]">
                        <i data-lucide="plus-square" class="w-3.5 h-3.5 shrink-0"></i>
                        <span>ホーム画面に追加してアプリ化（PWA）</span>
                    </div>
                    <p class="text-[10px] text-slate-400">
                        ・<strong>Android (Chrome):</strong> メニュー「⋮」→「ホーム画面に追加」<br>
                        ・<strong>iPhone / iPad (Safari):</strong> 共有ボタン「□↑」→「ホーム画面に追加」
                    </p>
                </div>
            </div>
        </section>
    </main>

    <!-- ==========================================
         ミニプレイヤー（ボトムナビゲーション直上）
         ========================================== -->
    <div id="mini-player" class="hidden fixed left-0 right-0 mx-auto w-[calc(100%-16px)] max-w-[414px] bottom-[62px] mb-safe-bottom bg-slate-800/95 backdrop-blur-xl border border-slate-700/80 rounded-2xl p-2 shadow-2xl z-30 flex items-center justify-between gap-2 transition-all">
        <!-- プログレスバー（上部細いライン） -->
        <div class="absolute top-0 left-3 right-3 h-[2px] bg-slate-700 rounded-full overflow-hidden">
            <div id="mini-progress-bar" class="h-full bg-sky-400 w-0 transition-all duration-150"></div>
        </div>

        <!-- ジャケット＆曲情報（タップでフルスクリーン展開） -->
        <div onclick="openFullPlayer()" class="flex items-center gap-2 flex-1 min-w-0 cursor-pointer py-0.5 pl-0.5">
            <img id="mini-cover" src="https://placehold.co/100x100/1e293b/38bdf8?text=♪" alt="Cover" class="w-10 h-10 rounded-xl object-cover bg-slate-900 shrink-0 shadow">
            <div class="min-w-0 flex-1 overflow-hidden">
                <div id="mini-title" class="text-xs font-bold text-white whitespace-normal break-words line-clamp-2 leading-tight">曲を選択してください</div>
                <div id="mini-artist" class="text-[11px] text-slate-400 truncate mt-0.5">アーティスト不明</div>
            </div>
        </div>

        <!-- コントロールボタン -->
        <div class="flex items-center gap-1 shrink-0 pr-0.5">
            <button onclick="togglePlayPause()" class="w-9 h-9 rounded-xl bg-sky-500 text-slate-950 flex items-center justify-center shadow active:scale-90 transition" aria-label="再生/一時停止">
                <i id="mini-play-icon" data-lucide="play" class="w-4 h-4 fill-current"></i>
            </button>
            <button onclick="playNext()" class="w-8 h-8 rounded-xl text-slate-300 hover:bg-slate-700 flex items-center justify-center active:scale-90 transition" aria-label="次の曲">
                <i data-lucide="skip-forward" class="w-4 h-4"></i>
            </button>
        </div>
    </div>

    <!-- ==========================================
         ボトムナビゲーションバー
         ========================================== -->
    <nav class="fixed bottom-0 left-0 right-0 mx-auto w-full max-w-[430px] bg-surface-900/95 backdrop-blur-md border-t border-slate-800 pb-safe-bottom z-30">
        <div class="flex items-center justify-around h-14">
            <button onclick="switchTab('library')" id="nav-library" class="flex-1 h-full flex flex-col items-center justify-center gap-0.5 text-sky-400 transition">
                <i data-lucide="disc" class="w-5 h-5"></i>
                <span class="text-[10px] font-bold">ライブラリ</span>
            </button>
            <button onclick="switchTab('playlists')" id="nav-playlists" class="flex-1 h-full flex flex-col items-center justify-center gap-0.5 text-slate-400 hover:text-slate-200 transition">
                <i data-lucide="list-music" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">プレイリスト</span>
            </button>
            <button onclick="switchTab('settings')" id="nav-settings" class="flex-1 h-full flex flex-col items-center justify-center gap-0.5 text-slate-400 hover:text-slate-200 transition">
                <i data-lucide="settings" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">管理・設定</span>
            </button>
        </div>
    </nav>

    <!-- ==========================================
         フルスクリーン再生画面（スライドアップシート）
         ========================================== -->
    <div id="full-player" class="player-sheet closed fixed inset-y-0 left-0 right-0 mx-auto w-full max-w-[430px] bg-gradient-to-b from-slate-900 via-surface-950 to-black z-50 flex flex-col justify-between px-4 pt-safe-top pb-safe-bottom overflow-hidden">
        <!-- トップバー -->
        <div class="flex items-center justify-between py-3 gap-2">
            <button onclick="closeFullPlayer()" class="p-2 -ml-1 rounded-full text-slate-300 hover:bg-slate-800 active:scale-90 transition shrink-0">
                <i data-lucide="chevron-down" class="w-6 h-6"></i>
            </button>
            <div class="text-center min-w-0 flex-1">
                <span class="text-[10px] uppercase tracking-widest text-sky-400 font-bold block">NOW PLAYING</span>
                <p id="full-album-top" class="text-xs text-slate-400 truncate">オフラインライブラリ</p>
            </div>
            <button onclick="openAddToPlaylistForCurrent()" class="p-2 -mr-1 rounded-full text-slate-300 hover:bg-slate-800 active:scale-90 transition shrink-0" title="プレイリストに追加">
                <i data-lucide="list-plus" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- アートワーク表示 -->
        <div class="flex-1 flex items-center justify-center my-2 min-h-0 px-4">
            <div class="relative w-full max-w-[240px] aspect-square rounded-3xl overflow-hidden shadow-2xl shadow-sky-950/50 border border-slate-800/80 bg-slate-900">
                <img id="full-cover" src="https://placehold.co/400x400/1e293b/38bdf8?text=SoundPocket" alt="Album Art" class="w-full h-full object-cover">
            </div>
        </div>

        <!-- 曲タイトル・アーティスト・シークバー・操作パネル -->
        <div class="space-y-4 pb-5">
            <!-- タイトル & アーティスト -->
            <div class="flex flex-col items-center gap-1.5 text-center px-2">
                <div class="w-full min-w-0">
                    <h2 id="full-title" class="text-base sm:text-lg font-bold text-white whitespace-normal break-words leading-snug">曲名</h2>
                    <div class="flex items-center justify-center gap-1.5 mt-1">
                        <p id="full-artist" class="text-xs text-slate-400 truncate max-w-[260px]">アーティスト名</p>
                        <span id="full-format-badge" class="px-1.5 py-0.5 rounded-md bg-slate-800 text-[10px] font-bold text-slate-300 uppercase shrink-0">M4A</span>
                    </div>
                </div>
            </div>

            <!-- シークバー -->
            <div class="space-y-1">
                <input type="range" id="seek-bar" min="0" max="100" value="0" step="0.1" class="w-full">
                <div class="flex justify-between text-[11px] text-slate-400 font-medium tabular-nums">
                    <span id="current-time">0:00</span>
                    <span id="total-duration">0:00</span>
                </div>
            </div>

            <!-- メイン再生コントロール -->
            <div class="flex items-center justify-between px-1">
                <!-- シャッフル -->
                <button id="btn-shuffle" onclick="toggleShuffle()" class="p-2 rounded-full text-slate-400 hover:text-white transition relative">
                    <i data-lucide="shuffle" class="w-5 h-5"></i>
                    <span id="shuffle-dot" class="hidden absolute bottom-0.5 left-1/2 -translate-x-1/2 w-1 h-1 rounded-full bg-sky-400"></span>
                </button>

                <!-- 前の曲 -->
                <button onclick="playPrev()" class="p-2.5 rounded-full text-slate-100 hover:bg-slate-800 active:scale-90 transition">
                    <i data-lucide="skip-back" class="w-6 h-6 fill-current"></i>
                </button>

                <!-- 再生 / 一時停止 -->
                <button onclick="togglePlayPause()" class="w-14 h-14 rounded-full bg-sky-500 hover:bg-sky-400 text-slate-950 flex items-center justify-center shadow-xl shadow-sky-500/30 active:scale-95 transition">
                    <i id="full-play-icon" data-lucide="play" class="w-7 h-7 fill-current ml-0.5"></i>
                </button>

                <!-- 次の曲 -->
                <button onclick="playNext()" class="p-2.5 rounded-full text-slate-100 hover:bg-slate-800 active:scale-90 transition">
                    <i data-lucide="skip-forward" class="w-6 h-6 fill-current"></i>
                </button>

                <!-- リピート -->
                <button id="btn-repeat" onclick="toggleRepeat()" class="p-2 rounded-full text-slate-400 hover:text-white transition relative">
                    <i id="repeat-icon" data-lucide="repeat" class="w-5 h-5"></i>
                    <span id="repeat-dot" class="hidden absolute bottom-0.5 left-1/2 -translate-x-1/2 w-1 h-1 rounded-full bg-sky-400"></span>
                </button>
            </div>

            <!-- 音量調整スライダー -->
            <div class="flex items-center gap-2.5 px-1 pt-0.5">
                <i data-lucide="volume-1" class="w-4 h-4 text-slate-400 shrink-0"></i>
                <input type="range" id="volume-bar" min="0" max="1" step="0.02" value="1" class="w-full">
                <i data-lucide="volume-2" class="w-4 h-4 text-slate-400 shrink-0"></i>
            </div>
        </div>
    </div>

    </div><!-- /#app-shell -->

    <!-- ==========================================
         モーダル1: 音楽ファイルのインポート（ファイル / フォルダ選択）
         ========================================== -->
    <div id="modal-import" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-end sm:items-center justify-center p-3">
        <div class="bg-slate-900 border border-slate-800 w-full max-w-[400px] rounded-3xl p-4 space-y-3.5 animate-fade-in">
            <div class="flex items-center justify-between">
                <h3 class="font-bold text-sm flex items-center gap-2">
                    <i data-lucide="folder-plus" class="w-5 h-5 text-sky-400"></i>
                    <span>音楽ファイルの取り込み</span>
                </h3>
                <button onclick="closeModal('modal-import')" class="p-1.5 rounded-full bg-slate-800 text-slate-400 hover:text-white">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>

            <p class="text-[11px] text-slate-400 leading-relaxed">
                iTunesの音楽ファイル（<strong>M4A / AAC / MP3 / WAV / FLAC</strong>）を選択してください。端末に直接保存されるため、次回から通信なしで再生できます。
            </p>

            <!-- 隠しファイルインプット -->
            <input type="file" id="file-input-multi" multiple accept="audio/*,.m4a,.mp3,.wav,.flac,.aac,.ogg" class="hidden">
            <input type="file" id="file-input-folder" webkitdirectory directory multiple class="hidden">

            <div class="space-y-2">
                <button onclick="document.getElementById('file-input-multi').click()" class="w-full p-3.5 rounded-2xl bg-sky-500/15 hover:bg-sky-500/25 border border-sky-500/40 flex items-center gap-3 text-left active:scale-98 transition">
                    <div class="w-10 h-10 rounded-xl bg-sky-500 text-slate-950 flex items-center justify-center shrink-0">
                        <i data-lucide="file-audio" class="w-5 h-5"></i>
                    </div>
                    <div class="min-w-0">
                        <div class="font-bold text-xs text-white truncate">音楽ファイルを選択（複数可）</div>
                        <div class="text-[10px] text-slate-300 mt-0.5 truncate">「ダウンロード」や「Music」から選択</div>
                    </div>
                </button>

                <button onclick="document.getElementById('file-input-folder').click()" class="w-full p-3.5 rounded-2xl bg-slate-800/90 hover:bg-slate-800 border border-slate-700 flex items-center gap-3 text-left active:scale-98 transition">
                    <div class="w-10 h-10 rounded-xl bg-indigo-500/20 text-indigo-400 flex items-center justify-center shrink-0">
                        <i data-lucide="folder-open" class="w-5 h-5"></i>
                    </div>
                    <div class="min-w-0">
                        <div class="font-bold text-xs text-white truncate">フォルダごと一括読み込み</div>
                        <div class="text-[10px] text-slate-400 mt-0.5 truncate">iTunes Mediaフォルダ等を丸ごと追加</div>
                    </div>
                </button>
            </div>

            <!-- 読み込み進捗表示 -->
            <div id="import-progress-box" class="hidden bg-slate-950 border border-slate-800 rounded-2xl p-3 space-y-1.5">
                <div class="flex justify-between text-[11px] gap-2">
                    <span id="import-status-text" class="text-sky-400 font-medium truncate">メタデータを解析中...</span>
                    <span id="import-count-text" class="text-slate-400 tabular-nums shrink-0">0 / 0</span>
                </div>
                <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                    <div id="import-progress-bar" class="h-full bg-sky-500 w-0 transition-all duration-200"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==========================================
         モーダル2: PCのiTunesからスマホへ簡単転送ガイド
         ========================================== -->
    <div id="modal-guide" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-end sm:items-center justify-center p-3">
        <div class="bg-slate-900 border border-slate-800 w-full max-w-[400px] rounded-3xl p-4 max-h-[85dvh] flex flex-col">
            <div class="flex items-center justify-between pb-2.5 border-b border-slate-800 shrink-0 gap-2">
                <h3 class="font-bold text-sm flex items-center gap-1.5 min-w-0">
                    <i data-lucide="laptop" class="w-4 h-4 text-sky-400 shrink-0"></i>
                    <span class="truncate">PCのiTunesから転送する手順</span>
                </h3>
                <button onclick="closeModal('modal-guide')" class="p-1.5 rounded-full bg-slate-800 text-slate-400 hover:text-white shrink-0">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>

            <div class="overflow-y-auto py-3 space-y-3 text-[11px] text-slate-300 leading-relaxed pr-1">
                <!-- ステップ0: PC側のiTunesフォルダの場所 -->
                <div class="bg-slate-950 border border-slate-800 rounded-2xl p-3 space-y-1">
                    <div class="font-bold text-sky-400 flex items-center gap-1.5">
                        <i data-lucide="folder-search" class="w-3.5 h-3.5 shrink-0"></i>
                        <span>事前準備：PC内のiTunes音楽ファイルの場所</span>
                    </div>
                    <p class="text-slate-400">
                        iTunes（またはApple Musicアプリ）の曲を右クリック → <strong>「エクスプローラーで表示 / Finderで表示」</strong> を押すと、実際の音楽ファイル（<code class="text-sky-300">.m4a</code> や <code class="text-sky-300">.mp3</code>）があるフォルダが開きます。
                    </p>
                </div>

                <!-- 方法1: USBケーブル -->
                <div class="bg-slate-800/50 border border-slate-700/70 rounded-2xl p-3 space-y-1">
                    <div class="font-bold text-white text-xs flex items-center gap-1.5 flex-wrap">
                        <span class="px-1.5 py-0.5 rounded bg-sky-500 text-slate-950 text-[10px] font-extrabold">おすすめ</span>
                        <span>方法1：USBケーブルで直接コピー</span>
                    </div>
                    <ol class="list-decimal list-inside space-y-1 text-slate-300 pt-1">
                        <li>PCとスマホをUSBケーブルで接続します。</li>
                        <li>Androidの場合：通知からUSBの用途を<strong>「ファイル転送（MTP）」</strong>に変更します。</li>
                        <li>PCからスマホの <strong>「Music」または「Download」</strong> にiTunesの音楽フォルダをコピーします。</li>
                        <li>このアプリの<strong>「追加」→「フォルダごと一括読み込み」</strong>で取り込めば完了です！</li>
                    </ol>
                </div>

                <!-- 方法2: Googleドライブ / iCloud -->
                <div class="bg-slate-800/50 border border-slate-700/70 rounded-2xl p-3 space-y-1">
                    <div class="font-bold text-white text-xs flex items-center gap-1.5 flex-wrap">
                        <span class="px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-400 text-[10px] font-bold">ケーブル不要</span>
                        <span>方法2：Googleドライブ / iCloud経由</span>
                    </div>
                    <ol class="list-decimal list-inside space-y-1 text-slate-300 pt-1">
                        <li>PCからGoogleドライブ（またはiCloud Drive）に音楽フォルダをアップロードします。</li>
                        <li>スマホのドライブアプリ（またはiPhoneの「ファイル」アプリ）でスマホ内にダウンロードします。</li>
                        <li>このアプリの<strong>「追加」</strong>からファイルを選択すると、オフライン用に保存されます。</li>
                    </ol>
                </div>

                <!-- 方法3: Nearby Share / Quick Share / AirDrop -->
                <div class="bg-slate-800/50 border border-slate-700/70 rounded-2xl p-3 space-y-1">
                    <div class="font-bold text-white text-xs flex items-center gap-1.5 flex-wrap">
                        <span class="px-1.5 py-0.5 rounded bg-indigo-500/20 text-indigo-400 text-[10px] font-bold">Wi-Fi転送</span>
                        <span>方法3：Quick Share / AirDrop</span>
                    </div>
                    <p class="text-slate-300 pt-1">
                        Windows PCからは<strong>「Quick Share」</strong>、Macからは<strong>「AirDrop」</strong>を使うと、同じWi-Fi内のスマホへワイヤレスで一瞬で音楽ファイルを送信できます。
                    </p>
                </div>
            </div>

            <div class="pt-2.5 border-t border-slate-800 shrink-0">
                <button onclick="closeModal('modal-guide')" class="w-full py-2.5 rounded-xl bg-sky-500 text-slate-950 font-bold text-xs active:scale-95 transition">
                    理解しました
                </button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         モーダル3: 新規プレイリスト作成
         ========================================== -->
    <div id="modal-create-playlist" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-3">
        <div class="bg-slate-900 border border-slate-800 w-full max-w-[360px] rounded-3xl p-4 space-y-3.5">
            <h3 class="font-bold text-sm">新しいプレイリストを作成</h3>
            <input type="text" id="new-playlist-name" placeholder="例：通勤用、お気に入り、作業用BGM" 
                class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-xs text-white focus:outline-none focus:border-sky-500">
            <div class="flex gap-2">
                <button onclick="closeModal('modal-create-playlist')" class="flex-1 py-2.5 rounded-xl bg-slate-800 text-slate-300 text-xs font-bold">キャンセル</button>
                <button onclick="createNewPlaylist()" class="flex-1 py-2.5 rounded-xl bg-sky-500 text-slate-950 text-xs font-bold">作成する</button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         モーダル4: 曲をプレイリストに追加
         ========================================== -->
    <div id="modal-add-to-playlist" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-end sm:items-center justify-center p-3">
        <div class="bg-slate-900 border border-slate-800 w-full max-w-[360px] rounded-3xl p-4 space-y-3">
            <div class="flex items-center justify-between">
                <h3 class="font-bold text-sm">プレイリストに追加</h3>
                <button onclick="closeModal('modal-add-to-playlist')" class="p-1.5 rounded-full bg-slate-800 text-slate-400 shrink-0">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>
            <p id="target-song-label" class="text-xs text-sky-400 whitespace-normal break-words leading-snug"></p>
            <div id="select-playlist-list" class="max-h-56 overflow-y-auto space-y-1.5 py-1"></div>
            <button onclick="closeModal('modal-add-to-playlist'); openModal('modal-create-playlist');" class="w-full py-2.5 rounded-xl bg-slate-800 text-sky-400 text-xs font-bold flex items-center justify-center gap-1.5">
                <i data-lucide="plus" class="w-4 h-4"></i>
                <span>新しいプレイリストを作成</span>
            </button>
        </div>
    </div>

    <!-- ==========================================
         モーダル5: 1曲削除確認ダイアログ
         ========================================== -->
    <div id="modal-confirm-delete-song" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-3">
        <div class="bg-slate-900 border border-slate-800 w-full max-w-[360px] rounded-3xl p-4 space-y-3.5">
            <div class="flex items-center gap-2 text-rose-400">
                <i data-lucide="trash-2" class="w-5 h-5 shrink-0"></i>
                <h3 class="font-bold text-sm">この曲をライブラリから削除しますか？</h3>
            </div>
            <div class="bg-slate-950 border border-slate-800 rounded-xl p-2.5 min-w-0">
                <p id="delete-song-title-preview" class="text-xs font-bold text-slate-100 whitespace-normal break-words leading-snug">曲名</p>
                <p id="delete-song-artist-preview" class="text-[11px] text-slate-400 truncate mt-1">アーティスト</p>
            </div>
            <p class="text-[11px] text-slate-400 leading-relaxed">
                アプリ内の保存データとプレイリストから削除されます。（※スマホ本体の元ファイルは消えません）
            </p>
            <div class="flex gap-2">
                <button onclick="closeModal('modal-confirm-delete-song')" class="flex-1 py-2.5 rounded-xl bg-slate-800 text-slate-300 text-xs font-bold">キャンセル</button>
                <button onclick="confirmDeleteSong()" class="flex-1 py-2.5 rounded-xl bg-rose-500 text-white text-xs font-bold">削除する</button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         モーダル6: データ全削除確認
         ========================================== -->
    <div id="modal-confirm-clear" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-3">
        <div class="bg-slate-900 border border-slate-800 w-full max-w-[360px] rounded-3xl p-4 space-y-3.5">
            <div class="flex items-center gap-2 text-rose-400">
                <i data-lucide="alert-triangle" class="w-5 h-5 shrink-0"></i>
                <h3 class="font-bold text-sm">全データを削除しますか？</h3>
            </div>
            <p class="text-xs text-slate-300 leading-relaxed">
                アプリ内に保存されたすべての音楽ファイルとプレイリストが削除されます。（※スマホ本体フォルダの元ファイルは消えません）
            </p>
            <div class="flex gap-2">
                <button onclick="closeModal('modal-confirm-clear')" class="flex-1 py-2.5 rounded-xl bg-slate-800 text-slate-300 text-xs font-bold">キャンセル</button>
                <button onclick="clearAllDatabase()" class="flex-1 py-2.5 rounded-xl bg-rose-500 text-white text-xs font-bold">削除する</button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         トースト通知（alert()の代替）
         ========================================== -->
    <div id="toast" class="fixed top-16 left-0 right-0 mx-auto w-fit max-w-[calc(100%-24px)] bg-slate-800/95 border border-slate-700 text-white px-3.5 py-2 rounded-2xl shadow-2xl text-xs font-medium flex items-center gap-2 z-[60] opacity-0 pointer-events-none transition-opacity duration-300">
        <i id="toast-icon" data-lucide="check-circle" class="w-4 h-4 text-sky-400 shrink-0"></i>
        <span id="toast-message" class="truncate">メッセージ</span>
    </div>

    <!-- オーディオ要素（バックグラウンド再生用） -->
    <audio id="audio-player" preload="metadata"></audio>

    <!-- ==========================================
         JavaScript ロジック（IndexedDB / PWA / Audio / MediaSession）
         ========================================== -->
    <script>
        /**
         * 1. PWA Manifest & Service Worker 動的セットアップ
         * 単一HTMLファイルでもブラウザのPWAインストール・オフラインキャッシュを機能させる
         */
        function initPWA() {
            // SVGアイコンのデータURI生成
            const svgIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="112" fill="#0ea5e9"/><path d="M128 288v-32c0-70.7 57.3-128 128-128s128 57.3 128 128v32" fill="none" stroke="#ffffff" stroke-width="36" stroke-linecap="round"/><rect x="112" y="256" width="56" height="112" rx="28" fill="#ffffff"/><rect x="344" y="256" width="56" height="112" rx="28" fill="#ffffff"/></svg>`;
            const iconUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgIcon);

            // Web App Manifestの動的生成
            const manifest = {
                name: "SoundPocket - オフライン音楽プレイヤー",
                short_name: "SoundPocket",
                description: "iTunesの音楽ファイルをスマホに保存して完全オフラインで再生できるプレイヤー",
                start_url: location.href,
                display: "standalone",
                background_color: "#020617",
                theme_color: "#0f172a",
                orientation: "portrait",
                icons: [
                    { src: iconUrl, sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" },
                    { src: iconUrl, sizes: "512x512", type: "image/svg+xml", purpose: "any maskable" }
                ]
            };
            const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
            const manifestLink = document.createElement('link');
            manifestLink.rel = 'manifest';
            manifestLink.href = URL.createObjectURL(manifestBlob);
            document.head.appendChild(manifestLink);

            // Apple Touch Icon 設定
            const appleIcon = document.createElement('link');
            appleIcon.rel = 'apple-touch-icon';
            appleIcon.href = iconUrl;
            document.head.appendChild(appleIcon);

            // Service Workerの登録（http/https環境で有効）
            if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.protocol === 'http:')) {
                const swCode = `
                    const CACHE_NAME = 'soundpocket-v1';
                    self.addEventListener('install', (e) => {
                        self.skipWaiting();
                    });
                    self.addEventListener('activate', (e) => {
                        e.waitUntil(clients.claim());
                    });
                    self.addEventListener('fetch', (e) => {
                        if (e.request.method !== 'GET') return;
                        e.respondWith(
                            caches.match(e.request).then((cached) => {
                                return cached || fetch(e.request).then((response) => {
                                    if (response && response.status === 200) {
                                        const clone = response.clone();
                                        caches.open(CACHE_NAME).then((cache) => cache.put(e.request, clone));
                                    }
                                    return response;
                                }).catch(() => cached);
                            })
                        );
                    });
                `;
                try {
                    const swBlob = new Blob([swCode], { type: 'application/javascript' });
                    const swUrl = URL.createObjectURL(swBlob);
                    navigator.serviceWorker.register(swUrl).catch(() => {
                        // サンドボックス環境等でBlob SWが制限される場合は無視
                    });
                } catch (err) {
                    console.warn('SW setup skipped:', err);
                }
            }

            // インストールプロンプト捕捉（Android Chrome等）
            let deferredPrompt = null;
            const installBtn = document.getElementById('btn-pwa-install');
            window.addEventListener('beforeinstallprompt', (e) => {
                e.preventDefault();
                deferredPrompt = e;
                installBtn.classList.remove('hidden');
            });

            installBtn.addEventListener('click', async () => {
                if (!deferredPrompt) return;
                deferredPrompt.prompt();
                const { outcome } = await deferredPrompt.userChoice;
                if (outcome === 'accepted') {
                    installBtn.classList.add('hidden');
                }
                deferredPrompt = null;
            });
        }

        /**
         * 2. IndexedDB データベース管理（音声Blob + メタデータ + プレイリスト永続化）
         */
        const DB_NAME = 'SoundPocketDB';
        const DB_VERSION = 1;
        let db = null;

        function initDB() {
            return new Promise((resolve, reject) => {
                const request = indexedDB.open(DB_NAME, DB_VERSION);

                request.onupgradeneeded = (event) => {
                    const database = event.target.result;
                    // 楽曲ストア（Blob本体とメタデータを保存）
                    if (!database.objectStoreNames.contains('songs')) {
                        const songStore = database.createObjectStore('songs', { keyPath: 'id' });
                        songStore.createIndex('title', 'title', { unique: false });
                        songStore.createIndex('artist', 'artist', { unique: false });
                        songStore.createIndex('addedAt', 'addedAt', { unique: false });
                    }
                    // プレイリストストア
                    if (!database.objectStoreNames.contains('playlists')) {
                        database.createObjectStore('playlists', { keyPath: 'id' });
                    }
                };

                request.onsuccess = (event) => {
                    db = event.target.result;
                    resolve(db);
                };

                request.onerror = (event) => {
                    reject(event.target.error);
                };
            });
        }

        function dbPut(storeName, item) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readwrite');
                const store = tx.objectStore(storeName);
                const req = store.put(item);
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        function dbGetAll(storeName) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readonly');
                const store = tx.objectStore(storeName);
                const req = store.getAll();
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        function dbDelete(storeName, id) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readwrite');
                const store = tx.objectStore(storeName);
                const req = store.delete(id);
                req.onsuccess = () => resolve();
                req.onerror = () => reject(req.error);
            });
        }

        function dbClearAll() {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(['songs', 'playlists'], 'readwrite');
                tx.objectStore('songs').clear();
                tx.objectStore('playlists').clear();
                tx.oncomplete = () => resolve();
                tx.onerror = () => reject(tx.error);
            });
        }

        /**
         * 3. アプリ状態管理
         */
        const state = {
            songs: [],              // DBから読み込んだ全曲リスト
            playlists: [],          // プレイリスト一覧
            queue: [],              // 現在の再生キュー（曲IDの配列）
            currentIndex: -1,       // キュー内の現在インデックス
            currentSongId: null,    // 再生中の曲ID
            isPlaying: false,
            isShuffle: false,
            repeatMode: 'none',     // 'none' | 'all' | 'one'
            activeTab: 'library',
            activePlaylistId: null,
            searchQuery: '',
            currentObjectUrl: null, // メモリリーク防止用のBlob URL管理
            songIdForPlaylistModal: null,
            songIdToDelete: null
        };

        const DEFAULT_COVER = 'https://placehold.co/300x300/1e293b/38bdf8?text=♪';
        const audio = document.getElementById('audio-player');

        /**
         * 4. メタデータ抽出＆ファイルインポート処理（iTunes M4A / MP3 / WAV / FLAC対応）
         */
        const SUPPORTED_EXTENSIONS = ['m4a', 'mp3', 'wav', 'flac', 'aac', 'ogg', 'opus', 'mp4', 'webm'];

        function isSupportedAudioFile(file) {
            if (file.type && file.type.startsWith('audio/')) return true;
            const ext = file.name.split('.').pop().toLowerCase();
            return SUPPORTED_EXTENSIONS.includes(ext);
        }

        // jsmediatags でタグ（タイトル・アーティスト・アルバム・ジャケット）を解析
        function extractTags(file) {
            return new Promise((resolve) => {
                if (!window.jsmediatags) {
                    resolve({});
                    return;
                }
                window.jsmediatags.read(file, {
                    onSuccess: (tag) => {
                        const tags = tag.tags || {};
                        let coverDataUrl = null;
                        if (tags.picture) {
                            try {
                                const { data, format } = tags.picture;
                                let binary = '';
                                const bytes = new Uint8Array(data);
                                const len = bytes.byteLength;
                                for (let i = 0; i < len; i++) {
                                    binary += String.fromCharCode(bytes[i]);
                                }
                                coverDataUrl = `data:${format};base64,${window.btoa(binary)}`;
                            } catch (e) {
                                coverDataUrl = null;
                            }
                        }
                        resolve({
                            title: tags.title || '',
                            artist: tags.artist || '',
                            album: tags.album || '',
                            cover: coverDataUrl
                        });
                    },
                    onError: () => {
                        resolve({});
                    }
                });
            });
        }

        // Audio要素を使って正確な再生時間（秒）を取得
        function getAudioDuration(file) {
            return new Promise((resolve) => {
                const tempAudio = document.createElement('audio');
                const url = URL.createObjectURL(file);
                tempAudio.preload = 'metadata';
                tempAudio.src = url;
                tempAudio.onloadedmetadata = () => {
                    const dur = isFinite(tempAudio.duration) ? tempAudio.duration : 0;
                    URL.revokeObjectURL(url);
                    resolve(dur);
                };
                tempAudio.onerror = () => {
                    URL.revokeObjectURL(url);
                    resolve(0);
                };
            });
        }

        // ファイル選択・フォルダ選択のハンドラ
        async function handleFilesSelected(fileList) {
            const files = Array.from(fileList).filter(isSupportedAudioFile);
            if (files.length === 0) {
                showToast('対応する音楽ファイル（M4A, MP3等）が見つかりませんでした', 'alert-circle');
                return;
            }

            const progressBox = document.getElementById('import-progress-box');
            const progressBar = document.getElementById('import-progress-bar');
            const statusText = document.getElementById('import-status-text');
            const countText = document.getElementById('import-count-text');

            progressBox.classList.remove('hidden');
            let addedCount = 0;

            for (let i = 0; i < files.length; i++) {
                const file = files[i];
                countText.textContent = `${i + 1} / ${files.length}`;
                progressBar.style.width = `${Math.round(((i + 1) / files.length) * 100)}%`;
                statusText.textContent = `取り込み中: ${file.name}`;

                try {
                    const [tags, duration] = await Promise.all([
                        extractTags(file),
                        getAudioDuration(file)
                    ]);

                    // ファイル名から拡張子を除いたものをフォールバックタイトルに
                    const fallbackTitle = file.name.replace(/\.[^/.]+$/, '');
                    const ext = file.name.split('.').pop().toUpperCase();

                    const songRecord = {
                        id: 'song_' + Date.now() + '_' + Math.random().toString(36).substring(2, 8),
                        title: (tags.title && tags.title.trim()) ? tags.title.trim() : fallbackTitle,
                        artist: (tags.artist && tags.artist.trim()) ? tags.artist.trim() : '不明なアーティスト',
                        album: (tags.album && tags.album.trim()) ? tags.album.trim() : 'iTunes ライブラリ',
                        cover: tags.cover || null,
                        duration: duration,
                        format: ext,
                        size: file.size,
                        blob: file, // File(Blob)そのものをIndexedDBに永続保存
                        addedAt: Date.now()
                    };

                    await dbPut('songs', songRecord);
                    addedCount++;
                } catch (err) {
                    console.error('File import error:', file.name, err);
                }
            }

            await reloadData();
            progressBox.classList.add('hidden');
            progressBar.style.width = '0%';
            closeModal('modal-import');
            showToast(`${addedCount}曲をオフラインライブラリに保存しました！`);
        }

        document.getElementById('file-input-multi').addEventListener('change', (e) => {
            handleFilesSelected(e.target.files);
            e.target.value = '';
        });

        document.getElementById('file-input-folder').addEventListener('change', (e) => {
            handleFilesSelected(e.target.files);
            e.target.value = '';
        });

        /**
         * 5. 再生エンジン & Media Session API（ロック画面・イヤホン操作）
         */
        function playSongById(songId, customQueue = null) {
            const song = state.songs.find(s => s.id === songId);
            if (!song) return;

            if (customQueue) {
                state.queue = [...customQueue];
            } else if (state.queue.length === 0 || !state.queue.includes(songId)) {
                state.queue = state.songs.map(s => s.id);
            }

            state.currentIndex = state.queue.indexOf(songId);
            state.currentSongId = songId;

            // 前のBlob URLを解放
            if (state.currentObjectUrl) {
                URL.revokeObjectURL(state.currentObjectUrl);
            }

            // IndexedDB内のBlobからローカルURLを生成して再生
            state.currentObjectUrl = URL.createObjectURL(song.blob);
            audio.src = state.currentObjectUrl;
            audio.play().then(() => {
                state.isPlaying = true;
                updatePlayerUI();
                updateMediaSession(song);
            }).catch((err) => {
                console.error('Playback error:', err);
                showToast('再生を開始できませんでした', 'alert-circle');
            });

            // ミニプレイヤーを表示
            document.getElementById('mini-player').classList.remove('hidden');
            renderSongList();
            if (state.activePlaylistId) renderPlaylistDetail();
        }

        function togglePlayPause() {
            if (!state.currentSongId) {
                if (state.songs.length > 0) {
                    playSongById(state.songs[0].id);
                }
                return;
            }
            if (audio.paused) {
                audio.play();
                state.isPlaying = true;
            } else {
                audio.pause();
                state.isPlaying = false;
            }
            updatePlayerUI();
        }

        function playNext(autoAdvance = false) {
            if (state.queue.length === 0) return;

            // 1曲リピート時（曲終了の自動遷移のみ）
            if (autoAdvance && state.repeatMode === 'one') {
                audio.currentTime = 0;
                audio.play();
                return;
            }

            let nextIndex;
            if (state.isShuffle && state.queue.length > 1) {
                do {
                    nextIndex = Math.floor(Math.random() * state.queue.length);
                } while (nextIndex === state.currentIndex);
            } else {
                nextIndex = state.currentIndex + 1;
                if (nextIndex >= state.queue.length) {
                    if (state.repeatMode === 'all' || !autoAdvance) {
                        nextIndex = 0;
                    } else {
                        state.isPlaying = false;
                        updatePlayerUI();
                        return;
                    }
                }
            }
            playSongById(state.queue[nextIndex]);
        }

        function playPrev() {
            if (state.queue.length === 0) return;
            // 3秒以上再生していたら曲頭に戻る
            if (audio.currentTime > 3) {
                audio.currentTime = 0;
                return;
            }
            let prevIndex = state.currentIndex - 1;
            if (prevIndex < 0) {
                prevIndex = state.queue.length - 1;
            }
            playSongById(state.queue[prevIndex]);
        }

        function playAllSongs(shuffle = false) {
            if (state.songs.length === 0) return;
            state.isShuffle = shuffle;
            updateShuffleRepeatUI();
            const ids = state.songs.map(s => s.id);
            const startId = shuffle ? ids[Math.floor(Math.random() * ids.length)] : ids[0];
            playSongById(startId, ids);
        }

        function toggleShuffle() {
            state.isShuffle = !state.isShuffle;
            updateShuffleRepeatUI();
            showToast(state.isShuffle ? 'シャッフル再生：オン' : 'シャッフル再生：オフ');
        }

        function toggleRepeat() {
            const modes = ['none', 'all', 'one'];
            const next = modes[(modes.indexOf(state.repeatMode) + 1) % modes.length];
            state.repeatMode = next;
            updateShuffleRepeatUI();
            const labels = { none: 'リピート：オフ', all: '全曲リピート', one: '1曲リピート' };
            showToast(labels[next]);
        }

        // ロック画面・通知センターメディアコントロール（Media Session API）
        function updateMediaSession(song) {
            if (!('mediaSession' in navigator)) return;

            navigator.mediaSession.metadata = new MediaMetadata({
                title: song.title,
                artist: song.artist,
                album: song.album,
                artwork: [
                    { src: song.cover || DEFAULT_COVER, sizes: '512x512', type: 'image/png' }
                ]
            });

            navigator.mediaSession.setActionHandler('play', () => { audio.play(); state.isPlaying = true; updatePlayerUI(); });
            navigator.mediaSession.setActionHandler('pause', () => { audio.pause(); state.isPlaying = false; updatePlayerUI(); });
            navigator.mediaSession.setActionHandler('previoustrack', () => playPrev());
            navigator.mediaSession.setActionHandler('nexttrack', () => playNext(false));
            navigator.mediaSession.setActionHandler('seekto', (details) => {
                if (details.seekTime !== undefined) audio.currentTime = details.seekTime;
            });
        }

        // オーディオイベントリスナー
        audio.addEventListener('timeupdate', () => {
            if (!isFinite(audio.duration)) return;
            const pct = (audio.currentTime / audio.duration) * 100;
            document.getElementById('mini-progress-bar').style.width = `${pct}%`;
            document.getElementById('seek-bar').value = pct;
            document.getElementById('current-time').textContent = formatTime(audio.currentTime);
        });

        audio.addEventListener('loadedmetadata', () => {
            document.getElementById('total-duration').textContent = formatTime(audio.duration);
        });

        audio.addEventListener('ended', () => {
            playNext(true);
        });

        audio.addEventListener('play', () => { state.isPlaying = true; updatePlayerUI(); });
        audio.addEventListener('pause', () => { state.isPlaying = false; updatePlayerUI(); });

        // シークバー・音量スライダー操作
        document.getElementById('seek-bar').addEventListener('input', (e) => {
            if (!isFinite(audio.duration)) return;
            const seekTime = (e.target.value / 100) * audio.duration;
            audio.currentTime = seekTime;
        });

        document.getElementById('volume-bar').addEventListener('input', (e) => {
            audio.volume = parseFloat(e.target.value);
        });

        /**
         * 6. UIレンダリング＆プレイヤー表示更新
         */
        function updatePlayerUI() {
            const song = state.songs.find(s => s.id === state.currentSongId);
            if (!song) return;

            const coverUrl = song.cover || DEFAULT_COVER;
            document.getElementById('mini-cover').src = coverUrl;
            document.getElementById('mini-title').textContent = song.title;
            document.getElementById('mini-artist').textContent = song.artist;

            document.getElementById('full-cover').src = coverUrl;
            document.getElementById('full-title').textContent = song.title;
            document.getElementById('full-artist').textContent = song.artist;
            document.getElementById('full-album-top').textContent = song.album || 'オフラインライブラリ';
            document.getElementById('full-format-badge').textContent = song.format || 'AUDIO';

            // 再生/一時停止アイコン切り替え
            const iconName = state.isPlaying ? 'pause' : 'play';
            document.getElementById('mini-play-icon').setAttribute('data-lucide', iconName);
            document.getElementById('full-play-icon').setAttribute('data-lucide', iconName);
            lucide.createIcons();
            renderSongList();
        }

        function updateShuffleRepeatUI() {
            const btnShuffle = document.getElementById('btn-shuffle');
            const dotShuffle = document.getElementById('shuffle-dot');
            if (state.isShuffle) {
                btnShuffle.classList.replace('text-slate-400', 'text-sky-400');
                dotShuffle.classList.remove('hidden');
            } else {
                btnShuffle.classList.replace('text-sky-400', 'text-slate-400');
                dotShuffle.classList.add('hidden');
            }

            const btnRepeat = document.getElementById('btn-repeat');
            const iconRepeat = document.getElementById('repeat-icon');
            const dotRepeat = document.getElementById('repeat-dot');
            if (state.repeatMode === 'none') {
                btnRepeat.classList.replace('text-sky-400', 'text-slate-400');
                iconRepeat.setAttribute('data-lucide', 'repeat');
                dotRepeat.classList.add('hidden');
            } else if (state.repeatMode === 'all') {
                btnRepeat.classList.replace('text-slate-400', 'text-sky-400');
                iconRepeat.setAttribute('data-lucide', 'repeat');
                dotRepeat.classList.remove('hidden');
            } else {
                btnRepeat.classList.replace('text-slate-400', 'text-sky-400');
                iconRepeat.setAttribute('data-lucide', 'repeat-1');
                dotRepeat.classList.remove('hidden');
            }
            lucide.createIcons();
        }

        function renderSongList() {
            const container = document.getElementById('song-list');
            const emptyState = document.getElementById('empty-library');
            const countBadge = document.getElementById('song-count-badge');
            const clearHeaderBtn = document.getElementById('btn-clear-library-header');

            const query = state.searchQuery.toLowerCase();
            const filtered = state.songs.filter(s =>
                s.title.toLowerCase().includes(query) ||
                s.artist.toLowerCase().includes(query) ||
                (s.album && s.album.toLowerCase().includes(query))
            );

            countBadge.textContent = `${filtered.length}曲`;
            clearHeaderBtn.classList.toggle('hidden', state.songs.length === 0);

            if (state.songs.length === 0) {
                emptyState.classList.remove('hidden');
                emptyState.classList.add('flex');
                container.innerHTML = '';
                return;
            } else {
                emptyState.classList.add('hidden');
                emptyState.classList.remove('flex');
            }

            if (filtered.length === 0) {
                container.innerHTML = `<div class="text-center py-10 text-xs text-slate-500">「${escapeHtml(state.searchQuery)}」に一致する曲はありません</div>`;
                return;
            }

            container.innerHTML = filtered.map(song => {
                const isCurrent = song.id === state.currentSongId;
                const coverUrl = song.cover || DEFAULT_COVER;
                return `
                    <div class="group flex items-center justify-between gap-2 p-2 rounded-2xl w-full overflow-hidden ${isCurrent ? 'bg-sky-500/15 border border-sky-500/30' : 'bg-slate-900/60 hover:bg-slate-900 border border-transparent'} transition">
                        <div onclick="playSongById('${song.id}')" class="flex items-center gap-2.5 flex-1 min-w-0 cursor-pointer">
                            <div class="relative w-11 h-11 rounded-xl overflow-hidden bg-slate-800 shrink-0">
                                <img src="${coverUrl}" alt="" class="w-full h-full object-cover" loading="lazy">
                                ${isCurrent && state.isPlaying ? `
                                    <div class="absolute inset-0 bg-black/50 flex items-end justify-center gap-1 p-2.5">
                                        <span class="w-1 bg-sky-400 rounded-full eq-bar-1"></span>
                                        <span class="w-1 bg-sky-400 rounded-full eq-bar-2"></span>
                                        <span class="w-1 bg-sky-400 rounded-full eq-bar-3"></span>
                                    </div>
                                ` : ''}
                            </div>
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-bold ${isCurrent ? 'text-sky-400' : 'text-slate-100'} whitespace-normal break-words line-clamp-2 leading-snug">${escapeHtml(song.title)}</div>
                                <div class="text-[11px] text-slate-400 truncate mt-0.5 flex items-center gap-1">
                                    <span class="truncate">${escapeHtml(song.artist)}</span>
                                    <span class="text-slate-600 shrink-0">•</span>
                                    <span class="tabular-nums shrink-0">${formatTime(song.duration)}</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center gap-0.5 shrink-0">
                            <button onclick="openAddToPlaylistModal('${song.id}')" class="p-2 rounded-xl text-slate-400 hover:text-sky-400 hover:bg-slate-800 active:scale-90 transition" title="プレイリストに追加" aria-label="プレイリストに追加">
                                <i data-lucide="list-plus" class="w-4 h-4"></i>
                            </button>
                            <button onclick="requestDeleteSong('${song.id}')" class="p-2 rounded-xl text-slate-400 hover:text-rose-400 hover:bg-rose-500/10 active:scale-90 transition" title="曲を削除" aria-label="曲を削除">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        /**
         * 7. プレイリスト管理機能
         */
        function renderPlaylists() {
            const grid = document.getElementById('playlist-grid');
            if (state.playlists.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-2 text-center py-10 px-4 bg-slate-900/50 border border-slate-800 rounded-2xl">
                        <p class="text-xs text-slate-400 mb-3">まだプレイリストがありません</p>
                        <button onclick="openModal('modal-create-playlist')" class="px-4 py-2 rounded-xl bg-sky-500 text-slate-950 font-bold text-xs">
                            最初のプレイリストを作成
                        </button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = state.playlists.map(pl => {
                // 有効な曲IDのみカウント
                const validSongIds = pl.songIds.filter(id => state.songs.some(s => s.id === id));
                const firstSong = state.songs.find(s => s.id === validSongIds[0]);
                const cover = (firstSong && firstSong.cover) ? firstSong.cover : DEFAULT_COVER;

                return `
                    <div onclick="openPlaylistDetail('${pl.id}')" class="bg-slate-900 border border-slate-800 hover:border-slate-700 rounded-2xl p-3 cursor-pointer active:scale-98 transition">
                        <div class="aspect-square rounded-xl overflow-hidden bg-slate-800 mb-2.5 relative">
                            <img src="${cover}" alt="" class="w-full h-full object-cover">
                            <div class="absolute bottom-2 right-2 w-8 h-8 rounded-full bg-sky-500 text-slate-950 flex items-center justify-center shadow-lg">
                                <i data-lucide="play" class="w-4 h-4 fill-current ml-0.5"></i>
                            </div>
                        </div>
                        <div class="font-bold text-sm text-white truncate">${escapeHtml(pl.name)}</div>
                        <div class="text-[11px] text-slate-400 mt-0.5">${validSongIds.length} 曲</div>
                    </div>
                `;
            }).join('');
            lucide.createIcons();
        }

        async function createNewPlaylist() {
            const input = document.getElementById('new-playlist-name');
            const name = input.value.trim();
            if (!name) {
                showToast('プレイリスト名を入力してください', 'alert-circle');
                return;
            }
            const newPl = {
                id: 'pl_' + Date.now(),
                name: name,
                songIds: [],
                createdAt: Date.now()
            };
            await dbPut('playlists', newPl);
            input.value = '';
            closeModal('modal-create-playlist');
            await reloadData();
            showToast(`「${name}」を作成しました`);
        }

        function openAddToPlaylistModal(songId) {
            const song = state.songs.find(s => s.id === songId);
            if (!song) return;
            state.songIdForPlaylistModal = songId;
            document.getElementById('target-song-label').textContent = `対象: ${song.title}`;

            const listEl = document.getElementById('select-playlist-list');
            if (state.playlists.length === 0) {
                listEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-4">プレイリストがありません。下のボタンから作成してください。</p>`;
            } else {
                listEl.innerHTML = state.playlists.map(pl => {
                    const exists = pl.songIds.includes(songId);
                    return `
                        <button onclick="addSongToPlaylist('${pl.id}', '${songId}')" class="w-full p-3 rounded-xl bg-slate-800/80 hover:bg-slate-800 flex items-center justify-between text-left transition">
                            <span class="text-xs font-bold text-slate-200 truncate">${escapeHtml(pl.name)}</span>
                            <span class="text-[11px] ${exists ? 'text-emerald-400' : 'text-sky-400'} font-medium shrink-0">
                                ${exists ? '追加済み' : '+ 追加'}
                            </span>
                        </button>
                    `;
                }).join('');
            }
            openModal('modal-add-to-playlist');
        }

        function openAddToPlaylistForCurrent() {
            if (state.currentSongId) {
                openAddToPlaylistModal(state.currentSongId);
            }
        }

        async function addSongToPlaylist(playlistId, songId) {
            const pl = state.playlists.find(p => p.id === playlistId);
            if (!pl) return;
            if (!pl.songIds.includes(songId)) {
                pl.songIds.push(songId);
                await dbPut('playlists', pl);
                await reloadData();
                showToast(`「${pl.name}」に追加しました`);
            } else {
                showToast('すでにこのプレイリストに入っています');
            }
            closeModal('modal-add-to-playlist');
        }

        function openPlaylistDetail(playlistId) {
            state.activePlaylistId = playlistId;
            document.getElementById('playlist-overview').classList.add('hidden');
            document.getElementById('playlist-detail').classList.remove('hidden');
            renderPlaylistDetail();
        }

        function closePlaylistDetail() {
            state.activePlaylistId = null;
            document.getElementById('playlist-detail').classList.add('hidden');
            document.getElementById('playlist-overview').classList.remove('hidden');
            renderPlaylists();
        }

        function renderPlaylistDetail() {
            const pl = state.playlists.find(p => p.id === state.activePlaylistId);
            if (!pl) return;
            const songsInPl = pl.songIds
                .map(id => state.songs.find(s => s.id === id))
                .filter(Boolean);

            document.getElementById('detail-playlist-name').textContent = pl.name;
            document.getElementById('detail-playlist-count').textContent = `${songsInPl.length}曲`;

            const listEl = document.getElementById('playlist-song-list');
            if (songsInPl.length === 0) {
                listEl.innerHTML = `<div class="text-center py-8 text-xs text-slate-500">まだ曲が追加されていません。<br>ライブラリ一覧の「リスト追加」アイコンから追加できます。</div>`;
                return;
            }

            const plQueueIds = songsInPl.map(s => s.id);
            listEl.innerHTML = songsInPl.map(song => {
                const isCurrent = song.id === state.currentSongId;
                return `
                    <div class="flex items-center justify-between gap-2 p-2 rounded-2xl w-full overflow-hidden ${isCurrent ? 'bg-sky-500/15 border border-sky-500/30' : 'bg-slate-900/60'}">
                        <div onclick='playSongById("${song.id}", ${JSON.stringify(plQueueIds)})' class="flex items-center gap-2.5 flex-1 min-w-0 cursor-pointer">
                            <img src="${song.cover || DEFAULT_COVER}" class="w-10 h-10 rounded-xl object-cover bg-slate-800 shrink-0">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-bold ${isCurrent ? 'text-sky-400' : 'text-slate-100'} whitespace-normal break-words line-clamp-2 leading-snug">${escapeHtml(song.title)}</div>
                                <div class="text-[11px] text-slate-400 truncate mt-0.5">${escapeHtml(song.artist)}</div>
                            </div>
                        </div>
                        <button onclick="removeSongFromPlaylist('${pl.id}', '${song.id}')" class="p-2 rounded-xl text-slate-400 hover:text-rose-400 hover:bg-slate-800 shrink-0" title="プレイリストから外す">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                    </div>
                `;
            }).join('');
            lucide.createIcons();
        }

        async function removeSongFromPlaylist(playlistId, songId) {
            const pl = state.playlists.find(p => p.id === playlistId);
            if (!pl) return;
            pl.songIds = pl.songIds.filter(id => id !== songId);
            await dbPut('playlists', pl);
            await reloadData();
            renderPlaylistDetail();
            showToast('プレイリストから外しました');
        }

        function playCurrentPlaylist() {
            const pl = state.playlists.find(p => p.id === state.activePlaylistId);
            if (!pl) return;
            const validIds = pl.songIds.filter(id => state.songs.some(s => s.id === id));
            if (validIds.length === 0) {
                showToast('プレイリストに曲がありません', 'alert-circle');
                return;
            }
            playSongById(validIds[0], validIds);
        }

        async function deleteCurrentPlaylist() {
            if (!state.activePlaylistId) return;
            await dbDelete('playlists', state.activePlaylistId);
            closePlaylistDetail();
            await reloadData();
            showToast('プレイリストを削除しました');
        }

        /**
         * 8. 楽曲削除 & ストレージ統計計算
         */
        function requestDeleteSong(songId) {
            const song = state.songs.find(s => s.id === songId);
            if (!song) return;
            state.songIdToDelete = songId;
            document.getElementById('delete-song-title-preview').textContent = song.title;
            document.getElementById('delete-song-artist-preview').textContent = song.artist;
            openModal('modal-confirm-delete-song');
        }

        async function confirmDeleteSong() {
            if (!state.songIdToDelete) return;
            const targetId = state.songIdToDelete;
            state.songIdToDelete = null;
            closeModal('modal-confirm-delete-song');
            await deleteSong(targetId);
        }

        async function deleteSong(songId) {
            const deletedSong = state.songs.find(s => s.id === songId);
            await dbDelete('songs', songId);

            // カスタムプレイリスト内からも該当IDを除去して永続化
            for (const pl of state.playlists) {
                if (pl.songIds.includes(songId)) {
                    pl.songIds = pl.songIds.filter(id => id !== songId);
                    await dbPut('playlists', pl);
                }
            }

            // 再生キューから除去
            const wasCurrent = state.currentSongId === songId;
            state.queue = state.queue.filter(id => id !== songId);

            if (wasCurrent) {
                if (state.queue.length > 0) {
                    const nextIdx = Math.min(state.currentIndex, state.queue.length - 1);
                    await reloadData();
                    playSongById(state.queue[Math.max(0, nextIdx)], state.queue);
                } else {
                    audio.pause();
                    audio.removeAttribute('src');
                    if (state.currentObjectUrl) {
                        URL.revokeObjectURL(state.currentObjectUrl);
                        state.currentObjectUrl = null;
                    }
                    state.isPlaying = false;
                    state.currentSongId = null;
                    state.currentIndex = -1;
                    document.getElementById('mini-player').classList.add('hidden');
                    closeFullPlayer();
                    await reloadData();
                }
            } else {
                if (state.currentSongId) {
                    state.currentIndex = state.queue.indexOf(state.currentSongId);
                }
                await reloadData();
            }

            if (state.activePlaylistId) {
                renderPlaylistDetail();
            }
            showToast(`「${deletedSong ? deletedSong.title : '曲'}」を削除しました`);
        }

        async function clearAllDatabase() {
            audio.pause();
            state.isPlaying = false;
            state.currentSongId = null;
            state.queue = [];
            document.getElementById('mini-player').classList.add('hidden');
            await dbClearAll();
            closeModal('modal-confirm-clear');
            await reloadData();
            showToast('すべてのデータを初期化しました');
        }

        async function updateStorageStats() {
            document.getElementById('stat-total-songs').textContent = `${state.songs.length} 曲`;
            const totalBytes = state.songs.reduce((acc, s) => acc + (s.size || 0), 0);
            document.getElementById('stat-app-size').textContent = formatBytes(totalBytes);

            if (navigator.storage && navigator.storage.estimate) {
                try {
                    const estimate = await navigator.storage.estimate();
                    const freeBytes = (estimate.quota || 0) - (estimate.usage || 0);
                    document.getElementById('stat-quota-free').textContent = formatBytes(freeBytes);
                } catch (e) {
                    document.getElementById('stat-quota-free').textContent = '利用可能';
                }
            } else {
                document.getElementById('stat-quota-free').textContent = '利用可能';
            }
        }

        /**
         * 9. ナビゲーション・検索・モーダル・ユーティリティ
         */
        function switchTab(tab) {
            state.activeTab = tab;
            ['library', 'playlists', 'settings'].forEach(t => {
                document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
                const navBtn = document.getElementById(`nav-${t}`);
                if (t === tab) {
                    navBtn.classList.remove('text-slate-400');
                    navBtn.classList.add('text-sky-400');
                } else {
                    navBtn.classList.remove('text-sky-400');
                    navBtn.classList.add('text-slate-400');
                }
            });

            if (tab === 'playlists') {
                closePlaylistDetail();
            } else if (tab === 'settings') {
                updateStorageStats();
            }
        }

        function openFullPlayer() {
            document.getElementById('full-player').classList.remove('closed');
            document.getElementById('full-player').classList.add('open');
        }

        function closeFullPlayer() {
            document.getElementById('full-player').classList.remove('open');
            document.getElementById('full-player').classList.add('closed');
        }

        function openModal(id) {
            document.getElementById(id).classList.remove('hidden');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
        }

        // 検索バー入力
        const searchInput = document.getElementById('search-input');
        const clearSearchBtn = document.getElementById('btn-clear-search');
        searchInput.addEventListener('input', (e) => {
            state.searchQuery = e.target.value;
            clearSearchBtn.classList.toggle('hidden', !state.searchQuery);
            if (state.activeTab !== 'library') {
                switchTab('library');
            }
            renderSongList();
        });

        function clearSearch() {
            searchInput.value = '';
            state.searchQuery = '';
            clearSearchBtn.classList.add('hidden');
            renderSongList();
        }

        // オフライン / オンライン検知表示
        function updateNetworkStatus() {
            const dot = document.getElementById('network-dot');
            const text = document.getElementById('network-status');
            if (navigator.onLine) {
                dot.className = 'w-2 h-2 rounded-full bg-emerald-400';
                text.textContent = 'オフライン再生準備OK';
            } else {
                dot.className = 'w-2 h-2 rounded-full bg-amber-400';
                text.textContent = 'オフラインモード稼働中';
            }
        }
        window.addEventListener('online', updateNetworkStatus);
        window.addEventListener('offline', updateNetworkStatus);

        // トースト通知
        let toastTimer = null;
        function showToast(message, icon = 'check-circle') {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-message');
            const iconEl = document.getElementById('toast-icon');
            msgEl.textContent = message;
            iconEl.setAttribute('data-lucide', icon);
            lucide.createIcons();

            toast.classList.remove('opacity-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('opacity-0');
            }, 2800);
        }

        function formatTime(sec) {
            if (!isFinite(sec) || sec < 0) return '0:00';
            const m = Math.floor(sec / 60);
            const s = Math.floor(sec % 60);
            return `${m}:${s < 10 ? '0' : ''}${s}`;
        }

        function formatBytes(bytes) {
            if (!bytes || bytes === 0) return '0 MB';
            const k = 1024;
            const sizes = ['B', 'KB', 'MB', 'GB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(1)) + ' ' + sizes[i];
        }

        function escapeHtml(str) {
            if (!str) return '';
            return str.replace(/[&<>"']/g, (m) => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[m]));
        }

        async function reloadData() {
            const [songs, playlists] = await Promise.all([
                dbGetAll('songs'),
                dbGetAll('playlists')
            ]);
            // 追加順（新しい順）にソート
            state.songs = songs.sort((a, b) => b.addedAt - a.addedAt);
            state.playlists = playlists.sort((a, b) => b.createdAt - a.createdAt);
            renderSongList();
            renderPlaylists();
            updateStorageStats();
        }

        // 初期化実行
        window.addEventListener('DOMContentLoaded', async () => {
            lucide.createIcons();
            initPWA();
            updateNetworkStatus();
            try {
                await initDB();
                await reloadData();
            } catch (err) {
                console.error('DB init error:', err);
                showToast('データベースの初期化に失敗しました', 'alert-circle');
            }
        });
    </script>
</body>
</html>
