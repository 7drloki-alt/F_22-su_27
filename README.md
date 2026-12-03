<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>نبرد هوایی ۳ بعدی F-22 vs Su-27</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Three.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- FontAwesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            user-select: none;
            -webkit-user-select: none;
            font-family: 'Tahoma', sans-serif;
            touch-action: none;
            background-color: #050b14;
        }

        #canvas-container {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }

        /* HUD Glass Effect & Military Cockpit UI */
        .hud-panel {
            background: rgba(10, 25, 47, 0.75);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(0, 255, 204, 0.3);
            box-shadow: 0 0 15px rgba(0, 255, 204, 0.15);
        }

        .hud-text {
            color: #00ffcc;
            text-shadow: 0 0 5px rgba(0, 255, 204, 0.8);
            font-family: 'Courier New', Courier, monospace;
        }

        /* Flight Stick & HOTAS Controls Styling */
        .joystick-base {
            width: 130px;
            height: 130px;
            background: radial-gradient(circle, #1a2332 0%, #0d131d 100%);
            border: 3px solid #2a3b50;
            border-radius: 50%;
            box-shadow: inset 0 0 20px #000, 0 0 10px rgba(0,255,204,0.2);
            position: relative;
            touch-action: none;
        }

        .joystick-stick {
            width: 50px;
            height: 50px;
            background: radial-gradient(circle, #3a4b60 0%, #151d28 100%);
            border: 2px solid #00ffcc;
            border-radius: 50%;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            box-shadow: 0 5px 15px rgba(0,0,0,0.8), 0 0 10px rgba(0,255,204,0.4);
        }

        .btn-trigger {
            background: linear-gradient(135deg, #e63946 0%, #900c3f 100%);
            border: 2px solid #ff4d4d;
            box-shadow: 0 0 12px rgba(255, 77, 77, 0.6), inset 0 2px 4px rgba(255,255,255,0.4);
        }
        .btn-trigger:active {
            transform: scale(0.92);
            background: linear-gradient(135deg, #ff4d4d 0%, #e63946 100%);
        }

        .btn-missile {
            background: linear-gradient(135deg, #ff9f1c 0%, #b35900 100%);
            border: 2px solid #ffbf00;
            box-shadow: 0 0 12px rgba(255, 191, 0, 0.6), inset 0 2px 4px rgba(255,255,255,0.4);
        }
        .btn-missile:active {
            transform: scale(0.92);
        }

        .btn-special {
            background: linear-gradient(135deg, #00b4d8 0%, #0077b6 100%);
            border: 2px solid #90e0ef;
            box-shadow: 0 0 12px rgba(0, 180, 216, 0.6);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0d131d;
        }
        ::-webkit-scrollbar-thumb {
            background: #00ffcc;
            border-radius: 3px;
        }
    </style>
</head>
<body>

    <!-- Main 3D Canvas -->
    <div id="canvas-container"></div>

    <!-- UI Overlay Layer -->
    <div id="ui-layer" class="relative z-10 w-full h-full flex flex-col justify-between pointer-events-none p-4">
        
        <!-- Top HUD Bar -->
        <div class="w-full flex justify-between items-start pointer-events-auto">
            <!-- Player Stats HUD -->
            <div class="hud-panel rounded-xl p-3 flex flex-col gap-1 min-w-[140px] sm:min-w-[180px]">
                <div class="flex items-center justify-between">
                    <span id="player-name" class="hud-text font-bold text-xs sm:text-sm">F-22 RAPTOR</span>
                    <span id="player-hp-text" class="hud-text text-xs">100%</span>
                </div>
                <!-- HP Bar -->
                <div class="w-full bg-gray-900 rounded-full h-2.5 overflow-hidden border border-cyan-500/30">
                    <div id="player-hp-bar" class="bg-emerald-400 h-full transition-all duration-300" style="width: 100%"></div>
                </div>
                <div class="flex justify-between text-[10px] hud-text opacity-80 mt-1">
                    <span>سرعت: <span id="player-speed">0</span> km/h</span>
                    <span>ارتفاع: <span id="player-alt">0</span>m</span>
                </div>
            </div>

            <!-- Radar / Compass Center -->
            <div class="hud-panel rounded-full p-2 w-20 h-20 sm:w-24 sm:h-24 flex items-center justify-center relative border border-cyan-400/40">
                <div class="absolute w-full h-[1px] bg-cyan-500/30"></div>
                <div class="absolute h-full w-[1px] bg-cyan-500/30"></div>
                <div class="w-2 h-2 bg-emerald-400 rounded-full"></div> <!-- Player Dot -->
                <div id="enemy-radar-dot" class="w-2 h-2 bg-red-500 rounded-full absolute transition-all duration-100" style="transform: translate(0px, 0px);"></div>
                <span class="absolute top-1 text-[8px] hud-text font-mono">N</span>
            </div>

            <!-- Enemy Stats HUD -->
            <div class="hud-panel rounded-xl p-3 flex flex-col gap-1 min-w-[140px] sm:min-w-[180px]">
                <div class="flex items-center justify-between">
                    <span id="enemy-name" class="hud-text font-bold text-xs sm:text-sm text-red-400">SU-27 FLANKER</span>
                    <span id="enemy-hp-text" class="hud-text text-xs text-red-400">100%</span>
                </div>
                <!-- HP Bar -->
                <div class="w-full bg-gray-900 rounded-full h-2.5 overflow-hidden border border-red-500/30">
                    <div id="enemy-hp-bar" class="bg-red-500 h-full transition-all duration-300" style="width: 100%"></div>
                </div>
                <div class="flex justify-between text-[10px] hud-text opacity-80 mt-1">
                    <span>قفل موشک: <span id="lock-status" class="text-yellow-400">خاموش</span></span>
                </div>
            </div>
        </div>

        <!-- Target Lock Reticle (Overlay) -->
        <div id="target-reticle" class="absolute pointer-events-none transition-all duration-75 text-cyan-400 hidden" style="transform: translate(-50%, -50%);">
            <svg width="60" height="60" viewBox="0 0 60 60">
                <circle cx="30" cy="30" r="25" stroke="currentColor" stroke-width="1.5" fill="none" stroke-dasharray="6 4"/>
                <path d="M 30 5 L 30 15 M 30 45 L 30 55 M 5 30 L 15 30 M 45 30 L 55 30" stroke="currentColor" stroke-width="2"/>
            </svg>
        </div>

        <!-- Cockpit Bottom Controls Area -->
        <div class="w-full flex justify-between items-end pointer-events-auto pb-2 px-1">
            
            <!-- Left Side Controls (Joystick & Throttle) -->
            <div class="flex gap-3 items-end">
                <!-- Flight Stick Joystick -->
                <div class="flex flex-col items-center">
                    <span class="text-[10px] hud-text mb-1 font-bold">دسته فرمان (Stick)</span>
                    <div id="joystick-container" class="joystick-base">
                        <div id="joystick-handle" class="joystick-stick"></div>
                    </div>
                </div>

                <!-- Throttle Slider -->
                <div class="flex flex-col items-center h-32 justify-between bg-slate-900/80 p-2 rounded-xl border border-cyan-500/30">
                    <span class="text-[9px] hud-text">گاز</span>
                    <input type="range" id="throttle-slider" min="0.3" max="1.5" step="0.05" value="1" 
                           class="h-20 accent-cyan-400 [writing-mode:vertical-lr] [direction:rtl]">
                    <span id="throttle-val" class="text-[10px] hud-text">100%</span>
                </div>
            </div>

            <!-- Action Buttons Right Side (HOTAS Firing System) -->
            <div class="flex flex-col gap-3 items-end">
                <!-- Cobra Maneuver / Special Dynamic Action Button -->
                <button id="btn-special" class="btn-special w-14 h-14 rounded-full flex flex-col items-center justify-center text-white text-xs font-bold active:scale-95 transition-transform">
                    <i class="fa-solid fa-plane-triangle-heading text-sm mb-0.5"></i>
                    <span class="text-[9px]">مانور ویژه</span>
                </button>

                <div class="flex gap-3 items-center">
                    <!-- Missile Launch Button -->
                    <button id="btn-missile" class="btn-missile w-16 h-16 rounded-full flex flex-col items-center justify-center text-white font-bold active:scale-95 transition-transform">
                        <i class="fa-solid fa-rocket text-lg mb-0.5"></i>
                        <span class="text-[10px]">موشک (<span id="missile-count">6</span>)</span>
                    </button>

                    <!-- Machine Gun Cannon Trigger Button -->
                    <button id="btn-gun" class="btn-trigger w-20 h-20 rounded-full flex flex-col items-center justify-center text-white font-extrabold text-sm active:scale-95 transition-transform">
                        <i class="fa-solid fa-crosshairs text-2xl mb-1"></i>
                        <span class="text-[11px]">شلیک توپ</span>
                    </button>
                </div>
            </div>

        </div>

    </div>

    <!-- Start & Selection Menu Modal -->
    <div id="menu-modal" class="fixed inset-0 z-50 flex items-center justify-center bg-slate-950/90 backdrop-blur-md p-4">
        <div class="max-w-xl w-full bg-slate-900/90 border border-cyan-500/40 rounded-2xl p-6 shadow-2xl flex flex-col gap-6 text-white text-right">
            
            <div class="text-center border-b border-cyan-500/30 pb-3">
                <h1 class="text-2xl sm:text-3xl font-black text-transparent bg-clip-text bg-gradient-to-l from-cyan-400 to-blue-600">
                    نبرد هوایی: F-22 RAPTOR vs SU-27 FLANKER
                </h1>
                <p class="text-xs text-slate-400 mt-1">شبیه‌ساز نبرد هوایی ۳ بعدی مدرن 1v1 ویژه موبایل و کامپیوتر</p>
            </div>

            <!-- Aircraft Selection -->
            <div>
                <label class="block text-sm font-bold text-cyan-300 mb-2">انتخاب جنگنده شما:</label>
                <div class="grid grid-cols-2 gap-4">
                    <!-- F-22 Box -->
                    <div id="select-f22" onclick="selectAircraft('F22')" class="cursor-pointer border-2 border-cyan-400 bg-cyan-950/40 rounded-xl p-3 flex flex-col items-center text-center transition-all hover:border-cyan-300">
                        <div class="text-lg font-black text-cyan-300">F-22 Raptor</div>
                        <div class="text-[11px] text-slate-300 mt-1">ایالات متحده آمریکا</div>
                        <ul class="text-[10px] text-slate-400 mt-2 space-y-1">
                            <li>⚡ مانورپذیری و استیلث بالا</li>
                            <li>🎯 سیستم قفل موشک سریع‌تر</li>
                            <li>🛡️ زره و بدنه مقاوم‌تر</li>
                        </ul>
                    </div>

                    <!-- Su-27 Box -->
                    <div id="select-su27" onclick="selectAircraft('SU27')" class="cursor-pointer border-2 border-slate-700 bg-slate-800/40 rounded-xl p-3 flex flex-col items-center text-center transition-all hover:border-cyan-300">
                        <div class="text-lg font-black text-red-400">Su-27 Flanker</div>
                        <div class="text-[11px] text-slate-300 mt-1">روسیه</div>
                        <ul class="text-[10px] text-slate-400 mt-2 space-y-1">
                            <li>🔄 مانور خارق‌العاده کبرا (Cobra)</li>
                            <li>🚀 سرعت بالا در مانور درگیری نزدیک</li>
                            <li>💥 قدرت آتش توپ سنگین‌تر</li>
                        </ul>
                    </div>
                </div>
            </div>

            <!-- Skins Selection -->
            <div>
                <label class="block text-sm font-bold text-cyan-300 mb-2">انتخاب پوسته (Skin):</label>
                <div class="grid grid-cols-3 gap-2" id="skins-container">
                    <!-- Dynamic skin buttons generated via JS -->
                </div>
            </div>

            <!-- Launch Game Button -->
            <button onclick="startGame()" class="w-full py-4 bg-gradient-to-r from-emerald-500 to-cyan-500 text-slate-950 font-black text-lg rounded-xl shadow-lg shadow-cyan-500/30 hover:brightness-110 active:scale-98 transition-all">
                شروع نبرد هوایی <i class="fa-solid fa-play mr-2"></i>
            </button>
        </div>
    </div>

    <!-- Game Over / Victory Modal -->
    <div id="gameover-modal" class="fixed inset-0 z-50 flex items-center justify-center bg-slate-950/90 backdrop-blur-md p-4 hidden">
        <div class="max-w-md w-full bg-slate-900 border border-cyan-500/40 rounded-2xl p-6 text-center text-white flex flex-col items-center gap-4">
            <div id="result-icon" class="text-6xl mb-2">🏆</div>
            <h2 id="result-title" class="text-3xl font-black">پیروزی!</h2>
            <p id="result-desc" class="text-sm text-slate-300">شما موفق شدید جنگنده دشمن را منهدم کنید.</p>

            <button onclick="restartGame()" class="w-full py-3 mt-4 bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold rounded-xl transition-all">
                نبرد مجدد <i class="fa-solid fa-rotate-right mr-2"></i>
            </button>
        </div>
    </div>

    <script>
        /* --- GAME ENGINE & THREE.JS GLOBAL SETUP --- */
        let scene, camera, renderer;
        let playerPlane, enemyPlane;
        let bullets = [], missiles = [], particleEffects = [];

        // Game Configuration & State
        let playerAircraftType = 'F22'; // Default
        let playerSkinIndex = 0;
        let isGameRunning = false;

        // Player Dynamics Properties
        let playerHP = 100;
        let enemyHP = 100;
        let playerMissiles = 6;
        let enemyMissiles = 6;
        let playerSpeed = 1.2;
        let enemySpeed = 1.1;

        // Skins Database
        const SKINS = {
            F22: [
                { name: 'خاکستری ارتش', color: 0x4a5568, accent: 0x2d3748 },
                { name: 'استیلث مشکی', color: 0x1a202c, accent: 0x111827 },
                { name: 'استتار صحرا', color: 0xc2a649, accent: 0x8c7326 }
            ],
            SU27: [
                { name: 'آبی نیروی هوایی', color: 0x2b6cb0, accent: 0x63b3ed },
                { name: 'استتار دیجیتال', color: 0x319795, accent: 0x234e52 },
                { name: 'سرخ کلاسیک', color: 0x9b2c2c, accent: 0xc53030 }
            ]
        };

        // Joystick Input Controls
        const inputState = {
            pitch: 0, // Up / Down (Elevator)
            roll: 0,  // Left / Right (Ailerons)
            yaw: 0,   // Rudder
            throttle: 1.0,
            isFiringGun: false,
            lastGunShot: 0
        };

        /* --- INITIALIZATION --- */
        window.onload = function() {
            initThreeJS();
            setupSkinSelector();
            setupJoystick();
            setupEvents();
            animate();
        };

        function initThreeJS() {
            const container = document.getElementById('canvas-container');
            
            // Scene
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x0b1d3a);
            scene.fog = new THREE.FogExp2(0x87ceeb, 0.0003);

            // Camera
            camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 8000);
            
            // Renderer
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.shadowMap.enabled = true;
            container.appendChild(renderer.domElement);

            // Lighting System
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
            scene.add(ambientLight);

            const sunLight = new THREE.DirectionalLight(0xffffff, 1.2);
            sunLight.position.set(500, 1000, 500);
            sunLight.castShadow = true;
            scene.add(sunLight);

            // Create Skybox & Environment (Clouds & Terrain Mesh)
            createEnvironment();

            // Resize Event Handling
            window.addEventListener('resize', onWindowResize);
        }

        /* --- ENVIRONMENT CREATION --- */
        function createEnvironment() {
            // Ground Mesh (Realistic Endless Terrain)
            const terrainGeo = new THREE.PlaneGeometry(20000, 20000, 32, 32);
            const terrainMat = new THREE.MeshStandardMaterial({ 
                color: 0x1e293b, 
                roughness: 0.9, 
                metalness: 0.1 
            });
            const terrain = new THREE.Mesh(terrainGeo, terrainMat);
            terrain.rotation.x = -Math.PI / 2;
            terrain.position.y = -500;
            scene.add(terrain);

            // Sky Dome Grid / Clouds
            const cloudGroup = new THREE.Group();
            const cloudGeo = new THREE.DodecahedronGeometry(80, 1);
            const cloudMat = new THREE.MeshLambertMaterial({ color: 0xffffff, transparent: true, opacity: 0.45 });

            for(let i=0; i<60; i++) {
                const cloud = new THREE.Mesh(cloudGeo, cloudMat);
                cloud.position.set(
                    (Math.random() - 0.5) * 8000,
                    Math.random() * 400 + 100,
                    (Math.random() - 0.5) * 8000
                );
                cloud.scale.set(Math.random()*2+1, Math.random()*0.5+0.5, Math.random()*2+1);
                cloudGroup.add(cloud);
            }
            scene.add(cloudGroup);
        }

        /* --- PROCEDURAL AIRCRAFT 3D MODELS --- */
        // Builds realistic F-22 Fighter Model
        function createF22Model(skinColor, accentColor) {
            const group = new THREE.Group();
            const mainMat = new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.3, metalness: 0.7 });
            const accentMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.5 });
            const glassMat = new THREE.MeshPhysicalMaterial({ color: 0x112233, roughness: 0.1, transmission: 0.9, opacity: 0.8, transparent: true });

            // Main Fuselage (Stealth Angular Shape)
            const fuselageGeo = new THREE.ConeGeometry(2, 14, 5);
            const fuselage = new THREE.Mesh(fuselageGeo, mainMat);
            fuselage.rotation.x = Math.PI / 2;
            fuselage.scale.set(1.2, 1, 0.5);
            group.add(fuselage);

            // Cockpit Canopy
            const cockpitGeo = new THREE.SphereGeometry(1.1, 16, 16);
            const cockpit = new THREE.Mesh(cockpitGeo, glassMat);
            cockpit.position.set(0, 0.7, 2);
            cockpit.scale.set(0.7, 0.6, 2.2);
            group.add(cockpit);

            // Main Wings (Swept Stealth Wings)
            const wingShape = new THREE.Shape();
            wingShape.moveTo(0, 0);
            wingShape.lineTo(7, -4);
            wingShape.lineTo(7, -6);
            wingShape.lineTo(0, -3);
