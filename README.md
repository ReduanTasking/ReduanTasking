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
      color: #ffffff;
      /* Uses your uploaded image filename 8884.jpg */
      background: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), url('8884.jpg') no-repeat center center fixed;
      background-size: cover;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Right-to-left scrolling ticker */
    .ticker {
      background-color: rgba(17, 24, 39, 0.85);
      color: #f9fafb;
      overflow: hidden;
      white-space: nowrap;
      padding: 12px 0;
      font-weight: bold;
      backdrop-filter: blur(5px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .ticker-text {
      display: inline-block;
      padding-left: 100%;
      animation: scroll-left 16s linear infinite;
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
      max-width: 900px;
      width: 100%;
      margin: 0 auto;
      padding: 24px 20px;
    }

    header {
      text-align: center;
      margin-top: 20px;
    }

    header h1 {
      font-size: 2.8rem;
      margin-bottom: 6px;
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
    }

    header p {
      font-size: 1.1rem;
      color: #e5e7eb;
      text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.8);
    }

    main {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
      padding-top: 20px;
      flex-grow: 1;
      align-items: start;
    }

    section {
      background: rgba(17, 24, 39, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-radius: 12px;
      padding: 24px;
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      box-shadow: 0 4px 30px rgba(0, 0, 0, 0.4);
    }

    /* Interactive About Me styling */
    #about {
      cursor: pointer;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    #about:hover {
      transform: translateY(-2px);
      border-color: rgba(255, 255, 255, 0.4);
    }

    .about-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid rgba(255, 255, 255, 0.2);
      padding-bottom: 8px;
      margin-bottom: 12px;
    }

    .about-header h2 {
      border-bottom: none;
      padding-bottom: 0;
      margin-bottom: 0;
    }

    .toggle-hint {
      font-size: 0.85rem;
      color: #93c5fd;
      font-weight: normal;
    }

    #about-content {
      display: none;
      margin-top: 10px;
      color: #f3f4f6;
      animation: fadeIn 0.3s ease-in-out;
    }

    #about-content.open {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    section h2 {
      font-size: 1.4rem;
      margin-bottom: 14px;
      border-bottom: 2px solid rgba(255, 255, 255, 0.2);
      padding-bottom: 8px;
    }

    ul, ol {
      padding-left: 20px;
    }

    li {
      margin-bottom: 8px;
    }

    .hierarchy-list {
      margin-top: 8px;
      padding-left: 18px;
      list-style-type: disc;
      font-size: 0.95rem;
    }

    .hierarchy-list a {
      color: #93c5fd;
      text-decoration: none;
    }

    .hierarchy-list a:hover {
      text-decoration: underline;
      color: #bfdbfe;
    }

    footer {
      text-align: center;
      font-size: 0.9rem;
      color: #d1d5db;
      text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8);
      margin-top: auto;
    }
  </style>
</head>
<body>
  <div class="ticker" aria-label="Welcome announcement">
    <span class="ticker-text">Assalamualaikum everyone. Welcome to my new portfolio.</span>
  </div>

  <header>
    <h1>Reduan Tasking</h1>
    <p>Student / Math &amp; IT Enthusiast</p>
  </header>

  <main>
    <section id="about" role="button" tabindex="0" aria-expanded="false">
      <div class="about-header">
        <h2>About Me</h2>
        <span class="toggle-hint" id="about-hint">Click to view</span>
      </div>
      <div id="about-content">
        <p>
          My name is Reduan Ahammed,<br>
          studied at Rajshahi Cantonment Public School &amp; College.<br>
          I'm at eleven standard, section: Kadam, roll:034<br>
          I'm from Lalpur, Natore.<br>
          I'm very addicted at math &amp; IT and I want to something for the nation.
        </p>
      </div>
    </section>

    <section id="skills">
      <h2>Skills</h2>
      <ul>
        <li>Engineering drawing</li>
        <li>Equation solving</li>
        <li>Making things with electrical equipments</li>
        <li>Programming</li>
      </ul>
    </section>

    <section id="projects">
      <h2>Projects</h2>
      <ol>
        <li>
          <strong>Introduction of world in order</strong>
          <ul class="hierarchy-list">
            <li><strong>Earth:</strong> <a href="https://science.nasa.gov/earth/" target="_blank" rel="noopener noreferrer">NASA Earth Science</a></li>
            <li><strong>Continent (Asia):</strong> <a href="https://en.wikipedia.org/wiki/Asia" target="_blank" rel="noopener noreferrer">Wikipedia - Asia</a></li>
            <li><strong>Subcontinent (Indian Subcontinent):</strong> <a href="https://en.wikipedia.org/wiki/Indian_subcontinent" target="_blank" rel="noopener noreferrer">Wikipedia - Indian Subcontinent</a></li>
            <li><strong>Country (Bangladesh):</strong> <a href="https://bangladesh.gov.bd/" target="_blank" rel="noopener noreferrer">Bangladesh National Portal</a></li>
            <li><strong>Division (Rajshahi):</strong> <a href="http://www.rajshahidiv.gov.bd/" target="_blank" rel="noopener noreferrer">Rajshahi Division Portal</a></li>
            <li><strong>District (Natore):</strong> <a href="http://www.natore.gov.bd/" target="_blank" rel="noopener noreferrer">Natore District Portal</a></li>
            <li><strong>Upazila (Lalpur):</strong> <a href="http://lalpur.natore.gov.bd/" target="_blank" rel="noopener noreferrer">Lalpur Upazila Portal</a></li>
          </ul>
        </li>
      </ol>
    </section>

    <section id="contact">
      <h2>Contact</h2>
      <p>Email: reduan@example.com</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Reduan Tasking. All rights reserved.</p>
  </footer>

  <script>
    const aboutCard = document.getElementById('about');
    const aboutContent = document.getElementById('about-content');
    const aboutHint = document.getElementById('about-hint');

    function toggleAbout() {
      const isOpen = aboutContent.classList.toggle('open');
      aboutCard.setAttribute('aria-expanded', isOpen);
      aboutHint.textContent = isOpen ? 'Click to hide' : 'Click to view';
    }

    aboutCard.addEventListener('click', toggleAbout);
    aboutCard.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        toggleAbout();
      }
    });
  </script>
</body>
</html>
