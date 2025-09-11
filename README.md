<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Student Portfolio + Quiz + Blog</title>
  <link rel="stylesheet" href="style.css">  <!-- Portfolio Styles -->  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f9f9f9;
      color: #333;
    }
    header, footer {
      background: #333;
      color: #fff;
      padding: 1rem;
      text-align: center;
    }
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .navbar ul {
      list-style: none;
      display: flex;
      gap: 20px;
    }
    .navbar a { color: white; text-decoration: none; }
    .hero { text-align: center; padding: 50px 20px; background: #007bff; color: white; }
    .about, .projects, .contact, .quiz, .blog { padding: 40px 20px; }
    .about-content { display: flex; gap: 20px; align-items: center; }
    .about img { width: 200px; border-radius: 10px; }
    .project-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px,1fr)); gap: 20px; }
    .project-card { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 5px rgba(0,0,0,0.1); }
    form input, form textarea, form button {
      display: block;
      width: 100%;
      margin-bottom: 10px;
      padding: 10px;
    }
    form button { background: #007bff; color: white; border: none; border-radius: 5px; }
  </style>  <!-- Quiz Styles -->  <style>
    .quiz-container {
      max-width: 700px;
      margin: auto;
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    .quiz-container h1 { text-align: center; color: #007bff; }
    .question { margin-bottom: 20px; }
    .question pre { background: #eee; padding: 10px; border-radius: 5px; overflow-x: auto; }
    .options label {
      display: block; margin: 5px 0; padding: 8px;
      border: 1px solid #ccc; border-radius: 5px; cursor: pointer;
    }
    .quiz-container button { display: block; margin: 20px auto; padding: 10px 20px; background: #007bff; color: white; border: none; border-radius: 5px; font-size: 16px; }
    #result { text-align: center; font-weight: bold; margin-top: 15px; }
  </style>  <!-- Blog Styles -->  <style>
    .container { max-width: 800px; margin: 20px auto; padding: 10px; }
    .post { background: white; padding: 15px; margin-bottom: 20px; border-radius: 8px; box-shadow: 0 0 5px rgba(0,0,0,0.1); }
    .post h2 { margin: 0 0 10px; }
    .post small { color: gray; font-size: 12px; }
  </style>  <!-- EmailJS SDK -->  <script type="text/javascript" src="https://cdn.emailjs.com/dist/email.min.js"></script>  <script>
    (function(){ emailjs.init("YOUR_PUBLIC_KEY"); })();
  </script></head><body>
  <!-- Navbar -->
  <header>
    <nav class="navbar">
      <div class="logo">MyPortfolio</div>
      <ul class="nav-links" id="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#quiz">Quiz</a></li>
        <li><a href="#blog">Blog</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>  <!-- Hero -->  <section id="home" class="hero">
    <div class="hero-content">
      <h1>Hello, I'm <span>MR__AGILAN</span></h1>
      <p>I am the student</p>
      <a href="#projects" class="btn">View My Work</a>
    </div>
  </section>  <!-- About -->  <section id="about" class="about">
    <h2>About Me</h2>
    <div class="about-content">
      <img src="DSC_04666.jpg" alt="Profile Photo">
      <p>
        I am a student enthusiastic about technology and design. I love building interactive,
        user-friendly web applications and exploring new tools in the tech world.
      </p>
    </div>
  </section>  <!-- Projects -->  <section id="projects" class="projects">
    <h2>My Projects</h2>
    <div class="project-grid">
      <div class="project-card"><h3>Project 1</h3><p>A simple responsive website.</p></div>
      <div class="project-card"><h3>Project 2</h3><p>JavaScript-based quiz app.</p></div>
