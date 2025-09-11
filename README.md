<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Portfolio + Quiz + Blog</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background:#f9f9f9; }
    header { background: #333; color: #fff; padding: 1rem; text-align:center; }
    nav ul { list-style:none; display:flex; justify-content:center; gap:20px; padding:0; margin:10px 0 0; }
    nav a { color:#fff; text-decoration:none; font-weight:bold; }
    nav a:hover { text-decoration:underline; }
    section { padding:40px 20px; }
    h1,h2 { margin-top:0; }

    /* Portfolio styles */
    .hero { background:#eee; text-align:center; padding:50px 20px; }
    .about-content { display:flex; gap:20px; align-items:center; max-width:800px; margin:auto; }
    .about-content img { max-width:200px; border-radius:8px; }
    .projects .project-grid { display:flex; gap:20px; flex-wrap:wrap; justify-content:center; }
    .project-card { background:white; padding:15px; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.1); width:200px; }

    /* Quiz styles */
    .quiz-section { max-width:720px;margin:22px auto;padding:18px;background:#fff;border-radius:10px;box-shadow:0 4px 12px rgba(0,0,0,0.05) }
    fieldset{margin:14px 0;padding:12px;border:1px dashed #ddd;border-radius:6px}
    .result{margin-top:12px;font-weight:600}
    button{padding:10px 16px;margin-top:10px;font-size:1rem;border:none;border-radius:6px;cursor:pointer;background:#2563eb;color:#fff}
    button:hover{background:#1d4ed8}

    /* Blog styles */
    .post {background:white;padding:15px;margin-bottom:20px;border-radius:8px;box-shadow:0 0 5px rgba(0,0,0,0.1)}
    .post small {color:gray;font-size:12px}

    footer { text-align:center; padding:20px; background:#333; color:white; margin-top:30px; }
  </style>
  <!-- EmailJS -->
  <script src="https://cdn.emailjs.com/dist/email.min.js"></script>
  <script>
    (function(){ emailjs.init("YOUR_PUBLIC_KEY"); })();
  </script>
</head>
<body>
  <header>
    <h1>My Super Site</h1>
    <nav>
      <ul>
        <li><a href="#portfolio">Portfolio</a></li>
        <li><a href="#quiz">Quiz</a></li>
        <li><a href="#blog">Blog</a></li>
      </ul>
    </nav>
  </header>

  <!-- Portfolio Section -->
  <section id="portfolio">
    <div class="hero">
      <h1>Hello, I'm <span>MR__ AGILAN</span></h1>
      <p>I am the veti officer</p>
      <a href="#projects" class="btn">View My Work</a>
    </div>

    <section id="about" class="about">
      <h2>About Me</h2>
      <div class="about-content">
        <img src="DSC_04666.jpg" alt="Profile Photo">
        <p>
          I am a student enthusiastic about technology and design. I love building interactive,
          user-friendly web applications and exploring new tools in the tech world.
        </p>
      </div>
    </section>

    <section id="projects" class="projects">
      <h2>My Projects</h2>
      <div class="project-grid">
        <div class="project-card"><h3>Project 1</h3><p>A simple responsive website.</p></div>
        <div class="project-card"><h3>Project 2</h3><p>JavaScript-based quiz app.</p></div>
        <div class="project-card"><h3>Project 3</h3><p>Personal blog with CMS.</p></div>
      </div>
    </section>

    <section id="contact" class="contact">
      <h2>Contact Me</h2>
      <form id="contact-form">
        <input type="text" id="name" name="user_name" placeholder="Your Name" required><br>
        <input type="email" id="email" name="user_email" placeholder="Your Email" required><br>
        <textarea id="message" name="message" placeholder="Your Message" required></textarea><br>
        <button type="submit">Send</button>
      </form>
      <p id="form-status"></p>
    </section>
  </section>

  <!-- Quiz Section -->
  <section id="quiz">
    <h2>Combined HTML Quiz</h2>
    <p>Test your knowledge!</p>

    <!-- Quiz 1 -->
    <div class="quiz-section" id="quiz1-wrap">
      <h3>Quiz 1 — Multiple Choice</h3>
      <form id="quiz1">
        <fieldset>
          <legend>1) Which tag is used for a page title shown in the browser tab?</legend>
          <label><input type="radio" name="q1" value="a"> &lt;header&gt;</label><br>
          <label><input type="radio" name="q1" value="b"> &lt;title&gt;</label><br>
          <label><input type="radio" name="q1" value="c"> &lt;h1&gt;</label>
        </fieldset>
        <fieldset>
          <legend>2) Which attribute makes a link open in a new tab?</legend>
          <label><input type="radio" name="q2" value="a"> target="_new"</label><br>
          <label><input type="radio" name="q2" value="b"> rel="noopener"</label><br>
          <label><input type="radio" name="q2" value="c"> target="_blank"</label>
        </fieldset>
        <fieldset>
          <legend>3) What is the correct HTML element for inserting an image?</legend>
          <label><input type="radio" name="q3" value="a"> &lt;img&gt;</label><br>
          <label><input type="radio" name="q3" value="b"> &lt;image&gt;</label><br>
          <label><input type="radio" name="q3" value="c"> &lt;picture&gt;</label>
        </fieldset>
        <button type="button" id="check1">Check Answers</button>
        <div id="res1" class="result"></div>
      </form>
    </div>

    <!-- Quiz 2 -->
    <div class="quiz-section" id="quiz2-wrap">
      <h3>Quiz 2 — Multiple Correct</h3>
      <form id="quiz2">
        <fieldset>
          <legend>1) Which of the following are semantic HTML elements?</legend>
          <label><input type="checkbox" name="q1" value="header"> &lt;header&gt;</label><br>
          <label><input type="checkbox" name="q1" value="div"> &lt;div&gt;</label><br>
          <label><input type="checkbox" name="q1" value="article"> &lt;article&gt;</label><br>
          <label><input type="checkbox" name="q1" value="span"> &lt;span&gt;</label>
        </fieldset>
        <fieldset>
          <legend>2) Which attributes are valid on &lt;img&gt;?</legend>
          <label><input type="checkbox" name="q2" value="src"> src</label><br>
          <label><input type="checkbox" name="q2" value="alt"> alt</label><br>
          <label><input type="checkbox" name="q2" value="href"> href</label><br>
          <label><input type="checkbox" name="q2" value="title"> title</label>
        </fieldset>
        <button type="button" id="check2">Grade Quiz</button>
        <div id="res2" class="result"></div>
      </form>
    </div>

    <!-- Quiz 3 -->
    <div class="quiz-section" id="quiz3-wrap">
      <h3>Quiz 3 — Fill in the Blank</h3>
      <form id="quiz3">
        <label>1) The HTML element used to create a numbered list is: <br>
          <input type="text" name="q1" autocomplete="off">
          <div id="fb1" class="result"></div>
        </label><br>
        <label>2) The attribute used on &lt;a&gt; to set the URL is: <br>
          <input type="text" name="q2" autocomplete="off">
          <div id="fb2" class="result"></div>
        </label><br>
        <label>3) The character used to start an HTML comment is: <br>
          <input type="text" name="q3" autocomplete="off">
          <div id="fb3" class="result"></div>
        </label><br>
        <button type="button" id="check3">Submit</button>
        <div id="res3" class="result"></div>
      </form>
    </div>

    <!-- Final Score -->
    <div class="quiz-section">
      <h3>Final Score</h3>
      <button type="button" id="finalBtn">Calculate Final Score</button>
      <div id="finalRes" class="result"></div>
    </div>
  </section>

  <!-- Blog Section -->
  <section id="blog">
    <h2>My Blog</h2>
    <p>Welcome to my personal blog!</p>
    <div class="container" id="postsContainer"></div>
  </section>

  <footer>
    <p>&copy; 2025 MR__ AGILAN | All rights reserved</p>
  </footer>

  <script>
    /* ========== QUIZ LOGIC ========== */
    const ans1 = {q1:'b', q2:'c', q3:'a'};
    document.getElementById('check1').addEventListener('click', ()=>{
      const f=document.getElementById('quiz1'); let score=0;
      for(const q in ans1){ if(f[q].value===ans1[q]) score++; }
      document.getElementById('res1').textContent=`Score: ${score}/3`;
      f.dataset.score=score;
    });
    const ans2={q1:['header','article'], q2:['src','alt','title']};
    function getVals(form,name){
      return Array.from(form.querySelectorAll(`input[name="${name}"]:checked`)).map(i=>i.value).sort();
    }
    function eq(a,b){ if(a.length!==b.length) return false; return a.every((v,i)=>v===b[i]); }
    document.getElementById('check2').addEventListener('click',()=>{
      const f=document.getElementById('quiz2'); let score=0;
      if(eq(getVals(f,'q1'),ans2.q1)) score++;
      if(eq(getVals(f,'q2'),ans2.q2)) score++;
      document.getElementById('res2').textContent=`Score: ${score}/2`;
      f.dataset.score=score;
    });
    const ans3={q1:['ol','<ol>','ordered list'], q2:['href'], q3:['<!--']};
    function norm(s){return (s||'').trim().toLowerCase();}
    document.getElementById('check3').addEventListener('click',()=>{
      const f=document.getElementById('quiz3'); let score=0;
      ['q1','q2','q3'].forEach((q,i)=>{
        const val=norm(f[q].value);
        const ok=ans3[q].some(a=>a.toLowerCase()===val);
        const fb=document.getElementById('fb'+(i+1));
        if(ok){ fb.textContent='Correct ✔'; fb.style.color='green'; score++; }
        else { fb.textContent='Try again ✖'; fb.style.color='crimson'; }
      });
      document.getElementById('res3').textContent=`Score: ${score}/3`;
      f.dataset.score=score;
    });
    document.getElementById('finalBtn').addEventListener('click',()=>{
      let total=3+2+3; let score=0;
      score+=+document.getElementById('quiz1').dataset.score||0;
      score+=+document.getElementById('quiz2').dataset.score||0;
      score+=+document.getElementById('quiz3').dataset.score||0;
      document.getElementById('finalRes').textContent=`Total Score: ${score}/${total}`;
    });

    /* ========== BLOG LOGIC ========== */
    function loadPosts() {
      const postsContainer = document.getElementById("postsContainer");
      const posts = JSON.parse(localStorage.getItem("blogPosts")) || [];
      postsContainer.innerHTML = "";
      posts.reverse().forEach(post => {
        const postEl = document.createElement("div");
        postEl.classList.add("post");
        postEl.innerHTML = `
          <h3>${post.title}</h3>
          <small>${new Date(post.date).toLocaleString()}</small>
          <p>${post.content}</p>
        `;
        postsContainer.appendChild(postEl);
      });
    }
    loadPosts();
  </script>
</body>
</html>
