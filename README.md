<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" content="#0f172a">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="SoundPocket">
    <title>SoundPocket - オフライン音楽プレイヤー</title>

    <style>
        /* ==========================================
           完全オフライン対応 CSS（外部CDN依存ゼロ）
           ========================================== */
        :root {
            --brand-400: #38bdf8;
            --brand-500: #0ea5e9;
            --brand-600: #0284c7;
            --surface-800: #1e293b;
            --surface-900: #0f172a;
            --surface-950: #020617;
            --slate-100: #f1f5f9;
            --slate-200: #e2e8f0;
            --slate-300: #cbd5e1;
            --slate-400: #94a3b8;
            --slate-500: #64748b;
            --slate-600: #475569;
            --slate-700: #334155;
            --slate-800: #1e293b;
            --slate-900: #0f172a;
            --rose-400: #fb7185;
            --rose-500: #f43f5e;
            --emerald-400: #34d399;
            --amber-400: #fbbf24;
            --indigo-400: #818cf8;
            --indigo-500: #6366f1;
            --safe-top: env(safe-area-inset-top, 0px);
            --safe-bottom: env(safe-area-inset-bottom, 0px);
            --nav-height: 56px;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            height: 100dvh;
            margin: 0;
            padding: 0;
            overflow: hidden;
            background: var(--surface-950);
            color: var(--slate-100);
            font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", "Yu Gothic UI", "Segoe UI", Roboto, sans-serif;
            -webkit-font-smoothing: antialiased;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: none;
            user-select: none;
        }

        button, input, select {
            font-family: inherit;
            color: inherit;
        }

        button {
            border: none;
            background: transparent;
            cursor: pointer;
            padding: 0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.12s ease, background-color 0.15s ease, color 0.15s ease, opacity 0.15s ease;
        }

        button:active {
            transform: scale(0.95);
        }

        .hidden {
            display: none !important;
        }

        .truncate {
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .line-clamp-2 {
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
            word-break: break-word;
            white-space: normal;
        }

        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }

        .sr-only {
            position: absolute;
            width: 1px;
            height: 1px;
            padding: 0;
            margin: -1px;
            overflow: hidden;
            clip: rect(0, 0, 0, 0);
            border: 0;
        }

        /* アプリシェル */
        #app-shell {
            position: fixed;
            inset: 0;
            width: 100%;
            max-width: 430px;
            height: 100%;
            max-height: 100dvh;
            margin: 0 auto;
            background: var(--surface-950);
            border-left: 1px solid var(--slate-900);
            border-right: 1px solid var(--slate-900);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.7);
        }

        /* ヘッダー */
        .app-header {
            padding: calc(10px + var(--safe-top)) 12px 10px;
            background: rgba(15, 23, 42, 0.92);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(30, 41, 59, 0.85);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            flex-shrink: 0;
            z-index: 20;
        }

        .brand-wrap {
            display: flex;
            align-items: center;
            gap: 8px;
            min-width: 0;
        }

        .brand-logo {
            width: 34px;
            height: 34px;
            border-radius: 12px;
            background: linear-gradient(45deg, var(--brand-500), var(--indigo-500));
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            flex-shrink: 0;
            box-shadow: 0 6px 16px rgba(14, 165, 233, 0.25);
        }

        .brand-title {
            font-size: 14px;
            font-weight: 700;
            letter-spacing: -0.02em;
            line-height: 1.2;
            margin: 0;
        }

        .status-row {
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 10px;
            color: var(--slate-400);
            margin-top: 2px;
        }

        .status-dot {
            width: 7px;
            height: 7px;
            border-radius: 999px;
            background: var(--emerald-400);
            flex-shrink: 0;
        }

        .status-dot.offline {
            background: var(--amber-400);
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-shrink: 0;
        }

        .btn-icon-surface {
            width: 34px;
            height: 34px;
            border-radius: 12px;
            background: var(--slate-800);
            color: var(--slate-300);
        }

        .btn-icon-surface:hover {
            background: var(--slate-700);
            color: #fff;
        }

        .btn-primary-sm {
            padding: 8px 11px;
            border-radius: 12px;
            background: var(--brand-500);
            color: var(--surface-950);
            font-size: 12px;
            font-weight: 700;
            gap: 5px;
            box-shadow: 0 4px 12px rgba(14, 165, 233, 0.25);
        }

        .btn-primary-sm:hover {
            background: var(--brand-400);
        }

        .btn-install {
            padding: 6px 9px;
            border-radius: 10px;
            background: rgba(14, 165, 233, 0.15);
            border: 1px solid rgba(14, 165, 233, 0.35);
            color: var(--brand-400);
            font-size: 11px;
            font-weight: 600;
            gap: 4px;
        }

        /* メインスクロール領域（曲数が増えても確実にスクロール可能にする） */
        .main-scroll {
            flex: 1 1 0%;
            min-height: 0;
            height: 0;
            overflow-y: auto;
            overflow-x: hidden;
            position: relative;
            padding-bottom: calc(165px + var(--safe-bottom));
            -webkit-overflow-scrolling: touch;
            overscroll-behavior-y: contain;
            touch-action: pan-y;
            scrollbar-width: thin;
            scrollbar-color: rgba(100, 116, 139, 0.35) transparent;
        }

        .main-scroll::-webkit-scrollbar {
            width: 4px;
        }
        .main-scroll::-webkit-scrollbar-track {
            background: transparent;
        }
        .main-scroll::-webkit-scrollbar-thumb {
            background: rgba(100, 116, 139, 0.35);
            border-radius: 999px;
        }

        /* 検索バー */
        .search-bar-wrap {
            position: sticky;
            top: 0;
            z-index: 10;
            background: rgba(2, 6, 23, 0.92);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            padding: 8px 12px;
            border-bottom: 1px solid var(--slate-900);
        }

        .search-input-box {
            position: relative;
            width: 100%;
        }

        .search-icon {
            position: absolute;
            left: 11px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--slate-400);
            pointer-events: none;
            display: flex;
        }

        .search-input {
            width: 100%;
            background: var(--slate-900);
            border: 1px solid var(--slate-800);
            border-radius: 12px;
            padding: 9px 34px 9px 34px;
            font-size: 13px;
            color: var(--slate-100);
            outline: none;
            transition: border-color 0.15s ease;
            user-select: text;
        }

        .search-input::placeholder {
            color: var(--slate-500);
        }

        .search-input:focus {
            border-color: var(--brand-500);
        }

        .search-clear-btn {
            position: absolute;
            right: 8px;
            top: 50%;
            transform: translateY(-50%);
            width: 24px;
            height: 24px;
            border-radius: 999px;
            color: var(--slate-400);
        }

        .search-clear-btn:hover {
            color: #fff;
        }

        /* セクション共通 */
        .view-section {
            padding: 12px;
            width: 100%;
        }

        .section-toolbar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            margin-bottom: 10px;
        }

        .section-title-group {
            display: flex;
            align-items: center;
            gap: 6px;
            min-width: 0;
        }

        .section-heading {
            font-size: 12px;
            font-weight: 700;
            color: var(--slate-300);
            margin: 0;
        }

        .count-badge {
            padding: 2px 8px;
            border-radius: 999px;
            background: var(--slate-800);
            font-size: 11px;
            color: var(--slate-400);
            font-weight: 600;
            flex-shrink: 0;
        }

        .toolbar-actions {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-shrink: 0;
        }

        .sort-select {
            background: rgba(30, 41, 59, 0.85);
            border: 1px solid rgba(51, 65, 85, 0.7);
            border-radius: 8px;
            padding: 5px 8px;
            font-size: 11px;
            color: var(--slate-300);
            outline: none;
            cursor: pointer;
        }

        .btn-chip {
            padding: 6px 9px;
            border-radius: 8px;
            background: rgba(30, 41, 59, 0.85);
            color: var(--brand-400);
            font-size: 11px;
            font-weight: 600;
            gap: 4px;
        }

        .btn-chip:hover {
            background: var(--slate-800);
        }

        .btn-chip-danger {
            background: rgba(244, 63, 94, 0.12);
            color: var(--rose-400);
        }

        .btn-chip-danger:hover {
            background: rgba(244, 63, 94, 0.22);
        }

        /* 空状態カード */
        .empty-card {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 36px 16px;
            background: rgba(15, 23, 42, 0.6);
            border: 1px solid rgba(30, 41, 59, 0.9);
            border-radius: 20px;
            margin-top: 8px;
        }

        .empty-icon-box {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            background: var(--slate-800);
            color: var(--brand-400);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 12px;
        }

        .empty-card h3 {
            font-size: 14px;
            font-weight: 700;
            margin: 0 0 6px;
        }

        .empty-card p {
            font-size: 12px;
            color: var(--slate-400);
            line-height: 1.6;
            margin: 0 0 18px;
        }

        .empty-actions {
            display: flex;
            flex-direction: column;
            gap: 8px;
            width: 100%;
        }

        .btn-block-primary {
            width: 100%;
            padding: 11px 14px;
            border-radius: 12px;
            background: var(--brand-500);
            color: var(--surface-950);
            font-size: 13px;
            font-weight: 700;
            gap: 6px;
            box-shadow: 0 6px 18px rgba(14, 165, 233, 0.25);
        }

        .btn-block-secondary {
            width: 100%;
            padding: 11px 14px;
            border-radius: 12px;
            background: var(--slate-800);
            color: var(--slate-200);
            font-size: 12px;
            font-weight: 600;
            gap: 6px;
        }

        /* 曲リストアイテム */
        .song-list {
            display: flex;
            flex-direction: column;
            gap: 6px;
            width: 100%;
        }

        .song-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            padding: 8px;
            border-radius: 16px;
            background: rgba(15, 23, 42, 0.7);
            border: 1px solid transparent;
            transition: background-color 0.15s ease, border-color 0.15s ease;
        }

        .song-item:hover {
            background: var(--slate-900);
        }

        .song-item.active {
            background: rgba(14, 165, 233, 0.14);
            border-color: rgba(14, 165, 233, 0.35);
        }

        .song-main-tap {
            display: flex;
            align-items: center;
            gap: 10px;
            flex: 1;
            min-width: 0;
            cursor: pointer;
        }

        .song-thumb {
            position: relative;
            width: 44px;
            height: 44px;
            border-radius: 12px;
            overflow: hidden;
            background: var(--slate-800);
            flex-shrink: 0;
        }

        .song-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .eq-overlay {
            position: absolute;
            inset: 0;
            background: rgba(0, 0, 0, 0.55);
            display: none;
            align-items: flex-end;
            justify-content: center;
            gap: 3px;
            padding: 10px;
        }

        .song-item.active.playing .eq-overlay {
            display: flex;
        }

        .eq-bar {
            width: 3px;
            border-radius: 999px;
            background: var(--brand-400);
        }

        @keyframes eqBar {
            0%, 100% { height: 25%; }
            50% { height: 100%; }
        }
        .eq-bar-1 { animation: eqBar 0.75s ease-in-out infinite; }
        .eq-bar-2 { animation: eqBar 0.55s ease-in-out infinite 0.18s; }
        .eq-bar-3 { animation: eqBar 0.85s ease-in-out infinite 0.35s; }

        .song-meta {
            min-width: 0;
            flex: 1;
        }

        .song-title {
            font-size: 13px;
            font-weight: 700;
            color: var(--slate-100);
            line-height: 1.3;
        }

        .song-item.active .song-title {
            color: var(--brand-400);
        }

        .song-sub {
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 11px;
            color: var(--slate-400);
            margin-top: 2px;
        }

        .song-actions {
            display: flex;
            align-items: center;
            gap: 2px;
            flex-shrink: 0;
        }

        .btn-row-action {
            width: 34px;
            height: 34px;
            border-radius: 10px;
            color: var(--slate-400);
        }

        .btn-row-action:hover {
            background: var(--slate-800);
            color: var(--brand-400);
        }

        .btn-row-action.danger:hover {
            background: rgba(244, 63, 94, 0.14);
            color: var(--rose-400);
        }

        /* 表示モード切替（アルバム別 / 全曲） */
        .view-mode-bar {
            display: flex;
            align-items: center;
            gap: 4px;
            background: var(--slate-900);
            border: 1px solid var(--slate-800);
            border-radius: 12px;
            padding: 3px;
            margin-bottom: 10px;
        }

        .view-mode-btn {
            flex: 1;
            padding: 7px 10px;
            border-radius: 9px;
            font-size: 11.5px;
            font-weight: 600;
            color: var(--slate-400);
            gap: 5px;
        }

        .view-mode-btn.active {
            background: var(--slate-800);
            color: var(--brand-400);
            font-weight: 700;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
        }

        /* アルバムまとめ行（代表1曲表示 → クリックで全曲展開） */
        .album-group {
            border-radius: 16px;
            background: rgba(15, 23, 42, 0.72);
            border: 1px solid rgba(30, 41, 59, 0.85);
            overflow: hidden;
            transition: border-color 0.15s ease;
        }

        .album-group.expanded {
            border-color: rgba(56, 189, 248, 0.35);
            background: rgba(15, 23, 42, 0.92);
        }

        .album-group.has-playing {
            border-color: rgba(14, 165, 233, 0.45);
        }

        .album-header-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            padding: 8px;
            cursor: pointer;
        }

        .album-header-row:hover {
            background: rgba(30, 41, 59, 0.45);
        }

        .album-thumb-wrap {
            position: relative;
            width: 46px;
            height: 46px;
            border-radius: 12px;
            overflow: hidden;
            background: var(--slate-800);
            flex-shrink: 0;
        }

        .album-thumb-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .album-count-pill {
            position: absolute;
            right: 3px;
            bottom: 3px;
            padding: 1px 5px;
            border-radius: 6px;
            background: rgba(2, 6, 23, 0.82);
            color: var(--brand-400);
            font-size: 9.5px;
            font-weight: 700;
            line-height: 1.3;
        }

        .album-chevron {
            color: var(--slate-400);
            width: 28px;
            height: 28px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s ease, color 0.15s ease;
            flex-shrink: 0;
        }

        .album-group.expanded .album-chevron {
            transform: rotate(180deg);
            color: var(--brand-400);
        }

        .album-tracks {
            display: flex;
            flex-direction: column;
            gap: 4px;
            padding: 4px 8px 8px 14px;
            border-top: 1px solid rgba(30, 41, 59, 0.9);
            background: rgba(2, 6, 23, 0.35);
        }

        .album-tracks .song-item {
            padding: 6px 6px 6px 8px;
            border-radius: 12px;
            background: rgba(15, 23, 42, 0.55);
        }

        .track-num {
            width: 20px;
            text-align: center;
            font-size: 11px;
            font-weight: 700;
            color: var(--slate-500);
            flex-shrink: 0;
        }

        .song-item.active .track-num {
            color: var(--brand-400);
        }

        .album-section-divider {
            margin-top: 18px;
            padding-top: 14px;
            border-top: 1px solid var(--slate-800);
        }

        /* プレイリストグリッド */
        .playlist-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 10px;
            width: 100%;
        }

        .playlist-card {
            background: var(--slate-900);
            border: 1px solid var(--slate-800);
            border-radius: 16px;
            padding: 10px;
            cursor: pointer;
            transition: border-color 0.15s ease, transform 0.12s ease;
        }

        .playlist-card:hover {
            border-color: var(--slate-700);
        }

        .playlist-card:active {
            transform: scale(0.98);
        }

        .playlist-cover-wrap {
            aspect-ratio: 1 / 1;
            border-radius: 12px;
            overflow: hidden;
            background: var(--slate-800);
            margin-bottom: 8px;
            position: relative;
        }

        .playlist-cover-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .playlist-play-badge {
            position: absolute;
            right: 8px;
            bottom: 8px;
            width: 32px;
            height: 32px;
            border-radius: 999px;
            background: var(--brand-500);
            color: var(--surface-950);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 6px 14px rgba(0, 0, 0, 0.45);
        }

        .playlist-name {
            font-size: 13px;
            font-weight: 700;
            color: #fff;
        }

        .playlist-count {
            font-size: 11px;
            color: var(--slate-400);
            margin-top: 2px;
        }

        .playlist-detail-header {
            background: rgba(15, 23, 42, 0.9);
            border: 1px solid var(--slate-800);
            border-radius: 16px;
            padding: 12px;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .back-link {
            margin-bottom: 10px;
            font-size: 12px;
            color: var(--brand-400);
            font-weight: 600;
            gap: 4px;
            padding: 4px 0;
        }

        /* 設定・ストレージカード */
        .settings-card {
            background: var(--slate-900);
            border: 1px solid var(--slate-800);
            border-radius: 18px;
            padding: 14px;
            margin-bottom: 12px;
        }

        .settings-card-head {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 12px;
        }

        .settings-icon-box {
            padding: 8px;
            border-radius: 12px;
            background: rgba(14, 165, 233, 0.15);
            color: var(--brand-400);
            display: flex;
            flex-shrink: 0;
        }

        .stats-box {
            background: var(--surface-950);
            border: 1px solid rgba(30, 41, 59, 0.9);
            border-radius: 12px;
            padding: 12px;
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-bottom: 12px;
        }

        .stat-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 12px;
        }

        .btn-danger-outline {
            width: 100%;
            padding: 11px 14px;
            border-radius: 12px;
            background: rgba(244, 63, 94, 0.1);
            border: 1px solid rgba(244, 63, 94, 0.35);
            color: var(--rose-400);
            font-size: 12px;
            font-weight: 700;
            gap: 6px;
        }

        .btn-danger-outline:hover {
            background: rgba(244, 63, 94, 0.2);
        }

        .guide-item-btn {
            width: 100%;
            padding: 11px 12px;
            border-radius: 12px;
            background: rgba(30, 41, 59, 0.85);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            text-align: left;
            margin-bottom: 10px;
        }

        .guide-tip-box {
            padding: 11px 12px;
            border-radius: 12px;
            background: rgba(30, 41, 59, 0.4);
            border: 1px solid var(--slate-800);
            font-size: 11px;
            color: var(--slate-300);
            line-height: 1.6;
        }

        /* ミニプレイヤー */
        .mini-player {
            position: absolute;
            left: 8px;
            right: 8px;
            bottom: calc(var(--nav-height) + var(--safe-bottom) + 8px);
            background: rgba(30, 41, 59, 0.96);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(71, 85, 105, 0.7);
            border-radius: 16px;
            padding: 8px 10px;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.55);
            z-index: 30;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }

        .mini-progress-track {
            position: absolute;
            top: 0;
            left: 12px;
            right: 12px;
            height: 2.5px;
            background: var(--slate-700);
            border-radius: 999px;
            overflow: hidden;
        }

        .mini-progress-fill {
            height: 100%;
            width: 0%;
            background: var(--brand-400);
            transition: width 0.15s linear;
        }

        .mini-info-tap {
            display: flex;
            align-items: center;
            gap: 9px;
            flex: 1;
            min-width: 0;
            cursor: pointer;
            padding: 2px 0;
        }

        .mini-cover {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            object-fit: cover;
            background: var(--slate-900);
            flex-shrink: 0;
        }

        .mini-controls {
            display: flex;
            align-items: center;
            gap: 4px;
            flex-shrink: 0;
        }

        .btn-mini-play {
            width: 36px;
            height: 36px;
            border-radius: 12px;
            background: var(--brand-500);
            color: var(--surface-950);
            box-shadow: 0 4px 12px rgba(14, 165, 233, 0.3);
        }

        .btn-mini-next {
            width: 34px;
            height: 34px;
            border-radius: 10px;
            color: var(--slate-300);
        }

        .btn-mini-next:hover {
            background: var(--slate-700);
            color: #fff;
        }

        /* ボトムナビゲーション */
        .bottom-nav {
            position: absolute;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(15, 23, 42, 0.96);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-top: 1px solid var(--slate-800);
            padding-bottom: var(--safe-bottom);
            z-index: 30;
        }

        .bottom-nav-inner {
            display: flex;
            align-items: center;
            justify-content: space-around;
            height: var(--nav-height);
        }

        .nav-tab {
            flex: 1;
            height: 100%;
            flex-direction: column;
            gap: 3px;
            color: var(--slate-400);
            font-size: 10px;
            font-weight: 500;
        }

        .nav-tab.active {
            color: var(--brand-400);
            font-weight: 700;
        }

        /* フルスクリーン再生画面 */
        .player-sheet {
            position: absolute;
            inset: 0;
            background: linear-gradient(180deg, #0f172a 0%, #020617 55%, #000000 100%);
            z-index: 50;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: calc(10px + var(--safe-top)) 18px calc(20px + var(--safe-bottom));
            overflow: hidden;
            transition: transform 0.32s cubic-bezier(0.32, 0.72, 0, 1);
            will-change: transform;
        }

        .player-sheet.closed {
            transform: translateY(100%);
            pointer-events: none;
        }

        .player-sheet.open {
            transform: translateY(0);
            pointer-events: auto;
        }

        .sheet-handle {
            width: 36px;
            height: 4px;
            border-radius: 999px;
            background: rgba(148, 163, 184, 0.35);
            margin: 0 auto 6px;
            flex-shrink: 0;
        }

        .full-top-bar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            padding: 4px 0;
            flex-shrink: 0;
        }

        .btn-circle-ghost {
            width: 40px;
            height: 40px;
            border-radius: 999px;
            color: var(--slate-300);
            flex-shrink: 0;
        }

        .btn-circle-ghost:hover {
            background: var(--slate-800);
            color: #fff;
        }

        .full-art-stage {
            flex: 1;
            min-height: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 12px 16px;
        }

        .full-art-frame {
            width: 100%;
            max-width: 260px;
            max-height: 100%;
            aspect-ratio: 1 / 1;
            border-radius: 24px;
            overflow: hidden;
            background: var(--slate-900);
            border: 1px solid rgba(51, 65, 85, 0.6);
            box-shadow: 0 24px 48px rgba(0, 0, 0, 0.65);
        }

        .full-art-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .full-controls-panel {
            display: flex;
            flex-direction: column;
            gap: 16px;
            flex-shrink: 0;
        }

        .full-track-info {
            text-align: center;
            padding: 0 6px;
        }

        .full-title {
            font-size: 18px;
            font-weight: 700;
            color: #fff;
            margin: 0;
            line-height: 1.35;
        }

        .full-artist-row {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            margin-top: 5px;
        }

        .full-artist {
            font-size: 13px;
            color: var(--slate-400);
            margin: 0;
            max-width: 260px;
        }

        .format-badge {
            padding: 2px 6px;
            border-radius: 6px;
            background: var(--slate-800);
            font-size: 10px;
            font-weight: 700;
            color: var(--slate-300);
            text-transform: uppercase;
            flex-shrink: 0;
        }

        /* スライダー */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            width: 100%;
            background: transparent;
            cursor: pointer;
            margin: 0;
            height: 22px;
        }

        input[type="range"]::-webkit-slider-runnable-track {
            height: 5px;
            border-radius: 999px;
            background: rgba(148, 163, 184, 0.28);
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 15px;
            height: 15px;
            border-radius: 50%;
            background: var(--brand-400);
            margin-top: -5px;
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.55);
            transition: transform 0.1s ease;
        }

        input[type="range"]:active::-webkit-slider-thumb {
            transform: scale(1.25);
        }

        input[type="range"]::-moz-range-track {
            height: 5px;
            border-radius: 999px;
            background: rgba(148, 163, 184, 0.28);
        }

        input[type="range"]::-moz-range-thumb {
            width: 15px;
            height: 15px;
            border: none;
            border-radius: 50%;
            background: var(--brand-400);
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.55);
        }

        .time-row {
            display: flex;
            justify-content: space-between;
            font-size: 11px;
            color: var(--slate-400);
            font-weight: 500;
            margin-top: 2px;
        }

        .transport-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 4px;
        }

        .btn-mode {
            width: 40px;
            height: 40px;
            border-radius: 999px;
            color: var(--slate-400);
            position: relative;
        }

        .btn-mode.active {
            color: var(--brand-400);
        }

        .mode-dot {
            position: absolute;
            bottom: 3px;
            left: 50%;
            transform: translateX(-50%);
            width: 4px;
            height: 4px;
            border-radius: 999px;
            background: var(--brand-400);
            display: none;
        }

        .btn-mode.active .mode-dot {
            display: block;
        }

        .btn-skip {
            width: 46px;
            height: 46px;
            border-radius: 999px;
            color: var(--slate-100);
        }

        .btn-skip:hover {
            background: var(--slate-800);
        }

        .btn-play-main {
            width: 60px;
            height: 60px;
            border-radius: 999px;
            background: var(--brand-500);
            color: var(--surface-950);
            box-shadow: 0 10px 26px rgba(14, 165, 233, 0.35);
        }

        .btn-play-main:hover {
            background: var(--brand-400);
        }

        .volume-row {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 0 4px;
            color: var(--slate-400);
        }

        /* モーダル */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.78);
            backdrop-filter: blur(5px);
            -webkit-backdrop-filter: blur(5px);
            z-index: 60;
            display: flex;
            align-items: flex-end;
            justify-content: center;
            padding: 12px;
        }

        .modal-backdrop.center {
            align-items: center;
        }

        @media (min-width: 640px) {
            .modal-backdrop {
                align-items: center;
            }
        }

        .modal-card {
            background: var(--slate-900);
            border: 1px solid var(--slate-800);
            width: 100%;
            max-width: 400px;
            border-radius: 24px;
            padding: 18px;
            display: flex;
            flex-direction: column;
            gap: 14px;
            max-height: 86dvh;
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.65);
        }

        .modal-card.sm {
            max-width: 360px;
        }

        .modal-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            flex-shrink: 0;
        }

        .modal-title {
            font-size: 14px;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
            margin: 0;
            min-width: 0;
        }

        .btn-close-modal {
            width: 30px;
            height: 30px;
            border-radius: 999px;
            background: var(--slate-800);
            color: var(--slate-400);
            flex-shrink: 0;
        }

        .btn-close-modal:hover {
            color: #fff;
        }

        .modal-scroll-body {
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
            padding-right: 2px;
        }

        /* インポートボタン群 */
        .import-option-btn {
            width: 100%;
            padding: 13px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            text-align: left;
        }

        .import-option-primary {
            background: rgba(14, 165, 233, 0.14);
            border: 1px solid rgba(14, 165, 233, 0.4);
        }

        .import-option-primary:hover {
            background: rgba(14, 165, 233, 0.22);
        }

        .import-option-secondary {
            background: rgba(30, 41, 59, 0.85);
            border: 1px solid var(--slate-700);
        }

        .import-option-secondary:hover {
            background: var(--slate-800);
        }

        .import-icon-box {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .drop-zone {
            border: 1.5px dashed var(--slate-700);
            border-radius: 14px;
            padding: 12px;
            text-align: center;
            font-size: 11px;
            color: var(--slate-400);
            transition: border-color 0.15s ease, background-color 0.15s ease;
        }

        .drop-zone.dragover {
            border-color: var(--brand-400);
            background: rgba(14, 165, 233, 0.1);
            color: var(--brand-400);
        }

        .progress-box {
            background: var(--surface-950);
            border: 1px solid var(--slate-800);
            border-radius: 14px;
            padding: 12px;
        }

        .progress-bar-bg {
            width: 100%;
            height: 6px;
            background: var(--slate-800);
            border-radius: 999px;
            overflow: hidden;
            margin-top: 8px;
        }

        .progress-bar-fill {
            height: 100%;
            width: 0%;
            background: var(--brand-500);
            transition: width 0.2s ease;
        }

        /* 入力フォーム & モーダルアクション */
        .text-input {
            width: 100%;
            background: var(--surface-950);
            border: 1px solid var(--slate-700);
            border-radius: 12px;
            padding: 11px 12px;
            font-size: 13px;
            color: #fff;
            outline: none;
            user-select: text;
        }

        .text-input:focus {
            border-color: var(--brand-500);
        }

        .modal-btn-row {
            display: flex;
            gap: 8px;
        }

        .btn-modal-cancel {
            flex: 1;
            padding: 11px;
            border-radius: 12px;
            background: var(--slate-800);
            color: var(--slate-300);
            font-size: 12px;
            font-weight: 700;
        }

        .btn-modal-confirm {
            flex: 1;
            padding: 11px;
            border-radius: 12px;
            background: var(--brand-500);
            color: var(--surface-950);
            font-size: 12px;
            font-weight: 700;
        }

        .btn-modal-danger {
            flex: 1;
            padding: 11px;
            border-radius: 12px;
            background: var(--rose-500);
            color: #fff;
            font-size: 12px;
            font-weight: 700;
        }

        .select-playlist-item {
            width: 100%;
            padding: 12px;
            border-radius: 12px;
            background: rgba(30, 41, 59, 0.85);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            text-align: left;
        }

        .select-playlist-item:hover {
            background: var(--slate-800);
        }

        .guide-box {
            background: rgba(30, 41, 59, 0.5);
            border: 1px solid rgba(51, 65, 85, 0.7);
            border-radius: 14px;
            padding: 12px;
            font-size: 11.5px;
            color: var(--slate-300);
            line-height: 1.65;
        }

        .guide-box ol {
            margin: 6px 0 0;
            padding-left: 18px;
        }

        .guide-box li {
            margin-bottom: 4px;
        }

        .badge-tag {
            padding: 2px 6px;
            border-radius: 5px;
            font-size: 10px;
            font-weight: 700;
        }

        /* トースト */
        .toast {
            position: fixed;
            top: calc(64px + var(--safe-top));
            left: 50%;
            transform: translateX(-50%) translateY(-8px);
            max-width: calc(100% - 24px);
            background: rgba(30, 41, 59, 0.96);
            border: 1px solid var(--slate-700);
            color: #fff;
            padding: 9px 14px;
            border-radius: 14px;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
            font-size: 12px;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            z-index: 80;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.25s ease, transform 0.25s ease;
        }

        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* グローバルドラッグオーバー表示 */
        .drag-overlay {
            position: fixed;
            inset: 0;
            background: rgba(2, 6, 23, 0.86);
            z-index: 70;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
            pointer-events: none;
        }

        .drag-overlay-box {
            border: 2px dashed var(--brand-400);
            border-radius: 24px;
            padding: 36px 28px;
            text-align: center;
            color: var(--brand-400);
            background: rgba(14, 165, 233, 0.08);
        }

        svg.ico {
            display: inline-block;
            vertical-align: middle;
            flex-shrink: 0;
        }
    </style>
</head>
<body>

    <div id="app-shell">

        <!-- ヘッダー -->
        <header class="app-header">
            <div class="brand-wrap">
                <div class="brand-logo" id="logo-icon"></div>
                <div style="min-width:0;">
                    <h1 class="brand-title truncate">SoundPocket</h1>
                    <div class="status-row">
                        <span id="network-dot" class="status-dot"></span>
                        <span id="network-status" class="truncate">オフライン再生準備OK</span>
                    </div>
                </div>
            </div>

            <div class="header-actions">
                <button id="btn-pwa-install" class="btn-install hidden" type="button">
                    <span data-ico="download" data-size="14"></span>
                    <span>アプリ化</span>
                </button>
                <button id="btn-open-guide" class="btn-icon-surface" type="button" title="PCからの転送ガイド" aria-label="PCからの転送ガイド">
                    <span data-ico="help-circle" data-size="17"></span>
                </button>
                <button id="btn-open-import" class="btn-primary-sm" type="button">
                    <span data-ico="folder-plus" data-size="16"></span>
                    <span>追加</span>
                </button>
            </div>
        </header>

        <!-- メインコンテンツ -->
        <main class="main-scroll" id="main-scroll">

            <!-- 検索バー（ライブラリ & プレイリスト詳細で表示） -->
            <div id="search-bar-wrap" class="search-bar-wrap">
                <div class="search-input-box">
                    <span class="search-icon" data-ico="search" data-size="16"></span>
                    <input type="text" id="search-input" class="search-input" placeholder="曲名・アーティスト・アルバムで検索..." autocomplete="off">
                    <button id="btn-clear-search" class="search-clear-btn hidden" type="button" aria-label="検索をクリア">
                        <span data-ico="x-circle" data-size="16"></span>
                    </button>
                </div>
            </div>

            <!-- ビュー1: ライブラリ -->
            <section id="view-library" class="view-section">
                <div class="section-toolbar">
                    <div class="section-title-group">
                        <h2 class="section-heading truncate">保存済みの楽曲</h2>
                        <span id="song-count-badge" class="count-badge">0曲</span>
                    </div>
                    <div class="toolbar-actions">
                        <select id="sort-select" class="sort-select" aria-label="並び替え">
                            <option value="addedDesc">追加順</option>
                            <option value="titleAsc">名前順</option>
                            <option value="artistAsc">歌手順</option>
                        </select>
                        <button id="btn-shuffle-all" class="btn-chip" type="button">
                            <span data-ico="shuffle" data-size="14"></span>
                            <span>シャッフル</span>
                        </button>
                    </div>
                </div>

                <!-- 表示切替（アルバムまとめ / 全曲表示） -->
                <div id="library-mode-bar" class="view-mode-bar hidden">
                    <button id="btn-mode-albums" class="view-mode-btn active" type="button" data-lib-mode="albums">
                        <span data-ico="layers" data-size="14"></span>
                        <span>アルバム別</span>
                    </button>
                    <button id="btn-mode-all" class="view-mode-btn" type="button" data-lib-mode="all">
                        <span data-ico="music" data-size="14"></span>
                        <span>全曲一覧</span>
                    </button>
                </div>

                <!-- 空状態 -->
                <div id="empty-library" class="empty-card hidden">
                    <div class="empty-icon-box" data-ico="music" data-size="28"></div>
                    <h3>まだ曲が取り込まれていません</h3>
                    <p>
                        端末内の音楽ファイル（M4A / MP3 / WAV / FLAC / AAC）を読み込んで、通信なしでいつでも再生できます。
                    </p>
                    <div class="empty-actions">
                        <button id="btn-empty-import" class="btn-block-primary" type="button">
                            <span data-ico="plus-circle" data-size="16"></span>
                            <span>音楽ファイルを取り込む</span>
                        </button>
                        <button id="btn-empty-guide" class="btn-block-secondary" type="button">
                            <span data-ico="smartphone" data-size="16" style="color:var(--brand-400);"></span>
                            <span>PCのiTunesから転送する方法</span>
                        </button>
                    </div>
                </div>

                <!-- 曲リスト -->
                <div id="song-list" class="song-list"></div>
            </section>

            <!-- ビュー2: プレイリスト -->
            <section id="view-playlists" class="view-section hidden">
                <div id="playlist-overview">
                    <div class="section-toolbar">
                        <h2 class="section-heading">マイプレイリスト</h2>
                        <button id="btn-open-create-pl" class="btn-install" type="button">
                            <span data-ico="plus" data-size="14"></span>
                            <span>新規作成</span>
                        </button>
                    </div>
                    <div id="playlist-grid" class="playlist-grid"></div>

                    <!-- アルバム自動プレイリスト（代表1曲表示 → クリックで全曲表示） -->
                    <div id="album-playlists-section" class="album-section-divider hidden">
                        <div class="section-toolbar">
                            <div class="section-title-group">
                                <h2 class="section-heading">アルバムプレイリスト</h2>
                                <span id="album-playlist-count-badge" class="count-badge">0件</span>
                            </div>
                        </div>
                        <div id="album-playlist-list" class="song-list"></div>
                    </div>
                </div>

                <div id="playlist-detail" class="hidden">
                    <button id="btn-back-playlists" class="back-link" type="button">
                        <span data-ico="arrow-left" data-size="16"></span>
                        <span>プレイリスト一覧に戻る</span>
                    </button>
                    <div class="playlist-detail-header">
                        <div style="min-width:0;flex:1;">
                            <h3 id="detail-playlist-name" class="truncate" style="margin:0;font-size:16px;font-weight:700;">プレイリスト名</h3>
                            <p id="detail-playlist-count" style="margin:3px 0 0;font-size:12px;color:var(--slate-400);">0曲</p>
                        </div>
                        <div style="display:flex;align-items:center;gap:6px;flex-shrink:0;">
                            <button id="btn-delete-playlist" class="btn-icon-surface" style="background:rgba(244,63,94,0.12);color:var(--rose-400);" type="button" title="プレイリストを削除" aria-label="プレイリストを削除">
                                <span data-ico="trash-2" data-size="16"></span>
                            </button>
                            <button id="btn-play-playlist" class="btn-primary-sm" type="button">
                                <span data-ico="play-fill" data-size="14"></span>
                                <span>再生</span>
                            </button>
                        </div>
                    </div>
                    <div id="playlist-song-list" class="song-list"></div>
                </div>
            </section>

            <!-- ビュー3: 管理・設定 -->
            <section id="view-settings" class="view-section hidden">
                <h2 class="section-heading" style="margin-bottom:10px;">データ管理・オフライン設定</h2>

                <div class="settings-card">
                    <div class="settings-card-head">
                        <div class="settings-icon-box" data-ico="hard-drive" data-size="20"></div>
                        <div style="min-width:0;">
                            <div style="font-size:13px;font-weight:700;">端末内ローカルデータベース</div>
                            <div style="font-size:11px;color:var(--slate-400);margin-top:2px;">IndexedDBに音声とメタデータを分離して高速保存</div>
                        </div>
                    </div>

                    <div class="stats-box">
                        <div class="stat-row">
                            <span style="color:var(--slate-400);">保存曲数</span>
                            <span id="stat-total-songs" style="font-weight:700;">0 曲</span>
                        </div>
                        <div class="stat-row">
                            <span style="color:var(--slate-400);">プレイリスト数</span>
                            <span id="stat-total-playlists" style="font-weight:700;">0 件</span>
                        </div>
                        <div class="stat-row">
                            <span style="color:var(--slate-400);">アプリ使用容量（概算）</span>
                            <span id="stat-app-size" style="font-weight:700;color:var(--brand-400);">0 MB</span>
                        </div>
                        <div class="stat-row">
                            <span style="color:var(--slate-400);">端末の空き容量目安</span>
                            <span id="stat-quota-free" style="font-weight:600;color:var(--slate-300);">計算中...</span>
                        </div>
                    </div>

                    <button id="btn-open-clear-all" class="btn-danger-outline" type="button">
                        <span data-ico="trash-2" data-size="16"></span>
                        <span>すべての保存データを削除して初期化</span>
                    </button>
                </div>

                <div class="settings-card">
                    <div style="display:flex;align-items:center;gap:6px;font-size:13px;font-weight:700;margin-bottom:10px;">
                        <span data-ico="smartphone" data-size="16" style="color:var(--brand-400);"></span>
                        <span>便利な使い方ガイド</span>
                    </div>

                    <button id="btn-settings-guide" class="guide-item-btn" type="button">
                        <div style="min-width:0;">
                            <div class="truncate" style="font-size:12px;font-weight:700;color:var(--slate-100);">PCのiTunesからスマホへ曲を入れる方法</div>
                            <div class="truncate" style="font-size:10.5px;color:var(--slate-400);margin-top:2px;">USBケーブル / Googleドライブ / Quick Share / AirDrop</div>
                        </div>
                        <span data-ico="chevron-right" data-size="16" style="color:var(--slate-400);"></span>
                    </button>

                    <div class="guide-tip-box">
                        <div style="font-weight:700;color:var(--brand-400);margin-bottom:4px;display:flex;align-items:center;gap:5px;">
                            <span data-ico="plus-square" data-size="14"></span>
                            <span>完全オフラインで使うコツ</span>
                        </div>
                        <p style="margin:0;color:var(--slate-400);">
                            ・このHTMLファイル自体は外部通信ゼロで動作します。<br>
                            ・<strong>Android (Chrome):</strong> メニュー「⋮」→「ホーム画面に追加」<br>
                            ・<strong>iPhone / iPad (Safari):</strong> 共有ボタン「□↑」→「ホーム画面に追加」<br>
                            ・曲データは端末内（IndexedDB）に保存されるため、機内モードでも再生可能です。
                        </p>
                    </div>
                </div>
            </section>
        </main>

        <!-- ミニプレイヤー -->
        <div id="mini-player" class="mini-player hidden">
            <div class="mini-progress-track">
                <div id="mini-progress-bar" class="mini-progress-fill"></div>
            </div>

            <div id="mini-info-tap" class="mini-info-tap">
                <img id="mini-cover" class="mini-cover" alt="ジャケット">
                <div style="min-width:0;flex:1;">
                    <div id="mini-title" class="line-clamp-2" style="font-size:12.5px;font-weight:700;color:#fff;line-height:1.25;">曲を選択してください</div>
                    <div id="mini-artist" class="truncate" style="font-size:11px;color:var(--slate-400);margin-top:2px;">アーティスト不明</div>
                </div>
            </div>

            <div class="mini-controls">
                <button id="btn-mini-play" class="btn-mini-play" type="button" aria-label="再生または一時停止"></button>
                <button id="btn-mini-next" class="btn-mini-next" type="button" aria-label="次の曲">
                    <span data-ico="skip-forward" data-size="17"></span>
                </button>
            </div>
        </div>

        <!-- ボトムナビゲーション -->
        <nav class="bottom-nav">
            <div class="bottom-nav-inner">
                <button id="nav-library" class="nav-tab active" type="button" data-tab="library">
                    <span data-ico="disc" data-size="20"></span>
                    <span>ライブラリ</span>
                </button>
                <button id="nav-playlists" class="nav-tab" type="button" data-tab="playlists">
                    <span data-ico="list-music" data-size="20"></span>
                    <span>プレイリスト</span>
                </button>
                <button id="nav-settings" class="nav-tab" type="button" data-tab="settings">
                    <span data-ico="settings" data-size="20"></span>
                    <span>管理・設定</span>
                </button>
            </div>
        </nav>

        <!-- フルスクリーンプレイヤー -->
        <div id="full-player" class="player-sheet closed">
            <div>
                <div class="sheet-handle"></div>
                <div class="full-top-bar">
                    <button id="btn-close-full" class="btn-circle-ghost" type="button" aria-label="プレイヤーを閉じる">
                        <span data-ico="chevron-down" data-size="24"></span>
                    </button>
                    <div style="text-align:center;min-width:0;flex:1;">
                        <span style="font-size:10px;letter-spacing:0.12em;color:var(--brand-400);font-weight:700;display:block;">NOW PLAYING</span>
                        <div id="full-album-top" class="truncate" style="font-size:12px;color:var(--slate-400);margin-top:2px;">オフラインライブラリ</div>
                    </div>
                    <button id="btn-full-add-pl" class="btn-circle-ghost" type="button" title="プレイリストに追加" aria-label="プレイリストに追加">
                        <span data-ico="list-plus" data-size="20"></span>
                    </button>
                </div>
            </div>

            <div class="full-art-stage">
                <div class="full-art-frame">
                    <img id="full-cover" alt="アルバムアート">
                </div>
            </div>

            <div class="full-controls-panel">
                <div class="full-track-info">
                    <h2 id="full-title" class="full-title line-clamp-2">曲名</h2>
                    <div class="full-artist-row">
                        <p id="full-artist" class="full-artist truncate">アーティスト名</p>
                        <span id="full-format-badge" class="format-badge">M4A</span>
                    </div>
                </div>

                <div>
                    <input type="range" id="seek-bar" min="0" max="100" value="0" step="0.1" aria-label="再生位置">
                    <div class="time-row tabular-nums">
                        <span id="current-time">0:00</span>
                        <span id="total-duration">0:00</span>
                    </div>
                </div>

                <div class="transport-row">
                    <button id="btn-shuffle" class="btn-mode" type="button" title="シャッフル" aria-label="シャッフル">
                        <span data-ico="shuffle" data-size="20"></span>
                        <span class="mode-dot"></span>
                    </button>

                    <button id="btn-prev" class="btn-skip" type="button" aria-label="前の曲">
                        <span data-ico="skip-back-fill" data-size="24"></span>
                    </button>

                    <button id="btn-full-play" class="btn-play-main" type="button" aria-label="再生または一時停止"></button>

                    <button id="btn-next" class="btn-skip" type="button" aria-label="次の曲">
                        <span data-ico="skip-forward-fill" data-size="24"></span>
                    </button>

                    <button id="btn-repeat" class="btn-mode" type="button" title="リピート" aria-label="リピート">
                        <span id="repeat-icon-wrap"></span>
                        <span class="mode-dot"></span>
                    </button>
                </div>

                <div class="volume-row" id="volume-row">
                    <button id="btn-mute" type="button" style="color:var(--slate-400);width:24px;height:24px;" aria-label="ミュート切り替え"></button>
                    <input type="range" id="volume-bar" min="0" max="1" step="0.02" value="1" aria-label="音量">
                    <span data-ico="volume-2" data-size="16"></span>
                </div>
            </div>
        </div>

    </div><!-- /#app-shell -->

    <!-- モーダル1: 音楽ファイル取り込み -->
    <div id="modal-import" class="modal-backdrop hidden" data-modal="modal-import">
        <div class="modal-card">
            <div class="modal-header">
                <h3 class="modal-title">
                    <span data-ico="folder-plus" data-size="18" style="color:var(--brand-400);"></span>
                    <span>音楽ファイルの取り込み</span>
                </h3>
                <button class="btn-close-modal" type="button" data-close="modal-import" aria-label="閉じる">
                    <span data-ico="x" data-size="16"></span>
                </button>
            </div>

            <p style="margin:0;font-size:11.5px;color:var(--slate-400);line-height:1.6;">
                音楽ファイル（<strong>M4A / AAC / MP3 / WAV / FLAC / OGG</strong>）を選択してください。ID3/M4Aタグとジャケット画像を自動解析して端末内に保存します。
            </p>

            <input type="file" id="file-input-multi" multiple accept="audio/*,video/mp4,.m4a,.mp3,.wav,.flac,.aac,.ogg,.opus,.webm" class="hidden">
            <input type="file" id="file-input-any" multiple class="hidden">
            <input type="file" id="file-input-folder" webkitdirectory directory multiple class="hidden">

            <div style="display:flex;flex-direction:column;gap:8px;">
                <button id="btn-pick-files" class="import-option-btn import-option-primary" type="button">
                    <div class="import-icon-box" style="background:var(--brand-500);color:var(--surface-950);" data-ico="file-audio" data-size="20"></div>
                    <div style="min-width:0;">
                        <div class="truncate" style="font-size:13px;font-weight:700;color:#fff;">音楽ファイルを選択（複数可）</div>
                        <div class="truncate" style="font-size:11px;color:var(--slate-300);margin-top:2px;">「Music」や「ダウンロード」から選択</div>
                    </div>
                </button>

                <button id="btn-pick-folder" class="import-option-btn import-option-secondary" type="button">
                    <div class="import-icon-box" style="background:rgba(99,102,241,0.2);color:var(--indigo-400);" data-ico="folder-open" data-size="20"></div>
                    <div style="min-width:0;">
                        <div class="truncate" style="font-size:13px;font-weight:700;color:#fff;">フォルダごと一括読み込み</div>
                        <div class="truncate" style="font-size:11px;color:var(--slate-400);margin-top:2px;">iTunes Mediaフォルダ等を丸ごと追加</div>
                    </div>
                </button>

                <button id="btn-pick-any" class="import-option-btn import-option-secondary" type="button" style="padding:10px 13px;">
                    <div class="import-icon-box" style="width:34px;height:34px;background:rgba(148,163,184,0.12);color:var(--slate-300);" data-ico="file-search" data-size="17"></div>
                    <div style="min-width:0;">
                        <div class="truncate" style="font-size:12px;font-weight:600;color:var(--slate-200);">M4A等が選べない場合（すべてのファイル）</div>
                        <div class="truncate" style="font-size:10.5px;color:var(--slate-400);margin-top:1px;">スマホで曲がグレーアウトする時に使用</div>
                    </div>
                </button>
            </div>

            <div id="modal-drop-zone" class="drop-zone">
                PCの場合はここに音楽ファイルをドラッグ＆ドロップでも追加できます
            </div>

            <div id="import-progress-box" class="progress-box hidden">
                <div style="display:flex;justify-content:space-between;gap:8px;font-size:11.5px;">
                    <span id="import-status-text" class="truncate" style="color:var(--brand-400);font-weight:600;">解析中...</span>
                    <span id="import-count-text" class="tabular-nums" style="color:var(--slate-400);flex-shrink:0;">0 / 0</span>
                </div>
                <div class="progress-bar-bg">
                    <div id="import-progress-bar" class="progress-bar-fill"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- モーダル2: 転送ガイド -->
    <div id="modal-guide" class="modal-backdrop hidden" data-modal="modal-guide">
        <div class="modal-card">
            <div class="modal-header" style="padding-bottom:10px;border-bottom:1px solid var(--slate-800);">
                <h3 class="modal-title">
                    <span data-ico="laptop" data-size="18" style="color:var(--brand-400);"></span>
                    <span class="truncate">PCのiTunesから転送する手順</span>
                </h3>
                <button class="btn-close-modal" type="button" data-close="modal-guide" aria-label="閉じる">
                    <span data-ico="x" data-size="16"></span>
                </button>
            </div>

            <div class="modal-scroll-body">
                <div class="guide-box" style="background:var(--surface-950);">
                    <div style="font-weight:700;color:var(--brand-400);margin-bottom:4px;">事前準備：PC内のiTunes音楽ファイルの場所</div>
                    iTunes（またはApple Musicアプリ）の曲を右クリック → <strong>「エクスプローラーで表示 / Finderで表示」</strong> を押すと、実際のファイル（<code>.m4a</code> / <code>.mp3</code>）があるフォルダが開きます。
                </div>

                <div class="guide-box">
                    <div style="display:flex;align-items:center;gap:6px;font-weight:700;color:#fff;font-size:12px;">
                        <span class="badge-tag" style="background:var(--brand-500);color:var(--surface-950);">おすすめ</span>
                        <span>方法1：USBケーブルで直接コピー</span>
                    </div>
                    <ol>
                        <li>PCとスマホをUSBケーブルで接続します。</li>
                        <li>Androidの場合：通知からUSBの用途を<strong>「ファイル転送（MTP）」</strong>にします。</li>
                        <li>スマホの <strong>「Music」または「Download」</strong> に音楽フォルダをコピーします。</li>
                        <li>このアプリの<strong>「追加」</strong>から取り込めば完了です。</li>
                    </ol>
                </div>

                <div class="guide-box">
                    <div style="display:flex;align-items:center;gap:6px;font-weight:700;color:#fff;font-size:12px;">
                        <span class="badge-tag" style="background:rgba(52,211,153,0.18);color:var(--emerald-400);">ケーブル不要</span>
                        <span>方法2：Googleドライブ / iCloud経由</span>
                    </div>
                    <ol>
                        <li>PCからクラウドドライブに音楽ファイルをアップロードします。</li>
                        <li>スマホ側で端末内にダウンロードします。</li>
                        <li>このアプリの<strong>「追加」</strong>から選択して取り込みます。</li>
                    </ol>
                </div>

                <div class="guide-box">
                    <div style="display:flex;align-items:center;gap:6px;font-weight:700;color:#fff;font-size:12px;">
                        <span class="badge-tag" style="background:rgba(99,102,241,0.22);color:var(--indigo-400);">Wi-Fi転送</span>
                        <span>方法3：Quick Share / AirDrop</span>
                    </div>
                    <p style="margin:6px 0 0;">Windowsからは<strong>「Quick Share」</strong>、Macからは<strong>「AirDrop」</strong>で同じWi-Fi内のスマホへ高速に送信できます。</p>
                </div>
            </div>

            <button class="btn-block-primary" type="button" data-close="modal-guide">理解しました</button>
        </div>
    </div>

    <!-- モーダル3: 新規プレイリスト作成 -->
    <div id="modal-create-playlist" class="modal-backdrop center hidden" data-modal="modal-create-playlist">
        <div class="modal-card sm">
            <h3 class="modal-title">新しいプレイリストを作成</h3>
            <input type="text" id="new-playlist-name" class="text-input" placeholder="例：通勤用、お気に入り、作業用BGM" maxlength="60">
            <div class="modal-btn-row">
                <button class="btn-modal-cancel" type="button" data-close="modal-create-playlist">キャンセル</button>
                <button id="btn-create-pl-submit" class="btn-modal-confirm" type="button">作成する</button>
            </div>
        </div>
    </div>

    <!-- モーダル4: 曲をプレイリストに追加 -->
    <div id="modal-add-to-playlist" class="modal-backdrop hidden" data-modal="modal-add-to-playlist">
        <div class="modal-card sm">
            <div class="modal-header">
                <h3 class="modal-title">プレイリストに追加</h3>
                <button class="btn-close-modal" type="button" data-close="modal-add-to-playlist" aria-label="閉じる">
                    <span data-ico="x" data-size="16"></span>
                </button>
            </div>
            <div id="target-song-label" class="line-clamp-2" style="font-size:12px;color:var(--brand-400);font-weight:600;"></div>
            <div id="select-playlist-list" class="modal-scroll-body" style="max-height:220px;"></div>
            <button id="btn-create-pl-from-add" class="btn-block-secondary" style="color:var(--brand-400);" type="button">
                <span data-ico="plus" data-size="16"></span>
                <span>新しいプレイリストを作成して追加</span>
            </button>
        </div>
    </div>

    <!-- モーダル5: 1曲削除確認 -->
    <div id="modal-confirm-delete-song" class="modal-backdrop center hidden" data-modal="modal-confirm-delete-song">
        <div class="modal-card sm">
            <h3 class="modal-title" style="color:var(--rose-400);">
                <span data-ico="trash-2" data-size="18"></span>
                <span>この曲を削除しますか？</span>
            </h3>
            <div style="background:var(--surface-950);border:1px solid var(--slate-800);border-radius:12px;padding:10px;">
                <div id="delete-song-title-preview" class="line-clamp-2" style="font-size:13px;font-weight:700;"></div>
                <div id="delete-song-artist-preview" class="truncate" style="font-size:11px;color:var(--slate-400);margin-top:3px;"></div>
            </div>
            <p style="margin:0;font-size:11.5px;color:var(--slate-400);line-height:1.55;">
                アプリ内の保存データとプレイリストから削除されます。（端末本体の元ファイルは消えません）
            </p>
            <div class="modal-btn-row">
                <button class="btn-modal-cancel" type="button" data-close="modal-confirm-delete-song">キャンセル</button>
                <button id="btn-confirm-delete-song" class="btn-modal-danger" type="button">削除する</button>
            </div>
        </div>
    </div>

    <!-- モーダル6: プレイリスト削除確認 -->
    <div id="modal-confirm-delete-playlist" class="modal-backdrop center hidden" data-modal="modal-confirm-delete-playlist">
        <div class="modal-card sm">
            <h3 class="modal-title" style="color:var(--rose-400);">
                <span data-ico="trash-2" data-size="18"></span>
                <span>プレイリストを削除しますか？</span>
            </h3>
            <p id="delete-playlist-name-preview" style="margin:0;font-size:12.5px;color:var(--slate-200);line-height:1.55;"></p>
            <p style="margin:0;font-size:11.5px;color:var(--slate-400);">
                ※プレイリストのみ削除され、ライブラリ内の曲本体は残ります。
            </p>
            <div class="modal-btn-row">
                <button class="btn-modal-cancel" type="button" data-close="modal-confirm-delete-playlist">キャンセル</button>
                <button id="btn-confirm-delete-playlist" class="btn-modal-danger" type="button">削除する</button>
            </div>
        </div>
    </div>

    <!-- モーダル7: 全データ初期化確認 -->
    <div id="modal-confirm-clear" class="modal-backdrop center hidden" data-modal="modal-confirm-clear">
        <div class="modal-card sm">
            <h3 class="modal-title" style="color:var(--rose-400);">
                <span data-ico="alert-triangle" data-size="18"></span>
                <span>全データを削除しますか？</span>
            </h3>
            <p style="margin:0;font-size:12px;color:var(--slate-300);line-height:1.6;">
                アプリ内に保存されたすべての音楽データとプレイリストが削除されます。（端末本体の元ファイルは消えません）
            </p>
            <div class="modal-btn-row">
                <button class="btn-modal-cancel" type="button" data-close="modal-confirm-clear">キャンセル</button>
                <button id="btn-confirm-clear-all" class="btn-modal-danger" type="button">すべて削除</button>
            </div>
        </div>
    </div>

    <!-- トースト通知 -->
    <div id="toast" class="toast" role="status" aria-live="polite">
        <span id="toast-icon-wrap" style="color:var(--brand-400);display:flex;"></span>
        <span id="toast-message" class="truncate"></span>
    </div>

    <!-- グローバルドラッグオーバー -->
    <div id="drag-overlay" class="drag-overlay hidden">
        <div class="drag-overlay-box">
            <div data-ico="folder-plus" data-size="40" style="margin-bottom:10px;"></div>
            <div style="font-size:15px;font-weight:700;">ここにドロップして曲を取り込む</div>
            <div style="font-size:12px;color:var(--slate-300);margin-top:4px;">M4A / MP3 / WAV / FLAC / AAC 対応</div>
        </div>
    </div>

    <!-- オーディオ要素 -->
    <audio id="audio-player" preload="metadata" playsinline></audio>

    <script>
    (() => {
        'use strict';

        /* ==========================================
           1. インライン SVG アイコン（CDN不要・差し替えバグゼロ）
           ========================================== */
        const ICONS = {
            'headphones': '<path d="M3 14h3a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-7a9 9 0 0 1 18 0v7a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3"/>',
            'download': '<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/>',
            'help-circle': '<circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/>',
            'folder-plus': '<path d="M12 10v6"/><path d="M9 13h6"/><path d="M20 20a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.9a2 2 0 0 1-1.69-.9L9.6 3.9A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13a2 2 0 0 0 2 2Z"/>',
            'search': '<circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>',
            'x-circle': '<circle cx="12" cy="12" r="10"/><line x1="15" y1="9" x2="9" y2="15"/><line x1="9" y1="9" x2="15" y2="15"/>',
            'x': '<line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>',
            'shuffle': '<polyline points="16 3 21 3 21 8"/><line x1="4" y1="20" x2="21" y2="3"/><polyline points="21 16 21 21 16 21"/><line x1="15" y1="15" x2="21" y2="21"/><line x1="4" y1="4" x2="9" y2="9"/>',
            'music': '<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>',
            'plus-circle': '<circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/>',
            'plus': '<line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>',
            'plus-square': '<rect x="3" y="3" width="18" height="18" rx="2"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/>',
            'smartphone': '<rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><line x1="12" y1="18" x2="12.01" y2="18"/>',
            'arrow-left': '<line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/>',
            'trash-2': '<polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/><line x1="10" y1="11" x2="10" y2="17"/><line x1="14" y1="11" x2="14" y2="17"/>',
            'play': '<polygon points="6 3 20 12 6 21 6 3"/>',
            'play-fill': '<polygon points="6 3 20 12 6 21 6 3" fill="currentColor" stroke="none"/>',
            'pause-fill': '<rect x="6" y="4" width="4" height="16" rx="1" fill="currentColor" stroke="none"/><rect x="14" y="4" width="4" height="16" rx="1" fill="currentColor" stroke="none"/>',
            'skip-forward': '<polygon points="5 4 15 12 5 20 5 4"/><line x1="19" y1="5" x2="19" y2="19"/>',
            'skip-forward-fill': '<polygon points="5 4 15 12 5 20 5 4" fill="currentColor"/><line x1="19" y1="5" x2="19" y2="19"/>',
            'skip-back-fill': '<polygon points="19 20 9 12 19 4 19 20" fill="currentColor"/><line x1="5" y1="19" x2="5" y2="5"/>',
            'repeat': '<polyline points="17 1 21 5 17 9"/><path d="M3 11V9a4 4 0 0 1 4-4h14"/><polyline points="7 23 3 19 7 15"/><path d="M21 13v2a4 4 0 0 1-4 4H3"/>',
            'repeat-1': '<polyline points="17 1 21 5 17 9"/><path d="M3 11V9a4 4 0 0 1 4-4h14"/><polyline points="7 23 3 19 7 15"/><path d="M21 13v2a4 4 0 0 1-4 4H3"/><path d="M11 10h1v4"/>',
            'disc': '<circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="3"/>',
            'list-music': '<path d="M21 15V6"/><path d="M18.5 18a2.5 2.5 0 1 0 0-5 2.5 2.5 0 0 0 0 5Z"/><path d="M12 12H3"/><path d="M16 6H3"/><path d="M12 18H3"/>',
            'list-plus': '<path d="M11 12H3"/><path d="M16 6H3"/><path d="M16 18H3"/><path d="M18 9v6"/><path d="M21 12h-6"/>',
            'settings': '<circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1Z"/>',
            'hard-drive': '<line x1="22" y1="12" x2="2" y2="12"/><path d="M5.45 5.11 2 12v6a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2v-6l-3.45-6.89A2 2 0 0 0 16.76 4H7.24a2 2 0 0 0-1.79 1.11z"/><line x1="6" y1="16" x2="6.01" y2="16"/><line x1="10" y1="16" x2="10.01" y2="16"/>',
            'chevron-right': '<polyline points="9 18 15 12 9 6"/>',
            'chevron-down': '<polyline points="6 9 12 15 18 9"/>',
            'layers': '<polygon points="12 2 2 7 12 12 22 7 12 2"/><polyline points="2 17 12 22 22 17"/><polyline points="2 12 12 17 22 12"/>',
            'volume-1': '<polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/>',
            'volume-2': '<polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/>',
            'volume-x': '<polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/>',
            'file-audio': '<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><path d="M10 18a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M11.5 16.5V12l3.5-.8"/>',
            'file-search': '<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><circle cx="11.5" cy="14.5" r="2.5"/><path d="M13.3 16.3 15 18"/>',
            'folder-open': '<path d="m6 14 1.5-2.9A2 2 0 0 1 9.24 10H20a2 2 0 0 1 1.94 2.5l-1.54 6a2 2 0 0 1-1.95 1.5H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h3.9a2 2 0 0 1 1.69.9l.81 1.2a2 2 0 0 0 1.67.9H18a2 2 0 0 1 2 2v2"/>',
            'laptop': '<rect x="3" y="4" width="18" height="12" rx="2"/><line x1="2" y1="20" x2="22" y2="20"/>',
            'alert-triangle': '<path d="M10.29 3.86 1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/>',
            'alert-circle': '<circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>',
            'check-circle': '<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>'
        };

        function svgIcon(name, size = 18) {
            const inner = ICONS[name] || ICONS['music'];
            return `<svg class="ico" width="${size}" height="${size}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${inner}</svg>`;
        }

        function hydrateStaticIcons() {
            document.getElementById('logo-icon').innerHTML = svgIcon('headphones', 18);
            document.querySelectorAll('[data-ico]').forEach(el => {
                const name = el.getAttribute('data-ico');
                const size = parseInt(el.getAttribute('data-size') || '18', 10);
                el.innerHTML = svgIcon(name, size);
            });
        }

        // オフライン対応デフォルトジャケット（データURI）
        const DEFAULT_COVER = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(
            `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 300">
                <defs>
                    <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#1e293b"/>
                        <stop offset="100%" stop-color="#0f172a"/>
                    </linearGradient>
                </defs>
                <rect width="300" height="300" fill="url(#g)"/>
                <circle cx="150" cy="150" r="76" fill="none" stroke="#38bdf8" stroke-opacity="0.18" stroke-width="10"/>
                <path d="M132 192V112l64-12v78" fill="none" stroke="#38bdf8" stroke-width="12" stroke-linecap="round" stroke-linejoin="round"/>
                <circle cx="116" cy="192" r="18" fill="#38bdf8"/>
                <circle cx="180" cy="178" r="18" fill="#38bdf8"/>
            </svg>`
        );

        /* ==========================================
           2. PWA Manifest セットアップ（安全な範囲のみ）
           ========================================== */
        function initPWA() {
            const svgAppIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="112" fill="#0ea5e9"/><path d="M128 288v-32c0-70.7 57.3-128 128-128s128 57.3 128 128v32" fill="none" stroke="#ffffff" stroke-width="36" stroke-linecap="round"/><rect x="112" y="256" width="56" height="112" rx="28" fill="#ffffff"/><rect x="344" y="256" width="56" height="112" rx="28" fill="#ffffff"/></svg>`;
            const iconUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgAppIcon);

            const appleIcon = document.createElement('link');
            appleIcon.rel = 'apple-touch-icon';
            appleIcon.href = iconUrl;
            document.head.appendChild(appleIcon);

            if (location.protocol === 'https:' || location.protocol === 'http:') {
                try {
                    const manifest = {
                        name: 'SoundPocket - オフライン音楽プレイヤー',
                        short_name: 'SoundPocket',
                        description: '音楽ファイルを端末に保存してオフライン再生できるプレイヤー',
                        start_url: location.href,
                        display: 'standalone',
                        background_color: '#020617',
                        theme_color: '#0f172a',
                        orientation: 'portrait',
                        icons: [
                            { src: iconUrl, sizes: '192x192', type: 'image/svg+xml', purpose: 'any maskable' },
                            { src: iconUrl, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }
                        ]
                    };
                    const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
                    const manifestLink = document.createElement('link');
                    manifestLink.rel = 'manifest';
                    manifestLink.href = URL.createObjectURL(manifestBlob);
                    document.head.appendChild(manifestLink);
                } catch (_) {}
            }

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

        /* ==========================================
           3. IndexedDB（メタデータと音声バイナリを分離して省メモリ＆高速化）
           ========================================== */
        const DB_NAME = 'SoundPocketDB';
        const DB_VERSION = 2;
        let db = null;

        function initDB() {
            return new Promise((resolve, reject) => {
                const req = indexedDB.open(DB_NAME, DB_VERSION);
                req.onupgradeneeded = (event) => {
                    const database = event.target.result;
                    if (!database.objectStoreNames.contains('songs')) {
                        const songStore = database.createObjectStore('songs', { keyPath: 'id' });
                        songStore.createIndex('title', 'title', { unique: false });
                        songStore.createIndex('artist', 'artist', { unique: false });
                        songStore.createIndex('addedAt', 'addedAt', { unique: false });
                    }
                    if (!database.objectStoreNames.contains('audioData')) {
                        database.createObjectStore('audioData', { keyPath: 'id' });
                    }
                    if (!database.objectStoreNames.contains('playlists')) {
                        database.createObjectStore('playlists', { keyPath: 'id' });
                    }
                };
                req.onsuccess = (event) => {
                    db = event.target.result;
                    resolve(db);
                };
                req.onerror = (event) => reject(event.target.error);
            });
        }

        function dbPut(storeName, item) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readwrite');
                const req = tx.objectStore(storeName).put(item);
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        function dbGet(storeName, id) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readonly');
                const req = tx.objectStore(storeName).get(id);
                req.onsuccess = () => resolve(req.result || null);
                req.onerror = () => reject(req.error);
            });
        }

        function dbGetAll(storeName) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readonly');
                const req = tx.objectStore(storeName).getAll();
                req.onsuccess = () => resolve(req.result || []);
                req.onerror = () => reject(req.error);
            });
        }

        function dbDelete(storeName, id) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(storeName, 'readwrite');
                const req = tx.objectStore(storeName).delete(id);
                req.onsuccess = () => resolve();
                req.onerror = () => reject(req.error);
            });
        }

        function dbSaveSongWithAudio(metaRecord, audioRecord) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(['songs', 'audioData'], 'readwrite');
                tx.objectStore('songs').put(metaRecord);
                tx.objectStore('audioData').put(audioRecord);
                tx.oncomplete = () => resolve();
                tx.onerror = () => reject(tx.error);
            });
        }

        function dbDeleteSongWithAudio(songId) {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(['songs', 'audioData'], 'readwrite');
                tx.objectStore('songs').delete(songId);
                tx.objectStore('audioData').delete(songId);
                tx.oncomplete = () => resolve();
                tx.onerror = () => reject(tx.error);
            });
        }

        function dbClearAll() {
            return new Promise((resolve, reject) => {
                const tx = db.transaction(['songs', 'audioData', 'playlists'], 'readwrite');
                tx.objectStore('songs').clear();
                tx.objectStore('audioData').clear();
                tx.objectStore('playlists').clear();
                tx.oncomplete = () => resolve();
                tx.onerror = () => reject(tx.error);
            });
        }

        // 旧バージョン(v1)で songs ストアに blob が入っていた場合、バックグラウンドで audioData へ移行
        async function migrateLegacyBlobsIfNeeded() {
            const rawSongs = await dbGetAll('songs');
            for (const s of rawSongs) {
                if (s.blob) {
                    try {
                        const buf = await s.blob.arrayBuffer();
                        const mime = s.mimeType || s.blob.type || guessMimeType(s.format || '');
                        const cleanMeta = { ...s };
                        delete cleanMeta.blob;
                        cleanMeta.mimeType = mime;
                        await dbSaveSongWithAudio(cleanMeta, { id: s.id, data: buf, mimeType: mime });
                    } catch (_) {}
                }
            }
        }

        /* ==========================================
           4. アプリ状態
           ========================================== */
        const state = {
            songs: [],
            playlists: [],
            queue: [],
            currentIndex: -1,
            currentSongId: null,
            isPlaying: false,
            isShuffle: false,
            repeatMode: 'none', // 'none' | 'all' | 'one'
            activeTab: 'library',
            activePlaylistId: null,
            libraryMode: 'albums', // 'albums' | 'all'
            expandedAlbums: new Set(),
            expandedPlAlbums: new Set(),
            searchQuery: '',
            sortBy: 'addedDesc',
            currentObjectUrl: null,
            playRequestId: 0,
            isSeeking: false,
            songIdForPlaylistModal: null,
            pendingSongToAutoAdd: null,
            songIdToDelete: null,
            lastVolume: 1
        };

        const audio = document.getElementById('audio-player');
        let audioUnlocked = false;
        const SILENT_WAV = 'data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEARKwAAIhYAQACABAAAABkYXRhAgAAAAEA';

        function unlockAudioForMobile() {
            if (audioUnlocked) return;
            audioUnlocked = true;
            try {
                if (!audio.src) {
                    audio.src = SILENT_WAV;
                }
                const p = audio.play();
                if (p && typeof p.catch === 'function') {
                    p.catch(() => { audioUnlocked = false; });
                }
            } catch (_) {
                audioUnlocked = false;
            }
        }

        /* ==========================================
           5. 内蔵メタデータパーサー（MP3 ID3v2 & M4A/MP4 iTunesタグ・外部CDN不要）
           ========================================== */
        const MIME_BY_EXT = {
            m4a: 'audio/mp4',
            mp4: 'audio/mp4',
            aac: 'audio/aac',
            mp3: 'audio/mpeg',
            wav: 'audio/wav',
            flac: 'audio/flac',
            ogg: 'audio/ogg',
            oga: 'audio/ogg',
            opus: 'audio/opus',
            webm: 'audio/webm',
            weba: 'audio/webm'
        };

        function getExtension(filename) {
            const parts = (filename || '').split('.');
            return parts.length > 1 ? parts.pop().toLowerCase() : '';
        }

        function guessMimeType(ext, fileType = '') {
            if (fileType && fileType.startsWith('audio/') && fileType !== 'audio/x-m4a') {
                return fileType;
            }
            return MIME_BY_EXT[ext.toLowerCase()] || fileType || 'audio/mpeg';
        }

        function isSupportedAudioFile(file) {
            if (!file) return false;
            const ext = getExtension(file.name);
            if (MIME_BY_EXT[ext]) return true;
            if (file.type && (file.type.startsWith('audio/') || file.type === 'video/mp4')) return true;
            return false;
        }

        function decodeTextBytes(bytes, encodingByte) {
            try {
                if (encodingByte === 1 || encodingByte === 2) {
                    // UTF-16
                    let enc = 'utf-16be';
                    let slice = bytes;
                    if (bytes.length >= 2) {
                        if (bytes[0] === 0xFF && bytes[1] === 0xFE) {
                            enc = 'utf-16le';
                            slice = bytes.subarray(2);
                        } else if (bytes[0] === 0xFE && bytes[1] === 0xFF) {
                            enc = 'utf-16be';
                            slice = bytes.subarray(2);
                        }
                    }
                    return new TextDecoder(enc).decode(slice).replace(/\0+$/g, '').trim();
                }
                if (encodingByte === 3) {
                    return new TextDecoder('utf-8').decode(bytes).replace(/\0+$/g, '').trim();
                }
                // encodingByte === 0 (ISO-8859-1 or Japanese Shift_JIS legacy tags)
                const utf8Str = new TextDecoder('utf-8', { fatal: false }).decode(bytes);
                if (!utf8Str.includes('\uFFFD')) {
                    return utf8Str.replace(/\0+$/g, '').trim();
                }
                try {
                    return new TextDecoder('shift_jis').decode(bytes).replace(/\0+$/g, '').trim();
                } catch (_) {
                    return new TextDecoder('iso-8859-1').decode(bytes).replace(/\0+$/g, '').trim();
                }
            } catch (_) {
                return '';
            }
        }

        function readSynchsafe(view, offset) {
            return ((view.getUint8(offset) & 0x7f) << 21) |
                   ((view.getUint8(offset + 1) & 0x7f) << 14) |
                   ((view.getUint8(offset + 2) & 0x7f) << 7) |
                   (view.getUint8(offset + 3) & 0x7f);
        }

        function parseID3v2(buffer) {
            const result = { title: '', artist: '', album: '', trackNumber: 0, pictureBlob: null };
            if (buffer.byteLength < 10) return result;
            const view = new DataView(buffer);
            if (view.getUint8(0) !== 0x49 || view.getUint8(1) !== 0x44 || view.getUint8(2) !== 0x33) {
                return result; // Not "ID3"
            }
            const version = view.getUint8(3);
            const flags = view.getUint8(5);
            const tagSize = readSynchsafe(view, 6);
            const end = Math.min(10 + tagSize, buffer.byteLength);
            let offset = 10;

            // Extended header skip (v2.3 / v2.4)
            if ((flags & 0x40) && offset + 4 <= end) {
                const extSize = version === 4 ? readSynchsafe(view, offset) : view.getUint32(offset);
                offset += (version === 4 ? extSize : 4 + extSize);
            }

            const bytes = new Uint8Array(buffer);

            while (offset < end) {
                if (bytes[offset] === 0) break; // Padding

                let frameId = '';
                let frameSize = 0;
                let headerLen = 0;

                if (version === 2) {
                    if (offset + 6 > end) break;
                    frameId = String.fromCharCode(bytes[offset], bytes[offset + 1], bytes[offset + 2]);
                    frameSize = (bytes[offset + 3] << 16) | (bytes[offset + 4] << 8) | bytes[offset + 5];
                    headerLen = 6;
                } else {
                    if (offset + 10 > end) break;
                    frameId = String.fromCharCode(bytes[offset], bytes[offset + 1], bytes[offset + 2], bytes[offset + 3]);
                    frameSize = version === 4 ? readSynchsafe(view, offset + 4) : view.getUint32(offset + 4);
                    headerLen = 10;
                }

                if (frameSize <= 0 || offset + headerLen + frameSize > end) break;

                const dataStart = offset + headerLen;
                const frameData = bytes.subarray(dataStart, dataStart + frameSize);

                if (frameId === 'TIT2' || frameId === 'TT2') {
                    result.title = decodeTextBytes(frameData.subarray(1), frameData[0]);
                } else if (frameId === 'TPE1' || frameId === 'TP1') {
                    result.artist = decodeTextBytes(frameData.subarray(1), frameData[0]);
                } else if (frameId === 'TALB' || frameId === 'TAL') {
                    result.album = decodeTextBytes(frameData.subarray(1), frameData[0]);
                } else if (frameId === 'TRCK' || frameId === 'TRK') {
                    const trkStr = decodeTextBytes(frameData.subarray(1), frameData[0]);
                    const trkNum = parseInt(trkStr.split('/')[0], 10);
                    if (!isNaN(trkNum) && trkNum > 0) result.trackNumber = trkNum;
                } else if ((frameId === 'APIC' || frameId === 'PIC') && !result.pictureBlob) {
                    try {
                        const enc = frameData[0];
                        let p = 1;
                        let mime = 'image/jpeg';
                        if (frameId === 'APIC') {
                            let mimeEnd = p;
                            while (mimeEnd < frameData.length && frameData[mimeEnd] !== 0) mimeEnd++;
                            mime = new TextDecoder('ascii').decode(frameData.subarray(p, mimeEnd)) || 'image/jpeg';
                            if (mime === 'JPG' || mime === 'image/jpg') mime = 'image/jpeg';
                            p = mimeEnd + 1;
                        } else {
                            const fmt = String.fromCharCode(frameData[1], frameData[2], frameData[3]).toUpperCase();
                            mime = fmt === 'PNG' ? 'image/png' : 'image/jpeg';
                            p = 4;
                        }
                        p += 1; // picture type byte
                        // description null-terminated
                        if (enc === 1 || enc === 2) {
                            while (p + 1 < frameData.length && !(frameData[p] === 0 && frameData[p + 1] === 0)) p += 2;
                            p += 2;
                        } else {
                            while (p < frameData.length && frameData[p] !== 0) p++;
                            p += 1;
                        }
                        if (p < frameData.length) {
                            result.pictureBlob = new Blob([frameData.subarray(p)], { type: mime });
                        }
                    } catch (_) {}
                }

                offset += headerLen + frameSize;
            }

            return result;
        }

        function parseMP4Tags(buffer) {
            const result = { title: '', artist: '', album: '', trackNumber: 0, pictureBlob: null };
            const view = new DataView(buffer);
            const bytes = new Uint8Array(buffer);
            const len = buffer.byteLength;

            function readAtomName(pos) {
                return String.fromCharCode(bytes[pos], bytes[pos + 1], bytes[pos + 2], bytes[pos + 3]);
            }

            function scan(start, end, depth) {
                if (depth > 8) return;
                let pos = start;
                while (pos + 8 <= end) {
                    let size = view.getUint32(pos);
                    const name = readAtomName(pos + 4);
                    let headerSize = 8;

                    if (size === 1 && pos + 16 <= end) {
                        // 64-bit extended size (treat within safe JS integer)
                        const hi = view.getUint32(pos + 8);
                        const lo = view.getUint32(pos + 12);
                        size = hi * 0x100000000 + lo;
                        headerSize = 16;
                    } else if (size === 0) {
                        size = end - pos;
                    }

                    if (size < headerSize || pos + size > end) break;

                    const contentStart = pos + headerSize;
                    const contentEnd = pos + size;

                    if (name === 'moov' || name === 'udta' || name === 'ilst') {
                        scan(contentStart, contentEnd, depth + 1);
                    } else if (name === 'meta') {
                        // 'meta' is a FullBox with 4 bytes version+flags
                        if (contentStart + 4 < contentEnd) {
                            scan(contentStart + 4, contentEnd, depth + 1);
                        }
                    } else if (name === '\u00a9nam' || name === '\u00a9ART' || name === '\u00a9alb' || name === 'trkn' || name === 'covr') {
                        // Inside ilst item -> find 'data' atom
                        let p = contentStart;
                        while (p + 8 <= contentEnd) {
                            const subSize = view.getUint32(p);
                            const subName = readAtomName(p + 4);
                            if (subSize < 8 || p + subSize > contentEnd) break;
                            if (subName === 'data' && subSize > 16) {
                                const dataType = view.getUint32(p + 8);
                                const payload = bytes.subarray(p + 16, p + subSize);
                                if (name === '\u00a9nam' && !result.title) {
                                    result.title = new TextDecoder('utf-8').decode(payload).trim();
                                } else if (name === '\u00a9ART' && !result.artist) {
                                    result.artist = new TextDecoder('utf-8').decode(payload).trim();
                                } else if (name === '\u00a9alb' && !result.album) {
                                    result.album = new TextDecoder('utf-8').decode(payload).trim();
                                } else if (name === 'trkn' && !result.trackNumber && payload.length >= 4) {
                                    result.trackNumber = (payload[2] << 8) | payload[3];
                                } else if (name === 'covr' && !result.pictureBlob) {
                                    const mime = dataType === 14 ? 'image/png' : 'image/jpeg';
                                    result.pictureBlob = new Blob([payload], { type: mime });
                                }
                            }
                            p += subSize;
                        }
                    }

                    pos += size;
                }
            }

            try {
                scan(0, len, 0);
            } catch (_) {}
            return result;
        }

        // アートワーク画像を最大360px JPEGにリサイズしてDB容量とメモリを大幅節約
        function resizeArtworkBlob(blob) {
            return new Promise((resolve) => {
                if (!blob) return resolve(null);
                const timer = setTimeout(() => resolve(null), 3500);
                const url = URL.createObjectURL(blob);
                const img = new Image();
                img.onload = () => {
                    clearTimeout(timer);
                    try {
                        const maxDim = 360;
                        let w = img.naturalWidth || maxDim;
                        let h = img.naturalHeight || maxDim;
                        if (w > maxDim || h > maxDim) {
                            const scale = maxDim / Math.max(w, h);
                            w = Math.round(w * scale);
                            h = Math.round(h * scale);
                        }
                        const canvas = document.createElement('canvas');
                        canvas.width = w;
                        canvas.height = h;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, w, h);
                        const dataUrl = canvas.toDataURL('image/jpeg', 0.82);
                        URL.revokeObjectURL(url);
                        resolve(dataUrl);
                    } catch (_) {
                        URL.revokeObjectURL(url);
                        resolve(null);
                    }
                };
                img.onerror = () => {
                    clearTimeout(timer);
                    URL.revokeObjectURL(url);
                    resolve(null);
                };
                img.src = url;
            });
        }

        async function extractMetadataFromBuffer(buffer, ext) {
            let parsed = { title: '', artist: '', album: '', pictureBlob: null };
            try {
                if (ext === 'm4a' || ext === 'mp4' || ext === 'aac') {
                    parsed = parseMP4Tags(buffer);
                } else {
                    parsed = parseID3v2(buffer);
                    if (!parsed.title && !parsed.artist && !parsed.pictureBlob) {
                        const mp4Try = parseMP4Tags(buffer);
                        if (mp4Try.title || mp4Try.artist || mp4Try.pictureBlob) {
                            parsed = mp4Try;
                        }
                    }
                }
            } catch (_) {}

            const cover = parsed.pictureBlob ? await resizeArtworkBlob(parsed.pictureBlob) : null;
            return {
                title: parsed.title || '',
                artist: parsed.artist || '',
                album: parsed.album || '',
                trackNumber: parsed.trackNumber || 0,
                cover
            };
        }

        function getAudioDurationFromBlob(blob) {
            return new Promise((resolve) => {
                const tempAudio = document.createElement('audio');
                const url = URL.createObjectURL(blob);
                let settled = false;

                const finish = (dur) => {
                    if (settled) return;
                    settled = true;
                    clearTimeout(timer);
                    tempAudio.onloadedmetadata = null;
                    tempAudio.onerror = null;
                    tempAudio.removeAttribute('src');
                    URL.revokeObjectURL(url);
                    resolve(isFinite(dur) && dur > 0 ? dur : 0);
                };

                const timer = setTimeout(() => finish(0), 4000);
                tempAudio.preload = 'metadata';
                tempAudio.onloadedmetadata = () => finish(tempAudio.duration);
                tempAudio.onerror = () => finish(0);
                tempAudio.src = url;
            });
        }

        /* ==========================================
           6. ファイルインポート処理
           ========================================== */
        let isImporting = false;

        async function handleFilesSelected(fileList) {
            if (isImporting) {
                showToast('現在取り込み処理中です...', 'alert-circle');
                return;
            }
            const files = Array.from(fileList || []).filter(isSupportedAudioFile);
            if (files.length === 0) {
                showToast('対応する音楽ファイル（M4A, MP3等）が見つかりませんでした', 'alert-circle');
                return;
            }

            isImporting = true;
            openModal('modal-import');
            const progressBox = document.getElementById('import-progress-box');
            const progressBar = document.getElementById('import-progress-bar');
            const statusText = document.getElementById('import-status-text');
            const countText = document.getElementById('import-count-text');

            progressBox.classList.remove('hidden');

            // 重複チェック用の既存ファイルキーセット
            const existingKeys = new Set(
                state.songs.map(s => `${s.fileName || ''}::${s.size || 0}`)
            );

            let addedCount = 0;
            let skippedCount = 0;
            let failedCount = 0;

            for (let i = 0; i < files.length; i++) {
                const file = files[i];
                const pct = Math.round(((i + 1) / files.length) * 100);
                countText.textContent = `${i + 1} / ${files.length}`;
                progressBar.style.width = `${pct}%`;
                statusText.textContent = `取り込み中: ${file.name}`;

                const dupKey = `${file.name}::${file.size}`;
                if (existingKeys.has(dupKey)) {
                    skippedCount++;
                    continue;
                }

                try {
                    const ext = getExtension(file.name);
                    const mimeType = guessMimeType(ext, file.type);
                    const arrayBuffer = await file.arrayBuffer();
                    const audioBlob = new Blob([arrayBuffer], { type: mimeType });

                    const [tags, duration] = await Promise.all([
                        extractMetadataFromBuffer(arrayBuffer, ext),
                        getAudioDurationFromBlob(audioBlob)
                    ]);

                    const fallbackTitle = file.name.replace(/\.[^/.]+$/, '');
                    // フォルダ一括取り込み時、タグにアルバム名がなければ親フォルダ名をアルバム名として使う
                    let folderAlbum = '';
                    if (file.webkitRelativePath) {
                        const relParts = file.webkitRelativePath.split('/').filter(Boolean);
                        if (relParts.length >= 2) {
                            folderAlbum = relParts[relParts.length - 2];
                        }
                    }
                    const songId = `song_${Date.now()}_${Math.random().toString(36).slice(2, 9)}`;

                    const metaRecord = {
                        id: songId,
                        title: tags.title || fallbackTitle,
                        artist: tags.artist || '不明なアーティスト',
                        album: tags.album || folderAlbum || 'オフラインライブラリ',
                        trackNumber: tags.trackNumber || 0,
                        cover: tags.cover || null,
                        duration,
                        format: (ext || 'AUDIO').toUpperCase(),
                        mimeType,
                        fileName: file.name,
                        size: file.size,
                        addedAt: Date.now() + i
                    };

                    await dbSaveSongWithAudio(metaRecord, {
                        id: songId,
                        data: arrayBuffer,
                        mimeType
                    });

                    existingKeys.add(dupKey);
                    addedCount++;
                } catch (err) {
                    console.error('Import failed:', file.name, err);
                    failedCount++;
                }
            }

            isImporting = false;
            await reloadData();
            progressBox.classList.add('hidden');
            progressBar.style.width = '0%';
            closeModal('modal-import');

            if (addedCount > 0 && skippedCount > 0) {
                showToast(`${addedCount}曲を追加（${skippedCount}曲は重複スキップ）`);
            } else if (addedCount > 0) {
                showToast(`${addedCount}曲をオフラインライブラリに保存しました`);
            } else if (skippedCount > 0) {
                showToast(`選択した${skippedCount}曲はすでに登録済みです`, 'alert-circle');
            } else if (failedCount > 0) {
                showToast('ファイルの保存に失敗しました（空き容量を確認してください）', 'alert-circle');
            }
        }

        /* ==========================================
           7. 再生エンジン & Media Session API
           ========================================== */
        async function playSongById(songId, customQueue = null) {
            const song = state.songs.find(s => s.id === songId);
            if (!song) return;

            // iOS Safari 対策: 非同期DB読み込みの前に同期スタック内でaudio要素をアンロック
            unlockAudioForMobile();

            if (customQueue) {
                state.queue = [...customQueue];
            } else if (state.queue.length === 0 || !state.queue.includes(songId)) {
                state.queue = getFilteredSortedSongs().map(s => s.id);
            }

            state.currentIndex = state.queue.indexOf(songId);
            state.currentSongId = songId;
            const reqId = ++state.playRequestId;

            // 先にUIを更新して即座に反応させる
            document.getElementById('mini-player').classList.remove('hidden');
            updatePlayerTrackInfo(song);
            syncActiveRowStyles();

            try {
                const audioRec = await dbGet('audioData', songId);
                if (reqId !== state.playRequestId) return; // スキップ競合を破棄

                let blob = null;
                if (audioRec && audioRec.data) {
                    blob = new Blob([audioRec.data], { type: audioRec.mimeType || song.mimeType || 'audio/mpeg' });
                } else if (song.blob) {
                    blob = song.blob;
                }

                if (!blob) {
                    showToast('音声データが見つかりませんでした', 'alert-circle');
                    state.isPlaying = false;
                    updatePlayPauseIcons();
                    return;
                }

                if (state.currentObjectUrl) {
                    URL.revokeObjectURL(state.currentObjectUrl);
                }

                const objectUrl = URL.createObjectURL(blob);
                state.currentObjectUrl = objectUrl;
                audio.src = objectUrl;
                audio.load();

                await audio.play();
                if (reqId !== state.playRequestId) return;

                state.isPlaying = true;
                updatePlayPauseIcons();
                syncActiveRowStyles();
                updateMediaSession(song);
            } catch (err) {
                if (reqId !== state.playRequestId) return;
                if (err && err.name === 'AbortError') return;
                console.error('Playback error:', err);
                state.isPlaying = false;
                updatePlayPauseIcons();
                syncActiveRowStyles();
                showToast('この音声ファイルを再生できませんでした', 'alert-circle');
            }
        }

        async function togglePlayPause() {
            if (!state.currentSongId) {
                const list = getFilteredSortedSongs();
                if (list.length > 0) {
                    playSongById(list[0].id, list.map(s => s.id));
                } else {
                    showToast('再生できる曲がありません', 'alert-circle');
                }
                return;
            }

            if (audio.paused) {
                try {
                    await audio.play();
                    state.isPlaying = true;
                } catch (err) {
                    console.error('Resume error:', err);
                    state.isPlaying = false;
                    showToast('再生を再開できませんでした', 'alert-circle');
                }
            } else {
                audio.pause();
                state.isPlaying = false;
            }
            updatePlayPauseIcons();
            syncActiveRowStyles();
            updateMediaPlaybackState();
        }

        function playNext(autoAdvance = false) {
            if (state.queue.length === 0) return;

            if (autoAdvance && state.repeatMode === 'one') {
                audio.currentTime = 0;
                audio.play().catch(() => {});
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
                        updatePlayPauseIcons();
                        syncActiveRowStyles();
                        updateMediaPlaybackState();
                        return;
                    }
                }
            }
            playSongById(state.queue[nextIndex]);
        }

        function playPrev() {
            if (state.queue.length === 0) return;
            if (audio.currentTime > 3) {
                audio.currentTime = 0;
                return;
            }
            let prevIndex = state.currentIndex - 1;
            if (prevIndex < 0) prevIndex = state.queue.length - 1;
            playSongById(state.queue[prevIndex]);
        }

        function playAllSongs(shuffle = false) {
            const list = getFilteredSortedSongs();
            if (list.length === 0) {
                showToast('曲がまだ登録されていません', 'alert-circle');
                return;
            }
            state.isShuffle = shuffle;
            updateShuffleRepeatUI();
            const ids = list.map(s => s.id);
            const startId = shuffle ? ids[Math.floor(Math.random() * ids.length)] : ids[0];
            playSongById(startId, ids);
        }

        function toggleShuffle() {
            state.isShuffle = !state.isShuffle;
            updateShuffleRepeatUI();
            showToast(state.isShuffle ? 'シャッフル：オン' : 'シャッフル：オフ');
        }

        function toggleRepeat() {
            const modes = ['none', 'all', 'one'];
            state.repeatMode = modes[(modes.indexOf(state.repeatMode) + 1) % modes.length];
            updateShuffleRepeatUI();
            const labels = { none: 'リピート：オフ', all: '全曲リピート', one: '1曲リピート' };
            showToast(labels[state.repeatMode]);
        }

        function updateMediaSession(song) {
            if (!('mediaSession' in navigator)) return;
            try {
                const artwork = [];
                if (song.cover && song.cover.startsWith('data:image/')) {
                    const m = song.cover.match(/^data:(image\/[a-zA-Z0-9.+-]+);/);
                    artwork.push({ src: song.cover, sizes: '360x360', type: m ? m[1] : 'image/jpeg' });
                }
                navigator.mediaSession.metadata = new MediaMetadata({
                    title: song.title,
                    artist: song.artist,
                    album: song.album,
                    artwork
                });
                navigator.mediaSession.setActionHandler('play', () => {
                    audio.play().catch(() => {});
                });
                navigator.mediaSession.setActionHandler('pause', () => {
                    audio.pause();
                });
                navigator.mediaSession.setActionHandler('previoustrack', () => playPrev());
                navigator.mediaSession.setActionHandler('nexttrack', () => playNext(false));
                navigator.mediaSession.setActionHandler('seekto', (details) => {
                    if (details.seekTime !== undefined && isFinite(audio.duration)) {
                        audio.currentTime = Math.min(Math.max(0, details.seekTime), audio.duration);
                    }
                });
                updateMediaPlaybackState();
            } catch (_) {}
        }

        function updateMediaPlaybackState() {
            if (!('mediaSession' in navigator)) return;
            try {
                navigator.mediaSession.playbackState = state.isPlaying ? 'playing' : 'paused';
                if (navigator.mediaSession.setPositionState && isFinite(audio.duration) && audio.duration > 0) {
                    navigator.mediaSession.setPositionState({
                        duration: audio.duration,
                        playbackRate: audio.playbackRate || 1,
                        position: Math.min(audio.currentTime || 0, audio.duration)
                    });
                }
            } catch (_) {}
        }

        // Audioイベント
        audio.addEventListener('timeupdate', () => {
            if (!isFinite(audio.duration) || audio.duration <= 0) return;
            const pct = (audio.currentTime / audio.duration) * 100;
            document.getElementById('mini-progress-bar').style.width = `${pct}%`;
            if (!state.isSeeking) {
                document.getElementById('seek-bar').value = pct;
                document.getElementById('current-time').textContent = formatTime(audio.currentTime);
            }
        });

        audio.addEventListener('loadedmetadata', () => {
            const dur = isFinite(audio.duration) ? audio.duration : 0;
            document.getElementById('total-duration').textContent = formatTime(dur);
            updateMediaPlaybackState();
        });

        audio.addEventListener('ended', () => {
            if (!state.currentSongId || audio.src.startsWith('data:audio/wav')) return;
            playNext(true);
        });

        audio.addEventListener('play', () => {
            if (audio.src.startsWith('data:audio/wav')) return;
            state.isPlaying = true;
            updatePlayPauseIcons();
            syncActiveRowStyles();
            updateMediaPlaybackState();
        });

        audio.addEventListener('pause', () => {
            if (audio.src.startsWith('data:audio/wav')) return;
            state.isPlaying = false;
            updatePlayPauseIcons();
            syncActiveRowStyles();
            updateMediaPlaybackState();
        });

        // シークバー（ドラッグ中の競合を完全防止）
        const seekBar = document.getElementById('seek-bar');
        seekBar.addEventListener('pointerdown', () => { state.isSeeking = true; });
        seekBar.addEventListener('touchstart', () => { state.isSeeking = true; }, { passive: true });

        seekBar.addEventListener('input', (e) => {
            state.isSeeking = true;
            if (!isFinite(audio.duration) || audio.duration <= 0) return;
            const previewTime = (parseFloat(e.target.value) / 100) * audio.duration;
            document.getElementById('current-time').textContent = formatTime(previewTime);
        });

        function commitSeek() {
            if (isFinite(audio.duration) && audio.duration > 0) {
                const seekTime = (parseFloat(seekBar.value) / 100) * audio.duration;
                audio.currentTime = seekTime;
                updateMediaPlaybackState();
            }
            state.isSeeking = false;
        }
        seekBar.addEventListener('change', commitSeek);
        seekBar.addEventListener('pointerup', () => { if (state.isSeeking) commitSeek(); });
        seekBar.addEventListener('touchend', () => { if (state.isSeeking) commitSeek(); });

        // 音量制御 & 永続化
        const volumeBar = document.getElementById('volume-bar');
        const btnMute = document.getElementById('btn-mute');

        function updateVolumeIcon() {
            const v = audio.volume;
            const iconName = (audio.muted || v === 0) ? 'volume-x' : 'volume-1';
            btnMute.innerHTML = svgIcon(iconName, 16);
        }

        function initVolume() {
            try {
                const savedVol = localStorage.getItem('soundpocket_volume');
                if (savedVol !== null) {
                    const v = Math.min(1, Math.max(0, parseFloat(savedVol)));
                    if (!isNaN(v)) {
                        audio.volume = v;
                        volumeBar.value = String(v);
                        state.lastVolume = v > 0 ? v : 1;
                    }
                }
            } catch (_) {}
            updateVolumeIcon();
        }

        volumeBar.addEventListener('input', (e) => {
            const v = parseFloat(e.target.value);
            audio.muted = false;
            audio.volume = v;
            if (v > 0) state.lastVolume = v;
            try { localStorage.setItem('soundpocket_volume', String(v)); } catch (_) {}
            updateVolumeIcon();
        });

        btnMute.addEventListener('click', () => {
            if (audio.muted || audio.volume === 0) {
                audio.muted = false;
                audio.volume = state.lastVolume || 1;
                volumeBar.value = String(audio.volume);
            } else {
                state.lastVolume = audio.volume;
                audio.muted = true;
                volumeBar.value = '0';
            }
            updateVolumeIcon();
        });

        /* ==========================================
           8. UI更新＆レンダリング（DOM差分最小化）
           ========================================== */
        function updatePlayerTrackInfo(song) {
            const cover = song.cover || DEFAULT_COVER;
            document.getElementById('mini-cover').src = cover;
            document.getElementById('mini-title').textContent = song.title;
            document.getElementById('mini-artist').textContent = song.artist;

            document.getElementById('full-cover').src = cover;
            document.getElementById('full-title').textContent = song.title;
            document.getElementById('full-artist').textContent = song.artist;
            document.getElementById('full-album-top').textContent = song.album || 'オフラインライブラリ';
            document.getElementById('full-format-badge').textContent = song.format || 'AUDIO';
            document.getElementById('total-duration').textContent = formatTime(song.duration || 0);
            document.getElementById('current-time').textContent = '0:00';
            document.getElementById('seek-bar').value = '0';
            document.getElementById('mini-progress-bar').style.width = '0%';
            updatePlayPauseIcons();
        }

        function updatePlayPauseIcons() {
            const iconName = state.isPlaying ? 'pause-fill' : 'play-fill';
            document.getElementById('btn-mini-play').innerHTML = svgIcon(iconName, 17);
            document.getElementById('btn-full-play').innerHTML = svgIcon(iconName, 28);
        }

        function updateShuffleRepeatUI() {
            document.getElementById('btn-shuffle').classList.toggle('active', state.isShuffle);

            const btnRepeat = document.getElementById('btn-repeat');
            const repeatWrap = document.getElementById('repeat-icon-wrap');
            btnRepeat.classList.toggle('active', state.repeatMode !== 'none');
            repeatWrap.innerHTML = svgIcon(state.repeatMode === 'one' ? 'repeat-1' : 'repeat', 20);
        }

        // 再生中ハイライト＆イコライザーのみをクラス切替で高速更新（DOM再生成なし）
        function syncActiveRowStyles() {
            document.querySelectorAll('.song-item[data-song-id]').forEach(row => {
                const isCurrent = row.getAttribute('data-song-id') === state.currentSongId;
                row.classList.toggle('active', isCurrent);
                row.classList.toggle('playing', isCurrent && state.isPlaying);
            });
            document.querySelectorAll('.album-group[data-album-key]').forEach(groupEl => {
                const key = groupEl.getAttribute('data-album-key');
                const currentSong = state.songs.find(s => s.id === state.currentSongId);
                const currentAlbum = currentSong ? ((currentSong.album && currentSong.album.trim()) || 'オフラインライブラリ') : null;
                groupEl.classList.toggle('has-playing', Boolean(currentAlbum && currentAlbum === key));
            });
        }

        function getFilteredSortedSongs(sourceSongs = state.songs) {
            const q = state.searchQuery.trim().toLowerCase();
            let list = q
                ? sourceSongs.filter(s =>
                    (s.title || '').toLowerCase().includes(q) ||
                    (s.artist || '').toLowerCase().includes(q) ||
                    (s.album || '').toLowerCase().includes(q)
                )
                : [...sourceSongs];

            if (state.sortBy === 'titleAsc') {
                list.sort((a, b) => (a.title || '').localeCompare(b.title || '', 'ja'));
            } else if (state.sortBy === 'artistAsc') {
                list.sort((a, b) => (a.artist || '').localeCompare(b.artist || '', 'ja'));
            } else {
                list.sort((a, b) => (b.addedAt || 0) - (a.addedAt || 0));
            }
            return list;
        }

        function buildSongRowHtml(song, mode = 'library', trackIndex = null, albumKey = null) {
            const isCurrent = song.id === state.currentSongId;
            const activeCls = isCurrent ? (state.isPlaying ? ' active playing' : ' active') : '';
            const cover = song.cover || DEFAULT_COVER;
            const actionButtons = mode === 'playlist'
                ? `<button class="btn-row-action danger" type="button" data-action="remove-from-pl" data-id="${escapeAttr(song.id)}" title="プレイリストから外す" aria-label="プレイリストから外す">${svgIcon('x', 16)}</button>`
                : `<button class="btn-row-action" type="button" data-action="add-to-pl" data-id="${escapeAttr(song.id)}" title="プレイリストに追加" aria-label="プレイリストに追加">${svgIcon('list-plus', 16)}</button>
                   <button class="btn-row-action danger" type="button" data-action="delete-song" data-id="${escapeAttr(song.id)}" title="曲を削除" aria-label="曲を削除">${svgIcon('trash-2', 16)}</button>`;

            const albumAttr = albumKey !== null ? ` data-album-key="${escapeAttr(albumKey)}"` : '';
            const trackNumHtml = trackIndex !== null ? `<span class="track-num tabular-nums">${trackIndex}</span>` : '';

            return `
                <div class="song-item${activeCls}" data-song-id="${escapeAttr(song.id)}">
                    <div class="song-main-tap" data-action="play" data-id="${escapeAttr(song.id)}"${albumAttr}>
                        ${trackNumHtml}
                        <div class="song-thumb">
                            <img src="${cover}" alt="" loading="lazy">
                            <div class="eq-overlay">
                                <span class="eq-bar eq-bar-1"></span>
                                <span class="eq-bar eq-bar-2"></span>
                                <span class="eq-bar eq-bar-3"></span>
                            </div>
                        </div>
                        <div class="song-meta">
                            <div class="song-title line-clamp-2">${escapeHtml(song.title)}</div>
                            <div class="song-sub">
                                <span class="truncate">${escapeHtml(song.artist)}</span>
                                <span style="color:var(--slate-600);flex-shrink:0;">•</span>
                                <span class="tabular-nums" style="flex-shrink:0;">${formatTime(song.duration)}</span>
                            </div>
                        </div>
                    </div>
                    <div class="song-actions">${actionButtons}</div>
                </div>
            `;
        }

        function groupSongsByAlbum(songs) {
            const map = new Map();
            for (const s of songs) {
                const key = (s.album && s.album.trim()) ? s.album.trim() : 'オフラインライブラリ';
                if (!map.has(key)) {
                    map.set(key, {
                        key,
                        name: key,
                        songs: [],
                        latestAdded: 0,
                        cover: null,
                        artists: new Set()
                    });
                }
                const g = map.get(key);
                g.songs.push(s);
                if ((s.addedAt || 0) > g.latestAdded) g.latestAdded = s.addedAt || 0;
                if (!g.cover && s.cover) g.cover = s.cover;
                if (s.artist) g.artists.add(s.artist);
            }

            const groups = Array.from(map.values()).map(g => {
                // アルバム内はトラック番号順 → 曲名順
                g.songs.sort((a, b) => {
                    const ta = a.trackNumber || 999999;
                    const tb = b.trackNumber || 999999;
                    if (ta !== tb) return ta - tb;
                    return (a.title || '').localeCompare(b.title || '', 'ja');
                });
                const artistList = Array.from(g.artists);
                g.artistLabel = artistList.length === 1 ? artistList[0] : (artistList.length > 1 ? `${artistList[0]} ほか` : '不明なアーティスト');
                return g;
            });

            if (state.sortBy === 'titleAsc') {
                groups.sort((a, b) => a.name.localeCompare(b.name, 'ja'));
            } else if (state.sortBy === 'artistAsc') {
                groups.sort((a, b) => a.artistLabel.localeCompare(b.artistLabel, 'ja'));
            } else {
                groups.sort((a, b) => b.latestAdded - a.latestAdded);
            }
            return groups;
        }

        function buildAlbumGroupHtml(group, isExpanded, forceCollapseSingle = false) {
            if (!forceCollapseSingle && group.songs.length === 1) {
                return buildSongRowHtml(group.songs[0], 'library');
            }

            const firstSong = group.songs[0];
            const cover = group.cover || firstSong.cover || DEFAULT_COVER;
            const hasPlaying = group.songs.some(s => s.id === state.currentSongId);
            const otherCount = group.songs.length - 1;
            const previewTrackText = otherCount > 0
                ? `${firstSong.title} ほか${otherCount}曲`
                : firstSong.title;

            const tracksHtml = isExpanded
                ? `<div class="album-tracks">
                        ${group.songs.map((song, idx) => buildSongRowHtml(song, 'library', song.trackNumber || (idx + 1), group.key)).join('')}
                   </div>`
                : '';

            return `
                <div class="album-group${isExpanded ? ' expanded' : ''}${hasPlaying ? ' has-playing' : ''}" data-album-key="${escapeAttr(group.key)}">
                    <div class="album-header-row" data-action="toggle-album" data-album-key="${escapeAttr(group.key)}">
                        <div class="song-main-tap" style="pointer-events:none;">
                            <div class="album-thumb-wrap">
                                <img src="${cover}" alt="" loading="lazy">
                                <span class="album-count-pill">${group.songs.length}曲</span>
                            </div>
                            <div class="song-meta">
                                <div class="song-title line-clamp-2">${escapeHtml(group.name)}</div>
                                <div class="song-sub">
                                    <span class="truncate">${escapeHtml(group.artistLabel)}</span>
                                    <span style="color:var(--slate-600);flex-shrink:0;">•</span>
                                    <span class="truncate" style="color:var(--slate-500);">${escapeHtml(previewTrackText)}</span>
                                </div>
                            </div>
                        </div>
                        <div class="song-actions">
                            <button class="btn-row-action" type="button" data-action="play-album" data-album-key="${escapeAttr(group.key)}" title="このアルバムを再生" aria-label="このアルバムを再生" style="color:var(--brand-400);">${svgIcon('play-fill', 15)}</button>
                            <span class="album-chevron" aria-hidden="true">${svgIcon('chevron-down', 17)}</span>
                        </div>
                    </div>
                    ${tracksHtml}
                </div>
            `;
        }

        function renderSongList() {
            const container = document.getElementById('song-list');
            const emptyState = document.getElementById('empty-library');
            const countBadge = document.getElementById('song-count-badge');
            const modeBar = document.getElementById('library-mode-bar');

            const filtered = getFilteredSortedSongs();
            countBadge.textContent = `${filtered.length}曲`;

            if (state.songs.length === 0) {
                emptyState.classList.remove('hidden');
                modeBar.classList.add('hidden');
                container.innerHTML = '';
                return;
            }
            emptyState.classList.add('hidden');
            modeBar.classList.remove('hidden');

            document.getElementById('btn-mode-albums').classList.toggle('active', state.libraryMode === 'albums');
            document.getElementById('btn-mode-all').classList.toggle('active', state.libraryMode === 'all');

            if (filtered.length === 0) {
                container.innerHTML = `<div style="text-align:center;padding:40px 12px;font-size:12px;color:var(--slate-500);">「${escapeHtml(state.searchQuery)}」に一致する曲はありません</div>`;
                return;
            }

            if (state.libraryMode === 'albums') {
                const groups = groupSongsByAlbum(filtered);
                const searching = state.searchQuery.trim().length > 0;
                container.innerHTML = groups.map(g => {
                    const isExpanded = searching || state.expandedAlbums.has(g.key);
                    return buildAlbumGroupHtml(g, isExpanded, false);
                }).join('');
            } else {
                container.innerHTML = filtered.map(song => buildSongRowHtml(song, 'library')).join('');
            }
        }

        /* ==========================================
           9. プレイリスト管理
           ========================================== */
        function renderPlaylists() {
            const grid = document.getElementById('playlist-grid');
            if (state.playlists.length === 0) {
                grid.innerHTML = `
                    <div style="grid-column:1 / -1;text-align:center;padding:24px 16px;background:rgba(15,23,42,0.55);border:1px solid var(--slate-800);border-radius:18px;">
                        <p style="margin:0 0 12px;font-size:12px;color:var(--slate-400);">まだマイプレイリストがありません</p>
                        <button class="btn-primary-sm" type="button" data-action="open-create-pl">最初のプレイリストを作成</button>
                    </div>
                `;
                renderAlbumPlaylistsSection();
                return;
            }

            grid.innerHTML = state.playlists.map(pl => {
                const validSongIds = pl.songIds.filter(id => state.songs.some(s => s.id === id));
                const firstSong = state.songs.find(s => s.id === validSongIds[0]);
                const cover = (firstSong && firstSong.cover) ? firstSong.cover : DEFAULT_COVER;
                return `
                    <div class="playlist-card" data-playlist-id="${escapeAttr(pl.id)}">
                        <div class="playlist-cover-wrap">
                            <img src="${cover}" alt="" loading="lazy">
                            <div class="playlist-play-badge">${svgIcon('play-fill', 15)}</div>
                        </div>
                        <div class="playlist-name truncate">${escapeHtml(pl.name)}</div>
                        <div class="playlist-count">${validSongIds.length} 曲</div>
                    </div>
                `;
            }).join('');

            renderAlbumPlaylistsSection();
        }

        function renderAlbumPlaylistsSection() {
            const section = document.getElementById('album-playlists-section');
            const listEl = document.getElementById('album-playlist-list');
            const badge = document.getElementById('album-playlist-count-badge');

            if (state.songs.length === 0) {
                section.classList.add('hidden');
                listEl.innerHTML = '';
                return;
            }

            const groups = groupSongsByAlbum(state.songs);
            section.classList.remove('hidden');
            badge.textContent = `${groups.length}件`;
            listEl.innerHTML = groups.map(g => {
                const isExpanded = state.expandedPlAlbums.has(g.key);
                return buildAlbumGroupHtml(g, isExpanded, true);
            }).join('');
        }

        function openPlaylistDetail(playlistId) {
            state.activePlaylistId = playlistId;
            document.getElementById('playlist-overview').classList.add('hidden');
            document.getElementById('playlist-detail').classList.remove('hidden');
            updateSearchBarVisibility();
            renderPlaylistDetail();
        }

        function closePlaylistDetail() {
            state.activePlaylistId = null;
            document.getElementById('playlist-detail').classList.add('hidden');
            document.getElementById('playlist-overview').classList.remove('hidden');
            updateSearchBarVisibility();
            renderPlaylists();
        }

        function renderPlaylistDetail() {
            const pl = state.playlists.find(p => p.id === state.activePlaylistId);
            if (!pl) {
                closePlaylistDetail();
                return;
            }

            const allSongsInPl = pl.songIds
                .map(id => state.songs.find(s => s.id === id))
                .filter(Boolean);

            const q = state.searchQuery.trim().toLowerCase();
            const songsInPl = q
                ? allSongsInPl.filter(s =>
                    (s.title || '').toLowerCase().includes(q) ||
                    (s.artist || '').toLowerCase().includes(q) ||
                    (s.album || '').toLowerCase().includes(q)
                )
                : allSongsInPl;

            document.getElementById('detail-playlist-name').textContent = pl.name;
            document.getElementById('detail-playlist-count').textContent = `${allSongsInPl.length}曲`;

            const listEl = document.getElementById('playlist-song-list');
            if (allSongsInPl.length === 0) {
                listEl.innerHTML = `<div style="text-align:center;padding:36px 12px;font-size:12px;color:var(--slate-500);line-height:1.6;">まだ曲が追加されていません。<br>ライブラリの「リスト追加」ボタンから曲を追加できます。</div>`;
                return;
            }
            if (songsInPl.length === 0) {
                listEl.innerHTML = `<div style="text-align:center;padding:36px 12px;font-size:12px;color:var(--slate-500);">「${escapeHtml(state.searchQuery)}」に一致する曲はありません</div>`;
                return;
            }

            listEl.innerHTML = songsInPl.map(song => buildSongRowHtml(song, 'playlist')).join('');
        }

        async function createNewPlaylist() {
            const input = document.getElementById('new-playlist-name');
            const name = input.value.trim();
            if (!name) {
                showToast('プレイリスト名を入力してください', 'alert-circle');
                input.focus();
                return;
            }
            const newPl = {
                id: `pl_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
                name,
                songIds: state.pendingSongToAutoAdd ? [state.pendingSongToAutoAdd] : [],
                createdAt: Date.now()
            };
            const autoAdded = Boolean(state.pendingSongToAutoAdd);
            state.pendingSongToAutoAdd = null;

            await dbPut('playlists', newPl);
            input.value = '';
            closeModal('modal-create-playlist');
            await reloadData();
            showToast(autoAdded ? `「${name}」を作成し、曲を追加しました` : `「${name}」を作成しました`);
        }

        function openAddToPlaylistModal(songId) {
            const song = state.songs.find(s => s.id === songId);
            if (!song) return;
            state.songIdForPlaylistModal = songId;
            document.getElementById('target-song-label').textContent = `対象: ${song.title}`;

            const listEl = document.getElementById('select-playlist-list');
            if (state.playlists.length === 0) {
                listEl.innerHTML = `<p style="font-size:12px;color:var(--slate-400);text-align:center;padding:16px 0;margin:0;">プレイリストがありません。下のボタンから作成できます。</p>`;
            } else {
                listEl.innerHTML = state.playlists.map(pl => {
                    const exists = pl.songIds.includes(songId);
                    return `
                        <button class="select-playlist-item" type="button" data-pl-id="${escapeAttr(pl.id)}">
                            <span class="truncate" style="font-size:12.5px;font-weight:700;color:var(--slate-200);">${escapeHtml(pl.name)}</span>
                            <span style="font-size:11px;font-weight:600;flex-shrink:0;color:${exists ? 'var(--emerald-400)' : 'var(--brand-400)'};">${exists ? '追加済み' : '+ 追加'}</span>
                        </button>
                    `;
                }).join('');
            }
            openModal('modal-add-to-playlist');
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

        function requestDeleteCurrentPlaylist() {
            const pl = state.playlists.find(p => p.id === state.activePlaylistId);
            if (!pl) return;
            document.getElementById('delete-playlist-name-preview').textContent = `「${pl.name}」を削除します。よろしいですか？`;
            openModal('modal-confirm-delete-playlist');
        }

        async function confirmDeleteCurrentPlaylist() {
            if (!state.activePlaylistId) return;
            const id = state.activePlaylistId;
            closeModal('modal-confirm-delete-playlist');
            await dbDelete('playlists', id);
            closePlaylistDetail();
            await reloadData();
            showToast('プレイリストを削除しました');
        }

        /* ==========================================
           10. 楽曲削除 & 全データ初期化 & 容量統計
           ========================================== */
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
            await dbDeleteSongWithAudio(songId);

            for (const pl of state.playlists) {
                if (pl.songIds.includes(songId)) {
                    pl.songIds = pl.songIds.filter(id => id !== songId);
                    await dbPut('playlists', pl);
                }
            }

            const wasCurrent = state.currentSongId === songId;
            state.queue = state.queue.filter(id => id !== songId);

            if (wasCurrent) {
                if (state.queue.length > 0) {
                    const nextIdx = Math.min(Math.max(0, state.currentIndex), state.queue.length - 1);
                    await reloadData();
                    playSongById(state.queue[nextIdx], state.queue);
                } else {
                    stopAndResetPlayer();
                    await reloadData();
                }
            } else {
                if (state.currentSongId) {
                    state.currentIndex = state.queue.indexOf(state.currentSongId);
                }
                await reloadData();
            }

            if (state.activePlaylistId) renderPlaylistDetail();
            showToast(`「${deletedSong ? deletedSong.title : '曲'}」を削除しました`);
        }

        function stopAndResetPlayer() {
            audio.pause();
            audio.removeAttribute('src');
            audio.load();
            if (state.currentObjectUrl) {
                URL.revokeObjectURL(state.currentObjectUrl);
                state.currentObjectUrl = null;
            }
            state.isPlaying = false;
            state.currentSongId = null;
            state.currentIndex = -1;
            state.queue = [];
            document.getElementById('mini-player').classList.add('hidden');
            closeFullPlayer();
            updatePlayPauseIcons();
        }

        async function clearAllDatabase() {
            stopAndResetPlayer();
            await dbClearAll();
            closeModal('modal-confirm-clear');
            state.activePlaylistId = null;
            await reloadData();
            showToast('すべてのデータを初期化しました');
        }

        async function updateStorageStats() {
            document.getElementById('stat-total-songs').textContent = `${state.songs.length} 曲`;
            document.getElementById('stat-total-playlists').textContent = `${state.playlists.length} 件`;
            const totalBytes = state.songs.reduce((acc, s) => acc + (s.size || 0), 0);
            document.getElementById('stat-app-size').textContent = formatBytes(totalBytes);

            const quotaEl = document.getElementById('stat-quota-free');
            if (navigator.storage && navigator.storage.estimate) {
                try {
                    const est = await navigator.storage.estimate();
                    const free = Math.max(0, (est.quota || 0) - (est.usage || 0));
                    quotaEl.textContent = formatBytes(free);
                } catch (_) {
                    quotaEl.textContent = '利用可能';
                }
            } else {
                quotaEl.textContent = '利用可能';
            }
        }

        /* ==========================================
           11. ナビゲーション・モーダル・ジェスチャー・ユーティリティ
           ========================================== */
        function updateSearchBarVisibility() {
            const showSearch = state.activeTab === 'library' || (state.activeTab === 'playlists' && Boolean(state.activePlaylistId));
            document.getElementById('search-bar-wrap').classList.toggle('hidden', !showSearch);
        }

        function switchTab(tab) {
            state.activeTab = tab;
            ['library', 'playlists', 'settings'].forEach(t => {
                document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
                document.getElementById(`nav-${t}`).classList.toggle('active', t === tab);
            });
            if (tab === 'playlists') {
                closePlaylistDetail();
            } else if (tab === 'settings') {
                updateStorageStats();
            }
            updateSearchBarVisibility();
        }

        function openFullPlayer() {
            const sheet = document.getElementById('full-player');
            sheet.classList.remove('closed');
            sheet.classList.add('open');
        }

        function closeFullPlayer() {
            const sheet = document.getElementById('full-player');
            sheet.classList.remove('open');
            sheet.classList.add('closed');
        }

        function openModal(id) {
            document.getElementById(id).classList.remove('hidden');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
            if (id === 'modal-create-playlist') {
                state.pendingSongToAutoAdd = null;
            }
        }

        let toastTimer = null;
        function showToast(message, iconName = 'check-circle') {
            const toast = document.getElementById('toast');
            const iconWrap = document.getElementById('toast-icon-wrap');
            iconWrap.innerHTML = svgIcon(iconName, 16);
            iconWrap.style.color = iconName === 'alert-circle' ? 'var(--amber-400)' : 'var(--brand-400)';
            document.getElementById('toast-message').textContent = message;
            toast.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.remove('show'), 2800);
        }

        function updateNetworkStatus() {
            const dot = document.getElementById('network-dot');
            const text = document.getElementById('network-status');
            if (navigator.onLine) {
                dot.classList.remove('offline');
                text.textContent = 'オフライン再生準備OK';
            } else {
                dot.classList.add('offline');
                text.textContent = 'オフラインモード稼働中';
            }
        }

        function formatTime(sec) {
            if (!isFinite(sec) || sec < 0) return '0:00';
            const total = Math.floor(sec);
            const m = Math.floor(total / 60);
            const s = total % 60;
            return `${m}:${s < 10 ? '0' : ''}${s}`;
        }

        function formatBytes(bytes) {
            if (!bytes || bytes <= 0) return '0 MB';
            const units = ['B', 'KB', 'MB', 'GB'];
            const i = Math.min(units.length - 1, Math.floor(Math.log(bytes) / Math.log(1024)));
            return `${(bytes / Math.pow(1024, i)).toFixed(i === 0 ? 0 : 1)} ${units[i]}`;
        }

        function escapeHtml(str) {
            return String(str || '').replace(/[&<>"']/g, m => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[m]));
        }

        function escapeAttr(str) {
            return escapeHtml(str);
        }

        async function reloadData() {
            const [songs, playlists] = await Promise.all([
                dbGetAll('songs'),
                dbGetAll('playlists')
            ]);
            state.songs = songs;
            state.playlists = playlists.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
            renderSongList();
            renderPlaylists();
            if (state.activePlaylistId) renderPlaylistDetail();
            updateStorageStats();
        }

        /* ==========================================
           12. イベントバインディング
           ========================================== */
        function bindEvents() {
            // ヘッダー・各種ボタン
            document.getElementById('btn-open-guide').addEventListener('click', () => openModal('modal-guide'));
            document.getElementById('btn-open-import').addEventListener('click', () => openModal('modal-import'));
            document.getElementById('btn-empty-import').addEventListener('click', () => openModal('modal-import'));
            document.getElementById('btn-empty-guide').addEventListener('click', () => openModal('modal-guide'));
            document.getElementById('btn-settings-guide').addEventListener('click', () => openModal('modal-guide'));
            document.getElementById('btn-open-clear-all').addEventListener('click', () => openModal('modal-confirm-clear'));
            document.getElementById('btn-shuffle-all').addEventListener('click', () => playAllSongs(true));

            // 並び替え & 表示切替（アルバム別 / 全曲）
            document.getElementById('sort-select').addEventListener('change', (e) => {
                state.sortBy = e.target.value;
                renderSongList();
                renderAlbumPlaylistsSection();
            });

            document.getElementById('library-mode-bar').addEventListener('click', (e) => {
                const btn = e.target.closest('[data-lib-mode]');
                if (!btn) return;
                const mode = btn.getAttribute('data-lib-mode');
                if (state.libraryMode !== mode) {
                    state.libraryMode = mode;
                    renderSongList();
                }
            });

            // 検索
            const searchInput = document.getElementById('search-input');
            const clearSearchBtn = document.getElementById('btn-clear-search');
            searchInput.addEventListener('input', (e) => {
                state.searchQuery = e.target.value;
                clearSearchBtn.classList.toggle('hidden', !state.searchQuery);
                if (state.activeTab === 'playlists' && state.activePlaylistId) {
                    renderPlaylistDetail();
                } else {
                    renderSongList();
                }
            });
            clearSearchBtn.addEventListener('click', () => {
                searchInput.value = '';
                state.searchQuery = '';
                clearSearchBtn.classList.add('hidden');
                if (state.activeTab === 'playlists' && state.activePlaylistId) {
                    renderPlaylistDetail();
                } else {
                    renderSongList();
                }
            });

            // ボトムナビ
            document.querySelectorAll('.nav-tab[data-tab]').forEach(btn => {
                btn.addEventListener('click', () => switchTab(btn.getAttribute('data-tab')));
            });

            // ミニプレイヤー & フルスクリーンプレイヤー
            document.getElementById('mini-info-tap').addEventListener('click', openFullPlayer);
            document.getElementById('btn-mini-play').addEventListener('click', togglePlayPause);
            document.getElementById('btn-mini-next').addEventListener('click', () => playNext(false));
            document.getElementById('btn-close-full').addEventListener('click', closeFullPlayer);
            document.getElementById('btn-full-add-pl').addEventListener('click', () => {
                if (state.currentSongId) openAddToPlaylistModal(state.currentSongId);
            });
            document.getElementById('btn-shuffle').addEventListener('click', toggleShuffle);
            document.getElementById('btn-prev').addEventListener('click', playPrev);
            document.getElementById('btn-full-play').addEventListener('click', togglePlayPause);
            document.getElementById('btn-next').addEventListener('click', () => playNext(false));
            document.getElementById('btn-repeat').addEventListener('click', toggleRepeat);

            // フルスクリーンプレイヤーの下スワイプで閉じる
            const fullSheet = document.getElementById('full-player');
            let touchStartY = 0;
            let touchCurrentY = 0;
            let isSwipingSheet = false;

            fullSheet.addEventListener('touchstart', (e) => {
                if (e.target.closest('input[type="range"]')) return;
                touchStartY = e.touches[0].clientY;
                touchCurrentY = touchStartY;
                isSwipingSheet = true;
                fullSheet.style.transition = 'none';
            }, { passive: true });

            fullSheet.addEventListener('touchmove', (e) => {
                if (!isSwipingSheet) return;
                touchCurrentY = e.touches[0].clientY;
                const delta = Math.max(0, touchCurrentY - touchStartY);
                if (delta > 0) {
                    fullSheet.style.transform = `translateY(${delta}px)`;
                }
            }, { passive: true });

            fullSheet.addEventListener('touchend', () => {
                if (!isSwipingSheet) return;
                isSwipingSheet = false;
                fullSheet.style.transition = '';
                const delta = touchCurrentY - touchStartY;
                fullSheet.style.transform = '';
                if (delta > 90) {
                    closeFullPlayer();
                }
            });

            // アルバム・曲リストの共通クリックハンドラ
            function handleAlbumOrSongListClick(e, expandedSet, rerenderFn, useFilteredSongs) {
                const actionEl = e.target.closest('[data-action]');
                if (!actionEl) return;
                const action = actionEl.getAttribute('data-action');
                const songId = actionEl.getAttribute('data-id');
                const albumKey = actionEl.getAttribute('data-album-key');

                if (action === 'toggle-album' && albumKey !== null) {
                    if (expandedSet.has(albumKey)) {
                        expandedSet.delete(albumKey);
                    } else {
                        expandedSet.add(albumKey);
                    }
                    rerenderFn();
                } else if (action === 'play-album' && albumKey !== null) {
                    const source = useFilteredSongs ? getFilteredSortedSongs() : state.songs;
                    const group = groupSongsByAlbum(source).find(g => g.key === albumKey);
                    if (group && group.songs.length > 0) {
                        const queueIds = group.songs.map(s => s.id);
                        playSongById(queueIds[0], queueIds);
                    }
                } else if (action === 'play' && songId) {
                    if (albumKey !== null) {
                        const source = useFilteredSongs ? getFilteredSortedSongs() : state.songs;
                        const group = groupSongsByAlbum(source).find(g => g.key === albumKey);
                        const queueIds = group ? group.songs.map(s => s.id) : getFilteredSortedSongs().map(s => s.id);
                        playSongById(songId, queueIds);
                    } else {
                        const queueIds = getFilteredSortedSongs().map(s => s.id);
                        playSongById(songId, queueIds);
                    }
                } else if (action === 'add-to-pl' && songId) {
                    openAddToPlaylistModal(songId);
                } else if (action === 'delete-song' && songId) {
                    requestDeleteSong(songId);
                }
            }

            // ライブラリ曲リスト（イベント委譲）
            document.getElementById('song-list').addEventListener('click', (e) => {
                handleAlbumOrSongListClick(e, state.expandedAlbums, renderSongList, true);
            });

            // プレイリストタブのアルバムプレイリスト（イベント委譲）
            document.getElementById('album-playlist-list').addEventListener('click', (e) => {
                handleAlbumOrSongListClick(e, state.expandedPlAlbums, renderAlbumPlaylistsSection, false);
            });

            // プレイリスト一覧・詳細（イベント委譲）
            document.getElementById('btn-open-create-pl').addEventListener('click', () => {
                state.pendingSongToAutoAdd = null;
                openModal('modal-create-playlist');
                setTimeout(() => document.getElementById('new-playlist-name').focus(), 50);
            });
            document.getElementById('btn-back-playlists').addEventListener('click', closePlaylistDetail);
            document.getElementById('btn-play-playlist').addEventListener('click', playCurrentPlaylist);
            document.getElementById('btn-delete-playlist').addEventListener('click', requestDeleteCurrentPlaylist);

            document.getElementById('playlist-grid').addEventListener('click', (e) => {
                if (e.target.closest('[data-action="open-create-pl"]')) {
                    openModal('modal-create-playlist');
                    setTimeout(() => document.getElementById('new-playlist-name').focus(), 50);
                    return;
                }
                const card = e.target.closest('.playlist-card[data-playlist-id]');
                if (card) {
                    openPlaylistDetail(card.getAttribute('data-playlist-id'));
                }
            });

            document.getElementById('playlist-song-list').addEventListener('click', (e) => {
                const actionEl = e.target.closest('[data-action]');
                if (!actionEl) return;
                const action = actionEl.getAttribute('data-action');
                const songId = actionEl.getAttribute('data-id');
                const pl = state.playlists.find(p => p.id === state.activePlaylistId);
                if (!pl) return;
                if (action === 'play') {
                    const validIds = pl.songIds.filter(id => state.songs.some(s => s.id === id));
                    playSongById(songId, validIds);
                } else if (action === 'remove-from-pl') {
                    removeSongFromPlaylist(pl.id, songId);
                }
            });

            // プレイリスト作成・追加モーダル
            document.getElementById('btn-create-pl-submit').addEventListener('click', createNewPlaylist);
            document.getElementById('new-playlist-name').addEventListener('keydown', (e) => {
                if (e.key === 'Enter') createNewPlaylist();
            });
            document.getElementById('select-playlist-list').addEventListener('click', (e) => {
                const item = e.target.closest('[data-pl-id]');
                if (!item || !state.songIdForPlaylistModal) return;
                addSongToPlaylist(item.getAttribute('data-pl-id'), state.songIdForPlaylistModal);
            });
            document.getElementById('btn-create-pl-from-add').addEventListener('click', () => {
                state.pendingSongToAutoAdd = state.songIdForPlaylistModal;
                closeModal('modal-add-to-playlist');
                openModal('modal-create-playlist');
                setTimeout(() => document.getElementById('new-playlist-name').focus(), 50);
            });

            // 削除確認モーダル
            document.getElementById('btn-confirm-delete-song').addEventListener('click', confirmDeleteSong);
            document.getElementById('btn-confirm-delete-playlist').addEventListener('click', confirmDeleteCurrentPlaylist);
            document.getElementById('btn-confirm-clear-all').addEventListener('click', clearAllDatabase);

            // ファイルインポート選択
            const inputMulti = document.getElementById('file-input-multi');
            const inputAny = document.getElementById('file-input-any');
            const inputFolder = document.getElementById('file-input-folder');

            document.getElementById('btn-pick-files').addEventListener('click', () => inputMulti.click());
            document.getElementById('btn-pick-any').addEventListener('click', () => inputAny.click());
            document.getElementById('btn-pick-folder').addEventListener('click', () => inputFolder.click());

            [inputMulti, inputAny, inputFolder].forEach(inp => {
                inp.addEventListener('change', (e) => {
                    if (e.target.files && e.target.files.length > 0) {
                        handleFilesSelected(e.target.files);
                    }
                    e.target.value = '';
                });
            });

            // ドラッグ＆ドロップ取り込み
            const dragOverlay = document.getElementById('drag-overlay');
            const modalDropZone = document.getElementById('modal-drop-zone');
            let dragCounter = 0;

            window.addEventListener('dragenter', (e) => {
                if (e.dataTransfer && Array.from(e.dataTransfer.types).includes('Files')) {
                    e.preventDefault();
                    dragCounter++;
                    dragOverlay.classList.remove('hidden');
                }
            });
            window.addEventListener('dragover', (e) => {
                if (e.dataTransfer && Array.from(e.dataTransfer.types).includes('Files')) {
                    e.preventDefault();
                }
            });
            window.addEventListener('dragleave', () => {
                dragCounter = Math.max(0, dragCounter - 1);
                if (dragCounter === 0) dragOverlay.classList.add('hidden');
            });
            window.addEventListener('drop', (e) => {
                e.preventDefault();
                dragCounter = 0;
                dragOverlay.classList.add('hidden');
                modalDropZone.classList.remove('dragover');
                if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length > 0) {
                    handleFilesSelected(e.dataTransfer.files);
                }
            });

            modalDropZone.addEventListener('dragover', (e) => {
                e.preventDefault();
                modalDropZone.classList.add('dragover');
            });
            modalDropZone.addEventListener('dragleave', () => {
                modalDropZone.classList.remove('dragover');
            });

            // モーダル閉じる（×ボタン、背景クリック、Escapeキー）
            document.querySelectorAll('[data-close]').forEach(btn => {
                btn.addEventListener('click', () => closeModal(btn.getAttribute('data-close')));
            });
            document.querySelectorAll('.modal-backdrop').forEach(backdrop => {
                backdrop.addEventListener('click', (e) => {
                    if (e.target === backdrop) {
                        closeModal(backdrop.getAttribute('data-modal'));
                    }
                });
            });
            window.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    document.querySelectorAll('.modal-backdrop:not(.hidden)').forEach(m => {
                        closeModal(m.getAttribute('data-modal'));
                    });
                }
            });

            // ネットワーク状態
            window.addEventListener('online', updateNetworkStatus);
            window.addEventListener('offline', updateNetworkStatus);
        }

        /* ==========================================
           13. 起動処理
           ========================================== */
        window.addEventListener('DOMContentLoaded', async () => {
            hydrateStaticIcons();
            document.getElementById('mini-cover').src = DEFAULT_COVER;
            document.getElementById('full-cover').src = DEFAULT_COVER;
            updatePlayPauseIcons();
            updateShuffleRepeatUI();
            initVolume();
            bindEvents();
            initPWA();
            updateNetworkStatus();
            updateSearchBarVisibility();

            try {
                await initDB();
                await migrateLegacyBlobsIfNeeded();
                await reloadData();
            } catch (err) {
                console.error('DB init error:', err);
                showToast('データベースの初期化に失敗しました', 'alert-circle');
            }
        });
    })();
    </script>
</body>
</html>
