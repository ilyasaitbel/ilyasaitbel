<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 340" width="100%" height="340">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#050810" />
      <stop offset="50%" stop-color="#0B1120" />
      <stop offset="100%" stop-color="#111827" />
    </linearGradient>
    <linearGradient id="neon" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38BDF8" />
      <stop offset="50%" stop-color="#818CF8" />
      <stop offset="100%" stop-color="#E879F9" />
    </linearGradient>
    <linearGradient id="cube-top-1" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#7DD3FC" />
      <stop offset="100%" stop-color="#38BDF8" />
    </linearGradient>
    <linearGradient id="cube-left-1" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#0284C7" />
      <stop offset="100%" stop-color="#0F172A" />
    </linearGradient>
    <linearGradient id="cube-right-1" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#6366F1" />
      <stop offset="100%" stop-color="#1E1B4B" />
    </linearGradient>
    <linearGradient id="glass" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#1E293B" stop-opacity="0.72" />
      <stop offset="100%" stop-color="#0F172A" stop-opacity="0.52" />
    </linearGradient>
    <filter id="glow" x="-25%" y="-25%" width="150%" height="150%">
      <feGaussianBlur stdDeviation="14" result="b" />
      <feMerge>
        <feMergeNode in="b" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
    <filter id="shadow3d" x="-20%" y="-20%" width="140%" height="140%">
      <feDropShadow dx="0" dy="14" stdDeviation="12" flood-color="#000000" flood-opacity="0.6" />
    </filter>
  </defs>

  <style>
    @keyframes floatA {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }
    @keyframes floatB {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(10px); }
    }
    .cube-a { animation: floatA 5s ease-in-out infinite; }
    .cube-b { animation: floatB 6s ease-in-out infinite; }
    .title {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      font-weight: 900;
      font-size: 52px;
      letter-spacing: -0.6px;
    }
    .subtitle {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      font-weight: 500;
      font-size: 20px;
      fill: #CBD5E1;
      letter-spacing: 0.6px;
    }
    .mono {
      font-family: 'Fira Code', 'Courier New', monospace;
      font-size: 12px;
      font-weight: 700;
      fill: #38BDF8;
      letter-spacing: 1.2px;
    }
    .pill {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      font-size: 13px;
      font-weight: 600;
      fill: #F1F5F9;
    }
  </style>

  <!-- Base Frame -->
  <rect width="1200" height="340" rx="18" fill="url(#bg)" />
  <rect x="1" y="1" width="1198" height="338" rx="17" fill="none" stroke="url(#neon)" stroke-width="1.5" opacity="0.45" />

  <!-- 3D Perspective Horizon Floor Grid -->
  <g stroke="#38BDF8" stroke-opacity="0.14" stroke-width="1">
    <line x1="0" y1="255" x2="1200" y2="255" />
    <line x1="0" y1="275" x2="1200" y2="275" />
    <line x1="0" y1="300" x2="1200" y2="300" />
    <line x1="0" y1="328" x2="1200" y2="328" />
    <line x1="600" y1="230" x2="40" y2="340" />
    <line x1="600" y1="230" x2="220" y2="340" />
    <line x1="600" y1="230" x2="410" y2="340" />
    <line x1="600" y1="230" x2="600" y2="340" />
    <line x1="600" y1="230" x2="790" y2="340" />
    <line x1="600" y1="230" x2="980" y2="340" />
    <line x1="600" y1="230" x2="1160" y2="340" />
  </g>

  <!-- Ambient Glows -->
  <circle cx="170" cy="145" r="130" fill="#38BDF8" opacity="0.11" filter="url(#glow)" />
  <circle cx="1030" cy="155" r="140" fill="#A855F7" opacity="0.11" filter="url(#glow)" />

  <!-- Left 3D Isometric Stack -->
  <g class="cube-a" filter="url(#shadow3d)">
    <!-- Large Cube -->
    <g transform="translate(135, 115)">
      <polygon points="0,-42 46,-18 0,6 -46,-18" fill="url(#cube-top-1)" />
      <polygon points="-46,-18 0,6 0,60 -46,36" fill="url(#cube-left-1)" />
      <polygon points="46,-18 0,6 0,60 46,36" fill="url(#cube-right-1)" />
      <polyline points="0,-42 46,-18 46,36 0,60 -46,36 -46,-18 0,-42" fill="none" stroke="#BAE6FD" stroke-opacity="0.55" stroke-width="1.2" />
    </g>
    <!-- Small Floating Accent Cube -->
    <g transform="translate(215, 72)">
      <polygon points="0,-20 22,-8 0,4 -22,-8" fill="#E879F9" />
      <polygon points="-22,-8 0,4 0,28 -22,16" fill="#7E22CE" />
      <polygon points="22,-8 0,4 0,28 22,16" fill="#4338CA" />
    </g>
  </g>

  <!-- Right 3D Isometric Stack -->
  <g class="cube-b" filter="url(#shadow3d)">
    <g transform="translate(1060, 125)">
      <polygon points="0,-42 46,-18 0,6 -46,-18" fill="url(#cube-top-1)" />
      <polygon points="-46,-18 0,6 0,60 -46,36" fill="url(#cube-left-1)" />
      <polygon points="46,-18 0,6 0,60 46,36" fill="url(#cube-right-1)" />
      <polyline points="0,-42 46,-18 46,36 0,60 -46,36 -46,-18 0,-42" fill="none" stroke="#BAE6FD" stroke-opacity="0.55" stroke-width="1.2" />
    </g>
    <g transform="translate(975, 200)">
      <polygon points="0,-18 20,-7 0,4 -20,-7" fill="#38BDF8" />
      <polygon points="-20,-7 0,4 0,25 -20,14" fill="#0369A1" />
      <polygon points="20,-7 0,4 0,25 20,14" fill="#312E81" />
    </g>
  </g>

  <!-- Central 3D Glass Card -->
  <g filter="url(#shadow3d)">
    <rect x="255" y="34" width="690" height="238" rx="20" fill="url(#glass)" stroke="url(#neon)" stroke-opacity="0.4" stroke-width="1.4" />
  </g>

  <!-- Top Pill -->
  <g transform="translate(435, 54)">
    <rect width="330" height="30" rx="15" fill="#0B1120" stroke="#38BDF8" stroke-opacity="0.7" stroke-width="1.1" />
    <circle cx="20" cy="15" r="4.5" fill="#22C55E">
      <animate attributeName="opacity" values="1;0.35;1" dur="2s" repeatCount="indefinite" />
    </circle>
    <text x="36" y="19.5" class="mono">YOUCODE (UM6P) • MOROCCO 🇲🇦</text>
  </g>

  <!-- 3D Extruded Shadow Title + Neon Foreground -->
  <text x="603" y="146" text-anchor="middle" class="title" fill="#090D16" opacity="0.85">Ilyas Ait Benlhoussain</text>
  <text x="600" y="143" text-anchor="middle" class="title" fill="url(#neon)" filter="url(#glow)">Ilyas Ait Benlhoussain</text>

  <!-- Subtitle -->
  <text x="600" y="182" text-anchor="middle" class="subtitle">Junior AI &amp; Full-Stack Developer • Agentic Systems &amp; Web</text>

  <!-- 3D Raised Tech Pills -->
  <g transform="translate(285, 208)">
    <rect x="0" y="3" width="122" height="36" rx="18" fill="#020617" />
    <rect x="0" y="0" width="122" height="36" rx="18" fill="#161F33" stroke="#38BDF8" stroke-opacity="0.45" />
    <text x="61" y="22.5" text-anchor="middle" class="pill">🤖 Agentic AI</text>

    <rect x="132" y="3" width="126" height="36" rx="18" fill="#020617" />
    <rect x="132" y="0" width="126" height="36" rx="18" fill="#161F33" stroke="#818CF8" stroke-opacity="0.45" />
    <text x="195" y="22.5" text-anchor="middle" class="pill">⚡ LLMs &amp; RAG</text>

    <rect x="268" y="3" width="120" height="36" rx="18" fill="#020617" />
    <rect x="268" y="0" width="120" height="36" rx="18" fill="#161F33" stroke="#E879F9" stroke-opacity="0.45" />
    <text x="328" y="22.5" text-anchor="middle" class="pill">🧠 ML / MLOps</text>

    <rect x="398" y="3" width="112" height="36" rx="18" fill="#020617" />
    <rect x="398" y="0" width="112" height="36" rx="18" fill="#161F33" stroke="#38BDF8" stroke-opacity="0.45" />
    <text x="454" y="22.5" text-anchor="middle" class="pill">🚀 FastAPI</text>

    <rect x="520" y="3" width="110" height="36" rx="18" fill="#020617" />
    <rect x="520" y="0" width="110" height="36" rx="18" fill="#161F33" stroke="#818CF8" stroke-opacity="0.45" />
    <text x="575" y="22.5" text-anchor="middle" class="pill">⚛️ React</text>
  </g>
</svg>
