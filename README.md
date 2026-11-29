# MRINDIANX2AHUB
This website saw information about Mr indian x2a channel. this website is official website or MR INDIAN X2A YOUTUBE CHANNEL
<title id="pageTitle">MR.INDIAN X2A Hub (@MRINDIANX2A) | Gaming &amp; Shorts, Music &amp; Beats, GK &amp; Kisan Info</title>
  <link id="siteFavicon" rel="icon" type="image/svg+xml" href="" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="httAps://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            paper: 'var(--x2a-paper, #FAF8F5)',
            paperCard: 'var(--x2a-card, #FFFFFF)',
            warmBorder: 'var(--x2a-border, #E7E2D8)',
            ink: 'var(--x2a-ink, #18181B)',
            inkMuted: 'var(--x2a-muted, #52525B)',
            ytRed: 'var(--x2a-red, #DC2626)',
            warmOrange: 'var(--x2a-orange, #EA580C)',
            electricIndigo: 'var(--x2a-indigo, #4F46E5)',
          },
          boxShadow: {
            editorial: '0 10px 30px -12px rgba(24, 24, 27, 0.08)',
            editorialHover: '0 18px 38px -12px rgba(79, 70, 229, 0.14)',
            ytSoft: '0 10px 24px -8px rgba(220, 38, 38, 0.25)',
          },
        },
      },
    };
  </script>
  <style>
    :root {
      --x2a-paper: #FAF8F5;
      --x2a-card: #FFFFFF;
      --x2a-border: #E7E2D8;
      --x2a-ink: #18181B;
      --x2a-muted: #52525B;
      --x2a-red: #DC2626;
      --x2a-orange: #EA580C;
      --x2a-indigo: #4F46E5;
    }

    /* Warm paper surface with subtle editorial dot grid */
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: var(--x2a-paper);
      color: var(--x2a-ink);
      background-image: radial-gradient(rgba(24, 24, 27, 0.07) 1px, transparent 1px);
      background-size: 24px 24px;
      overflow-x: hidden;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    .x2a-surface {
      background-color: var(--x2a-card);
      border-color: var(--x2a-border);
      color: var(--x2a-ink);
    }

    .x2a-subsurface {
      background-color: var(--x2a-paper);
      border-color: var(--x2a-border);
    }

    .x2a-muted {
      color: var(--x2a-muted);
    }

    .card-lift {
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1),
                  border-color 0.24s ease,
                  box-shadow 0.24s ease;
    }

    .card-lift:hover {
      transform: translateY(-4px);
    }

    @keyframes modalPopIn {
      from {
        opacity: 0;
        transform: scale(0.96) translateY(8px);
      }
      to {
        opacity: 1;
        transform: scale(1) translateY(0);
      }
    }

    .modal-animate {
      animation: modalPopIn 0.2s ease-out forwards;
    }

    @keyframes drawerSlideIn {
      from {
        opacity: 0.7;
        transform: translateX(100%);
      }
      to {
        opacity: 1;
        transform: translateX(0);
      }
    }

    .drawer-animate {
      animation: drawerSlideIn 0.24s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-indigo-600 selection:text-white">

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 w-full backdrop-blur-md border-b border-[var(--x2a-border)] bg-[var(--x2a-paper)]/90">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2 sm:gap-3">
      <!-- Brand Mark -->
      <a href="#top" class="flex items-center gap-2.5 group min-w-0">
        <div class="truncate">
          <span id="navChannelName" class="font-extrabold tracking-tight text-sm sm:text-base text-[var(--x2a-ink)] group-hover:text-[var(--x2a-indigo)] transition-colors">
            MR INDIAN X2A
          </span>
          <span id="navChannelHandle" class="hidden sm:inline-block ml-1.5 text-xs font-bold text-[var(--x2a-orange)]">@MRINDIANX2A</span>
        </div>
      </a>

      <!-- Desktop Navigation Links -->
      <nav class="hidden lg:flex items-center gap-5 text-sm font-semibold text-[var(--x2a-muted)]">
        <a id="navLinkFeed" href="#feed" class="hover:text-[var(--x2a-ink)] transition-colors">Showcase Feed</a>
        <a id="navLinkHighlights" href="#highlights" class="hover:text-[var(--x2a-ink)] transition-colors">Pillars &amp; Milestones</a>
        <a id="navLinkCommunity" href="#community" class="hover:text-[var(--x2a-ink)] transition-colors">Poll &amp; Ideas</a>
      </nav>

      <!-- Auth / Admin Controls + YouTube CTA -->
      <div class="flex items-center gap-2 shrink-0">
        <!-- Signed-out state -->
        <button
          id="openLoginBtn"
          type="button"
          class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-extrabold x2a-surface border hover:border-[var(--x2a-indigo)] hover:text-[var(--x2a-indigo)] transition-all cursor-pointer active:scale-95"
        >
          <span>🔐</span>
          <span>Admin Login</span>
        </button>

        <!-- Signed-in state -->
        <div id="adminActiveControls" class="hidden items-center gap-1.5 sm:gap-2">
          <span class="hidden md:inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-full text-[11px] font-extrabold bg-emerald-50 text-emerald-700 border border-emerald-200">
            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
            Admin Mode Active
          </span>
          <button
            id="openStudioBtn"
            type="button"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-extrabold bg-[var(--x2a-indigo)] hover:opacity-95 text-white shadow-sm transition-all cursor-pointer active:scale-95"
          >
            <span>⚙️</span>
            <span>Admin Studio</span>
          </button>
          <button
            id="logoutAdminBtn"
            type="button"
            title="Sign out of Admin Mode"
            class="inline-flex items-center gap-1 px-2.5 py-2 rounded-xl text-xs font-extrabold x2a-surface border hover:border-[var(--x2a-red)] hover:text-[var(--x2a-red)] transition-all cursor-pointer active:scale-95"
          >
            <span>Logout</span>
          </button>
        </div>

        <a
          id="headerYoutubeBtn"
          href="https://www.youtube.com/@MRINDIANX2A"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-[var(--x2a-red)] hover:opacity-95 text-white shadow-ytSoft transition-all active:scale-95"
        >
          <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
          </svg>
          <span class="hidden sm:inline">YouTube</span>
        </a>
      </div>
    </div>
  </header>

  <!-- Quick Admin Banner (visible when Admin Mode is active) -->
  <div id="adminQuickBar" class="hidden bg-indigo-600 text-white border-b border-indigo-700">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2 text-xs">
      <div class="flex items-center gap-2 font-bold">
        <span>✨ Admin Mode Active:</span>
        <span class="opacity-90">Puri website me kuch bhi badlo — sab kuch automatic save hota hai.</span>
      </div>
      <div class="flex items-center gap-2">
        <button
          type="button"
          data-studio-tab="site"
          class="quick-studio-jump px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 font-extrabold cursor-pointer"
        >
          Hero &amp; Stats
        </button>
        <button
          type="button"
          data-studio-tab="drops"
          class="quick-studio-jump px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 font-extrabold cursor-pointer"
        >
          + Add / Edit Drops
        </button>
        <button
          type="button"
          data-studio-tab="theme"
          class="quick-studio-jump px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 font-extrabold cursor-pointer"
        >
          Theme &amp; Sections
        </button>
      </div>
    </div>
  </div>

  <main id="top" class="flex-1">
    <!-- Hero Section -->
    <section id="heroSection" class="relative overflow-hidden pt-10 pb-14 sm:pt-16 sm:pb-20 border-b border-[var(--x2a-border)]">
      <!-- Subtle Warm Editorial Glows -->
      <div class="pointer-events-none absolute -top-20 right-1/4 w-80 h-80 rounded-full bg-orange-200/50 blur-3xl"></div>
      <div class="pointer-events-none absolute top-20 -left-16 w-72 h-72 rounded-full bg-indigo-200/45 blur-3xl"></div>

      <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl mx-auto text-center">
          <!-- Creator Identity Badges -->
          <div class="flex flex-wrap items-center justify-center gap-2.5 mb-6">
            <span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full text-xs font-bold x2a-surface border shadow-xs">
              <span class="w-2 h-2 rounded-full bg-[var(--x2a-red)]"></span>
              <span id="heroHandleBadge">@MRINDIANX2A</span>
            </span>
            <span id="heroSubBadge" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full text-xs font-bold bg-orange-50 text-[var(--x2a-orange)] border border-orange-200">
              Indian x2a · Indian x2a Musics
            </span>
            <a
              id="heroInstagramLink"
              href="https://www.instagram.com/rraghu_84_"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full text-xs font-bold bg-indigo-50 hover:bg-indigo-100 text-[var(--x2a-indigo)] border border-indigo-200 transition-colors"
            >
              <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <rect width="20" height="20" x="2" y="2" rx="5" ry="5"/>
                <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/>
                <line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/>
              </svg>
              <span id="heroInstagramLabel">Instagram @rraghu_84_</span>
            </a>
          </div>

          <!-- Main Headline -->
          <h1 id="heroHeadline" class="text-4xl sm:text-6xl lg:text-7xl font-black tracking-tight text-[var(--x2a-ink)] leading-[1.06]">
            MR INDIAN
            <span class="bg-gradient-to-r from-[var(--x2a-red)] via-[var(--x2a-orange)] to-[var(--x2a-indigo)] bg-clip-text text-transparent">
              X2A
            </span>
          </h1>

          <!-- Tagline -->
          <p id="heroSubheadline" class="mt-5 text-base sm:text-lg lg:text-xl x2a-muted max-w-3xl mx-auto leading-relaxed font-medium">
            Punchy <span class="text-[var(--x2a-ink)] font-bold underline decoration-[var(--x2a-orange)]/50 decoration-2">gaming &amp; Shorts</span>, original
            <span class="text-[var(--x2a-ink)] font-bold underline decoration-[var(--x2a-indigo)]/50 decoration-2">music &amp; beats</span>, helpful
            <span class="text-[var(--x2a-ink)] font-bold underline decoration-[var(--x2a-red)]/50 decoration-2">GK &amp; Kisan info</span>, and lively
            <span class="text-[var(--x2a-ink)] font-bold">collabs &amp; balls</span> highlights in one bright creator hub.
          </p>

          <!-- Primary CTAs -->
          <div class="mt-8 flex flex-col sm:flex-row items-center justify-center gap-3.5">
            <a
              id="heroPrimaryCta"
              href="https://www.youtube.com/@MRINDIANX2A"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-2xl text-sm sm:text-base font-extrabold bg-[var(--x2a-red)] hover:opacity-95 text-white shadow-ytSoft transition-all active:scale-[0.98]"
            >
              <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
              </svg>
              <span id="heroPrimaryCtaText">Visit @MRINDIANX2A on YouTube</span>
            </a>

            <a
              id="heroSecondaryCta"
              href="#feed"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-2xl text-sm sm:text-base font-bold x2a-surface hover:bg-indigo-50/60 border hover:border-[var(--x2a-indigo)]/40 shadow-editorial transition-all"
            >
              <span id="heroSecondaryCtaText">Browse Showcase</span>
              <span aria-hidden="true">↓</span>
            </a>
          </div>

          <!-- Live Creator Stats Strip (Admin Editable) -->
          <div id="heroStatsGrid" class="mt-10 grid grid-cols-2 sm:grid-cols-4 gap-3 text-left">
            <!-- Populated dynamically via JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- Interactive Category Filter & Curated Content Section -->
    <section id="feed" class="py-14 sm:py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-8">
          <div>
            <span id="feedEyebrow" class="text-xs font-extrabold uppercase tracking-widest text-[var(--x2a-orange)]">Editorial Feed</span>
            <h2 id="feedHeading" class="mt-1.5 text-2xl sm:text-4xl font-black tracking-tight text-[var(--x2a-ink)]">
              Featured Videos, Beats &amp; Updates
            </h2>
            <p id="feedSubheading" class="mt-2 text-sm sm:text-base x2a-muted max-w-2xl">
              Switch categories to explore gaming clips, original music, GK &amp; Kisan guides, and collabs &amp; balls highlights. Click any card for a preview.
            </p>
          </div>
          <div class="flex items-center gap-2.5 self-start md:self-auto">
            <button
              id="quickAddDropBtn"
              type="button"
              class="hidden items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-extrabold bg-[var(--x2a-indigo)] text-white shadow-sm hover:opacity-95 cursor-pointer"
            >
              <span>+ Add Drop</span>
            </button>
            <div id="resultsCount" class="text-xs sm:text-sm font-bold text-[var(--x2a-ink)] x2a-surface border px-3.5 py-2 rounded-xl shadow-xs">
              Showing all highlights
            </div>
          </div>
        </div>

        <!-- Category Filter Tabs -->
        <div id="filterTabs" role="tablist" aria-label="Content categories" class="flex flex-wrap items-center gap-2.5 mb-8">
          <button
            type="button"
            role="tab"
            aria-selected="true"
            data-category="All"
            class="filter-btn active px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold transition-all cursor-pointer bg-[var(--x2a-ink)] text-white shadow-sm"
          >
            All
          </button>
          <button
            type="button"
            role="tab"
            aria-selected="false"
            data-category="Gaming & Shorts"
            class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer x2a-surface border hover:border-[var(--x2a-red)] hover:text-[var(--x2a-red)]"
          >
            Gaming &amp; Shorts
          </button>
          <button
            type="button"
            role="tab"
            aria-selected="false"
            data-category="Music & Beats"
            class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer x2a-surface border hover:border-[var(--x2a-indigo)] hover:text-[var(--x2a-indigo)]"
          >
            Music &amp; Beats
          </button>
          <button
            type="button"
            role="tab"
            aria-selected="false"
            data-category="GK & Kisan Info"
            class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer x2a-surface border hover:border-[var(--x2a-orange)] hover:text-[var(--x2a-orange)]"
          >
            GK &amp; Kisan Info
          </button>
          <button
            type="button"
            role="tab"
            aria-selected="false"
            data-category="Collabs & Balls"
            class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer x2a-surface border hover:border-[var(--x2a-indigo)] hover:text-[var(--x2a-indigo)]"
          >
            Collabs &amp; Balls
          </button>
        </div>

        <!-- Content Grid -->
        <div id="contentGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Cards injected via JavaScript -->
        </div>
      </div>
    </section>

    <!-- Content Pillars & Milestone Progress Tracker -->
    <section id="highlights" class="py-14 sm:py-20 x2a-surface/75 border-y border-[var(--x2a-border)]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
          <div class="max-w-3xl">
            <span id="highlightsEyebrow" class="text-xs font-extrabold uppercase tracking-widest text-[var(--x2a-indigo)]">Creator Pillars &amp; Roadmap</span>
            <h2 id="highlightsHeading" class="mt-1.5 text-2xl sm:text-4xl font-black tracking-tight text-[var(--x2a-ink)]">
              What Makes @MRINDIANX2A Distinct
            </h2>
            <p id="highlightsSubheading" class="mt-2 text-sm sm:text-base x2a-muted">
              A lively mix of high-energy entertainment, grounded farming &amp; GK awareness, and independent soundtracks.
            </p>
          </div>
          <button
            id="quickEditPillarsBtn"
            type="button"
            class="hidden items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-extrabold bg-[var(--x2a-indigo)] text-white shadow-sm hover:opacity-95 cursor-pointer self-start sm:self-auto"
          >
            <span>✏️ Edit Pillars &amp; Milestones</span>
          </button>
        </div>

        <!-- 3 Core Pillars -->
        <div id="pillarsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
          <!-- Populated dynamically via JS -->
        </div>

        <!-- Milestone Progress Tracker -->
        <div class="p-6 sm:p-8 rounded-3xl x2a-surface border shadow-editorial">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-6">
            <div>
              <h3 id="milestonesTitle" class="text-lg sm:text-xl font-black text-[var(--x2a-ink)]">Channel Milestone Progress Tracker</h3>
              <p id="milestonesSubtitle" class="text-xs sm:text-sm x2a-muted">Community targets unlocking special specials, beat drops, and Kisan &amp; GK Q&amp;As.</p>
            </div>
            <span id="milestonesBadge" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-bold bg-indigo-50 text-[var(--x2a-indigo)] border border-indigo-200 self-start sm:self-auto">
              Growing Together
            </span>
          </div>

          <div id="milestonesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <!-- Populated dynamically via JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- Copyable Channel Link, Viewer Poll & Video Idea Box -->
    <section id="community" class="py-14 sm:py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-8 flex flex-col sm:flex-row sm:items-end justify-between gap-4">
          <div>
            <span id="communityEyebrow" class="text-xs font-extrabold uppercase tracking-widest text-[var(--x2a-orange)]">Community Hub</span>
            <h2 id="communityHeading" class="mt-1.5 text-2xl sm:text-4xl font-black tracking-tight text-[var(--x2a-ink)]">
              Vote in Poll, Share Link &amp; Pitch Ideas
            </h2>
          </div>
          <button
            id="quickEditPollBtn"
            type="button"
            class="hidden items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-extrabold bg-[var(--x2a-indigo)] text-white shadow-sm hover:opacity-95 cursor-pointer self-start sm:self-auto"
          >
            <span>🗳️ Manage Poll &amp; Ideas</span>
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

          <!-- Left Column: Copyable @MRINDIANX2A Channel Link & Socials -->
          <div class="lg:col-span-5 p-6 sm:p-8 rounded-3xl x2a-surface border shadow-editorial">
            <span class="text-xs font-extrabold uppercase tracking-widest text-[var(--x2a-red)]">Share &amp; Subscribe</span>
            <h3 class="mt-1.5 text-2xl sm:text-3xl font-black text-[var(--x2a-ink)]">
              Connect with <span id="connectHandleText">@MRINDIANX2A</span>
            </h3>
            <p class="mt-2.5 text-sm x2a-muted leading-relaxed">
              Copy the official channel link to share with friends, subscribe on YouTube for fresh uploads, or catch updates on Instagram at <span id="connectInstaHandle" class="text-[var(--x2a-indigo)] font-bold">@rraghu_84_</span>.
            </p>

            <!-- Copyable Channel Link Box -->
            <div class="mt-6">
              <label for="channelUrlInput" class="block text-xs font-extrabold uppercase tracking-wider x2a-muted mb-2">
                Official Channel URL
              </label>
              <div class="flex flex-col sm:flex-row gap-2.5">
                <input
                  id="channelUrlInput"
                  type="text"
                  readonly
                  value="https://www.youtube.com/@MRINDIANX2A"
                  class="flex-1 px-3.5 py-2.5 rounded-xl x2a-subsurface border text-xs sm:text-sm text-[var(--x2a-ink)] font-semibold focus:outline-none focus:border-[var(--x2a-indigo)]"
                />
                <button
                  id="copyLinkBtn"
                  type="button"
                  class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-[var(--x2a-indigo)] hover:opacity-95 text-white transition-all cursor-pointer shrink-0 active:scale-95"
                >
                  Copy Link
                </button>
              </div>
              <p id="copyFeedback" class="mt-2 text-xs font-bold text-emerald-700 min-h-[1.25rem]" aria-live="polite"></p>
            </div>

            <!-- Action Buttons -->
            <div class="mt-4 pt-5 border-t border-[var(--x2a-border)] flex flex-wrap gap-3">
              <a
                id="communityYoutubeBtn"
                href="https://www.youtube.com/@MRINDIANX2A"
                target="_blank"
                rel="noopener noreferrer"
                class="flex-1 min-w-[140px] inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-xs sm:text-sm font-extrabold bg-[var(--x2a-red)] hover:opacity-95 text-white transition-colors"
              >
                <span>Open YouTube</span>
              </a>
              <a
                id="communityInstaBtn"
                href="https://www.instagram.com/rraghu_84_"
                target="_blank"
                rel="noopener noreferrer"
                class="flex-1 min-w-[140px] inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-xs sm:text-sm font-bold x2a-subsurface hover:bg-orange-50 text-[var(--x2a-orange)] border hover:border-orange-200 transition-colors"
              >
                <span id="communityInstaLabel">@rraghu_84_</span>
              </a>
            </div>
          </div>

          <!-- Right Column: Interactive Viewer Poll + Video Idea Submission -->
          <div class="lg:col-span-7 p-6 sm:p-8 rounded-3xl x2a-surface border shadow-editorial">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-5">
              <div>
                <span class="text-xs font-extrabold uppercase tracking-widest text-[var(--x2a-indigo)]">Community Voice</span>
                <h3 id="pollQuestionHeading" class="mt-1 text-xl sm:text-2xl font-black text-[var(--x2a-ink)]">
                  Viewer Poll: Next Upload Pick
                </h3>
              </div>
              <span id="totalVotesBadge" class="text-xs font-extrabold px-3 py-1 rounded-full bg-indigo-50 text-[var(--x2a-indigo)] border border-indigo-200">
                140 votes
              </span>
            </div>

            <!-- Poll Choices -->
            <div id="pollOptions" class="space-y-3 mb-7">
              <!-- Populated dynamically via JS -->
            </div>

            <!-- Video Idea Submission Form -->
            <form id="suggestionForm" class="pt-6 border-t border-[var(--x2a-border)]">
              <label for="suggestionInput" class="block text-sm font-extrabold text-[var(--x2a-ink)] mb-2">
                Submit a Video, Beat, GK/Kisan Topic, or Collab Idea
              </label>
              <div class="flex flex-col sm:flex-row gap-3">
                <input
                  id="suggestionInput"
                  type="text"
                  maxlength="160"
                  placeholder="e.g., Kisan seasonal tip, beat drop edit, GK short, or match highlight..."
                  class="flex-1 px-4 py-3 rounded-xl x2a-subsurface border text-sm text-[var(--x2a-ink)] placeholder-[#71717A] focus:outline-none focus:border-[var(--x2a-orange)]"
                />
                <button
                  type="submit"
                  class="px-5 py-3 rounded-xl text-sm font-extrabold bg-[var(--x2a-orange)] hover:opacity-95 text-white transition-all cursor-pointer shrink-0 active:scale-95"
                >
                  Submit Idea
                </button>
              </div>
              <p id="suggestionStatus" class="mt-2 text-xs font-bold min-h-[1.25rem]" aria-live="polite"></p>

              <!-- Submitted Ideas List -->
              <div id="recentIdeasWrap" class="mt-4 hidden">
                <div class="text-xs font-extrabold uppercase tracking-wider x2a-muted mb-2">
                  Submitted Viewer Ideas
                </div>
                <ul id="recentIdeasList" class="space-y-2"></ul>
              </div>
            </form>
          </div>

        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="border-t border-[var(--x2a-border)] x2a-surface py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs sm:text-sm x2a-muted">
      <div class="text-center sm:text-left">
        <span id="footerBrand" class="font-extrabold text-[var(--x2a-ink)]">MR INDIAN X2A</span>
        <span id="footerMeta"> (@MRINDIANX2A) · Indian x2a · Indian x2a Musics</span>
      </div>
      <div class="flex items-center gap-5 font-semibold">
        <a
          id="footerYoutubeLink"
          href="https://www.youtube.com/@MRINDIANX2A"
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-[var(--x2a-red)] transition-colors"
        >
          YouTube
        </a>
        <a
          id="footerInstaLink"
          href="https://www.instagram.com/rraghu_84_"
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-[var(--x2a-indigo)] transition-colors"
        >
          Instagram @rraghu_84_
        </a>
      </div>
    </div>
  </footer>

  <!-- Video / Track Preview Modal -->
  <div
    id="previewModal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modalTitle"
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-[#18181B]/45 backdrop-blur-xs"
  >
    <div class="modal-animate w-full max-w-xl rounded-3xl x2a-surface border p-6 sm:p-7 shadow-2xl relative">
      <button
        id="closeModalBtn"
        type="button"
        aria-label="Close preview modal"
        class="w-9 h-9 rounded-xl x2a-subsurface hover:bg-red-50 x2a-muted hover:text-[var(--x2a-red)] border flex items-center justify-center font-bold transition-colors cursor-pointer absolute top-5 right-5"
      >
        ✕
      </button>

      <div id="modalCategoryBadge" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold mb-3"></div>
      <h3 id="modalTitle" class="text-xl sm:text-2xl font-black text-[var(--x2a-ink)] pr-8"></h3>
      <p id="modalSubtitle" class="mt-1 text-sm font-bold text-[var(--x2a-orange)]"></p>

      <div class="mt-4 flex flex-wrap items-center gap-2 text-xs font-bold x2a-muted">
        <span id="modalFormat" class="px-2.5 py-1 rounded-lg x2a-subsurface border"></span>
        <span id="modalDuration" class="px-2.5 py-1 rounded-lg x2a-subsurface border"></span>
        <span id="modalBrandTag" class="px-2.5 py-1 rounded-lg bg-indigo-50 border border-indigo-200 text-[var(--x2a-indigo)]"></span>
      </div>

      <p id="modalDescription" class="mt-4 text-sm sm:text-base x2a-muted leading-relaxed"></p>

      <div class="mt-4 p-4 rounded-2xl x2a-subsurface border">
        <div class="text-xs font-extrabold uppercase tracking-wider text-[var(--x2a-indigo)] mb-1">Production &amp; Viewing Note</div>
        <p id="modalHighlightNote" class="text-xs sm:text-sm text-[var(--x2a-ink)] leading-relaxed"></p>
      </div>

      <div class="mt-6 flex flex-col sm:flex-row items-stretch sm:items-center justify-end gap-3">
        <button
          id="modalDismissBtn"
          type="button"
          class="px-4 py-2.5 rounded-xl text-sm font-bold x2a-subsurface hover:opacity-80 text-[var(--x2a-ink)] border transition-colors cursor-pointer"
        >
          Close
        </button>
        <a
          id="modalYoutubeLink"
          href="https://www.youtube.com/@MRINDIANX2A"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl text-sm font-extrabold bg-[var(--x2a-red)] hover:opacity-95 text-white transition-colors"
        >
          <span>Watch on @MRINDIANX2A</span>
          <span aria-hidden="true">↗</span>
        </a>
      </div>
    </div>
  </div>

  <!-- Admin Login Modal -->
  <div
    id="adminLoginModal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="loginModalTitle"
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-[#18181B]/50 backdrop-blur-xs"
  >
    <div class="modal-animate w-full max-w-md rounded-3xl x2a-surface border p-6 sm:p-7 shadow-2xl relative">
      <button
        id="closeLoginModalBtn"
        type="button"
        aria-label="Close login modal"
        class="w-9 h-9 rounded-xl x2a-subsurface hover:bg-red-50 x2a-muted hover:text-[var(--x2a-red)] border flex items-center justify-center font-bold transition-colors cursor-pointer absolute top-5 right-5"
      >
        ✕
      </button>

      <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-extrabold bg-indigo-50 text-[var(--x2a-indigo)] border border-indigo-200 mb-3">
        <span>🔐</span>
        <span>Creator &amp; Admin Access</span>
      </span>
      <h3 id="loginModalTitle" class="text-2xl font-black text-[var(--x2a-ink)]">Admin Login</h3>
      <p class="mt-1.5 text-xs sm:text-sm x2a-muted leading-relaxed">
        Sign in with your admin password to customize the website layout, content, theme, and community settings.
      </p>

      <form id="adminLoginForm" class="mt-5 space-y-4">
        <div>
          <label for="adminPasskeyInput" class="block text-xs font-extrabold uppercase tracking-wider x2a-muted mb-1.5">
            Admin Password
          </label>
          <input
            id="adminPasskeyInput"
            type="password"
            autocomplete="current-password"
            placeholder="Enter admin password"
            class="w-full px-4 py-3 rounded-xl x2a-subsurface border text-sm font-bold text-[var(--x2a-ink)] focus:outline-none focus:border-[var(--x2a-indigo)]"
          />
        </div>
        <p id="loginErrorMsg" class="text-xs font-bold text-[var(--x2a-red)] min-h-[1.25rem]" aria-live="polite"></p>
        <div class="flex items-center justify-end gap-2.5 pt-1">
          <button
            id="cancelLoginBtn"
            type="button"
            class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold x2a-subsurface border cursor-pointer"
          >
            Cancel
          </button>
          <button
            type="submit"
            class="px-5 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-[var(--x2a-indigo)] hover:opacity-95 text-white shadow-sm cursor-pointer active:scale-95"
          >
            Unlock Admin Studio →
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Admin Studio Slide-Over Drawer -->
  <div
    id="adminStudioDrawer"
    role="dialog"
    aria-modal="true"
    aria-labelledby="studioDrawerTitle"
    class="fixed inset-0 z-50 hidden justify-end bg-[#18181B]/45 backdrop-blur-xs"
  >
    <div class="drawer-animate w-full max-w-3xl h-full x2a-surface border-l shadow-2xl flex flex-col overflow-hidden">
      <!-- Drawer Header -->
      <div class="px-5 py-4 border-b border-[var(--x2a-border)] flex items-center justify-between gap-3 shrink-0">
        <div>
          <div class="flex items-center gap-2">
            <span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-emerald-50 text-emerald-700 border border-emerald-200">
              ADMIN STUDIO
            </span>
            <span id="studioSaveIndicator" class="text-[11px] font-bold text-[var(--x2a-indigo)]">Saved to localStorage</span>
          </div>
          <h2 id="studioDrawerTitle" class="mt-1 text-lg sm:text-xl font-black text-[var(--x2a-ink)]">
            Full Website Control Center
          </h2>
        </div>

        <div class="flex items-center gap-2">
          <button
            id="studioLogoutBtn"
            type="button"
            class="px-3 py-2 rounded-xl text-xs font-extrabold x2a-subsurface border hover:border-[var(--x2a-red)] hover:text-[var(--x2a-red)] cursor-pointer"
          >
            Logout
          </button>
          <button
            id="closeStudioBtn"
            type="button"
            aria-label="Close Admin Studio"
            class="w-9 h-9 rounded-xl x2a-subsurface border hover:bg-red-50 hover:text-[var(--x2a-red)] flex items-center justify-center font-bold cursor-pointer"
          >
            ✕
          </button>
        </div>
      </div>

      <!-- Studio Section Tabs -->
      <div class="px-5 py-2.5 border-b border-[var(--x2a-border)] x2a-subsurface flex items-center gap-1.5 overflow-x-auto shrink-0">
        <button type="button" data-stab="site" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-extrabold whitespace-nowrap cursor-pointer">Site &amp; Hero</button>
        <button type="button" data-stab="theme" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer">Theme &amp; Colors</button>
        <button type="button" data-stab="sections" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer">Sections &amp; Nav</button>
        <button type="button" data-stab="drops" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer">Drops / Cards</button>
        <button type="button" data-stab="pillars" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer">Pillars &amp; Goals</button>
        <button type="button" data-stab="community" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer">Poll &amp; Ideas</button>
        <button type="button" data-stab="backup" class="stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer">Security &amp; Backup</button>
      </div>

      <!-- Studio Body -->
      <div id="studioBody" class="flex-1 overflow-y-auto p-5 space-y-6">
        <!-- Populated dynamically by active Studio tab -->
      </div>
    </div>
  </div>

  <!-- Toast Banner -->
  <div id="adminToast" class="fixed bottom-5 right-5 z-[60] hidden max-w-sm px-4 py-3 rounded-2xl bg-[var(--x2a-ink)] text-white text-xs sm:text-sm font-bold shadow-xl"></div>

  <script>
    const STORAGE_KEY_STATE = 'MRINDIANX2A_SITE_STATE_V2';
    const STORAGE_KEY_AUTH = 'MRINDIANX2A_ADMIN_AUTH_V2';
    const STORAGE_KEY_PASSWORD_HASH = 'MRINDIANX2A_ADMIN_PWD_HASH_V2';
    const DEFAULT_ADMIN_PASSWORD = 'Hellomy125';

    function hashPasswordSync(plainText) {
      // Deterministic SHA-256 style pure JS hash fallback + subtle salt so password is never stored in plaintext
      const input = `X2A_SALT_2026:${String(plainText)}`;
      let h1 = 0xdeadbeef;
      let h2 = 0x41c6ce57;
      for (let i = 0; i < input.length; i++) {
        const ch = input.charCodeAt(i);
        h1 = Math.imul(h1 ^ ch, 2654435761);
        h2 = Math.imul(h2 ^ ch, 1597334677);
      }
      h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
      h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
      const mixed = (4294967296 * (2097151 & h2) + (h1 >>> 0)).toString(16);
      return `x2ah_${mixed}_${input.length}`;
    }

    function getStoredPasswordHash() {
      try {
        const existing = localStorage.getItem(STORAGE_KEY_PASSWORD_HASH);
        if (existing) return existing;
        const initialHash = hashPasswordSync(DEFAULT_ADMIN_PASSWORD);
        localStorage.setItem(STORAGE_KEY_PASSWORD_HASH, initialHash);
        return initialHash;
      } catch (e) {
        return hashPasswordSync(DEFAULT_ADMIN_PASSWORD);
      }
    }

    function updateStoredPassword(newPlainPassword) {
      try {
        localStorage.setItem(STORAGE_KEY_PASSWORD_HASH, hashPasswordSync(newPlainPassword));
      } catch (e) {
        console.error(e);
      }
    }

    function verifyAdminPassword(candidate) {
      return hashPasswordSync(candidate) === getStoredPasswordHash();
    }

    const DEFAULT_STATE = {
      site: {
        channelName: 'MR INDIAN X2A',
        handle: '@MRINDIANX2A',
        subBadge: 'Indian x2a · Indian x2a Musics',
        youtubeUrl: 'https://www.youtube.com/@MRINDIANX2A',
        instagramHandle: '@rraghu_84_',
        instagramUrl: 'https://www.instagram.com/rraghu_84_',
        headlineMain: 'MR INDIAN',
        headlineAccent: 'X2A',
        subheadline:
          'Punchy gaming & Shorts, original music & beats, helpful GK & Kisan info, and lively collabs & balls highlights in one bright creator hub.',
        primaryCtaText: 'Visit @MRINDIANX2A on YouTube',
        secondaryCtaText: 'Browse Showcase',
        footerMeta: ' (@MRINDIANX2A) · Indian x2a · Indian x2a Musics',
        stats: [
          {
            id: 'stat-1',
            label: 'Gaming & Shorts',
            value: 'Fast Clips',
            subtext: 'High-energy Shorts & edits',
            accent: 'red'
          },
          {
            id: 'stat-2',
            label: 'Music & Beats',
            value: 'x2a Musics',
            subtext: 'Original beats & grooves',
            accent: 'indigo'
          },
          {
            id: 'stat-3',
            label: 'GK & Kisan Info',
            value: 'Daily Tips',
            subtext: 'Farming & GK takeaways',
            accent: 'orange'
          },
          {
            id: 'stat-4',
            label: 'Collabs & Balls',
            value: 'Live Action',
            subtext: 'Collabs & match highlights',
            accent: 'ink'
          }
        ]
      },
      theme: {
        preset: 'warm-paper',
        paper: '#FAF8F5',
        card: '#FFFFFF',
        border: '#E7E2D8',
        ink: '#18181B',
        muted: '#52525B',
        red: '#DC2626',
        orange: '#EA580C',
        indigo: '#4F46E5'
      },
      sections: {
        showHero: true,
        showStats: true,
        showFeed: true,
        showHighlights: true,
        showMilestones: true,
        showCommunity: true,
        navFeedLabel: 'Showcase Feed',
        navHighlightsLabel: 'Pillars & Milestones',
        navCommunityLabel: 'Poll & Ideas',
        feedEyebrow: 'Editorial Feed',
        feedHeading: 'Featured Videos, Beats & Updates',
        feedSubheading:
          'Switch categories to explore gaming clips, original music, GK & Kisan guides, and collabs & balls highlights. Click any card for a preview.',
        highlightsEyebrow: 'Creator Pillars & Roadmap',
        highlightsHeading: 'What Makes @MRINDIANX2A Distinct',
        highlightsSubheading:
          'A lively mix of high-energy entertainment, grounded farming & GK awareness, and independent soundtracks.',
        milestonesTitle: 'Channel Milestone Progress Tracker',
        milestonesSubtitle:
          'Community targets unlocking special specials, beat drops, and Kisan & GK Q&As.',
        milestonesBadge: 'Growing Together',
        communityEyebrow: 'Community Hub',
        communityHeading: 'Vote in Poll, Share Link & Pitch Ideas'
      },
      drops: [
        {
          id: 'gaming-shorts-blitz',
          category: 'Gaming & Shorts',
          format: '9:16 Shorts',
          duration: '0:36',
          title: 'Rapid Reflex & Beat-Drop Gaming Short',
          subtitle: 'फास्ट गेमिंग क्लिप्स और शॉर्ट्स हाइलाइट',
          brandTag: 'Indian x2a',
          accent: 'red',
          description:
            'Energetic gaming Short packed with tight cuts, crisp aim moments, and high-tempo pacing made for quick vertical viewing.',
          highlightNote:
            'Edited with clean transitions so the main action lands right in the opening seconds.'
        },
        {
          id: 'indian-x2a-music-drop',
          category: 'Music & Beats',
          format: 'Original Beat',
          duration: '1:48',
          title: 'Sunlit Groove — Indian x2a Musics Track',
          subtitle: 'ओरिजिनल बीट और इंस्ट्रूमेंटल साउंडट्रैक',
          brandTag: 'Indian x2a Musics',
          accent: 'indigo',
          description:
            'Upbeat original instrumental from Indian x2a Musics combining bright synth leads, crisp drums, and smooth groove transitions.',
          highlightNote:
            'Built for lively vlogs, creator montages, and upbeat background listening.'
        },
        {
          id: 'gk-kisan-guide',
          category: 'GK & Kisan Info',
          format: 'Shorts & Guide',
          duration: '0:54',
          title: 'Smart Kisan Tips & Key GK Takeaways',
          subtitle: 'किसान उपयोगी जानकारी और ज़रूरी GK फैक्ट्स',
          brandTag: '@MRINDIANX2A',
          accent: 'orange',
          description:
            'Practical farming & crop care pointers paired with memorable General Knowledge facts in clear, everyday Hinglish.',
          highlightNote:
            'Focused on straightforward steps and useful facts you can apply or revise right away.'
        },
        {
          id: 'collabs-balls-match',
          category: 'Collabs & Balls',
          format: '16:9 & Shorts',
          duration: '1:18',
          title: 'Friendly Collab & Thrilling Balls Moment',
          subtitle: 'फ्रेंडली कोलैब और बॉल मैच के धमाकेदार पल',
          brandTag: 'Indian x2a',
          accent: 'indigo',
          description:
            'Lively collaborative moment and exciting balls match play capturing teamwork, close finishes, and crowd energy.',
          highlightNote:
            'Highlights team chemistry and decisive plays with easy-to-follow action.'
        },
        {
          id: 'shorts-combo-reel',
          category: 'Gaming & Shorts',
          format: '9:16 Shorts',
          duration: '0:42',
          title: 'Clutch Streak & Clean Transition Short',
          subtitle: 'क्लच स्ट्रीक और क्लीन ट्रांज़िशन शॉर्ट',
          brandTag: '@MRINDIANX2A',
          accent: 'red',
          description:
            'Snappy gameplay highlight reel featuring smooth speed shifts, clear visuals, and punchy audio cues.',
          highlightNote:
            'Keeps background clutter low so every clutch play stays easy to spot.'
        },
        {
          id: 'kisan-rabi-kharif-gk',
          category: 'GK & Kisan Info',
          format: 'Informational',
          duration: '2:05',
          title: 'Seasonal Farming Basics & India GK Bites',
          subtitle: 'सीज़नल खेती की बातें और भारत का सामान्य ज्ञान',
          brandTag: 'Indian x2a',
          accent: 'orange',
          description:
            'Accessible breakdown of seasonal agricultural planning alongside crisp Indian GK points for students and curious viewers.',
          highlightNote:
            'Connects practical field awareness with quick factual recall.'
        }
      ],
      pillars: [
        {
          id: 'pillar-1',
          icon: '▶',
          title: 'Gaming, Shorts & Match Balls',
          description:
            'Crisp gaming clips, punchy YouTube Shorts, friendly collabs, and exciting ball & sports moments edited for quick replay value.',
          leftTag: 'High-Paced Clips',
          rightTag: 'Shorts & Reels',
          accent: 'red'
        },
        {
          id: 'pillar-2',
          icon: 'GK',
          title: 'GK & Kisan Practical Info',
          description:
            'Clear General Knowledge takeaways alongside practical Kisan & rural utility updates shared in straightforward, relatable Hinglish.',
          leftTag: 'Everyday Knowledge',
          rightTag: 'Clear & Useful',
          accent: 'orange'
        },
        {
          id: 'pillar-3',
          icon: '♪',
          title: 'Indian x2a Musics & Beats',
          description:
            'Original beats, melodic instrumentals, and energetic background rhythms produced under Indian x2a Musics for edits and listeners.',
          leftTag: 'Original Audio',
          rightTag: 'Indian x2a Musics',
          accent: 'indigo'
        }
      ],
      milestones: [
        {
          id: 'ms-1',
          stage: 'STAGE 01',
          target: '1K Subs',
          title: 'Community Tab & Polls',
          progress: 100,
          accent: 'red'
        },
        {
          id: 'ms-2',
          stage: 'STAGE 02',
          target: '5K Subs',
          title: 'GK + Kisan Info Special',
          progress: 80,
          accent: 'orange'
        },
        {
          id: 'ms-3',
          stage: 'STAGE 03',
          target: '10K Subs',
          title: 'Indian x2a Musics EP',
          progress: 60,
          accent: 'indigo'
        },
        {
          id: 'ms-4',
          stage: 'STAGE 04',
          target: '25K+ Subs',
          title: 'Collab & Match Showcase',
          progress: 40,
          accent: 'gradient'
        }
      ],
      poll: {
        question: 'Viewer Poll: Next Upload Pick',
        options: [
          { id: 'gaming-shorts', label: 'Gaming & Shorts Highlight', votes: 48 },
          { id: 'music-beats', label: 'Indian x2a Musics Original Beat', votes: 36 },
          { id: 'gk-kisan', label: 'GK & Kisan Practical Info', votes: 34 },
          { id: 'collabs-balls', label: 'Collabs & Balls Special', votes: 22 }
        ]
      },
      viewerIdeas: [
        'Kisan seasonal crop & mandi info in 60s Short',
        'Indian x2a Musics lo-fi + dholak fusion beat'
      ]
    };

    const THEME_PRESETS = {
      'warm-paper': {
        label: 'Warm Paper',
        paper: '#FAF8F5',
        card: '#FFFFFF',
        border: '#E7E2D8',
        ink: '#18181B',
        muted: '#52525B',
        red: '#DC2626',
        orange: '#EA580C',
        indigo: '#4F46E5'
      },
      'bright-daylight': {
        label: 'Bright Daylight',
        paper: '#F8FAFC',
        card: '#FFFFFF',
        border: '#E2E8F0',
        ink: '#0F172A',
        muted: '#475569',
        red: '#E11D48',
        orange: '#EA580C',
        indigo: '#2563EB'
      },
      'crisp-studio': {
        label: 'Crisp Studio',
        paper: '#FFFDF9',
        card: '#FFFFFF',
        border: '#E6DFD3',
        ink: '#1C1917',
        muted: '#57534E',
        red: '#DC2626',
        orange: '#D97706',
        indigo: '#4338CA'
      }
    };

    function deepClone(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    function loadAdminPasskey() {
      try {
        return localStorage.getItem(STORAGE_KEY_PASSKEY) || DEFAULT_PASSKEY;
      } catch (e) {
        return DEFAULT_PASSKEY;
      }
    }

    function saveAdminPasskey(nextKey) {
      try {
        localStorage.setItem(STORAGE_KEY_PASSKEY, nextKey);
      } catch (e) {
        console.error(e);
      }
    }

    function loadIsAdminLoggedIn() {
      try {
        return sessionStorage.getItem(STORAGE_KEY_AUTH) === 'true' || localStorage.getItem(STORAGE_KEY_AUTH) === 'true';
      } catch (e) {
        return false;
      }
    }

    function setAdminLoggedInState(flag) {
      try {
        if (flag) {
          localStorage.setItem(STORAGE_KEY_AUTH, 'true');
          sessionStorage.setItem(STORAGE_KEY_AUTH, 'true');
        } else {
          localStorage.removeItem(STORAGE_KEY_AUTH);
          sessionStorage.removeItem(STORAGE_KEY_AUTH);
        }
      } catch (e) {
        console.error(e);
      }
    }

    function loadSiteState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY_STATE);
        if (!raw) return deepClone(DEFAULT_STATE);
        const parsed = JSON.parse(raw);
        return {
          ...deepClone(DEFAULT_STATE),
          ...parsed,
          site: {
            ...deepClone(DEFAULT_STATE.site),
            ...(parsed.site || {})
          },
          theme: { ...deepClone(DEFAULT_STATE.theme), ...(parsed.theme || {}) },
          sections: { ...deepClone(DEFAULT_STATE.sections), ...(parsed.sections || {}) },
          poll: {
            ...deepClone(DEFAULT_STATE.poll),
            ...(parsed.poll || {}),
            options: Array.isArray(parsed.poll?.options) && parsed.poll.options.length
              ? parsed.poll.options
              : deepClone(DEFAULT_STATE.poll.options)
          },
          drops: Array.isArray(parsed.drops) ? parsed.drops : deepClone(DEFAULT_STATE.drops),
          pillars: Array.isArray(parsed.pillars) ? parsed.pillars : deepClone(DEFAULT_STATE.pillars),
          milestones: Array.isArray(parsed.milestones) ? parsed.milestones : deepClone(DEFAULT_STATE.milestones),
          viewerIdeas: Array.isArray(parsed.viewerIdeas) ? parsed.viewerIdeas : deepClone(DEFAULT_STATE.viewerIdeas)
        };
      } catch (e) {
        console.error('Failed to load saved state:', e);
        return deepClone(DEFAULT_STATE);
      }
    }

    let siteState = loadSiteState();
    let isAdminLoggedIn = loadIsAdminLoggedIn();
    let activeCategory = 'All';
    let selectedPollIndex = null;
    let activeStudioTab = 'site';
    let editingDropId = null;

    function persistSiteState(message = 'Saved to localStorage') {
      try {
        localStorage.setItem(STORAGE_KEY_STATE, JSON.stringify(siteState));
        const ind = document.getElementById('studioSaveIndicator');
        if (ind) {
          ind.textContent = `${message} · ${new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}`;
        }
      } catch (e) {
        console.error('Failed to save site state:', e);
      }
    }

    function showAdminToast(msg) {
      const toast = document.getElementById('adminToast');
      if (!toast) return;
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(showAdminToast._timer);
      showAdminToast._timer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2600);
    }

    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // Bright light-mode accent tokens (red, orange, indigo)
    const ACCENT_STYLES = {
      red: {
        border: 'border-[var(--x2a-border)] hover:border-[var(--x2a-red)]/60',
        shadow: 'hover:shadow-ytSoft',
        badge: 'bg-red-50 text-[var(--x2a-red)] border-red-200',
        cta: 'text-[var(--x2a-red)]',
        iconBox: 'bg-red-50 text-[var(--x2a-red)] border-red-200'
      },
      orange: {
        border: 'border-[var(--x2a-border)] hover:border-[var(--x2a-orange)]/60',
        shadow: 'hover:shadow-editorialHover',
        badge: 'bg-orange-50 text-[var(--x2a-orange)] border-orange-200',
        cta: 'text-[var(--x2a-orange)]',
        iconBox: 'bg-orange-50 text-[var(--x2a-orange)] border-orange-200'
      },
      indigo: {
        border: 'border-[var(--x2a-border)] hover:border-[var(--x2a-indigo)]/60',
        shadow: 'hover:shadow-editorialHover',
        badge: 'bg-indigo-50 text-[var(--x2a-indigo)] border-indigo-200',
        cta: 'text-[var(--x2a-indigo)]',
        iconBox: 'bg-indigo-50 text-[var(--x2a-indigo)] border-indigo-200'
      },
      ink: {
        border: 'border-[var(--x2a-border)] hover:border-[var(--x2a-ink)]/50',
        shadow: 'hover:shadow-editorialHover',
        badge: 'bg-stone-100 text-[var(--x2a-ink)] border-stone-200',
        cta: 'text-[var(--x2a-ink)]',
        iconBox: 'bg-stone-100 text-[var(--x2a-ink)] border-stone-200'
      }
    };

    function applyThemeAndSections() {
      const t = siteState.theme;
      const root = document.documentElement;
      root.style.setProperty('--x2a-paper', t.paper || '#FAF8F5');
      root.style.setProperty('--x2a-card', t.card || '#FFFFFF');
      root.style.setProperty('--x2a-border', t.border || '#E7E2D8');
      root.style.setProperty('--x2a-ink', t.ink || '#18181B');
      root.style.setProperty('--x2a-muted', t.muted || '#52525B');
      root.style.setProperty('--x2a-red', t.red || '#DC2626');
      root.style.setProperty('--x2a-orange', t.orange || '#EA580C');
      root.style.setProperty('--x2a-indigo', t.indigo || '#4F46E5');

      const s = siteState.site;
      const sec = siteState.sections;

      const faviconEl = document.getElementById('siteFavicon');
      if (faviconEl) {
        faviconEl.removeAttribute('href');
      }

      document.getElementById('pageTitle').textContent = `${s.channelName} (${s.handle}) | Gaming & Shorts, Music & Beats, GK & Kisan Info`;
      document.getElementById('navChannelName').textContent = s.channelName;
      document.getElementById('navChannelHandle').textContent = s.handle;

      document.getElementById('navLinkFeed').textContent = sec.navFeedLabel;
      document.getElementById('navLinkHighlights').textContent = sec.navHighlightsLabel;
      document.getElementById('navLinkCommunity').textContent = sec.navCommunityLabel;

      document.getElementById('navLinkFeed').classList.toggle('hidden', !sec.showFeed);
      document.getElementById('navLinkHighlights').classList.toggle('hidden', !sec.showHighlights);
      document.getElementById('navLinkCommunity').classList.toggle('hidden', !sec.showCommunity);

      // Update links
      ['headerYoutubeBtn', 'heroPrimaryCta', 'communityYoutubeBtn', 'footerYoutubeLink', 'modalYoutubeLink'].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.href = s.youtubeUrl || 'https://www.youtube.com/@MRINDIANX2A';
      });
      ['heroInstagramLink', 'communityInstaBtn', 'footerInstaLink'].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.href = s.instagramUrl || 'https://www.instagram.com/rraghu_84_';
      });
      document.getElementById('channelUrlInput').value = s.youtubeUrl || 'https://www.youtube.com/@MRINDIANX2A';

      // Hero copy
      document.getElementById('heroSection').classList.toggle('hidden', !sec.showHero);
      document.getElementById('heroHandleBadge').textContent = s.handle;
      document.getElementById('heroSubBadge').textContent = s.subBadge;
      document.getElementById('heroInstagramLabel').textContent = `Instagram ${s.instagramHandle}`;
      document.getElementById('heroHeadline').innerHTML = `${escapeHtml(s.headlineMain)} <span class="bg-gradient-to-r from-[var(--x2a-red)] via-[var(--x2a-orange)] to-[var(--x2a-indigo)] bg-clip-text text-transparent">${escapeHtml(s.headlineAccent)}</span>`;
      document.getElementById('heroSubheadline').textContent = s.subheadline;
      document.getElementById('heroPrimaryCtaText').textContent = s.primaryCtaText;
      document.getElementById('heroSecondaryCtaText').textContent = s.secondaryCtaText;

      // Hero stats
      const statsGrid = document.getElementById('heroStatsGrid');
      statsGrid.classList.toggle('hidden', !sec.showStats);
      const statColorMap = {
        red: 'text-[var(--x2a-red)]',
        orange: 'text-[var(--x2a-orange)]',
        indigo: 'text-[var(--x2a-indigo)]',
        ink: 'text-[var(--x2a-ink)]'
      };
      statsGrid.innerHTML = (s.stats || [])
        .map((st) => `
          <div class="p-3.5 rounded-2xl x2a-surface border shadow-xs">
            <div class="text-xs font-extrabold uppercase tracking-wider ${statColorMap[st.accent] || 'text-[var(--x2a-indigo)]'}">${escapeHtml(st.label)}</div>
            <div class="mt-0.5 text-base sm:text-lg font-black text-[var(--x2a-ink)]">${escapeHtml(st.value)}</div>
            <div class="mt-0.5 text-xs x2a-muted font-medium">${escapeHtml(st.subtext)}</div>
          </div>
        `)
        .join('');

      // Feed section headings
      document.getElementById('feed').classList.toggle('hidden', !sec.showFeed);
      document.getElementById('feedEyebrow').textContent = sec.feedEyebrow;
      document.getElementById('feedHeading').textContent = sec.feedHeading;
      document.getElementById('feedSubheading').textContent = sec.feedSubheading;

      // Highlights section headings
      document.getElementById('highlights').classList.toggle('hidden', !sec.showHighlights);
      document.getElementById('highlightsEyebrow').textContent = sec.highlightsEyebrow;
      document.getElementById('highlightsHeading').textContent = sec.highlightsHeading;
      document.getElementById('highlightsSubheading').textContent = sec.highlightsSubheading;
      document.getElementById('milestonesTitle').textContent = sec.milestonesTitle;
      document.getElementById('milestonesSubtitle').textContent = sec.milestonesSubtitle;
      document.getElementById('milestonesBadge').textContent = sec.milestonesBadge;
      document.getElementById('milestonesGrid').parentElement.classList.toggle('hidden', !sec.showMilestones);

      // Community section headings
      document.getElementById('community').classList.toggle('hidden', !sec.showCommunity);
      document.getElementById('communityEyebrow').textContent = sec.communityEyebrow;
      document.getElementById('communityHeading').textContent = sec.communityHeading;
      document.getElementById('connectHandleText').textContent = s.handle;
      document.getElementById('connectInstaHandle').textContent = s.instagramHandle;
      document.getElementById('communityInstaLabel').textContent = s.instagramHandle;
      document.getElementById('pollQuestionHeading').textContent = siteState.poll.question;

      // Footer
      document.getElementById('footerBrand').textContent = s.channelName;
      document.getElementById('footerMeta').textContent = s.footerMeta;
      document.getElementById('footerInstaLink').textContent = `Instagram ${s.instagramHandle}`;
    }

    function applyAdminAuthUI() {
      const loginBtn = document.getElementById('openLoginBtn');
      const activeControls = document.getElementById('adminActiveControls');
      const quickBar = document.getElementById('adminQuickBar');
      const quickAddDropBtn = document.getElementById('quickAddDropBtn');
      const quickEditPillarsBtn = document.getElementById('quickEditPillarsBtn');
      const quickEditPollBtn = document.getElementById('quickEditPollBtn');

      if (isAdminLoggedIn) {
        loginBtn.classList.add('hidden');
        activeControls.classList.remove('hidden');
        activeControls.classList.add('flex');
        quickBar.classList.remove('hidden');
        quickAddDropBtn.classList.remove('hidden');
        quickAddDropBtn.classList.add('inline-flex');
        quickEditPillarsBtn.classList.remove('hidden');
        quickEditPillarsBtn.classList.add('inline-flex');
        quickEditPollBtn.classList.remove('hidden');
        quickEditPollBtn.classList.add('inline-flex');
      } else {
        loginBtn.classList.remove('hidden');
        activeControls.classList.add('hidden');
        activeControls.classList.remove('flex');
        quickBar.classList.add('hidden');
        quickAddDropBtn.classList.add('hidden');
        quickAddDropBtn.classList.remove('inline-flex');
        quickEditPillarsBtn.classList.add('hidden');
        quickEditPillarsBtn.classList.remove('inline-flex');
        quickEditPollBtn.classList.add('hidden');
        quickEditPollBtn.classList.remove('inline-flex');
        closeAdminStudio();
      }
      renderContentCards();
      renderViewerIdeas();
    }

    // DOM Elements
    const contentGrid = document.getElementById('contentGrid');
    const resultsCount = document.getElementById('resultsCount');
    const filterButtons = document.querySelectorAll('.filter-btn');

    const modal = document.getElementById('previewModal');
    const closeModalBtn = document.getElementById('closeModalBtn');
    const modalDismissBtn = document.getElementById('modalDismissBtn');

    function renderContentCards() {
      try {
        const items =
          activeCategory === 'All'
            ? siteState.drops
            : siteState.drops.filter((entry) => entry.category === activeCategory);

        resultsCount.textContent =
          activeCategory === 'All'
            ? `Showing all ${items.length} items`
            : `${items.length} in ${activeCategory}`;

        if (items.length === 0) {
          contentGrid.innerHTML = `
            <div class="col-span-full p-8 rounded-2xl x2a-surface border text-center x2a-muted font-medium">
              No showcase cards in this category right now.
            </div>
          `;
          return;
        }

        contentGrid.innerHTML = items
          .map((item) => {
            const style = ACCENT_STYLES[item.accent] || ACCENT_STYLES.indigo;
            return `
              <article
                data-item-id="${escapeHtml(item.id)}"
                tabindex="0"
                role="button"
                aria-label="Preview ${escapeHtml(item.title)}"
                class="showcase-card card-lift group rounded-2xl x2a-surface border ${style.border} shadow-editorial ${style.shadow} p-5 flex flex-col justify-between cursor-pointer focus:outline-none focus:ring-2 focus:ring-[var(--x2a-indigo)] relative"
              >
                <div>
                  <div class="flex items-center justify-between gap-2 mb-3.5">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-lg text-xs font-extrabold border ${style.badge}">
                      ${escapeHtml(item.category)}
                    </span>
                    <div class="flex items-center gap-1.5 text-xs font-bold x2a-muted">
                      <span class="px-2 py-0.5 rounded x2a-subsurface border text-[var(--x2a-ink)]">${escapeHtml(item.format)}</span>
                      <span>${escapeHtml(item.duration)}</span>
                    </div>
                  </div>

                  <p class="text-xs font-bold text-[var(--x2a-orange)] mb-1">${escapeHtml(item.subtitle)}</p>
                  <h3 class="text-lg font-extrabold text-[var(--x2a-ink)] group-hover:text-[var(--x2a-indigo)] transition-colors leading-snug">
                    ${escapeHtml(item.title)}
                  </h3>

                  <p class="mt-2.5 text-sm x2a-muted leading-relaxed">
                    ${escapeHtml(item.description)}
                  </p>
                </div>

                <div class="mt-5 pt-4 border-t border-[var(--x2a-border)] flex items-center justify-between gap-2 text-xs font-extrabold">
                  <span class="x2a-muted">${escapeHtml(item.brandTag)}</span>
                  <div class="flex items-center gap-2">
                    ${
                      isAdminLoggedIn
                        ? `<button type="button" data-quick-edit-drop="${escapeHtml(item.id)}" class="quick-edit-drop px-2.5 py-1 rounded-lg bg-indigo-50 text-[var(--x2a-indigo)] border border-indigo-200 hover:bg-indigo-100 cursor-pointer">Edit</button>`
                        : ''
                    }
                    <span class="${style.cta} inline-flex items-center gap-1 group-hover:translate-x-0.5 transition-transform">
                      <span>Preview</span>
                      <span aria-hidden="true">→</span>
                    </span>
                  </div>
                </div>
              </article>
            `;
          })
          .join('');

        document.querySelectorAll('.quick-edit-drop').forEach((btn) => {
          btn.addEventListener('click', (e) => {
            e.stopPropagation();
            editingDropId = btn.getAttribute('data-quick-edit-drop');
            openAdminStudio('drops');
          });
        });

        document.querySelectorAll('.showcase-card').forEach((card) => {
          const handleOpen = () => {
            const id = card.getAttribute('data-item-id');
            const found = siteState.drops.find((entry) => entry.id === id);
            if (found) {
              openPreviewModal(found);
            }
          };

          card.addEventListener('click', handleOpen);
          card.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              handleOpen();
            }
          });
        });
      } catch (err) {
        console.error('Failed to render cards:', err);
      }
    }

    function renderPillarsAndMilestones() {
      const pillarsGrid = document.getElementById('pillarsGrid');
      pillarsGrid.innerHTML = (siteState.pillars || [])
        .map((p) => {
          const st = ACCENT_STYLES[p.accent] || ACCENT_STYLES.indigo;
          return `
            <div class="p-6 rounded-2xl x2a-surface border shadow-editorial flex flex-col justify-between">
              <div>
                <div class="w-11 h-11 rounded-xl border flex items-center justify-center font-black text-sm mb-4 ${st.iconBox}">
                  ${escapeHtml(p.icon)}
                </div>
                <h3 class="text-lg font-extrabold text-[var(--x2a-ink)]">${escapeHtml(p.title)}</h3>
                <p class="mt-2 text-sm x2a-muted leading-relaxed">${escapeHtml(p.description)}</p>
              </div>
              <div class="mt-5 pt-4 border-t border-[var(--x2a-border)] flex items-center justify-between text-xs font-bold ${st.cta}">
                <span>${escapeHtml(p.leftTag)}</span>
                <span>${escapeHtml(p.rightTag)}</span>
              </div>
            </div>
          `;
        })
        .join('');

      const milestonesGrid = document.getElementById('milestonesGrid');
      const barColorMap = {
        red: 'bg-[var(--x2a-red)]',
        orange: 'bg-[var(--x2a-orange)]',
        indigo: 'bg-[var(--x2a-indigo)]',
        gradient: 'bg-gradient-to-r from-[var(--x2a-red)] to-[var(--x2a-indigo)]'
      };
      const textColorMap = {
        red: 'text-[var(--x2a-red)]',
        orange: 'text-[var(--x2a-orange)]',
        indigo: 'text-[var(--x2a-indigo)]',
        gradient: 'text-[var(--x2a-ink)]'
      };

      milestonesGrid.innerHTML = (siteState.milestones || [])
        .map((m) => {
          const pct = Math.max(0, Math.min(100, Number(m.progress) || 0));
          return `
            <div class="p-4 rounded-2xl x2a-subsurface border">
              <div class="flex items-center justify-between text-xs font-extrabold ${textColorMap[m.accent] || 'text-[var(--x2a-indigo)]'} mb-1.5">
                <span>${escapeHtml(m.stage)} · ${pct}%</span>
                <span>${escapeHtml(m.target)}</span>
              </div>
              <div class="text-sm font-bold text-[var(--x2a-ink)] mb-2.5">${escapeHtml(m.title)}</div>
              <div class="w-full h-2.5 rounded-full bg-[var(--x2a-border)] overflow-hidden">
                <div class="h-full ${barColorMap[m.accent] || 'bg-[var(--x2a-indigo)]'} rounded-full transition-all duration-300" style="width: ${pct}%"></div>
              </div>
            </div>
          `;
        })
        .join('');
    }

    function openPreviewModal(item) {
      try {
        const style = ACCENT_STYLES[item.accent] || ACCENT_STYLES.indigo;
        const badgeEl = document.getElementById('modalCategoryBadge');
        badgeEl.className = `inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold border mb-3 ${style.badge}`;
        badgeEl.textContent = item.category;

        document.getElementById('modalTitle').textContent = item.title;
        document.getElementById('modalSubtitle').textContent = item.subtitle;
        document.getElementById('modalFormat').textContent = `Format: ${item.format}`;
        document.getElementById('modalDuration').textContent = `Length: ${item.duration}`;
        document.getElementById('modalBrandTag').textContent = item.brandTag;
        document.getElementById('modalDescription').textContent = item.description;
        document.getElementById('modalHighlightNote').textContent = item.highlightNote;

        modal.classList.remove('hidden');
        modal.classList.add('flex');
        closeModalBtn.focus();
      } catch (err) {
        console.error('Failed to open modal:', err);
      }
    }

    function closePreviewModal() {
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    filterButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        activeCategory = btn.getAttribute('data-category');

        filterButtons.forEach((b) => {
          const selected = b.getAttribute('data-category') === activeCategory;
          b.setAttribute('aria-selected', String(selected));
          if (selected) {
            b.className =
              'filter-btn active px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold transition-all cursor-pointer bg-[var(--x2a-ink)] text-white shadow-sm';
          } else {
            b.className =
              'filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer x2a-surface border hover:border-[var(--x2a-indigo)] hover:text-[var(--x2a-indigo)]';
          }
        });

        renderContentCards();
      });
    });

    closeModalBtn.addEventListener('click', closePreviewModal);
    modalDismissBtn.addEventListener('click', closePreviewModal);
    modal.addEventListener('click', (e) => {
      if (e.target === modal) closePreviewModal();
    });

    function renderPoll() {
      try {
        const pollOptionsData = siteState.poll.options || [];
        document.getElementById('pollQuestionHeading').textContent = siteState.poll.question;
        const pollContainer = document.getElementById('pollOptions');
        const totalBadge = document.getElementById('totalVotesBadge');
        const totalVotes = pollOptionsData.reduce((sum, item) => sum + (Number(item.votes) || 0), 0);
        totalBadge.textContent = `${totalVotes} votes`;

        pollContainer.innerHTML = pollOptionsData
          .map((opt, idx) => {
            const votesNum = Number(opt.votes) || 0;
            const pct = totalVotes > 0 ? Math.round((votesNum / totalVotes) * 100) : 0;
            const isSelected = selectedPollIndex === idx;

            return `
              <button
                type="button"
                data-poll-idx="${idx}"
                class="poll-btn w-full text-left p-3.5 rounded-2xl x2a-subsurface border ${
                  isSelected ? 'border-[var(--x2a-indigo)] ring-2 ring-[var(--x2a-indigo)]/20' : 'hover:border-[var(--x2a-orange)]/60'
                } transition-all cursor-pointer relative overflow-hidden"
              >
                <div
                  class="pointer-events-none absolute inset-y-0 left-0 ${
                    isSelected ? 'bg-indigo-100/80' : 'bg-orange-100/55'
                  } transition-all duration-300"
                  style="width: ${pct}%"
                ></div>
                <div class="relative flex items-center justify-between gap-3 text-xs sm:text-sm">
                  <span class="font-bold text-[var(--x2a-ink)] flex items-center gap-2">
                    <span>${escapeHtml(opt.label)}</span>
                    ${
                      isSelected
                        ? '<span class="text-[11px] px-2 py-0.5 rounded-full bg-[var(--x2a-indigo)] text-white font-extrabold">Voted</span>'
                        : ''
                    }
                  </span>
                  <span class="font-extrabold text-[var(--x2a-indigo)] shrink-0">${pct}% (${votesNum})</span>
                </div>
              </button>
            `;
          })
          .join('');

        document.querySelectorAll('.poll-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const idx = Number(btn.getAttribute('data-poll-idx'));
            const opts = siteState.poll.options;
            if (selectedPollIndex === idx) {
              opts[idx].votes = Math.max(0, (Number(opts[idx].votes) || 0) - 1);
              selectedPollIndex = null;
            } else {
              if (selectedPollIndex !== null && opts[selectedPollIndex]) {
                opts[selectedPollIndex].votes = Math.max(0, (Number(opts[selectedPollIndex].votes) || 0) - 1);
              }
              opts[idx].votes = (Number(opts[idx].votes) || 0) + 1;
              selectedPollIndex = idx;
            }
            persistSiteState('Poll vote saved');
            renderPoll();
          });
        });
      } catch (err) {
        console.error('Failed to render poll:', err);
      }
    }

    function renderViewerIdeas() {
      const recentIdeasWrap = document.getElementById('recentIdeasWrap');
      const recentIdeasList = document.getElementById('recentIdeasList');
      const ideas = siteState.viewerIdeas || [];
      if (!ideas.length) {
        recentIdeasWrap.classList.add('hidden');
        recentIdeasList.innerHTML = '';
        return;
      }
      recentIdeasWrap.classList.remove('hidden');
      recentIdeasList.innerHTML = ideas
        .slice(0, 6)
        .map((idea, idx) => `
          <li class="px-3.5 py-2 rounded-xl x2a-subsurface border text-xs sm:text-sm text-[var(--x2a-ink)] font-medium flex items-center justify-between gap-2">
            <span class="break-words">${escapeHtml(idea)}</span>
            <div class="flex items-center gap-2 shrink-0">
              <span class="text-[11px] font-extrabold text-[var(--x2a-orange)]">Idea</span>
              ${
                isAdminLoggedIn
                  ? `<button type="button" data-del-idea="${idx}" class="del-idea-btn text-[11px] font-extrabold text-[var(--x2a-red)] hover:underline cursor-pointer">Delete</button>`
                  : ''
              }
            </div>
          </li>
        `)
        .join('');

      document.querySelectorAll('.del-idea-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const i = Number(btn.getAttribute('data-del-idea'));
          siteState.viewerIdeas.splice(i, 1);
          persistSiteState('Viewer idea deleted');
          renderViewerIdeas();
          if (activeStudioTab === 'community' && isAdminLoggedIn) renderStudioTab();
        });
      });
    }

    // Copy @MRINDIANX2A channel URL handler
    const copyLinkBtn = document.getElementById('copyLinkBtn');
    const channelUrlInput = document.getElementById('channelUrlInput');
    const copyFeedback = document.getElementById('copyFeedback');

    copyLinkBtn.addEventListener('click', () => {
      try {
        channelUrlInput.select();
        channelUrlInput.setSelectionRange(0, channelUrlInput.value.length);
        const copied = document.execCommand('copy');
        if (copied) {
          copyFeedback.className = 'mt-2 text-xs font-bold text-emerald-700 min-h-[1.25rem]';
          copyFeedback.textContent = `Copied ${channelUrlInput.value} to clipboard!`;
        } else {
          copyFeedback.className = 'mt-2 text-xs font-bold text-[var(--x2a-orange)] min-h-[1.25rem]';
          copyFeedback.textContent = 'Link selected — press Ctrl+C or Cmd+C to copy.';
        }
      } catch (err) {
        copyFeedback.className = 'mt-2 text-xs font-bold text-[var(--x2a-orange)] min-h-[1.25rem]';
        copyFeedback.textContent = 'Copy the channel link directly from the box above.';
      }
    });

    // Video idea form submission handler
    const suggestionForm = document.getElementById('suggestionForm');
    const suggestionInput = document.getElementById('suggestionInput');
    const suggestionStatus = document.getElementById('suggestionStatus');

    suggestionForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const text = suggestionInput.value.trim();

      if (!text) {
        suggestionStatus.className = 'mt-2 text-xs font-bold text-[var(--x2a-red)] min-h-[1.25rem]';
        suggestionStatus.textContent = 'Please enter a video, beat, GK/Kisan, or collab idea first.';
        suggestionInput.focus();
        return;
      }

      siteState.viewerIdeas.unshift(text);
      suggestionInput.value = '';
      persistSiteState('Viewer idea saved');
      suggestionStatus.className = 'mt-2 text-xs font-bold text-emerald-700 min-h-[1.25rem]';
      suggestionStatus.textContent = 'Idea added and saved!';
      renderViewerIdeas();
    });

    // ================= LOGIN & ADMIN STUDIO LOGIC =================
    const loginModal = document.getElementById('adminLoginModal');
    const openLoginBtn = document.getElementById('openLoginBtn');
    const closeLoginModalBtn = document.getElementById('closeLoginModalBtn');
    const cancelLoginBtn = document.getElementById('cancelLoginBtn');
    const adminLoginForm = document.getElementById('adminLoginForm');
    const adminPasskeyInput = document.getElementById('adminPasskeyInput');
    const loginErrorMsg = document.getElementById('loginErrorMsg');

    const studioDrawer = document.getElementById('adminStudioDrawer');
    const openStudioBtn = document.getElementById('openStudioBtn');
    const closeStudioBtn = document.getElementById('closeStudioBtn');
    const logoutAdminBtn = document.getElementById('logoutAdminBtn');
    const studioLogoutBtn = document.getElementById('studioLogoutBtn');
    const studioBody = document.getElementById('studioBody');

    function openLoginModal() {
      loginErrorMsg.textContent = '';
      adminPasskeyInput.value = '';
      loginModal.classList.remove('hidden');
      loginModal.classList.add('flex');
      adminPasskeyInput.focus();
    }

    function closeLoginModal() {
      loginModal.classList.add('hidden');
      loginModal.classList.remove('flex');
    }

    function openAdminStudio(tabName = null) {
      if (!isAdminLoggedIn) {
        openLoginModal();
        return;
      }
      if (tabName) activeStudioTab = tabName;
      studioDrawer.classList.remove('hidden');
      studioDrawer.classList.add('flex');
      renderStudioTabs();
      renderStudioTab();
    }

    function closeAdminStudio() {
      studioDrawer.classList.add('hidden');
      studioDrawer.classList.remove('flex');
    }

    function performLogout() {
      isAdminLoggedIn = false;
      setAdminLoggedInState(false);
      closeAdminStudio();
      applyAdminAuthUI();
      showAdminToast('Logged out of Admin Mode.');
    }

    openLoginBtn.addEventListener('click', openLoginModal);
    closeLoginModalBtn.addEventListener('click', closeLoginModal);
    cancelLoginBtn.addEventListener('click', closeLoginModal);
    loginModal.addEventListener('click', (e) => {
      if (e.target === loginModal) closeLoginModal();
    });

    adminLoginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const entered = adminPasskeyInput.value;
      if (!entered || !entered.trim()) {
        loginErrorMsg.textContent = 'Please enter the admin password.';
        return;
      }
      if (!verifyAdminPassword(entered)) {
        loginErrorMsg.textContent = 'Incorrect admin password.';
        return;
      }
      isAdminLoggedIn = true;
      setAdminLoggedInState(true);
      closeLoginModal();
      applyAdminAuthUI();
      openAdminStudio(activeStudioTab);
      showAdminToast('Admin Mode unlocked.');
    });

    openStudioBtn.addEventListener('click', () => openAdminStudio());
    closeStudioBtn.addEventListener('click', closeAdminStudio);
    logoutAdminBtn.addEventListener('click', performLogout);
    studioLogoutBtn.addEventListener('click', performLogout);
    studioDrawer.addEventListener('click', (e) => {
      if (e.target === studioDrawer) closeAdminStudio();
    });

    document.getElementById('quickAddDropBtn').addEventListener('click', () => {
      editingDropId = 'NEW';
      openAdminStudio('drops');
    });
    document.getElementById('quickEditPillarsBtn').addEventListener('click', () => openAdminStudio('pillars'));
    document.getElementById('quickEditPollBtn').addEventListener('click', () => openAdminStudio('community'));

    document.querySelectorAll('.quick-studio-jump').forEach((btn) => {
      btn.addEventListener('click', () => {
        const targetTab = btn.getAttribute('data-studio-tab');
        if (targetTab === 'drops') editingDropId = 'NEW';
        openAdminStudio(targetTab);
      });
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        if (!studioDrawer.classList.contains('hidden')) closeAdminStudio();
        else if (!loginModal.classList.contains('hidden')) closeLoginModal();
        else if (!modal.classList.contains('hidden')) closePreviewModal();
      }
    });

    function renderStudioTabs() {
      document.querySelectorAll('.stab-btn').forEach((btn) => {
        const isAct = btn.getAttribute('data-stab') === activeStudioTab;
        btn.className = isAct
          ? 'stab-btn px-3 py-1.5 rounded-lg text-xs font-extrabold whitespace-nowrap cursor-pointer bg-[var(--x2a-indigo)] text-white shadow-xs'
          : 'stab-btn px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer x2a-surface border hover:border-[var(--x2a-indigo)]';
        btn.onclick = () => {
          activeStudioTab = btn.getAttribute('data-stab');
          renderStudioTabs();
          renderStudioTab();
        };
      });
    }

    function fullRefreshUI(toastMsg = null) {
      applyThemeAndSections();
      renderContentCards();
      renderPillarsAndMilestones();
      renderPoll();
      renderViewerIdeas();
      persistSiteState(toastMsg || 'Changes saved');
      if (toastMsg) showAdminToast(toastMsg);
    }

    function renderStudioTab() {
      const inputCls = 'w-full px-3 py-2 rounded-xl x2a-subsurface border text-xs sm:text-sm font-medium text-[var(--x2a-ink)] focus:outline-none focus:border-[var(--x2a-indigo)]';
      const labelCls = 'block text-[11px] font-extrabold uppercase tracking-wider x2a-muted mb-1';
      const cardCls = 'p-4 rounded-2xl x2a-subsurface border space-y-3';

      if (activeStudioTab === 'site') {
        const s = siteState.site;
        studioBody.innerHTML = `
          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Channel Identity</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div><label class="${labelCls}">Channel Name</label><input id="f_channelName" type="text" class="${inputCls}" value="${escapeHtml(s.channelName)}"/></div>
              <div><label class="${labelCls}">YouTube Handle</label><input id="f_handle" type="text" class="${inputCls}" value="${escapeHtml(s.handle)}"/></div>
              <div><label class="${labelCls}">Sub-Brand Badge</label><input id="f_subBadge" type="text" class="${inputCls}" value="${escapeHtml(s.subBadge)}"/></div>
              <div><label class="${labelCls}">YouTube Channel URL</label><input id="f_youtubeUrl" type="url" class="${inputCls}" value="${escapeHtml(s.youtubeUrl)}"/></div>
              <div><label class="${labelCls}">Instagram Handle</label><input id="f_instagramHandle" type="text" class="${inputCls}" value="${escapeHtml(s.instagramHandle)}"/></div>
              <div><label class="${labelCls}">Instagram URL</label><input id="f_instagramUrl" type="url" class="${inputCls}" value="${escapeHtml(s.instagramUrl)}"/></div>
            </div>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Hero Headline, Tagline &amp; CTA Buttons</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div><label class="${labelCls}">Headline Main</label><input id="f_headlineMain" type="text" class="${inputCls}" value="${escapeHtml(s.headlineMain)}"/></div>
              <div><label class="${labelCls}">Headline Accent</label><input id="f_headlineAccent" type="text" class="${inputCls}" value="${escapeHtml(s.headlineAccent)}"/></div>
              <div><label class="${labelCls}">Primary CTA Button</label><input id="f_primaryCtaText" type="text" class="${inputCls}" value="${escapeHtml(s.primaryCtaText)}"/></div>
              <div><label class="${labelCls}">Secondary CTA Button</label><input id="f_secondaryCtaText" type="text" class="${inputCls}" value="${escapeHtml(s.secondaryCtaText)}"/></div>
            </div>
            <div><label class="${labelCls}">Hero Subheadline</label><textarea id="f_subheadline" rows="2" class="${inputCls}">${escapeHtml(s.subheadline)}</textarea></div>
            <div><label class="${labelCls}">Footer Meta Line</label><input id="f_footerMeta" type="text" class="${inputCls}" value="${escapeHtml(s.footerMeta)}"/></div>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Hero Highlight Stats (4 Cards)</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${(s.stats || []).map((st, i) => `
                <div class="p-3 rounded-xl x2a-surface border space-y-2">
                  <div class="text-xs font-extrabold text-[var(--x2a-indigo)]">Stat #${i + 1}</div>
                  <input data-stat-field="label" data-stat-idx="${i}" type="text" placeholder="Label" class="${inputCls}" value="${escapeHtml(st.label)}"/>
                  <input data-stat-field="value" data-stat-idx="${i}" type="text" placeholder="Value" class="${inputCls}" value="${escapeHtml(st.value)}"/>
                  <input data-stat-field="subtext" data-stat-idx="${i}" type="text" placeholder="Subtext" class="${inputCls}" value="${escapeHtml(st.subtext)}"/>
                </div>
              `).join('')}
            </div>
          </div>

          <button id="saveSiteBtn" type="button" class="w-full py-3 rounded-xl text-sm font-extrabold bg-[var(--x2a-indigo)] text-white shadow-sm hover:opacity-95 cursor-pointer">
            Save Site &amp; Hero Changes
          </button>
        `;

        document.getElementById('saveSiteBtn').onclick = () => {
          s.channelName = document.getElementById('f_channelName').value.trim() || 'MR INDIAN X2A';
          s.handle = document.getElementById('f_handle').value.trim() || '@MRINDIANX2A';
          s.subBadge = document.getElementById('f_subBadge').value.trim();
          s.youtubeUrl = document.getElementById('f_youtubeUrl').value.trim() || 'https://www.youtube.com/@MRINDIANX2A';
          s.instagramHandle = document.getElementById('f_instagramHandle').value.trim() || '@rraghu_84_';
          s.instagramUrl = document.getElementById('f_instagramUrl').value.trim() || 'https://www.instagram.com/rraghu_84_';
          s.headlineMain = document.getElementById('f_headlineMain').value.trim() || 'MR INDIAN';
          s.headlineAccent = document.getElementById('f_headlineAccent').value.trim() || 'X2A';
          s.primaryCtaText = document.getElementById('f_primaryCtaText').value.trim() || 'Visit @MRINDIANX2A on YouTube';
          s.secondaryCtaText = document.getElementById('f_secondaryCtaText').value.trim() || 'Browse Showcase';
          s.subheadline = document.getElementById('f_subheadline').value.trim();
          s.footerMeta = document.getElementById('f_footerMeta').value.trim();

          document.querySelectorAll('[data-stat-field]').forEach((inp) => {
            const idx = Number(inp.getAttribute('data-stat-idx'));
            const fld = inp.getAttribute('data-stat-field');
            if (s.stats[idx]) s.stats[idx][fld] = inp.value;
          });

          fullRefreshUI('Site & Hero updated!');
        };
        return;
      }

      if (activeStudioTab === 'theme') {
        const t = siteState.theme;
        studioBody.innerHTML = `
          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Light-Mode Theme Presets</h3>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              ${Object.entries(THEME_PRESETS).map(([key, p]) => `
                <button type="button" data-preset="${key}" class="preset-pick p-3 rounded-xl border text-left cursor-pointer ${
                  t.preset === key ? 'border-[var(--x2a-indigo)] ring-2 ring-[var(--x2a-indigo)]/25 x2a-surface' : 'x2a-surface hover:border-[var(--x2a-orange)]'
                }">
                  <div class="text-xs font-black text-[var(--x2a-ink)]">${p.label}</div>
                  <div class="mt-2 flex items-center gap-1.5">
                    <span class="w-4 h-4 rounded-full border" style="background:${p.paper}"></span>
                    <span class="w-4 h-4 rounded-full border" style="background:${p.red}"></span>
                    <span class="w-4 h-4 rounded-full border" style="background:${p.orange}"></span>
                    <span class="w-4 h-4 rounded-full border" style="background:${p.indigo}"></span>
                  </div>
                </button>
              `).join('')}
            </div>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Custom Color Tokens</h3>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
              ${[
                ['paper', 'Paper BG'],
                ['card', 'Card BG'],
                ['border', 'Border'],
                ['ink', 'Ink Text'],
                ['muted', 'Muted Text'],
                ['red', 'Accent Red'],
                ['orange', 'Accent Orange'],
                ['indigo', 'Accent Indigo']
              ].map(([k, lbl]) => `
                <div>
                  <label class="${labelCls}">${lbl}</label>
                  <div class="flex items-center gap-2">
                    <input id="c_${k}" type="color" value="${escapeHtml(t[k])}" class="w-10 h-9 rounded-lg border cursor-pointer bg-transparent"/>
                    <input id="ct_${k}" type="text" value="${escapeHtml(t[k])}" class="${inputCls}"/>
                  </div>
                </div>
              `).join('')}
            </div>
            <button id="saveThemeBtn" type="button" class="w-full mt-2 py-3 rounded-xl text-sm font-extrabold bg-[var(--x2a-indigo)] text-white hover:opacity-95 cursor-pointer">
              Apply &amp; Save Theme Colors
            </button>
          </div>
        `;

        document.querySelectorAll('.preset-pick').forEach((btn) => {
          btn.onclick = () => {
            const k = btn.getAttribute('data-preset');
            const pr = THEME_PRESETS[k];
            if (!pr) return;
            siteState.theme = { ...pr, preset: k };
            fullRefreshUI(`Applied ${pr.label} preset!`);
            renderStudioTab();
          };
        });

        ['paper', 'card', 'border', 'ink', 'muted', 'red', 'orange', 'indigo'].forEach((k) => {
          const cp = document.getElementById(`c_${k}`);
          const tp = document.getElementById(`ct_${k}`);
          cp.oninput = () => { tp.value = cp.value; };
          tp.oninput = () => { if (/^#[0-9A-Fa-f]{6}$/.test(tp.value)) cp.value = tp.value; };
        });

        document.getElementById('saveThemeBtn').onclick = () => {
          ['paper', 'card', 'border', 'ink', 'muted', 'red', 'orange', 'indigo'].forEach((k) => {
            t[k] = document.getElementById(`ct_${k}`).value.trim() || t[k];
          });
          t.preset = 'custom';
          fullRefreshUI('Theme colors saved!');
        };
        return;
      }

      if (activeStudioTab === 'sections') {
        const sec = siteState.sections;
        const toggles = [
          ['showHero', 'Show Hero Section'],
          ['showStats', 'Show Hero 4-Card Stats Strip'],
          ['showFeed', 'Show Showcase Feed & Category Tabs'],
          ['showHighlights', 'Show Content Pillars Section'],
          ['showMilestones', 'Show Milestone Progress Tracker'],
          ['showCommunity', 'Show Poll, Share Link & Idea Box']
        ];
        studioBody.innerHTML = `
          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Section Visibility Toggles</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              ${toggles.map(([key, lbl]) => `
                <label class="flex items-center justify-between p-3 rounded-xl x2a-surface border cursor-pointer text-xs sm:text-sm font-bold">
                  <span>${lbl}</span>
                  <input id="sec_${key}" type="checkbox" ${sec[key] ? 'checked' : ''} class="w-4 h-4 accent-[var(--x2a-indigo)]"/>
                </label>
              `).join('')}
            </div>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Navigation &amp; Section Headings</h3>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div><label class="${labelCls}">Nav Link 1</label><input id="s_navFeedLabel" type="text" class="${inputCls}" value="${escapeHtml(sec.navFeedLabel)}"/></div>
              <div><label class="${labelCls}">Nav Link 2</label><input id="s_navHighlightsLabel" type="text" class="${inputCls}" value="${escapeHtml(sec.navHighlightsLabel)}"/></div>
              <div><label class="${labelCls}">Nav Link 3</label><input id="s_navCommunityLabel" type="text" class="${inputCls}" value="${escapeHtml(sec.navCommunityLabel)}"/></div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div><label class="${labelCls}">Feed Eyebrow</label><input id="s_feedEyebrow" type="text" class="${inputCls}" value="${escapeHtml(sec.feedEyebrow)}"/></div>
              <div><label class="${labelCls}">Feed Heading</label><input id="s_feedHeading" type="text" class="${inputCls}" value="${escapeHtml(sec.feedHeading)}"/></div>
              <div><label class="${labelCls}">Highlights Heading</label><input id="s_highlightsHeading" type="text" class="${inputCls}" value="${escapeHtml(sec.highlightsHeading)}"/></div>
              <div><label class="${labelCls}">Community Heading</label><input id="s_communityHeading" type="text" class="${inputCls}" value="${escapeHtml(sec.communityHeading)}"/></div>
              <div><label class="${labelCls}">Milestones Title</label><input id="s_milestonesTitle" type="text" class="${inputCls}" value="${escapeHtml(sec.milestonesTitle)}"/></div>
              <div><label class="${labelCls}">Milestones Badge</label><input id="s_milestonesBadge" type="text" class="${inputCls}" value="${escapeHtml(sec.milestonesBadge)}"/></div>
            </div>
            <div><label class="${labelCls}">Feed Subheading</label><input id="s_feedSubheading" type="text" class="${inputCls}" value="${escapeHtml(sec.feedSubheading)}"/></div>
            <button id="saveSectionsBtn" type="button" class="w-full py-3 rounded-xl text-sm font-extrabold bg-[var(--x2a-indigo)] text-white hover:opacity-95 cursor-pointer">
              Save Sections &amp; Headings
            </button>
          </div>
        `;

        document.getElementById('saveSectionsBtn').onclick = () => {
          toggles.forEach(([key]) => {
            sec[key] = document.getElementById(`sec_${key}`).checked;
          });
          ['navFeedLabel', 'navHighlightsLabel', 'navCommunityLabel', 'feedEyebrow', 'feedHeading', 'feedSubheading', 'highlightsHeading', 'milestonesTitle', 'milestonesBadge', 'communityHeading'].forEach((k) => {
            sec[k] = document.getElementById(`s_${k}`).value.trim();
          });
          fullRefreshUI('Sections & headings updated!');
        };
        return;
      }

      if (activeStudioTab === 'drops') {
        const targetDrop = editingDropId === 'NEW'
          ? {
              id: `drop-${Date.now()}`,
              category: 'Gaming & Shorts',
              format: '9:16 Shorts',
              duration: '0:45',
              title: '',
              subtitle: '',
              brandTag: siteState.site.handle || '@MRINDIANX2A',
              accent: 'red',
              description: '',
              highlightNote: ''
            }
          : (siteState.drops.find((d) => d.id === editingDropId) || siteState.drops[0] || {
              id: `drop-${Date.now()}`,
              category: 'Gaming & Shorts',
              format: '9:16 Shorts',
              duration: '0:45',
              title: '',
              subtitle: '',
              brandTag: '@MRINDIANX2A',
              accent: 'red',
              description: '',
              highlightNote: ''
            });

        studioBody.innerHTML = `
          <div class="${cardCls}">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-sm font-black text-[var(--x2a-ink)]">${editingDropId === 'NEW' ? 'Add New Showcase Card' : 'Edit Selected Card'}</h3>
              <button id="newDropModeBtn" type="button" class="px-3 py-1 rounded-lg text-xs font-extrabold bg-emerald-50 text-emerald-700 border border-emerald-200 cursor-pointer">+ New Card</button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="${labelCls}">Category</label>
                <select id="d_category" class="${inputCls}">
                  ${['Gaming & Shorts', 'Music & Beats', 'GK & Kisan Info', 'Collabs & Balls'].map((cat) => `<option value="${cat}" ${targetDrop.category === cat ? 'selected' : ''}>${cat}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="${labelCls}">Accent Color</label>
                <select id="d_accent" class="${inputCls}">
                  ${['red', 'orange', 'indigo'].map((ac) => `<option value="${ac}" ${targetDrop.accent === ac ? 'selected' : ''}>${ac.toUpperCase()}</option>`).join('')}
                </select>
              </div>
              <div><label class="${labelCls}">Format Tag</label><input id="d_format" type="text" class="${inputCls}" value="${escapeHtml(targetDrop.format)}"/></div>
              <div><label class="${labelCls}">Duration</label><input id="d_duration" type="text" class="${inputCls}" value="${escapeHtml(targetDrop.duration)}"/></div>
              <div><label class="${labelCls}">Title</label><input id="d_title" type="text" class="${inputCls}" value="${escapeHtml(targetDrop.title)}"/></div>
              <div><label class="${labelCls}">Subtitle (Hindi/Hinglish)</label><input id="d_subtitle" type="text" class="${inputCls}" value="${escapeHtml(targetDrop.subtitle)}"/></div>
              <div class="sm:col-span-2"><label class="${labelCls}">Brand / Creator Tag</label><input id="d_brandTag" type="text" class="${inputCls}" value="${escapeHtml(targetDrop.brandTag)}"/></div>
            </div>
            <div><label class="${labelCls}">Description</label><textarea id="d_description" rows="2" class="${inputCls}">${escapeHtml(targetDrop.description)}</textarea></div>
            <div><label class="${labelCls}">Preview / Production Note</label><input id="d_highlightNote" type="text" class="${inputCls}" value="${escapeHtml(targetDrop.highlightNote)}"/></div>
            <button id="saveDropBtn" type="button" class="w-full py-2.5 rounded-xl text-sm font-extrabold bg-[var(--x2a-indigo)] text-white hover:opacity-95 cursor-pointer">
              ${editingDropId === 'NEW' ? 'Add Card to Showcase' : 'Save Card Changes'}
            </button>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">All Cards (${siteState.drops.length}) — Edit, Reorder or Delete</h3>
            <div class="space-y-2">
              ${siteState.drops.map((d, idx) => `
                <div class="p-3 rounded-xl x2a-surface border flex flex-wrap items-center justify-between gap-2">
                  <div class="min-w-0">
                    <div class="text-xs font-extrabold text-[var(--x2a-orange)]">${escapeHtml(d.category)} · ${escapeHtml(d.duration)}</div>
                    <div class="text-sm font-bold text-[var(--x2a-ink)] truncate">${escapeHtml(d.title || 'Untitled Card')}</div>
                  </div>
                  <div class="flex items-center gap-1.5 shrink-0">
                    <button type="button" data-move-drop="${idx}" data-dir="-1" class="move-drop px-2 py-1 rounded-lg x2a-subsurface border text-xs font-bold cursor-pointer" ${idx === 0 ? 'disabled' : ''}>↑</button>
                    <button type="button" data-move-drop="${idx}" data-dir="1" class="move-drop px-2 py-1 rounded-lg x2a-subsurface border text-xs font-bold cursor-pointer" ${idx === siteState.drops.length - 1 ? 'disabled' : ''}>↓</button>
                    <button type="button" data-edit-drop="${escapeHtml(d.id)}" class="edit-drop-item px-2.5 py-1 rounded-lg bg-indigo-50 text-[var(--x2a-indigo)] text-xs font-extrabold cursor-pointer">Edit</button>
                    <button type="button" data-del-drop="${escapeHtml(d.id)}" class="del-drop-item px-2.5 py-1 rounded-lg bg-red-50 text-[var(--x2a-red)] text-xs font-extrabold cursor-pointer">Delete</button>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>
        `;

        document.getElementById('newDropModeBtn').onclick = () => {
          editingDropId = 'NEW';
          renderStudioTab();
        };

        document.getElementById('saveDropBtn').onclick = () => {
          const titleVal = document.getElementById('d_title').value.trim();
          if (!titleVal) {
            showAdminToast('Please enter a card title.');
            return;
          }
          const payload = {
            id: targetDrop.id,
            category: document.getElementById('d_category').value,
            accent: document.getElementById('d_accent').value,
            format: document.getElementById('d_format').value.trim() || 'Shorts',
            duration: document.getElementById('d_duration').value.trim() || '0:45',
            title: titleVal,
            subtitle: document.getElementById('d_subtitle').value.trim(),
            brandTag: document.getElementById('d_brandTag').value.trim() || '@MRINDIANX2A',
            description: document.getElementById('d_description').value.trim(),
            highlightNote: document.getElementById('d_highlightNote').value.trim()
          };
          if (editingDropId === 'NEW') {
            siteState.drops.unshift(payload);
            editingDropId = payload.id;
          } else {
            const idx = siteState.drops.findIndex((x) => x.id === targetDrop.id);
            if (idx >= 0) siteState.drops[idx] = payload;
          }
          fullRefreshUI('Showcase card saved!');
          renderStudioTab();
        };

        document.querySelectorAll('.edit-drop-item').forEach((b) => {
          b.onclick = () => {
            editingDropId = b.getAttribute('data-edit-drop');
            renderStudioTab();
          };
        });

        document.querySelectorAll('.del-drop-item').forEach((b) => {
          b.onclick = () => {
            const id = b.getAttribute('data-del-drop');
            siteState.drops = siteState.drops.filter((x) => x.id !== id);
            if (editingDropId === id) editingDropId = siteState.drops[0]?.id || 'NEW';
            fullRefreshUI('Card deleted!');
            renderStudioTab();
          };
        });

        document.querySelectorAll('.move-drop').forEach((b) => {
          b.onclick = () => {
            const idx = Number(b.getAttribute('data-move-drop'));
            const dir = Number(b.getAttribute('data-dir'));
            const nextIdx = idx + dir;
            if (nextIdx < 0 || nextIdx >= siteState.drops.length) return;
            const temp = siteState.drops[idx];
            siteState.drops[idx] = siteState.drops[nextIdx];
            siteState.drops[nextIdx] = temp;
            fullRefreshUI('Card order updated!');
            renderStudioTab();
          };
        });
        return;
      }

      if (activeStudioTab === 'pillars') {
        studioBody.innerHTML = `
          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Content Pillars Editor</h3>
            <div class="space-y-3">
              ${(siteState.pillars || []).map((p, idx) => `
                <div class="p-3 rounded-xl x2a-surface border space-y-2">
                  <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                    <input data-p-idx="${idx}" data-p-f="icon" type="text" placeholder="Icon" class="${inputCls}" value="${escapeHtml(p.icon)}"/>
                    <input data-p-idx="${idx}" data-p-f="leftTag" type="text" placeholder="Left Tag" class="${inputCls}" value="${escapeHtml(p.leftTag)}"/>
                    <input data-p-idx="${idx}" data-p-f="rightTag" type="text" placeholder="Right Tag" class="${inputCls}" value="${escapeHtml(p.rightTag)}"/>
                  </div>
                  <input data-p-idx="${idx}" data-p-f="title" type="text" placeholder="Pillar Title" class="${inputCls}" value="${escapeHtml(p.title)}"/>
                  <textarea data-p-idx="${idx}" data-p-f="description" rows="2" class="${inputCls}">${escapeHtml(p.description)}</textarea>
                </div>
              `).join('')}
            </div>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Milestones Progress Editor (0–100%)</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${(siteState.milestones || []).map((m, idx) => `
                <div class="p-3 rounded-xl x2a-surface border space-y-2">
                  <div class="grid grid-cols-2 gap-2">
                    <input data-m-idx="${idx}" data-m-f="stage" type="text" class="${inputCls}" value="${escapeHtml(m.stage)}"/>
                    <input data-m-idx="${idx}" data-m-f="target" type="text" class="${inputCls}" value="${escapeHtml(m.target)}"/>
                  </div>
                  <input data-m-idx="${idx}" data-m-f="title" type="text" class="${inputCls}" value="${escapeHtml(m.title)}"/>
                  <div>
                    <label class="${labelCls}">Progress % (${Number(m.progress) || 0}%)</label>
                    <input data-m-idx="${idx}" data-m-f="progress" type="number" min="0" max="100" class="${inputCls}" value="${Number(m.progress) || 0}"/>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>

          <button id="savePillarsBtn" type="button" class="w-full py-3 rounded-xl text-sm font-extrabold bg-[var(--x2a-indigo)] text-white hover:opacity-95 cursor-pointer">
            Save Pillars &amp; Milestones
          </button>
        `;

        document.getElementById('savePillarsBtn').onclick = () => {
          document.querySelectorAll('[data-p-idx]').forEach((el) => {
            const idx = Number(el.getAttribute('data-p-idx'));
            const f = el.getAttribute('data-p-f');
            if (siteState.pillars[idx]) siteState.pillars[idx][f] = el.value;
          });
          document.querySelectorAll('[data-m-idx]').forEach((el) => {
            const idx = Number(el.getAttribute('data-m-idx'));
            const f = el.getAttribute('data-m-f');
            if (siteState.milestones[idx]) {
              siteState.milestones[idx][f] = f === 'progress'
                ? Math.max(0, Math.min(100, Number(el.value) || 0))
                : el.value;
            }
          });
          fullRefreshUI('Pillars & milestones updated!');
        };
        return;
      }

      if (activeStudioTab === 'community') {
        studioBody.innerHTML = `
          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Poll Question &amp; Vote Counts</h3>
            <div><label class="${labelCls}">Poll Question</label><input id="poll_question" type="text" class="${inputCls}" value="${escapeHtml(siteState.poll.question)}"/></div>
            <div class="space-y-2">
              ${siteState.poll.options.map((opt, idx) => `
                <div class="grid grid-cols-12 gap-2 items-center">
                  <input data-poll-opt-idx="${idx}" data-poll-f="label" type="text" class="col-span-8 ${inputCls}" value="${escapeHtml(opt.label)}"/>
                  <input data-poll-opt-idx="${idx}" data-poll-f="votes" type="number" min="0" class="col-span-4 ${inputCls}" value="${Number(opt.votes) || 0}"/>
                </div>
              `).join('')}
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button id="savePollBtn" type="button" class="flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-[var(--x2a-indigo)] text-white cursor-pointer">Save Poll</button>
              <button id="resetVotesBtn" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-amber-50 text-amber-900 border border-amber-300 cursor-pointer">Reset Votes to 0</button>
            </div>
          </div>

          <div class="${cardCls}">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-black text-[var(--x2a-ink)]">Viewer Ideas (${siteState.viewerIdeas.length})</h3>
              <button id="clearAllIdeasBtn" type="button" class="px-2.5 py-1 rounded-lg bg-red-50 text-[var(--x2a-red)] text-xs font-extrabold cursor-pointer">Clear All</button>
            </div>
            <div class="space-y-2">
              ${siteState.viewerIdeas.length ? siteState.viewerIdeas.map((idea, idx) => `
                <div class="p-2.5 rounded-xl x2a-surface border flex items-center justify-between gap-2 text-xs sm:text-sm">
                  <span class="break-words">${escapeHtml(idea)}</span>
                  <button type="button" data-studio-del-idea="${idx}" class="studio-del-idea px-2.5 py-1 rounded-lg bg-red-50 text-[var(--x2a-red)] text-xs font-extrabold shrink-0 cursor-pointer">Delete</button>
                </div>
              `).join('') : '<p class="text-xs x2a-muted">No viewer ideas submitted yet.</p>'}
            </div>
          </div>
        `;

        document.getElementById('savePollBtn').onclick = () => {
          siteState.poll.question = document.getElementById('poll_question').value.trim() || 'Viewer Poll: Next Upload Pick';
          document.querySelectorAll('[data-poll-opt-idx]').forEach((el) => {
            const idx = Number(el.getAttribute('data-poll-opt-idx'));
            const f = el.getAttribute('data-poll-f');
            if (siteState.poll.options[idx]) {
              siteState.poll.options[idx][f] = f === 'votes' ? Math.max(0, Number(el.value) || 0) : el.value;
            }
          });
          selectedPollIndex = null;
          fullRefreshUI('Poll updated!');
        };

        document.getElementById('resetVotesBtn').onclick = () => {
          siteState.poll.options.forEach((o) => { o.votes = 0; });
          selectedPollIndex = null;
          fullRefreshUI('All poll votes reset to 0!');
          renderStudioTab();
        };

        document.getElementById('clearAllIdeasBtn').onclick = () => {
          siteState.viewerIdeas = [];
          fullRefreshUI('Cleared all viewer ideas!');
          renderStudioTab();
        };

        document.querySelectorAll('.studio-del-idea').forEach((b) => {
          b.onclick = () => {
            const i = Number(b.getAttribute('data-studio-del-idea'));
            siteState.viewerIdeas.splice(i, 1);
            fullRefreshUI('Idea deleted!');
            renderStudioTab();
          };
        });
        return;
      }

      if (activeStudioTab === 'backup') {
        studioBody.innerHTML = `
          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Change Admin Password</h3>
            <div class="flex flex-col sm:flex-row gap-2.5">
              <input id="newPasskeyInput" type="password" autocomplete="new-password" class="${inputCls}" value="" placeholder="Enter new admin password"/>
              <button id="savePasskeyBtn" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-[var(--x2a-indigo)] text-white shrink-0 cursor-pointer">Update Password</button>
            </div>
          </div>

          <div class="${cardCls}">
            <h3 class="text-sm font-black text-[var(--x2a-ink)]">Export / Import JSON Backup</h3>
            <textarea id="jsonBackupBox" rows="7" class="${inputCls} font-mono text-xs">${escapeHtml(JSON.stringify(siteState, null, 2))}</textarea>
            <div class="flex flex-wrap gap-2.5">
              <button id="copyJsonBtn" type="button" class="px-4 py-2 rounded-xl text-xs font-extrabold x2a-surface border hover:border-[var(--x2a-indigo)] cursor-pointer">Copy JSON</button>
              <button id="importJsonBtn" type="button" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-[var(--x2a-orange)] text-white cursor-pointer">Import JSON</button>
            </div>
          </div>

          <div class="${cardCls} border-red-200 bg-red-50/40">
            <h3 class="text-sm font-black text-[var(--x2a-red)]">Reset All Changes to Default</h3>
            <p class="text-xs x2a-muted">Sabhi custom edits, drops, colors, poll votes aur ideas ko default MR INDIAN X2A state par reset karega.</p>
            <button id="resetAllDefaultBtn" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-[var(--x2a-red)] text-white cursor-pointer">
              Reset Everything to Default
            </button>
          </div>
        `;

        document.getElementById('savePasskeyBtn').onclick = () => {
          const val = document.getElementById('newPasskeyInput').value;
          if (!val || val.trim().length < 4) {
            showAdminToast('Password must be at least 4 characters.');
            return;
          }
          updateStoredPassword(val.trim());
          document.getElementById('newPasskeyInput').value = '';
          showAdminToast('Admin password updated!');
        };

        document.getElementById('copyJsonBtn').onclick = () => {
          const box = document.getElementById('jsonBackupBox');
          box.select();
          document.execCommand('copy');
          showAdminToast('JSON backup copied to clipboard!');
        };

        document.getElementById('importJsonBtn').onclick = () => {
          try {
            const parsed = JSON.parse(document.getElementById('jsonBackupBox').value);
            localStorage.setItem(STORAGE_KEY_STATE, JSON.stringify(parsed));
            siteState = loadSiteState();
            selectedPollIndex = null;
            fullRefreshUI('Imported JSON backup!');
            renderStudioTab();
          } catch (err) {
            showAdminToast('Invalid JSON format. Please check and try again.');
          }
        };

        document.getElementById('resetAllDefaultBtn').onclick = () => {
          localStorage.removeItem(STORAGE_KEY_STATE);
          siteState = deepClone(DEFAULT_STATE);
          selectedPollIndex = null;
          fullRefreshUI('Reset all website changes to default!');
          renderStudioTab();
        };
      }
    }

    // Initial render
    getStoredPasswordHash();
    applyThemeAndSections();
    renderContentCards();
    renderPillarsAndMilestones();
    renderPoll();
    renderViewerIdeas();
    applyAdminAuthUI();
  </script>
</body>
</html>
