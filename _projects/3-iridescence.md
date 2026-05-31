---
layout: project
title: Iridescence
image: /assets/images/iridescence/iridescence.png
itchio_link: https://zukkinioni.itch.io/iridescence
excerpt: "A mesmerizing puzzle game where players manipulate light and color to solve increasingly complex challenges. Play Iridescence on itch.io !"
---

<div class="project-container">
    <!-- Animated background elements -->
    <div class="project-bg-patterns">
        <div class="geometric-pattern"></div>
        <div class="particle-field"></div>
    </div>

    <div class="project-header">
        <h1>{{ page.title }}</h1>
    </div>
    
    <div class="project-content">
        <div class="project-image-container">
            <div class="project-image">
                <img src="{{ page.image }}" alt="{{ page.title }}">
            </div>
            <a href="{{ page.itchio_link }}" class="itchio-button" target="_blank">
                <div class="itchio-icon">
                    <i class="fab fa-itch-io"></i>
                </div>
                <span>Play {{ page.title }} on itch.io !</span>
            </a>
            <!-- Note: No "My Contribution" section on this page, so this button won't scroll. -->
            <div class="scroll-indicator">
                <div class="scroll-text">My Contributions</div>
                <div class="scroll-arrow">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 16L6 10L7.41 8.59L12 13.17L16.59 8.59L18 10L12 16Z" fill="currentColor"/>
                    </svg>
                </div>
            </div>
        </div>
        
        <div class="project-description">
            <h2>About the Project</h2>
            <p><strong>Platform:</strong> Android<br>
            <strong>Genre:</strong> Puzzle<br>
            <strong>Description:</strong> Use light reflection and color additivity to solve puzzles! Help Undine, Dwarfy and Goaty, 3 colored friends to restore the holy light. Redirect the crystal's beam and recolor it, find the right angles, the perfect color mix, and revive every light of the forest.<br>
            <strong>Download:</strong> <a href="https://zukkinioni.itch.io/iridescence" target="_blank" class="download-link">itch.io</a></p>
            
            <h2>Team</h2>
            <ul>
                <li>Game Arts: Matteo BOIZET, Inès ROUSSIES, Angela TRAN</li>
                <li>Game Designers: Enzo DEHO NEVES, Raphaël FIGUESTIER, Rayan KHAINE, Matéo LE BRETON</li>
                <li>Game Programmers: Maxime CORBY, Lucas GUICHARD, Romain MOUSTY</li>
            </ul>
        </div>
    </div>
</div>

