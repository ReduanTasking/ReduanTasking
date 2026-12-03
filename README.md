<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reduan Tasking</title>
    <style>
        /* CSS Variables for easy customization */
        :root {
            --primary-color: #f59e0b; /* Warm sunset amber */
            --primary-dark: #d97706;
            --card-bg: rgba(255, 255, 255, 0.92); /* Slightly transparent white */
            --text-main: #0f172a;
            --text-muted: #475569;
            --border-color: #e2e8f0;
        }

        /* Reset & Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            color: var(--text-main);
            line-height: 1.6;
            /* Background Photo Setup */
            background-image: linear-gradient(rgba(15, 23, 42, 0.55), rgba(15, 23, 42, 0.65)), url('background.jpg');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            background-repeat: no-repeat;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* Navigation */
        header {
            background-color: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(8px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav {
            max-width: 1100px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.35rem;
            font-weight: 700;
            color: var(--primary-color);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            font-weight: 500;
            color: #f8fafc;
            transition: color 0.2s;
        }

        .nav-links a:hover {
            color: var(--primary-color);
        }

        /* Sections General */
        section {
            max-width: 1100px;
            margin: 0 auto;
            padding: 5rem 2rem;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 2rem;
            text-align: center;
            color: #ffffff;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
        }

        /* Hero Section */
        #hero {
            text-align: center;
            padding: 8rem 2rem;
            color: #ffffff;
        }

        #hero h1 {
            font-size: 3.25rem;
            margin-bottom: 1rem;
            line-height: 1.2;
            text-shadow: 0 2px 8px rgba(0, 0, 0, 0.6);
        }

        #hero span {
            color: var(--primary-color);
        }

        #hero p {
            font-size: 1.25rem;
            color: #e2e8f0;
            max-width: 600px;
            margin: 0 auto 2rem;
            text-shadow: 0 1px 4px rgba(0, 0, 0, 0.6);
        }

        .btn {
            display: inline-block;
            background-color: var(--primary-color);
            color: #ffffff;
            padding: 0.75rem 1.75rem;
            border-radius: 0.5rem;
            font-weight: 600;
            transition: background-color 0.2s, transform 0.2s;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2);
        }

        .btn:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
        }

        /* About Section */
        .about-content {
            background-color: var(--card-bg);
            padding: 2.5rem;
            border-radius: 0.75rem;
            border: 1px solid var(--border-color);
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
            color: var(--text-muted);
            font-size: 1.1rem;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        /* Skills Section */
        .skills-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 1rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .skill-tag {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 0.75rem 1.5rem;
            border-radius: 2rem;
            font-weight: 600;
            color: var(--text-main);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.15);
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .project-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 0.75rem;
            padding: 1.75rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s, box-shadow 0.2s;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        .project-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
        }

        .project-card h3 {
            margin-bottom: 0.75rem;
            font-size: 1.25rem;
        }

        .project-card p {
            color: var(--text-muted);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }

        .project-link {
            color: var(--primary-dark);
            font-weight: 600;
            font-size: 0.95rem;
        }

        .project-link:hover {
            text-decoration: underline;
        }

        /* Contact Section */
        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            background-color: var(--card-bg);
            padding: 2.5rem;
            border-radius: 0.75rem;
            border: 1px solid var(--border-color);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        .form-group {
            margin-bottom: 1.25rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid var(--border-color);
            border-radius: 0.5rem;
            font-family: inherit;
            font-size: 1rem;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        button[type="submit"] {
            width: 100%;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 2rem;
            color: #e2e8f0;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            background-color: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(8px);
        }

        .social-links {
            margin-bottom: 1rem;
            display: flex;
            justify-content: center;
            gap: 1.5rem;
        }

        .social-links a {
            color: var(--primary-color);
            font-weight: 500;
        }

        /* Mobile Adjustments */
        @media (max-width: 600px) {
            #hero h1 {
                font-size: 2.25rem;
            }
            .nav-links {
                gap: 1rem;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <header>
        <nav>
            <a href="#" class="logo">Reduan Tasking</a>
            <ul class="nav-links">
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="hero">
        <h1>Hi, I'm <span>Reduan Ahammed</span></h1>
        <p>Welcome to Reduan Tasking. I am passionate about building clean, creative, and user-friendly digital experiences.</p>
        <a href="#projects" class="btn">View My Work</a>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2>About Me</h2>
        <div class="about-content">
            <p>
                Hello! I am Reduan Ahammed. I enjoy turning ideas into reality through modern web development and creative problem-solving. When I'm not working on new projects, you can find me exploring technology, photography, and learning new skills.
            </p>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <h2>My Skills</h2>
        <div class="skills-grid">
            <div class="skill-tag">HTML5</div>
            <div class="skill-tag">CSS3</div>
            <div class="skill-tag">JavaScript</div>
            <div class="skill-tag">Responsive Design</div>
            <div class="skill-tag">Web Development</div>
            <div class="skill-tag">Creative Design</div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2>Featured Projects</h2>
        <div class="projects-grid">
            <!-- Project 1 -->
            <div class="project-card">
                <div>
                    <h3>Project One Title</h3>
                    <p>A brief description of what this project does, the problem it solves, and the technologies used to build it.</p>
                </div>
