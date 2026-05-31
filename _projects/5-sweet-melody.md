---
layout: project
title: Sweet Melody
image: /assets/images/sweet-melody/sweet-melody.png
itchio_link: https://anatole13.itch.io/sweet-melody
excerpt: "Survive your first night in a haunted orphanage. Play Sweet Melody on itch.io !"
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
            <p><strong>Platform:</strong> PC<br>
            <strong>Genre:</strong> Interactive Fiction, Horror, Thriller, VR<br>
            <strong>Description:</strong> You're a small child trying to get through your first night in a strange orphanage. Naturally anxious, your mind will play tricks on you as you grow more anxious. Music is the only thing that soothes you. Make sure to always keep the little music box with you.<br>
            <strong>Download:</strong> <a href="https://anatole13.itch.io/sweet-melody" target="_blank" class="download-link">itch.io</a></p>
            
            <h2>Team</h2>
            <ul>
                <li>Game Producer: Anatole Chapelle</li>
                <li>Game Designers: Axel Faubert, Simon Lenain, Lucas Naudin</li>
                <li>Game Programmers: Lucas Guichard, Victor Lacombe, Léopold Leclerc</li>
                <li>Game Artists: Juliette Joukowski, Mehdi Haffoudhi, Thomas George</li>
            </ul>
        </div>
    </div>
</div>

