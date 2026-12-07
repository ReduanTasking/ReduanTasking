<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Reduan Tasking</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #1f2937;
      background-color: #f9fafb;
    }

    /* Right-to-left scrolling ticker */
    .ticker {
      background-color: #111827;
      color: #f9fafb;
      overflow: hidden;
      white-space: nowrap;
      padding: 10px 0;
      font-weight: bold;
    }

    .ticker-text {
      display: inline-block;
      padding-left: 100%;
      animation: scroll-left 14s linear infinite;
    }

    .ticker:hover .ticker-text {
      animation-play-state: paused;
    }

    @keyframes scroll-left {
      0% {
        transform: translateX(0%);
      }
      100% {
        transform: translateX(-100%);
      }
    }

    header, main, footer {
      max-width: 820px;
      margin: 0 auto;
      padding: 24px 20px;
    }

    header h1 {
      font-size: 2rem;
      margin-bottom: 6px;
    }

    section {
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 8px;
      padding: 20px;
      margin-bottom: 18px;
    }

    section h2 {
      font-size: 1.25rem;
      margin-bottom: 10px;
    }

    ul {
      padding-left: 20px;
    }

    footer {
      text-align: center;
      font-size: 0.9rem;
      color: #6b7280;
    }
  </style>
</head>
<body>
  <div class="ticker" aria-label="Welcome announcement">
    <span class="ticker-text">Assalamualaikum everyone. Welcome to my new portfolio.</span>
  </div>

  <header>
    <h1>Reduan Tasking</h1>
    <p>Student / Developer / Creator</p>
  </header>

  <main>
    <section id="about">
      <h2>About Me</h2>
      <p>Write a short introduction about who you are, what you are learning, and what you enjoy building.</p>
    </section>

    <section id="skills">
      <h2>Skills</h2>
      <ul>
        <li>HTML &amp; CSS</li>
        <li>Add your skills here</li>
      </ul>
    </section>

    <section id="projects">
      <h2>Projects</h2>
      <ul>
        <li><strong>Project One:</strong> Brief description of what you built.</li>
        <li><strong>Project Two:</strong> Brief description of what you built.</li>
      </ul>
    </section>

    <section id="contact">
      <h2>Contact</h2>
      <p>Email: reduan@example.com</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Reduan Tasking. All rights reserved.</p>
  </footer>
</body>
</html>
