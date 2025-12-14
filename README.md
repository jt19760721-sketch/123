<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>雲端環島步數挑戰賽 - 歷史紀錄版</title>
    
    <!-- 1. 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        sky: { 50: '#f0f9ff', 100: '#e0f2fe', 200: '#bae6fd', 300: '#7dd3fc', 400: '#38bdf8', 500: '#0ea5e9', 600: '#0284c7' },
                        indigo: { 50: '#eef2ff', 100: '#e0e7ff', 500: '#6366f1' },
                        rose: { 50: '#fff1f2', 100: '#ffe4e6', 400: '#fb7185', 500: '#f43f5e' },
                        teal: { 50: '#f0fdfa', 400: '#2dd4bf', 500: '#14b8a6' },
                    },
                    boxShadow: {
                        'soft': '0 4px 20px -2px rgba(186, 230, 253, 0.4)',
                        'inner-soft': 'inset 0 2px 4px 0 rgba(0, 0, 0, 0.05)'
                    }
                }
            }
        }
    </script>
    
    <!-- 2. 引入 React 和 ReactDOM (cdnjs) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.development.min.js" crossorigin></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.development.min.js" crossorigin></script>
    
    <!-- 3. 引入 Babel -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.5/babel.min.js"></script>

    <style>
        body { font-family: 'Microsoft JhengHei', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
        .cursor-grab { cursor: grab; }
        .active\:cursor-grabbing:active { cursor: grabbing; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* 載入畫面樣式 */
        #loading-screen {
            position: fixed; inset: 0; background: #f0f9ff; z-index: 9999;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            transition: opacity 0.5s;
        }
        
        /* 自定義漸層背景 */
        .bg-cloud-pattern {
            background-color: #f0f9ff;
            background-image: 
                radial-gradient(at 0% 0%, hsla(253,16%,7%,0) 0, hsla(253,16%,7%,0) 50%), 
                radial-gradient(at 50% 0%, hsla(225,39%,30%,0) 0, hsla(225,39%,30%,0) 50%), 
                radial-gradient(at 100% 0%, hsla(339,49%,30%,0) 0, hsla(339,49%,30%,0) 50%);
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23bae6fd' fill-opacity='0.15'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
    </style>
</head>
<body class="bg-cloud-pattern text-slate-700">

    <!-- 救援介面 -->
    <div id="loading-screen">
        <div class="text-2xl font-bold text-sky-600 mb-4">正在前往雲端...</div>
        <div class="w-12 h-12 border-4 border-sky-100 border-t-sky-400 rounded-full animate-spin mb-8"></div>
        <div class="bg-white/80 backdrop-blur p-6 rounded-2xl shadow-soft border border-sky-100 text-center max-w-sm">
            <p id="loading-text" class="text-slate-500 mb-4 text-sm">如果畫面卡住超過 3 秒，請點擊下方按鈕</p>
            <button onclick="localStorage.clear(); location.reload();" class="bg-rose-400 hover:bg-rose-500 text-white px-6 py-2 rounded-xl font-bold shadow-md transition-colors flex items-center justify-center gap-2 w-full">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/></svg>
                救命！重置所有資料
            </button>
        </div>
    </div>

    <div id="root"></div>

    <script>
        // 全域錯誤處理：如果 React 崩潰，確保載入畫面消失並顯示錯誤
        window.onerror = function(message, source, lineno, colno, error) {
            const loader = document.getElementById('loading-screen');
            const loadingText = document.getElementById('loading-text');
            if (loader && loadingText) {
                loadingText.innerHTML = `<span style="color:red">發生錯誤: ${message}</span><br>請點擊下方按鈕重置。`;
                // 確保按鈕可見，但不隱藏整個遮罩，這樣使用者才能點擊重置
            }
        };
    </script>

    <script type="text/babel">
        // === 錯誤處理組件 ===
        class ErrorBoundary extends React.Component {
            constructor(props) { super(props); this.state = { hasError: false }; }
            static getDerivedStateFromError(error) { return { hasError: true }; }
            componentDidCatch(error, errorInfo) { console.error("React Error:", error, errorInfo); }
            render() {
                if (this.state.hasError) {
                    return (
                        <div className="min-h-screen flex flex-col items-center justify-center p-4 text-center">
                            <h1 className="text-2xl font-bold text-rose-500 mb-2">程式發生錯誤</h1>
                            <p className="text-slate-500 mb-4">可能是資料讀取異常，請嘗試重置。</p>
                            <button onClick={() => { localStorage.clear(); location.reload(); }} className="bg-rose-400 hover:bg-rose-500 text-white px-6 py-2 rounded-lg font-bold shadow transition-colors">重置資料</button>
                        </div>
                    );
                }
                return this.props.children;
            }
        }

        // === 圖示組件 ===
        const IconBase = ({ children, size = 24, className = "", ...props }) => (
            <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className} {...props}>{children}</svg>
        );

        const Trophy = (props) => <IconBase {...props}><path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6"/><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18"/><path d="M4 22h16"/><path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22"/><path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22"/><path d="M18 2H6v7a6 6 0 0 0 12 0V2Z"/></IconBase>;
        const MapPin = (props) => <IconBase {...props}><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></IconBase>;
        const Plus = (props) => <IconBase {...props}><path d="M5 12h14"/><path d="M12 5v14"/></IconBase>;
        const Save = (props) => <IconBase {...props}><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/></IconBase>;
        const Trash2 = (props) => <IconBase {...props}><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/><line x1="10" x2="10" y1="11" y2="17"/><line x1="14" x2="14" y1="11" y2="17"/></IconBase>;
        const RotateCcw = (props) => <IconBase {...props}><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/></IconBase>;
        const AlertTriangle = (props) => <IconBase {...props}><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"/><path d="M12 9v4"/><path d="M12 17h.01"/></IconBase>;
        const X = (props) => <IconBase {...props}><path d="M18 6 6 18"/><path d="m6 6 18 18"/></IconBase>;
        const ImageIcon = (props) => <IconBase {...props}><rect width="18" height="18" x="3" y="3" rx="2" ry="2"/><circle cx="9" cy="9" r="2"/><path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21"/></IconBase>;
        const Settings = (props) => <IconBase {...props}><path d="M12.22 2h-.44a2 2 0 0 1-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.09a2 2 0 0 1-1-1.74v-.47a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></IconBase>;
        const Move = (props) => <IconBase {...props}><polyline points="5 9 2 12 5 15"/><polyline points="9 5 12 2 15 5"/><polyline points="19 9 22 12 19 15"/><polyline points="15 19 12 22 9 19"/><line x1="2" x2="22" y1="12" y2="12"/><line x1="12" x2="12" y1="2" y2="22"/></IconBase>;
        const MousePointer2 = (props) => <IconBase {...props}><path d="m12 6 2-2-2-2-2 2 2 2Z"/><path d="m6 12-2-2-2 2 2 2-2-2Z"/><path d="m18 12 2-2 2 2-2 2-2-2Z"/><path d="m12 18-2 2 2 2 2-2-2-2Z"/><path d="M12 11.5V6"/><path d="M12.5 12H18"/><path d="M12 12.5V18"/><path d="M11.5 12H6"/></IconBase>;
        const CheckCircle2 = (props) => <IconBase {...props}><circle cx="12" cy="12" r="10"/><path d="m9 12 2 2 4-4"/></IconBase>;
        const Database = (props) => <IconBase {...props}><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"/><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"/></IconBase>;
        const GripHorizontal = (props) => <IconBase {...props}><circle cx="12" cy="9" r="1"/><circle cx="19" cy="9" r="1"/><circle cx="5" cy="9" r="1"/><circle cx="12" cy="15" r="1"/><circle cx="19" cy="15" r="1"/><circle cx="5" cy="15" r="1"/></IconBase>;
        const Download = (props) => <IconBase {...props}><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></IconBase>;
        const Edit = (props) => <IconBase {...props}><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></IconBase>;
        const Check = (props) => <IconBase {...props}><polyline points="20 6 9 17 4 12"/></IconBase>;
        const ArrowUp = (props) => <IconBase {...props}><line x1="12" x2="12" y1="19" y2="5"/><polyline points="5 12 12 5 19 12"/></IconBase>;
        const ArrowDown = (props) => <IconBase {...props}><line x1="12" x2="12" y1="5" y2="19"/><polyline points="19 12 12 19 5 12"/></IconBase>;
        const ArrowLeft = (props) => <IconBase {...props}><line x1="19" x2="5" y1="12" y2="12"/><polyline points="12 19 5 12 12 5"/></IconBase>;
        const ArrowRight = (props) => <IconBase {...props}><line x1="5" x2="19" y1="12" y2="12"/><polyline points="12 5 19 12 12 19"/></IconBase>;
        const Minus = (props) => <IconBase {...props}><line x1="5" x2="19" y1="12" y2="12"/></IconBase>;
        const Upload = (props) => <IconBase {...props}><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" x2="12" y1="3" y2="15"/></IconBase>;
        const Search = (props) => <IconBase {...props}><circle cx="11" cy="11" r="8"/><line x1="21" x2="16.65" y1="21" y2="16.65"/></IconBase>;
        const LayoutGrid = (props) => <IconBase {...props}><rect width="7" height="7" x="3" y="3" rx="1"/><rect width="7" height="7" x="14" y="3" rx="1"/><rect width="7" height="7" x="14" y="14" rx="1"/><rect width="7" height="7" x="3" y="14" rx="1"/></IconBase>;
        const List = (props) => <IconBase {...props}><line x1="8" x2="21" y1="6" y2="6"/><line x1="8" x2="21" y1="12" y2="12"/><line x1="8" x2="21" y1="18" y2="18"/><line x1="3" x2="3.01" y1="6" y2="6"/><line x1="3" x2="3.01" y1="12" y2="12"/><line x1="3" x2="3.01" y1="18" y2="18"/></IconBase>;
        const History = (props) => <IconBase {...props}><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M12 7v5l4 2"/></IconBase>;

        // === 應用程式主體 ===
        const { useState, useMemo, useRef, useEffect, useCallback } = React;

        const DEFAULT_MAP_URL = "https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Taiwan_relief_location_map.jpg/450px-Taiwan_relief_location_map.jpg";
        
        // 初始檢查點
        const INITIAL_CHECKPOINTS = [
            { name: '台北 (起點)', km: 0, x: 295, y: 70 },
            { name: '桃園', km: 40, x: 260, y: 85 },
            { name: '新竹', km: 80, x: 235, y: 110 },
            { name: '苗栗', km: 120, x: 210, y: 140 },
            { name: '台中', km: 170, x: 185, y: 185 },
            { name: '彰化', km: 190, x: 170, y: 210 },
            { name: '雲林', km: 230, x: 155, y: 250 },
            { name: '嘉義', km: 260, x: 155, y: 290 },
            { name: '台南', km: 310, x: 150, y: 350 },
            { name: '高雄', km: 360, x: 160, y: 400 },
            { name: '屏東', km: 390, x: 185, y: 430 },
            { name: '墾丁 (折返)', km: 450, x: 215, y: 520 },
            { name: '台東', km: 580, x: 280, y: 410 },
            { name: '花蓮', km: 720, x: 320, y: 260 },
            { name: '宜蘭', km: 820, x: 330, y: 130 },
            { name: '台北 (終點)', km: 900, x: 295, y: 70 },
        ];

        const TOTAL_DISTANCE_KM = 900;
        const STEPS_TO_KM_RATIO = 0.0007;
        // 柔和色系配置
        const AVATAR_OPTIONS = [
            '🦁', '🐯', '🐻', '🐨', '🐼', '🦊', '🐰', '🐹', '🐱', '🐶', 
            '🐷', '🐸', '🐵', '🐔', '🦄', '🦖', '🐳', '🐙', '🦋', '🐞',
            '🦅', '🦉', '🦇', '🐺', '🐗', '🐴', '🐍', '🐢', '🦎', '🦕',
            '🦈', '🐬', '🦀', '🐠', '🐌', '🐝', '🐜', '🦜', '🦩', '🦚',
            '🐕', '🐈', '🐅', '🐆', '🦓', '🦍', '🦧', '🦣', '🐘', '🦛',
            '🦏', '🐪', '🦒', '🦘', '🦬', '🐂', '🐏', '🐑', '🐐', '🦌',
            '🚀', '⛵', '🚁', '🚂', '🏎️', '🚲', '🛵', '⚓', '⛺', '🏰',
            '🔥', '💎', '🍀', '🎯', '⚡', '🌟', '🌈', '☀️', '🌙', '❄️',
            '🌊', '🏔️', '🌋', '🌵', '🌴', '🍁', '🍄', '🌺', '🌻', '🌹',
            '⚽', '🏀', '⚾', '🎾', '🏐', '🏉', '🎱', '🏓', '🏸', '🥊',
            '🎨', '🎸', '🎮', '💡', '📷', '🎤', '🏆', '👑', '🕶️', '🎩',
            '🍔', '🍕', '🍦', '🍩', '🍪', '🍫', '🍿', '🎈', '🎁', '🧩',
            '🍎', '🍓', '🍒', '🍉', '🍍', '🍇', '🥝', '🥑', '🍆', '🥕'
        ];
        
        const PASTEL_COLORS = [
            '#f87171', // soft red
            '#60a5fa', // soft blue
            '#34d399', // soft green
            '#fbbf24', // soft amber
            '#a78bfa', // soft purple
            '#f472b6'  // soft pink
        ];

        // 初始資料結構，確保相容性
        const INITIAL_TEAMS = [
            { id: 1, name: '業務一組 - 衝鋒隊', steps: 0, history: [], color: '#f87171', avatar: '🦁' },
            { id: 2, name: '行銷創意組', steps: 0, history: [], color: '#60a5fa', avatar: '🎨' },
            { id: 3, name: '工程開發組', steps: 0, history: [], color: '#34d399', avatar: '🚀' },
            { id: 4, name: '人資行政組', steps: 0, history: [], color: '#fbbf24', avatar: '🍀' },
        ];

        const compressImage = (file, maxWidth = 800, quality = 0.7) => {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.readAsDataURL(file);
                reader.onload = (event) => {
                    const img = new Image();
                    img.src = event.target.result;
                    img.onload = () => {
                        const canvas = document.createElement('canvas');
                        let width = img.width;
                        let height = img.height;
                        if (width > maxWidth) {
                            height = Math.round((height * maxWidth) / width);
                            width = maxWidth;
                        }
                        canvas.width = width;
                        canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, width, height);
                        resolve(canvas.toDataURL('image/jpeg', quality));
                    };
                    img.onerror = (error) => reject(error);
                };
                reader.onerror = (error) => reject(error);
            });
        };

        const loadFromStorage = (key, defaultValue) => {
            try {
                const saved = localStorage.getItem(key);
                if (!saved || saved === "undefined" || saved === "null") return defaultValue;
                const parsed = JSON.parse(saved);
                return parsed || defaultValue;
            } catch (e) {
                console.error("讀取失敗:", e);
                return defaultValue;
            }
        };

        function TaiwanStepChallenge() {
            // 資料遷移邏輯：如果讀取到的隊伍沒有 history，但有 steps，則自動建立一筆 history
            const [teams, setTeams] = useState(() => {
                let loaded = loadFromStorage('tw_sc_teams', INITIAL_TEAMS);
                if (!Array.isArray(loaded)) {
                    console.warn("Loaded teams is not an array, resetting.");
                    loaded = INITIAL_TEAMS;
                }
                return loaded.map(t => {
                    if (!t.history || !Array.isArray(t.history)) {
                        const history = t.steps > 0 ? [{
                            id: Date.now(),
                            date: new Date().toISOString().split('T')[0],
                            count: t.steps,
                            note: '初始遷移紀錄'
                        }] : [];
                        return { ...t, history }; // steps 會在 teamsWithProgress 自動重新計算，這裡可以保留或忽略
                    }
                    return t;
                });
            });

            const [checkpoints, setCheckpoints] = useState(() => loadFromStorage('tw_sc_checkpoints', INITIAL_CHECKPOINTS));
            const [customMap, setCustomMap] = useState(() => loadFromStorage('tw_sc_customMap', null));
            const [mapConfig, setMapConfig] = useState(() => loadFromStorage('tw_sc_mapConfig', { x: 0, y: 0, scale: 1, opacity: 0.85 }));
            const [headerLogo, setHeaderLogo] = useState(() => loadFromStorage('tw_sc_headerLogo', null));
            const [headerLogoConfig, setHeaderLogoConfig] = useState(() => loadFromStorage('tw_sc_headerLogoConfig', { scale: 1, x: 0, y: 0 }));
            
            const [showHeaderControls, setShowHeaderControls] = useState(false);
            const [newTeamName, setNewTeamName] = useState('');
            const [newTeamAvatar, setNewTeamAvatar] = useState(AVATAR_OPTIONS[0]);
            const [showAvatarPicker, setShowAvatarPicker] = useState(false);
            
            const [editingId, setEditingId] = useState(null);
            const [inputSteps, setInputSteps] = useState('');
            const [editingTeamInfoId, setEditingTeamInfoId] = useState(null);
            const [tempTeamData, setTempTeamData] = useState({ name: '', avatar: '' });
            const [showEditAvatarPicker, setShowEditAvatarPicker] = useState(false);

            // History Modal State
            const [historyModal, setHistoryModal] = useState({ isOpen: false, teamId: null });
            const [historyInput, setHistoryInput] = useState({ date: new Date().toISOString().split('T')[0], count: '' });

            const [hoverTeamId, setHoverTeamId] = useState(null);
            const [editMode, setEditMode] = useState('none');
            const [infoPanelPos, setInfoPanelPos] = useState({ x: 16, y: 16 });
            const [controlPanelPos, setControlPanelPos] = useState({ x: 20, y: 550 });
            const [dragTarget, setDragTarget] = useState(null);
            const [dragStart, setDragStart] = useState({ x: 0, y: 0 });
            const [draggingPointIndex, setDraggingPointIndex] = useState(null);
            const [storageUsage, setStorageUsage] = useState(0);
            const [isProcessing, setIsProcessing] = useState(false);
            
            const [searchTerm, setSearchTerm] = useState('');
            const [viewMode, setViewMode] = useState('compact');
            const [confirmDialog, setConfirmDialog] = useState({ isOpen: false, type: null, teamId: null, teamName: '' });

            const fileInputRef = useRef(null);
            const headerLogoInputRef = useRef(null);
            const svgRef = useRef(null);

            useEffect(() => {
                const loader = document.getElementById('loading-screen');
                if (loader) loader.style.display = 'none';
            }, []);

            useEffect(() => {
                let total = 0;
                for (let x in localStorage) {
                    if (localStorage.hasOwnProperty(x)) total += ((localStorage[x].length * 2) / 1024 / 1024);
                }
                setStorageUsage(total.toFixed(2));
            }, [teams, checkpoints, customMap, headerLogo]);

            const saveToStorage = (key, data) => {
                try { localStorage.setItem(key, JSON.stringify(data)); } catch (e) { console.error("儲存失敗:", e); }
            };

            useEffect(() => { saveToStorage('tw_sc_teams', teams); }, [teams]);
            useEffect(() => { saveToStorage('tw_sc_checkpoints', checkpoints); }, [checkpoints]);
            useEffect(() => { saveToStorage('tw_sc_customMap', customMap); }, [customMap]);
            useEffect(() => { saveToStorage('tw_sc_mapConfig', mapConfig); }, [mapConfig]);
            useEffect(() => { saveToStorage('tw_sc_headerLogo', headerLogo); }, [headerLogo]);
            useEffect(() => { saveToStorage('tw_sc_headerLogoConfig', headerLogoConfig); }, [headerLogoConfig]);

            // Calculate progress using HISTORY instead of static steps
            const teamsWithProgress = useMemo(() => {
                const processed = teams.map(team => {
                    // Calculate total steps from history
                    const totalSteps = team.history ? team.history.reduce((sum, record) => sum + (parseInt(record.count) || 0), 0) : 0;
                    
                    const distance = Math.min(totalSteps * STEPS_TO_KM_RATIO, TOTAL_DISTANCE_KM);
                    const progress = (distance / TOTAL_DISTANCE_KM) * 100;
                    let currentCheckpointIndex = 0;
                    for (let i = 0; i < checkpoints.length - 1; i++) { if (distance >= checkpoints[i].km) currentCheckpointIndex = i; }
                    const prevPoint = checkpoints[currentCheckpointIndex];
                    const nextPoint = checkpoints[currentCheckpointIndex + 1] || checkpoints[checkpoints.length - 1];
                    const legTotal = nextPoint.km - prevPoint.km;
                    const legDist = distance - prevPoint.km;
                    const legRatio = legTotal > 0 ? legDist / legTotal : 0;
                    const currentX = prevPoint.x + (nextPoint.x - prevPoint.x) * legRatio;
                    const currentY = prevPoint.y + (nextPoint.y - prevPoint.y) * legRatio;
                    
                    return { 
                        ...team, 
                        steps: totalSteps, // Ensure display uses calculated total
                        distance, 
                        progress, 
                        currentLocation: prevPoint.name, 
                        nextLocation: nextPoint.name, 
                        coord: { x: currentX, y: currentY } 
                    };
                }).sort((a, b) => b.steps - a.steps);

                const ranked = processed.map((team, index) => ({...team, originalRank: index + 1}));
                if (!searchTerm.trim()) return ranked;
                return ranked.filter(t => t.name.toLowerCase().includes(searchTerm.toLowerCase()));
            }, [teams, checkpoints, searchTerm]);

            // Quick Add Steps (Adds to history with Today's date)
            const handleQuickAddSteps = (id) => {
                const stepsToAdd = parseInt(inputSteps);
                if (!isNaN(stepsToAdd) && stepsToAdd !== 0) {
                    const today = new Date().toISOString().split('T')[0];
                    setTeams(teams.map(t => {
                        if (t.id === id) {
                            return {
                                ...t,
                                history: [...t.history, {
                                    id: Date.now(),
                                    date: today,
                                    count: stepsToAdd,
                                    note: '快速新增'
                                }]
                            };
                        }
                        return t;
                    }));
                    setEditingId(null);
                    setInputSteps('');
                }
            };
            
            const handleOpenAddSteps = (id) => {
                setEditingId(id);
                setInputSteps('');
            };

            const handleAddTeam = () => {
                if (newTeamName.trim()) {
                    setTeams([...teams, { id: Date.now(), name: newTeamName, history: [], color: PASTEL_COLORS[teams.length % PASTEL_COLORS.length], avatar: newTeamAvatar }]);
                    setNewTeamName('');
                    setNewTeamAvatar(AVATAR_OPTIONS[Math.floor(Math.random() * AVATAR_OPTIONS.length)]); 
                }
            };

            const handleStartEditInfo = (team) => {
                setEditingTeamInfoId(team.id);
                setTempTeamData({ name: team.name, avatar: team.avatar });
                setShowEditAvatarPicker(false);
                setEditingId(null);
            };

            const handleSaveTeamInfo = () => {
                if (tempTeamData.name.trim()) {
                    setTeams(teams.map(t => t.id === editingTeamInfoId ? { ...t, name: tempTeamData.name, avatar: tempTeamData.avatar } : t));
                    setEditingTeamInfoId(null);
                }
            };

            // === History Management Functions ===
            const openHistoryModal = (teamId) => {
                setHistoryModal({ isOpen: true, teamId });
                setHistoryInput({ date: new Date().toISOString().split('T')[0], count: '' });
                setEditingId(null); // Close quick edit
            };

            const closeHistoryModal = () => {
                setHistoryModal({ isOpen: false, teamId: null });
            };

            const handleHistoryAdd = () => {
                const count = parseInt(historyInput.count);
                if (historyModal.teamId && !isNaN(count) && count !== 0) {
                    setTeams(teams.map(t => {
                        if (t.id === historyModal.teamId) {
                            return {
                                ...t,
                                history: [{
                                    id: Date.now(),
                                    date: historyInput.date,
                                    count: count,
                                    note: '手動新增'
                                }, ...t.history] // Add to top
                            };
                        }
                        return t;
                    }));
                    setHistoryInput(prev => ({ ...prev, count: '' })); // Keep date, clear count
                }
            };

            const handleHistoryDelete = (teamId, recordId) => {
                if (confirm('確定要刪除這筆紀錄嗎？')) {
                    setTeams(teams.map(t => {
                        if (t.id === teamId) {
                            return { ...t, history: t.history.filter(h => h.id !== recordId) };
                        }
                        return t;
                    }));
                }
            };

            const handleHistoryEdit = (teamId, recordId, field, value) => {
                setTeams(teams.map(t => {
                    if (t.id === teamId) {
                        return {
                            ...t,
                            history: t.history.map(h => {
                                if (h.id === recordId) {
                                    return { ...h, [field]: field === 'count' ? parseInt(value) || 0 : value };
                                }
                                return h;
                            })
                        };
                    }
                    return t;
                }));
            };

            const handleExport = () => {
                const headers = ['排名', '組別名稱', '代表頭像', '總步數', '總公里數'];
                const csvContent = [
                    headers.join(','),
                    ...teamsWithProgress.map((team) => [
                        team.originalRank,
                        `"${team.name}"`,
                        team.avatar,
                        team.steps,
                        team.distance.toFixed(2)
                    ].join(','))
                ].join('\n');

                const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' });
                const url = URL.createObjectURL(blob);
                const link = document.createElement('a');
                link.href = url;
                link.setAttribute('download', `雲端環島_排行榜_${new Date().toISOString().slice(0,10)}.csv`);
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
            };

            const handleImageUpload = async (e, type) => {
                const file = e.target.files?.[0];
                if (!file) return;
                setIsProcessing(true);
                try {
                    const compressedDataUrl = await compressImage(file, 800, 0.7);
                    if (type === 'map') {
                        setCustomMap(compressedDataUrl);
                        setMapConfig({ x: -20, y: -20, scale: 1.2, opacity: 0.8 });
                        setEditMode('map');
                    } else if (type === 'headerLogo') {
                        setHeaderLogo(compressedDataUrl);
                        setHeaderLogoConfig({ scale: 1, x: 0, y: 0 });
                        setShowHeaderControls(true);
                    }
                } catch (error) {
                    console.error("圖片處理失敗", error);
                    alert("圖片處理失敗。");
                } finally {
                    setIsProcessing(false);
                    e.target.value = '';
                }
            };

            // ... (SVG interactions kept same) ...
             const getSVGPoint = (clientX, clientY) => {
                if (!svgRef.current) return { x: 0, y: 0 };
                const svg = svgRef.current;
                const pt = svg.createSVGPoint();
                pt.x = clientX;
                pt.y = clientY;
                const svgP = pt.matrixTransform(svg.getScreenCTM()?.inverse());
                return { x: svgP.x, y: svgP.y };
            };

            const handleMouseDown = (e, type, index) => {
                e.stopPropagation();
                if (type === 'infoPanel') {
                    setDragTarget('infoPanel');
                    setDragStart({ x: e.clientX - infoPanelPos.x, y: e.clientY - infoPanelPos.y });
                } else if (type === 'controlPanel') {
                    setDragTarget('controlPanel');
                    setDragStart({ x: e.clientX - controlPanelPos.x, y: e.clientY - controlPanelPos.y });
                } else if (type === 'map' && editMode === 'map') {
                    setDragTarget('map');
                    setDragStart({ x: e.clientX - mapConfig.x, y: e.clientY - mapConfig.y });
                } else if (type === 'point' && editMode === 'route' && index !== undefined) {
                    setDragTarget('point');
                    setDraggingPointIndex(index);
                }
            };

            const handleMouseMove = useCallback((e) => {
                if (!dragTarget) return;
                e.preventDefault();
                
                if (dragTarget === 'infoPanel') {
                    setInfoPanelPos({ x: e.clientX - dragStart.x, y: e.clientY - dragStart.y });
                } else if (dragTarget === 'controlPanel') {
                    setControlPanelPos({ x: e.clientX - dragStart.x, y: e.clientY - dragStart.y });
                } else if (dragTarget === 'map' && editMode === 'map') {
                    setMapConfig(prev => ({ ...prev, x: e.clientX - dragStart.x, y: e.clientY - dragStart.y }));
                } else if (dragTarget === 'point' && draggingPointIndex !== null && editMode === 'route') {
                    const svgPoint = getSVGPoint(e.clientX, e.clientY);
                    setCheckpoints(prev => {
                        const newPoints = [...prev];
                        newPoints[draggingPointIndex] = {
                            ...newPoints[draggingPointIndex],
                            x: Math.max(0, Math.min(450, svgPoint.x)),
                            y: Math.max(0, Math.min(600, svgPoint.y))
                        };
                        if (draggingPointIndex === 0) newPoints[newPoints.length - 1] = { ...newPoints[newPoints.length - 1], x: svgPoint.x, y: svgPoint.y };
                        else if (draggingPointIndex === newPoints.length - 1) newPoints[0] = { ...newPoints[0], x: svgPoint.x, y: svgPoint.y };
                        return newPoints;
                    });
                }
            }, [dragTarget, draggingPointIndex, editMode, dragStart]);

            const handleMouseUp = () => {
                setDragTarget(null);
                setDraggingPointIndex(null);
            };

            const handleWheel = (e) => {
                if (editMode === 'map') {
                    const scaleAmount = -e.deltaY * 0.001;
                    const newScale = Math.min(Math.max(mapConfig.scale + scaleAmount, 0.5), 4); 
                    setMapConfig(prev => ({ ...prev, scale: newScale }));
                }
            };

            const executeConfirmAction = () => {
                if (confirmDialog.type === 'delete' && confirmDialog.teamId) {
                    setTeams(teams.filter(t => t.id !== confirmDialog.teamId));
                } else if (confirmDialog.type === 'reset' && confirmDialog.teamId) {
                    // Reset now clears history
                    setTeams(teams.map(t => t.id === confirmDialog.teamId ? { ...t, history: [] } : t));
                } else if (confirmDialog.type === 'resetAll') {
                    localStorage.clear();
                    location.reload();
                }
                setConfirmDialog({ isOpen: false, type: null, teamId: null, teamName: '' });
            };

            const updateHeaderLogo = (key, delta) => {
                setHeaderLogoConfig(prev => ({ ...prev, [key]: prev[key] + delta }));
            };

            const getModeLabel = () => {
                switch(editMode) {
                    case 'map': return { icon: <Move size={20}/>, title: '正在校正地圖位置', desc: '• 拖曳圖片移動 | • 滾動滑鼠縮放' };
                    case 'route': return { icon: <MousePointer2 size={20}/>, title: '正在微調路線節點', desc: '• 拖曳圓點至正確的城市位置' };
                    default: return null;
                }
            };
            const modeInfo = getModeLabel();

            // Find current team for history modal
            const historyTeam = historyModal.isOpen ? teams.find(t => t.id === historyModal.teamId) : null;

            return (
                <div className="min-h-screen p-4 md:p-8 relative select-none">
                    
                    <input type="file" ref={fileInputRef} onChange={(e) => handleImageUpload(e, 'map')} accept="image/*" className="hidden" />
                    <input type="file" ref={headerLogoInputRef} onChange={(e) => handleImageUpload(e, 'headerLogo')} accept="image/*" className="hidden" />

                    {/* === History Modal === */}
                    {historyModal.isOpen && historyTeam && (
                        <div className="fixed inset-0 bg-sky-900/50 flex items-center justify-center z-[100] p-4 backdrop-blur-sm">
                            <div className="bg-white rounded-xl shadow-2xl w-full max-w-lg h-[80vh] flex flex-col animate-in zoom-in-95 duration-200">
                                <div className="p-4 border-b border-sky-100 flex justify-between items-center bg-sky-50 rounded-t-xl">
                                    <div className="flex items-center gap-3">
                                        <div className="text-2xl">{historyTeam.avatar}</div>
                                        <div>
                                            <h3 className="font-bold text-slate-700">{historyTeam.name} 歷史紀錄</h3>
                                            <p className="text-xs text-sky-500 font-bold">總步數: {historyTeam.steps.toLocaleString()}</p>
                                        </div>
                                    </div>
                                    <button onClick={closeHistoryModal} className="p-2 hover:bg-sky-200 rounded-lg text-slate-400 hover:text-sky-600 transition-colors"><X size={20}/></button>
                                </div>
                                
                                {/* Add Record Section */}
                                <div className="p-4 bg-white border-b border-sky-100 shadow-sm z-10">
                                    <div className="flex gap-2">
                                        <input 
                                            type="date" 
                                            className="border border-sky-200 rounded-lg px-2 py-1.5 text-sm outline-none focus:ring-2 focus:ring-sky-300 bg-sky-50 text-slate-600"
                                            value={historyInput.date}
                                            onChange={(e) => setHistoryInput({...historyInput, date: e.target.value})}
                                        />
                                        <input 
                                            type="number" 
                                            placeholder="輸入步數" 
                                            className="flex-1 border border-sky-200 rounded-lg px-3 py-1.5 text-sm outline-none focus:ring-2 focus:ring-sky-300"
                                            value={historyInput.count}
                                            onChange={(e) => setHistoryInput({...historyInput, count: e.target.value})}
                                            onKeyDown={(e) => e.key === 'Enter' && handleHistoryAdd()}
                                        />
                                        <button onClick={handleHistoryAdd} className="bg-sky-500 hover:bg-sky-600 text-white px-4 py-1.5 rounded-lg text-sm font-bold shadow-sm transition-colors flex items-center gap-1">
                                            <Plus size={16}/> 新增
                                        </button>
                                    </div>
                                </div>

                                {/* List Section */}
                                <div className="flex-1 overflow-y-auto p-2 bg-slate-50 space-y-2">
                                    {historyTeam.history.length === 0 ? (
                                        <div className="text-center py-10 text-slate-400">尚未有任何紀錄</div>
                                    ) : (
                                        historyTeam.history.sort((a,b) => new Date(b.date) - new Date(a.date) || b.id - a.id).map((record) => (
                                            <div key={record.id} className="bg-white p-3 rounded-lg border border-sky-100 flex items-center justify-between group hover:shadow-md transition-shadow">
                                                <div className="flex gap-4 items-center">
                                                    <input 
                                                        type="date"
                                                        value={record.date}
                                                        onChange={(e) => handleHistoryEdit(historyTeam.id, record.id, 'date', e.target.value)}
                                                        className="text-xs text-slate-400 border-none bg-transparent outline-none cursor-pointer hover:text-sky-600 w-24"
                                                    />
                                                    <div className="flex items-center gap-1">
                                                        <input 
                                                            type="number"
                                                            value={record.count}
                                                            onChange={(e) => handleHistoryEdit(historyTeam.id, record.id, 'count', e.target.value)}
                                                            className="font-bold text-slate-700 w-24 text-right border-b border-transparent hover:border-sky-200 focus:border-sky-400 outline-none bg-transparent"
                                                        />
                                                        <span className="text-xs text-slate-400">步</span>
                                                    </div>
                                                </div>
                                                <button onClick={() => handleHistoryDelete(historyTeam.id, record.id)} className="text-slate-300 hover:text-rose-400 p-1.5 hover:bg-rose-50 rounded transition-colors opacity-0 group-hover:opacity-100">
                                                    <Trash2 size={16}/>
                                                </button>
                                            </div>
                                        ))
                                    )}
                                </div>
                            </div>
                        </div>
                    )}

                    {/* Confirmation Modal */}
                    {confirmDialog.isOpen && (
                        <div className="fixed inset-0 bg-sky-900/50 flex items-center justify-center z-50 p-4 backdrop-blur-sm">
                            <div className="bg-white rounded-xl shadow-soft max-w-sm w-full p-6 animate-in zoom-in-95 duration-200 border-t-4 border-rose-400">
                                <div className="flex flex-col items-center text-center mb-6">
                                    <div className="w-12 h-12 bg-rose-50 rounded-full flex items-center justify-center mb-4 text-rose-500 shadow-inner"><AlertTriangle size={24} /></div>
                                    <h3 className="text-xl font-bold text-slate-800 mb-2">
                                        {confirmDialog.type === 'resetAll' ? '重置所有資料' : confirmDialog.type === 'delete' ? '刪除隊伍' : '清空歷史紀錄'}
                                    </h3>
                                    <p className="text-slate-500">
                                        {confirmDialog.type === 'resetAll' ? '確定要清除所有資料（地圖、隊伍）並重置嗎？' : <span>確定要對 <span className="font-bold text-slate-800">「{confirmDialog.teamName}」</span> 執行動作嗎？這將刪除所有歷史步數。</span>}
                                    </p>
                                </div>
                                <div className="flex gap-3">
                                    <button onClick={() => setConfirmDialog({ ...confirmDialog, isOpen: false })} className="flex-1 px-4 py-2 border border-sky-100 rounded-lg text-slate-500 font-medium hover:bg-sky-50 transition-colors">取消</button>
                                    <button onClick={executeConfirmAction} className={`flex-1 px-4 py-2 rounded-lg text-white font-medium shadow-md transition-all ${confirmDialog.type === 'delete' || confirmDialog.type === 'resetAll' ? 'bg-rose-400 hover:bg-rose-500' : 'bg-teal-400 hover:bg-teal-500'}`}>確認執行</button>
                                </div>
                            </div>
                        </div>
                    )}

                    {/* Header: 淡色系漸層背景 */}
                    <header className="mb-8 text-center bg-gradient-to-r from-white via-sky-50 to-white p-6 rounded-2xl shadow-soft border border-white/50 relative group/header">
                         <div className="flex flex-col md:flex-row items-center justify-center gap-4 mb-2">
                            
                            {/* Logo 容器 */}
                            <div className="relative flex flex-col items-center z-40">
                                {headerLogo ? (
                                    <div className="relative group/logo">
                                        <div className="overflow-hidden w-[200px] h-[80px] flex items-center justify-center border border-transparent hover:border-sky-200 rounded-lg transition-colors">
                                            <img 
                                                src={headerLogo} 
                                                alt="企業LOGO" 
                                                style={{ 
                                                    transform: `scale(${headerLogoConfig.scale}) translate(${headerLogoConfig.x}px, ${headerLogoConfig.y}px)`,
                                                    transition: 'transform 0.1s ease-out'
                                                }}
                                                className="max-w-full max-h-full object-contain cursor-pointer"
                                                onClick={() => setShowHeaderControls(!showHeaderControls)}
                                                title="點擊開啟/關閉微調"
                                            />
                                        </div>
                                        {/* 微調控制面板 - 淡色系 */}
                                        {showHeaderControls && (
                                            <div className="absolute top-full left-1/2 -translate-x-1/2 mt-2 bg-white text-slate-600 p-2 rounded-lg shadow-xl z-[100] flex flex-col gap-2 w-48 animate-in fade-in zoom-in-95 duration-200 ring-1 ring-sky-100">
                                                <div className="flex justify-between items-center pb-2 border-b border-sky-100 mb-1">
                                                    <span className="text-[10px] font-bold uppercase tracking-wider text-sky-400">LOGO 微調</span>
                                                    <button onClick={() => setShowHeaderControls(false)} className="text-slate-400 hover:text-rose-400"><X size={14}/></button>
                                                </div>
                                                <div className="flex justify-between items-center bg-sky-50 rounded p-1">
                                                    <span className="text-xs px-1 text-slate-500">縮放</span>
                                                    <div className="flex gap-1">
                                                        <button onClick={() => updateHeaderLogo('scale', -0.1)} className="p-1 hover:bg-sky-200 rounded bg-white shadow-sm text-sky-600"><Minus size={14}/></button>
                                                        <button onClick={() => updateHeaderLogo('scale', 0.1)} className="p-1 hover:bg-sky-200 rounded bg-white shadow-sm text-sky-600"><Plus size={14}/></button>
                                                    </div>
                                                </div>
                                                <div className="grid grid-cols-3 gap-1 bg-sky-50 rounded p-1">
                                                    <div></div>
                                                    <button onClick={() => updateHeaderLogo('y', -5)} className="flex justify-center p-1 hover:bg-sky-200 rounded bg-white shadow-sm text-sky-600"><ArrowUp size={14}/></button>
                                                    <div></div>
                                                    <button onClick={() => updateHeaderLogo('x', -5)} className="flex justify-center p-1 hover:bg-sky-200 rounded bg-white shadow-sm text-sky-600"><ArrowLeft size={14}/></button>
                                                    <button onClick={() => { setHeaderLogoConfig({scale: 1, x: 0, y: 0}); }} className="flex justify-center p-1 hover:bg-sky-200 rounded text-[10px] bg-white shadow-sm text-slate-400 font-bold">重置</button>
                                                    <button onClick={() => updateHeaderLogo('x', 5)} className="flex justify-center p-1 hover:bg-sky-200 rounded bg-white shadow-sm text-sky-600"><ArrowRight size={14}/></button>
                                                    <div></div>
                                                    <button onClick={() => updateHeaderLogo('y', 5)} className="flex justify-center p-1 hover:bg-sky-200 rounded bg-white shadow-sm text-sky-600"><ArrowDown size={14}/></button>
                                                    <div></div>
                                                </div>
                                                <div className="flex gap-1 mt-1">
                                                    <button onClick={() => headerLogoInputRef.current?.click()} className="flex-1 bg-sky-400 hover:bg-sky-500 text-white py-1 rounded text-xs shadow-sm transition-colors">更換</button>
                                                    <button onClick={() => { setHeaderLogo(null); setShowHeaderControls(false); }} className="flex-1 bg-rose-400 hover:bg-rose-500 text-white py-1 rounded text-xs shadow-sm transition-colors">移除</button>
                                                </div>
                                            </div>
                                        )}
                                    </div>
                                ) : (
                                    <button 
                                        onClick={() => headerLogoInputRef.current?.click()}
                                        className="w-[120px] h-[60px] border-2 border-dashed border-sky-200 rounded-lg flex flex-col items-center justify-center text-sky-300 hover:border-sky-400 hover:text-sky-500 transition-all gap-1 bg-sky-50/50"
                                    >
                                        <Upload size={20} />
                                        <span className="text-xs font-bold">插入圖案</span>
                                    </button>
                                )}
                            </div>

                            {/* 分隔線 (僅在大螢幕顯示) */}
                            <div className="hidden md:block w-[2px] h-12 bg-sky-100"></div>

                            {/* 標題文字 */}
                            <h1 className="text-2xl md:text-4xl font-extrabold text-slate-700 tracking-tight drop-shadow-sm">
                                雲端環島步數挑戰賽
                            </h1>
                        </div>

                        <p className="text-slate-500 font-medium mt-2">全公司熱血開走！目標 900 公里環遊台灣！</p>
                        
                        <div className="absolute top-4 right-4 text-xs text-sky-300 flex items-center gap-2 cursor-pointer hover:text-rose-400 transition-colors" onClick={() => setConfirmDialog({isOpen: true, type: 'resetAll'})} title="點擊重置所有資料">
                            <Database size={14} /> <span>存儲: {storageUsage} MB</span>
                        </div>
                    </header>

                    <div className="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8">
                        
                        {/* Left: Map Area (Unchanged but layout optimized) */}
                        <div className="lg:col-span-7 bg-white/80 backdrop-blur-sm rounded-3xl shadow-soft border border-white flex flex-col relative overflow-hidden min-h-[600px] h-[600px] lg:h-[800px]">
                            
                            {isProcessing && <div className="absolute inset-0 bg-white/80 z-50 flex flex-col items-center justify-center"><div className="w-10 h-10 border-4 border-sky-200 border-t-sky-500 rounded-full animate-spin mb-2"></div><p className="text-sky-600 font-bold">正在壓縮圖片...</p></div>}

                            <div 
                                className={`flex-1 relative bg-sky-50/50 overflow-hidden flex items-center justify-center ${editMode !== 'none' && editMode !== 'route' ? 'cursor-move' : ''}`}
                                onMouseDown={(e) => handleMouseDown(e, editMode === 'logo' ? 'logo' : 'map')}
                                onMouseMove={handleMouseMove}
                                onMouseUp={handleMouseUp}
                                onMouseLeave={handleMouseUp}
                                onWheel={handleWheel}
                            >
                                {/* Info Panel */}
                                {modeInfo && (
                                    <div className="absolute z-20 cursor-move" style={{ left: infoPanelPos.x, top: infoPanelPos.y }} onMouseDown={(e) => handleMouseDown(e, 'infoPanel')}>
                                        <div className={`backdrop-blur-md bg-white/90 p-4 rounded-xl shadow-lg border border-sky-100 animate-in slide-in-from-top-4 flex flex-col sm:flex-row justify-between items-center min-w-[320px]`}>
                                            <div className="flex items-center gap-3 mb-3 sm:mb-0">
                                                <div className={`p-2 rounded-lg animate-pulse bg-sky-100 text-sky-600`}>{modeInfo.icon}</div>
                                                <div><h3 className="font-bold flex items-center gap-2 text-slate-700">{modeInfo.title}</h3><p className="text-xs text-slate-400">拖曳面板可移動 <br/>{modeInfo.desc}</p></div>
                                            </div>
                                            <div className="flex flex-col gap-2 pointer-events-auto items-end w-full sm:w-auto">
                                                {editMode === 'map' && <div className="flex items-center gap-2 text-xs text-slate-500"><span className="w-12 text-right">透明度</span><input type="range" min="0.2" max="1" step="0.1" value={mapConfig.opacity} onChange={(e) => setMapConfig({...mapConfig, opacity: Number(e.target.value)})} className="w-24 h-1.5 bg-sky-200 rounded-lg appearance-none cursor-pointer accent-sky-500"/></div>}
                                                {editMode === 'route' && <button onClick={() => { if(confirm('確定要重置路線為預設值嗎？')) setCheckpoints(INITIAL_CHECKPOINTS) }} className="text-xs text-rose-400 hover:text-rose-600 flex items-center gap-1"><RotateCcw size={12}/> 重置路線</button>}
                                                <button onClick={() => setEditMode('none')} className="bg-sky-500 text-white hover:bg-sky-600 px-4 py-1.5 rounded-lg text-sm font-bold transition-colors flex items-center gap-1 w-full justify-center sm:w-auto shadow-sm"><CheckCircle2 size={16} /> 完成</button>
                                            </div>
                                        </div>
                                    </div>
                                )}

                                {/* Movable Control Panel */}
                                <div 
                                    className="absolute z-30 cursor-move"
                                    style={{ left: controlPanelPos.x, top: controlPanelPos.y }}
                                    onMouseDown={(e) => handleMouseDown(e, 'controlPanel')}
                                >
                                    <div className="bg-white/90 backdrop-blur-sm border border-sky-100 p-2 rounded-xl shadow-soft flex flex-col gap-2 w-48">
                                        <div className="flex items-center justify-center p-1 bg-sky-50 rounded text-sky-300 cursor-grab active:cursor-grabbing">
                                            <GripHorizontal size={16} />
                                        </div>
                                        <div className="grid grid-cols-1 gap-2">
                                            <button onClick={() => fileInputRef.current?.click()} className="bg-white hover:bg-sky-50 border border-sky-100 p-2 rounded-lg flex flex-col items-center gap-1 text-[10px] font-bold text-slate-500 transition-all"><ImageIcon size={16} className="text-sky-400" /> 上傳地圖</button>
                                        </div>
                                        <div className="border-t border-sky-100 my-1"></div>
                                        <button onClick={() => setEditMode(editMode === 'map' ? 'none' : 'map')} className={`p-2 rounded-lg flex items-center gap-2 text-xs font-bold transition-all ${editMode === 'map' ? 'bg-sky-500 text-white shadow-md' : 'hover:bg-sky-50 text-slate-600'}`}><Settings size={14} /> 校正地圖</button>
                                        <button onClick={() => setEditMode(editMode === 'route' ? 'none' : 'route')} className={`p-2 rounded-lg flex items-center gap-2 text-xs font-bold transition-all ${editMode === 'route' ? 'bg-teal-500 text-white shadow-md' : 'hover:bg-teal-50 text-slate-600'}`}><MapPin size={14} /> 微調路線</button>
                                        
                                        {customMap && <div className="border-t border-sky-100 my-1"></div>}
                                        <div className="flex gap-1">
                                            {customMap && <button onClick={() => { if(confirm('移除自訂地圖？')) { setCustomMap(null); setMapConfig({x: 0, y: 0, scale: 1, opacity: 0.85}); } }} className="flex-1 bg-rose-50 hover:bg-rose-100 text-rose-500 text-[10px] p-1 rounded transition-colors">刪地圖</button>}
                                        </div>
                                    </div>
                                </div>
                                
                                {/* SVG Content */}
                                <svg ref={svgRef} viewBox="0 0 450 600" className="w-full h-full max-h-[700px] z-0" style={{ maxWidth: '100%' }}>
                                    <image href={customMap || DEFAULT_MAP_URL} x={0} y={0} width={450} height={600} style={{ transform: `translate(${mapConfig.x}px, ${mapConfig.y}px) scale(${mapConfig.scale})`, transformOrigin: 'center center', opacity: mapConfig.opacity, pointerEvents: 'none' }} preserveAspectRatio="xMidYMid slice" />
                                    
                                    <polyline points={checkpoints.map(p => `${p.x},${p.y}`).join(' ')} fill="none" stroke={editMode === 'route' ? '#38bdf8' : '#64748b'} strokeWidth={editMode === 'route' ? "3" : "2"} strokeDasharray={editMode === 'route' ? "0" : "4 4"} strokeOpacity={editMode === 'route' ? "0.8" : "0.4"} strokeLinecap="round" className="transition-colors duration-300" />
                                    {checkpoints.map((city, idx) => (
                                        <g key={idx} onMouseDown={(e) => handleMouseDown(e, 'point', idx)} className={editMode === 'route' ? 'cursor-grab active:cursor-grabbing' : ''}>
                                            <circle cx={city.x} cy={city.y} r={editMode === 'route' ? 15 : 3} fill="transparent" />
                                            <circle cx={city.x} cy={city.y} r={editMode === 'route' ? 6 : 3} fill={editMode === 'route' ? (draggingPointIndex === idx ? '#4ade80' : '#ffffff') : '#475569'} stroke={editMode === 'route' ? '#0f172a' : 'white'} strokeWidth={editMode === 'route' ? 2 : 1} className="transition-all duration-200" />
                                            {(['台北 (起點)', '台中', '高雄', '花蓮', '台東'].includes(city.name) || editMode === 'route') && <text x={city.x + 8} y={city.y + 4} fontSize={editMode === 'route' ? "10" : "12"} fill="#334155" fontWeight="800" style={{ textShadow: '2px 2px 0px rgba(255,255,255,0.8)', pointerEvents: 'none', opacity: (editMode === 'route' && draggingPointIndex !== null && draggingPointIndex !== idx) ? 0.3 : 1 }}>{city.name.split(' ')[0]}</text>}
                                        </g>
                                    ))}
                                    {editMode === 'none' && teamsWithProgress.slice(0, 20).map((team, index) => ( // Optimization: Only show top 20 on map
                                        <g key={team.id} className="cursor-pointer hover:z-50" onMouseEnter={() => setHoverTeamId(team.id)} onMouseLeave={() => setHoverTeamId(null)}>
                                            <circle cx={team.coord.x} cy={team.coord.y} r="20" fill={team.color} opacity="0.4">
                                                <animate attributeName="r" from="12" to="24" dur="2s" repeatCount="indefinite" />
                                                <animate attributeName="opacity" from="0.6" to="0" dur="2s" repeatCount="indefinite" />
                                            </circle>
                                            <circle cx={team.coord.x} cy={team.coord.y} r="14" fill="white" stroke={team.color} strokeWidth="2" className="shadow-lg drop-shadow-md" />
                                            <text x={team.coord.x} y={team.coord.y + 5} textAnchor="middle" fontSize="16" style={{pointerEvents: 'none'}}>{team.avatar}</text>
                                            {hoverTeamId === team.id && (
                                                <g transform={`translate(${team.coord.x}, ${team.coord.y - 25})`} className="transition-opacity duration-300">
                                                    <rect x="-75" y="-60" width="150" height="55" rx="12" fill="rgba(255, 255, 255, 0.95)" stroke={team.color} strokeWidth="2" />
                                                    <text x="0" y="-40" fontSize="13" textAnchor="middle" fill="#334155" fontWeight="bold">{team.name}</text>
                                                    <text x="0" y="-20" fontSize="11" textAnchor="middle" fill="#94a3b8">📍 {team.currentLocation}</text>
                                                    <path d="M-6,-5 L0,3 L6,-5 Z" fill="rgba(255, 255, 255, 0.95)" stroke={team.color} strokeWidth="2" transform="translate(0,0)" />
                                                </g>
                                            )}
                                        </g>
                                    ))}
                                </svg>
                            </div>
                        </div>

                        {/* Right: List */}
                        <div className="lg:col-span-5 flex flex-col gap-6 h-[800px]">
                            <div className="bg-white rounded-2xl shadow-soft border border-sky-100 p-5 shrink-0">
                                <label className="block text-xs font-bold text-sky-400 uppercase tracking-wider mb-2">新增參賽隊伍</label>
                                <div className="flex gap-2 mb-2">
                                    <div className="relative">
                                        <button onClick={() => setShowAvatarPicker(!showAvatarPicker)} className="w-10 h-10 bg-sky-50 rounded-xl flex items-center justify-center text-xl border border-sky-100 hover:bg-sky-100 transition-colors" title="選擇頭像">{newTeamAvatar}</button>
                                        {showAvatarPicker && <div className="absolute top-12 left-0 bg-white shadow-xl border border-sky-100 p-2 rounded-xl z-50 grid grid-cols-5 gap-2 w-[320px] max-h-[400px] overflow-y-auto">{AVATAR_OPTIONS.map(avatar => <button key={avatar} onClick={() => { setNewTeamAvatar(avatar); setShowAvatarPicker(false); }} className="w-10 h-10 flex items-center justify-center text-xl hover:bg-sky-50 rounded-lg cursor-pointer">{avatar}</button>)}</div>}
                                    </div>
                                    <input type="text" placeholder="例如：業務一組" className="flex-1 px-4 py-2 bg-sky-50 border border-sky-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-sky-400" value={newTeamName} onChange={(e) => setNewTeamName(e.target.value)}/>
                                    <button onClick={handleAddTeam} className="bg-indigo-500 text-white px-3 py-2 rounded-xl hover:bg-indigo-600 flex items-center gap-1 shadow-md transition-colors"><Plus size={18} /></button>
                                </div>
                                {showAvatarPicker && <div className="fixed inset-0 z-40" onClick={() => setShowAvatarPicker(false)}></div>}
                            </div>

                            <div className="bg-white rounded-2xl shadow-soft border border-sky-100 overflow-hidden flex-1 flex flex-col">
                                <div className="p-4 bg-sky-50/50 border-b border-sky-100 flex flex-col gap-3">
                                    <div className="flex justify-between items-center">
                                        <h2 className="font-bold text-slate-700 flex items-center gap-2"><Trophy className="text-amber-400 fill-current" /> 即時排行榜</h2>
                                        <div className="flex items-center gap-2">
                                            <button onClick={handleExport} className="bg-teal-400 hover:bg-teal-500 text-white px-3 py-1 rounded-lg text-xs font-bold flex items-center gap-1 shadow-md transition-colors" title="匯出Excel報表">
                                                <Download size={14} /> 匯出
                                            </button>
                                            <span className="text-xs bg-sky-100 text-sky-600 px-2 py-1 rounded-full font-bold">Total {teams.length} 組</span>
                                        </div>
                                    </div>
                                    
                                    {/* Search and Filter Bar */}
                                    <div className="flex items-center gap-2">
                                        <div className="relative flex-1">
                                            <div className="absolute left-2.5 top-2 text-slate-400"><Search size={14} /></div>
                                            <input 
                                                type="text" 
                                                placeholder="搜尋隊伍..." 
                                                value={searchTerm}
                                                onChange={(e) => setSearchTerm(e.target.value)}
                                                className="w-full pl-8 pr-3 py-1.5 text-sm border border-sky-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-300 bg-white"
                                            />
                                        </div>
                                        <div className="flex bg-sky-100 p-1 rounded-lg">
                                            <button 
                                                onClick={() => setViewMode('compact')}
                                                className={`p-1.5 rounded-md transition-all ${viewMode === 'compact' ? 'bg-white text-sky-600 shadow-sm' : 'text-slate-400 hover:text-sky-500'}`}
                                                title="清單模式 (適合大量)"
                                            >
                                                <List size={16}/>
                                            </button>
                                            <button 
                                                onClick={() => setViewMode('card')}
                                                className={`p-1.5 rounded-md transition-all ${viewMode === 'card' ? 'bg-white text-sky-600 shadow-sm' : 'text-slate-400 hover:text-sky-500'}`}
                                                title="卡片模式 (適合詳細)"
                                            >
                                                <LayoutGrid size={16}/>
                                            </button>
                                        </div>
                                    </div>
                                </div>

                                <div className={`overflow-y-auto p-3 flex-1 scrollbar-thin scrollbar-thumb-sky-200 scrollbar-track-transparent ${viewMode === 'card' ? 'grid grid-cols-1 sm:grid-cols-2 gap-3 content-start' : 'space-y-1'}`}>
                                    {teamsWithProgress.length === 0 && (
                                        <div className="col-span-full text-center py-10 text-slate-400 text-sm">找不到符合的隊伍</div>
                                    )}
                                    {teamsWithProgress.map((team, index) => (
                                        <div key={team.id} className={`bg-white border rounded-xl shadow-sm hover:shadow-md transition-all relative overflow-hidden group ${viewMode === 'compact' ? 'border-sky-50 p-2 flex items-center gap-3' : 'border-sky-50 p-4'}`}>
                                            
                                            {/* Common: Editing Logic */}
                                            {editingTeamInfoId === team.id ? (
                                                <div className="w-full animate-in fade-in zoom-in-95 duration-200 z-10 relative bg-white">
                                                    <div className="flex items-center gap-2 mb-2">
                                                        <div className="relative">
                                                            <button onClick={() => setShowEditAvatarPicker(!showEditAvatarPicker)} className="w-8 h-8 bg-sky-50 rounded-full flex items-center justify-center text-xl border-2 border-dashed border-sky-300 hover:bg-sky-100 transition-colors">{tempTeamData.avatar}</button>
                                                            {showEditAvatarPicker && <div className="absolute top-10 left-0 bg-white shadow-xl border border-sky-100 p-2 rounded-xl z-50 grid grid-cols-5 gap-2 w-[320px] max-h-[400px] overflow-y-auto">{AVATAR_OPTIONS.map(avatar => <button key={avatar} onClick={() => { setTempTeamData({...tempTeamData, avatar}); setShowEditAvatarPicker(false); }} className="w-10 h-10 flex items-center justify-center text-xl hover:bg-sky-50 rounded-lg cursor-pointer">{avatar}</button>)}</div>}
                                                        </div>
                                                        <div className="flex-1">
                                                            <input type="text" className="w-full px-2 py-1 border border-sky-300 rounded text-sm focus:ring-2 focus:ring-sky-400 outline-none font-bold text-slate-700" value={tempTeamData.name} onChange={(e) => setTempTeamData({...tempTeamData, name: e.target.value})} autoFocus placeholder="輸入隊伍名稱"/>
                                                        </div>
                                                    </div>
                                                    <div className="flex justify-end gap-2">
                                                        <button onClick={() => setEditingTeamInfoId(null)} className="px-2 py-0.5 text-xs bg-slate-100 text-slate-500 rounded hover:bg-slate-200">取消</button>
                                                        <button onClick={handleSaveTeamInfo} className="px-2 py-0.5 text-xs bg-sky-500 text-white rounded hover:bg-sky-600 flex items-center gap-1 shadow-sm"><Check size={12}/> 儲存</button>
                                                    </div>
                                                    {showEditAvatarPicker && <div className="fixed inset-0 z-40" onClick={() => setShowEditAvatarPicker(false)}></div>}
                                                </div>
                                            ) : (
                                                <>
                                                    {viewMode === 'compact' ? (
                                                        // Compact List View
                                                        <>
                                                            <div className={`w-6 h-6 rounded-full flex items-center justify-center text-[10px] font-bold text-white shrink-0 ${team.originalRank <= 3 ? 'bg-amber-400' : 'bg-slate-300'}`}>{team.originalRank}</div>
                                                            <div className="w-8 h-8 bg-white rounded-full flex items-center justify-center text-lg border shadow-sm shrink-0" style={{borderColor: team.color}}>{team.avatar}</div>
                                                            <div className="flex-1 min-w-0">
                                                                <div className="flex items-center gap-1">
                                                                    <h3 className="font-bold text-slate-700 text-sm truncate cursor-pointer hover:text-sky-500" onClick={() => handleStartEditInfo(team)}>{team.name}</h3>
                                                                </div>
                                                                <div className="flex items-center gap-2 w-full mt-0.5">
                                                                    <div className="h-1.5 flex-1 bg-slate-100 rounded-full overflow-hidden">
                                                                        <div className="h-full rounded-full" style={{ width: `${team.progress}%`, backgroundColor: team.color }}></div>
                                                                    </div>
                                                                    <span className="text-[10px] text-slate-400 tabular-nums shrink-0">{team.steps.toLocaleString()} 步</span>
                                                                </div>
                                                            </div>
                                                            <div className="flex items-center gap-1 shrink-0">
                                                                {editingId === team.id ? (
                                                                    <div className="flex items-center gap-1 animate-in slide-in-from-right-4">
                                                                        <input type="number" className="w-16 px-1 py-0.5 text-xs border border-sky-300 rounded focus:outline-none" placeholder="步數" autoFocus value={inputSteps} onChange={(e) => setInputSteps(e.target.value)} onKeyDown={(e) => e.key === 'Enter' && handleQuickAddSteps(team.id)}/>
                                                                        <button onClick={() => handleQuickAddSteps(team.id)} className="p-1 bg-sky-500 text-white rounded hover:bg-sky-600"><Save size={12} /></button>
                                                                        <button onClick={() => setEditingId(null)} className="p-1 text-slate-400 hover:bg-slate-200 rounded"><X size={12} /></button>
                                                                    </div>
                                                                ) : (
                                                                    <button onClick={() => handleOpenAddSteps(team.id)} className="p-1.5 text-sky-600 bg-sky-50 hover:bg-sky-100 rounded-lg transition-colors border border-sky-100" title="快速新增今日步數"><Plus size={14}/></button>
                                                                )}
                                                                <button onClick={() => openHistoryModal(team.id)} className="p-1.5 text-slate-400 hover:text-indigo-500 hover:bg-indigo-50 rounded-lg transition-colors" title="管理歷史紀錄"><History size={14} /></button>
                                                                <button onClick={() => setConfirmDialog({ isOpen: true, type: 'delete', teamId: team.id, teamName: team.name })} className="p-1.5 text-slate-300 hover:text-rose-500 hover:bg-rose-50 rounded-lg transition-colors opacity-0 group-hover:opacity-100"><Trash2 size={14} /></button>
                                                            </div>
                                                        </>
                                                    ) : (
                                                        // Card Grid View
                                                        <>
                                                            <div className="flex justify-between items-start mb-3">
                                                                <div className="flex items-center gap-3">
                                                                    <div className="relative">
                                                                        <div className="w-12 h-12 bg-white rounded-full flex items-center justify-center text-2xl border-2 shadow-sm" style={{borderColor: team.color}}>{team.avatar}</div>
                                                                        <div className={`absolute -top-1 -right-1 w-5 h-5 rounded-full flex items-center justify-center text-[10px] font-bold text-white border border-white shadow-sm ${team.originalRank <= 3 ? 'bg-amber-400' : 'bg-slate-400'}`}>{team.originalRank}</div>
                                                                    </div>
                                                                    <div>
                                                                        <div className="flex items-center gap-2">
                                                                            <h3 className="font-bold text-slate-700 leading-tight text-sm md:text-base truncate max-w-[80px] md:max-w-[120px]">{team.name}</h3>
                                                                            <button onClick={() => handleStartEditInfo(team)} className="opacity-0 group-hover:opacity-100 text-slate-300 hover:text-sky-500 transition-opacity p-1 rounded hover:bg-sky-50" title="修改名稱與頭像">
                                                                                <Edit size={12}/>
                                                                            </button>
                                                                        </div>
                                                                        <div className="text-xs text-slate-400 font-mono mt-1 font-medium">👣 {team.steps.toLocaleString()}</div>
                                                                    </div>
                                                                </div>
                                                                <div className="text-right">
                                                                    <span className="text-xl md:text-2xl font-black text-slate-600 tracking-tighter block">{team.distance.toFixed(0)}</span>
                                                                    <span className="text-xs text-slate-300 font-bold uppercase">km</span>
                                                                </div>
                                                            </div>
                                                            <div className="w-full h-2.5 bg-slate-100 rounded-full mb-3 overflow-hidden shadow-inner-soft">
                                                                <div className="h-full rounded-full transition-all duration-1000 ease-out shadow-sm relative overflow-hidden" style={{ width: `${team.progress}%`, backgroundColor: team.color }}>
                                                                     <div className="absolute inset-0 bg-white/20"></div>
                                                                </div>
                                                            </div>
                                                            <div className="flex justify-between items-center pt-2 border-t border-sky-50">
                                                                <div className="text-[10px] text-slate-400 flex items-center gap-1 font-medium truncate max-w-[100px]"><MapPin size={10}/> {team.currentLocation}</div>
                                                                <div className="flex items-center gap-1">
                                                                    {editingId === team.id ? (
                                                                        <div className="flex items-center gap-1 bg-sky-50 p-1 rounded-lg animate-in slide-in-from-right-4 border border-sky-100 absolute right-2 bottom-2 shadow-lg z-20">
                                                                            <input type="number" className="w-16 px-1 py-1 text-xs border border-sky-200 rounded focus:outline-none" placeholder="步數" autoFocus value={inputSteps} onChange={(e) => setInputSteps(e.target.value)} onKeyDown={(e) => e.key === 'Enter' && handleQuickAddSteps(team.id)}/>
                                                                            <button onClick={() => handleQuickAddSteps(team.id)} className="p-1 bg-sky-500 text-white rounded hover:bg-sky-600 shadow-sm"><Save size={14} /></button>
                                                                            <button onClick={() => setEditingId(null)} className="p-1 text-slate-400 hover:bg-slate-200 rounded"><X size={14} /></button>
                                                                        </div>
                                                                    ) : (
                                                                        <button onClick={() => handleOpenAddSteps(team.id)} className="flex items-center gap-1 px-2 py-1 text-xs font-bold text-sky-600 bg-sky-50 hover:bg-sky-100 rounded-lg transition-colors border border-sky-100" title="快速新增今日步數"><Plus size={12}/> 步數</button>
                                                                    )}
                                                                    {!editingId && (
                                                                        <>
                                                                            <button onClick={() => openHistoryModal(team.id)} className="p-1.5 text-slate-400 hover:text-indigo-500 hover:bg-indigo-50 rounded-lg transition-colors" title="管理歷史紀錄"><History size={14} /></button>
                                                                            <div className="h-4 w-[1px] bg-slate-100 mx-1"></div>
                                                                            <button onClick={() => setConfirmDialog({ isOpen: true, type: 'delete', teamId: team.id, teamName: team.name })} className="p-1.5 text-slate-300 hover:text-rose-500 hover:bg-rose-50 rounded-lg transition-colors" title="刪除"><Trash2 size={14} /></button>
                                                                        </>
                                                                    )}
                                                                </div>
                                                            </div>
                                                        </>
                                                    )}
                                                </>
                                            )}
                                        </div>
                                    ))}
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(
            <ErrorBoundary>
                <TaiwanStepChallenge />
            </ErrorBoundary>
        );
    </script>
</body>
</html>
