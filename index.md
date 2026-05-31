---
layout: default
title: Home
---

<style>
/* ───────────────────────────────────────────────
   INDEX PAGE STYLES
   ─────────────────────────────────────────────── */

/* ---------- Hero Section ---------- */

.hero-section {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  overflow: hidden;
  padding: 6rem 2rem;
}

.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
  background: linear-gradient(
    135deg,
    #0a0a14 0%,
    #12101f 20%,
    #1a1333 40%,
    #150e28 60%,
    #0d0b1a 80%,
    #0a0a14 100%
  );
  background-size: 400% 400%;
  animation: heroGradientShift 20s ease infinite;
}

@keyframes heroGradientShift {
  0%   { background-position: 0% 50%; }
  25%  { background-position: 100% 0%; }
  50%  { background-position: 100% 100%; }
  75%  { background-position: 0% 100%; }
  100% { background-position: 0% 50%; }
}

/* Animated blob pseudo-elements */
.hero-bg::before,
.hero-bg::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.35;
  animation: blobFloat 18s ease-in-out infinite;
}

.hero-bg::before {
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, #6366f1 0%, transparent 70%);
  top: -10%;
  left: -5%;
  animation-duration: 18s;
}

.hero-bg::after {
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, #7c3aed 0%, transparent 70%);
  bottom: -15%;
  right: -5%;
  animation-duration: 22s;
  animation-delay: -6s;
}

@keyframes blobFloat {
  0%, 100% { transform: translate(0, 0) scale(1); }
  25%      { transform: translate(60px, -40px) scale(1.08); }
  50%      { transform: translate(-30px, 50px) scale(0.95); }
  75%      { transform: translate(40px, 30px) scale(1.05); }
}

/* Floating geometric shapes */
.hero-shapes {
  position: absolute;
  inset: 0;
  z-index: 1;
  overflow: hidden;
  pointer-events: none;
}

.hero-shapes::before {
  content: "";
  position: absolute;
  width: 120px;
  height: 120px;
  border: 2px solid rgba(99, 102, 241, 0.12);
  border-radius: 24px;
  top: 15%;
  left: 10%;
  transform: rotate(35deg);
  animation: shapeFloat1 14s ease-in-out infinite;
}

.hero-shapes::after {
  content: "";
  position: absolute;
  width: 80px;
  height: 80px;
  border: 2px solid rgba(139, 92, 246, 0.10);
  border-radius: 50%;
  bottom: 20%;
  right: 12%;
  animation: shapeFloat2 16s ease-in-out infinite;
}

@keyframes shapeFloat1 {
  0%, 100% { transform: rotate(35deg) translate(0, 0); }
  33%      { transform: rotate(50deg) translate(20px, -30px); }
  66%      { transform: rotate(25deg) translate(-15px, 20px); }
}

@keyframes shapeFloat2 {
  0%, 100% { transform: translate(0, 0) scale(1); }
  33%      { transform: translate(-25px, -20px) scale(1.1); }
  66%      { transform: translate(15px, 25px) scale(0.9); }
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 800px;
}

