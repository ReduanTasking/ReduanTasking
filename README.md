<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reduan Tasking</title>
    <!-- Google Fonts for modern typography -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Reset & Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            position: relative;
            min-height: 100vh;
            color: #1e293b;
            line-height: 1.65;
            background-color: #d8f3dc;
        }

        /* Full-Page Background Image with Soft Light Overlay for Readability */
        body::before {
            content: "";
            position: fixed;
            inset: 0;
            background-image:
                linear-gradient(rgba(248, 250, 252, 0.72), rgba(220, 252, 231, 0.78)),
                url('8884.jpg');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            z-index: -1;
        }

        /* Right-to-Left Marquee Banner (Light Paste Color) */
        .marquee-container {
            background-color: #c8f7dc; /* Light paste background */
            color: #065f46;
            padding: 10px 0;
            overflow: hidden;
            white-space: nowrap;
            border-bottom: 1px solid #99e2b4;
            font-weight: 600;
            font-size: 0.95rem;
        }

        .marquee-track {
            display: inline-flex;
            width: max-content;
            animation: scroll-right-to-left 20s linear infinite;
        }

        .marquee-container:hover .marquee-track {
            animation-play-state: paused;
        }

        .marquee-text {
            padding-right: 4rem;
        }

        @keyframes scroll-right-to-left {
            0% {
                transform: translateX(0%);
            }
            100% {
                transform: translateX(-50%);
            }
        }

        /* Navigation Bar */
        header {
            background: rgba(255, 255, 255, 0.78);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.6);
            box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
        }

        nav {
            max-width: 1100px;
            margin: auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
        }

        .logo {
            font-size: 1.45rem;
            font-weight: 700;
            color: #0f766e;
            text-decoration: none;
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: #1e293b;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #0d9488;
        }

        /* Hero Section */
        .hero {
            max-width: 1100px;
            margin: auto;
            padding: 4.5rem 2rem 3rem;
            display: flex;
            justify-content: center;
        }

        .hero-card {
            background: rgba(255, 255, 255, 0.76);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.85);
            border-radius: 20px;
            padding: 3rem 2.5rem;
            max-width: 780px;
            width: 100%;
            text-align: center;
            box-shadow: 0 12px 32px rgba(15, 23, 42, 0.1);
        }

        .hero-badge {
            display: inline-block;
            background-color: #d1fae5;
            color: #065f46;
            padding: 0.4rem 1rem;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 1rem;
        }

        .hero h1 {
            font-size: 2.8rem;
            font-weight: 700;
            color: #0f172a;
            margin-bottom: 0.6rem;
        }

        .hero h1 span {
            color: #0d9488;
        }

        .hero-subtitle {
            font-size: 1.05rem;
            font-weight: 600;
            color: #334155;
            margin-bottom: 1rem;
        }

        .hero p {
            max-width: 620px;
            margin: 0 auto 2rem;
            color: #334155;
            font-size: 1rem;
        }

        .btn-group {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn {
            display: inline-block;
            background-color: #0d9488;
            color: #ffffff;
            padding: 0.8rem 1.8rem;
            border-radius: 10px;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s ease, transform 0.2s ease;
        }

        .btn:hover {
            background-color: #0f766e;
            transform: translateY(-2px);
        }

        .btn-outline {
            background-color: rgba(255, 255, 255, 0.85);
            color: #0f172a;
            border: 1px solid #cbd5e1;
        }

        .btn-outline:hover {
            background-color: #ffffff;
        }

        /* Section Common Styles */
        section {
            max-width: 1100px;
            margin: auto;
            padding: 3rem 2rem;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 0.4rem;
            color: #0f172a;
        }

        .section-subtitle {
            text-align: center;
            color: #334155;
            margin-bottom: 2.2rem;
            font-weight: 500;
        }

        /* About Me Section */
        .about-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2rem;
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.78);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.85);
            padding: 2rem;
            border-radius: 16px;
            box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
        }

        .glass-card h3 {
            font-size: 1.25rem;
            color: #0f172a;
            margin-bottom: 1rem;
        }

        .intro-text {
            color: #1e293b;
            font-size: 1rem;
        }

        .info-list {
            list-style: none;
            display: grid;
            gap: 0.75rem;
            margin-bottom: 1.5rem;
        }

        .info-list li {
            background: rgba(241, 245, 249, 0.85);
            padding: 0.65rem 1rem;
            border-radius: 10px;
            color: #1e293b;
            font-size: 0.95rem;
        }

        .info-list strong {
            color: #0f766e;
        }

        .skills-container {
            display: flex;
            flex-wrap: wrap;
            gap: 0.65rem;
        }

        .skill-tag {
            background-color: #d1fae5;
            color: #065f46;
            padding: 0.45rem 0.95rem;
            border-radius: 8px;
            font-size: 0.88rem;
            font-weight: 600;
        }

        /* Projects Grid */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 1.75rem;
        }

        .project-card {
            background: rgba(255, 255, 255, 0.78);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.85);
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
            transition: transform 0.3s ease;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .project-banner {
            height: 130px;
            background: linear-gradient(135deg, rgba(153, 246, 228, 0.9), rgba(94, 234, 212, 0.9));
            display: flex;
            align-items: center;
            justify-content: center;
            color: #065f46;
            font-weight: 700;
            font-size: 1.15rem;
        }

        .project-content {
            padding: 1.5rem;
        }

        .project-content h3 {
            margin-bottom: 0.5rem;
            color: #0f172a;
        }

        .project-content p {
            color: #334155;
            font-size: 0.95rem;
        }

        /* Contact Section */
        .contact-box {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.85);
            padding: 2.5rem 2rem;
            border-radius: 16px;
            text-align: center;
            box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
        }

        .contact-info {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1.25rem;
            margin-top: 1.25rem;
        }

        .contact-item {
            background: rgba(241, 245, 249, 0.9);
            padding: 0.75rem 1.35rem;
            border-radius: 10px;
            font-weight: 500;
            color: #1e293b;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 1.75rem;
            background: rgba(15, 23, 42, 0.88);
            backdrop-filter: blur(8px);
            color: #e2e8f0;
            font-size: 0.9rem;
            margin-top: 2.5rem;
        }

        /* Responsive Adjustments */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.1rem;
            }
            .nav-links {
                gap: 1rem;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>

    <!-- Right-to-Left Marquee Banner -->
    <div class="marquee-container">
        <div class="marquee-track">
            <span class="marquee-text">Assalamualaikum everyone. Welcome to my new portfolio.</span>
            <span class="marquee-text">Assalamualaikum everyone. Welcome to my new portfolio.</span>
            <span class="marquee-text">Assalamualaikum everyone. Welcome to my new portfolio.</span>
        </div>
    </div>

    <!-- Navigation -->
    <header>
        <nav>
            <a href="#" class="logo">Reduan Tasking</a>
            <ul class="nav-links">
                <li><a href="#about">About Me</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <div class="hero">
        <div class="hero-card">
            <span class="hero-badge">Math &bull; IT &bull; Future Builder</span>
            <h1>Hi, I'm <span>Reduan Tasking</span></h1>
            <div class="hero-subtitle">Reduan Ahammed &mdash; Student, Math &amp; IT Enthusiast</div>
            <p>
                Passionate about mathematics, information technology, and creating meaningful solutions to do something better for my country.
            </p>
            <div class="btn-group">
                <a href="#about" class="btn">About Me</a>
                <a href="#contact" class="btn btn-outline">Get In Touch</a>
            </div>
        </div>
    </div>

    <!-- About Me Section -->
    <section id="about">
        <h2 class="section-title">About Me</h2>
        <p class="section-subtitle">My introduction, academic details, and vision.</p>

        <div class="about-grid">
            <!-- Introduction Card -->
            <div class="glass-card">
                <h3>Introduction</h3>
                <p class="intro-text">
                    I'm Reduan Ahammed,<br>
                    studied at Rajshahi Cantonment Public School &amp; College.<br>
                    Standard: Eleven Section: kadam Roll:034<br>
                    I'm from Lalpur, Natore.<br>
                    I'm addicted in math and IT and I have a great fascination to do something better for my country
                </p>
            </div>

            <!-- Academic Profile & Interests Card -->
            <div class="glass-card">
                <h3>Profile &amp; Passions</h3>
                <ul class="info-list">
                    <li><strong>Name:</strong> Reduan Ahammed (Reduan Tasking)</li>
                    <li><strong>Institution:</strong> Rajshahi Cantonment Public School &amp; College</li>
                    <li><strong>Class / Section / Roll:</strong> Standard: Eleven &bull; Section: kadam &bull; Roll: 034</li>
                    <li><strong>Hometown:</strong> Lalpur, Natore</li>
                    <li><strong>Goal:</strong> Doing something better for my country through Math &amp; IT</li>
                </ul>
                <div class="skills-container">
                    <span class="skill-tag">Mathematics</span>
                    <span class="skill-tag">Information Technology (IT)</span>
                    <span class="skill-tag">Problem Solving</span>
                    <span class="skill-tag">Web &amp; Tech</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2 class="section-title">Projects &amp; Initiatives</h2>
        <p class="section-subtitle">Ideas and builds driven by curiosity in math, technology, and impact.</p>

        <div class="projects-grid">
            <div class="project-card">
                <div class="project-banner">Math &amp; Logic</div>
                <div class="project-content">
                    <h3>Analytical Problem Solving</h3>
                    <p>Exploring mathematical reasoning, logical patterns, and structured problem-solving methods.</p>
                </div>
            </div>

            <div class="project-card">
                <div class="project-banner">IT &amp; Web</div>
                <div class="project-content">
                    <h3>Personal Portfolio &amp; Web Builds</h3>
                    <p>Designing clean, responsive web pages and learning modern information technology tools.</p>
                </div>
            </div>

            <div class="project-card">
                <div class="project-banner">Impact Vision</div>
                <div class="project-content">
                    <h3>Better Future for My Country</h3>
                    <p>Focused on growing skills in tech and innovation to contribute positively to society and my nation.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="contact-box">
            <h2 class="section-title">Contact</h2>
            <p class="section-subtitle" style="margin-bottom: 1rem;">Connect with Reduan Ahammed from Lalpur, Natore.</p>

            <div class="contact-info">
                <div class="contact-item">🎓 Rajshahi Cantonment Public School &amp; College</div>
                <div class="contact-item">📍 Lalpur, Natore</div>
                <div class="contact-item">✉️ reduantasking@example.com</div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Reduan Tasking (Reduan Ahammed). All Rights Reserved.</p>
    </footer>

</body>
</html>
