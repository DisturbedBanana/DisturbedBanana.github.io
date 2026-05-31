---
layout: project
title: Blacksands
image: /assets/images/blacksands/blacksands.png
itchio_link: https://fantin-dahmani.itch.io/blacksands
excerpt: "A downloadable game - Blacksands is a puzzle game, Knowledge Vanilla and an FPS. Play Blacksands on itch.io !"
---

<div class="project-container">
    <div class="project-header reveal">
        <h1>{{ page.title }}</h1>
    </div>

    <div class="project-content reveal">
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
            <strong>Genre:</strong> FPS, Puzzle, Knowledge Vanilla<br>
            <strong>Description:</strong> Blacksands is a puzzle game, Knowledge Vanilla and an FPS. In this game, you play as a gladiator trapped in a time loop, forced to fight again and again for the entertainment of a sadistic alien audience. You and your ally can only rely on the knowledge acquired during your previous lives to hope one day to break this endless cycle.<br>
            <strong>Download:</strong> <a href="https://fantin-dahmani.itch.io/blacksands" target="_blank" class="download-link">itch.io</a></p>

            <h2>Project Details</h2>
            <p><strong>Development:</strong> Fourth-year student project developed at IIM<br>
            <strong>Production Time:</strong> 12 weeks<br>
            <strong>Status:</strong> Released<br>
            <strong>File Size:</strong> 854 MB</p>
        </div>
    </div>

    <!-- My Contribution Section -->
    <div class="my-contribution-section">
        <div class="contribution-header reveal">
            <h2>My Contribution</h2>
        </div>

        <div class="contribution-content">
            <div class="contribution-feature reveal">
                <h3>Sunlight Detector System</h3>
                <p>One of my major contributions to Blacksands was the development of a sophisticated <strong>Sunlight Detector System</strong> that added dynamic lighting mechanics to the game. This system allows game designers to easily implement sunlight-responsive objects by adding just a few components to any actor.</p>

                <div class="feature-showcase">
                    <div class="puzzle-feature">
                        <h4>Designer-Friendly Implementation</h4>
                        <div class="puzzle-image-container">
                            <div class="puzzle-image">
                                <img src="/assets/images/blacksands/tool.png" alt="Sunlight Detector Tool Interface">
                            </div>
                        </div>
                        <p>The system is designed to be easily implementable by game designers. They can add sunlight detection to any actor by simply adding a few components, making it accessible for rapid prototyping and iteration.</p>
                    </div>

                    <div class="puzzle-feature">
                        <h4>Technical Implementation</h4>
                        <div class="puzzle-image-container">
                            <div class="puzzle-image">
                                <img src="/assets/images/blacksands/SunBlueprintEvent.png" alt="SunBlueprintEvent C++ and Blueprint Integration">
                            </div>
                        </div>
                        <p>The system is built using <strong>C++ Actor Components</strong> and <strong>C++ Components</strong> for performance and reliability, while remaining accessible to game designers through <strong>Blueprint Callable Delegates</strong>. This architecture allows designers to easily tweak and customize the sunlight detection behavior without needing to modify code, providing the perfect balance between technical robustness and design flexibility.</p>
                    </div>

                    <div class="puzzle-feature">
                        <h4>Visual Effects Comparison</h4>
                        <div class="puzzle-image-container">
                            <div class="puzzle-image">
                                <h6>Door System</h6>
                                <img src="/assets/images/blacksands/door.png" alt="Door: unlit vs lit comparison">
                            </div>
                            <div class="puzzle-image">
                                <h6>Platform System</h6>
                                <img src="/assets/images/blacksands/platform.png" alt="Platform: unlit vs lit comparison">
                            </div>
                            <div class="puzzle-image">
                                <h6>Jump Pad System</h6>
                                <img src="/assets/images/blacksands/jumppad.png" alt="Jump pad: unlit vs lit comparison">
                            </div>
                        </div>
                        <p>The system provides dramatic visual feedback, with objects displaying different VFX states when unlit versus when illuminated by sunlight, creating engaging environmental storytelling.</p>
                    </div>
                </div>
            </div>

            <div class="contribution-feature reveal">
                <h3>Weapon System</h3>
                <p>I developed a sophisticated weapon system that combines technical performance with designer accessibility, featuring hitscan mechanics and extensive customization options.</p>

                <div class="feature-showcase">
                    <div class="puzzle-feature">
                        <h4>Weapon Overview</h4>
                        <div class="puzzle-image-container">
                            <div class="puzzle-image">
                                <img src="/assets/images/blacksands/WeaponOverview.png" alt="Weapon System Overview">
                            </div>
                        </div>
                        <p>The weapon was designed as a <strong>hitscan weapon</strong>, utilizing <strong>line traces</strong> instead of actual projectiles to register hits. This approach provides instant feedback and precise hit detection. The team is currently considering reworking the weapon to use projectiles for enhanced gameplay mechanics.</p>
                    </div>

                    <div class="puzzle-feature">
                        <h4>Blueprint Integration</h4>
                        <div class="puzzle-image-container">
                            <div class="puzzle-image">
                                <img src="/assets/images/blacksands/WeaponBlueprintEvents.png" alt="Weapon Blueprint Events">
                            </div>
                        </div>
                        <p>Following the same architectural pattern, the weapon system is built in <strong>C++</strong> but implements several <strong>Blueprint Events</strong>. I also created the blueprint part of the weapon, allowing game designers to tweak weapon behavior, add feedback, and enabling sound designers to implement sounds after specific events like reload or weapon pickup.</p>
                    </div>

                    <div class="puzzle-feature">
                        <h4>Designer-Friendly Variables</h4>
                        <div class="puzzle-image-container">
                            <div class="puzzle-image">
                                <img src="/assets/images/blacksands/WeaponGameplayVars.png" alt="Weapon Gameplay Variables">
                            </div>
                        </div>
                        <p>The system showcases <strong>variables editable per instance</strong> of the weapon, allowing game designers to easily tweak weapon behavior without touching code. This provides maximum flexibility for balancing and iteration during development.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Team Section -->
    <div class="team-section reveal">
        <h2>Team</h2>
        <div class="team-grid">
            <div class="team-category">
                <h3>Lead Game Programmer</h3>
                <p>Lucas Guichard</p>
            </div>
            <div class="team-category">
                <h3>Game Programmers</h3>
                <p>Chloé Mathias, Alexis Le Bourhis, Yanis Rojano-Rajonson</p>
            </div>
            <div class="team-category">
                <h3>Game Artists</h3>
                <p>Flora Denis, Galadriel Lavasier, Ivan Bon</p>
            </div>
            <div class="team-category">
                <h3>Game Designers</h3>
                <p>Tristant Bauchet, Antoine Pinson, Eliass Godson, Simon Lenain</p>
            </div>
            <div class="team-category">
                <h3>Production and Marketing</h3>
                <p>Fantin Dahmani, Hugo Reymondet</p>
            </div>
            <div class="team-category">
                <h3>Sound Designers</h3>
                <p>Dan Ravot, Benjamin Macé</p>
            </div>
        </div>
    </div>
</div>

