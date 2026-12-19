<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="google-site-verification" content="Wby9p_eTBuhZCnwZryTc8LsCvXkjgZVVj4wgx9D_e90" />
    <title>Kyuseong Choi</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
            color: #333;
            background: #fff;
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        .header {
            display: flex;
            gap: 3rem;
            margin-bottom: 3rem;
            align-items: flex-start;
        }

        .profile-section {
            flex-shrink: 0;
            width: 280px;
        }

        .profile-image {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            margin-bottom: 1.5rem;
        }

        .name {
            font-size: 1.8rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: #000;
        }

        .title {
            color: #666;
            margin-bottom: 1rem;
            font-size: 1rem;
        }

        .location {
            color: #666;
            margin-bottom: 1.5rem;
            font-size: 0.9rem;
        }

        .links {
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
        }

        .links a {
            color: #0066cc;
            text-decoration: none;
            font-size: 0.9rem;
        }

        .links a:hover {
            text-decoration: underline;
        }

        .main-content {
            flex: 1;
        }

        .nav {
            margin-bottom: 2rem;
            border-bottom: 1px solid #eee;
            padding-bottom: 1rem;
        }

        .nav a {
            color: #666;
            text-decoration: none;
            margin-right: 2rem;
            font-size: 1rem;
        }

        .nav a.active {
            color: #000;
            font-weight: 500;
        }

        .nav a:hover {
            color: #000;
        }

        h1 {
            font-size: 2rem;
            margin-bottom: 1.5rem;
            color: #000;
            font-weight: 600;
        }

        h2 {
            font-size: 1.4rem;
            margin: 2rem 0 1rem 0;
            color: #000;
            font-weight: 600;
        }

        .bio {
            font-size: 1rem;
            line-height: 1.7;
            margin-bottom: 2rem;
        }

        .bio a {
            color: #0066cc;
            text-decoration: none;
        }

        .bio a:hover {
            text-decoration: underline;
        }

        .section {
            margin-bottom: 2.5rem;
        }

        .education-item {
            margin-bottom: 1rem;
            line-height: 1.5;
        }

        .degree {
            font-weight: 500;
        }

        .institution {
            color: #666;
            font-size: 0.95rem;
        }

        .paper-item {
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }

        .paper-title {
            margin-bottom: 0.3rem;
        }

        .paper-title a {
            color: #0066cc;
            text-decoration: none;
            font-weight: 500;
        }

        .paper-title a:hover {
            text-decoration: underline;
        }

        .authors {
            color: #666;
            font-size: 0.95rem;
            margin-bottom: 0.2rem;
        }

        .venue {
            color: #666;
            font-style: italic;
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            body {
                padding: 1rem;
            }
            
            .header {
                flex-direction: column;
                gap: 2rem;
            }
            
            .profile-section {
                width: 100%;
                text-align: center;
            }
            
            .profile-image {
                width: 150px;
                height: 150px;
            }
            
            .nav a {
                margin-right: 1rem;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <div class="profile-section">
            <img src="profile.png" alt="Kyuseong Choi" class="profile-image" />
            <div class="name">Kyuseong Choi</div>
            <div class="title">PhD in Statistics</div>
            <div class="location">📍 Cornell Tech</div>
            
            <div class="links">
                <a href="mailto:kc728@cornell.edu">📧 Email</a>
                <a href="https://scholar.google.com/citations?user=YIlTXCIAAAAJ&hl=en&oi=ao">🎓 Google Scholar</a>
                <a href="https://www.linkedin.com/in/kyuseong-choi-ab532a1b4/">💼 LinkedIn</a>
                <a href="cv.pdf">📄 CV</a>
            </div>
        </div>

        <div class="main-content">
            <nav class="nav">
                <a href="#about" class="active">About</a>
                <a href="#research">Research</a>
                <a href="#publications">Publications</a>
                <a href="cv.pdf">CV</a>
            </nav>

            <section id="about">
                <h1>Welcome!</h1>
                
                <div class="bio">
                    I received my PhD in Statistics from Cornell Tech in 2026. My current research interests include post-training of language models, foundational models for matrix completion. I have also worked on statistical algorithms for Markov chains, matrix completion and compression. I was co-advised by <a href="https://raazdwivedi.github.io">Raaz Dwivedi</a> and <a href="https://sites.google.com/site/kkatostat/home/research?authuser=0">Kengo Kato</a>. I received MS in Biostatistics at University of Michigan, Ann Arbor and BBA Business Administration at Korea University.
                </div>
            </section>

            <div class="section" id="working">
                <h2>Employment</h2>
                <div class="working-item">
                    <div class="degree">Member of Technical Staff Intern, <em>Traversal</em>, Research (2026)</div>
                    <div class="degree">Applied Scientist Intern, <em>Amazon</em>, Pricing &amp; Promotions Science (2025)</div>
                </div>
            </div>

            <div class="section" id="research">
                <h2>Selected Works</h2>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2602.03876">GOPO: Policy Optimization using Ranked Rewards</a>
                    </div>
                    <div class="authors"><em>Kyuseong Choi</em>, Dwaipayan Saha, Woojeong Kim, Anish Agarwal, Raaz Dwivedi</div>
                    <div class="venue">COLM 2026, SciFM Workshop</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2607.28545">ORCA-bench: How Ready Are Language Model Agents for Oncall?</a>
                    </div>
                    <div class="authors">Albert Gong, <em>Kyuseong Choi</em>, Abhineet Agarwal, Jason Schechner, Ryan Huang, Raj Agrawal, Anish Agarwal, Raaz Dwivedi</div>
                    <div class="venue">ICLR 2027, COLM 2026 CBW Workshop (Oral)</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2610.06751">Unifying matrix completion across domains with a synthetically pretrained foundation model</a>
                    </div>
                    <div class="authors">Dwaipayan Saha, Jacob Feitelberg, <em>Kyuseong Choi</em>, Raaz Dwivedi, Anish Agarwal</div>
                    <div class="venue">Submitted to Nature</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2410.13381">Learning counterfactual distributions via kernel nearest neighbors</a>
                    </div>
                    <div class="authors"><em>Kyuseong Choi</em>, Jacob Feitelberg, Caleb Chin, Anish Agarwal, Raaz Dwivedi</div>
                    <div class="venue">RnR at Annals of Statistics</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2510.17648v1">Wild regenerative block bootstrap for Harris recurrent Markov chains</a>
                    </div>
                    <div class="authors"><em>Kyuseong Choi</em>, Gabriela Ciolek</div>
                    <div class="venue">Submitted to Electronic Journal of Statistics</div>
                </div>
            </div>

            <div class="section" id="publications">
                <h2>Preprints and Publications</h2>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2510.02625">One Pipeline, Many Transformers: Pattern-Specific Imputation Specialists for Tabular Missing Data</a>
                    </div>
                    <div class="authors">Jacob Feitelberg, Dwaipayan Saha, <em>Kyuseong Choi</em>, Anish Agarwal, Raaz Dwivedi</div>
                    <div class="venue">ACM SIGMETRICS 2026, Causal Inference Workshop (Spotlight)</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2506.04166">N<sup>2</sup>: A Unified Python Package and Test Bench for Nearest Neighbor-Based Matrix Completion</a>
                    </div>
                    <div class="authors">Caleb Chin, Aashish Khubchandani, Harshvardhan Maskara, <em>Kyuseong Choi</em>, Jacob Feitelberg, Albert Gong, Manit Paul, Tathagata Sadhukhan, Dwaipayan Saha, Anish Agarwal, Raaz Dwivedi</div>
                    <div class="venue">ICML 2025, CODEML Workshop</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2410.13112">Distributional matrix completion via nearest neighbors in the Wasserstein space</a>
                    </div>
                    <div class="authors">Jacob Feitelberg, <em>Kyuseong Choi</em>, Anish Agarwal, Raaz Dwivedi</div>
                    <div class="venue">Submitted to Operations Research</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://arxiv.org/abs/2410.13749">Supervised kernel thinning</a>
                    </div>
                    <div class="authors">Albert Gong, <em>Kyuseong Choi</em>, Raaz Dwivedi</div>
                    <div class="venue">NeurIPS 2024</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://academic.oup.com/biometrics/article/80/1/ujad005/7609159">Robust data integration from multiple external sources for generalized linear models with binary outcomes</a>
                    </div>
                    <div class="authors"><em>Kyuseong Choi</em>, Jeremy M.G. Taylor, Peisong Han</div>
                    <div class="venue">Biometrics, Volume 80, Issue 1, March 2024</div>
                </div>
                <div class="paper-item">
                    <div class="paper-title">
                        <a href="https://academic.oup.com/biomet/article-abstract/110/1/119/6567343">Data integration: exploiting ratios of parameter estimates from a reduced external model</a>
                    </div>
                    <div class="authors">Jeremy M.G. Taylor, <em>Kyuseong Choi</em>, Peisong Han</div>
                    <div class="venue">Biometrika, Volume 110, Issue 1, March 2023, Pages 119-134</div>
                </div>
            </div>

            <div class="section" id="in-progress">
                <h2>Work in Progress</h2>
                <div class="paper-item">
                    <div class="paper-title">Gaussian approximation in Reproducing Kernel Hilbert spaces, applications to Kernel Ridge Regression</div>
                    <div class="authors"><em>Kyuseong Choi</em>, Kengo Kato</div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