.hero-name {
  font-size: clamp(2.8rem, 7vw, 5.5rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1.1;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 50%, #a78bfa 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 1rem;
}

.hero-title {
  font-size: clamp(1.2rem, 2.5vw, 1.8rem);
  font-weight: 500;
  color: var(--text-primary, #e2e8f0);
  margin-bottom: 1.25rem;
  display: inline-flex;
  align-items: center;
  gap: 0;
}

.hero-title::after {
  content: "";
  display: inline-block;
  width: 3px;
  height: 1.2em;
  background: var(--accent, #6366f1);
  margin-left: 6px;
  border-radius: 2px;
  animation: cursorBlink 1s steps(1) infinite;
}

@keyframes cursorBlink {
  0%, 100% { opacity: 1; }
  50%      { opacity: 0; }
}

.hero-tags {
  font-size: clamp(0.85rem, 1.5vw, 1.05rem);
  color: var(--text-secondary, #94a3b8);
  font-weight: 400;
  letter-spacing: 0.02em;
  margin-bottom: 2.5rem;
}

.hero-cta {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 2rem;
  font-size: 0.95rem;
  font-weight: 600;
  border-radius: 12px;
  text-decoration: none;
  transition: all 0.35s ease;
  cursor: pointer;
  letter-spacing: 0.01em;
}

.btn-primary {
  background: var(--accent, #6366f1);
  color: #fff;
  border: 1px solid var(--accent, #6366f1);
  box-shadow: 0 4px 24px rgba(99, 102, 241, 0.25);
}

.btn-primary:hover {
  background: var(--accent-light, #818cf8);
  border-color: var(--accent-light, #818cf8);
  box-shadow: 0 8px 32px rgba(99, 102, 241, 0.4);
  transform: translateY(-2px);
}

.btn-outline {
  background: transparent;
  color: var(--text-primary, #e2e8f0);
  border: 1px solid rgba(255, 255, 255, 0.15);
}

.btn-outline:hover {
  border-color: var(--accent, #6366f1);
  color: var(--accent-light, #818cf8);
  background: rgba(99, 102, 241, 0.06);
  transform: translateY(-2px);
}

/* ---------- Section Common ---------- */

.section-inner {
  max-width: 1200px;
  margin: 0 auto;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-title {
  font-size: clamp(1.8rem, 4vw, 2.6rem);
  font-weight: 700;
  color: var(--text-primary, #e2e8f0);
  letter-spacing: -0.02em;
  margin-bottom: 0.75rem;
}

.section-title-accent {
  display: block;
  width: 60px;
  height: 4px;
  background: linear-gradient(90deg, var(--accent, #6366f1), var(--accent-light, #818cf8));
  border-radius: 4px;
  margin: 0 auto;
}

/* ---------- About Section ---------- */

.about-section {
  padding: 8rem 2rem;
  background: rgba(12, 12, 20, 0.5);
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.about-text p {
  font-size: 1.1rem;
  line-height: 1.85;
  color: var(--text-secondary, #94a3b8);
  font-weight: 400;
}

.about-visual {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  min-height: 320px;
}

.about-visual-shape {
  position: relative;
  width: 280px;
  height: 280px;
}

.about-visual-shape::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 32px;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.15), rgba(139, 92, 246, 0.08));
  border: 1px solid rgba(99, 102, 241, 0.12);
  transform: rotate(12deg);
  transition: transform 0.5s ease;
}

.about-visual-shape::after {
  content: "";
  position: absolute;
  inset: 20px;
  border-radius: 28px;
  background: linear-gradient(225deg, rgba(129, 140, 248, 0.10), rgba(99, 102, 241, 0.05));
  border: 1px solid rgba(139, 92, 246, 0.10);
  transform: rotate(-6deg);
  transition: transform 0.5s ease;
}

.about-visual-inner {
  position: absolute;
  inset: 50px;
  border-radius: 24px;
  background: rgba(99, 102, 241, 0.06);
  border: 1px solid rgba(99, 102, 241, 0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.about-visual-icon {
  font-size: 3.5rem;
  opacity: 0.5;
  filter: grayscale(0.3);
}

@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .about-visual {
    min-height: 240px;
  }

  .about-visual-shape {
    width: 220px;
    height: 220px;
  }
}

/* ---------- Projects Section ---------- */

.projects-section {
  padding: 8rem 2rem;
  background: var(--bg-primary, #0a0a14);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 1.75rem;
}

.project-card {
  position: relative;
  display: block;
  border-radius: 16px;
  overflow: hidden;
  aspect-ratio: 16 / 10;
  border: 1px solid rgba(255, 255, 255, 0.06);
  text-decoration: none;
  color: var(--text-primary, #e2e8f0);
  transition: transform 0.4s ease, box-shadow 0.4s ease, border-color 0.4s ease;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4), 0 0 40px rgba(99, 102, 241, 0.08);
  border-color: rgba(99, 102, 241, 0.15);
}

.project-card-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.project-card:hover .project-card-img {
  transform: scale(1.06);
}

.project-card-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(6, 6, 14, 0.92) 0%,
    rgba(6, 6, 14, 0.5) 40%,
    rgba(6, 6, 14, 0.1) 70%,
    transparent 100%
  );
  transition: background 0.4s ease;
  z-index: 1;
}

.project-card:hover .project-card-overlay {
  background: linear-gradient(
    to top,
    rgba(6, 6, 14, 0.85) 0%,
    rgba(6, 6, 14, 0.35) 40%,
    rgba(6, 6, 14, 0.05) 70%,
    transparent 100%
  );
}

.project-card-content {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1.75rem;
  z-index: 2;
}

.project-card-title {
  font-size: 1.2rem;
  font-weight: 700;
  margin-bottom: 0;
  color: #fff;
  transition: color 0.3s ease;
}

.project-card:hover .project-card-title {
  color: var(--accent-light, #818cf8);
}

.project-card-excerpt {
  font-size: 0.85rem;
  color: var(--text-secondary, #94a3b8);
  line-height: 1.6;
  margin-top: 0.5rem;
  max-height: 0;
  opacity: 0;
  overflow: hidden;
  transition: max-height 0.4s ease, opacity 0.4s ease;
}

.project-card:hover .project-card-excerpt {
  max-height: 80px;
  opacity: 1;
}

@media (max-width: 480px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}

/* ---------- Skills Section ---------- */

.skills-section {
  padding: 8rem 2rem;
  background: rgba(12, 12, 20, 0.5);
}

.skills-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

.skill-category {
  background: rgba(18, 18, 26, 0.6);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 20px;
  padding: 2.5rem;
}

.skill-category-title {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--text-primary, #e2e8f0);
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
  gap: 0.65rem;
}

.skill-category-title .cat-icon {
  font-size: 1.4rem;
}

.skill-subcategory {
  margin-bottom: 1.5rem;
}

.skill-subcategory:last-child {
  margin-bottom: 0;
}

.skill-subcategory-label {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-secondary, #94a3b8);
  margin-bottom: 0.65rem;
  display: block;
}

.skill-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.skill-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.45rem 1rem;
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text-secondary, #94a3b8);
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 100px;
  transition: all 0.35s ease;
  white-space: nowrap;
}

.skill-badge:hover {
  color: var(--text-primary, #e2e8f0);
  border-color: rgba(99, 102, 241, 0.3);
  background: rgba(99, 102, 241, 0.08);
  box-shadow: 0 0 20px rgba(99, 102, 241, 0.12);
}

.skill-badge.core-skill {
  color: var(--accent-light, #818cf8);
  border-color: rgba(99, 102, 241, 0.2);
  background: rgba(99, 102, 241, 0.06);
  animation: coreGlow 3s ease-in-out infinite;
}

.skill-badge.core-skill:hover {
  border-color: rgba(99, 102, 241, 0.45);
  background: rgba(99, 102, 241, 0.12);
  box-shadow: 0 0 28px rgba(99, 102, 241, 0.2);
}

@keyframes coreGlow {
  0%, 100% { box-shadow: 0 0 8px rgba(99, 102, 241, 0.06); }
  50%      { box-shadow: 0 0 18px rgba(99, 102, 241, 0.15); }
}

@media (max-width: 768px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}

/* ---------- Reveal animation states ---------- */

.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}

.reveal.revealed {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger children delays */
.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.2s; }
.reveal-delay-3 { transition-delay: 0.3s; }
.reveal-delay-4 { transition-delay: 0.4s; }
.reveal-delay-5 { transition-delay: 0.5s; }
.reveal-delay-6 { transition-delay: 0.6s; }

/* ---------- Scroll anchor offset ---------- */
.hero-section,
.about-section,
.projects-section,
.skills-section {
  scroll-margin-top: 80px;
}
</style>

<!-- ═══════════════════════════════════════════════
     HERO SECTION
     ═══════════════════════════════════════════════ -->
<section id="hero" class="hero-section full-bleed">
  <div class="hero-bg"></div>
  <div class="hero-shapes"></div>
  <div class="hero-content">
    <h1 class="hero-name reveal">Lucas Guichard</h1>
    <p class="hero-title reveal reveal-delay-1">Gameplay &amp; Tools Developer</p>
    <p class="hero-tags reveal reveal-delay-2">UX Enthusiast · Clean Code Advocate · Game Developer</p>
    <div class="hero-cta reveal reveal-delay-3">
      <a href="#projects" class="btn btn-primary">View Projects</a>
      <a href="{{ '/contact' | relative_url }}" class="btn btn-outline">Get in Touch</a>
    </div>
  </div>
</section>

<!-- ═══════════════════════════════════════════════
     ABOUT SECTION
     ═══════════════════════════════════════════════ -->
<section id="about" class="about-section full-bleed">
  <div class="section-inner">
    <div class="section-header reveal">
      <h2 class="section-title">About Me</h2>
      <span class="section-title-accent"></span>
    </div>
    <div class="about-grid reveal reveal-delay-1">
      <div class="about-text">
        <p>As a passionate Gameplay &amp; Tools Developer and UX enthusiast, I focus on creating engaging and intuitive experiences. I specialize in building robust gameplay systems and the custom tools that empower designers to bring their visions to life, always with a sharp eye on clean code and thoughtful user-centered design.</p>
      </div>
      <div class="about-visual">
        <div class="about-visual-shape">
          <div class="about-visual-inner">
            <span class="about-visual-icon">✦</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════════════════════════════════════
     PROJECTS SECTION
     ═══════════════════════════════════════════════ -->
<section id="projects" class="projects-section full-bleed">
  <div class="section-inner">
    <div class="section-header reveal">
      <h2 class="section-title">Featured Projects</h2>
      <span class="section-title-accent"></span>
    </div>
    <div class="projects-grid">
      {% for project in site.projects %}
      <a href="{{ project.url | relative_url }}" class="project-card reveal">
        <img
          class="project-card-img"
          src="{{ project.image | relative_url }}"
          alt="{{ project.title }}"
          loading="lazy"
        />
        <div class="project-card-overlay"></div>
        <div class="project-card-content">
          <h3 class="project-card-title">{{ project.title }}</h3>
          {% if project.excerpt %}
          <p class="project-card-excerpt">{{ project.excerpt }}</p>
          {% endif %}
        </div>
      </a>
      {% endfor %}
    </div>
  </div>
</section>

<!-- ═══════════════════════════════════════════════
     SKILLS SECTION
     ═══════════════════════════════════════════════ -->
<section id="skills" class="skills-section full-bleed">
  <div class="section-inner">
    <div class="section-header reveal">
      <h2 class="section-title">Skills &amp; Expertise</h2>
      <span class="section-title-accent"></span>
    </div>
    <div class="skills-grid">

      <!-- Technical Skills -->
      <div class="skill-category reveal reveal-delay-1">
        <h3 class="skill-category-title"><span class="cat-icon">⚙</span> Technical Skills</h3>

        <div class="skill-subcategory">
          <span class="skill-subcategory-label">Languages</span>
          <div class="skill-badges">
            <span class="skill-badge core-skill">C#</span>
            <span class="skill-badge core-skill">C++</span>
          </div>
        </div>

        <div class="skill-subcategory">
          <span class="skill-subcategory-label">Game Engines</span>
          <div class="skill-badges">
            <span class="skill-badge core-skill">Unity</span>
            <span class="skill-badge core-skill">Unreal Engine</span>
          </div>
        </div>

        <div class="skill-subcategory">
          <span class="skill-subcategory-label">Tools &amp; Platforms</span>
          <div class="skill-badges">
            <span class="skill-badge">Jira</span>
            <span class="skill-badge">Github</span>
            <span class="skill-badge">Figma</span>
          </div>
        </div>
      </div>

      <!-- Soft Skills -->
      <div class="skill-category reveal reveal-delay-2">
        <h3 class="skill-category-title"><span class="cat-icon">💡</span> Soft Skills</h3>

        <div class="skill-subcategory">
          <span class="skill-subcategory-label">Methodologies &amp; Mindset</span>
          <div class="skill-badges">
            <span class="skill-badge">Design Thinking</span>
            <span class="skill-badge">Problem Solving</span>
            <span class="skill-badge">Team Collaboration</span>
            <span class="skill-badge">Agile Methodologies</span>
            <span class="skill-badge">User-Centric Design</span>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>