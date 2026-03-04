<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio - Edisyah | Web Developer</title>
    <meta name="description"
        content="Portfolio profesional Edisyah - Mahasiswa Teknik Informatika & Web Developer. Spesialis PHP, MySQL, dan Laravel.">

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;500&display=swap"
        rel="stylesheet">

    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.js"></script>

    <style>
        /* ===================== CSS RESET & VARIABLES ===================== */
        *,
        *::before,
        *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        :root {
            --bg-primary: #0a0a0f;
            --bg-secondary: #12121a;
            --bg-card: rgba(255, 255, 255, 0.03);
            --bg-card-hover: rgba(255, 255, 255, 0.06);
            --glass-bg: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.08);
            --text-primary: #e8e8ed;
            --text-secondary: #8b8b9e;
            --text-muted: #5a5a6e;
            --accent-primary: #6366f1;
            --accent-secondary: #818cf8;
            --accent-glow: rgba(99, 102, 241, 0.15);
            --accent-cyan: #22d3ee;
            --accent-emerald: #34d399;
            --accent-rose: #fb7185;
            --accent-amber: #fbbf24;
            --gradient-primary: linear-gradient(135deg, #6366f1, #818cf8, #a78bfa);
            --gradient-hero: linear-gradient(135deg, #6366f1 0%, #8b5cf6 50%, #a78bfa 100%);
            --radius-sm: 8px;
            --radius-md: 12px;
            --radius-lg: 16px;
            --radius-xl: 24px;
            --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.3);
            --shadow-md: 0 4px 20px rgba(0, 0, 0, 0.4);
            --shadow-lg: 0 8px 40px rgba(0, 0, 0, 0.5);
            --shadow-glow: 0 0 30px rgba(99, 102, 241, 0.2);
            --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            --transition-normal: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --transition-slow: 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        html {
            scroll-behavior: smooth;
            scroll-padding-top: 80px;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.7;
            overflow-x: hidden;
        }

        /* ===================== ANIMATED BACKGROUND ===================== */
        .bg-gradient-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
            overflow: hidden;
        }

        .bg-gradient-animation .orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(80px);
            opacity: 0.15;
            animation: float 20s ease-in-out infinite;
        }

        .bg-gradient-animation .orb:nth-child(1) {
            width: 600px;
            height: 600px;
            background: var(--accent-primary);
            top: -200px;
            right: -100px;
            animation-delay: 0s;
        }

        .bg-gradient-animation .orb:nth-child(2) {
            width: 500px;
            height: 500px;
            background: #8b5cf6;
            bottom: -150px;
            left: -100px;
            animation-delay: -7s;
        }

        .bg-gradient-animation .orb:nth-child(3) {
            width: 400px;
            height: 400px;
            background: var(--accent-cyan);
            top: 50%;
            left: 50%;
            animation-delay: -14s;
        }

        @keyframes float {

            0%,
            100% {
                transform: translate(0, 0) scale(1);
            }

            25% {
                transform: translate(50px, -80px) scale(1.1);
            }

            50% {
                transform: translate(-30px, 60px) scale(0.95);
            }

            75% {
                transform: translate(70px, 30px) scale(1.05);
            }
        }

        /* ===================== NAVIGATION ===================== */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            height: 72px;
            background: rgba(10, 10, 15, 0.8);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--glass-border);
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition-normal);
        }

        .navbar.scrolled {
            background: rgba(10, 10, 15, 0.95);
            box-shadow: var(--shadow-md);
        }

        .navbar-inner {
            width: 100%;
            max-width: 1200px;
            padding: 0 24px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .nav-logo {
            font-size: 22px;
            font-weight: 800;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: -0.5px;
            cursor: pointer;
            transition: var(--transition-fast);
        }

        .nav-logo:hover {
            transform: scale(1.05);
        }

        .nav-links {
            display: flex;
            gap: 8px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-secondary);
            font-size: 14px;
            font-weight: 500;
            padding: 8px 16px;
            border-radius: var(--radius-sm);
            transition: var(--transition-fast);
            position: relative;
        }

        .nav-links a:hover,
        .nav-links a.active {
            color: var(--text-primary);
            background: var(--glass-bg);
        }

        .nav-links a.active::after {
            content: '';
            position: absolute;
            bottom: 2px;
            left: 50%;
            transform: translateX(-50%);
            width: 20px;
            height: 2px;
            background: var(--gradient-primary);
            border-radius: 2px;
        }

        /* Mobile menu button */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: var(--text-primary);
            cursor: pointer;
            padding: 8px;
            border-radius: var(--radius-sm);
            transition: var(--transition-fast);
        }

        .menu-toggle:hover {
            background: var(--glass-bg);
        }

        .menu-toggle svg {
            width: 24px;
            height: 24px;
        }

        /* ===================== HERO SECTION ===================== */
        .hero {
            position: relative;
            z-index: 1;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 120px 24px 60px;
        }

        .hero-content {
            max-width: 800px;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 13px;
            font-weight: 500;
            color: var(--accent-secondary);
            margin-bottom: 32px;
            animation: fadeInUp 0.6s ease-out;
        }

        .hero-badge .dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: var(--accent-emerald);
            animation: pulse-dot 2s ease-in-out infinite;
        }

        @keyframes pulse-dot {

            0%,
            100% {
                opacity: 1;
                transform: scale(1);
            }

            50% {
                opacity: 0.5;
                transform: scale(0.8);
            }
        }

        .hero h1 {
            font-size: clamp(40px, 7vw, 72px);
            font-weight: 900;
            line-height: 1.1;
            letter-spacing: -2px;
            margin-bottom: 24px;
            animation: fadeInUp 0.6s ease-out 0.1s both;
        }

        .hero h1 .gradient-text {
            background: var(--gradient-hero);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-description {
            font-size: 18px;
            color: var(--text-secondary);
            max-width: 560px;
            margin: 0 auto 40px;
            line-height: 1.8;
            animation: fadeInUp 0.6s ease-out 0.2s both;
        }

        .hero-actions {
            display: flex;
            gap: 16px;
            justify-content: center;
            flex-wrap: wrap;
            animation: fadeInUp 0.6s ease-out 0.3s both;
        }

        /* ===================== BUTTONS ===================== */
        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 14px 28px;
            border-radius: var(--radius-md);
            font-size: 15px;
            font-weight: 600;
            font-family: inherit;
            cursor: pointer;
            transition: var(--transition-normal);
            text-decoration: none;
            border: none;
            position: relative;
            overflow: hidden;
        }

        .btn svg {
            width: 18px;
            height: 18px;
            transition: var(--transition-fast);
        }

        .btn-primary {
            background: var(--gradient-primary);
            color: white;
            box-shadow: 0 4px 15px rgba(99, 102, 241, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(99, 102, 241, 0.4);
        }

        .btn-primary:hover svg {
            transform: translateX(3px);
        }

        .btn-primary:active {
            transform: translateY(0);
        }

        .btn-secondary {
            background: var(--glass-bg);
            color: var(--text-primary);
            border: 1px solid var(--glass-border);
        }

        .btn-secondary:hover {
            background: var(--bg-card-hover);
            border-color: rgba(255, 255, 255, 0.15);
            transform: translateY(-2px);
        }

        .btn-outline {
            background: transparent;
            color: var(--accent-secondary);
            border: 1px solid var(--accent-primary);
        }

        .btn-outline:hover {
            background: var(--accent-glow);
            transform: translateY(-2px);
        }

        .btn-sm {
            padding: 10px 20px;
            font-size: 13px;
        }

        /* ===================== SCROLL INDICATOR ===================== */
        .scroll-indicator {
            position: absolute;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
            color: var(--text-muted);
            font-size: 12px;
            font-weight: 500;
            letter-spacing: 2px;
            text-transform: uppercase;
            animation: fadeInUp 0.6s ease-out 0.5s both;
            cursor: pointer;
            transition: var(--transition-fast);
        }

        .scroll-indicator:hover {
            color: var(--text-secondary);
        }

        .scroll-indicator .mouse {
            width: 24px;
            height: 38px;
            border: 2px solid var(--text-muted);
            border-radius: 12px;
            position: relative;
        }

        .scroll-indicator .mouse::after {
            content: '';
            position: absolute;
            top: 8px;
            left: 50%;
            transform: translateX(-50%);
            width: 3px;
            height: 8px;
            background: var(--text-muted);
            border-radius: 3px;
            animation: scroll-wheel 2s ease-in-out infinite;
        }

        @keyframes scroll-wheel {

            0%,
            100% {
                opacity: 1;
                transform: translateX(-50%) translateY(0);
            }

            50% {
                opacity: 0.3;
                transform: translateX(-50%) translateY(8px);
            }
        }

        /* ===================== SECTIONS ===================== */
        .section {
            position: relative;
            z-index: 1;
            padding: 100px 24px;
        }

        .section-inner {
            max-width: 1100px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 64px;
        }

        .section-label {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 13px;
            font-weight: 600;
            color: var(--accent-secondary);
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 16px;
        }

        .section-label i {
            font-size: 16px;
        }

        .section-title {
            font-size: clamp(28px, 4vw, 42px);
            font-weight: 800;
            letter-spacing: -1px;
            margin-bottom: 16px;
        }

        .section-subtitle {
            font-size: 16px;
            color: var(--text-secondary);
            max-width: 500px;
            margin: 0 auto;
        }

        /* ===================== ABOUT SECTION ===================== */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 48px;
            align-items: center;
        }

        .about-text p {
            color: var(--text-secondary);
            font-size: 16px;
            margin-bottom: 20px;
            line-height: 1.8;
        }

        .about-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 16px;
            margin-top: 32px;
        }

        .stat-card {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-md);
            padding: 20px;
            text-align: center;
            transition: var(--transition-normal);
        }

        .stat-card:hover {
            background: var(--bg-card-hover);
            transform: translateY(-4px);
            box-shadow: var(--shadow-glow);
        }

        .stat-number {
            font-size: 28px;
            font-weight: 800;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .stat-label {
            font-size: 12px;
            color: var(--text-muted);
            margin-top: 4px;
            font-weight: 500;
        }

        .about-visual {
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .code-window {
            background: var(--bg-secondary);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-lg);
            overflow: hidden;
            width: 100%;
            max-width: 480px;
            box-shadow: var(--shadow-lg);
        }

        .code-window-header {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 14px 18px;
            background: rgba(255, 255, 255, 0.02);
            border-bottom: 1px solid var(--glass-border);
        }

        .code-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }

        .code-dot.red {
            background: #ef4444;
        }

        .code-dot.yellow {
            background: #eab308;
        }

        .code-dot.green {
            background: #22c55e;
        }

        .code-window-title {
            flex: 1;
            text-align: center;
            font-size: 12px;
            color: var(--text-muted);
            font-family: 'JetBrains Mono', monospace;
        }

        .code-window-body {
            padding: 24px;
            font-family: 'JetBrains Mono', monospace;
            font-size: 13px;
            line-height: 2;
        }

        .code-line {
            display: flex;
            gap: 16px;
        }

        .code-line-number {
            color: var(--text-muted);
            user-select: none;
            min-width: 20px;
            text-align: right;
        }

        .code-keyword {
            color: #c084fc;
        }

        .code-variable {
            color: #67e8f9;
        }

        .code-string {
            color: #86efac;
        }

        .code-bracket {
            color: var(--text-muted);
        }

        .code-property {
            color: #fbbf24;
        }

        .code-comment {
            color: #4a5568;
            font-style: italic;
        }

        /* ===================== SKILLS SECTION ===================== */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
        }

        .skill-card {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-lg);
            padding: 28px;
            transition: var(--transition-normal);
            position: relative;
            overflow: hidden;
        }

        .skill-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: var(--gradient-primary);
            opacity: 0;
            transition: var(--transition-normal);
        }

        .skill-card:hover {
            background: var(--bg-card-hover);
            transform: translateY(-6px);
            box-shadow: var(--shadow-glow);
            border-color: rgba(99, 102, 241, 0.2);
        }

        .skill-card:hover::before {
            opacity: 1;
        }

        .skill-icon {
            width: 48px;
            height: 48px;
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 18px;
            font-size: 22px;
        }

        .skill-icon.frontend {
            background: rgba(99, 102, 241, 0.15);
            color: var(--accent-secondary);
        }

        .skill-icon.backend {
            background: rgba(34, 211, 238, 0.15);
            color: var(--accent-cyan);
        }

        .skill-icon.database {
            background: rgba(52, 211, 153, 0.15);
            color: var(--accent-emerald);
        }

        .skill-icon.tools {
            background: rgba(251, 191, 36, 0.15);
            color: var(--accent-amber);
        }

        .skill-card h3 {
            font-size: 17px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .skill-card p {
            font-size: 13px;
            color: var(--text-secondary);
            margin-bottom: 16px;
            line-height: 1.6;
        }

        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
        }

        .skill-tag {
            font-size: 12px;
            font-weight: 500;
            padding: 5px 12px;
            border-radius: 50px;
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-secondary);
            border: 1px solid rgba(255, 255, 255, 0.06);
            transition: var(--transition-fast);
        }

        .skill-card:hover .skill-tag {
            border-color: rgba(99, 102, 241, 0.15);
        }

        /* ===================== PROJECTS SECTION ===================== */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
            gap: 24px;
        }

        .project-card {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-lg);
            overflow: hidden;
            transition: var(--transition-normal);
            position: relative;
        }

        .project-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-glow);
            border-color: rgba(99, 102, 241, 0.2);
        }

        .project-thumbnail {
            height: 200px;
            position: relative;
            overflow: hidden;
        }

        .project-thumbnail-bg {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
        }

        .project-thumbnail-bg.purple {
            background: linear-gradient(135deg, #4c1d95, #6d28d9, #7c3aed);
        }

        .project-thumbnail-bg.blue {
            background: linear-gradient(135deg, #0c4a6e, #0369a1, #0284c7);
        }

        .project-thumbnail-bg.teal {
            background: linear-gradient(135deg, #134e4a, #0f766e, #14b8a6);
        }

        .project-card:hover .project-thumbnail-bg {
            transform: scale(1.05);
            transition: var(--transition-slow);
        }

        .project-status {
            position: absolute;
            top: 16px;
            right: 16px;
            padding: 4px 12px;
            border-radius: 50px;
            font-size: 11px;
            font-weight: 600;
            backdrop-filter: blur(10px);
        }

        .project-status.completed {
            background: rgba(34, 197, 94, 0.2);
            color: #4ade80;
            border: 1px solid rgba(34, 197, 94, 0.3);
        }

        .project-body {
            padding: 28px;
        }

        .project-body h3 {
            font-size: 19px;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .project-body p {
            font-size: 14px;
            color: var(--text-secondary);
            margin-bottom: 20px;
            line-height: 1.7;
        }

        .project-tech {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-bottom: 24px;
        }

        .project-tech span {
            font-size: 11px;
            font-weight: 600;
            padding: 4px 10px;
            border-radius: 6px;
            background: rgba(99, 102, 241, 0.1);
            color: var(--accent-secondary);
            border: 1px solid rgba(99, 102, 241, 0.15);
        }

        .project-links {
            display: flex;
            gap: 12px;
        }

        .project-links .btn {
            flex: 1;
            justify-content: center;
        }

        /* ===================== CONTACT SECTION ===================== */
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 48px;
        }

        .contact-info h3 {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 16px;
        }

        .contact-info>p {
            color: var(--text-secondary);
            margin-bottom: 32px;
            line-height: 1.8;
        }

        .contact-links {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .contact-link {
            display: flex;
            align-items: center;
            gap: 16px;
            padding: 18px 24px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-md);
            text-decoration: none;
            color: var(--text-primary);
            transition: var(--transition-normal);
        }

        .contact-link:hover {
            background: var(--bg-card-hover);
            border-color: rgba(99, 102, 241, 0.2);
            transform: translateX(8px);
        }

        .contact-link-icon {
            width: 44px;
            height: 44px;
            border-radius: var(--radius-sm);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .contact-link-icon.email {
            background: rgba(251, 113, 133, 0.15);
            color: var(--accent-rose);
        }

        .contact-link-icon.whatsapp {
            background: rgba(52, 211, 153, 0.15);
            color: var(--accent-emerald);
        }

        .contact-link-icon.github {
            background: rgba(139, 92, 246, 0.15);
            color: #a78bfa;
        }

        .contact-link-icon.linkedin {
            background: rgba(34, 211, 238, 0.15);
            color: var(--accent-cyan);
        }

        .contact-link-text {
            display: flex;
            flex-direction: column;
        }

        .contact-link-label {
            font-size: 12px;
            color: var(--text-muted);
            font-weight: 500;
        }

        .contact-link-value {
            font-size: 15px;
            font-weight: 600;
        }

        .contact-link .arrow {
            margin-left: auto;
            color: var(--text-muted);
            transition: var(--transition-fast);
        }

        .contact-link:hover .arrow {
            color: var(--accent-secondary);
            transform: translateX(4px);
        }

        /* Contact Form */
        .contact-form {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-lg);
            padding: 36px;
        }

        .contact-form h3 {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 24px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-secondary);
            margin-bottom: 8px;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 14px 16px;
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-sm);
            color: var(--text-primary);
            font-family: inherit;
            font-size: 14px;
            transition: var(--transition-fast);
            outline: none;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            border-color: var(--accent-primary);
            box-shadow: 0 0 0 3px var(--accent-glow);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .form-group input::placeholder,
        .form-group textarea::placeholder {
            color: var(--text-muted);
        }

        .form-btn {
            width: 100%;
        }

        /* Toast notification */
        .toast {
            position: fixed;
            bottom: 32px;
            right: 32px;
            background: var(--bg-secondary);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-md);
            padding: 16px 24px;
            display: flex;
            align-items: center;
            gap: 12px;
            color: var(--text-primary);
            font-size: 14px;
            font-weight: 500;
            box-shadow: var(--shadow-lg);
            z-index: 2000;
            transform: translateY(100px);
            opacity: 0;
            transition: var(--transition-normal);
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        .toast-icon {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(34, 197, 94, 0.15);
            color: #4ade80;
            flex-shrink: 0;
        }

        /* ===================== FOOTER ===================== */
        .footer {
            position: relative;
            z-index: 1;
            border-top: 1px solid var(--glass-border);
            padding: 40px 24px;
        }

        .footer-inner {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 16px;
        }

        .footer-left {
            display: flex;
            flex-direction: column;
            gap: 4px;
        }

        .footer-logo {
            font-size: 18px;
            font-weight: 800;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .footer-copy {
            font-size: 13px;
            color: var(--text-muted);
        }

        .footer-socials {
            display: flex;
            gap: 8px;
        }

        .footer-social-btn {
            width: 40px;
            height: 40px;
            border-radius: var(--radius-sm);
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition-fast);
            cursor: pointer;
            text-decoration: none;
        }

        .footer-social-btn:hover {
            background: var(--accent-glow);
            border-color: var(--accent-primary);
            color: var(--accent-secondary);
            transform: translateY(-3px);
        }

        /* ===================== BACK TO TOP ===================== */
        .back-to-top {
            position: fixed;
            bottom: 32px;
            right: 32px;
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: var(--gradient-primary);
            color: white;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 100;
            opacity: 0;
            visibility: hidden;
            transform: translateY(20px);
            transition: var(--transition-normal);
            box-shadow: 0 4px 15px rgba(99, 102, 241, 0.3);
        }

        .back-to-top.visible {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .back-to-top:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 25px rgba(99, 102, 241, 0.4);
        }

        /* ===================== ANIMATIONS ===================== */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .reveal {
            opacity: 0;
            transform: translateY(40px);
            transition: opacity 0.7s ease-out, transform 0.7s ease-out;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* ===================== RESPONSIVE ===================== */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 72px;
                left: 0;
                right: 0;
                background: rgba(10, 10, 15, 0.98);
                backdrop-filter: blur(20px);
                flex-direction: column;
                padding: 16px;
                border-bottom: 1px solid var(--glass-border);
            }

            .nav-links.open {
                display: flex;
            }

            .menu-toggle {
                display: flex;
            }

            .about-grid {
                grid-template-columns: 1fr;
            }

            .about-visual {
                order: -1;
            }

            .about-stats {
                grid-template-columns: repeat(3, 1fr);
            }

            .projects-grid {
                grid-template-columns: 1fr;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }

            .hero h1 {
                letter-spacing: -1px;
            }

            .footer-inner {
                flex-direction: column;
                text-align: center;
            }
        }

        @media (max-width: 480px) {
            .about-stats {
                grid-template-columns: 1fr;
            }

            .skills-grid {
                grid-template-columns: 1fr;
            }

            .hero-actions {
                flex-direction: column;
                align-items: center;
            }

            .hero-actions .btn {
                width: 100%;
                max-width: 280px;
                justify-content: center;
            }
        }
    </style>
</head>

<body>
    <!-- Animated Background Orbs -->
    <div class="bg-gradient-animation">
        <div class="orb"></div>
        <div class="orb"></div>
        <div class="orb"></div>
    </div>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="navbar-inner">
            <div class="nav-logo" onclick="scrollToSection('hero')">Edisyah.</div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#tentang" class="active" onclick="closeMenu()">Tentang</a></li>
                <li><a href="#skill" onclick="closeMenu()">Skills</a></li>
                <li><a href="#project" onclick="closeMenu()">Projects</a></li>
                <li><a href="#kontak" onclick="closeMenu()">Kontak</a></li>
            </ul>
            <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu">
                <i data-lucide="menu"></i>
            </button>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="hero">
        <div class="hero-content">
            <div class="hero-badge">
                <span class="dot"></span>
                Terbuka untuk kolaborasi
            </div>
            <h1>
                Halo, Saya<br>
                <span class="gradient-text">Edisyah</span>
            </h1>
            <p class="hero-description">
                Mahasiswa Teknik Informatika yang passionate dalam membangun
                aplikasi web modern menggunakan PHP, MySQL, dan Laravel.
            </p>
            <div class="hero-actions">
                <a href="#project" class="btn btn-primary">
                    Lihat Project
                    <i data-lucide="arrow-right"></i>
                </a>
                <a href="#kontak" class="btn btn-secondary">
                    <i data-lucide="mail"></i>
                    Hubungi Saya
                </a>
            </div>
        </div>
        <div class="scroll-indicator" onclick="scrollToSection('tentang')">
            <div class="mouse"></div>
            Scroll
        </div>
    </section>

    <!-- About Section -->
    <section class="section" id="tentang">
        <div class="section-inner">
            <div class="section-header reveal">
                <div class="section-label">
                    <i data-lucide="user"></i>
                    Tentang Saya
                </div>
                <h2 class="section-title">Passionate Web Developer</h2>
                <p class="section-subtitle">
                    Membangun solusi digital yang berdampak melalui kode yang bersih dan efisien.
                </p>
            </div>

            <div class="about-grid">
                <div class="about-text reveal">
                    <p>
                        Saya adalah mahasiswa Teknik Informatika yang memiliki passion
                        dalam pengembangan aplikasi web. Fokus utama saya pada teknologi
                        <strong>PHP</strong> dan <strong>MySQL</strong> untuk membangun
                        sistem yang handal dan skalabel.
                    </p>
                    <p>
                        Melalui berbagai project perkuliahan dan pembelajaran mandiri,
                        saya telah mengembangkan kemampuan dalam membangun sistem informasi
                        perpustakaan, aplikasi media sosial, dan platform manajemen pendakian gunung.
                    </p>
                    <div class="about-stats">
                        <div class="stat-card">
                            <div class="stat-number">3+</div>
                            <div class="stat-label">Projects</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">8+</div>
                            <div class="stat-label">Tech Stack</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">1+</div>
                            <div class="stat-label">Tahun Belajar</div>
                        </div>
                    </div>
                </div>

                <div class="about-visual reveal">
                    <div class="code-window">
                        <div class="code-window-header">
                            <div class="code-dot red"></div>
                            <div class="code-dot yellow"></div>
                            <div class="code-dot green"></div>
                            <span class="code-window-title">edisyah.js</span>
                        </div>
                        <div class="code-window-body">
                            <div class="code-line">
                                <span class="code-line-number">1</span>
                                <span><span class="code-keyword">const</span> <span class="code-variable">edisyah</span>
                                    <span class="code-bracket">=</span> <span class="code-bracket">{</span></span>
                            </div>
                            <div class="code-line">
                                <span class="code-line-number">2</span>
                                <span>&nbsp;&nbsp;<span class="code-property">role</span>: <span
                                        class="code-string">"Web Developer"</span>,</span>
                            </div>
                            <div class="code-line">
                                <span class="code-line-number">3</span>
                                <span>&nbsp;&nbsp;<span class="code-property">campus</span>: <span
                                        class="code-string">"Teknik Informatika"</span>,</span>
                            </div>
                            <div class="code-line">
                                <span class="code-line-number">4</span>
                                <span>&nbsp;&nbsp;<span class="code-property">skills</span>: <span
                                        class="code-bracket">[</span><span class="code-string">"PHP"</span>, <span
                                        class="code-string">"MySQL"</span><span class="code-bracket">]</span>,</span>
                            </div>
                            <div class="code-line">
                                <span class="code-line-number">5</span>
                                <span>&nbsp;&nbsp;<span class="code-property">passion</span>: <span
                                        class="code-string">"Building things"</span>,</span>
                            </div>
                            <div class="code-line">
                                <span class="code-line-number">6</span>
                                <span>&nbsp;&nbsp;<span class="code-property">hireable</span>: <span
                                        class="code-keyword">true</span></span>
                            </div>
                            <div class="code-line">
                                <span class="code-line-number">7</span>
                                <span><span class="code-bracket">}</span>;</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="section" id="skill">
        <div class="section-inner">
            <div class="section-header reveal">
                <div class="section-label">
                    <i data-lucide="zap"></i>
                    Keahlian
                </div>
                <h2 class="section-title">Tech Stack & Skills</h2>
                <p class="section-subtitle">
                    Teknologi yang saya gunakan untuk membangun aplikasi web.
                </p>
            </div>

            <div class="skills-grid">
                <div class="skill-card reveal">
                    <div class="skill-icon frontend">
                        <i data-lucide="layout"></i>
                    </div>
                    <h3>Frontend</h3>
                    <p>Membangun antarmuka yang responsif dan menarik.</p>
                    <div class="skill-tags">
                        <span class="skill-tag">HTML5</span>
                        <span class="skill-tag">CSS3</span>
                        <span class="skill-tag">JavaScript</span>
                        <span class="skill-tag">Bootstrap</span>
                    </div>
                </div>

                <div class="skill-card reveal">
                    <div class="skill-icon backend">
                        <i data-lucide="server"></i>
                    </div>
                    <h3>Backend</h3>
                    <p>Membangun logika server-side yang efisien dan aman.</p>
                    <div class="skill-tags">
                        <span class="skill-tag">PHP</span>
                        <span class="skill-tag">Laravel</span>
                        <span class="skill-tag">REST API</span>
                    </div>
                </div>

                <div class="skill-card reveal">
                    <div class="skill-icon database">
                        <i data-lucide="database"></i>
                    </div>
                    <h3>Database</h3>
                    <p>Merancang dan mengelola basis data yang terstruktur.</p>
                    <div class="skill-tags">
                        <span class="skill-tag">MySQL</span>
                        <span class="skill-tag">SQL Query</span>
                        <span class="skill-tag">Database Design</span>
                    </div>
                </div>

                <div class="skill-card reveal">
                    <div class="skill-icon tools">
                        <i data-lucide="wrench"></i>
                    </div>
                    <h3>Tools & Others</h3>
                    <p>Tools pendukung untuk workflow development.</p>
                    <div class="skill-tags">
                        <span class="skill-tag">Git</span>
                        <span class="skill-tag">GitHub</span>
                        <span class="skill-tag">VS Code</span>
                        <span class="skill-tag">XAMPP</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section class="section" id="project">
        <div class="section-inner">
            <div class="section-header reveal">
                <div class="section-label">
                    <i data-lucide="folder-open"></i>
                    Portfolio
                </div>
                <h2 class="section-title">Project Terbaru</h2>
                <p class="section-subtitle">
                    Beberapa project yang telah saya kerjakan.
                </p>
            </div>

            <div class="projects-grid">
                <div class="project-card reveal">
                    <div class="project-thumbnail">
                        <div class="project-thumbnail-bg purple">
                            <i data-lucide="book-open" style="width:64px;height:64px;color:rgba(255,255,255,0.3)"></i>
                        </div>
                        <span class="project-status completed">Selesai</span>
                    </div>
                    <div class="project-body">
                        <h3>Sistem Informasi Perpustakaan</h3>
                        <p>Aplikasi lengkap untuk mengelola data buku, anggota, dan transaksi peminjaman dengan
                            dashboard admin.</p>
                        <div class="project-tech">
                            <span>Laravel</span>
                            <span>PHP</span>
                            <span>MySQL</span>
                            <span>Bootstrap</span>
                        </div>
                        <div class="project-links">
                            <a href="https://github.com/Ediswar03/Perpustakaan_Digital.git" target="_blank"
                                rel="noopener noreferrer" class="btn btn-primary btn-sm">
                                <i data-lucide="github"></i>
                                GitHub
                            </a>
                            <a href="#" class="btn btn-secondary btn-sm"
                                onclick="showToast('Demo belum tersedia'); return false;">
                                <i data-lucide="external-link"></i>
                                Live Demo
                            </a>
                        </div>
                    </div>
                </div>

                <div class="project-card reveal">
                    <div class="project-thumbnail">
                        <div class="project-thumbnail-bg blue">
                            <i data-lucide="message-circle"
                                style="width:64px;height:64px;color:rgba(255,255,255,0.3)"></i>
                        </div>
                        <span class="project-status completed">Selesai</span>
                    </div>
                    <div class="project-body">
                        <h3>Aplikasi Media Sosial</h3>
                        <p>Platform media sosial interaktif dengan fitur posting, chat real-time, stories, like &
                            comment, serta pencarian canggih.</p>
                        <div class="project-tech">
                            <span>Laravel</span>
                            <span>Livewire</span>
                            <span>TailwindCSS</span>
                            <span>MySQL</span>
                        </div>
                        <div class="project-links">
                            <a href="https://github.com/Ediswar03/app-media-Sosial.git" target="_blank"
                                rel="noopener noreferrer" class="btn btn-primary btn-sm">
                                <i data-lucide="github"></i>
                                GitHub
                            </a>
                            <a href="#" class="btn btn-secondary btn-sm"
                                onclick="showToast('Demo belum tersedia'); return false;">
                                <i data-lucide="external-link"></i>
                                Live Demo
                            </a>
                        </div>
                    </div>
                </div>

                <div class="project-card reveal">
                    <div class="project-thumbnail">
                        <div class="project-thumbnail-bg teal">
                            <i data-lucide="mountain" style="width:64px;height:64px;color:rgba(255,255,255,0.3)"></i>
                        </div>
                        <span class="project-status completed">Selesai</span>
                    </div>
                    <div class="project-body">
                        <h3>Sistem Informasi dan Manajemen Pendakian Gunung</h3>
                        <p>Platform terintegrasi untuk pendataan, reservasi online, dan panduan keselamatan pendakian
                            gunung dengan informasi real-time.</p>
                        <div class="project-tech">
                            <span>PHP</span>
                            <span>MySQL</span>
                            <span>Bootstrap</span>
                        </div>
                        <div class="project-links">
                            <a href="https://github.com/Ediswar03/Sistem-Informasi-dan-Manajemen-Pendakian-Gunung.git"
                                target="_blank" rel="noopener noreferrer" class="btn btn-primary btn-sm">
                                <i data-lucide="github"></i>
                                GitHub
                            </a>
                            <a href="#" class="btn btn-secondary btn-sm"
                                onclick="showToast('Demo belum tersedia'); return false;">
                                <i data-lucide="external-link"></i>
                                Live Demo
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="section" id="kontak">
        <div class="section-inner">
            <div class="section-header reveal">
                <div class="section-label">
                    <i data-lucide="send"></i>
                    Kontak
                </div>
                <h2 class="section-title">Hubungi Saya</h2>
                <p class="section-subtitle">
                    Tertarik untuk berkolaborasi? Jangan ragu untuk menghubungi saya.
                </p>
            </div>

            <div class="contact-grid">
                <div class="contact-info reveal">
                    <h3>Mari Terhubung</h3>
                    <p>
                        Saya selalu terbuka untuk diskusi tentang project baru,
                        kesempatan kolaborasi, atau sekadar berbagi ide tentang teknologi.
                    </p>
                    <div class="contact-links">
                        <a href="https://wa.me/6285219484432" target="_blank" rel="noopener noreferrer"
                            class="contact-link">
                            <div class="contact-link-icon whatsapp">
                                <i data-lucide="message-circle"></i>
                            </div>
                            <div class="contact-link-text">
                                <span class="contact-link-label">WhatsApp</span>
                                <span class="contact-link-value">085219484432</span>
                            </div>
                            <i data-lucide="arrow-right" class="arrow"></i>
                        </a>
                        <a href="https://github.com/Ediswar03" target="_blank" rel="noopener noreferrer"
                            class="contact-link">
                            <div class="contact-link-icon github">
                                <i data-lucide="github"></i>
                            </div>
                            <div class="contact-link-text">
                                <span class="contact-link-label">GitHub</span>
                                <span class="contact-link-value">Ediswar03</span>
                            </div>
                            <i data-lucide="arrow-right" class="arrow"></i>
                        </a>
                        <a href="https://www.linkedin.com/in/edisyah-putra-waruwu-edisyah-681a52323/" target="_blank"
                            rel="noopener noreferrer" class="contact-link">
                            <div class="contact-link-icon linkedin">
                                <i data-lucide="linkedin"></i>
                            </div>
                            <div class="contact-link-text">
                                <span class="contact-link-label">LinkedIn</span>
                                <span class="contact-link-value">edisyah-putra-waruwu-edisyah</span>
                            </div>
                            <i data-lucide="arrow-right" class="arrow"></i>
                        </a>
                    </div>
                </div>

                <div class="contact-form reveal">
                    <h3>Kirim Pesan</h3>
                    <form id="contactForm" onsubmit="handleFormSubmit(event)">
                        <div class="form-group">
                            <label for="name">Nama Lengkap</label>
                            <input type="text" id="name" name="name" placeholder="Masukkan nama Anda" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" name="email" placeholder="contoh@email.com" required>
                        </div>
                        <div class="form-group">
                            <label for="message">Pesan</label>
                            <textarea id="message" name="message" placeholder="Tulis pesan Anda di sini..."
                                required></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary form-btn">
                            <i data-lucide="send"></i>
                            Kirim Pesan
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-inner">
            <div class="footer-left">
                <div class="footer-logo">Edisyah.</div>
                <p class="footer-copy">&copy; 2026 Edisyah. All rights reserved.</p>
            </div>
            <div class="footer-socials">
                <a href="https://wa.me/6285219484432" target="_blank" rel="noopener noreferrer"
                    class="footer-social-btn" aria-label="WhatsApp">
                    <i data-lucide="message-circle"></i>
                </a>
                <a href="https://github.com/Ediswar03" target="_blank" rel="noopener noreferrer"
                    class="footer-social-btn" aria-label="GitHub">
                    <i data-lucide="github"></i>
                </a>
                <a href="https://www.linkedin.com/in/edisyah-putra-waruwu-edisyah-681a52323/" target="_blank"
                    rel="noopener noreferrer" class="footer-social-btn" aria-label="LinkedIn">
                    <i data-lucide="linkedin"></i>
                </a>
            </div>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <button class="back-to-top" id="backToTop" aria-label="Back to top" onclick="scrollToSection('hero')">
        <i data-lucide="chevron-up"></i>
    </button>

    <!-- Toast Notification -->
    <div class="toast" id="toast">
        <div class="toast-icon">
            <i data-lucide="check"></i>
        </div>
        <span id="toastMessage">Pesan berhasil dikirim!</span>
    </div>

    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // ============ NAVBAR SCROLL EFFECT ============
        const navbar = document.getElementById('navbar');
        const backToTop = document.getElementById('backToTop');
        const sections = document.querySelectorAll('.section, .hero');
        const navLinksAll = document.querySelectorAll('.nav-links a');

        window.addEventListener('scroll', () => {
            // Navbar background
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }

            // Back to top button
            if (window.scrollY > 500) {
                backToTop.classList.add('visible');
            } else {
                backToTop.classList.remove('visible');
            }

            // Active nav link based on scroll position
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 120;
                if (window.scrollY >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            navLinksAll.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });

        // ============ MOBILE MENU ============
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');

        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('open');
        });

        function closeMenu() {
            navLinks.classList.remove('open');
        }

        // ============ SMOOTH SCROLL ============
        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) {
                el.scrollIntoView({ behavior: 'smooth' });
                closeMenu();
            }
        }

        // ============ REVEAL ON SCROLL ============
        const revealElements = document.querySelectorAll('.reveal');

        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        });

        revealElements.forEach(el => revealObserver.observe(el));

        // ============ TOAST NOTIFICATION ============
        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastMessage = document.getElementById('toastMessage');
            toastMessage.textContent = message;
            toast.classList.add('show');

            setTimeout(() => {
                toast.classList.remove('show');
            }, 3000);
        }

        // ============ CONTACT FORM ============
        function handleFormSubmit(e) {
            e.preventDefault();

            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const message = document.getElementById('message').value;

            // Open mailto with pre-filled data
            const subject = encodeURIComponent(`Pesan dari ${name} - Portfolio`);
            const body = encodeURIComponent(`Nama: ${name}\nEmail: ${email}\n\nPesan:\n${message}`);
            window.location.href = `mailto:edisyah@email.com?subject=${subject}&body=${body}`;

            showToast('Membuka email client...');

            // Reset form
            document.getElementById('contactForm').reset();
        }
    </script>
</body>

</html>
