<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lothal — The Ancient Port City</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/lucide@latest"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: 'Inter', sans-serif; background: #050505; color: #fff; overflow: hidden; height: 100vh; }

  /* Noise overlay */
  body::after {
    content: ''; position: fixed; inset: 0; z-index: 9999; pointer-events: none; opacity: 0.03;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  }

  /* Slide system */
  .slide { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; opacity: 0; visibility: hidden; transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), visibility 0.8s; }
  .slide.active { opacity: 1; visibility: visible; }

  /* Reveal animations */
  .reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1); }
  .reveal-left { opacity: 0; transform: translateX(-40px); transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1); }
  .reveal-right { opacity: 0; transform: translateX(40px); transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1); }
  .reveal-scale { opacity: 0; transform: scale(0.9); transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1); }

  .slide.active .reveal { opacity: 1; transform: translateY(0); }
  .slide.active .reveal-left { opacity: 1; transform: translateX(0); }
  .slide.active .reveal-right { opacity: 1; transform: translateX(0); }
  .slide.active .reveal-scale { opacity: 1; transform: scale(1); }

  .delay-100 { transition-delay: 100ms !important; }
  .delay-200 { transition-delay: 200ms !important; }
  .delay-300 { transition-delay: 300ms !important; }
  .delay-400 { transition-delay: 400ms !important; }
  .delay-500 { transition-delay: 500ms !important; }
  .delay-600 { transition-delay: 600ms !important; }
  .delay-700 { transition-delay: 700ms !important; }
  .delay-800 { transition-delay: 800ms !important; }
  .delay-900 { transition-delay: 900ms !important; }
  .delay-1000 { transition-delay: 1000ms !important; }

  /* Background blobs */
  .blob { position: absolute; border-radius: 50%; filter: blur(150px); pointer-events: none; }

  /* Gradient text */
  .gradient-text {
    background: linear-gradient(to right, #3b82f6, #a855f7, #d946ef);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .gradient-text-subtle {
    background: linear-gradient(to right, #94a3b8, #475569);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  /* Glow */
  .blue-glow { box-shadow: 0 0 30px rgba(59,130,246,0.15); }
  .purple-glow { box-shadow: 0 0 30px rgba(168,85,247,0.15); }

  /* Progress bar */
  #progress-bar { transition: width 0.5s cubic-bezier(0.16,1,0.3,1); }

  /* Timeline */
  .timeline-line { width: 2px; background: linear-gradient(to bottom, transparent, rgba(59,130,246,0.5), rgba(168,85,247,0.5), transparent); }
  .timeline-dot { width: 12px; height: 12px; border-radius: 50%; background: #3b82f6; box-shadow: 0 0 10px rgba(59,130,246,0.5); }

  /* Card hover */
  .info-card { background: rgba(255,255,255,0.02); border: 1px solid rgba(255,255,255,0.06); border-radius: 1.5rem; transition: all 0.5s cubic-bezier(0.16,1,0.3,1); }
  .info-card:hover { border-color: rgba(255,255,255,0.12); background: rgba(255,255,255,0.04); transform: translateY(-2px); }

  /* Stat card */
  .stat-card { text-align: center; padding: 2rem; }

  /* Floating animation */
  @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
  .float { animation: float 6s ease-in-out infinite; }
  .float-delay { animation: float 6s ease-in-out 2s infinite; }

  @keyframes pulse-slow { 0%, 100% { opacity: 0.4; } 50% { opacity: 0.8; } }
  .pulse-slow { animation: pulse-slow 4s ease-in-out infinite; }

  /* Keyboard hint */
  .kbd { background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.1); border-radius: 6px; padding: 2px 8px; font-size: 11px; font-family: monospace; }

  /* Image overlay */
  .img-overlay { position: relative; overflow: hidden; border-radius: 1.5rem; }
  .img-overlay::after { content: ''; position: absolute; inset: 0; background: linear-gradient(to top, rgba(5,5,5,0.8), transparent 50%); pointer-events: none; }
  .img-overlay img { transition: transform 8s cubic-bezier(0.16,1,0.3,1); }
  .img-overlay:hover img { transform: scale(1.05); }

  /* Scrollbar hide */
  .scroll-hide::-webkit-scrollbar { display: none; }
  .scroll-hide { -ms-overflow-style: none; scrollbar-width: none; }

  /* Nav dots */
  .nav-dot { width: 8px; height: 8px; border-radius: 50%; background: rgba(255,255,255,0.15); cursor: pointer; transition: all 0.4s ease; }
  .nav-dot.active { background: #3b82f6; box-shadow: 0 0 10px rgba(59,130,246,0.5); transform: scale(1.3); }
  .nav-dot:hover { background: rgba(255,255,255,0.4); }

  /* Map placeholder styling */
  .map-container { background: radial-gradient(circle at 30% 40%, rgba(59,130,246,0.08), transparent 60%), radial-gradient(circle at 70% 60%, rgba(168,85,247,0.06), transparent 60%), rgba(255,255,255,0.02); border: 1px solid rgba(255,255,255,0.06); border-radius: 1.5rem; }

  /* Quote styling */
  .quote-mark { font-size: 120px; line-height: 1; color: rgba(59,130,246,0.15); font-family: Georgia, serif; }

  @keyframes ping { 75%, 100% { transform: scale(2); opacity: 0; } }
  .ping { animation: ping 2s cubic-bezier(0,0,0.2,1) infinite; }

  @keyframes draw-line { from { height: 0; } to { height: 100%; } }
  .slide.active .timeline-line { animation: draw-line 1.5s cubic-bezier(0.16,1,0.3,1) 0.3s forwards; }
</style>
</head>
<body>

<!-- Progress Bar -->
<div class="fixed top-0 left-0 w-full h-[2px] z-50 bg-transparent">
  <div id="progress-bar" class="h-full bg-gradient-to-r from-blue-500 via-purple-500 to-fuchsia-500" style="width: 10%"></div>
</div>

<!-- Navigation Dots -->
<div class="fixed right-6 top-1/2 -translate-y-1/2 z-50 flex flex-col gap-3 items-center" id="nav-dots">
  <div class="nav-dot active" data-slide="0"></div>
  <div class="nav-dot" data-slide="1"></div>
  <div class="nav-dot" data-slide="2"></div>
  <div class="nav-dot" data-slide="3"></div>
  <div class="nav-dot" data-slide="4"></div>
  <div class="nav-dot" data-slide="5"></div>
  <div class="nav-dot" data-slide="6"></div>
  <div class="nav-dot" data-slide="7"></div>
  <div class="nav-dot" data-slide="8"></div>
  <div class="nav-dot" data-slide="9"></div>
</div>

<!-- Slide Counter -->
<div class="fixed bottom-6 right-6 z-50 text-xs text-neutral-500 font-mono tracking-wider">
  <span id="slide-current" class="text-white">01</span> / <span id="slide-total">10</span>
</div>

<!-- Keyboard Hints -->
<div class="fixed bottom-6 left-6 z-50 flex items-center gap-3 text-neutral-600 text-xs">
  <span class="kbd">←</span><span class="kbd">→</span> Navigate
</div>


<!-- ==================== SLIDE 0: TITLE ==================== -->
<div class="slide active" data-index="0">
  <div class="blob w-[600px] h-[600px] bg-blue-600/10 top-[-200px] left-[-200px] pulse-slow"></div>
  <div class="blob w-[500px] h-[500px] bg-purple-600/10 bottom-[-150px] right-[-150px] pulse-slow" style="animation-delay:2s"></div>
  <div class="blob w-[300px] h-[300px] bg-fuchsia-600/8 top-[50%] left-[60%] pulse-slow" style="animation-delay:1s"></div>

  <div class="relative z-10 text-center max-w-5xl mx-auto px-6">
    <div class="reveal delay-100 mb-6">
      <span class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/5 border border-white/10 text-[10px] font-mono uppercase tracking-widest text-neutral-400">
        <span class="w-2 h-2 rounded-full bg-blue-500 relative"><span class="absolute inset-0 rounded-full bg-blue-500 ping"></span></span>
        Historical Presentation
      </span>
    </div>
    <h1 class="reveal delay-200 text-6xl md:text-8xl lg:text-9xl font-medium tracking-tight leading-[0.9] mb-8">
      <span class="block">Lothal</span>
      <span class="block gradient-text text-4xl md:text-5xl lg:text-6xl mt-4 font-light italic">The Ancient Port City</span>
    </h1>
    <p class="reveal delay-400 text-neutral-400 text-lg md:text-xl font-light max-w-2xl mx-auto leading-relaxed mb-12">
      A journey through one of the most remarkable cities of the Indus Valley Civilization — its rise, glory, and legacy that shaped maritime trade in the ancient world.
    </p>
    <div class="reveal delay-600 flex items-center justify-center gap-8 text-sm text-neutral-500">
      <span class="flex items-center gap-2"><i data-lucide="map-pin" class="w-4 h-4 text-blue-500"></i> Gujarat, India</span>
      <span class="flex items-center gap-2"><i data-lucide="clock" class="w-4 h-4 text-purple-500"></i> c. 2400 – 1900 BCE</span>
      <span class="flex items-center gap-2"><i data-lucide="ship" class="w-4 h-4 text-fuchsia-500"></i> Maritime Hub</span>
    </div>
    <div class="reveal delay-800 mt-16 flex items-center justify-center gap-2 text-neutral-600 text-xs">
      <span>Press</span><span class="kbd">→</span><span>to begin</span>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 1: INTRODUCTION ==================== -->
<div class="slide" data-index="1">
  <div class="blob w-[500px] h-[500px] bg-blue-600/8 top-[10%] right-[-100px]"></div>
  <div class="blob w-[400px] h-[400px] bg-purple-600/6 bottom-[5%] left-[-100px]"></div>

  <div class="relative z-10 max-w-6xl mx-auto px-6 w-full grid md:grid-cols-2 gap-12 items-center">
    <div>
      <p class="reveal text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-4">01 — Introduction</p>
      <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-6 leading-[1.1]">
        What was <span class="gradient-text">Lothal?</span>
      </h2>
      <p class="reveal delay-200 text-neutral-400 font-light leading-relaxed mb-6">
        Lothal, meaning <em class="text-neutral-300">"Mound of the Dead"</em> in Gujarati, was one of the most prominent cities of the ancient Indus Valley Civilization. Located along the Bhogava River near the Gulf of Khambhat, it served as a vital link in maritime trade networks.
      </p>
      <p class="reveal delay-300 text-neutral-500 font-light leading-relaxed mb-8">
        While primarily a Harappan site, Lothal's later phases intersect with the early developments of the Vedic period, making it a crucial bridge between two of India's most significant cultural epochs.
      </p>
      <div class="reveal delay-400 flex items-center gap-4">
        <div class="w-10 h-10 rounded-full bg-blue-500/10 flex items-center justify-center">
          <i data-lucide="landmark" class="w-5 h-5 text-blue-400"></i>
        </div>
        <div>
          <p class="text-sm font-medium">UNESCO Tentative List</p>
          <p class="text-xs text-neutral-500">Nominated as World Heritage Site</p>
        </div>
      </div>
    </div>
    <div class="reveal-scale delay-300">
      <div class="img-overlay h-[400px] md:h-[480px]">
        <img src="https://picsum.photos/seed/lothal-ruins/800/600.jpg" alt="Lothal ruins" class="w-full h-full object-cover">
        <div class="absolute bottom-6 left-6 z-10">
          <p class="text-xs font-mono text-neutral-400 uppercase tracking-wider">Archaeological Site</p>
          <p class="text-sm text-white/80 mt-1">Lothal, Gujarat</p>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 2: DISCOVERY ==================== -->
<div class="slide" data-index="2">
  <div class="blob w-[500px] h-[500px] bg-purple-600/8 top-[20%] left-[-100px]"></div>
  <div class="blob w-[300px] h-[300px] bg-fuchsia-600/6 bottom-[10%] right-[10%]"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-6 w-full">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-purple-400 mb-4">02 — Discovery</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-12 leading-[1.1]">
      Unearthing a <span class="gradient-text">Lost City</span>
    </h2>

    <div class="grid md:grid-cols-3 gap-6">
      <div class="info-card p-8 reveal delay-200">
        <div class="w-12 h-12 rounded-2xl bg-purple-500/10 flex items-center justify-center mb-6">
          <i data-lucide="search" class="w-6 h-6 text-purple-400"></i>
        </div>
        <p class="text-xs font-mono uppercase tracking-wider text-neutral-500 mb-2">1954</p>
        <h3 class="text-xl font-medium mb-3">The Discovery</h3>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          Discovered by a team led by archaeologist S.R. Rao during a surface survey. A local villager guided them to a mound where Harappan artifacts were found scattered.
        </p>
      </div>

      <div class="info-card p-8 reveal delay-400">
        <div class="w-12 h-12 rounded-2xl bg-blue-500/10 flex items-center justify-center mb-6">
          <i data-lucide="hard-hat" class="w-6 h-6 text-blue-400"></i>
        </div>
        <p class="text-xs font-mono uppercase tracking-wider text-neutral-500 mb-2">1955 – 1962</p>
        <h3 class="text-xl font-medium mb-3">Excavation Phase</h3>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          Systematic excavation revealed a planned city with a dockyard, bead-making factory, warehouses, and residential quarters spanning approximately 5 hectares.
        </p>
      </div>

      <div class="info-card p-8 reveal delay-600">
        <div class="w-12 h-12 rounded-2xl bg-fuchsia-500/10 flex items-center justify-center mb-6">
          <i data-lucide="trophy" class="w-6 h-6 text-fuchsia-400"></i>
        </div>
        <p class="text-xs font-mono uppercase tracking-wider text-neutral-500 mb-2">Significance</p>
        <h3 class="text-xl font-medium mb-3">Global Recognition</h3>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          Lothal's dockyard was recognized as the world's earliest known, predating any other port structure by over 2,000 years. It revolutionized understanding of ancient maritime trade.
        </p>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 3: TIMELINE ==================== -->
<div class="slide" data-index="3">
  <div class="blob w-[400px] h-[400px] bg-blue-600/8 top-[5%] left-[30%]"></div>
  <div class="blob w-[300px] h-[300px] bg-purple-600/6 bottom-[15%] right-[5%]"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-6 w-full">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-4">03 — Timeline</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-16 leading-[1.1]">
      Through the <span class="gradient-text">Ages</span>
    </h2>

    <div class="relative">
      <!-- Timeline line -->
      <div class="absolute left-6 md:left-1/2 top-0 bottom-0 timeline-line md:-translate-x-[1px]"></div>

      <!-- Event 1 -->
      <div class="relative flex flex-col md:flex-row items-start mb-12 md:mb-16">
        <div class="md:w-1/2 md:pr-16 md:text-right pl-16 md:pl-0">
          <div class="reveal delay-200">
            <p class="text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-2">c. 3700 BCE</p>
            <h3 class="text-lg font-medium mb-2">Early Settlement</h3>
            <p class="text-sm text-neutral-400 font-light leading-relaxed">Pre-Harappan farming community established along the Bhogava River, taking advantage of fertile alluvial soil.</p>
          </div>
        </div>
        <div class="absolute left-3 md:left-1/2 top-1 timeline-dot md:-translate-x-1/2"></div>
        <div class="md:w-1/2 md:pl-16"></div>
      </div>

      <!-- Event 2 -->
      <div class="relative flex flex-col md:flex-row items-start mb-12 md:mb-16">
        <div class="md:w-1/2 md:pr-16"></div>
        <div class="absolute left-3 md:left-1/2 top-1 timeline-dot md:-translate-x-1/2" style="background:#a855f7;box-shadow:0 0 10px rgba(168,85,247,0.5)"></div>
        <div class="md:w-1/2 md:pl-16 pl-16">
          <div class="reveal delay-300">
            <p class="text-[10px] font-mono uppercase tracking-widest text-purple-400 mb-2">c. 2400 – 1900 BCE</p>
            <h3 class="text-lg font-medium mb-2">Mature Harappan Phase</h3>
            <p class="text-sm text-neutral-400 font-light leading-relaxed">Lothal reaches its peak. The dockyard is built, trade networks expand to Mesopotamia, and the city becomes a major manufacturing center.</p>
          </div>
        </div>
      </div>

      <!-- Event 3 -->
      <div class="relative flex flex-col md:flex-row items-start mb-12 md:mb-16">
        <div class="md:w-1/2 md:pr-16 md:text-right pl-16 md:pl-0">
          <div class="reveal delay-400">
            <p class="text-[10px] font-mono uppercase tracking-widest text-fuchsia-400 mb-2">c. 1900 – 1500 BCE</p>
            <h3 class="text-lg font-medium mb-2">Late Harappan / Transitional</h3>
            <p class="text-sm text-neutral-400 font-light leading-relaxed">Gradual decline in urban standards. Overlapping with early Vedic period developments in the region. Cultural continuity persists in craft traditions.</p>
          </div>
        </div>
        <div class="absolute left-3 md:left-1/2 top-1 timeline-dot md:-translate-x-1/2" style="background:#d946ef;box-shadow:0 0 10px rgba(217,70,239,0.5)"></div>
        <div class="md:w-1/2 md:pl-16"></div>
      </div>

      <!-- Event 4 -->
      <div class="relative flex flex-col md:flex-row items-start">
        <div class="md:w-1/2 md:pr-16"></div>
        <div class="absolute left-3 md:left-1/2 top-1 timeline-dot md:-translate-x-1/2" style="background:#64748b;box-shadow:0 0 10px rgba(100,116,139,0.5)"></div>
        <div class="md:w-1/2 md:pl-16 pl-16">
          <div class="reveal delay-500">
            <p class="text-[10px] font-mono uppercase tracking-widest text-neutral-500 mb-2">c. 1500 BCE onwards</p>
            <h3 class="text-lg font-medium mb-2">Abandonment</h3>
            <p class="text-sm text-neutral-400 font-light leading-relaxed">Flooding and changing river courses led to eventual abandonment. The site remained buried until its 20th-century discovery.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 4: THE DOCKYARD ==================== -->
<div class="slide" data-index="4">
  <div class="blob w-[600px] h-[600px] bg-blue-600/10 bottom-[-200px] right-[-200px]"></div>
  <div class="blob w-[400px] h-[400px] bg-cyan-600/6 top-[10%] left-[10%]"></div>

  <div class="relative z-10 max-w-6xl mx-auto px-6 w-full grid md:grid-cols-2 gap-12 items-center">
    <div class="order-2 md:order-1 reveal-scale delay-200">
      <div class="map-container p-8 h-[400px] md:h-[480px] flex flex-col justify-between">
        <div>
          <p class="text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-6">Structural Analysis</p>
          <div class="space-y-4">
            <div class="flex justify-between items-end border-b border-white/5 pb-3">
              <span class="text-sm text-neutral-400">Length</span>
              <span class="text-2xl font-medium">214<span class="text-sm text-neutral-500 ml-1">m</span></span>
            </div>
            <div class="flex justify-between items-end border-b border-white/5 pb-3">
              <span class="text-sm text-neutral-400">Width</span>
              <span class="text-2xl font-medium">36<span class="text-sm text-neutral-500 ml-1">m</span></span>
            </div>
            <div class="flex justify-between items-end border-b border-white/5 pb-3">
              <span class="text-sm text-neutral-400">Depth</span>
              <span class="text-2xl font-medium">4.5<span class="text-sm text-neutral-500 ml-1">m</span></span>
            </div>
            <div class="flex justify-between items-end border-b border-white/5 pb-3">
              <span class="text-sm text-neutral-400">Est. Capacity</span>
              <span class="text-2xl font-medium">30–60<span class="text-sm text-neutral-500 ml-1">ships</span></span>
            </div>
            <div class="flex justify-between items-end">
              <span class="text-sm text-neutral-400">Period</span>
              <span class="text-2xl font-medium">2400<span class="text-sm text-neutral-500 ml-1">BCE</span></span>
            </div>
          </div>
        </div>
        <div class="flex items-center gap-2 text-xs text-neutral-500 mt-6">
          <i data-lucide="info" class="w-3 h-3"></i>
          <span>Dimensions based on S.R. Rao's excavations</span>
        </div>
      </div>
    </div>

    <div class="order-1 md:order-2">
      <p class="reveal text-[10px] font-mono uppercase tracking-widest text-cyan-400 mb-4">04 — The Dockyard</p>
      <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-6 leading-[1.1]">
        World's Earliest <span class="gradient-text">Known Port</span>
      </h2>
      <p class="reveal delay-200 text-neutral-400 font-light leading-relaxed mb-6">
        The Lothal dockyard is arguably the most significant discovery at the site — a sophisticated artificial basin connected to the Gulf of Khambhat via an inlet channel. It demonstrates an advanced understanding of hydrology and tidal mechanics.
      </p>
      <div class="reveal delay-300 space-y-4">
        <div class="flex items-start gap-3">
          <div class="w-6 h-6 rounded-full bg-blue-500/10 flex items-center justify-center flex-shrink-0 mt-0.5">
            <i data-lucide="check" class="w-3 h-3 text-blue-400"></i>
          </div>
          <p class="text-sm text-neutral-400 font-light">Lock-gate system to manage water levels during tidal changes</p>
        </div>
        <div class="flex items-start gap-3">
          <div class="w-6 h-6 rounded-full bg-blue-500/10 flex items-center justify-center flex-shrink-0 mt-0.5">
            <i data-lucide="check" class="w-3 h-3 text-blue-400"></i>
          </div>
          <p class="text-sm text-neutral-400 font-light">Warehouse complex adjacent for cargo storage and inspection</p>
        </div>
        <div class="flex items-start gap-3">
          <div class="w-6 h-6 rounded-full bg-blue-500/10 flex items-center justify-center flex-shrink-0 mt-0.5">
            <i data-lucide="check" class="w-3 h-3 text-blue-400"></i>
          </div>
          <p class="text-sm text-neutral-400 font-light">Berthing facilities for repairing and loading vessels</p>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 5: URBAN PLANNING ==================== -->
<div class="slide" data-index="5">
  <div class="blob w-[500px] h-[500px] bg-purple-600/8 top-[5%] right-[5%]"></div>
  <div class="blob w-[300px] h-[300px] bg-blue-600/6 bottom-[20%] left-[10%]"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-6 w-full">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-purple-400 mb-4">05 — Urban Planning</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-12 leading-[1.1]">
      A City of <span class="gradient-text">Precision</span>
    </h2>

    <div class="grid md:grid-cols-2 gap-6">
      <div class="info-card p-8 reveal delay-200">
        <div class="flex items-center gap-4 mb-5">
          <div class="w-12 h-12 rounded-2xl bg-purple-500/10 flex items-center justify-center">
            <i data-lucide="grid-3x3" class="w-6 h-6 text-purple-400"></i>
          </div>
          <h3 class="text-lg font-medium">Grid Layout</h3>
        </div>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          The city followed a strict grid pattern with streets running north-south and east-west, typically 12–18 meters wide. Each block contained multiple houses with uniform planning.
        </p>
      </div>

      <div class="info-card p-8 reveal delay-300">
        <div class="flex items-center gap-4 mb-5">
          <div class="w-12 h-12 rounded-2xl bg-blue-500/10 flex items-center justify-center">
            <i data-lucide="droplets" class="w-6 h-6 text-blue-400"></i>
          </div>
          <h3 class="text-lg font-medium">Drainage System</h3>
        </div>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          Sophisticated covered drains ran along streets. Each house had its own bathroom with terracotta pipes connecting to the main sewer — a feat unmatched for millennia.
        </p>
      </div>

      <div class="info-card p-8 reveal delay-400">
        <div class="flex items-center gap-4 mb-5">
          <div class="w-12 h-12 rounded-2xl bg-fuchsia-500/10 flex items-center justify-center">
            <i data-lucide="home" class="w-6 h-6 text-fuchsia-400"></i>
          </div>
          <h3 class="text-lg font-medium">Architecture</h3>
        </div>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          Houses were built of baked bricks with flat roofs. They featured courtyards, private wells, and sometimes multiple stories. Floors were paved and walls often plastered.
        </p>
      </div>

      <div class="info-card p-8 reveal delay-500">
        <div class="flex items-center gap-4 mb-5">
          <div class="w-12 h-12 rounded-2xl bg-emerald-500/10 flex items-center justify-center">
            <i data-lucide="shield" class="w-6 h-6 text-emerald-400"></i>
          </div>
          <h3 class="text-lg font-medium">Citadel & Lower Town</h3>
        </div>
        <p class="text-sm text-neutral-400 font-light leading-relaxed">
          The city was divided into an elevated citadel (for rulers and administration) and a lower town (for craftsmen and merchants), protected by thick mud-brick fortifications.
        </p>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 6: TRADE & ECONOMY ==================== -->
<div class="slide" data-index="6">
  <div class="blob w-[500px] h-[500px] bg-blue-600/8 bottom-[-100px] left-[20%]"></div>
  <div class="blob w-[400px] h-[400px] bg-fuchsia-600/6 top-[5%] right-[15%]"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-6 w-full">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-4">06 — Trade & Economy</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-6 leading-[1.1]">
      Gateway to the <span class="gradient-text">Ancient World</span>
    </h2>
    <p class="reveal delay-200 text-neutral-400 font-light leading-relaxed mb-12 max-w-3xl">
      Lothal was the trade hub of the Indus Valley, serving as the primary port for exports to West Asia and the Persian Gulf. Its economy was driven by manufacturing, maritime commerce, and agriculture.
    </p>

    <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-10">
      <div class="info-card stat-card reveal delay-200">
        <p class="text-3xl md:text-4xl font-medium gradient-text mb-2">5000+</p>
        <p class="text-xs text-neutral-500 uppercase tracking-wider">Years Old</p>
      </div>
      <div class="info-card stat-card reveal delay-300">
        <p class="text-3xl md:text-4xl font-medium gradient-text mb-2">3000+</p>
        <p class="text-xs text-neutral-500 uppercase tracking-wider">km Trade Route</p>
      </div>
      <div class="info-card stat-card reveal delay-400">
        <p class="text-3xl md:text-4xl font-medium gradient-text mb-2">200+</p>
        <p class="text-xs text-neutral-500 uppercase tracking-wider">Seals Found</p>
      </div>
      <div class="info-card stat-card reveal delay-500">
        <p class="text-3xl md:text-4xl font-medium gradient-text mb-2">12+</p>
        <p class="text-xs text-neutral-500 uppercase tracking-wider">Trade Partners</p>
      </div>
    </div>

    <div class="grid md:grid-cols-2 gap-6">
      <div class="reveal delay-500">
        <p class="text-sm font-medium text-green-400 mb-3 flex items-center gap-2"><i data-lucide="arrow-up-right" class="w-4 h-4"></i> Exports</p>
        <div class="flex flex-wrap gap-2">
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Beads & Jewellery</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Ivory Products</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Cotton Textiles</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Copper Tools</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Shell Objects</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Pottery</span>
        </div>
      </div>
      <div class="reveal delay-600">
        <p class="text-sm font-medium text-orange-400 mb-3 flex items-center gap-2"><i data-lucide="arrow-down-left" class="w-4 h-4"></i> Imports</p>
        <div class="flex flex-wrap gap-2">
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Gold from Mesopotamia</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Copper from Oman</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Lapis Lazuli</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Tin from Afghanistan</span>
          <span class="px-3 py-1.5 rounded-full bg-white/5 border border-white/8 text-xs text-neutral-300">Jade</span>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 7: BEAD MAKING ==================== -->
<div class="slide" data-index="7">
  <div class="blob w-[500px] h-[500px] bg-fuchsia-600/8 top-[10%] left-[5%]"></div>
  <div class="blob w-[300px] h-[300px] bg-blue-600/6 bottom-[15%] right-[10%]"></div>

  <div class="relative z-10 max-w-6xl mx-auto px-6 w-full grid md:grid-cols-2 gap-12 items-center">
    <div>
      <p class="reveal text-[10px] font-mono uppercase tracking-widest text-fuchsia-400 mb-4">07 — Craftsmanship</p>
      <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-6 leading-[1.1]">
        The Bead <span class="gradient-text">Factory</span>
      </h2>
      <p class="reveal delay-200 text-neutral-400 font-light leading-relaxed mb-6">
        Lothal housed the largest bead-making facility in the ancient world. Artisans here produced extraordinarily fine micro-beads — some as small as <span class="text-white font-medium">0.25mm</span> in diameter — that were exported across the known world.
      </p>
      <p class="reveal delay-300 text-neutral-500 font-light leading-relaxed mb-8">
        The factory used a remarkable variety of materials: carnelian, agate, jasper, lapis lazuli, steatite, shell, bone, and even gold. The precision of their lapidary work would not be matched until the Renaissance.
      </p>

      <div class="reveal delay-400 grid grid-cols-3 gap-4">
        <div class="text-center">
          <p class="text-2xl font-medium text-fuchsia-400">3</p>
          <p class="text-xs text-neutral-500 mt-1">Kilns Found</p>
        </div>
        <div class="text-center">
          <p class="text-2xl font-medium text-purple-400">12+</p>
          <p class="text-xs text-neutral-500 mt-1">Material Types</p>
        </div>
        <div class="text-center">
          <p class="text-2xl font-medium text-blue-400">0.25</p>
          <p class="text-xs text-neutral-500 mt-1">mm Min Bead</p>
        </div>
      </div>
    </div>

    <div class="reveal-scale delay-300">
      <div class="img-overlay h-[350px] md:h-[450px]">
        <img src="https://picsum.photos/seed/ancient-beads-craft/800/700.jpg" alt="Ancient bead work" class="w-full h-full object-cover">
        <div class="absolute bottom-6 left-6 z-10">
          <p class="text-xs font-mono text-neutral-400 uppercase tracking-wider">Artisan Workshop</p>
          <p class="text-sm text-white/80 mt-1">Reconstructed bead-making process</p>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 8: VEDIC CONNECTION ==================== -->
<div class="slide" data-index="8">
  <div class="blob w-[600px] h-[600px] bg-blue-600/8 top-[-100px] right-[-100px]"></div>
  <div class="blob w-[400px] h-[400px] bg-purple-600/6 bottom-[-50px] left-[10%]"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-6 w-full">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-4">08 — Vedic Context</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-6 leading-[1.1]">
      Lothal & the <span class="gradient-text">Later Vedic Period</span>
    </h2>
    <p class="reveal delay-200 text-neutral-400 font-light leading-relaxed mb-12 max-w-3xl">
      As the Harappan civilization waned around 1900 BCE, the Indian subcontinent transitioned into the early and later Vedic periods. Lothal's story bridges these two worlds.
    </p>

    <div class="space-y-6">
      <div class="info-card p-6 md:p-8 reveal delay-300 flex items-start gap-5">
        <div class="w-10 h-10 rounded-xl bg-blue-500/10 flex items-center justify-center flex-shrink-0">
          <i data-lucide="git-branch" class="w-5 h-5 text-blue-400"></i>
        </div>
        <div>
          <h3 class="text-lg font-medium mb-2">Cultural Continuity</h3>
          <p class="text-sm text-neutral-400 font-light leading-relaxed">
            Archaeological evidence shows that while urban features declined, many craft traditions — especially bead-making and metallurgy — continued uninterrupted, suggesting population continuity rather than displacement.
          </p>
        </div>
      </div>

      <div class="info-card p-6 md:p-8 reveal delay-400 flex items-start gap-5">
        <div class="w-10 h-10 rounded-xl bg-purple-500/10 flex items-center justify-center flex-shrink-0">
          <i data-lucide="book-open" class="w-5 h-5 text-purple-400"></i>
        </div>
        <div>
          <h3 class="text-lg font-medium mb-2">Vedic References to Sea Trade</h3>
          <p class="text-sm text-neutral-400 font-light leading-relaxed">
            The Later Vedic texts (c. 1000–600 BCE) contain references to maritime activities and trade guilds (śreṇi). The knowledge of sea routes likely persisted from Harappan times through oral traditions.
          </p>
        </div>
      </div>

      <div class="info-card p-6 md:p-8 reveal delay-500 flex items-start gap-5">
        <div class="w-10 h-10 rounded-xl bg-fuchsia-500/10 flex items-center justify-center flex-shrink-0">
          <i data-lucide="map" class="w-5 h-5 text-fuchsia-400"></i>
        </div>
        <div>
          <h3 class="text-lg font-medium mb-2">The Sarasvatī Debate</h3>
          <p class="text-sm text-neutral-400 font-light leading-relaxed">
            Some scholars connect Lothal's river (the now-dried Bhogava, possibly a tributary of the Sarasvatī) to Vedic geography. The drying of these rivers may have prompted migrations described in Vedic literature.
          </p>
        </div>
      </div>

      <div class="info-card p-6 md:p-8 reveal delay-600 flex items-start gap-5">
        <div class="w-10 h-10 rounded-xl bg-emerald-500/10 flex items-center justify-center flex-shrink-0">
          <i data-lucide="scale" class="w-5 h-5 text-emerald-400"></i>
        </div>
        <div>
          <h3 class="text-lg font-medium mb-2">Weights & Measures Legacy</h3>
          <p class="text-sm text-neutral-400 font-light leading-relaxed">
            The standardized weight system found at Lothal (following the Harappan 16-unit ratio) shows remarkable parallels with later Vedic and early historical weight systems, indicating institutional memory across centuries.
          </p>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 9: DECLINE ==================== -->
<div class="slide" data-index="9">
  <div class="blob w-[500px] h-[500px] bg-red-600/6 top-[10%] left-[20%]"></div>
  <div class="blob w-[400px] h-[400px] bg-orange-600/5 bottom-[10%] right-[10%]"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-6 w-full text-center">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-red-400 mb-4">09 — Decline</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-6 leading-[1.1]">
      The Fall of <span class="gradient-text">Lothal</span>
    </h2>
    <p class="reveal delay-200 text-neutral-400 font-light leading-relaxed max-w-2xl mx-auto mb-16">
      No single catastrophe destroyed Lothal. Instead, a combination of natural and human factors gradually eroded the city's vitality over several centuries.
    </p>

    <div class="grid md:grid-cols-4 gap-6">
      <div class="reveal delay-200 group">
        <div class="w-16 h-16 rounded-2xl bg-red-500/10 flex items-center justify-center mx-auto mb-5 group-hover:scale-110 transition-transform duration-500">
          <i data-lucide="waves" class="w-7 h-7 text-red-400"></i>
        </div>
        <h3 class="text-base font-medium mb-2">Flooding</h3>
        <p class="text-xs text-neutral-500 font-light leading-relaxed">
          Repeated floods around 1900 BCE silted the dockyard and destroyed infrastructure
        </p>
      </div>

      <div class="reveal delay-400 group">
        <div class="w-16 h-16 rounded-2xl bg-orange-500/10 flex items-center justify-center mx-auto mb-5 group-hover:scale-110 transition-transform duration-500">
          <i data-lucide="wind" class="w-7 h-7 text-orange-400"></i>
        </div>
        <h3 class="text-base font-medium mb-2">River Shift</h3>
        <p class="text-xs text-neutral-500 font-light leading-relaxed">
          The Bhogava River changed course, cutting off Lothal from the sea and trade routes
        </p>
      </div>

      <div class="reveal delay-600 group">
        <div class="w-16 h-16 rounded-2xl bg-yellow-500/10 flex items-center justify-center mx-auto mb-5 group-hover:scale-110 transition-transform duration-500">
          <i data-lucide="sun" class="w-7 h-7 text-yellow-400"></i>
        </div>
        <h3 class="text-base font-medium mb-2">Climate Change</h3>
        <p class="text-xs text-neutral-500 font-light leading-relaxed">
          Drought conditions reduced agricultural output, weakening the economic base
        </p>
      </div>

      <div class="reveal delay-800 group">
        <div class="w-16 h-16 rounded-2xl bg-neutral-500/10 flex items-center justify-center mx-auto mb-5 group-hover:scale-110 transition-transform duration-500">
          <i data-lucide="users" class="w-7 h-7 text-neutral-400"></i>
        </div>
        <h3 class="text-base font-medium mb-2">Population Loss</h3>
        <p class="text-xs text-neutral-500 font-light leading-relaxed">
          Gradual out-migration to more viable locations, leaving the city underpopulated
        </p>
      </div>
    </div>
  </div>
</div>


<!-- ==================== SLIDE 10: LEGACY ==================== -->
<div class="slide" data-index="10">
  <div class="blob w-[600px] h-[600px] bg-blue-600/10 bottom-[-200px] left-[30%]"></div>
  <div class="blob w-[500px] h-[500px] bg-purple-600/8 top-[-100px] right-[-100px]"></div>

  <div class="relative z-10 max-w-4xl mx-auto px-6 w-full text-center">
    <p class="reveal text-[10px] font-mono uppercase tracking-widest text-blue-400 mb-4">10 — Legacy</p>
    <h2 class="reveal delay-100 text-4xl md:text-5xl font-medium tracking-tight mb-8 leading-[1.1]">
      Echoes in <span class="gradient-text">Time</span>
    </h2>

    <div class="reveal delay-200 mb-12">
      <span class="quote-mark block -mb-16">"</span>
      <blockquote class="text-xl md:text-2xl text-neutral-300 font-light leading-relaxed italic">
        Lothal stands as a testament to the ingenuity of ancient Indian civilization — a city that mastered the seas long before the Phoenicians, built drainage systems that modern cities struggle to match, and created art that still inspires awe.
      </blockquote>
      <p class="text-sm text-neutral-500 mt-4">— S.R. Rao, Archaeologist</p>
    </div>

    <div class="reveal delay-400 grid grid-cols-3 gap-4 mb-12">
      <div class="info-card p-6 text-center">
        <div class="w-10 h-10 rounded-xl bg-blue-500/10 flex items-center justify-center mx-auto mb-3">
          <i data-lucide="museum" class="w-5 h-5 text-blue-400"></i>
        </div>
        <p class="text-sm font-medium mb-1">Archaeological Museum</p>
        <p class="text-xs text-neutral-500 font-light">On-site museum displaying 800+ artifacts</p>
      </div>
      <div class="info-card p-6 text-center">
        <div class="w-10 h-10 rounded-xl bg-purple-500/10 flex items-center justify-center mx-auto mb-3">
          <i data-lucide="graduation-cap" class="w-5 h-5 text-purple-400"></i>
        </div>
        <p class="text-sm font-medium mb-1">Academic Research</p>
        <p class="text-xs text-neutral-500 font-light">Subject of ongoing global scholarly study</p>
      </div>
      <div class="info-card p-6 text-center">
        <div class="w-10 h-10 rounded-xl bg-fuchsia-500/10 flex items-center justify-center mx-auto mb-3">
          <i data-lucide="globe" class="w-5 h-5 text-fuchsia-400"></i>
        </div>
        <p class="text-sm font-medium mb-1">World Heritage</p>
        <p class="text-xs text-neutral-500 font-light">UNESCO Tentative List since 2014</p>
      </div>
    </div>

    <div class="reveal delay-600">
      <p class="text-neutral-500 text-sm font-light leading-relaxed max-w-2xl mx-auto mb-8">
        From its revolutionary dockyard to its exquisite micro-beads, from its grid-planned streets to its far-reaching trade networks — Lothal reminds us that the ancient world was far more connected, innovative, and sophisticated than we often imagine.
      </p>
      <div class="inline-flex items-center gap-3 px-6 py-3 rounded-full bg-white/5 border border-white/10 text-xs text-neutral-400">
        <span class="w-2 h-2 rounded-full bg-green-500 relative"><span class="absolute inset-0 rounded-full bg-green-500 ping"></span></span>
        Open to visitors · Saragwala, Gujarat · Daily 10:00 AM – 5:00 PM
      </div>
    </div>
  </div>
</div>


<!-- ==================== JAVASCRIPT ==================== -->
<script>
  // Initialize Lucide icons
  lucide.createIcons();

  const slides = document.querySelectorAll('.slide');
  const dots = document.querySelectorAll('.nav-dot');
  const progressBar = document.getElementById('progress-bar');
  const currentEl = document.getElementById('slide-current');
  const totalEl = document.getElementById('slide-total');
  const totalSlides = slides.length;
  let currentSlide = 0;
  let isAnimating = false;

  totalEl.textContent = String(totalSlides).padStart(2, '0');

  function goToSlide(index) {
    if (isAnimating || index === currentSlide || index < 0 || index >= totalSlides) return;
    isAnimating = true;

    // Deactivate current
    slides[currentSlide].classList.remove('active');
    dots[currentSlide].classList.remove('active');

    // Reset reveal animations on leaving slide
    slides[currentSlide].querySelectorAll('.reveal, .reveal-left, .reveal-right, .reveal-scale').forEach(el => {
      // Force reflow trick isn't needed since we're hiding via .active
    });

    currentSlide = index;

    // Activate new
    slides[currentSlide].classList.add('active');
    dots[currentSlide].classList.add('active');

    // Update progress
    const progress = ((currentSlide + 1) / totalSlides) * 100;
    progressBar.style.width = progress + '%';
    currentEl.textContent = String(currentSlide + 1).padStart(2, '0');

    setTimeout(() => { isAnimating = false; }, 800);
  }

  function nextSlide() { goToSlide(currentSlide + 1); }
  function prevSlide() { goToSlide(currentSlide - 1); }

  // Keyboard navigation
  document.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') {
      e.preventDefault();
      nextSlide();
    } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
      e.preventDefault();
      prevSlide();
    }
  });

  // Dot navigation
  dots.forEach(dot => {
    dot.addEventListener('click', () => {
      const index = parseInt(dot.dataset.slide);
      goToSlide(index);
    });
  });

  // Touch/swipe support
  let touchStartX = 0;
  let touchStartY = 0;
  document.addEventListener('touchstart', (e) => {
    touchStartX = e.changedTouches[0].screenX;
    touchStartY = e.changedTouches[0].screenY;
  }, { passive: true });

  document.addEventListener('touchend', (e) => {
    const dx = e.changedTouches[0].screenX - touchStartX;
    const dy = e.changedTouches[0].screenY - touchStartY;
    if (Math.abs(dx) > Math.abs(dy) && Math.abs(dx) > 50) {
      if (dx < 0) nextSlide();
      else prevSlide();
    }
  }, { passive: true });

  // Mouse wheel
  let wheelTimeout = false;
  document.addEventListener('wheel', (e) => {
    if (wheelTimeout) return;
    wheelTimeout = true;
    if (e.deltaY > 0) nextSlide();
    else prevSlide();
    setTimeout(() => { wheelTimeout = false; }, 1000);
  }, { passive: true });

  // Mouse move parallax on title slide
  const titleSlide = slides[0];
  titleSlide.addEventListener('mousemove', (e) => {
    const rect = titleSlide.getBoundingClientRect();
    const x = (e.clientX - rect.left) / rect.width - 0.5;
    const y = (e.clientY - rect.top) / rect.height - 0.5;
    const blobs = titleSlide.querySelectorAll('.blob');
    blobs.forEach((blob, i) => {
      const speed = (i + 1) * 15;
      blob.style.transform = `translate(${x * speed}px, ${y * speed}px)`;
    });
  });
</script>

</body>
</html>
