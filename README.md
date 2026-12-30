<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jael Hierso</title>
    <link href="img/icons/Logo/umi.png" rel="shortcut icon"/>

    <!-- ===================================================
         POLICES 
    =================================================== -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Fredoka:wght@500;600;700&family=Nunito:wght@400;500;600;700;800&family=Oswald:wght@400;500;600;700&family=Poppins:wght@300;400;500;600;700&family=Press+Start+2P&display=swap" rel="stylesheet">

    <style>
        :root {
            --navy-deep: #0f2942;
            --blue-primary: #1d4e78;
            --blue-medium: #2e6fa3;
            --blue-soft: #e6f2f8;
            --teal-accent: #1f7a6d;
            --green-primary: #2e8b6b;
            --green-light: #48a986;
            --green-soft: #e3f4ed;
            --surface-light: #f4f9fc;
            --surface-card: rgba(255, 255, 255, 0.92);
            --text-dark: #102438;
            --text-muted: #3c5a73;
            --text-light: #f2f8fc;
            --border-subtle: rgba(29, 78, 120, 0.22);

            --hero-pad-x: 4%;
            --hero-shift-x: -24px;
            --hero-shift-y: 0px;
            --skills-shift-x: 0px;
            --skills-shift-y: 0px;
            --projects-shift-x: 0px;
            --projects-shift-y: 0px;
            --about-shift-x: 0px;
            --about-shift-y: 0px;
            --contact-shift-x: 0px;
            --contact-shift-y: 0px;
            --skills-portrait-size: 1350px;
            --cv-portrait-size: 800px;
            --projects-logo-size: 300px;
            --projects-logo-x: 48%;
            --projects-logo-y: 30%;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            color: var(--text-dark);
            background-color: var(--navy-deep);
            min-height: 100vh;
            overflow-x: hidden;
        }

        .section-container {
            padding: 78px 6%;
            transform: translate(var(--section-shift-x, 0px), var(--section-shift-y, 0px));
        }

        .section-inner {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-heading-dark {
            display: inline-flex;
            align-items: center;
            font-family: Cambria, 'Oswald', Georgia, serif;
            font-size: 2.55rem;
            font-weight: 700;
            color: #ffffff;
            background: rgba(19, 54, 86, 0.92);
            border: 3px solid var(--green-primary);
            border-left: 8px solid #63c5a1;
            padding: 8px 28px;
            transform: skewX(-14deg);
            border-radius: 4px;
            box-shadow: 8px 8px 0 rgba(10, 25, 42, 0.35);
            margin-bottom: 26px;
        }

        .section-heading-dark > * {
            transform: skewX(14deg);
        }
    </style>
</head>
<body id="top">

   
    <style>
        .site-header {
            position: sticky;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 24px;
            height: 92px;
            background-color: #0e2b3d;
            padding: 0 68px 0 36px;
            border-bottom: 5.5px solid rgb(193, 216, 229);
            box-shadow: 0 6px 24px rgba(10, 25, 42, 0.28);
        }

        .brand-group {
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
            flex-shrink: 0;
        }

        .brand-logo-link {
            line-height: 0;
            display: inline-flex;
            align-items: center;
            transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .brand-logo-link:hover {
            transform: scale(1.03);
        }

        .brand-logo-img {
            display: block;
            height: 160px !important;
            width: auto !important;
            max-width: none !important;
            max-height: none !important;
            object-fit: contain;
        }

        .brand-role {
            position: absolute;
            top: 110px;
            left: 14px;
            overflow: hidden;
            display: inline-flex;
            align-items: center;
            white-space: nowrap;
            font-family: 'Oswald', sans-serif;
            font-size: 1.05rem;
            font-weight: 600;
            letter-spacing: 0.6px;
            color: #ffffff;
            background-color: #184963;
            border: 5.5px solid rgb(193, 216, 229);
            padding: 6px 22px;
            transform: skewX(-18deg);
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(10, 25, 42, 0.28);
        }

        .brand-role span {
            position: relative;
            z-index: 2;
            display: inline-block;
            transform: skewX(18deg);
        }

        .nav-group {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-right: 32px;
            font-family: 'Oswald', sans-serif;
        }

        .nav-btn,
        .nav-btn-cv {
            position: relative;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            font-size: 1rem;
            padding: 10px 20px;
            transform: skewX(-14deg);
            border-radius: 4px;
            box-shadow: 6px 6px 0 rgba(7, 19, 32, 0.45);
            transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
        }

        .nav-btn span,
        .nav-btn-cv span {
            display: inline-block;
            transform: skewX(14deg);
        }

        .nav-btn {
            background-color: #1f5c7a;
            color: #ffffff;
            font-weight: 600;
            letter-spacing: 0.5px;
            border: 3px solid #C1D8E5;
            border-left: 8px solid #C1D8E5;
        }

        .nav-btn:hover,
        .nav-btn:focus-visible,
        .nav-btn.is-selected {
            background-color: #2b8a78;
            border-color: #9cdcc0;
            outline: none;
            transform: skewX(-14deg) translateX(-6px);
            box-shadow: 6px 6px 0 rgba(7, 19, 32, 0.55);
        }

        .nav-btn-cv {
            background-color: #2b8a78;
            color: #ffffff;
            font-weight: 600;
            letter-spacing: 0.5px;
            border: 3px solid #bfe9da;
            border-left: 8px solid #ffffff;
        }

        .nav-btn-cv:hover,
        .nav-btn-cv:focus-visible,
        .nav-btn-cv.is-selected {
            background-color: #4db19f;
            border-color: #3c818a;
            outline: none;
            transform: skewX(-14deg) translateX(-6px);
            box-shadow: 6px 6px 0 rgba(7, 19, 32, 0.55);
        }

        .lang-toggle-wrapper {
            position: relative;
            margin-left: 60px;
            display: inline-grid;
            grid-template-columns: 1fr 1fr;
            align-items: center;
            background: rgba(11, 28, 46, 0.72);
            border: 2px solid rgba(193, 216, 229, 0.55);
            border-radius: 10px;
            padding: 3px;
            box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.25);
            overflow: hidden;
        }

        .lang-slider-thumb {
            position: absolute;
            top: 3px;
            bottom: 3px;
            left: 3px;
            width: calc(50% - 3px);
            background-color: var(--green-primary);
            border-radius: 7px;
            box-shadow: 0 3px 10px rgba(46, 139, 107, 0.45);
            transform: translateX(0%);
            transition: transform 0.34s cubic-bezier(0.34, 1.48, 0.64, 1);
            pointer-events: none;
            z-index: 1;
        }

        .lang-toggle-wrapper[data-active-lang="en"] .lang-slider-thumb {
            transform: translateX(100%);
        }

        .lang-option-btn {
            position: relative;
            z-index: 2;
            border: none;
            background: transparent;
            color: #bfe9da;
            font-family: 'Oswald', sans-serif;
            font-size: 0.92rem;
            font-weight: 600;
            letter-spacing: 0.5px;
            padding: 6px 12px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
            transition: color 0.25s ease, transform 0.2s ease;
        }

        .lang-option-btn.is-active {
            color: #ffffff;
            text-shadow: 0 1px 2px rgba(0, 0, 0, 0.25);
        }

        .lang-dot {
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background-color: #ffffff;
            opacity: 0;
            transform: scale(0.3);
            transition: opacity 0.25s ease, transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .lang-option-btn.is-active .lang-dot {
            opacity: 1;
            transform: scale(1);
        }

        @media (max-width: 960px) {
            .site-header {
                padding: 12px 20px;
                height: auto;
                align-items: center;
                flex-wrap: wrap;
            }
            .brand-logo-img { height: 76px !important; }
            .brand-role {
                position: relative;
                top: 0;
                left: 0;
                font-size: 0.85rem;
                margin-left: 8px;
            }
            .nav-group {
                margin-right: 0;
                flex-wrap: wrap;
                gap: 8px;
            }
            .lang-toggle-wrapper { margin-left: 12px; }
        }
    </style>

    
    <header class="site-header">
        <div class="brand-group">
            <a href="#top" class="brand-logo-link">
                <img src="img/icons/txt.png" alt="Logo Jael Hierso" class="brand-logo-img">
            </a>
            <div class="brand-role">
                <span data-i18n="header_role">Game Designer • En recherche de stage</span>
            </div>
        </div>

        <nav class="nav-group">
            <a href="#projets" class="nav-btn"><span data-i18n="nav_projects">Projets</span></a>
            <a href="#competences" class="nav-btn"><span data-i18n="nav_skills">Compétences</span></a>
            <a href="#apropos" class="nav-btn"><span data-i18n="nav_about">À propos de moi</span></a>
            <a href="#contact" class="nav-btn"><span data-i18n="nav_contact">Contact</span></a>
            <a id="header-cv-link" href="documents/CV_Jael_Hierso.pdf" download="CV_Jael_Hierso.pdf" class="nav-btn-cv"><span data-i18n="nav_cv">CV</span></a>

            <div class="lang-toggle-wrapper" id="lang-toggle" data-active-lang="fr" role="group" aria-label="Sélecteur de langue">
                <span class="lang-slider-thumb" aria-hidden="true"></span>
                <button type="button" id="lang-btn-fr" class="lang-option-btn is-active" onclick="setLanguage('fr')" aria-pressed="true">
                    <span class="lang-dot"></span>
                    <span>FR</span>
                </button>
                <button type="button" id="lang-btn-en" class="lang-option-btn" onclick="setLanguage('en')" aria-pressed="false">
                    <span class="lang-dot"></span>
                    <span>EN</span>
                </button>
            </div>
        </nav>
    </header>

    <!-- ===================================================
         SCRIPTS : HEADER
    =================================================== -->
    <script>
        const HEADER_I18N = {
            fr: {
                header_role: 'Game Designer • En recherche de stage',
                nav_skills: 'Compétences',
                nav_projects: 'Projets',
                nav_about: 'À propos de moi',
                nav_contact: 'Contact',
                nav_cv: 'CV'
            },
            en: {
                header_role: 'Game Designer • Looking for an internship',
                nav_skills: 'Skills',
                nav_projects: 'Projects',
                nav_about: 'About me',
                nav_contact: 'Contact',
                nav_cv: 'Resume'
            }
        };

        const CV_FILES_BY_LANG = {
            fr: { href: 'documents/CV_Jael_Hierso.pdf', download: 'CV_Jael_Hierso.pdf' },
            en: { href: 'documents/CV_Jael_Hierso_EN.pdf', download: 'CV_Jael_Hierso_EN.pdf' }
        };

        function applyHeaderLanguage(lang) {
            const normalizedLang = lang === 'en' ? 'en' : 'fr';
            const dict = HEADER_I18N[normalizedLang] || HEADER_I18N.fr;
            document.querySelectorAll('.site-header [data-i18n]').forEach((el) => {
                const key = el.dataset.i18n;
                if (dict[key]) el.textContent = dict[key];
            });
            document.documentElement.lang = normalizedLang;

            const cvLink = document.getElementById('header-cv-link');
            const cvConfig = CV_FILES_BY_LANG[normalizedLang] || CV_FILES_BY_LANG.fr;
            if (cvLink) {
                cvLink.href = cvConfig.href;
                cvLink.setAttribute('download', cvConfig.download);
            }
        }

        function setLanguage(lang) {
            const normalizedLang = lang === 'en' ? 'en' : 'fr';
            const wrapper = document.getElementById('lang-toggle');
            const btnFr = document.getElementById('lang-btn-fr');
            const btnEn = document.getElementById('lang-btn-en');
            if (!wrapper || !btnFr || !btnEn) return;
            wrapper.setAttribute('data-active-lang', normalizedLang);
            btnFr.classList.toggle('is-active', normalizedLang === 'fr');
            btnEn.classList.toggle('is-active', normalizedLang === 'en');
            btnFr.setAttribute('aria-pressed', String(normalizedLang === 'fr'));
            btnEn.setAttribute('aria-pressed', String(normalizedLang === 'en'));
            applyHeaderLanguage(normalizedLang);
        }

        applyHeaderLanguage('fr');
    </script>



  
    <style>
        .presentation-section {
            position: relative;
            width: 100%;
            overflow: visible;
            background-color: #0e2b3d;
        }

        .hero-top-bar {
            position: relative;
            z-index: 30;
            height: 78px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 24px;
            background-color: #0b2231;
            border-top: 4px solid #C1D8E5;
            border-bottom: 4px solid #C1D8E5;
            padding-right: 32px;
        }

        .hero-static-banner {
            position: relative;
            display: inline-flex;
            align-items: center;
            height: 100%;
            padding: 0 54px 0 36px;
            background-color: #1f5c7a;
            color: #ffffff;
            font-family: 'Oswald', sans-serif;
            font-size: 1.06rem;
            font-weight: 600;
            letter-spacing: 0.5px;
            white-space: nowrap;
            clip-path: polygon(0 0, 100% 0, calc(100% - 22px) 100%, 0 100%);
            pointer-events: none;
            user-select: none;
        }

        .hero-static-banner::after {
            content: "";
            position: absolute;
            top: 0;
            right: -18px;
            width: 18px;
            height: 100%;
            background-color: #cfd4dc;
            transform: skewX(-17deg);
            pointer-events: none;
        }

        .hero-banner-wrap {
            position: relative;
            display: inline-flex;
            align-items: center;
            height: 100%;
            flex-shrink: 0;
        }

        .hero-banner-stripe {
            position: relative;
            width: 18px;
            height: 100%;
            background-color: #cfd4dc;
            margin-left: -12px;
            transform: skewX(-17deg);
            z-index: 2;
            pointer-events: none;
        }

        .hero-socials-inline {
            display: inline-flex;
            align-items: center;
            gap: 44px;
            margin: 0 auto;
        }

        .hero-social-pill {
            width: 56px;
            height: 56px;
            border-radius: 10px;
            background-color: #1f5c7a;
            border: 2.5px solid #C1D8E5;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            color: #ffffff;
            transition: background-color 0.2s ease, border-color 0.2s ease;
        }

        .hero-social-pill:hover,
        .hero-social-pill:focus-visible {
            background-color: #2b8a78;
            border-color: #ffffff;
            outline: none;
        }

        .hero-social-pill svg {
            width: 26px;
            height: 26px;
            display: block;
            fill: currentColor;
        }

        .stage-trigger-wrap {
            position: relative;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            z-index: 40;
            transition: opacity 0.3s ease, transform 0.3s ease;
        }

        .stage-circle-trigger {
            position: relative;
            width: 110px;
            height: 110px;
            margin-top: -56px;
            border-radius: 50%;
            border: 4px solid #C1D8E5;
            background-color: #0e2b3d;
            color: #ffffff;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            box-shadow: 0 10px 26px rgba(4, 14, 24, 0.55);
            overflow: hidden;
            transition: border-color 0.22s ease, transform 0.25s ease;
        }

        .stage-circle-trigger:hover,
        .stage-circle-trigger:focus-visible {
            border-color: #ffffff;
            outline: none;
        }

        .stage-circle-img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
            display: block;
            animation: umiSpinIdle 10s linear infinite;
            transition: filter 0.32s ease;
            pointer-events: none;
        }

        .stage-circle-label {
            position: absolute;
            inset: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0 10px;
            font-family: 'Oswald', sans-serif;
            font-size: 0.84rem;
            font-weight: 700;
            line-height: 1.15;
            background-color: rgba(7, 22, 33, 0.8);
            opacity: 0;
            transition: opacity 0.32s ease;
            pointer-events: none;
        }

        .stage-circle-trigger:hover .stage-circle-img,
        .stage-circle-trigger:focus-visible .stage-circle-img,
        .stage-circle-trigger.is-periodic-hint .stage-circle-img {
            filter: brightness(0.42) blur(1.5px);
        }

        .stage-circle-trigger:hover .stage-circle-label,
        .stage-circle-trigger:focus-visible .stage-circle-label,
        .stage-circle-trigger.is-periodic-hint .stage-circle-label {
            opacity: 1;
        }

        .stage-trigger-wrap.is-stage-active {
            opacity: 0;
            transform: scale(0.5);
            pointer-events: none;
        }

        @keyframes umiSpinIdle {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .hero-stage-viewport {
            position: relative;
            width: 100%;
            height: clamp(360px, 44vw, 540px);
            background-color: #0e2b3d;
            overflow: hidden;
        }

        .hero-panel {
            position: absolute;
            inset: 0;
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transform: translateY(16px) scale(1.015);
            transition:
                opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1),
                transform 0.75s cubic-bezier(0.22, 1, 0.36, 1),
                visibility 0.65s ease;
        }

        .hero-panel.is-active {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
            transform: translateY(0) scale(1);
            z-index: 2;
        }

        .hero-video-wrap {
            width: 100%;
            height: 100%;
            background-color: #0e2b3d;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .hero-video {
            width: 100%;
            height: 100%;
            object-fit: fill;
            display: block;
        }

        .hero-stage-scene {
            position: relative;
            width: 100%;
            height: 100%;
            min-height: 360px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 36px;
            padding: 68px 6% 48px;
            background:
                linear-gradient(115deg, rgba(232, 245, 248, 0.92) 0%, rgba(207, 234, 238, 0.84) 55%, rgba(31, 122, 109, 0.34) 100%),
                url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
        }

        .stage-back-btn {
            position: absolute;
            top: 22px;
            right: 28px;
            z-index: 20;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-family: 'Oswald', sans-serif;
            font-size: 1.05rem;
            font-weight: 700;
            letter-spacing: 0.6px;
            color: #0e2b3d;
            background-color: #f4f9fc;
            border: 3px solid #1f5c7a;
            border-radius: 6px;
            padding: 9px 22px;
            box-shadow: 0 6px 18px rgba(10, 35, 50, 0.35);
            cursor: pointer;
            transition: background-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
        }

        .stage-back-btn:hover,
        .stage-back-btn:focus-visible {
            background-color: #1f5c7a;
            color: #ffffff;
            transform: translateY(-2px);
            outline: none;
        }

        .hero-ambient-wave {
            position: absolute;
            left: -8%;
            right: -8%;
            bottom: 0;
            height: 92px;
            background: radial-gradient(ellipse at center, rgba(255, 255, 255, 0.35) 0%, rgba(72, 169, 134, 0.14) 55%, transparent 78%);
            animation: ambientSwell 5.8s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes ambientSwell {
            0%, 100% { transform: translateX(-2.5%) scaleY(0.92); opacity: 0.55; }
            50% { transform: translateX(2.5%) scaleY(1.08); opacity: 0.9; }
        }

        .stage-flow-col {
            position: relative;
            z-index: 4;
            width: min(580px, 100%);
            display: flex;
            flex-direction: column;
        }

        .pixel-speech-card {
            position: relative;
            background: rgba(19, 54, 86, 0.96);
            color: #f2f8fc;
            border: 4px solid var(--green-light);
            box-shadow:
                0 0 0 3px var(--navy-deep),
                10px 10px 0 rgba(15, 41, 66, 0.28);
            padding: 20px 24px;
            transform: translateY(16px);
            opacity: 0;
            transition:
                opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1),
                transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .hero-panel.is-active .pixel-speech-card {
            opacity: 1;
            transform: translateY(0);
        }

        .pixel-speech-tag {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.58rem;
            letter-spacing: 0.8px;
            color: #bfe9da;
            margin-bottom: 12px;
        }

        .pixel-speech-text {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.72rem;
            line-height: 1.9;
            color: #ffffff;
            min-height: 62px;
        }

        .pixel-caret {
            display: inline-block;
            width: 8px;
            height: 12px;
            background: #8ad8ba;
            margin-left: 6px;
            vertical-align: middle;
            animation: caretPulse 0.8s steps(2, end) infinite;
        }

        @keyframes caretPulse { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

        .rpg-choice-window {
            background: rgba(255, 255, 255, 0.96);
            border: 4px solid var(--blue-primary);
            box-shadow:
                0 0 0 3px var(--navy-deep),
                10px 10px 0 rgba(29, 78, 120, 0.24);
            padding: 0 24px;
            margin-top: 0;
            max-height: 0;
            opacity: 0;
            visibility: hidden;
            overflow: hidden;
            transform: translateY(18px) scale(0.985);
            transition:
                max-height 0.75s cubic-bezier(0.22, 1, 0.36, 1),
                padding 0.65s cubic-bezier(0.22, 1, 0.36, 1),
                margin-top 0.65s cubic-bezier(0.22, 1, 0.36, 1),
                opacity 0.6s cubic-bezier(0.22, 1, 0.36, 1),
                transform 0.75s cubic-bezier(0.22, 1, 0.36, 1),
                visibility 0.6s ease;
        }

        .rpg-choice-window.is-revealed {
            margin-top: 18px;
            padding: 22px 24px;
            max-height: 320px;
            opacity: 1;
            visibility: visible;
            transform: translateY(0) scale(1);
        }

        .rpg-choice-question {
            font-family: 'Poppins', sans-serif;
            font-size: 1.06rem;
            font-weight: 600;
            color: var(--navy-deep);
            line-height: 1.55;
            margin-bottom: 16px;
        }

        .rpg-choice-options { display: flex; gap: 14px; flex-wrap: wrap; }

        .rpg-option-btn {
            position: relative;
            font-family: 'Press Start 2P', monospace;
            font-size: 0.72rem;
            padding: 13px 22px 13px 40px;
            color: #ffffff;
            background: var(--blue-primary);
            border: 3px solid var(--navy-deep);
            cursor: pointer;
            transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.24s ease;
        }

        .rpg-option-btn::before {
            content: ">";
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: #bfe9da;
            opacity: 0;
            transition: opacity 0.2s ease;
        }

        .rpg-option-btn:hover,
        .rpg-option-btn:focus-visible {
            background: var(--green-primary);
            transform: translateY(-3px);
            outline: none;
        }

        .rpg-option-btn:hover::before,
        .rpg-option-btn:focus-visible::before,
        .rpg-option-btn.is-selected::before {
            opacity: 1;
        }

        .rpg-option-btn.is-selected { background: var(--teal-accent); }

        .rpg-outcome-msg {
            margin-top: 0;
            max-height: 0;
            overflow: hidden;
            opacity: 0;
            font-size: 0.98rem;
            font-weight: 600;
            color: var(--teal-accent);
            transform: translateY(10px);
            transition: margin-top 0.55s ease, max-height 0.65s ease, opacity 0.6s ease, transform 0.7s ease;
        }

        .rpg-outcome-msg.is-visible {
            margin-top: 14px;
            max-height: 90px;
            opacity: 1;
            transform: translateY(0);
        }

        .hero-boat-zone {
            position: relative;
            z-index: 3;
            flex-shrink: 0;
            padding-right: 3%;
            align-self: flex-end;
        }

        .boat-box {
            position: relative;
            display: inline-flex;
            flex-direction: column;
            align-items: center;
            transform: translateX(44px);
            opacity: 0;
            transition: opacity 0.8s cubic-bezier(0.22, 1, 0.36, 1), transform 0.95s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .hero-panel.is-active .boat-box {
            opacity: 1;
            transform: translateX(0);
        }

        @keyframes boatNavigate {
            0%   { transform: translateY(0px) rotate(-1.6deg); }
            25%  { transform: translateY(-9px) rotate(1.3deg); }
            50%  { transform: translateY(-2px) rotate(2.1deg); }
            75%  { transform: translateY(-10px) rotate(-0.9deg); }
            100% { transform: translateY(0px) rotate(-1.6deg); }
        }

        .boat-sprite {
            width: 255px;
            max-width: 44vw;
            height: auto;
            display: block;
            image-rendering: pixelated;
            animation: boatNavigate 4.4s ease-in-out infinite;
            transform-origin: center bottom;
            filter: drop-shadow(0 12px 14px rgba(10, 35, 50, 0.3));
            position: relative;
            z-index: 2;
        }

        @keyframes wakeRipple {
            0%, 100% { transform: scaleX(0.88); opacity: 0.5; }
            50% { transform: scaleX(1.16); opacity: 0.92; }
        }

        .boat-wake {
            width: 220px;
            height: 16px;
            margin-top: -8px;
            border-radius: 50%;
            background: radial-gradient(ellipse at center, rgba(255, 255, 255, 0.88) 0%, rgba(255, 255, 255, 0.28) 60%, transparent 85%);
            animation: wakeRipple 2.9s ease-in-out infinite;
            z-index: 1;
        }

        @media (max-width: 960px) {
            .hero-top-bar { height: auto; flex-wrap: wrap; padding: 10px 16px; }
            .hero-static-banner { clip-path: none; padding: 8px 16px; border-radius: 4px; font-size: 0.88rem; }
            .hero-banner-stripe { display: none; }
            .hero-socials-inline { gap: 22px; }
            .stage-circle-trigger { width: 82px; height: 82px; margin-top: 0; margin-bottom: 0; }
            .hero-stage-scene { flex-direction: column; justify-content: center; padding: 64px 6% 32px; }
            .stage-back-btn { top: 14px; right: 16px; padding: 7px 16px; font-size: 0.95rem; }
        }
    </style>

    
    <section id="presentation" class="presentation-section">
        <div class="hero-stage-viewport">
            <div id="heroVideoPanel" class="hero-panel is-active">
                <div class="hero-video-wrap">
                    <img id="heroVideo" class="hero-video" src="img/JaelHiersoportfolio1-ezgif.com-resize.gif" alt="Animation portfolio Jael Hierso">
                </div>
            </div>

            <div id="heroStagePanel" class="hero-panel">
                <div class="hero-stage-scene">
                    <button type="button" id="stageBackBtn" class="stage-back-btn" data-i18n-hero="back_btn">← Retour</button>
                    <div class="hero-ambient-wave"></div>

                    <div class="stage-flow-col">
                        <div class="pixel-speech-card">
                            <div class="pixel-speech-tag">Jael Hierso</div>
                            <p id="stageSpeechText" class="pixel-speech-text"></p>
                        </div>

                        <div id="stageChoiceWindow" class="rpg-choice-window" role="dialog" aria-label="Proposition de stage">
                            <p class="rpg-choice-question" data-i18n-hero="choice_question">
                                Auriez-vous un stage de libre ou connaîtriez-vous quelqu'un qui pourrait me prendre ?
                            </p>
                            <div class="rpg-choice-options">
                                <button type="button" class="rpg-option-btn" data-choice="oui"><span data-i18n-hero="choice_yes">Oui</span></button>
                                <button type="button" class="rpg-option-btn" data-choice="non"><span data-i18n-hero="choice_no">Non</span></button>
                            </div>
                            <p id="stageOutcomeMsg" class="rpg-outcome-msg" aria-live="polite"></p>
                        </div>
                    </div>

                    <div class="hero-boat-zone">
                        <div class="boat-box">
                            <img src="img/bateau.png" alt="Bateau avec personnage" class="boat-sprite">
                            <div class="boat-wake"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="hero-top-bar">
            <div class="hero-banner-wrap" aria-hidden="true">
                <div class="hero-static-banner">
                    <span data-i18n-hero="banner">Game Design . QA Testing . Narrative Design . UI/UX Design</span>
                </div>
                <div class="hero-banner-stripe"></div>
            </div>

            <div class="hero-socials-inline" aria-label="Réseaux">
                <a href="https://jael-hierso.itch.io" target="_blank" rel="noopener noreferrer" class="hero-social-pill" title="itch.io" aria-label="itch.io">
                    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3.13 3.5C2.36 4.02 1.2 5.38 1.2 6.18v1.18c0 1.07.98 1.95 1.85 1.95.98 0 1.8-.8 1.8-1.85 0 1.05.78 1.85 1.76 1.85.99 0 1.79-.8 1.79-1.85 0 1.05.8 1.85 1.78 1.85h.04c.98 0 1.78-.8 1.78-1.85 0 1.05.8 1.85 1.79 1.85.98 0 1.76-.8 1.76-1.85 0 1.05.82 1.85 1.8 1.85.87 0 1.85-.88 1.85-1.95V6.18c0-.8-1.16-2.16-1.93-2.68C16.38 3.22 14.3 3.1 12 3.1s-4.38.12-8.87.4zm2.17 7.12c-.58.5-1.36.73-2.25.67v7.52c0 .92.64 1.69 1.56 1.69h14.78c.92 0 1.56-.77 1.56-1.69v-7.52c-.89.06-1.67-.17-2.25-.67-.7.55-1.54.82-2.42.82-.98 0-1.84-.34-2.3-.95-.46.61-1.32.95-2.3.95s-1.84-.34-2.3-.95c-.46.61-1.32.95-2.3.95-.88 0-1.72-.27-2.42-.82zM7.6 13.4h8.8v1.4H7.6v-1.4zm0 2.6h8.8v3.1h-3.1v-1.7h-2.6v1.7H7.6V16z"/></svg>
                </a>
                <a href="https://www.linkedin.com/in/jael-hierso-734b85333" target="_blank" rel="noopener noreferrer" class="hero-social-pill" title="LinkedIn" aria-label="LinkedIn">
                    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6.94 8.5H3.56V19.5h3.38V8.5zM5.25 3.5a1.97 1.97 0 1 0 0 3.94 1.97 1.97 0 0 0 0-3.94zM20.44 13.02c0-2.96-1.58-4.34-3.69-4.34-1.7 0-2.46.93-2.89 1.59V8.5h-3.38c.04.96 0 11 0 11h3.38v-6.14c0-.33.02-.66.12-.89.27-.66.88-1.35 1.9-1.35 1.34 0 1.88 1.02 1.88 2.52V19.5h3.38v-6.48z"/></svg>
                </a>
                <a href="https://www.youtube.com/@Emerald_D.Jael4" target="_blank" rel="noopener noreferrer" class="hero-social-pill" title="YouTube" aria-label="YouTube">
                    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M21.58 7.19a2.75 2.75 0 0 0-1.94-1.95C17.93 4.78 12 4.78 12 4.78s-5.93 0-7.64.46A2.75 2.75 0 0 0 2.42 7.19 28.9 28.9 0 0 0 1.96 12a28.9 28.9 0 0 0 .46 4.81 2.75 2.75 0 0 0 1.94 1.95c1.71.46 7.64.46 7.64.46s5.93 0 7.64-.46a2.75 2.75 0 0 0 1.94-1.95A28.9 28.9 0 0 0 22.04 12a28.9 28.9 0 0 0-.46-4.81zM10 15.02V8.98L15.2 12 10 15.02z"/></svg>
                </a>
            </div>

            <div class="stage-trigger-wrap" id="stageTriggerWrap">
                <button type="button" id="stageTriggerBtn" class="stage-circle-trigger" aria-pressed="false" aria-label="Recherche de stage">
                    <img src="img/icons/Logo/umi.png" alt="Umi" class="stage-circle-img">
                    <span class="stage-circle-label" data-i18n-hero="wheel_label">Recherche de stage</span>
                </button>
            </div>
        </div>
    </section>

    
    <script>
        (function () {
            const HERO_I18N = {
                fr: {
                    banner: 'Game Design . QA Testing . Narrative Design . UI/UX Design',
                    wheel_label: 'Recherche de stage',
                    back_btn: '← Retour',
                    speech: "Bienvenue sur mon portfolio ! Vous y trouverez toutes les informations nécessaires sur moi, mon parcours et mes projets. Je recherche un stage d'environ deux mois pendant la période de Mai à Août 2027.",
                    choice_question: "Auriez-vous un stage de libre ou connaîtriez-vous quelqu'un qui pourrait me prendre ?",
                    choice_yes: 'Oui',
                    choice_no: 'Non',
                    outcome_yes: "Merci beaucoup ! N'hésitez pas à me contacter pour en discuter.",
                    outcome_no: "Aucun problème ! Merci d'avoir pris le temps de regarder ce message."
                },
                en: {
                    banner: 'Game Design . QA Testing . Narrative Design . UI/UX Design',
                    wheel_label: 'Internship search',
                    back_btn: '← Back',
                    speech: "Welcome to my portfolio! Here you'll find everything about me, my background and my projects. I am looking for a two-month internship between May and August 2027.",
                    choice_question: "Do you have an internship opportunity or know someone who might be hiring?",
                    choice_yes: 'Yes',
                    choice_no: 'No',
                    outcome_yes: "Thank you so much! Feel free to contact me so we can discuss it.",
                    outcome_no: "No problem at all! Thank you for taking the time to read this message."
                }
            };

            const videoPanel = document.getElementById('heroVideoPanel');
            const stagePanel = document.getElementById('heroStagePanel');
            const triggerWrap = document.getElementById('stageTriggerWrap');
            const triggerBtn = document.getElementById('stageTriggerBtn');
            const backBtn = document.getElementById('stageBackBtn');
            const speechTextEl = document.getElementById('stageSpeechText');
            const choiceWindow = document.getElementById('stageChoiceWindow');
            const outcomeMsgEl = document.getElementById('stageOutcomeMsg');
            const optionBtns = Array.from(document.querySelectorAll('.rpg-option-btn'));

            let currentLang = document.documentElement.lang === 'en' ? 'en' : 'fr';
            let isStageOpen = false, isAnswering = false, typeTimer = null, revealTimer = null, endTimer = null, hintTimer = null, hintOffTimer = null;

            function startPeriodicHint() {
                clearInterval(hintTimer);
                clearTimeout(hintOffTimer);
                hintTimer = setInterval(() => {
                    if (isStageOpen) return;
                    triggerBtn.classList.add('is-periodic-hint');
                    hintOffTimer = setTimeout(() => {
                        triggerBtn.classList.remove('is-periodic-hint');
                    }, 2000);
                }, 4500);
            }

            function applyHeroLanguage(lang) {
                currentLang = lang === 'en' ? 'en' : 'fr';
                const dict = HERO_I18N[currentLang];
                document.querySelectorAll('[data-i18n-hero]').forEach((el) => {
                    const key = el.dataset.i18nHero;
                    if (dict[key]) el.textContent = dict[key];
                });
                triggerBtn.setAttribute('aria-label', dict.wheel_label);
                if (isStageOpen && !isAnswering) {
                    clearInterval(typeTimer);
                    speechTextEl.textContent = dict.speech;
                }
            }

            const origSetLanguage = window.setLanguage;
            if (typeof origSetLanguage === 'function') {
                window.setLanguage = function (lang) {
                    origSetLanguage(lang);
                    applyHeroLanguage(lang);
                };
            }

            function clearAllTimers() {
                clearInterval(typeTimer);
                clearTimeout(revealTimer);
                clearTimeout(endTimer);
            }

            function resetOutcome() {
                outcomeMsgEl.classList.remove('is-visible');
                outcomeMsgEl.textContent = '';
                optionBtns.forEach((b) => b.classList.remove('is-selected'));
                isAnswering = false;
            }

            function closeStage() {
                clearAllTimers();
                isStageOpen = false;
                choiceWindow.classList.remove('is-revealed');
                stagePanel.classList.remove('is-active');
                videoPanel.classList.add('is-active');
                triggerBtn.setAttribute('aria-pressed', 'false');
                triggerWrap.classList.remove('is-stage-active');
                endTimer = setTimeout(resetOutcome, 400);
            }

            function openStage() {
                clearAllTimers();
                isStageOpen = true;
                triggerBtn.classList.remove('is-periodic-hint');
                triggerWrap.classList.add('is-stage-active');
                resetOutcome();
                choiceWindow.classList.remove('is-revealed');
                videoPanel.classList.remove('is-active');
                stagePanel.classList.add('is-active');
                triggerBtn.setAttribute('aria-pressed', 'true');

                speechTextEl.innerHTML = '<span class="pixel-caret"></span>';
                const line = HERO_I18N[currentLang].speech;
                let index = 0;

                revealTimer = setTimeout(() => {
                    typeTimer = setInterval(() => {
                        index += 1;
                        speechTextEl.innerHTML = `${line.slice(0, index)}<span class="pixel-caret"></span>`;
                        if (index >= line.length) {
                            clearInterval(typeTimer);
                            revealTimer = setTimeout(() => {
                                if (isStageOpen) choiceWindow.classList.add('is-revealed');
                            }, 420);
                        }
                    }, 30);
                }, 450);
            }

            triggerBtn.addEventListener('click', openStage);
            backBtn.addEventListener('click', closeStage);

            optionBtns.forEach((btn) => {
                btn.addEventListener('click', () => {
                    if (!isStageOpen || isAnswering) return;
                    isAnswering = true;
                    btn.classList.add('is-selected');
                    const dict = HERO_I18N[currentLang];
                    if (btn.dataset.choice === 'oui') {
                        outcomeMsgEl.textContent = dict.outcome_yes;
                        outcomeMsgEl.classList.add('is-visible');
                        endTimer = setTimeout(() => document.getElementById('contact')?.scrollIntoView({ behavior: 'smooth' }), 1350);
                    } else {
                        outcomeMsgEl.textContent = dict.outcome_no;
                        outcomeMsgEl.classList.add('is-visible');
                        endTimer = setTimeout(() => {
                            choiceWindow.classList.remove('is-revealed');
                            endTimer = setTimeout(closeStage, 520);
                        }, 1900);
                    }
                });
            });

            applyHeroLanguage(currentLang);
            startPeriodicHint();
        })();
    </script>



 
    <style>
        #projets {
            --bg-cream: #edf4f8;
            --bg-sky: #ddeaf1;
            --surface-white: #ffffff;
            --surface-soft: #e6f0f5;
            --surface-ivory: #f4f9fc;
            --ink-slate: #0e2b3d;
            --ink-muted: #2c4c63;
            --accent-teal: #2b8a78;
            --accent-teal-dark: #1d6456;
            --accent-teal-soft: #e3f4ee;
            --accent-gold: #C1D8E5;
            --accent-gold-soft: #ddecf4;
            --border-soft: #b8d0de;
            --issue-bg: #fdf2f0;
            --issue-border: #c95d53;
            --issue-text: #8c2d25;
            --solution-bg: #e8f5ef;
            --solution-border: #2b8a78;
            --solution-text: #1b5c4f;
            --shadow-soft: 0 10px 26px rgba(11, 34, 49, 0.1);
            --shadow-pill: 0 4px 0 #0b2231;

            font-family: 'Nunito', sans-serif;
            background-color: var(--bg-cream);
            color: var(--ink-slate);
            min-height: 100vh;
            overflow-x: hidden;
            padding: 0 0 96px;
            border-top: 4px solid #C1D8E5;
            border-bottom: 4px solid #1f5c7a;
        }

        #projets * {
            box-sizing: border-box;
        }

        .projects-header-wrapper {
            width: 100%;
            margin-bottom: 34px;
            position: relative;
        }

        .header-banner-frame {
            position: relative;
            width: 100%;
            height: 196px;
            background-color: #0e2b3d;
            border-bottom: 4px solid #C1D8E5;
            overflow: visible;
            box-shadow: 0 6px 20px rgba(7, 19, 32, 0.28);
        }

        .header-banner-logo {
            position: absolute;
            left: var(--projects-logo-x, 50%);
            top: var(--projects-logo-y, 46%);
            transform: translate(-50%, -50%);
            z-index: 5;
            height: var(--projects-logo-size, 188px);
            width: auto;
            max-width: none;
            max-height: none;
            object-fit: contain;
            pointer-events: none;
            filter: drop-shadow(0 6px 16px rgba(0, 0, 0, 0.65));
        }

        .header-banner-bg {
            position: absolute;
            inset: 0;
            background-color: #0b2231;
            background-image: linear-gradient(90deg, rgba(11, 34, 49, 0.68) 0%, rgba(11, 34, 49, 0.22) 55%, rgba(11, 34, 49, 0.42) 100%), url('img/Sans titre (4).png');
            background-size: cover;
            background-position: 18% 22%;
            background-repeat: no-repeat;
        }

        .header-slant-title {
            position: absolute;
            top: 0;
            left: 0;
            z-index: 4;
            background-color: #184963;
            color: #ffffff;
            font-family: 'Oswald', sans-serif;
            font-size: 1.78rem;
            font-weight: 700;
            letter-spacing: 1.6px;
            text-transform: uppercase;
            padding: 18px 68px 18px 44px;
            clip-path: polygon(0 0, 100% 0, 86% 100%, 0 100%);
            border-bottom: 4px solid #c1d8e5;
            box-shadow: 0 6px 16px rgba(7, 19, 32, 0.35);
            display: inline-flex;
            align-items: center;
        }

        .header-tabs-row {
            position: absolute;
            left: 36px;
            bottom: 16px;
            z-index: 6;
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
            max-width: calc(100% - 72px);
        }

        .tab-btn {
            font-family: 'Oswald', sans-serif;
            font-size: 0.96rem;
            font-weight: 600;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            background-color: #ffffff;
            color: #0e2b3d;
            border: 2.5px solid #1f5c7a;
            border-radius: 6px;
            padding: 10px 22px;
            transform: skewX(-12deg);
            cursor: pointer;
            box-shadow: 4px 4px 0 #0b2231;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: transform 0.2s ease, background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
        }

        .tab-btn > * {
            transform: skewX(12deg);
        }

        .tab-btn:hover {
            background-color: #1f5c7a;
            color: #ffffff;
            border-color: #C1D8E5;
            transform: skewX(-12deg) translateY(-2px);
        }

        .tab-btn.is-active {
            background-color: #2b8a78;
            color: #ffffff;
            border-color: #0e2b3d;
            box-shadow: 4px 4px 0 #0e2b3d;
        }

        .tab-btn.is-disabled,
        .tab-btn:disabled {
            background-color: #d6e2e8;
            color: #6b8191;
            border-color: #9bb1bf;
            box-shadow: none;
            opacity: 0.72;
            cursor: not-allowed;
            pointer-events: none;
        }

        .steam-card.is-locked {
            cursor: default;
            opacity: 0.78;
            border-color: #9bb1bf;
            border-top-color: #4f697a;
            box-shadow: 0 6px 16px rgba(14, 43, 61, 0.08);
        }

        .steam-card.is-locked:hover {
            transform: none;
            border-color: #9bb1bf;
            border-top-color: #4f697a;
            box-shadow: 0 6px 16px rgba(14, 43, 61, 0.08);
        }

        .steam-card.is-locked {
            background-color: #000000;
        }

        .steam-card.is-locked .steam-card-thumb {
            background-color: #000000;
            border-bottom-color: #2b2b2b;
        }

        .steam-card.is-locked .steam-card-thumb img {
            opacity: 0.06;
            filter: grayscale(1) brightness(0.08);
        }

        .steam-card.is-locked:hover .steam-card-thumb img {
            transform: none;
        }

        .steam-card.is-locked .steam-card-body {
            background-color: #000000;
        }

        .steam-card.is-locked .steam-card-title {
            color: #ffffff;
        }

        .steam-card.is-locked .steam-card-excerpt {
            color: #b8c2c9;
        }

        .steam-card.is-locked .tag-chip {
            background-color: #161616;
            color: #d0d7dc;
            border-color: #3a3a3a;
        }

        .coming-soon-overlay {
            position: absolute;
            inset: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 6px;
            background-color: rgba(0, 0, 0, 0.97);
            color: #ffffff;
            text-align: center;
            pointer-events: none;
        }

        .coming-soon-overlay strong {
            font-family: 'Oswald', sans-serif;
            font-size: 1.45rem;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            border: 2px solid rgba(193, 216, 229, 0.85);
            padding: 6px 18px;
            border-radius: 6px;
            background-color: rgba(14, 43, 61, 0.72);
        }

        .coming-soon-overlay span {
            font-family: 'Nunito', sans-serif;
            font-size: 0.84rem;
            font-weight: 600;
            color: #c1d8e5;
            letter-spacing: 0.4px;
        }

        .tab-star {
            width: 12px;
            height: 12px;
            fill: #ffffff;
            opacity: 0;
            transform: scale(0.5);
            transition: opacity 0.2s ease, transform 0.2s ease;
        }

        .tab-btn.is-active .tab-star {
            opacity: 1;
            transform: scale(1);
            fill: #ffffff;
        }

        .portfolio-container {
            width: 100%;
            max-width: 1380px;
            margin: 0 auto;
            padding: 0 4%;
        }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .steam-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(360px, 1fr));
            gap: 28px;
            animation: fadeUp 0.35s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .steam-card {
            background-color: var(--surface-white);
            border: 2.5px solid #1f5c7a;
            border-top: 6px solid #0e2b3d;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 6px 6px 0 rgba(14, 43, 61, 0.16);
            cursor: pointer;
            display: flex;
            flex-direction: column;
            transition: transform 0.22s ease, border-color 0.2s ease, box-shadow 0.22s ease;
        }

        .steam-card:hover {
            transform: translateY(-5px);
            border-color: #2b8a78;
            border-top-color: #2b8a78;
            box-shadow: 8px 10px 0 rgba(14, 43, 61, 0.24);
        }

        .steam-card-thumb {
            position: relative;
            width: 100%;
            aspect-ratio: 16 / 9;
            background-color: #0e2b3d;
            overflow: hidden;
            border-bottom: 2px solid #C1D8E5;
        }

        .steam-card-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.4s ease;
        }

        .steam-card:hover .steam-card-thumb img {
            transform: scale(1.04);
        }

        .steam-cat-pill {
            position: absolute;
            top: 12px;
            left: 12px;
            font-family: 'Oswald', sans-serif;
            font-size: 0.78rem;
            font-weight: 600;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            padding: 4px 14px;
            border-radius: 4px;
            background-color: #0e2b3d;
            color: #ffffff;
            border: 2px solid #C1D8E5;
            box-shadow: 0 3px 8px rgba(7, 19, 32, 0.35);
        }

        .steam-card-body {
            padding: 22px 24px 24px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            flex: 1;
        }

        .steam-card-title {
            font-family: 'Oswald', sans-serif;
            font-size: 1.32rem;
            font-weight: 700;
            letter-spacing: 0.3px;
            color: #0e2b3d;
            line-height: 1.28;
        }

        .steam-card-excerpt {
            font-size: 0.94rem;
            line-height: 1.58;
            color: var(--ink-muted);
        }

        .steam-tags-row {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: auto;
            padding-top: 6px;
        }

        .tag-chip {
            font-family: 'Oswald', sans-serif;
            font-size: 0.78rem;
            font-weight: 600;
            letter-spacing: 0.4px;
            padding: 4px 12px;
            border-radius: 4px;
            background-color: #e6f0f5;
            color: #184963;
            border: 1.5px solid #9cc0d4;
            white-space: nowrap;
        }

        .detail-view {
            display: none;
            animation: fadeUp 0.35s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .detail-view.is-visible {
            display: block;
        }

        .back-to-grid-bar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 18px;
        }

        .back-btn {
            font-family: 'Oswald', sans-serif;
            font-size: 0.96rem;
            font-weight: 600;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            background-color: #184963;
            color: #ffffff;
            border: 2.5px solid #C1D8E5;
            border-radius: 6px;
            padding: 9px 24px;
            cursor: pointer;
            box-shadow: 4px 4px 0 #0b2231;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        .back-btn:hover {
            background-color: #2b8a78;
            transform: translateY(-2px);
        }

        .steam-detail-card {
            background-color: var(--surface-white);
            border: 3px solid #1f5c7a;
            border-top: 8px solid #0e2b3d;
            border-radius: 12px;
            box-shadow: 8px 8px 0 rgba(14, 43, 61, 0.16);
            padding: 36px 40px 42px;
            position: relative;
        }

        .steam-detail-card::before {
            content: "";
            position: absolute;
            inset: 10px;
            border: 1.5px solid rgba(31, 92, 122, 0.2);
            border-radius: 8px;
            pointer-events: none;
        }

        .detail-header-title {
            font-family: 'Oswald', sans-serif;
            font-size: 2.15rem;
            font-weight: 700;
            letter-spacing: 0.4px;
            color: #0e2b3d;
            margin-bottom: 24px;
            position: relative;
            z-index: 2;
        }

        .steam-page-hero {
            display: grid;
            grid-template-columns: minmax(0, 1.55fr) minmax(300px, 1fr);
            gap: 34px;
            align-items: start;
            position: relative;
            z-index: 2;
        }

        .hero-left {
            display: flex;
            flex-direction: column;
            gap: 14px;
            min-width: 0;
        }

        .trailer-stage {
            position: relative;
            width: 100%;
            aspect-ratio: 16 / 9;
            border-radius: 8px;
            overflow: hidden;
            border: 3px solid #1f5c7a;
            background-color: #0e2b3d;
            box-shadow: 5px 5px 0 #ddecf4;
        }

        .trailer-stage img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: opacity 0.25s ease;
        }

        .trailer-stage video,
        .trailer-stage iframe {
            width: 100%;
            height: 100%;
            border: 0;
            display: block;
            background-color: #0e2b3d;
            object-fit: cover;
        }

        .trailer-video-placeholder {
            position: relative;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #0e2b3d;
            overflow: hidden;
        }

        .trailer-video-placeholder img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            opacity: 0.55;
            display: block;
        }

        .trailer-video-play-icon {
            position: absolute;
            width: 68px;
            height: 68px;
            border-radius: 50%;
            background-color: rgba(14, 43, 61, 0.85);
            border: 3px solid #C1D8E5;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #ffffff;
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
            pointer-events: none;
        }

        .media-thumb-btn {
            position: relative;
        }

        .media-thumb-play {
            position: absolute;
            inset: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: rgba(14, 43, 61, 0.35);
            color: #ffffff;
            pointer-events: none;
        }


        .media-thumbs-strip {
            display: flex;
            gap: 12px;
            overflow-x: auto;
            padding: 4px 2px 8px;
            scrollbar-width: thin;
            scrollbar-color: #1f5c7a #edf4f8;
        }

        .media-thumb-btn {
            flex: 0 0 144px;
            height: 82px;
            border-radius: 6px;
            overflow: hidden;
            border: 2px solid #b8d0de;
            padding: 0;
            cursor: pointer;
            background-color: #0e2b3d;
            opacity: 0.78;
            transition: transform 0.2s ease, opacity 0.2s ease, border-color 0.2s ease;
        }

        .media-thumb-btn:hover {
            opacity: 1;
            transform: translateY(-2px);
        }

        .media-thumb-btn.is-active {
            opacity: 1;
            border: 3px solid #2b8a78;
            box-shadow: 0 4px 0 #0e2b3d;
        }

        .media-thumb-btn img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .hero-right {
            display: flex;
            flex-direction: column;
            gap: 18px;
            min-width: 0;
        }

        .hero-main-cover {
            width: 100%;
            aspect-ratio: 16 / 9;
            border-radius: 8px;
            overflow: hidden;
            border: 2.5px solid #1f5c7a;
            box-shadow: 4px 4px 0 #ddecf4;
        }

        .hero-main-cover img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .hero-description {
            font-size: 0.98rem;
            line-height: 1.7;
            color: var(--ink-muted);
            background-color: #f4f9fc;
            padding: 16px 20px;
            border-radius: 6px;
            border-left: 5px solid #1f5c7a;
        }

        .hero-tags-label {
            font-family: 'Oswald', sans-serif;
            font-size: 0.84rem;
            font-weight: 700;
            text-transform: uppercase;
            color: #184963;
            letter-spacing: 0.8px;
        }

        .hero-tags-list {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 8px;
        }

        .hero-actions {
            display: flex;
            align-items: center;
            gap: 14px;
            flex-wrap: wrap;
            margin-top: 6px;
        }

        .expand-cta-btn {
            font-family: 'Oswald', sans-serif;
            font-size: 1rem;
            font-weight: 600;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            background-color: #2b8a78;
            color: #ffffff;
            border: 2.5px solid #0e2b3d;
            border-radius: 6px;
            padding: 11px 26px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            box-shadow: 4px 4px 0 #0e2b3d;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        .expand-cta-btn:hover {
            background-color: #1f5c7a;
            transform: translateY(-2px);
        }

        .expand-cta-btn .arrow {
            display: inline-block;
            transition: transform 0.3s ease;
        }

        .steam-detail-card.is-expanded .expand-cta-btn .arrow {
            transform: rotate(180deg);
        }

        .play-link-btn {
            font-family: 'Oswald', sans-serif;
            font-size: 0.94rem;
            font-weight: 600;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            background-color: #184963;
            color: #ffffff;
            border: 2.5px solid #C1D8E5;
            border-radius: 6px;
            padding: 10px 20px;
            text-decoration: none;
            box-shadow: 4px 4px 0 #0b2231;
            transition: background-color 0.2s ease, transform 0.2s ease;
        }

        .play-link-btn:hover {
            background-color: #2b8a78;
            transform: translateY(-2px);
        }

        .detail-expand-panel {
            display: grid;
            grid-template-rows: 0fr;
            opacity: 0;
            transition: grid-template-rows 0.48s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease, margin-top 0.35s ease;
            position: relative;
            z-index: 2;
        }

        .steam-detail-card.is-expanded .detail-expand-panel {
            grid-template-rows: 1fr;
            opacity: 1;
            margin-top: 34px;
        }

        .detail-expand-inner {
            overflow: hidden;
        }

        .detail-expand-content {
            border-top: 1.5px solid #d4e4ee;
            padding-top: 32px;
            display: flex;
            flex-direction: column;
            gap: 34px;
        }

        .ornament-heading {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 14px;
        }

        .ornament-heading h4 {
            font-family: 'Oswald', sans-serif;
            font-size: 1.08rem;
            font-weight: 600;
            color: #184963;
            letter-spacing: 1px;
            text-transform: uppercase;
            white-space: nowrap;
        }



        /* Ligne de métadonnées épurée (moins fiche technique carrée) */
        .tech-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 12px 32px;
            padding: 16px 22px;
            background-color: #f3f8fb;
            border-radius: 14px;
        }

        .tech-card {
            display: flex;
            flex-direction: column;
            gap: 2px;
            padding: 0;
            background: transparent;
            border: none;
            min-width: 140px;
        }

        .tech-label {
            font-family: 'Oswald', sans-serif;
            font-size: 0.74rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.9px;
            color: #5b7c92;
        }

        .tech-value {
            font-size: 0.98rem;
            font-weight: 700;
            color: #0e2b3d;
        }

        /* Rôle & Mission plus éditorial */
        .role-box {
            padding: 0;
            background: transparent;
            border: none;
        }

        .role-box > p {
            font-size: 1.02rem;
            line-height: 1.78;
            color: #244359;
            margin-bottom: 22px;
            max-width: 920px;
            padding-left: 18px;
            border-left: 3px solid #2b8a78;
        }

        .issues-solutions-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 18px;
        }

        .issue-card {
            background-color: #fdf6f5;
            border: none;
            border-radius: 14px;
            padding: 18px 22px;
        }

        .issue-card strong {
            display: inline-block;
            font-family: 'Oswald', sans-serif;
            font-size: 0.82rem;
            color: var(--issue-text);
            text-transform: uppercase;
            letter-spacing: 0.7px;
            margin-bottom: 8px;
            background-color: #f6e0dd;
            padding: 2px 10px;
            border-radius: 999px;
        }

        .solution-card {
            background-color: #eef7f3;
            border: none;
            border-radius: 14px;
            padding: 18px 22px;
        }

        .solution-card strong {
            display: inline-block;
            font-family: 'Oswald', sans-serif;
            font-size: 0.82rem;
            color: var(--solution-text);
            text-transform: uppercase;
            letter-spacing: 0.7px;
            margin-bottom: 8px;
            background-color: #d7eee4;
            padding: 2px 10px;
            border-radius: 999px;
        }

        .issue-card p,
        .solution-card p {
            font-size: 0.95rem;
            line-height: 1.65;
            color: var(--ink-slate);
        }

        /* Étapes en liste fluide numérotée */
        .steps-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .step-card {
            display: flex;
            align-items: center;
            gap: 16px;
            background-color: #f6fafc;
            border: none;
            border-radius: 14px;
            padding: 14px 20px;
        }

        .step-num {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background-color: #184963;
            color: #ffffff;
            font-family: 'Oswald', sans-serif;
            font-size: 0.9rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .step-card p {
            font-size: 0.97rem;
            line-height: 1.6;
            color: #244359;
        }

        /* Anecdotes légères sans bordures lourdes */
        .anecdotes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 18px;
        }

        .anecdote-card {
            background-color: #f3f8fb;
            border: none;
            border-radius: 14px;
            padding: 18px 22px;
        }

        .anecdote-card strong {
            display: block;
            font-family: 'Oswald', sans-serif;
            font-size: 0.88rem;
            color: #2b8a78;
            text-transform: uppercase;
            margin-bottom: 6px;
            letter-spacing: 0.7px;
        }

        .anecdote-card p {
            font-size: 0.94rem;
            line-height: 1.66;
            color: #2c4c63;
        }

        .category-switcher {
            display: flex;
            gap: 14px;
            overflow-x: auto;
            margin-top: 24px;
            padding-bottom: 8px;
        }

        .switcher-item {
            flex: 0 0 220px;
            height: 86px;
            border-radius: 8px;
            overflow: hidden;
            border: 2px solid #1f5c7a;
            position: relative;
            cursor: pointer;
            padding: 0;
            background: #0e2b3d;
            opacity: 0.85;
            transition: transform 0.2s ease, opacity 0.2s ease, border-color 0.2s ease;
        }

        .switcher-item:hover {
            opacity: 1;
            transform: translateY(-3px);
            border-color: #2b8a78;
        }

        .switcher-item.is-active {
            opacity: 1;
            border: 3px solid #2b8a78;
            box-shadow: 0 4px 0 #0e2b3d;
        }

        .switcher-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .switcher-label {
            position: absolute;
            left: 0;
            right: 0;
            bottom: 0;
            padding: 5px 10px;
            background-color: #0e2b3d;
            color: #ffffff;
            border-top: 2px solid #C1D8E5;
            font-family: 'Oswald', sans-serif;
            font-size: 0.82rem;
            font-weight: 600;
            letter-spacing: 0.4px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            text-align: left;
        }

        .switcher-item.is-active .switcher-label {
            background-color: #2b8a78;
            color: #ffffff;
            border-top-color: #0e2b3d;
        }

        @media (max-width: 960px) {
            .steam-page-hero,
            .issues-solutions-grid {
                grid-template-columns: 1fr;
            }
            .steam-grid {
                grid-template-columns: 1fr;
            }
            .steam-detail-card {
                padding: 24px 20px 28px;
            }
            .header-banner-frame {
                height: 150px;
            }
            .header-slant-title {
                font-size: 1.3rem;
                padding: 14px 48px 14px 22px;
            }
            .header-banner-logo {
                left: var(--projects-logo-x, 50%);
                top: var(--projects-logo-y, 46%);
                height: calc(var(--projects-logo-size, 188px) * 0.65);
                max-width: none;
                max-height: none;
            }
        }
    </style>

   
    <section id="projets">
        <header class="projects-header-wrapper">
            <div class="header-banner-frame">
                <div class="header-slant-title" data-i18n-proj="section_title">Projets</div>
                <div class="header-banner-bg" aria-hidden="true"></div>
                <img src="img/Firefly.png" alt="Logo Firefly" class="header-banner-logo">
                <nav class="header-tabs-row" aria-label="Filtres de projets" data-i18n-proj-aria="filters_aria">
                    <button type="button" class="tab-btn is-active" data-filter="all" onclick="setFilter('all')">
                        <svg class="tab-star" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1L14.8 9.2L23 12L14.8 14.8L12 23L9.2 14.8L1 12L9.2 9.2L12 1Z"/></svg>
                        <span data-i18n-proj="tab_all">Tous</span>
                    </button>
                    <button type="button" class="tab-btn" data-filter="vitrine" onclick="setFilter('vitrine')">
                        <svg class="tab-star" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1L14.8 9.2L23 12L14.8 14.8L12 23L9.2 14.8L1 12L9.2 9.2L12 1Z"/></svg>
                        <span data-i18n-proj="tab_vitrine">En vitrine</span>
                    </button>
                    <button type="button" class="tab-btn is-disabled" data-filter="pro" disabled aria-disabled="true" title="Aucun projet professionnel pour le moment" data-i18n-proj-title="tab_pro_title">
                        <span data-i18n-proj="tab_pro">Professionnels</span>
                    </button>
                    <button type="button" class="tab-btn" data-filter="scolaire" onclick="setFilter('scolaire')">
                        <svg class="tab-star" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1L14.8 9.2L23 12L14.8 14.8L12 23L9.2 14.8L1 12L9.2 9.2L12 1Z"/></svg>
                        <span data-i18n-proj="tab_scolaire">Scolaire</span>
                    </button>
                    <button type="button" class="tab-btn" data-filter="perso" onclick="setFilter('perso')">
                        <svg class="tab-star" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1L14.8 9.2L23 12L14.8 14.8L12 23L9.2 14.8L1 12L9.2 9.2L12 1Z"/></svg>
                        <span data-i18n-proj="tab_perso">Personnels</span>
                    </button>
                    <button type="button" class="tab-btn" data-filter="avenir" onclick="setFilter('avenir')">
                        <svg class="tab-star" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1L14.8 9.2L23 12L14.8 14.8L12 23L9.2 14.8L1 12L9.2 9.2L12 1Z"/></svg>
                        <span data-i18n-proj="tab_avenir">À venir</span>
                    </button>
                </nav>
            </div>
        </header>

        <main class="portfolio-container">
            <section class="steam-grid" id="steamGrid"></section>

            <section class="detail-view" id="detailView">
                <div class="back-to-grid-bar" id="backBar">
                    <button type="button" class="back-btn" onclick="backToGrid()" data-i18n-proj="back_btn">&larr; Retour à la galerie</button>
                </div>

                <article class="steam-detail-card" id="detailCard">
                    <h2 class="detail-header-title" id="detailTitle">Titre du projet</h2>

                    <div class="steam-page-hero">
                        <div class="hero-left">
                            <div class="trailer-stage" id="trailerStage">
                                <img id="trailerMainImg" src="" alt="Aperçu principal">
                            </div>
                            <div class="media-thumbs-strip" id="mediaThumbsStrip"></div>
                        </div>

                        <div class="hero-right">
                            <div class="hero-main-cover">
                                <img id="heroMainCoverImg" src="" alt="Image principale">
                            </div>
                            <p class="hero-description" id="heroDescription"></p>
                            <div>
                                <div class="hero-tags-list" id="heroTagsList"></div>
                            </div>
                            <div class="hero-actions">
                                <button type="button" class="expand-cta-btn" id="expandBtn" onclick="toggleExpand()">
                                    <span id="expandBtnText">Voir davantage</span>
                                    <span class="arrow">▾</span>
                                </button>
                                <a id="heroPlayLink" href="#" target="_blank" rel="noopener noreferrer" class="play-link-btn" style="display: none;" data-i18n-proj="play_btn">Jouer au projet</a>
                            </div>
                        </div>
                    </div>

                    <div class="detail-expand-panel" id="detailExpandPanel">
                        <div class="detail-expand-inner">
                            <div class="detail-expand-content">
                                <div>
                                    <div class="ornament-heading">
                                        <h4 data-i18n-proj="tech_heading">Fiche technique</h4>
                                    </div>
                                    <div class="tech-grid" id="techGrid"></div>
                                </div>

                                <div>
                                    <div class="ornament-heading">
                                        <h4 data-i18n-proj="role_heading">Rôle & Mission</h4>
                                    </div>
                                    <div class="role-box">
                                        <p id="roleText"></p>
                                        <div class="issues-solutions-grid">
                                            <div class="issue-card">
                                                <strong data-i18n-proj="issue_heading">Soucis rencontrés</strong>
                                                <p id="issueText"></p>
                                            </div>
                                            <div class="solution-card">
                                                <strong data-i18n-proj="solution_heading">Solutions apportées</strong>
                                                <p id="solutionText"></p>
                                            </div>
                                        </div>
                                    </div>
                                </div>

                                <div>
                                    <div class="ornament-heading">
                                        <h4 data-i18n-proj="steps_heading">Étapes & Méthodologie</h4>
                                    </div>
                                    <div class="steps-list" id="stepsList"></div>
                                </div>

                                <div>
                                    <div class="ornament-heading">
                                        <h4 data-i18n-proj="anecdotes_heading">Anecdotes</h4>
                                    </div>
                                    <div class="anecdotes-grid" id="anecdotesGrid"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </article>

                <div class="category-switcher" id="categorySwitcher"></div>
            </section>
        </main>
    </section>

   
    <script>
        const PROJECTS_I18N = {
            fr: {
                section_title: "Projets",
                filters_aria: "Filtres de projets",
                tab_all: "Tous",
                tab_vitrine: "En vitrine",
                tab_pro: "Professionnels",
                tab_pro_title: "Aucun projet professionnel pour le moment",
                tab_scolaire: "Scolaire",
                tab_perso: "Personnels",
                tab_avenir: "À venir",
                back_btn: "← Retour à la galerie",
                tags_label: "Tags du projet",
                expand_more: "Voir davantage",
                expand_less: "Réduire",
                play_btn: "Jouer au projet",
                tech_heading: "Fiche technique",
                role_heading: "Rôle & Mission",
                issue_heading: "Soucis rencontrés",
                solution_heading: "Solutions apportées",
                steps_heading: "Étapes & Méthodologie",
                anecdotes_heading: "Anecdotes",
                coming_soon: "Coming Soon",
                upcoming_chip: "Prochainement",
                video_label: "Vidéo / Trailer"
            },
            en: {
                section_title: "Projects",
                filters_aria: "Project filters",
                tab_all: "All",
                tab_vitrine: "Featured",
                tab_pro: "Professional",
                tab_pro_title: "No professional project yet",
                tab_scolaire: "School",
                tab_perso: "Personal",
                tab_avenir: "Upcoming",
                back_btn: "← Back to gallery",
                tags_label: "Project tags",
                expand_more: "See more",
                expand_less: "Collapse",
                play_btn: "Play project",
                tech_heading: "Technical sheet",
                role_heading: "Role & Mission",
                issue_heading: "Challenges faced",
                solution_heading: "Solutions applied",
                steps_heading: "Steps & Methodology",
                anecdotes_heading: "Anecdotes",
                coming_soon: "Coming Soon",
                upcoming_chip: "Coming soon",
                video_label: "Video / Trailer"
            }
        };

    
        const PROJECTS_DATA = [
            {
                id: "dedales",
                category: "scolaire",
                categoryLabel: "Scolaire",
                vitrine: true,
                title: "Dédales - Projet de philosophie",
                tags: ["Jeu narratif", "Jeu à choix", "Philosophie"],
                desc: "Vous êtes-vous déjà perdus en vous questionnant sur qui vous êtes ? Dédales est un jeu narratif sur la recherche de soi : explorez le labyrinthe qui définit votre philosophie.",
                img: "img/Dédales/Dédales (page).png",
                playUrl: "http://prophil.larmand.fr/wordpress/dedales/",
                media: [
                    { type: "image", src: "img/Dédales/détales image titouan.png", label: "Ambiance du labyrinthe" },
                    { type: "image", src: "img/Dédales/Dédales (image2).png", label: "Recherches philosophiques" },
                    { type: "image", src: "img/Dédales/Dédales (image3).png", label: "Recherches philosophiques" },
                    { type: "image", src: "img/Dédales/Dédales (image4).png", label: "Recherches philosophiques" },
                    { type: "image", src: "img/Dédales/Dédales (image5).png", label: "Recherches philosophiques" },
                ],
                tech: [
                    { label: "Rôle", value: "Game Designer & Programmeur" },
                    { label: "Moteur", value: "RPG Maker" },
                    { label: "Genre", value: "Jeu narratif philosophique" },
                    { label: "Cadre", value: "Atelier de philosophie" }
                ],
                role: "Durant les premiers jours, j'ai réalisé la conception complète du jeu. Lorsque d'autres personnes nous ont rejoints, je me suis concentré sur la programmation totale du jeu, tout en retravaillant souvent les dialogues pour en améliorer l'impact.",
                issue: "Nous avons eu assez peu de temps pour réaliser le jeu (1 heure par semaine) et nous n'étions pas dans les mêmes classe. Il y avait donc des complications d'emplois du temps.",
                solution: "Nous avons donc choisi un crénaut nouveau, chaque séance était un atelier après la fin des cours pour moi",
                steps: [
                    "Conception du design, des dialogues et de la programmation en quasi solo.",
                    "Programmation intégrale des événements, variables et choix philosophiques sur RPG Maker.",
                    "Réécriture et ajustement des dialogues pour renforcer l'impact narratif."
                ],
                anecdotes: [
                    { title: "Apprentissage express", text: "C'est directement sur ce projet que j'ai appris à coder et structurer la logique d'événements sur RPG Maker." },
                    { title: "Travail d'équipe", text: "L'arrivée de nouveaux membres m'a permis de me concentrer pleinement sur la programmation et le rythme des dialogues." }
                ],
                en: {
                    categoryLabel: "School",
                    title: "Dédales - Philosophy Project",
                    tags: ["Narrative game", "Choice-based game", "Philosophy"],
                    desc: "Have you ever felt lost questioning who you are? Dédales is a narrative game about self-discovery: explore the labyrinth that defines your philosophy.",
                    tech: [
                        { label: "Role", value: "Game Designer & Programmer" },
                        { label: "Engine", value: "RPG Maker" },
                        { label: "Genre", value: "Philosophical narrative game" },
                        { label: "Context", value: "Philosophy workshop" }
                    ],
                    role: "During the first few days, I handled the full design of the game. Once other teammates joined, I focused on programming the entire game while frequently refining the dialogue to strengthen its impact.",
                    issue: "We had very little time to make the game (1 hour per week) and we were not in the same classes, which caused scheduling complications.",
                    solution: "So we chose a new time slot: each session became an after-school workshop for me.",
                    steps: [
                        "Designed the concept, dialogue and programming almost solo.",
                        "Full programming of events, variables and philosophical choices in RPG Maker.",
                        "Rewrote and adjusted dialogue to reinforce narrative impact."
                    ],
                    anecdotes: [
                        { title: "Fast learning", text: "I learned how to code and structure event logic in RPG Maker directly on this project." },
                        { title: "Teamwork", text: "Having new teammates join allowed me to focus fully on programming and dialogue pacing." }
                    ]
                }
            },
            {
                id: "zoddlings",
                category: "scolaire",
                categoryLabel: "Scolaire",
                vitrine: true,
                title: "Projet jeu de plateau — Zoddlings",
                tags: ["Jeu de plateau","Aventure","Tout public","Stratégie"],
                desc: "Partez à la découverte d'un monde nouveau, celui des Zoddlings ! Un jeu de plateau original mêlant exploration, stratégie et apprivoisement de créatures singulières.",
                img: "img/Zoddlings/Zoddlings (mise).png",
                playUrl: "",
                media: [
                    { type: "video", src: "img\\Zoddlings\\Zoddlings (vidéo).mp4", poster: "img/Zoddlings/Zoddlings (mise).png", label: "Vidéo Zoddlings" },
                    { type: "image", src: "img/Zoddlings/Zoddlings (mise).png", label: "Présentation Zoddlings" },
                    { type: "image", src: "img/Zoddlings/Zoddlings (image2).png", label: "Session de playtest" },
                    { type: "image", src: "img/Zoddlings/Zoddlings (image 3).png", label: "Session de playtest2" },
                    { type: "image", src: "img/Zoddlings/Zoddlings (image 4).png", label: "Session de playtest3" }
                ],
                tech: [
                    { label: "Rôle", value: "Game Designer" },
                    { label: "Support", value: "Jeu de plateau" },
                    { label: "Livrables", value: "Prototype & Livret de règles" },
                    { label: "Statut", value: "Terminé" }
                ],
                role: "Lors des premières phases, je concevais les visuels du plateau ainsi que les tuiles, puis j'ai réalisé les cartes objectifs qui permettent de gagner des points en faisant des synergies, et coécrit le livret de règles, j'y ai d'ailleurs fait tous les schémas.",
                issue: "Les premières versions du jeu n'étaient pas assez engageantes et le jeu pas assez prenant pour qu'il soit bon, de plus la synergie entre les créatures n'apparaissait pas suffisamment.",
                solution: "Grâce à nos professeurs, nous avons opté pour le fait de tourner les tuiles du plateau pour créer des familles de biomes afin de récolter le plus de ressources possibles. Les étoiles qui correspondent aux points de victoire sont obtenus par l'achat des créatures ainsi qu'en réalisant des synergies pour obtenir des cartes objectifs.",
                steps: [
                    "Nous avons du trouver une idée de gameplay intéressante autour du thème de la famille qui nous avait été imposé.",
                    "Après avoir trouvé l'USP des synergies entre des familles de créatures, nous avons réalisé  une première version avec un plateau linéaire.",
                    "Le projet n'utilisant pas assez l'USP et le jeu n'étant pas assez engageant, nous avons formé deux équipes : l'une cherchant à trouver un moyen de transformer le projet actuel et l'autre, dont j'ai fait partie, cherchant un autre gameplay.",
                    "Grâce à nos professeurs, nous avons trouvé un moyen de rendre notre dynamique avec un plateau que l'on tourne pour former des chaînes de biomes, devenant le moyen pour récolter des ressources"
                ],
                anecdotes: [
                    { title: "Avis des testeurs professionnels", text: "Le jeu a reçu un accueil très positif, notamment sur le gameplay. Je remercie ISART et le jury de nous avoir offert ce prix du gameplay lors du compte rendu des playtest " },
                    { type: "image", src: "img/Zoddlings/zoodlings - prix.jpeg", label: "Prix du gameplay" },
                ],
                en: {
                    categoryLabel: "School",
                    title: "Board Game Project — Zoddlings",
                    tags: ["Board game", "Adventure", "All ages", "Strategy"],
                    desc: "Set out to discover a new world, that of the Zoddlings! An original board game combining exploration, strategy and taming unique creatures.",
                    tech: [
                        { label: "Role", value: "Game Designer" },
                        { label: "Medium", value: "Board game" },
                        { label: "Deliverables", value: "Prototype & Rulebook" },
                        { label: "Status", value: "Completed" }
                    ],
                    role: "During the early phases, I designed the board visuals and tiles, then created the objective cards that earn points through synergies, and co-wrote the rulebook, for which I also made all the diagrams.",
                    issue: "The first versions of the game were not engaging enough to be good, and the synergy between creatures was not coming through clearly enough.",
                    solution: "Thanks to our teachers, we opted for rotating the board tiles to create biome families and gather as many resources as possible. Stars, which represent victory points, are earned by buying creatures and creating synergies to claim objective cards.",
                    steps: [
                        "We had to come up with an interesting gameplay idea around the imposed theme of family.",
                        "After finding the USP of synergies between creature families, we built a first version with a linear board.",
                        "Since the project did not use the USP enough and was not engaging enough, we split into two teams: one looking for a way to transform the current project and the other, which I joined, looking for a different gameplay.",
                        "Thanks to our teachers, we found a way to make it dynamic with a board that you rotate to form chains of biomes, becoming the way to gather resources."
                    ],
                    anecdotes: [
                        { title: "Feedback from professional playtesters", text: "The game received a very positive reception, especially for its gameplay. I thank ISART and the jury for awarding us this gameplay prize during the playtest debrief." },
                        { type: "image", src: "img/Zoddlings/zoodlings - prix.jpeg", label: "Gameplay Award" }
                    ]
                }
            },
            {
                id: "nailbound",
                category: "scolaire",
                categoryLabel: "Scolaire",
                vitrine: true,
                title: "Nailbound",
                tags: ["Brawler", "Hardcore", "Horreur"],
                desc: "Dans les tréfonds du monde des goules, une ancienne entité se réveille, déterminée à se venger de ses geôliers. C’est l’aventure que vous promet Nailbound, un Brawler 3D nerveux dans lequel vous incarnez le décloué. Armé de son marteau et de ses clous, il peut les planter dans ses adversaires, puis les enfoncer afin de déclencher de puissantes ondes de choc.Venez à bout des hordes implacables en utilisant les ennemis cloués et l'environnement afin de provoquer des réactions en chaînes dévastatrices !",
                img: "img/Nailbound/Nailbound.png",
                playUrl: "",
                media: [
                    { type: "video", src: "img/Nailbound/Nailbound_Trailer.mov", poster: "img/Nailbound/Nailbound.png", label: "Vidéo Nailbound" },
                    { type: "image", src: "img/Nailbound/Screenshot2.png", label: "Aperçu Nailbound" },
                    { type: "image", src: "img/Nailbound/Screenshot3.png", label: "Aperçu Nailbound2" },
                    { type: "image", src: "img/Nailbound/Screenshot4.png", label: "Aperçu Nailbound3" },
                    { type: "image", src: "img/Nailbound/Screenshot6.png", label: "Aperçu Nailbound3" },
                    { type: "image", src: "img/Nailbound/Screenshot11.png", label: "Aperçu Nailbound3" },
                    { type: "image", src: "img/Nailbound/Screenshot16.png", label: "Aperçu Nailbound3" },
                    { type: "image", src: "img/Nailbound/Screenshot17.png", label: "Aperçu Nailbound3" },
                    { type: "image", src: "img/Nailbound/Screenshot20.png", label: "Aperçu Nailbound3" },
                    { type: "image", src: "img/Nailbound/Screenshot21.png", label: "Aperçu Nailbound3" }
                ],
                tech: [
                    { label: "Rôle", value: "Game Designer, Level Designer, UI Designer" },
                    { label: "Cadre", value: "Projet scolaire" },
                    { label: "Statut", value: "Terminé" }
                ],
                role: "Durant ce brawler, je me suis occcupé du Level Design des sections utilisant des mécaniques environnementales, je me suis occupé des plateformes lanternes. Je me suis occupé aussi de refaire le niveau 1 et de son habillage ainsi que celui du niveau 2. J'ai aussi créé les documents de suivi de projet ainsi que les menus et l'UI du jeu.",
                issue: "Il n'y a eu aucun problème social entre les membres du groupe. Il n'y a eu qu'un reboot en début de projet où le jeu aurait pu être une boule de bowling et des soucis sur gitlab",
                solution: "Nous avons pu compter sur des membres très compétents.",
                steps: [
                    "Développer un concept avec une boule de bowling.",
                    "Reboot et imaginer un concept avec le fait de lancer des clous sur les ennemis et les frapper (à l'origine on voulait avoir la bête de Frankenstein.",
                    "Codage du joueur, des ennemis, de l'UI et du Menu tout en développant le Level Design papier.",
                    "Création du Level Design en jeu et playtest ainsi que création d'animations.",
                ],
                anecdotes: [
                    { title: "Note", text: "Il y a des collectibles en jeu. Si vous les récupérez tous, vous débloquerez une fin secrète..." }
                ],
                en: {
                    categoryLabel: "School",
                    title: "Nailbound",
                    tags: ["Brawler", "Hardcore", "Horror"],
                    desc: "In the depths of the ghoul world, an ancient entity awakens, determined to take revenge on its jailers. That is the adventure Nailbound promises: a fast-paced 3D brawler where you play as the Unnailed. Armed with a hammer and nails, you can drive them into your enemies and slam them deeper to unleash powerful shockwaves. Overcome relentless hordes by using nailed enemies and the environment to trigger devastating chain reactions!",
                    tech: [
                        { label: "Role", value: "Game Designer, Level Designer, UI Designer" },
                        { label: "Context", value: "School project" },
                        { label: "Status", value: "Completed" }
                    ],
                    role: "On this brawler, I handled the Level Design for sections using environmental mechanics, including the lantern platforms. I also reworked level 1 and its dressing as well as level 2's dressing, and created the project tracking documents, menus and game UI.",
                    issue: "There were no social issues between team members. There was only an early reboot where the game could have been about a bowling ball, plus some GitLab issues.",
                    solution: "We were able to rely on very skilled teammates.",
                    steps: [
                        "Developed a concept involving a bowling ball.",
                        "Rebooted and imagined a concept centered on throwing nails at enemies and hammering them (originally we wanted Frankenstein's monster).",
                        "Coded the player, enemies, UI and menu while developing the paper Level Design.",
                        "Built the Level Design in-game, ran playtests and created animations."
                    ],
                    anecdotes: [
                        { title: "Note", text: "There are collectibles in the game. If you gather them all, you unlock a secret ending..." }
                    ]
                }
            },
            {
                id: "refl.exe",
                category: "scolaire",
                categoryLabel: "Scolaire",
                vitrine: false,
                title: "Refl.exe",
                tags: ["2.5D", "Combat", "Futuriste"],
                desc: "Une petite boule face à des tourelles sans pitié... seul votre bouclier vous protège de la mort. Alors, renvoyez leurs projectiles !",
                img: "img/Refl.Exe/Refl.exe (principal).png",
                playUrl: "https://epic-travel-studio.itch.io/reflexe",
                media: [
                    { type: "video", src: "img/Refl.Exe/Trico_REFLexe_Trailer.mp4", poster: "img/Refl.Exe/Refl.exe (principal).png", label: "Vidéo Reflexe" },
                    { type: "image", src: "img/Refl.Exe/Trico_REFLexe_Screen_1.png", label: "Aperçu Reflexe" },
                    { type: "image", src: "img/Refl.Exe/Trico_REFLexe_Screen_2.png", label: "Aperçu Reflexe" },
                    { type: "image", src: "img/Refl.Exe/Trico_REFLexe_Screen_3.png", label: "Aperçu Reflexe" },
                    { type: "image", src: "img/Refl.Exe/Trico_REFLexe_Screen_4.png", label: "Aperçu Reflexe" },
                    { type: "image", src: "img/Refl.Exe/Trico_REFLexe_Screen_5.png", label: "Aperçu Reflexe" },
                    { type: "image", src: "img/Refl.Exe/Trico_REFLexe_Screen_6.png", label: "Aperçu Reflexe" },
                ],
                tech: [
                    { label: "Rôle", value: "Game Designer et Level Designer" },
                    { label: "Cadre", value: "Projet scolaire" }
                ],
                role: "Nous, Game Designers du projet, nous sommes occupés du concept principal du jeu et du Level Design tandis que les programmeurs se sont occupés de construire le jeu.",
                issue: "Nous avons eu quelques soucis entre les membres au niveau du travail et de l'attention du groupe.",
                solution: "Il a fallu en parler ensemble pour assurer la pleine implication du groupe.",
                steps: [
                    "Nous avons commencé le Brainstorming puis un pitch non satisfaisant.",
                    "Nous avons ensuite décidé de faire un jeu autour du renvoie de projectiles.",
                    "Tandis que les programmeurs développaient les tourelles et le joueur, nous préparions le level design.",
                    "Nous avons fait des phases de playtests pour avoir des retours de nos camarades.",
                    "Nous avons itéré le Level Design et les phases de combat."
                ],
                anecdotes: [
                    { title: "Feedback", text: "Nous avons eu durant le brainstorming plusieurs idées, dont un jeu sur les clés ou encore sur un homme ombre." }
                ],
                en: {
                    categoryLabel: "School",
                    title: "Refl.exe",
                    tags: ["2.5D", "Combat", "Futuristic"],
                    desc: "A small ball facing merciless turrets... only your shield protects you from death. So deflect their projectiles back at them!",
                    tech: [
                        { label: "Role", value: "Game Designer & Level Designer" },
                        { label: "Context", value: "School project" }
                    ],
                    role: "As the project's Game Designers, we handled the core game concept and Level Design while the programmers focused on building the game.",
                    issue: "We had a few issues between team members regarding workload and group focus.",
                    solution: "We had to talk it through together to ensure everyone stayed fully involved.",
                    steps: [
                        "Started with brainstorming, followed by a pitch that was not satisfactory.",
                        "Then decided to make a game centered on deflecting projectiles.",
                        "While the programmers built the turrets and the player, we prepared the level design.",
                        "Ran playtest sessions to gather feedback from our classmates.",
                        "Iterated on the Level Design and combat phases."
                    ],
                    anecdotes: [
                        { title: "Feedback", text: "During brainstorming we had several ideas, including a game about keys and another about a shadow man." }
                    ]
                }
            },
            {
                id: "Fall of the dragons",
                category: "scolaire",
                categoryLabel: "Scolaire",
                vitrine: false,
                title: "Tales of the Dragons",
                tags: ["1 contre 1", "Combat", "One Button Game"],
                desc: "Un trône, deux dragons. Pour deux créatures dont la vie prétend aux grandeurs du monde, ce combatmarquera l'apogée de la vie de l'un, et la mort de l'autre.",
                img: "img/Fall of the dragons/Fall of the dragons (main).png",
                playUrl: "",
                media: [
                    { type: "video", src: "img/Fall of the dragons/Fall of te dragons - trailer.mp4", poster: "img/Fall of the dragons/Fall of the dragons (main).png", label: "Vidéo Tales of the Dragons" },
                    { type: "image", src: "img/Fall of the dragons/HiersoJael_ScreenShot_1.png", label: "Aperçu Tales of the Dragons" },
                    { type: "image", src: "img/Fall of the dragons/HiersoJael_ScreenShot_2.png", label: "Aperçu Tales of the Dragons" },
                    { type: "image", src: "img/Fall of the dragons/HiersoJael_ScreenShot_3.png", label: "Aperçu Tales of the Dragons" },
                     { type: "image", src: "img/Fall of the dragons/HiersoJael_ScreenShot_4.png", label: "Aperçu Tales of the Dragons" },
                ],
                tech: [
                    { label: "Rôle", value: "Game Designer & Programmeur" },
                    { label: "Cadre", value: "Projet scolaire" }
                ],
                role: "Pour ce projet-ci, nous avons tous eu à concevoir un jeu qui se joue avec une seule touche chacun de son côté. Je l'ai donc réalisé entièrement par moi-même : du Game Design à la programmation.",
                issue: "J'ai été obligé de reboot après que l'idée principale sur laquelle je travaillais depuis des semaines aurait demandé trop de temps pour être réalisée.",
                solution: "Conseillé par mon professeur principal, j'ai choisi de faire un jeu très simple pour terminer dans les temps.",
                steps: [
                    "J'ai développé des 3C très simples : caméra fixe, peu de mécaniques et chaque joueur n'a qu'une touche.",
                    "J'ai conçu le combat des joueurs.",
                    "J'ai réalisé toutes les arènes du jeu"
                ],
                anecdotes: [
                    { title: "Worldbuilding", text: "En raison du reboot tardif, j'ai été contraint de réaliser ce projet en une semaine contre le temps qui nous était offerts au départ qui était plus d'un mois. Je suis plutôt satisfait du résultat en tenant compte du peu de temps que j'ai pu y consacrer." }
                ],
                en: {
                    categoryLabel: "School",
                    title: "Tales of the Dragons",
                    tags: ["1v1", "Combat", "One Button Game"],
                    desc: "One throne, two dragons. For two creatures whose lives reach for the greatness of the world, this fight will mark the peak of one's life and the death of the other.",
                    tech: [
                        { label: "Role", value: "Game Designer & Programmer" },
                        { label: "Context", value: "School project" }
                    ],
                    role: "For this project, we each had to design a solo game played with a single button. I therefore made it entirely by myself, from Game Design to programming.",
                    issue: "I had to reboot after the main idea I had been working on for weeks turned out to require too much time to build.",
                    solution: "On my main teacher's advice, I chose to make a very simple game so I could finish on time.",
                    steps: [
                        "Developed very simple 3Cs: fixed camera, few mechanics and only one button per player.",
                        "Designed the combat between the players.",
                        "Built all of the game's arenas."
                    ],
                    anecdotes: [
                        { title: "Worldbuilding", text: "Because of the late reboot, I had to complete this project in one week instead of the original timeline of over a month. I am quite satisfied with the result given how little time I could devote to it." }
                    ]
                }
            },
            {
                id: "scratchhead-fanmade",
                category: "perso",
                categoryLabel: "Personnels",
                vitrine: false,
                title: "Fanmade de Scratchhead (abandonné)",
                tags: ["Combat", "Fanmade", "Cuphead-like"],
                desc: "Scratchead est un fangame de cuphead fait sur Scratch. Le créateur ayant choisi de ne pas refaire les boss des phases en avion, moi et un autre utilisateur voulions les recréer. Même si nous n'y avons pas réussi, il en reste des briques intéressantes, incluant des sprites et des animations.",
                img: "img/Scratchhead/SH-main.png",
                playUrl: "https://scratch.mit.edu/studios/35035167/",
                media: [
                    { type: "video", src: "img/Scratchhead/SH.webm", poster: "img/Scratchhead/SH-main.png", label: "Vidéo Fanmade de Scratchhead" },
                    { type: "image", src: "img/Scratchhead/SH 1.png", label: "Aperçu Fanmade de Scratchhead" },
                    { type: "image", src: "img/Scratchhead/SH 2.png", label: "Aperçu Fanmade de Scratchhead" },
                    { type: "image", src: "img/Scratchhead/SH 3.png", label: "Aperçu Fanmade de Scratchhead" },
                    { type: "image", src: "img/Scratchhead/SH 4.png", label: "Aperçu Fanmade de Scratchhead" },
                    { type: "image", src: "img/Scratchhead/SH 5.png", label: "Aperçu Fanmade de Scratchhead" }
                ],
                tech: [
                    { label: "Rôle", value: "Créateur de Fanmade" },
                    { label: "Cadre", value: "Projet personnel abandonné" }
                ],
                role: "Tandis que mon partenaire s'occupait du code complexe, je m'occupais du Game Design, des sprites et des animations",
                issue: "Le code était devenu si complexe que je ne pouvais pas coder et lorsque mon ami a décidé de quitter le projet, j'ai moi aussi arrêté de le développer et le projet a été abandonné.",
                solution: "J'en garde cependant des animations et des sprites intéressantes que je pourrais utiliser dans d'autres projets.",
                steps: [
                    "Ce projet est abandonné"
                ],
                anecdotes: [
                    { title: "Passion", text: "C'est probablement ma première vraie expérience de Game Design en groupe." }
                ],
                en: {
                    categoryLabel: "Personal",
                    title: "Scratchhead Fanmade (abandoned)",
                    tags: ["Combat", "Fanmade", "Cuphead-like"],
                    desc: "Scratchhead is a Cuphead fangame made on Scratch. Since the creator chose not to remake the airplane boss phases, another user and I wanted to recreate them. Even though we didn't succeed, interesting building blocks remain, including sprites and animations.",
                    tech: [
                        { label: "Role", value: "Fanmade Creator" },
                        { label: "Context", value: "Abandoned personal project" }
                    ],
                    role: "While my partner handled the complex code, I took care of Game Design, sprites and animations.",
                    issue: "The code became so complex that I couldn't edit it, and when my friend decided to leave the project, I stopped developing it as well and the project was abandoned.",
                    solution: "However, I kept interesting animations and sprites that I may reuse in other projects.",
                    steps: [
                        "This project is abandoned."
                    ],
                    anecdotes: [
                        { title: "Passion", text: "This was probably my first real group Game Design experience." }
                    ]
                }
            },
            {
                id: "kana-guess",
                category: "perso",
                categoryLabel: "Personnels",
                vitrine: false,
                title: "Kana Guess (en cours)",
                tags: ["Japonais", "Casual", "Apprentissage"],
                desc: "Il n'y a rien de mieux pour mémoriser qu'apprendre en s'amusant. C'est pourquoi, je suis sur la conception d'un jeu qui aide pour mémoriser les kana.",
                img: "img/Kana guess/kana guess (main).png",
                playUrl: "",
                media: [
                    { type: "image", src: "img/Kana guess/Kanaguess - vidéo.gif", label: "Kana Guess (GIF)" },
                    { type: "image", src: "img/Kana guess/kanaguess - 1.png", label: "Aperçu Kana Guess" },
                    { type: "image", src: "img/Kana guess/kanaguess - 2.png", label: "Aperçu Kana Guess" },
                    { type: "image", src: "img/Kana guess/kanaguess - 3.png", label: "Aperçu Kana Guess" },
                    { type: "image", src: "img/Kana guess/kanaguess - 4.png", label: "Aperçu Kana Guess" },
                    { type: "image", src: "img/Kana guess/kanaguess - 5.png", label: "Aperçu Kana Guess" }
                ],
                tech: [
                    { label: "Rôle", value: "Game & UI/UX Designer" },
                    { label: "Statut", value: "En cours" }
                ],
                role: "J'ai conçu ce jeu moi-même en entier.",
                issue: "Il faut encore que je travaille pour rendre le gameplay plus reposant et original. Je dois revoir les UI et le design général.",
                solution: "Je compte revoir en entier tout le jeu. Possiblement essayer d'en faire une version web.",
                steps: [
                    "Je dois définir un gameplay à la fois prenant et suffisamment reposant pour bien apprendre.",
                    "Je dois aussi proposer parmi les différents types kana et avec des difficultés différentes"
                ],
                anecdotes: [
                    { title: "Double objectif", text: "Je m'en sers parfois pour mémoriser les kana." }
                ],
                en: {
                    categoryLabel: "Personal",
                    title: "Kana Guess (in progress)",
                    tags: ["Japanese", "Casual", "Learning"],
                    desc: "There is nothing better for memorization than learning while having fun. That is why I am designing a game that helps memorize Japanese kana.",
                    tech: [
                        { label: "Role", value: "Game & UI/UX Designer" },
                        { label: "Status", value: "In progress" }
                    ],
                    role: "I designed this entire game by myself.",
                    issue: "I still need to work on making the gameplay more relaxing and original, and rework the UI and overall design.",
                    solution: "I plan to overhaul the entire game, possibly making a web version.",
                    steps: [
                        "Define gameplay that is both engaging and relaxing enough to learn effectively.",
                        "Also offer choices between the different kana types and difficulty levels."
                    ],
                    anecdotes: [
                        { title: "Dual goal", text: "I sometimes use it myself to memorize kana." }
                    ]
                }
            },
            {
                id: "avenir-1",
                category: "avenir",
                categoryLabel: "",
                vitrine: false,
                locked: true,
                title: "Dive n torp",
                tags: ["Prochainement"],
                desc: "",
                img: "https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=1000&q=80"
            },
            {
                id: "avenir-2",
                category: "avenir",
                categoryLabel: "",
                vitrine: false,
                locked: true,
                title: "Pirates à bon port",
                tags: ["Prochainement"],
                desc: "",
                img: "https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=1000&q=80"
            },
            {
                id: "avenir-3",
                category: "avenir",
                categoryLabel: "",
                vitrine: false,
                locked: true,
                title: "Tide fools",
                tags: ["Prochainement"],
                desc: "",
                img: "https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=1000&q=80"
            },
            {
                id: "avenir-4",
                category: "avenir",
                categoryLabel: "",
                vitrine: false,
                locked: true,
                title: "Swift wind",
                tags: ["Prochainement"],
                desc: "",
                img: "https://images.unsplash.com/photo-1538481199705-c710c4e965fc?auto=format&fit=crop&w=1000&q=80"
            }
        ];

        let activeFilter = "all";
        let currentProjectId = null;
        let isExpanded = false;
        let currentProjectsLang = document.documentElement.lang === "en" ? "en" : "fr";
        let currentDetailShowBackBtn = true;

        function getLocalizedProject(p) {
            if (!p || currentProjectsLang !== "en" || !p.en) return p;
            return { ...p, ...p.en };
        }

        function isComingSoonProject(p) {
            if (!p) return false;
            if (p.locked || p.category === "avenir") return true;
            return Array.isArray(p.tags) && p.tags.some(t => /à venir|prochainement|coming soon/i.test(t));
        }

        function sortProjectsWithComingSoonLast(list) {
            return [...list].sort((a, b) => Number(isComingSoonProject(a)) - Number(isComingSoonProject(b)));
        }

        function getFilteredProjects() {
            let list = PROJECTS_DATA;
            if (activeFilter === "vitrine") list = PROJECTS_DATA.filter(p => p.vitrine);
            else if (activeFilter !== "all") list = PROJECTS_DATA.filter(p => p.category === activeFilter);
            return sortProjectsWithComingSoonLast(list);
        }

        function setFilter(filter) {
            if (filter === "pro") return;
            activeFilter = filter;
            isExpanded = false;
            document.querySelectorAll("#projets .tab-btn").forEach(btn => {
                btn.classList.toggle("is-active", btn.dataset.filter === filter);
            });

            if (filter === "all" || filter === "avenir") {
                currentProjectId = null;
                showGridView(getFilteredProjects());
            } else {
                const list = getFilteredProjects().filter(p => !p.locked);
                if (list.length > 0) {
                    openProjectDetail(list[0].id, false);
                }
            }
        }

        function showGridView(list) {
            const rawItems = Array.isArray(list) ? list : PROJECTS_DATA;
            const items = sortProjectsWithComingSoonLast(rawItems);
            const dict = PROJECTS_I18N[currentProjectsLang];
            document.getElementById("steamGrid").style.display = "grid";
            document.getElementById("detailView").classList.remove("is-visible");
            const grid = document.getElementById("steamGrid");
            grid.innerHTML = items.map(raw => {
                const p = getLocalizedProject(raw);
                const locked = isComingSoonProject(raw);
                return `
                <article class="steam-card${locked ? ' is-locked' : ''}"${locked ? ' aria-disabled="true"' : ` onclick="openProjectDetail('${raw.id}', true)"`}>
                    <div class="steam-card-thumb">
                        <img src="${p.img}" alt="${p.title}">
                        ${!locked && p.categoryLabel ? `<span class="steam-cat-pill">${p.categoryLabel}</span>` : ''}
                        ${locked ? `
                        <div class="coming-soon-overlay" aria-hidden="true">
                            <strong>${dict.coming_soon}</strong>
                        </div>` : ''}
                    </div>
                    <div class="steam-card-body">
                        <h3 class="steam-card-title">${p.title}</h3>
                        ${!locked && p.desc ? `<p class="steam-card-excerpt">${p.desc}</p>` : ''}
                        ${locked ? `<div class="steam-tags-row"><span class="tag-chip">${dict.upcoming_chip}</span></div>` : ''}
                    </div>
                </article>`;
            }).join("");
        }

        function openProjectDetail(projectId, showBackBtn) {
            const raw = PROJECTS_DATA.find(item => item.id === projectId);
            if (!raw || raw.locked) return;
            const p = getLocalizedProject(raw);
            const dict = PROJECTS_I18N[currentProjectsLang];
            currentProjectId = raw.id;
            currentDetailShowBackBtn = showBackBtn;
            isExpanded = false;

            document.getElementById("steamGrid").style.display = "none";
            const detailView = document.getElementById("detailView");
            detailView.classList.add("is-visible");
            document.getElementById("backBar").style.display = showBackBtn ? "flex" : "none";

            const card = document.getElementById("detailCard");
            card.classList.remove("is-expanded");
            document.getElementById("expandBtnText").textContent = dict.expand_more;

            document.getElementById("detailTitle").textContent = p.title;
            document.getElementById("heroMainCoverImg").src = p.img;
            document.getElementById("heroMainCoverImg").alt = p.title;
            document.getElementById("heroDescription").textContent = p.desc;
            document.getElementById("heroTagsList").innerHTML = p.tags.map(t => `<span class="tag-chip">${t}</span>`).join("");

            const playLink = document.getElementById("heroPlayLink");
            if (p.playUrl) {
                playLink.href = p.playUrl;
                playLink.style.display = "inline-flex";
            } else {
                playLink.style.display = "none";
            }

            const mediaList = Array.isArray(raw.media) && raw.media.length ? [...raw.media] : [{ type: "image", src: raw.img, label: p.title }];

            setActiveMedia(mediaList[0]);

            const strip = document.getElementById("mediaThumbsStrip");
            strip.innerHTML = "";
            mediaList.forEach((m, idx) => {
                const btn = document.createElement("button");
                btn.type = "button";
                btn.className = `media-thumb-btn${idx === 0 ? " is-active" : ""}`;
                btn.onclick = () => {
                    strip.querySelectorAll(".media-thumb-btn").forEach(b => b.classList.remove("is-active"));
                    btn.classList.add("is-active");
                    setActiveMedia(m);
                };
                const thumbSrc = m.type === "video" ? (m.poster || raw.img) : m.src;
                btn.innerHTML = `<img src="${thumbSrc}" alt="${m.label || ''}">${m.type === "video" ? `<span class="media-thumb-play" aria-hidden="true"><svg viewBox="0 0 24 24" width="24" height="24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></span>` : ""}`;
                strip.appendChild(btn);
            });

            document.getElementById("techGrid").innerHTML = p.tech.map(t => `
                <div class="tech-card">
                    <div class="tech-label">${t.label}</div>
                    <div class="tech-value">${t.value}</div>
                </div>
            `).join("");

            document.getElementById("roleText").textContent = p.role;
            document.getElementById("issueText").textContent = p.issue;
            document.getElementById("solutionText").textContent = p.solution;

            document.getElementById("stepsList").innerHTML = p.steps.map((s, i) => `
                <div class="step-card">
                    <span class="step-num">${i + 1}</span>
                    <p>${s}</p>
                </div>
            `).join("");

            document.getElementById("anecdotesGrid").innerHTML = p.anecdotes.map(a => a.type === "image" ? `
                <div class="anecdote-card">
                    <img src="${a.src}" alt="${a.label || ''}" style="width:100%;height:auto;border-radius:8px;display:block;">
                </div>
            ` : `
                <div class="anecdote-card">
                    <strong>${a.title}</strong>
                    <p>${a.text}</p>
                </div>
            `).join("");

            const filtered = getFilteredProjects();
            const switcher = document.getElementById("categorySwitcher");
            if (!showBackBtn && filtered.length > 1) {
                switcher.style.display = "flex";
                switcher.innerHTML = filtered.map(itemRaw => {
                    const item = getLocalizedProject(itemRaw);
                    return `
                    <button type="button" class="switcher-item${itemRaw.id === raw.id ? " is-active" : ""}" onclick="openProjectDetail('${itemRaw.id}', false)">
                        <img src="${item.img}" alt="${item.title}">
                        <span class="switcher-label">${item.title}</span>
                    </button>`;
                }).join("");
            } else {
                switcher.style.display = "none";
            }
        }

        function setActiveMedia(m) {
            const stage = document.getElementById("trailerStage");
            if (!stage) return;

            if (m.type === "video") {
                const src = (m.src || "").trim();
                const poster = m.poster || "";
                if (src && /youtube\.com\/embed|youtu\.be/i.test(src)) {
                    stage.innerHTML = `<iframe src="${src}" title="${m.label || 'Vidéo'}" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>`;
                } else if (src) {
                    stage.innerHTML = `<video controls playsinline preload="metadata"${poster ? ` poster="${poster}"` : ""}><source src="${src}"></video>`;
                } else {
                    stage.innerHTML = `
                        <div class="trailer-video-placeholder">
                            ${poster ? `<img src="${poster}" alt="${m.label || 'Vidéo'}">` : ""}
                            <span class="trailer-video-play-icon" aria-hidden="true">
                                <svg viewBox="0 0 24 24" width="28" height="28" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
                            </span>
                        </div>`;
                }
                return;
            }

            stage.innerHTML = `<img id="trailerMainImg" src="${m.src}" alt="${m.label || 'Aperçu'}" style="opacity:0;transition:opacity 0.25s ease;">`;
            const img = document.getElementById("trailerMainImg");
            if (img) {
                requestAnimationFrame(() => { img.style.opacity = "1"; });
            }
        }

        function backToGrid() {
            activeFilter = "all";
            currentProjectId = null;
            document.querySelectorAll("#projets .tab-btn").forEach(btn => {
                btn.classList.toggle("is-active", btn.dataset.filter === "all");
            });
            showGridView();
        }

        function toggleExpand() {
            const dict = PROJECTS_I18N[currentProjectsLang];
            isExpanded = !isExpanded;
            document.getElementById("detailCard").classList.toggle("is-expanded", isExpanded);
            document.getElementById("expandBtnText").textContent = isExpanded ? dict.expand_less : dict.expand_more;
            if (isExpanded) {
                setTimeout(() => {
                    document.getElementById("detailExpandPanel").scrollIntoView({ behavior: "smooth", block: "nearest" });
                }, 160);
            }
        }

        function applyProjectsLanguage(lang) {
            currentProjectsLang = lang === "en" ? "en" : "fr";
            const dict = PROJECTS_I18N[currentProjectsLang];
            document.querySelectorAll("#projets [data-i18n-proj]").forEach(el => {
                const key = el.dataset.i18nProj;
                if (dict[key]) el.textContent = dict[key];
            });
            document.querySelectorAll("#projets [data-i18n-proj-title]").forEach(el => {
                const key = el.dataset.i18nProjTitle;
                if (dict[key]) el.title = dict[key];
            });
            document.querySelectorAll("#projets [data-i18n-proj-aria]").forEach(el => {
                const key = el.dataset.i18nProjAria;
                if (dict[key]) el.setAttribute("aria-label", dict[key]);
            });
            if (currentProjectId) {
                const wasExpanded = isExpanded;
                openProjectDetail(currentProjectId, currentDetailShowBackBtn);
                if (wasExpanded) {
                    isExpanded = true;
                    document.getElementById("detailCard").classList.add("is-expanded");
                    document.getElementById("expandBtnText").textContent = dict.expand_less;
                }
            } else {
                showGridView(getFilteredProjects());
            }
        }

        const prevProjSetLang = window.setLanguage;
        if (typeof prevProjSetLang === "function") {
            window.setLanguage = function (lang) {
                prevProjSetLang(lang);
                applyProjectsLanguage(lang);
            };
        }

        applyProjectsLanguage(currentProjectsLang);
    </script>


    <style>
        .skills-open-section {
            position: relative; width: 100%; min-height: 100vh; overflow: hidden;
            padding: 64px 5% 74px; color: #f2f8fc;
            background-color: #0e2b3d;
            border-top: 4px solid #C1D8E5;
            border-bottom: 4px solid #C1D8E5;
            display: flex; flex-direction: column; justify-content: center;
        }
        .skills-open-inner { position: relative; z-index: 2; width: 100%; max-width: 1360px; margin: 0 auto; display: flex; flex-direction: column; gap: 28px; }
        .skills-reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.75s cubic-bezier(0.22, 1, 0.36, 1), transform 0.85s cubic-bezier(0.22, 1, 0.36, 1); }
        .skills-open-section.is-inview .skills-reveal { opacity: 1; transform: translateY(0); }
        .skills-open-section.is-inview .skills-reveal.delay-1 { transition-delay: 0.1s; }
        .skills-open-section.is-inview .skills-reveal.delay-2 { transition-delay: 0.2s; }
        .skills-open-topbar { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 16px; }
        .skills-open-title {
            display: inline-flex; align-items: center;
            font-family: 'Oswald', sans-serif; font-size: 2.35rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase;
            color: #ffffff; background-color: #184963;
            border: 3px solid #C1D8E5; border-left: 8px solid #2b8a78;
            padding: 8px 30px; transform: skewX(-14deg); border-radius: 4px;
            box-shadow: 7px 7px 0 #0b2231; margin: 0;
        }
        .skills-open-subtitle { font-family: 'Oswald', sans-serif; font-size: 0.92rem; letter-spacing: 0.16em; text-transform: uppercase; color: #C1D8E5; border-bottom: 2px solid #2b8a78; padding-bottom: 4px; }
        .skills-open-stage { position: relative; min-height: 540px; }
        .skills-view { display: none; opacity: 0; }
        .skills-view.is-active { display: block; animation: viewFadeIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards; }
        @keyframes viewFadeIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
        .skills-hub-grid { display: grid; grid-template-columns: minmax(260px, 420px) minmax(260px, 390px); align-items: center; justify-content: center; gap: clamp(36px, 8vw, 120px); min-height: 500px; }
        .skills-character-col { position: relative; width: 100%; height: 420px; min-height: 320px; overflow: visible; }
        .skills-character-halo { display: none; }
        .skills-character-img { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); z-index: 2; width: var(--skills-portrait-size, 1350px); height: auto; max-width: none; object-fit: contain; display: block; border: none; background: transparent; box-shadow: none; pointer-events: none; }
        @keyframes hkFloat { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-9px); } }
        .skills-hub-menu { display: flex; flex-direction: column; gap: 18px; }
        .skills-ghost-btn {
            position: relative; display: flex; align-items: center; justify-content: center; width: 100%; padding: 18px 28px;
            background-color: #1f5c7a;
            color: #ffffff; border: 3px solid #C1D8E5; border-left: 8px solid #C1D8E5; border-radius: 4px;
            transform: skewX(-10deg);
            font-family: 'Oswald', sans-serif; font-size: 1.2rem; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase;
            cursor: pointer; box-shadow: 6px 6px 0 #0b2231;
            transition: transform 0.22s ease, background-color 0.2s ease, border-color 0.2s ease;
        }
        .skills-ghost-btn::after { content: "◇"; position: absolute; left: 20px; font-size: 0.9rem; color: #C1D8E5; transition: transform 0.25s ease, color 0.25s ease; }
        .skills-ghost-btn:hover, .skills-ghost-btn:focus-visible { transform: skewX(-10deg) translateX(8px); background-color: #2b8a78; border-color: #9cdcc0; border-left-color: #ffffff; outline: none; }
        .skills-ghost-btn:hover::after { content: "◆"; color: #ffffff; transform: rotate(90deg) scale(1.1); }
        .skills-inner-back { display: inline-flex; align-items: center; gap: 8px; background-color: #184963; color: #ffffff; border: 2.5px solid #C1D8E5; border-radius: 4px; padding: 8px 18px; font-family: 'Oswald', sans-serif; font-size: 0.9rem; letter-spacing: 0.08em; text-transform: uppercase; cursor: pointer; box-shadow: 4px 4px 0 #0b2231; transition: all 0.2s ease; }
        .skills-inner-back:hover { color: #ffffff; border-color: #9cdcc0; background-color: #2b8a78; transform: translateX(-3px); }
        .constellation-viewport { position: relative; width: 100%; height: 540px; border-radius: 10px; background: linear-gradient(rgba(7, 16, 28, 0.62), rgba(7, 16, 28, 0.72)), url('img/bg.jpg') center/cover no-repeat; border: 3px solid #C1D8E5; box-shadow: 8px 8px 0 rgba(7, 19, 32, 0.55); overflow: hidden; cursor: grab; touch-action: none; user-select: none; }
        .constellation-viewport.is-dragging { cursor: grabbing; }
        .constellation-viewport .skills-inner-back { position: absolute; top: 16px; left: 16px; z-index: 20; }
        .constellation-canvas { position: absolute; left: 0; top: 0; width: 1120px; height: 640px; transform-origin: 0 0; will-change: transform; }
        .constellation-lines { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }
        .constellation-lines line { stroke: rgba(193, 216, 229, 0.42); stroke-width: 2; stroke-dasharray: 6 6; animation: lineFlow 22s linear infinite; transition: stroke 0.25s ease, stroke-width 0.25s ease; }
        @keyframes lineFlow { from { stroke-dashoffset: 0; } to { stroke-dashoffset: -240; } }
        .constellation-lines line.is-lit { stroke: #4db19f; stroke-width: 3.5; stroke-dasharray: none; }
        .const-node { position: absolute; transform: translate(-50%, -50%); display: flex; flex-direction: column; align-items: center; gap: 10px; background: transparent; border: none; color: #f2f8fc; cursor: pointer; padding: 0; transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1); }
        .const-node:hover, .const-node.is-selected { transform: translate(-50%, -50%) scale(1.14); z-index: 8; }
        .const-orb { width: 68px; height: 68px; border-radius: 50%; display: flex; align-items: center; justify-content: center; background-color: #184963; border: 3px solid #C1D8E5; box-shadow: 0 6px 0 #071620; transition: border-color 0.2s ease, background-color 0.2s ease, transform 0.2s ease; }
        .const-orb-dot { width: 18px; height: 18px; border-radius: 50%; background-color: currentColor; box-shadow: 0 0 12px currentColor; }
        .const-node.branch-gd .const-orb { background-color: #164a3d; border-color: #48a986; color: #7ce0b8; }
        .const-node.branch-soft .const-orb { background-color: #163d66; border-color: #6ab4f5; color: #8fd0ff; }
        .const-node.branch-tech .const-orb { background-color: #253646; border-color: #ffffff; color: #ffffff; }
        .const-node.is-core { pointer-events: none; cursor: default; animation: none !important; }
        .const-node.is-core:hover { transform: translate(-50%, -50%) !important; }
        .const-node.is-core .const-orb { width: 92px; height: 92px; border-width: 3.5px; border-color: #C1D8E5; background-color: #2b8a78; color: #ffffff; box-shadow: 0 6px 0 #071620; }
        .const-node.is-core .const-orb-dot { width: 24px; height: 24px; box-shadow: none; }
        .const-node.is-selected .const-orb, .const-node:hover .const-orb { border-color: #ffffff; transform: scale(1.06); }
        @keyframes constFloat { 0%, 100% { margin-top: 0px; } 50% { margin-top: -5px; } }
        .const-node { animation: constFloat 4.8s ease-in-out infinite; }
        .const-node:nth-child(2n) { animation-delay: -1.6s; }
        .const-node:nth-child(3n) { animation-delay: -3.1s; }
        .const-node:hover, .const-node.is-selected { animation-play-state: paused; }
        .const-label { font-family: 'Oswald', sans-serif; font-size: 1.12rem; font-weight: 600; letter-spacing: 0.05em; color: #f2f8fc; white-space: nowrap; }
        .const-controls { position: absolute; left: 16px; bottom: 16px; display: flex; gap: 8px; z-index: 15; }
        .const-ctrl-btn { width: 38px; height: 38px; border-radius: 6px; border: 2px solid #C1D8E5; background-color: #184963; color: #ffffff; font-size: 1.1rem; font-weight: 700; cursor: pointer; box-shadow: 3px 3px 0 #071620; transition: background-color 0.2s ease, border-color 0.2s ease; }
        .const-ctrl-btn:hover { background-color: #2b8a78; border-color: #ffffff; }
        .lol-side-panel { position: absolute; top: 0; right: 0; bottom: 0; width: min(380px, 92%); background-color: #0e2b3d; border-left: 4px solid #C1D8E5; box-shadow: -12px 0 32px rgba(7, 19, 32, 0.55); padding: 56px 28px 24px; display: flex; flex-direction: column; gap: 18px; z-index: 25; transform: translateX(100%); transition: transform 0.38s cubic-bezier(0.22, 1, 0.36, 1); overflow-y: auto; }
        .lol-side-panel .skills-inner-back { position: static !important; align-self: flex-start; }
        .lol-panel-footer { margin-top: auto; padding-top: 16px; border-top: 2px solid #1f5c7a; display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
        .lol-btn-close-panel { display: inline-flex; align-items: center; gap: 8px; background-color: #184963; color: #ffffff; border: 2px solid #C1D8E5; border-radius: 4px; padding: 8px 14px; font-family: 'Oswald', sans-serif; font-size: 0.88rem; letter-spacing: 0.06em; text-transform: uppercase; cursor: pointer; transition: all 0.2s ease; }
        .lol-btn-close-panel:hover { background-color: #2b8a78; border-color: #ffffff; }
        .lol-btn-exit-tree { display: inline-flex; align-items: center; gap: 8px; background-color: #2b8a78; color: #ffffff; border: 2px solid #9cdcc0; border-radius: 4px; padding: 8px 14px; font-family: 'Oswald', sans-serif; font-size: 0.88rem; letter-spacing: 0.06em; text-transform: uppercase; cursor: pointer; transition: all 0.2s ease; }
        .lol-btn-exit-tree:hover { background-color: #4db19f; color: #0e2b3d; border-color: #ffffff; }
        .lol-side-panel.is-open { transform: translateX(0); }
        .lol-panel-close { position: absolute; top: 16px; right: 16px; width: 32px; height: 32px; border: 2px solid #C1D8E5; border-radius: 4px; background-color: #184963; color: #ffffff; font-size: 0.95rem; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: all 0.2s ease; }
        .lol-panel-close:hover { background-color: #2b8a78; border-color: #ffffff; }
        .lol-panel-header { display: flex; align-items: center; gap: 16px; padding-right: 34px; }
        .lol-panel-emblem { width: 58px; height: 58px; border-radius: 50%; background-color: #1f5c7a; border: 3px solid #C1D8E5; display: flex; align-items: center; justify-content: center; font-size: 1.5rem; flex-shrink: 0; }
        .lol-panel-title { font-family: 'Oswald', sans-serif; font-size: 1.65rem; font-weight: 700; letter-spacing: 0.05em; color: #ffffff; line-height: 1.15; text-transform: uppercase; }
        .lol-panel-sub { font-family: 'Oswald', sans-serif; font-size: 0.85rem; letter-spacing: 0.14em; text-transform: uppercase; color: #9cdcc0; margin-top: 3px; }
        .lol-divider { position: relative; height: 2px; background-color: #1f5c7a; margin: 4px 0; }
        .lol-panel-desc { font-size: 0.98rem; line-height: 1.7; color: #e2f0f5; margin: 0; }

        .timeline-box { position: relative; border-radius: 10px; background-color: #0b2231; border: 3px solid #C1D8E5; box-shadow: 8px 8px 0 rgba(7, 19, 32, 0.5); padding: 68px 28px 34px; }
        .timeline-box .skills-inner-back { position: absolute; top: 16px; left: 16px; }
        .timeline-track-wrap { position: relative; overflow-x: auto; padding: 36px 16px 32px; }
        .timeline-line { position: relative; display: flex; align-items: center; justify-content: space-between; min-width: 740px; gap: 24px; }
        .timeline-line::before { content: ""; position: absolute; left: 20px; right: 20px; top: 50%; height: 3px; background-color: #1f5c7a; transform: translateY(-50%); }
        .timeline-node { position: relative; z-index: 2; display: flex; flex-direction: column; align-items: center; gap: 14px; background: transparent; border: none; color: #C1D8E5; cursor: pointer; min-width: 150px; transition: transform 0.2s ease, color 0.2s ease; }
        .timeline-node:hover, .timeline-node.is-active { color: #ffffff; transform: translateY(-4px); }
        .timeline-dot { width: 22px; height: 22px; border-radius: 50%; background-color: #184963; border: 3px solid #C1D8E5; transition: transform 0.2s ease, background-color 0.2s ease; }
        .timeline-node.is-active .timeline-dot { background-color: #2b8a78; border-color: #ffffff; transform: scale(1.26); }
        .timeline-year { font-family: 'Oswald', sans-serif; font-size: 0.95rem; letter-spacing: 0.12em; color: #9cdcc0; }
        .timeline-name { font-family: 'Oswald', sans-serif; font-size: 1.18rem; text-align: center; }
        .timeline-info-bar { margin-top: 12px; padding: 18px 24px; border-left: 5px solid #2b8a78; background-color: #184963; border-radius: 0 6px 6px 0; }
        .timeline-info-title { font-family: 'Oswald', sans-serif; font-size: 1.35rem; color: #ffffff; margin-bottom: 6px; }
        .timeline-info-text { font-size: 1rem; color: #e2f0f5; line-height: 1.6; }

        .lang-panel-wrap { position: relative; border-radius: 10px; background-color: #0b2231; border: 3px solid #C1D8E5; box-shadow: 8px 8px 0 rgba(7, 19, 32, 0.5); padding: 68px 32px 42px; }
        .lang-panel-wrap .skills-inner-back { position: absolute; top: 16px; left: 16px; }
        .lang-cards-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(245px, 1fr)); gap: 24px; }
        .lang-card { position: relative; overflow: hidden; background-color: #184963; border: 2.5px solid #C1D8E5; border-radius: 8px; display: flex; flex-direction: column; box-shadow: 5px 5px 0 #071620; transition: transform 0.22s ease, border-color 0.2s ease; }
        .lang-card:hover { transform: translateY(-6px); border-color: #9cdcc0; }
        .lang-card-media { position: relative; width: 100%; height: 120px; background-color: #12374c; display: flex; align-items: center; justify-content: center; overflow: hidden; border-bottom: 2.5px solid #C1D8E5; }
        .lang-flag-circle { width: 76px; height: 76px; border-radius: 50%; overflow: hidden; border: 3px solid #ffffff; box-shadow: 0 6px 14px rgba(4, 14, 24, 0.45); display: flex; align-items: center; justify-content: center; background-color: #0e2b3d; transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1); }
        .lang-card:hover .lang-flag-circle { transform: scale(1.08); }
        .lang-flag-circle svg { width: 100%; height: 100%; display: block; }
        .lang-card:hover .lang-card-media img { transform: scale(1.06); }
        .lang-card-body { padding: 18px 20px 22px; display: flex; flex-direction: column; gap: 11px; }
        .lang-bar-fill { height: 100%; border-radius: 999px; background-color: #4db19f; }
        .lang-card-top { display: flex; align-items: center; justify-content: space-between; }
        .lang-code { font-family: 'Oswald', sans-serif; font-size: 1.55rem; font-weight: 700; color: #ffffff; }
        .lang-level-badge { font-family: 'Oswald', sans-serif; font-size: 0.85rem; letter-spacing: 0.08em; color: #0e2b3d; background-color: #C1D8E5; padding: 3px 10px; border-radius: 3px; font-weight: 700; }
        .lang-name { font-family: 'Oswald', sans-serif; font-size: 1.25rem; color: #ffffff; }
        .lang-bar-track { width: 100%; height: 8px; border-radius: 999px; background-color: #0b2231; overflow: hidden; }
        .lang-desc { font-size: 0.94rem; color: #e2f0f5; line-height: 1.55; margin: 0; }

        .cv-open-layout { display: flex; align-items: center; justify-content: center; gap: 48px; flex-wrap: wrap; min-height: 360px; background-color: #0b2231; border: 3px solid #C1D8E5; border-radius: 10px; padding: 36px; box-shadow: 8px 8px 0 rgba(7, 19, 32, 0.5); overflow: visible; }
        .cv-open-portrait-slot { position: relative; width: 280px; height: 280px; flex-shrink: 0; overflow: visible; }
        .cv-open-portrait { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); width: var(--cv-portrait-size, 800px); height: auto; max-width: none; object-fit: contain; display: block; border: none; background: transparent; box-shadow: none; pointer-events: none; z-index: 2; }
        .cv-open-copy { position: relative; z-index: 3; max-width: 500px; display: flex; flex-direction: column; gap: 14px; }
        .cv-open-copy h3 { font-family: 'Oswald', sans-serif; font-size: 2rem; color: #ffffff; margin: 0; }
        .cv-open-copy p { color: #d6eaf4; line-height: 1.65; margin: 0; }
        .cv-open-actions { display: flex; gap: 14px; flex-wrap: wrap; margin-top: 8px; }
        .cv-open-btn { padding: 11px 26px; border-radius: 4px; border: 2.5px solid #C1D8E5; background-color: #2b8a78; color: #ffffff; font-family: 'Oswald', sans-serif; font-size: 1rem; letter-spacing: 0.06em; text-transform: uppercase; text-decoration: none; box-shadow: 4px 4px 0 #071620; transition: transform 0.2s ease, background-color 0.2s ease; }
        .cv-open-btn.secondary { background-color: #184963; color: #ffffff; }
        .cv-open-btn:hover { transform: translateY(-2px); background-color: #4db19f; color: #0e2b3d; border-color: #ffffff; }
        @media (max-width: 860px) {
            .skills-hub-grid { grid-template-columns: 1fr; gap: 24px; }
            .skills-character-col { min-height: 260px; }
            .skills-character-img { max-width: 100%; max-height: none; }
            .constellation-viewport { height: 480px; }
        }
    </style>

    
    <section id="competences" class="skills-open-section">
        <div class="skills-open-inner">
            <div class="skills-open-topbar skills-reveal">
                <h2 class="skills-open-title" data-i18n-sk="title">Compétences</h2>
            </div>

            <div class="skills-open-stage">
                <div class="skills-view is-active" data-skills-view="hub">
                    <div class="skills-hub-grid">
                        <div class="skills-character-col skills-reveal delay-1">
                            <div class="skills-character-halo" aria-hidden="true"></div>
                            <img src="img/image de moi.png" alt="Personnage de Jael Hierso" class="skills-character-img">
                        </div>

                        <div class="skills-hub-menu skills-reveal delay-2" role="menu">
                            <button type="button" class="skills-ghost-btn" data-skills-open="tree" data-i18n-sk="menu_skills">Compétences</button>
                            <button type="button" class="skills-ghost-btn" data-skills-open="formation" data-i18n-sk="menu_formation">Formations</button>
                            <button type="button" class="skills-ghost-btn" data-skills-open="langues" data-i18n-sk="menu_languages">Langues</button>
                            <button type="button" class="skills-ghost-btn" data-skills-open="contact" data-i18n-sk="menu_contact">CV et contact</button>
                        </div>
                    </div>
                </div>

                <div class="skills-view" data-skills-view="tree">
                    <div class="constellation-viewport" id="skillConstViewport">
                        <button type="button" class="skills-inner-back" data-skills-open="hub" data-i18n-sk="back_btn">← Retour</button>
                        <div class="constellation-canvas" id="skillConstCanvas">
                            <svg class="constellation-lines" id="skillConstLines" viewBox="0 0 1120 640"></svg>
                        </div>
                        <div class="const-controls">
                            <button type="button" class="const-ctrl-btn" data-zoom="skill" data-delta="reset" title="Recentrer">↺</button>
                        </div>
                        <aside class="lol-side-panel" id="skillSidePanel" aria-live="polite">
                            <button type="button" class="lol-panel-close" id="closeSkillPanel" aria-label="Fermer">✕</button>
                            <div class="lol-panel-header">
                                <div class="lol-panel-emblem" id="spEmblem"><span class="const-orb-dot"></span></div>
                                <div>
                                    <div class="lol-panel-title" id="spTitle">Compétence</div>
                                    <div class="lol-panel-sub" id="spSub">Détail</div>
                                </div>
                            </div>
                            <div class="lol-divider"></div>
                            <p class="lol-panel-desc" id="spDesc"></p>
                            <div class="lol-panel-footer">
                                <button type="button" class="lol-btn-close-panel" id="closeSkillPanelBottom" data-i18n-sk="close_panel">← Fermer la fiche</button>
                            </div>
                        </aside>
                    </div>
                </div>

                <div class="skills-view" data-skills-view="formation">
                    <div class="timeline-box">
                        <button type="button" class="skills-inner-back" data-skills-open="hub" data-i18n-sk="back_btn">← Retour</button>
                        <div class="timeline-track-wrap">
                            <div class="timeline-line" id="formationLine"></div>
                        </div>
                        <div class="timeline-info-bar" id="formationInfoStrip">
                            <div class="timeline-info-title">Bachelor Game Design — ISART Digital</div>
                            <div class="timeline-info-text">Formation axée sur la conception des règles d'un jeu, de conception de GDD, équilibrage, Level Design, Narration et Expérience du joueur.</div>
                        </div>
                    </div>
                </div>

                <div class="skills-view" data-skills-view="langues">
                    <div class="lang-panel-wrap">
                        <button type="button" class="skills-inner-back" data-skills-open="hub" data-i18n-sk="back_btn">← Retour</button>
                        <div class="lang-cards-grid">
                            <article class="lang-card">
                                <div class="lang-card-media">
                                    <span class="lang-flag-circle" aria-hidden="true">
                                        <svg viewBox="0 0 60 60"><rect x="0" y="0" width="20" height="60" fill="#0055A4"/><rect x="20" y="0" width="20" height="60" fill="#FFFFFF"/><rect x="40" y="0" width="20" height="60" fill="#EF4135"/></svg>
                                    </span>
                                </div>
                                <div class="lang-card-body">
                                    <div class="lang-card-top"><span class="lang-code">FR</span><span class="lang-level-badge" data-i18n-sk="lang_fr_badge">C2</span></div>
                                    <div class="lang-name" data-i18n-sk="lang_fr_name">Français</div>
                                    <div class="lang-bar-track"><div class="lang-bar-fill" style="width: 100%;"></div></div>
                                    <p class="lang-desc" data-i18n-sk="lang_fr_desc">Le français est ma langue natale, j'y suis parfaitement habitué.</p>
                                </div>
                            </article>
                            <article class="lang-card">
                                <div class="lang-card-media">
                                    <span class="lang-flag-circle" aria-hidden="true">
                                        <svg viewBox="0 0 60 60">
                                            <rect width="60" height="60" fill="#012169"/>
                                            <path d="M0,0 L60,60 M60,0 L0,60" stroke="#FFFFFF" stroke-width="10"/>
                                            <path d="M0,0 L60,60 M60,0 L0,60" stroke="#C8102E" stroke-width="5"/>
                                            <path d="M30,0 V60 M0,30 H60" stroke="#FFFFFF" stroke-width="16"/>
                                            <path d="M30,0 V60 M0,30 H60" stroke="#C8102E" stroke-width="9"/>
                                        </svg>
                                    </span>
                                </div>
                                <div class="lang-card-body">
                                    <div class="lang-card-top"><span class="lang-code">EN</span><span class="lang-level-badge" data-i18n-sk="lang_en_badge">C1</span></div>
                                    <div class="lang-name" data-i18n-sk="lang_en_name">Anglais</div>
                                    <div class="lang-bar-track"><div class="lang-bar-fill" style="width: 86%;"></div></div>
                                    <p class="lang-desc" data-i18n-sk="lang_en_desc">Je comprends facilement l'anglais oral comme écrit, cela notamment grâce à la consommation de beaucoup de contenu anglophone.</p>
                                </div>
                            </article>
                            <article class="lang-card">
                                <div class="lang-card-media">
                                    <span class="lang-flag-circle" aria-hidden="true">
                                        <svg viewBox="0 0 60 60"><rect width="60" height="60" fill="#FFFFFF"/><circle cx="30" cy="30" r="16" fill="#BC002D"/></svg>
                                    </span>
                                </div>
                                <div class="lang-card-body">
                                    <div class="lang-card-top"><span class="lang-code">JP</span><span class="lang-level-badge" data-i18n-sk="lang_jp_badge">A2 • JLPT N4</span></div>
                                    <div class="lang-name" data-i18n-sk="lang_jp_name">Japonais</div>
                                    <div class="lang-bar-track"><div class="lang-bar-fill" style="width: 45%;"></div></div>
                                    <p class="lang-desc" data-i18n-sk="lang_jp_desc">J'apprends au mieux cette langue en vue de me rendre au Japon.</p>
                                </div>
                            </article>
                            <article class="lang-card">
                                <div class="lang-card-media">
                                    <span class="lang-flag-circle" aria-hidden="true">
                                        <svg viewBox="0 0 60 60"><rect y="0" width="60" height="20" fill="#000000"/><rect y="20" width="60" height="20" fill="#DD0000"/><rect y="40" width="60" height="20" fill="#FFCE00"/></svg>
                                    </span>
                                </div>
                                <div class="lang-card-body">
                                    <div class="lang-card-top"><span class="lang-code">DE</span><span class="lang-level-badge" data-i18n-sk="lang_de_badge">A1</span></div>
                                    <div class="lang-name" data-i18n-sk="lang_de_name">Allemand</div>
                                    <div class="lang-bar-track"><div class="lang-bar-fill" style="width: 24%;"></div></div>
                                    <p class="lang-desc" data-i18n-sk="lang_de_desc">Ma langue de LV2, j'en conserve encore certaines notions.</p>
                                </div>
                            </article>
                        </div>
                    </div>
                </div>

                <div class="skills-view" data-skills-view="contact">
                    <div style="margin-bottom: 18px;"><button type="button" class="skills-inner-back" data-skills-open="hub" data-i18n-sk="back_btn">← Retour</button></div>
                    <div class="cv-open-layout">
                        <div class="cv-open-portrait-slot"><img src="img/image de moi.png" alt="Portrait de Jael Hierso" class="cv-open-portrait"></div>
                        <div class="cv-open-copy">
                            <h3 data-i18n-sk="cv_title">Besoin de plus d'informations ?</h3>
                            <p data-i18n-sk="cv_desc">Vous pouvez consulter mon CV. Vous pouvez également me contacter directement et je vous répondrai au plus vite.</p>
                            <div class="cv-open-actions">
                                <a id="skills-cv-link" href="documents/CV_Jael_Hierso.pdf" download="CV_Jael_Hierso.pdf" class="cv-open-btn" data-i18n-sk="cv_download">Télécharger le CV</a>
                                <a href="#contact" class="cv-open-btn secondary" data-i18n-sk="cv_contact">Aller sur contact</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

   
    <script>
    (function () {
        const section = document.getElementById('competences');
        if (!section) return;
        const revealObs = new IntersectionObserver((entries) => {
            entries.forEach((entry) => { if (entry.isIntersecting) { section.classList.add('is-inview'); revealObs.unobserve(section); } });
        }, { threshold: 0.16 });
        revealObs.observe(section);

        const views = Array.from(section.querySelectorAll('.skills-view'));
        const labelEl = document.getElementById('skillsViewLabel');
        const VIEW_TITLES = { hub: 'Exploration', tree: 'Arbre de compétences', formation: 'Ligne de parcours', langues: 'Langues', contact: 'CV & Contact' };
        const sidePanel = document.getElementById('skillSidePanel');
        document.getElementById('closeSkillPanel')?.addEventListener('click', () => sidePanel?.classList.remove('is-open'));
        document.getElementById('closeSkillPanelBottom')?.addEventListener('click', () => sidePanel?.classList.remove('is-open'));

        function openView(name) {
            views.forEach((v) => v.classList.toggle('is-active', v.dataset.skillsView === name));
            if (labelEl && VIEW_TITLES[name]) labelEl.textContent = VIEW_TITLES[name];
            if (name !== 'tree') sidePanel?.classList.remove('is-open');
        }
        section.querySelectorAll('[data-skills-open]').forEach((btn) => btn.addEventListener('click', () => openView(btn.dataset.skillsOpen)));

        function buildConstellation(config) {
            const viewport = document.getElementById(config.viewportId);
            const canvas = document.getElementById(config.canvasId);
            const svg = document.getElementById(config.svgId);
            if (!viewport || !canvas || !svg) return null;
            let state = { x: 0, y: 0, scale: 0.9, dragging: false, startX: 0, startY: 0 };
            function applyTransform() { canvas.style.transform = `translate(${state.x}px, ${state.y}px) scale(${state.scale})`; }
            function centerView() {
                const vw = viewport.clientWidth || 960, vh = viewport.clientHeight || 540;
                state.scale = Math.min(1.02, Math.max(0.62, vw / 1120));
                state.x = (vw - 1120 * state.scale) / 2; state.y = (vh - 640 * state.scale) / 2; applyTransform();
            }
            const nodeMap = {}; config.nodes.forEach((n) => { nodeMap[n.id] = n; });
            const lineEls = config.edges.map(([a, b]) => {
                const na = nodeMap[a], nb = nodeMap[b];
                const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
                line.setAttribute('x1', na.x); line.setAttribute('y1', na.y); line.setAttribute('x2', nb.x); line.setAttribute('y2', nb.y);
                line.dataset.a = a; line.dataset.b = b; svg.appendChild(line); return line;
            });
            const nodeEls = [];
            config.nodes.forEach((n) => {
                const btn = document.createElement('button');
                btn.type = 'button'; btn.className = 'const-node' + (n.core ? ' is-core' : '');
                btn.style.left = n.x + 'px'; btn.style.top = n.y + 'px';
                btn.innerHTML = `<span class="const-orb">${n.icon}</span><span class="const-label">${n.label}</span>`;
                btn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    if (n.core) return;
                    nodeEls.forEach((el) => el.classList.remove('is-selected')); btn.classList.add('is-selected');
                    lineEls.forEach((ln) => ln.classList.toggle('is-lit', ln.dataset.a === n.id || ln.dataset.b === n.id));
                    if (sidePanel) {
                        document.getElementById('spEmblem').textContent = n.icon;
                        document.getElementById('spTitle').textContent = n.title || n.label;
                        document.getElementById('spSub').textContent = n.sub || 'Compétence';
                        document.getElementById('spDesc').textContent = n.desc;
                        sidePanel.classList.add('is-open');
                    }
                });
                canvas.appendChild(btn); nodeEls.push(btn);
            });
            viewport.addEventListener('pointerdown', (e) => {
                if (e.target.closest('.const-node') || e.target.closest('.const-ctrl-btn') || e.target.closest('.lol-side-panel') || e.target.closest('.skills-inner-back')) return;
                state.dragging = true; state.startX = e.clientX - state.x; state.startY = e.clientY - state.y;
                viewport.classList.add('is-dragging'); viewport.setPointerCapture(e.pointerId);
            });
            function clampPosition() {
                const vw = viewport.clientWidth || 960, vh = viewport.clientHeight || 540;
                const cw = 1120 * state.scale, ch = 640 * state.scale;
                const pad = 120;
                const minX = Math.min(pad, vw - cw - pad);
                const maxX = Math.max(-pad, pad);
                const minY = Math.min(pad, vh - ch - pad);
                const maxY = Math.max(-pad, pad);
                state.x = Math.min(maxX, Math.max(minX, state.x));
                state.y = Math.min(maxY, Math.max(minY, state.y));
            }
            viewport.addEventListener('pointermove', (e) => {
                if (!state.dragging) return;
                state.x = e.clientX - state.startX;
                state.y = e.clientY - state.startY;
                clampPosition();
                applyTransform();
            });
            viewport.addEventListener('pointerup', () => { state.dragging = false; viewport.classList.remove('is-dragging'); });
            centerView();
            return { zoom(delta) { if (delta === 'reset') return centerView(); } };
        }

        const SKILLS_I18N = {
            fr: {
                title: 'Compétences',
                menu_skills: 'Compétences',
                menu_formation: 'Formations',
                menu_languages: 'Langues',
                menu_contact: 'CV et contact',
                back_btn: '← Retour',
                close_panel: '← Fermer la fiche',
                lang_fr_badge: 'C2', lang_fr_name: 'Français', lang_fr_desc: "Le français est ma langue natale, j'y suis parfaitement habitué.",
                lang_en_badge: 'C1', lang_en_name: 'Anglais', lang_en_desc: "Je comprends facilement l'anglais oral comme écrit, cela notamment grâce à la consommation de beaucoup de contenu anglophone.",
                lang_jp_badge: 'A2 • JLPT N4', lang_jp_name: 'Japonais', lang_jp_desc: "J'apprends au mieux cette langue en vue de me rendre au Japon.",
                lang_de_badge: 'A1', lang_de_name: 'Allemand', lang_de_desc: "Ma langue de LV2, j'en conserve encore certaines notions.",
                cv_title: "Besoin de plus d'informations ?",
                cv_desc: "Vous pouvez consulter mon CV. Vous pouvez également me contacter directement et je vous répondrai au plus vite.",
                cv_download: 'Télécharger le CV',
                cv_contact: 'Aller sur contact',
                formation_year: '2025 – 2027',
                formation_name: 'Bachelor Game Design',
                formation_title: 'Bachelor Game Design — ISART Digital',
                formation_desc: "Formation axée sur la conception des règles d'un jeu, de conception de GDD, équilibrage, Level Design, Narration et Expérience du joueur."
            },
            en: {
                title: 'Skills',
                menu_skills: 'Skills',
                menu_formation: 'Education',
                menu_languages: 'Languages',
                menu_contact: 'Resume & contact',
                back_btn: '← Back',
                close_panel: '← Close panel',
                lang_fr_badge: 'C2', lang_fr_name: 'French', lang_fr_desc: 'French is my native language, I am completely fluent in it.',
                lang_en_badge: 'C1', lang_en_name: 'English', lang_en_desc: 'I easily understand spoken and written English, largely thanks to consuming a lot of English-language content.',
                lang_jp_badge: 'A2 • JLPT N4', lang_jp_name: 'Japanese', lang_jp_desc: 'I am learning this language as best I can with the goal of moving to Japan.',
                lang_de_badge: 'A1', lang_de_name: 'German', lang_de_desc: 'My second foreign language in school; I still retain some basics.',
                cv_title: 'Need more information?',
                cv_desc: 'You can view my resume. You can also contact me directly and I will get back to you as soon as possible.',
                cv_download: 'Download Resume',
                cv_contact: 'Go to contact',
                formation_year: '2025 – 2027',
                formation_name: 'Bachelor Game Design',
                formation_title: 'Bachelor Game Design — ISART Digital',
                formation_desc: 'Program focused on game rules design, GDD writing, balancing, Level Design, Narrative and Player Experience.'
            }
        };

        const TREE_NODES_I18N = {
            fr: {
                core: { label: '', title: '', sub: '', desc: '' },
                gd: { label: 'Game Design', title: 'Game Design', sub: 'Hard Skill', desc: "Le cursus Game Design d'ISART Digital m'a appris à réaliser des boucles de gameplay, des GDD ou encore de l'équilibrage." },
                qa: { label: 'QA Testing', title: 'QA Testing', sub: 'Hard Skill', desc: "Je suis capable de chercher les bugs potentiels et d'expliquer constructivement les problèmes, tout en proposant des pistes de solution." },
                nar: { label: 'Narrative Design', title: 'Narrative Design', sub: 'Hard Skill', desc: "Intéressé par le Worldbuilding, j'écris des histoires et je regarde de nombreuses œuvres." },
                ui: { label: 'UI / UX', title: 'UI / UX', sub: 'Hard Skill', desc: "Domaine auquel je m'intéresse particulièrement, j'ai tendance à réaliser de belles interfaces claires, ainsi que des menus affordants." },
                team: { label: "Travail d'équipe", title: "Travail d'équipe", sub: 'Soft Skill', desc: "Je suis ouvert à la collaboration amicale comme professionnelle, je fais du mieux que je peux pour m'investir dans les projets et être le plus actif et efficace possible." },
                fiab: { label: 'Fiabilité', title: 'Fiabilité', sub: 'Soft Skill', desc: "Je suis quelqu'un d'organisé et d'autonome qui prend au sérieux les tâches que l'on me confie." },
                com: { label: 'Communication', title: 'Communication', sub: 'Soft Skill', desc: "J'essaie d'être le plus clair et objectif possible lorsque j'exprime une opinion ou un désaccord, tout en gardant évidemment une certaine bienveillance et constructivité." },
                poly: { label: 'Polyvalence', title: 'Polyvalence', sub: 'Soft Skill', desc: "Je peux toucher un peu à tout dans un projet : conceptualiser les règles et les documents, faire de l'équilibrage, gérer l'UI ou encore faire du QA Testing." },
                unity: { label: 'Unity', title: 'Unity', sub: 'Hard Skill', desc: "Je le maîtrise assez bien, j'ai une assez bonne connaissance du visual scripting, ce qui me permet de créer des prototypes simples ou même des projets plus concrets." },
                gitlab: { label: 'GitLab', title: 'GitLab', sub: 'Hard Skill', desc: "Ce logiciel est très important pour travailler ensemble de la manière la plus efficace possible." },
                sheets: { label: 'Google Sheets / Excel', title: 'Google Sheets / Excel', sub: 'Hard Skill', desc: "J'ai commencé à l'utiliser dans le cadre scolaire. Désormais, je l'utilise aussi pour mes projets personnels, ce qui inclut des suivis de projets et des tableaux." }
            },
            en: {
                core: { label: '', title: '', sub: '', desc: '' },
                gd: { label: 'Game Design', title: 'Game Design', sub: 'Hard Skill', desc: 'The Game Design program at ISART Digital taught me how to craft core loops, GDDs and game balancing.' },
                qa: { label: 'QA Testing', title: 'QA Testing', sub: 'Hard Skill', desc: 'I can hunt for potential bugs and explain issues constructively while suggesting possible solutions.' },
                nar: { label: 'Narrative Design', title: 'Narrative Design', sub: 'Hard Skill', desc: 'Interested in Worldbuilding, I write stories and explore many creative works.' },
                ui: { label: 'UI / UX', title: 'UI / UX', sub: 'Hard Skill', desc: 'A field I am particularly passionate about; I tend to design clean, clear interfaces and intuitive menus.' },
                team: { label: 'Teamwork', title: 'Teamwork', sub: 'Soft Skill', desc: 'Open to both friendly and professional collaboration, I do my best to invest in projects and stay active and effective.' },
                fiab: { label: 'Reliability', title: 'Reliability', sub: 'Soft Skill', desc: 'I am organized and autonomous, taking the tasks entrusted to me seriously.' },
                com: { label: 'Communication', title: 'Communication', sub: 'Soft Skill', desc: 'I aim to be as clear and objective as possible when sharing opinions or disagreements, while staying kind and constructive.' },
                poly: { label: 'Versatility', title: 'Versatility', sub: 'Soft Skill', desc: 'I can contribute across multiple areas: conceptualizing rules and docs, balancing, UI or QA Testing.' },
                unity: { label: 'Unity', title: 'Unity', sub: 'Hard Skill', desc: 'I have a solid grasp of Unity and visual scripting, allowing me to build simple prototypes or more concrete projects.' },
                gitlab: { label: 'GitLab', title: 'GitLab', sub: 'Hard Skill', desc: 'This tool is essential for working together as efficiently as possible.' },
                sheets: { label: 'Google Sheets / Excel', title: 'Google Sheets / Excel', sub: 'Hard Skill', desc: 'I started using it at school and now also use it for personal projects, including project tracking and tables.' }
            }
        };

        let activeSkillLang = document.documentElement.lang === 'en' ? 'en' : 'fr';
        let selectedSkillId = null;
        const skillNodeRefs = {};

        const skillTree = buildConstellation({
            viewportId: 'skillConstViewport', canvasId: 'skillConstCanvas', svgId: 'skillConstLines',
            nodes: [
                { id: 'core', x: 560, y: 320, icon: '', label: '', core: true },
                { id: 'gd', x: 345, y: 215, icon: '<span class="const-orb-dot"></span>', label: 'Game Design' },
                { id: 'qa', x: 195, y: 120, icon: '<span class="const-orb-dot"></span>', label: 'QA Testing' },
                { id: 'nar', x: 185, y: 315, icon: '<span class="const-orb-dot"></span>', label: 'Narrative Design' },
                { id: 'ui', x: 315, y: 440, icon: '<span class="const-orb-dot"></span>', label: 'UI / UX' },
                { id: 'team', x: 775, y: 195, icon: '<span class="const-orb-dot"></span>', label: "Travail d'équipe" },
                { id: 'fiab', x: 935, y: 125, icon: '<span class="const-orb-dot"></span>', label: 'Fiabilité' },
                { id: 'com', x: 945, y: 270, icon: '<span class="const-orb-dot"></span>', label: 'Communication' },
                { id: 'poly', x: 805, y: 340, icon: '<span class="const-orb-dot"></span>', label: 'Polyvalence' },
                { id: 'unity', x: 690, y: 470, icon: '<span class="const-orb-dot"></span>', label: 'Unity' },
                { id: 'gitlab', x: 865, y: 465, icon: '<span class="const-orb-dot"></span>', label: 'GitLab' },
                { id: 'sheets', x: 970, y: 550, icon: '<span class="const-orb-dot"></span>', label: 'Google Sheets / Excel' }
            ],
            edges: [
                ['core', 'gd'], ['core', 'team'], ['core', 'unity'],
                ['gd', 'qa'], ['gd', 'nar'], ['gd', 'ui'],
                ['team', 'fiab'], ['team', 'com'], ['team', 'poly'],
                ['unity', 'gitlab'], ['gitlab', 'sheets']
            ]
        });

        const canvasEl = document.getElementById('skillConstCanvas');
        if (canvasEl) {
            const idsOrder = ['core', 'gd', 'qa', 'nar', 'ui', 'team', 'fiab', 'com', 'poly', 'unity', 'gitlab', 'sheets'];
            const branchMap = {
                core: 'is-core',
                gd: 'branch-gd', qa: 'branch-gd', nar: 'branch-gd', ui: 'branch-gd',
                team: 'branch-soft', fiab: 'branch-soft', com: 'branch-soft', poly: 'branch-soft',
                unity: 'branch-tech', gitlab: 'branch-tech', sheets: 'branch-tech'
            };
            const btns = Array.from(canvasEl.querySelectorAll('.const-node'));
            btns.forEach((btn, idx) => {
                const id = idsOrder[idx];
                if (!id) return;
                btn.classList.add(branchMap[id]);
                skillNodeRefs[id] = btn;
                if (id === 'core') return;
                btn.addEventListener('click', () => {
                    selectedSkillId = id;
                    const info = (TREE_NODES_I18N[activeSkillLang] && TREE_NODES_I18N[activeSkillLang][id]) || null;
                    if (sidePanel && info) {
                        document.getElementById('spEmblem').innerHTML = '<span class="const-orb-dot"></span>';
                        document.getElementById('spTitle').textContent = info.title;
                        document.getElementById('spSub').textContent = info.sub;
                        document.getElementById('spDesc').textContent = info.desc;
                        sidePanel.classList.add('is-open');
                    }
                });
            });
        }

        section.querySelectorAll('[data-zoom="skill"]').forEach((btn) => btn.addEventListener('click', () => { if (skillTree) skillTree.zoom(btn.dataset.delta); }));

        const lineEl = document.getElementById('formationLine'), fStrip = document.getElementById('formationInfoStrip');
        function renderFormation(lang) {
            const d = SKILLS_I18N[lang] || SKILLS_I18N.fr;
            if (lineEl) {
                lineEl.innerHTML = '';
                const b = document.createElement('button');
                b.type = 'button';
                b.className = 'timeline-node is-active';
                b.innerHTML = `<span class="timeline-year">${d.formation_year}</span><span class="timeline-dot"></span><span class="timeline-name">${d.formation_name}</span>`;
                b.addEventListener('click', () => {
                    if (fStrip) fStrip.innerHTML = `<div class="timeline-info-title">${d.formation_title}</div><div class="timeline-info-text">${d.formation_desc}</div>`;
                });
                lineEl.appendChild(b);
            }
            if (fStrip) {
                fStrip.innerHTML = `<div class="timeline-info-title">${d.formation_title}</div><div class="timeline-info-text">${d.formation_desc}</div>`;
            }
        }

        function applySkillsLanguage(lang) {
            activeSkillLang = lang === 'en' ? 'en' : 'fr';
            const dict = SKILLS_I18N[activeSkillLang];
            section.querySelectorAll('[data-i18n-sk]').forEach((el) => {
                const key = el.dataset.i18nSk;
                if (dict[key]) el.textContent = dict[key];
            });
            const cvLink = document.getElementById('skills-cv-link');
            if (cvLink) {
                cvLink.href = activeSkillLang === 'en' ? 'documents/CV_Jael_Hierso_EN.pdf' : 'documents/CV_Jael_Hierso.pdf';
                cvLink.setAttribute('download', activeSkillLang === 'en' ? 'CV_Jael_Hierso_EN.pdf' : 'CV_Jael_Hierso.pdf');
            }
            const nodesDict = TREE_NODES_I18N[activeSkillLang];
            Object.keys(nodesDict).forEach((id) => {
                const btn = skillNodeRefs[id];
                if (btn) {
                    const lbl = btn.querySelector('.const-label');
                    if (lbl) lbl.textContent = nodesDict[id].label;
                }
            });
            if (selectedSkillId && sidePanel && sidePanel.classList.contains('is-open')) {
                const info = nodesDict[selectedSkillId];
                if (info) {
                    document.getElementById('spTitle').textContent = info.title;
                    document.getElementById('spSub').textContent = info.sub;
                    document.getElementById('spDesc').textContent = info.desc;
                }
            }
            renderFormation(activeSkillLang);
        }

        const prevSkillsSetLang = window.setLanguage;
        if (typeof prevSkillsSetLang === 'function') {
            window.setLanguage = function (lang) {
                prevSkillsSetLang(lang);
                applySkillsLanguage(lang);
            };
        }

        applySkillsLanguage(activeSkillLang);
    })();
    </script>


    <style>
        .about-section {
            --section-shift-x: var(--about-shift-x);
            --section-shift-y: var(--about-shift-y);
            background:
                linear-gradient(180deg, rgba(16, 44, 62, 0.96) 0%, rgba(12, 48, 62, 0.97) 100%),
                url('https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
            color: #f2f8fc;
            border-bottom: 4px solid #C1D8E5;
        }

        .about-intro {
            color: #eaf5f9;
            font-size: 1.14rem;
            font-weight: 500;
            max-width: 920px;
            line-height: 1.72;
            margin-bottom: 26px;
        }

        /* Barre / Header au-dessus de l'aquarium (style Nintendo Wii) */
        .aquarium-shell {
            background-color: #eef6fa;
            border: 4px solid #ffffff;
            border-radius: 24px;
            padding: 14px;
            box-shadow:
                0 12px 0 rgba(7, 22, 36, 0.42),
                0 22px 44px rgba(4, 14, 26, 0.45);
        }

        .aquarium-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            flex-wrap: wrap;
            background-color: #ffffff;
            border: 2.5px solid #c9e1ec;
            border-radius: 18px;
            padding: 12px 18px;
            margin-bottom: 12px;
            box-shadow: inset 0 -3px 0 #dfeef5;
        }

        .aquarium-header-left {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .fishing-score-pill {
            font-family: 'Fredoka', 'Nunito', sans-serif;
            font-size: 0.96rem;
            font-weight: 700;
            color: #ffffff;
            background-color: #2e8b6b;
            border: 2.5px solid #1e624b;
            padding: 7px 16px;
            border-radius: 999px;
            box-shadow: 0 3px 0 #1e624b;
            white-space: nowrap;
        }

        .aquarium-hint {
            font-family: 'Nunito', sans-serif;
            font-size: 0.88rem;
            font-weight: 700;
            color: #3c5a73;
        }

        .caught-collection-bar {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .caught-slot {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 5px 12px 5px 8px;
            border-radius: 999px;
            border: 2px solid #c5dce6;
            background-color: #f0f6f9;
            color: #6b889e;
            font-family: 'Fredoka', sans-serif;
            font-size: 0.82rem;
            font-weight: 600;
            cursor: default;
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease;
        }

        .caught-slot svg {
            width: 24px;
            height: 15px;
            flex-shrink: 0;
            opacity: 0.4;
            filter: grayscale(1);
        }

        .caught-slot.is-unlocked {
            background-color: #e3f4ed;
            border-color: #2e8b6b;
            color: #10324a;
            cursor: pointer;
            box-shadow: 0 3px 0 #9cdcc0;
            animation: wiiPop 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .caught-slot.is-unlocked svg {
            opacity: 1;
            filter: none;
        }

        .caught-slot.is-unlocked:hover {
            transform: translateY(-2px) scale(1.04);
            background-color: #ffffff;
        }

        @keyframes wiiPop {
            0% { transform: scale(0.72); }
            65% { transform: scale(1.12); }
            100% { transform: scale(1); }
        }

        /* Bassin aquarium */
        .aquarium-pond {
            position: relative;
            width: 100%;
            height: 440px;
            border-radius: 18px;
            overflow: hidden;
            border: 3px solid #6ec2d8;
            box-shadow:
                inset 0 18px 36px rgba(10, 40, 62, 0.35),
                inset 0 -18px 28px rgba(7, 28, 44, 0.42);
            background-color: #165e80;
            background-image:
                radial-gradient(circle at 18% 22%, rgba(162, 224, 240, 0.22), transparent 36%),
                radial-gradient(circle at 82% 72%, rgba(99, 197, 161, 0.2), transparent 40%),
                linear-gradient(180deg, rgba(46, 138, 173, 0.62) 0%, rgba(18, 74, 108, 0.86) 58%, rgba(10, 42, 66, 0.96) 100%);
            cursor: pointer;
            user-select: none;
        }

        .aquarium-surface {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 30px;
            background-color: rgba(212, 244, 252, 0.22);
            border-bottom: 2px dashed rgba(255, 255, 255, 0.22);
            pointer-events: none;
            z-index: 3;
        }

        .aquarium-seabed {
            position: absolute;
            left: 0;
            right: 0;
            bottom: 0;
            height: 28px;
            background-color: rgba(219, 198, 148, 0.24);
            border-top: 2px solid rgba(255, 240, 196, 0.2);
            pointer-events: none;
            z-index: 2;
        }

        .water-bubble {
            position: absolute;
            bottom: -24px;
            border-radius: 50%;
            border: 1.5px solid rgba(226, 248, 255, 0.62);
            background-color: rgba(226, 248, 255, 0.16);
            pointer-events: none;
            animation: bubbleRise linear infinite;
            z-index: 1;
        }

        @keyframes bubbleRise {
            0% { transform: translateY(0) translateX(0); opacity: 0; }
            15% { opacity: 0.78; }
            85% { opacity: 0.55; }
            100% { transform: translateY(-480px) translateX(16px); opacity: 0; }
        }

        /* Poissons SVG (sans texte !) */
        .fish-entity {
            position: absolute;
            width: 86px;
            height: 52px;
            padding: 0;
            margin: 0;
            border: none;
            background: transparent;
            cursor: pointer;
            z-index: 5;
            display: flex;
            align-items: center;
            justify-content: center;
            will-change: left, top, transform;
            filter: drop-shadow(0 6px 8px rgba(4, 18, 30, 0.34));
            transition: filter 0.2s ease;
        }

        .fish-entity:hover {
            z-index: 9;
            filter: drop-shadow(0 0 12px rgba(255, 255, 255, 0.75)) drop-shadow(0 8px 12px rgba(4, 18, 30, 0.42));
        }

        .fish-entity svg {
            width: 100%;
            height: 100%;
            overflow: visible;
            display: block;
        }

        .fish-tail {
            transform-origin: 24px 26px;
            animation: tailWag 0.55s ease-in-out infinite alternate;
        }

        @keyframes tailWag {
            0% { transform: rotate(-10deg); }
            100% { transform: rotate(10deg); }
        }

        .fish-entity.is-fact .fish-glint {
            animation: factGlint 1.8s ease-in-out infinite;
        }

        @keyframes factGlint {
            0%, 100% { opacity: 0.35; transform: scale(0.8); }
            50% { opacity: 1; transform: scale(1.2); }
        }

        .fish-entity.is-caught-already {
            opacity: 0.55;
        }

        .fish-entity.is-fishing-up {
            transition: top 0.44s cubic-bezier(0.22, 1.35, 0.36, 1), opacity 0.44s ease !important;
            top: -80px !important;
            opacity: 0;
            pointer-events: none;
        }

        /* VFX : Ondes de clic, éclaboussures & texte flottant */
        .water-ripple {
            position: absolute;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            border: 3px solid rgba(255, 255, 255, 0.8);
            transform: translate(-50%, -50%) scale(0.4);
            pointer-events: none;
            z-index: 12;
            animation: rippleExpand 0.7s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes rippleExpand {
            0% { opacity: 0.9; transform: translate(-50%, -50%) scale(0.4); }
            100% { opacity: 0; transform: translate(-50%, -50%) scale(4.2); }
        }

        .splash-particle {
            position: absolute;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background-color: #ffffff;
            pointer-events: none;
            z-index: 14;
            animation: splashFly 0.58s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes splashFly {
            0% { opacity: 1; transform: translate(-50%, -50%) scale(1); }
            100% { opacity: 0; transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(0.25); }
        }

        .floating-feedback {
            position: absolute;
            transform: translate(-50%, -50%);
            font-family: 'Fredoka', sans-serif;
            font-size: 0.98rem;
            font-weight: 700;
            padding: 5px 14px;
            border-radius: 999px;
            background-color: #ffffff;
            color: #10324a;
            border: 2.5px solid #2e8b6b;
            box-shadow: 0 4px 0 rgba(7, 22, 36, 0.25);
            pointer-events: none;
            z-index: 16;
            white-space: nowrap;
            animation: floatUpFade 0.95s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        .floating-feedback.is-decoy {
            border-color: #d97a46;
            color: #8c3d19;
        }

        @keyframes floatUpFade {
            0% { opacity: 0; transform: translate(-50%, -10%) scale(0.8); }
            25% { opacity: 1; transform: translate(-50%, -60%) scale(1.06); }
            100% { opacity: 0; transform: translate(-50%, -140%) scale(0.95); }
        }

        /* Modale À propos */
        .about-modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(5, 14, 24, 0.84);
            backdrop-filter: blur(8px);
            z-index: 2100;
            display: none;
            justify-content: center;
            align-items: center;
            padding: 24px;
        }

        .about-modal-overlay.active { display: flex; }

        .about-modal-box {
            background-color: #ffffff;
            color: #102438;
            border: 4px solid #2e8b6b;
            box-shadow: 0 12px 0 #1e624b, 0 24px 48px rgba(0, 0, 0, 0.55);
            border-radius: 24px;
            width: 92vw;
            max-width: 720px;
            max-height: 88vh;
            overflow-y: auto;
            padding: 32px 36px;
            position: relative;
            animation: wiiPop 0.32s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .about-modal-image {
            width: 100%;
            height: 250px;
            object-fit: cover;
            border-radius: 16px;
            margin: 16px 0 18px 0;
            border: 3px solid #c9e1ec;
            display: block;
        }

        .about-modal-title {
            font-family: 'Fredoka', Cambria, Georgia, serif;
            font-size: 1.85rem;
            color: #0f2942;
            padding-right: 44px;
        }

        .about-modal-badge {
            display: inline-block;
            margin-top: 8px;
            padding: 5px 14px;
            border-radius: 999px;
            background-color: #2e8b6b;
            color: #ffffff;
            font-family: 'Fredoka', sans-serif;
            font-size: 0.84rem;
            font-weight: 600;
        }

        .about-modal-text {
            font-size: 1.02rem;
            color: #2c4a62;
            line-height: 1.72;
        }

        .project-modal-close {
            position: absolute;
            top: 20px;
            right: 22px;
            width: 38px;
            height: 38px;
            border-radius: 50%;
            background-color: #eef6fa;
            border: 2.5px solid #1d4e78;
            color: #0f2942;
            font-size: 1.15rem;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        .project-modal-close:hover {
            background-color: #1d4e78;
            color: #ffffff;
            transform: scale(1.06);
        }

        .project-modal-footer {
            display: flex;
            justify-content: flex-end;
            margin-top: 20px;
            padding-top: 16px;
            border-top: 2px dashed #d3e5ee;
        }

        .project-close-btn {
            background-color: #2e8b6b;
            color: #ffffff;
            border: 2.5px solid #1e624b;
            padding: 10px 26px;
            border-radius: 999px;
            font-family: 'Fredoka', sans-serif;
            font-size: 0.98rem;
            font-weight: 600;
            cursor: pointer;
            box-shadow: 0 4px 0 #1e624b;
            transition: transform 0.2s ease;
        }

        .project-close-btn:hover {
            transform: translateY(-2px);
        }
    </style>
    
    <section id="apropos" class="section-container about-section">
        <div class="section-inner">
            <h2 class="section-heading-dark"><span data-i18n-ac="about_title">À propos de moi</span></h2>
            <p class="about-intro" data-i18n-ac="about_intro">
                Il fut un temps où j’étais seulement intéressé par le Game Design. Désormais, j’ai découvert et me suis ouvert à de nombreux domaines, notamment l’UI/UX Design, le Narrative Design et le Worldbuilding. Je cherche à développer les compétences nécessaires pour trouver une voie dans les médias créatifs, et j’envisage de vivre au Japon.
            </p>

            <div class="aquarium-shell">
                <div class="aquarium-header">
                    <div class="aquarium-header-left">
                        <span id="fishing-score" class="fishing-score-pill">Pêchés : 0 / 7</span>
                        <span class="aquarium-hint" data-i18n-ac="aquarium_hint">Clique sur un poisson pour voir ce qu'il cache !</span>
                    </div>
                    <div id="caught-collection-bar" class="caught-collection-bar" aria-label="Collection de faits pêchés"></div>
                </div>

                <div id="aquarium-pond" class="aquarium-pond">
                    <div class="aquarium-surface"></div>
                    <div class="aquarium-seabed"></div>
                </div>
            </div>
        </div>
    </section>

    <div id="about-fish-modal" class="about-modal-overlay" onclick="handleAboutModalBackdrop(event)">
        <div class="about-modal-box">
            <button type="button" class="project-modal-close" onclick="closeAboutModal()" aria-label="Fermer">✕</button>
            <h3 id="about-modal-title" class="about-modal-title">Titre</h3>
            <span id="about-modal-badge" class="about-modal-badge" data-i18n-ac="modal_badge">Sorti de l'eau !</span>
            <img id="about-modal-img" class="about-modal-image" src="" alt="">
            <p id="about-modal-text" class="about-modal-text"></p>
            <div class="project-modal-footer">
                <button type="button" class="project-close-btn" onclick="closeAboutModal()"><span data-i18n-ac="modal_close">Remettre à l'eau</span></button>
            </div>
        </div>
    </div>



   
    <style>
      
        .contact-section {
            --section-shift-x: var(--contact-shift-x);
            --section-shift-y: var(--contact-shift-y);
            padding-top: 28px;
            padding-left: 0;
            padding-right: 0;
            padding-bottom: 84px;
            min-height: calc(100vh - 92px);
            scroll-margin-top: 92px;
            background-color: #1b5c58;
            background-image:
                linear-gradient(135deg, rgba(14, 43, 61, 0.92) 0%, rgba(24, 73, 99, 0.88) 55%, rgba(36, 114, 108, 0.90) 100%),
                url('https://dynamic-media-cdn.tripadvisor.com/media/photo-o/10/15/75/87/caption.jpg?w=900&h=-1&s=1');
            background-position: center;
            background-size: cover;
            background-repeat: no-repeat;
            color: #ffffff;
        }

        .contact-section .section-inner {
            max-width: none;
            width: 100%;
        }

        .contact-section .contact-title-wrap,
        .contact-section .contact-subtitle,
        .contact-section .contact-list {
            padding-left: 6%;
            padding-right: 6%;
        }

        .contact-title {
            display: inline-flex;
            align-items: center;
            font-family: Cambria, 'Oswald', Georgia, serif;
            font-size: 3rem;
            font-weight: 800;
            color: #ffffff;
            background: #184963;
            border: 7.5px solid rgb(193, 216, 229);
            padding: 8px 30px;
            transform: skewX(-16deg);
            border-radius: 4px;
            box-shadow: 7px 7px 0 rgba(8, 22, 36, 0.55);
            margin: 14px auto 20px auto;
        }

        .contact-title span {
            display: inline-block;
            transform: skewX(16deg);
        }

        .contact-title-wrap { text-align: center; }

        .contact-subtitle {
            text-align: center;
            color: #e2f3f5;
            font-size: 1.2rem;
            font-weight: 500;
            max-width: 1220px;
            margin: 0 auto 22px auto;
            line-height: 1.68;
        }

        /* Nouveau bandeau Stage inspiré de l'image fournie */
        .stage-callout-banner {
            width: 100%;
            max-width: none;
            margin: 0 0 24px 0;
            display: grid;
            grid-template-columns: minmax(280px, 340px) 1fr;
            background-color: #0b2231;
            border-top: 4px solid #C1D8E5;
            border-bottom: 4px solid #C1D8E5;
            border-left: none;
            border-right: none;
            border-radius: 0;
            overflow: hidden;
            box-shadow: 0 10px 24px rgba(8, 22, 36, 0.42);
        }

        .stage-callout-left {
            position: relative;
            background-color: #184963;
            padding: 22px 26px 22px 20px;
            display: flex;
            align-items: center;
            gap: 14px;
            border-right: 4px solid #C1D8E5;
        }

        .stage-exclamation-wrap {
            width: 58px;
            height: 76px;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: alertBounce 2.2s ease-in-out infinite;
        }

        @keyframes alertBounce {
            0%, 100% { transform: rotate(-4deg) scale(1); }
            50% { transform: rotate(4deg) scale(1.07); }
        }

        .stage-callout-heading {
            font-family: 'Oswald', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            line-height: 1.15;
            color: #ffffff;
            text-transform: uppercase;
            letter-spacing: 0.4px;
        }

        .stage-callout-right {
            display: flex;
            flex-direction: column;
            justify-content: center;
            background-color: #f4f8fb;
        }

        .stage-callout-pill-row {
            background-color: #1f5c7a;
            color: #ffffff;
            padding: 9px 26px;
            font-family: 'Oswald', sans-serif;
            font-size: 1.02rem;
            font-weight: 600;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            border-bottom: 3px solid #C1D8E5;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .stage-callout-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background-color: #2b8a78;
            flex-shrink: 0;
        }

        .stage-callout-body {
            padding: 18px 26px;
            font-family: 'Nunito', 'Poppins', sans-serif;
            font-size: 1.06rem;
            font-weight: 700;
            line-height: 1.58;
            color: #0e2b3d;
        }

        .contact-list { max-width: 780px; margin: 0 auto; }

        .contact-row {
            background: rgba(244, 250, 252, 0.98);
            border-radius: 10px;
            padding: 16px 26px;
            margin-bottom: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
            border: 3px solid var(--blue-primary);
            border-left: 8px solid #2b8a78;
            box-shadow: 7px 7px 0 rgba(8, 22, 36, 0.38);
            transition: transform 0.22s ease;
        }

        .contact-row:hover { transform: translateX(5px); }

        .contact-label {
            font-family: 'Oswald', sans-serif;
            font-weight: 700;
            font-size: 1.25rem;
            letter-spacing: 0.4px;
            color: var(--blue-primary);
        }

        .contact-value {
            font-size: 0.96rem;
            color: var(--text-dark);
            font-weight: 600;
        }

        .contact-btn {
            background-color: var(--blue-primary);
            color: #ffffff;
            padding: 9px 22px;
            border-radius: 6px;
            text-decoration: none;
            font-family: 'Oswald', sans-serif;
            font-weight: 600;
            letter-spacing: 0.4px;
            border: 2.5px solid var(--green-primary);
            transform: skewX(-12deg);
            box-shadow: 4px 4px 0 rgba(8, 22, 36, 0.35);
            cursor: pointer;
            transition: all 0.2s ease;
            display: inline-block;
        }

        .contact-btn span {
            display: inline-block;
            transform: skewX(12deg);
        }

        .contact-btn:hover {
            background-color: var(--green-primary);
            transform: skewX(-12deg) translateY(-2px);
        }

        @media (max-width: 820px) {
            .stage-callout-banner {
                grid-template-columns: 1fr;
            }
            .stage-callout-left {
                border-right: none;
                border-bottom: 4px solid #0f2942;
                justify-content: center;
            }
            .aquarium-pond {
                height: 360px;
            }
        }
    </style>
    
    <section id="contact" class="section-container contact-section">
        <div class="section-inner">
            <div class="contact-title-wrap">
                <h2 class="contact-title"><span data-i18n-ac="contact_title">Contact</span></h2>
            </div>
            <p class="contact-subtitle" data-i18n-ac="contact_subtitle">
                Je suis actuellement en recherche d'un stage dans la conception de jeu vidéo et je suis ouvert à toute opportunité. Pour plus d'informations, n'hésitez pas à me contacter. Passez une belle journée et merci d'avoir visité mon portfolio !
            </p>

            <div class="stage-callout-banner">
                <div class="stage-callout-left">
                    <div class="stage-exclamation-wrap" aria-hidden="true">
                        <svg viewBox="0 0 64 88" width="56" height="76">
                            <path d="M19 8 L45 11 L38 56 L22 55 Z" fill="#4db19f" stroke="#0e2b3d" stroke-width="5" stroke-linejoin="round"/>
                            <circle cx="29" cy="73" r="9.5" fill="#4db19f" stroke="#0e2b3d" stroke-width="5"/>
                            <line x1="6" y1="22" x2="14" y2="25" stroke="#0f2942" stroke-width="4" stroke-linecap="round"/>
                            <line x1="4" y1="38" x2="13" y2="38" stroke="#0f2942" stroke-width="4" stroke-linecap="round"/>
                            <line x1="58" y1="24" x2="50" y2="27" stroke="#0f2942" stroke-width="4" stroke-linecap="round"/>
                            <line x1="60" y1="41" x2="51" y2="40" stroke="#0f2942" stroke-width="4" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div class="stage-callout-heading" data-i18n-ac="stage_heading">Recherche<br>de stage</div>
                </div>
                <div class="stage-callout-right">
                    <div class="stage-callout-pill-row">
                        <span class="stage-callout-dot" aria-hidden="true"></span>
                        <span data-i18n-ac="stage_duration">Autour de 2 mois de préférence</span>
                    </div>
                    <div class="stage-callout-body" data-i18n-ac="stage_body">
                        Je cherche un stage entre mai et août 2027 dans les domaines suivants : Game Design, Narrative Design, UI/UX Design, QA Testing. Si vous pouvez me prendre, n’hésitez pas à me contacter.
                    </div>
                </div>
            </div>

            <div class="contact-list">
                <div class="contact-row">
                    <span class="contact-label" data-i18n-ac="contact_mail_label">Mail</span>
                    <div style="display: flex; align-items: center; gap: 14px; flex-wrap: wrap;">
                        <span id="email-text" class="contact-value">hiersojael@email.com</span>
                        <button type="button" id="copy-btn" class="contact-btn" onclick="copyMail()"><span data-i18n-ac="btn_copy">Copier</span></button>
                    </div>
                </div>

                <div class="contact-row">
                    <span class="contact-label">LinkedIn</span>
                    <a href="https://www.linkedin.com/in/jael-hierso-734b85333" target="_blank" rel="noopener noreferrer" class="contact-btn"><span data-i18n-ac="btn_linkedin">Visiter le profil</span></a>
                </div>

                <div class="contact-row">
                    <span class="contact-label" data-i18n-ac="contact_cv_label">CV</span>
                    <a id="contact-cv-link" href="documents/CV_Jael_Hierso.pdf" download="CV_Jael_Hierso.pdf" class="contact-btn"><span data-i18n-ac="btn_cv">Télécharger</span></a>
                </div>
            </div>
        </div>
    </section>

  
    <script>
        (function () {
            const AC_I18N = {
                fr: {
                    about_title: "À propos de moi",
                    about_intro: "Il fut un temps où j’étais seulement intéressé par le Game Design. Désormais, j’ai découvert et me suis ouvert à de nombreux domaines, notamment l’UI/UX Design, le Narrative Design et le Worldbuilding. Je cherche à développer les compétences nécessaires pour trouver une voie dans les médias créatifs, et j’envisage de vivre au Japon.",
                    score_prefix: "Pêchés",
                    aquarium_hint: "Cliquez sur un poisson pour voir ce qu'il cache !",
                    modal_badge: "Sorti de l'eau !",
                    modal_close: "Remettre à l'eau",
                    decoy_msg: "Plouf ! Juste un poisson…",
                    caught_msg: "Pêché !",
                    contact_title: "Contact",
                    contact_subtitle: "Je recherche un stage dans le domaine du jeu vidéo. Pour plus d'informations, n'hésitez pas à me contacter. Passez une belle journée et merci d'avoir visité mon portfolio !",
                    stage_heading: "Recherche<br>de stage",
                    stage_duration: "Autour de 2 mois de préférence",
                    stage_body: "Je cherche un stage entre mai et août 2027 dans le jeu vidéo. Je suis ouvert à tout et je me spécialise dans les domaines suivants : Game Design, Narrative Design, UI/UX Design, QA Testing. Si vous pouvez me prendre, n’hésitez pas à me contacter.",
                    contact_mail_label: "Mail",
                    btn_copy: "Copier",
                    btn_copied: "Copié",
                    btn_linkedin: "Visiter le profil",
                    contact_cv_label: "CV",
                    btn_cv: "Télécharger"
                },
                en: {
                    about_title: "About me",
                    about_intro: "There was a time when I was only interested in Game Design. Since then, I have discovered and opened up to many fields, including UI/UX Design, Narrative Design and Worldbuilding. I want to build the skills needed to find a path in creative media, and I am considering living in Japan.",
                    score_prefix: "Caught",
                    aquarium_hint: "Click a fish to see what it hides!",
                    modal_badge: "Caught!",
                    modal_close: "Put back in the water",
                    decoy_msg: "Splash! Just a fish…",
                    caught_msg: "Caught!",
                    contact_title: "Contact",
                    contact_subtitle: "I am currently looking for an internship in game design and I am open to any opportunity. For more information, feel free to reach out. Have a great day and thank you for visiting my portfolio!",
                    stage_heading: "Internship<br>search",
                    stage_duration: "Around 2 months preferred",
                    stage_body: "I am looking for an internship between May and August 2027 in game making. I am open to everything and I specialize in the following domains: Game Design, Narrative Design, UI/UX Design, QA Testing. If you can take me on, feel free to contact me.",
                    contact_mail_label: "Email",
                    btn_copy: "Copy",
                    btn_copied: "Copied",
                    btn_linkedin: "Visit profile",
                    contact_cv_label: "Resume",
                    btn_cv: "Download"
                }
            };

            const ABOUT_FISH_DATA = [
                {
                    id: "narration",
                    color: "#f28f3b", fin: "#c85a17", belly: "#ffe0b2",
                    title: { fr: "Narration", en: "Storytelling" },
                    text: {
                        fr: "Je m'intéresse à la narration générale que l'on retrouve dans les films, séries ou livres, comme la narration environnementale et la philosophie.",
                        en: "I am interested in storytelling across films, series and books, as well as environmental storytelling and philosophy."
                    },
                    img: "https://institutquatredix.fr/wp-content/uploads/2024/07/livre-storytelling-histoire-scaled.jpg"
                },
                {
                    id: "musique",
                    color: "#52b788", fin: "#2d6a4f", belly: "#d8f3dc",
                    title: { fr: "Musique", en: "Music" },
                    text: {
                        fr: "Je suis quelqu'un qui apprécie énormément la musique. Cela m'aide à déstresser et à m'immerger dans le travail ou dans mes projets personnels.",
                        en: "I really love music. It helps me unwind and stay immersed in my work or personal projects."
                    },
                    img: "https://jeanchristophemanuceau.com/wp-content/uploads/2026/12/La-musique-du-Studio-Ghibli-couverture.jpg"
                },
                {
                    id: "cuisine",
                    color: "#e76f51", fin: "#a9442c", belly: "#ffd7c9",
                    title: { fr: "Cuisine", en: "Cooking" },
                    text: {
                        fr: "J'aime beaucoup cuisiner, et j'ai beaucoup de recettes à tester. Mes plats préférés sont de cuisine asiatique, principalement vietnamiennes, japonaises et surtout chinoises.",
                        en: "I enjoy cooking a lot and have many recipes to try. My favorites are Asian dishes, mainly Vietnamese, Japanese and especially Chinese."
                    },
                    img: "https://www.atlanticse.com/cdn/shop/articles/Types_of_Asian_Cuisine_87adf044-6eed-47a4-badd-53318acbae4e.png?v=1783688477"
                },
                {
                    id: "jeu-video",
                    color: "#4ea8de", fin: "#1f5c7a", belly: "#d7f0fc",
                    title: { fr: "Jeu vidéo", en: "Video games" },
                    text: {
                        fr: "Avant, je jouais principalement pour m'amuser ; maintenant, j'apprends et j'analyse les jeux depuis que j'étudie à ISART Digital. J'ai découvert de nombreux jeux auxquels je me suis intéressé.",
                        en: "I used to play mainly for fun; now I learn from and analyze games since studying at ISART Digital. I have discovered many titles that caught my interest."
                    },
                    img: "https://preview.redd.it/which-year-was-the-best-of-all-time-for-the-wii-v0-37crrmfuyw4h1.jpeg?width=1080&crop=smart&auto=webp&s=659791ce9427f32481447af1d2b096b352c98746"
                },
                {
                    id: "animation",
                    color: "#e9c46a", fin: "#b58927", belly: "#fff3cc",
                    title: { fr: "Animation", en: "Animation" },
                    text: {
                        fr: "Nous pouvons parler d'Arcane, de Spider-Man ou encore des films du studio Ghibli. J'ai toujours regardé et su apprécier les films et séries d'animation, et je continue à les regarder avec plaisir.",
                        en: "Whether it is Arcane, Spider-Man or Studio Ghibli movies, I have always loved animated films and series and still enjoy watching them."
                    },
                    img: "https://www.hollywoodreporter.com/wp-content/uploads/2023/12/35biz_race_MAIN-H-2023.jpg?w=1296&h=730&crop=1"
                },
                {
                    id: "voyage",
                    color: "#48cae4", fin: "#0077b6", belly: "#caf0f8",
                    title: { fr: "Voyage", en: "Travel" },
                    text: {
                        fr: "Quand je cherchais des paysages pour nourrir mon worldbuilding, j'ai découvert des cultures et des paysages formidables. Je pense notamment aux régions d'Asie, que ce soit l'Asie du Sud-Est, la Chine et bien sûr le Japon.",
                        en: "While looking for landscapes to inspire my worldbuilding, I discovered amazing cultures and places, especially Southeast Asia, China and of course Japan."
                    },
                    img: "https://images.unsplash.com/photo-1493976040374-85c8e12f0c0e?auto=format&fit=crop&w=1000&q=80"
                },
                {
                    id: "worldbuilding",
                    color: "#9b5de5", fin: "#5f2ca8", belly: "#e7d8fa",
                    title: { fr: "Worldbuilding", en: "Worldbuilding" },
                    text: {
                        fr: "Le worldbuilding n'est pas seulement devenu un de mes hobbies favoris, il est devenu mon activité préférée, dépassant le jeu vidéo. J'aime créer des univers et des mondes complexes et détaillés dans le genre de la fantasy.",
                        en: "Worldbuilding has become not just one of my favorite hobbies, but my favorite activity overall, even ahead of video games. I love crafting detailed fantasy worlds."
                    },
                    img: "img/image.png"
                }
            ];

            const DECOY_COLORS = [
                { color: "#7aa7c7", fin: "#4a7694", belly: "#d8eaf5" },
                { color: "#80b89e", fin: "#4e8068", belly: "#dbf0e5" },
                { color: "#c9956b", fin: "#94643f", belly: "#f2dfce" },
                { color: "#90a4c2", fin: "#5a6d8a", belly: "#dce5f2" },
                { color: "#b5b880", fin: "#7d804c", belly: "#eceec9" },
                { color: "#76b0b0", fin: "#477878", belly: "#d5ebeb" }
            ];

            let currentLang = document.documentElement.lang === "en" ? "en" : "fr";
            let activeModalItemId = null;
            const caughtFishIds = new Set();
            const fishEntities = [];

            function buildFishSvg(palette, isFact) {
                const glint = isFact
                    ? `<circle class="fish-glint" cx="62" cy="14" r="3" fill="#ffffff"/>`
                    : "";
                return `
                <svg viewBox="0 0 92 52" aria-hidden="true">
                    <path class="fish-tail" d="M24 26 L6 10 Q14 26 6 42 Z" fill="${palette.fin}" stroke="#0f2942" stroke-width="2.6" stroke-linejoin="round"/>
                    <path d="M44 10 Q56 2 64 13 Z" fill="${palette.fin}" stroke="#0f2942" stroke-width="2.4" stroke-linejoin="round"/>
                    <path d="M46 41 Q54 48 61 40 Z" fill="${palette.fin}" stroke="#0f2942" stroke-width="2.2" stroke-linejoin="round"/>
                    <ellipse cx="52" cy="26" rx="30" ry="16" fill="${palette.color}" stroke="#0f2942" stroke-width="2.8"/>
                    <path d="M32 33 Q52 43 72 32 Q52 38 32 33 Z" fill="${palette.belly}" opacity="0.72"/>
                    <circle cx="70" cy="22" r="4.5" fill="#ffffff" stroke="#0f2942" stroke-width="2"/>
                    <circle cx="71.2" cy="22" r="2" fill="#0f2942"/>
                    ${glint}
                </svg>`;
            }

            function updateScoreText() {
                const el = document.getElementById("fishing-score");
                if (!el) return;
                const prefix = AC_I18N[currentLang].score_prefix;
                el.textContent = `${prefix} : ${caughtFishIds.size} / ${ABOUT_FISH_DATA.length}`;
            }

            function renderCollectionBar() {
                const bar = document.getElementById("caught-collection-bar");
                if (!bar) return;
                bar.innerHTML = "";
                ABOUT_FISH_DATA.forEach((item) => {
                    const unlocked = caughtFishIds.has(item.id);
                    const btn = document.createElement("button");
                    btn.type = "button";
                    btn.className = "caught-slot" + (unlocked ? " is-unlocked" : "");
                    btn.disabled = !unlocked;
                    btn.innerHTML = `${buildFishSvg(item, false)}<span>${unlocked ? item.title[currentLang] : "???"}</span>`;
                    if (unlocked) {
                        btn.addEventListener("click", () => openFactModal(item));
                    }
                    bar.appendChild(btn);
                });
            }

            function spawnRipple(pond, x, y) {
                const r = document.createElement("span");
                r.className = "water-ripple";
                r.style.left = `${x}px`;
                r.style.top = `${y}px`;
                pond.appendChild(r);
                setTimeout(() => r.remove(), 750);
            }

            function spawnSplash(pond, x, y, color) {
                for (let i = 0; i < 8; i++) {
                    const p = document.createElement("span");
                    p.className = "splash-particle";
                    const angle = (Math.PI * 2 * i) / 8 + Math.random() * 0.4;
                    const dist = 28 + Math.random() * 34;
                    p.style.left = `${x}px`;
                    p.style.top = `${y}px`;
                    p.style.backgroundColor = i % 2 === 0 ? "#ffffff" : color;
                    p.style.setProperty("--dx", `${Math.cos(angle) * dist}px`);
                    p.style.setProperty("--dy", `${Math.sin(angle) * dist}px`);
                    pond.appendChild(p);
                    setTimeout(() => p.remove(), 600);
                }
            }

            function spawnFloatingText(pond, x, y, text, isDecoy) {
                const t = document.createElement("span");
                t.className = "floating-feedback" + (isDecoy ? " is-decoy" : "");
                t.textContent = text;
                t.style.left = `${x}px`;
                t.style.top = `${y}px`;
                pond.appendChild(t);
                setTimeout(() => t.remove(), 980);
            }

            function openFactModal(item) {
                activeModalItemId = item.id;
                document.getElementById("about-modal-title").textContent = item.title[currentLang];
                document.getElementById("about-modal-img").src = item.img;
                document.getElementById("about-modal-img").alt = item.title[currentLang];
                document.getElementById("about-modal-text").textContent = item.text[currentLang];
                document.getElementById("about-fish-modal").classList.add("active");
                document.body.style.overflow = "hidden";
            }

            window.closeAboutModal = function () {
                activeModalItemId = null;
                document.getElementById("about-fish-modal").classList.remove("active");
                document.body.style.overflow = "";
            };

            window.handleAboutModalBackdrop = function (event) {
                if (event.target.id === "about-fish-modal") window.closeAboutModal();
            };

            function applyAboutContactLang(lang) {
                currentLang = lang === "en" ? "en" : "fr";
                const dict = AC_I18N[currentLang];
                document.querySelectorAll("[data-i18n-ac]").forEach((el) => {
                    const key = el.dataset.i18nAc;
                    if (!dict[key]) return;
                    if (key === "stage_heading") {
                        el.innerHTML = dict[key];
                    } else {
                        el.textContent = dict[key];
                    }
                });
                const contactCv = document.getElementById("contact-cv-link");
                if (contactCv) {
                    contactCv.href = currentLang === "en" ? "documents/CV_Jael_Hierso_EN.pdf" : "documents/CV_Jael_Hierso.pdf";
                    contactCv.setAttribute("download", currentLang === "en" ? "CV_Jael_Hierso_EN.pdf" : "CV_Jael_Hierso.pdf");
                }
                updateScoreText();
                renderCollectionBar();
                if (activeModalItemId) {
                    const found = ABOUT_FISH_DATA.find((x) => x.id === activeModalItemId);
                    if (found) openFactModal(found);
                }
            }

            const prevSetLang = window.setLanguage;
            if (typeof prevSetLang === "function") {
                window.setLanguage = function (lang) {
                    prevSetLang(lang);
                    applyAboutContactLang(lang);
                };
            }

            function initAquarium() {
                const pond = document.getElementById("aquarium-pond");
                if (!pond) return;

                pond.addEventListener("pointerdown", (e) => {
                    const rect = pond.getBoundingClientRect();
                    spawnRipple(pond, e.clientX - rect.left, e.clientY - rect.top);
                });

                for (let i = 0; i < 18; i++) {
                    const bubble = document.createElement("span");
                    bubble.className = "water-bubble";
                    const size = 6 + Math.random() * 14;
                    bubble.style.width = `${size}px`;
                    bubble.style.height = `${size}px`;
                    bubble.style.left = `${Math.random() * 96}%`;
                    bubble.style.animationDuration = `${5 + Math.random() * 7}s`;
                    bubble.style.animationDelay = `${Math.random() * 6}s`;
                    pond.appendChild(bubble);
                }

                const pondW = pond.clientWidth || 1000;
                const pondH = pond.clientHeight || 440;

                // Mélanger les 7 vrais facts + 6 faux poissons
                const allFish = [
                    ...ABOUT_FISH_DATA.map((d) => ({ isFact: true, data: d, palette: d })),
                    ...DECOY_COLORS.map((p, idx) => ({ isFact: false, data: { id: "decoy-" + idx }, palette: p }))
                ];

                allFish.forEach((item, index) => {
                    const el = document.createElement("button");
                    el.type = "button";
                    el.className = "fish-entity" + (item.isFact ? " is-fact" : " is-decoy");
                    el.setAttribute("aria-label", item.isFact ? "Poisson mystère" : "Poisson");
                    el.innerHTML = buildFishSvg(item.palette, item.isFact);

                    const dir = Math.random() > 0.5 ? 1 : -1;
                    const speed = item.isFact
                        ? 0.55 + Math.random() * 1.15
                        : 0.4 + Math.random() * 1.35;

                    const entity = {
                        el,
                        isFact: item.isFact,
                        data: item.data,
                        palette: item.palette,
                        x: Math.random() * Math.max(200, pondW - 90),
                        y: 44 + ((index * 31) % Math.max(180, pondH - 110)),
                        vx: dir * speed,
                        vy: (Math.random() - 0.5) * 0.32,
                        phase: Math.random() * Math.PI * 2,
                        paused: false
                    };

                    el.style.left = `${entity.x}px`;
                    el.style.top = `${entity.y}px`;

                    el.addEventListener("pointerenter", () => { entity.paused = true; });
                    el.addEventListener("pointerleave", () => { entity.paused = false; });
                    el.addEventListener("click", (e) => {
                        e.stopPropagation();
                        const rect = pond.getBoundingClientRect();
                        const cx = e.clientX - rect.left;
                        const cy = e.clientY - rect.top;
                        spawnRipple(pond, cx, cy);
                        spawnSplash(pond, cx, cy, entity.palette.color);

                        if (!entity.isFact) {
                            spawnFloatingText(pond, cx, cy, AC_I18N[currentLang].decoy_msg, true);
                            entity.vx = -entity.vx * 1.25;
                            setTimeout(() => { entity.vx = entity.vx / 1.25; }, 500);
                            return;
                        }

                        spawnFloatingText(pond, cx, cy, AC_I18N[currentLang].caught_msg, false);
                        entity.el.classList.add("is-fishing-up");
                        setTimeout(() => {
                            caughtFishIds.add(entity.data.id);
                            entity.el.classList.add("is-caught-already");
                            entity.el.classList.remove("is-fishing-up");
                            entity.y = 48 + Math.random() * Math.max(160, pond.clientHeight - 120);
                            updateScoreText();
                            renderCollectionBar();
                            openFactModal(entity.data);
                        }, 360);
                    });

                    pond.appendChild(el);
                    fishEntities.push(entity);
                });

                animatePond();
            }

            function animatePond() {
                const pond = document.getElementById("aquarium-pond");
                if (!pond) return;
                const pondW = pond.clientWidth;
                const pondH = pond.clientHeight;
                const now = performance.now() * 0.002;

                fishEntities.forEach((f) => {
                    if (f.el.classList.contains("is-fishing-up")) return;
                    const w = 86;
                    const h = 52;

                    if (!f.paused) {
                        f.x += f.vx;
                        f.y += f.vy + Math.sin(now + f.phase) * 0.34;
                    }

                    // Traverse de l'autre côté au lieu de rebondir
                    if (f.vx > 0 && f.x > pondW + 10) f.x = -w - 10;
                    if (f.vx < 0 && f.x < -w - 10) f.x = pondW + 10;
                    if (f.y < 36) { f.y = 36; f.vy = Math.abs(f.vy); }
                    if (f.y > pondH - h - 22) { f.y = pondH - h - 22; f.vy = -Math.abs(f.vy); }

                    const facing = f.vx >= 0 ? 1 : -1;
                    const tilt = Math.sin(now + f.phase) * 3.2;
                    f.el.style.left = `${f.x}px`;
                    f.el.style.top = `${f.y}px`;
                    f.el.style.transform = `scaleX(${facing}) rotate(${tilt}deg)`;
                });

                requestAnimationFrame(animatePond);
            }

            document.addEventListener("keydown", (event) => {
                if (event.key === "Escape") window.closeAboutModal();
            });

            window.copyMail = function () {
                const mailText = document.getElementById("email-text").textContent.trim();
                const btn = document.getElementById("copy-btn");
                const span = btn.querySelector("span") || btn;
                navigator.clipboard.writeText(mailText).then(() => {
                    span.textContent = AC_I18N[currentLang].btn_copied;
                    btn.style.backgroundColor = "#2e8b6b";
                    setTimeout(() => {
                        span.textContent = AC_I18N[currentLang].btn_copy;
                        btn.style.backgroundColor = "";
                    }, 2000);
                });
            };

            renderCollectionBar();
            updateScoreText();
            initAquarium();
            applyAboutContactLang(currentLang);
        })();
    </script>


</body>
</html>
