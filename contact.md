---
layout: default
title: Contact
---

<style>
  /* ── Contact Page ─────────────────────────────────── */
  .contact-section {
    max-width: 1200px;
    margin: 0 auto;
    padding: 6rem 2rem;
  }

  /* ── Header ───────────────────────────────────────── */
  .contact-header {
    text-align: center;
    margin-bottom: 4rem;
  }

  .contact-header h1 {
    font-size: clamp(2.2rem, 5vw, 3.2rem);
    font-weight: 800;
    background: linear-gradient(135deg, var(--accent, #6366f1), #8b5cf6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 1rem;
    letter-spacing: -0.02em;
    line-height: 1.2;
  }

  .contact-header p {
    font-size: 1.15rem;
    color: var(--text-secondary, #9ca3af);
    max-width: 480px;
    margin: 0 auto;
    line-height: 1.6;
  }

  /* ── Two-Column Grid ──────────────────────────────── */
  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 3rem;
    align-items: start;
  }

  @media (max-width: 768px) {
    .contact-grid {
      grid-template-columns: 1fr;
      gap: 2.5rem;
    }
  }

  /* ── Left Column ──────────────────────────────────── */
  .contact-info {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  /* ── Social Cards ─────────────────────────────────── */
  .social-links {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .social-card {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem 1.25rem;
    background: rgba(18, 18, 26, 0.6);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.06);
    border-radius: 14px;
    text-decoration: none;
    color: var(--text-primary, #f0f0f5);
    transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
  }

  .social-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 30px rgba(99, 102, 241, 0.15);
    border-color: rgba(99, 102, 241, 0.25);
  }

  .social-card-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 44px;
    height: 44px;
    border-radius: 12px;
    background: linear-gradient(135deg, var(--accent, #6366f1), #8b5cf6);
    color: #fff;
    font-size: 1.15rem;
    flex-shrink: 0;
  }

  .social-card-label {
    font-size: 0.95rem;
    font-weight: 500;
    color: var(--text-primary, #f0f0f5);
  }

  .social-card-label span {
    display: block;
    font-size: 0.8rem;
    font-weight: 400;
    color: var(--text-secondary, #9ca3af);
    margin-top: 2px;
  }

  /* ── Personal Info ────────────────────────────────── */
  .personal-info {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .info-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem 1.25rem;
    background: rgba(18, 18, 26, 0.6);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.06);
    border-radius: 14px;
    color: var(--text-primary, #f0f0f5);
    text-decoration: none;
    transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
  }

  a.info-item:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 30px rgba(99, 102, 241, 0.15);
    border-color: rgba(99, 102, 241, 0.25);
  }

  .info-item-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 44px;
    height: 44px;
    border-radius: 12px;
    background: linear-gradient(135deg, var(--accent, #6366f1), #8b5cf6);
    color: #fff;
    font-size: 1.1rem;
    flex-shrink: 0;
  }

  .info-item-text {
    font-size: 0.95rem;
    font-weight: 500;
    color: var(--text-primary, #f0f0f5);
  }

  .info-item-text span {
    display: block;
    font-size: 0.8rem;
    font-weight: 400;
    color: var(--text-secondary, #9ca3af);
    margin-top: 2px;
  }

  /* ── CV Section ───────────────────────────────────── */
  .cv-section {
    padding: 1.5rem 1.25rem;
    background: rgba(18, 18, 26, 0.6);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.06);
    border-radius: 14px;
  }

  .cv-section h3 {
    font-size: 1rem;
    font-weight: 700;
    color: var(--text-primary, #f0f0f5);
    margin-bottom: 1rem;
    letter-spacing: 0.02em;
  }

  .cv-buttons {
    display: flex;
    gap: 0.75rem;
  }

  .cv-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.7rem 1.25rem;
    border-radius: 10px;
    font-size: 0.88rem;
    font-weight: 600;
    text-decoration: none;
    transition: transform 0.3s ease, box-shadow 0.3s ease, background 0.3s ease;
    cursor: pointer;
  }

  .cv-btn-primary {
    background: linear-gradient(135deg, var(--accent, #6366f1), #8b5cf6);
    color: #fff;
    border: none;
  }

  .cv-btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 24px rgba(99, 102, 241, 0.3);
  }

  .cv-btn-secondary {
    background: transparent;
    color: var(--accent-light, #818cf8);
    border: 1px solid var(--accent, #6366f1);
  }

  .cv-btn-secondary:hover {
    background: rgba(99, 102, 241, 0.1);
    transform: translateY(-2px);
    box-shadow: 0 6px 24px rgba(99, 102, 241, 0.15);
  }

  /* ── Right Column – Form Card ─────────────────────── */
  .contact-form-card {
    background: rgba(18, 18, 26, 0.6);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.06);
    border-radius: 18px;
    padding: 2.5rem;
    position: relative;
    overflow: hidden;
  }

  .contact-form-card::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--accent, #6366f1), #8b5cf6, var(--accent, #6366f1));
    border-radius: 18px 18px 0 0;
  }

  .contact-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  /* ── Form Groups ──────────────────────────────────── */
  .form-group {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
  }

  .form-group label {
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--text-secondary, #9ca3af);
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }

  .form-group input,
  .form-group textarea {
    width: 100%;
    padding: 0.85rem 1rem;
    background: rgba(10, 10, 15, 0.6);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 10px;
    color: var(--text-primary, #f0f0f5);
    font-size: 0.95rem;
    font-family: inherit;
    transition: border-color 0.3s ease, box-shadow 0.3s ease;
    outline: none;
    resize: vertical;
    box-sizing: border-box;
  }

  .form-group input::placeholder,
  .form-group textarea::placeholder {
    color: rgba(156, 163, 175, 0.4);
  }

  .form-group input:focus,
  .form-group textarea:focus {
    border-color: var(--accent, #6366f1);
    box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.15);
  }

  /* ── Submit Button ────────────────────────────────── */
  .submit-btn {
    width: 100%;
    padding: 1rem;
    border: none;
    border-radius: 12px;
    background: linear-gradient(135deg, var(--accent, #6366f1), #8b5cf6);
    color: #fff;
    font-size: 1rem;
    font-weight: 700;
    font-family: inherit;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.6rem;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    margin-top: 0.5rem;
  }

  .submit-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(99, 102, 241, 0.35);
  }

  .submit-btn::after {
    content: "";
    position: absolute;
    top: -50%;
    left: -75%;
    width: 50%;
    height: 200%;
    background: linear-gradient(
      90deg,
      transparent,
      rgba(255, 255, 255, 0.12),
      transparent
    );
    transform: skewX(-20deg);
    transition: left 0.6s ease;
    pointer-events: none;
  }

  .submit-btn:hover::after {
    left: 125%;
  }
</style>

<section class="contact-section">

  <!-- Header -->
  <div class="contact-header reveal">
    <h1>Get in Touch</h1>
    <p>Let's discuss your next project or opportunity</p>
  </div>

  <!-- Two-Column Grid -->
  <div class="contact-grid">

    <!-- Left Column — Contact Info -->
    <div class="contact-info">

      <!-- Social Links -->
      <div class="social-links reveal">
        <a href="https://github.com/disturbedbanana" target="_blank" rel="noopener noreferrer" class="social-card">
          <div class="social-card-icon">
            <i class="fab fa-github"></i>
          </div>
          <div class="social-card-label">
            GitHub
            <span>disturbedbanana</span>
          </div>
        </a>

        <a href="https://www.linkedin.com/in/lucas-guichard-link/" target="_blank" rel="noopener noreferrer" class="social-card">
          <div class="social-card-icon">
            <i class="fab fa-linkedin"></i>
          </div>
          <div class="social-card-label">
            LinkedIn
            <span>Lucas Guichard</span>
          </div>
        </a>

        <a href="https://itch.io/profile/disturbedbanana" target="_blank" rel="noopener noreferrer" class="social-card">
          <div class="social-card-icon">
            <i class="fas fa-gamepad"></i>
          </div>
          <div class="social-card-label">
            itch.io
            <span>disturbedbanana</span>
          </div>
        </a>
      </div>

      <!-- Personal Info -->
      <div class="personal-info reveal">
        <a href="mailto:lucasguichard78@gmail.com" class="info-item">
          <div class="info-item-icon">
            <i class="fas fa-envelope"></i>
          </div>
          <div class="info-item-text">
            lucasguichard78@gmail.com
            <span>Email</span>
          </div>
        </a>

        <div class="info-item">
          <div class="info-item-icon">
            <i class="fas fa-phone"></i>
          </div>
          <div class="info-item-text">
            06 95 04 14 90
            <span>Phone</span>
          </div>
        </div>
      </div>

      <!-- CV Section -->
      <div class="cv-section reveal">
        <h3>CV</h3>
        <div class="cv-buttons">
          <a href="/assets/cv.pdf" target="_blank" class="cv-btn cv-btn-primary">
            <i class="fas fa-eye"></i> View CV
          </a>
          <a href="/assets/cv.pdf" download class="cv-btn cv-btn-secondary">
            <i class="fas fa-download"></i> Download CV
          </a>
        </div>
      </div>

    </div>

    <!-- Right Column — Contact Form -->
    <div class="contact-form-card reveal">
      <form action="https://formspree.io/f/mzzrnywb" method="POST" class="contact-form">

        <div class="form-group">
          <label for="contact-name">Name</label>
          <input type="text" id="contact-name" name="name" placeholder="Your name" required>
        </div>

        <div class="form-group">
          <label for="contact-email">Email</label>
          <input type="email" id="contact-email" name="email" placeholder="you@example.com" required>
        </div>

        <div class="form-group">
          <label for="contact-subject">Subject</label>
          <input type="text" id="contact-subject" name="subject" placeholder="What is this about?" required>
        </div>

        <div class="form-group">
          <label for="contact-message">Message</label>
          <textarea id="contact-message" name="message" rows="5" placeholder="Tell me about your project..." required></textarea>
        </div>

        <button type="submit" class="submit-btn">
          <i class="fas fa-paper-plane"></i> Send Message
        </button>

      </form>
    </div>

  </div>

</section>