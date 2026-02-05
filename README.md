<!DOCTYPE html> 

<html lang=”en”> 

<head> 

    <meta charset=”UTF-8”> 

    <meta name=”viewport” content=”width=device-width, initial-scale=1.0”> 

    <title>Ahmed Khalil – Marketing & Business Development</title> 

    <style> 

    { 

            Margin: 0; 

            Padding: 0; 

            Box-sizing: border-box; 

        } 

 

        :root { 

            --primary: #1a1a2e; 

            --accent: #e94560; 

            --secondary: #16213e; 

            --text: #eaeaea; 

            --muted: #a0a0a0; 

            --card: #0f3460; 

        } 

 

        Body { 

            Font-family: ‘Segoe UI’, Tahoma, Geneva, Verdana, sans-serif; 

            Background-color: var(--primary); 

            Color: var(--text); 

            Line-height: 1.6; 

            Overflow-x: hidden; 

        } 

 

        Body::before { 

            Content: ‘’; 

            Position: fixed; 

            Top: 0; 

            Left: 0; 

            Width: 100%; 

            Height: 100%; 

            Background-image: url(“data:image/svg+xml,%3Csvg width=’60’ height=’60’ viewBox=’0 0 60 60’ xmlns=’http://www.w3.org/2000/svg’%3E%3Cg fill=’none’ fill-rule=’evenodd’%3E%3Cg fill=’%23ffffff’ fill-opacity=’0.02’%3E%3Cpath d=’M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z’/%3E%3C/g%3E%3C/g%3E%3C/svg%3E”); 

            Pointer-events: none; 

            z-index: -1; 

        } 

 

        Nav { 

            Position: fixed; 

            Top: 0; 

            Width: 100%; 

            Background: rgba(26, 26, 46, 0.95); 

            Backdrop-filter: blur(10px); 

            Border-bottom: 1px solid rgba(255,255,255,0.1); 

            z-index: 1000; 

            padding: 1rem 0; 

        } 

 

        .nav-container { 

            Max-width: 1100px; 

            Margin: 0 auto; 

            Padding: 0 2rem; 

            Display: flex; 

            Justify-content: space-between; 

            Align-items: center; 

        } 

 

        .logo { 

            Font-size: 1.5rem; 

            Font-weight: 700; 

            Color: var(--accent); 

            Text-decoration: none; 

            Letter-spacing: -0.5px; 

        } 

 

        .nav-links { 

            Display: flex; 

            Gap: 2rem; 

            List-style: none; 

        } 

 

        .nav-links a { 

            Color: var(--muted); 

            Text-decoration: none; 

            Font-size: 0.9rem; 

            Font-weight: 500; 

            Transition: color 0.3s; 

            Position: relative; 

        } 

 

        .nav-links a:hover { 

            Color: var(--text); 

        } 

 

        .nav-links a::after { 

            Content: ‘’; 

            Position: absolute; 

            Bottom: -5px; 

            Left: 0; 

            Width: 0; 

            Height: 2px; 

            Background: var(--accent); 

            Transition: width 0.3s; 

        } 

 

        .nav-links a:hover::after { 

            Width: 100%; 

        } 

 

        .hero { 

            Min-height: 100vh; 

            Display: flex; 

            Align-items: center; 

            Padding: 6rem 2rem 4rem; 

            Max-width: 1100px; 

            Margin: 0 auto; 

            Gap: 4rem; 

        } 

 

        .hero-content { 

            Flex: 1; 

        } 

 

        .hero-badge { 

            Display: inline-block; 

            Background: rgba(233, 69, 96, 0.1); 

            Border: 1px solid rgba(233, 69, 96, 0.3); 

            Color: var(--accent); 

            Padding: 0.5rem 1rem; 

            Border-radius: 20px; 

            Font-size: 0.85rem; 

            Font-weight: 600; 

            Margin-bottom: 1.5rem; 

            Text-transform: uppercase; 

            Letter-spacing: 0.5px; 

        } 

 

        .hero h1 { 

            Font-size: 3.5rem; 

            Font-weight: 800; 

            Line-height: 1.1; 

            Margin-bottom: 1.5rem; 

            Letter-spacing: -1px; 

        } 

 

        .hero h1 span { 

            Color: var(--accent); 

            Position: relative; 

        } 

 

        .hero h1 span::after { 

            Content: ‘’; 

            Position: absolute; 

            Bottom: 5px; 

            Left: 0; 

            Width: 100%; 

            Height: 8px; 

            Background: rgba(233, 69, 96, 0.2); 

            z-index: -1; 

        } 

 

        .hero p { 

            Font-size: 1.1rem; 

            Color: var(--muted); 

            Margin-bottom: 2rem; 

            Max-width: 500px; 

            Line-height: 1.8; 

        } 

 

        .hero-buttons { 

            Display: flex; 

            Gap: 1rem; 

            Margin-bottom: 3rem; 

            Flex-wrap: wrap; 

        } 

 

        .btn-primary { 

            Background: var(--accent); 

            Color: white; 

            Padding: 0.9rem 2rem; 

            Border-radius: 6px; 

            Text-decoration: none; 

            Font-weight: 600; 

            Transition: all 0.3s; 

            Border: 2px solid var(--accent); 

            Display: inline-block; 

        } 

 

        .btn-primary:hover { 

            Background: transparent; 

            Color: var(--accent); 

            Transform: translateY(-2px); 

            Box-shadow: 0 10px 20px rgba(233, 69, 96, 0.2); 

        } 

 

        .btn-secondary { 

            Background: transparent; 

            Color: var(--text); 

            Padding: 0.9rem 2rem; 

            Border-radius: 6px; 

            Text-decoration: none; 

            Font-weight: 600; 

            Border: 2px solid rgba(255,255,255,0.2); 

            Transition: all 0.3s; 

            Display: inline-block; 

        } 

 

        .btn-secondary:hover { 

            Border-color: var(--text); 

            Background: rgba(255,255,255,0.05); 

        } 

 

        .hero-stats { 

            Display: flex; 

            Gap: 3rem; 

            Flex-wrap: wrap; 

        } 

 

        .stat { 

            Text-align: left; 

        } 

 

        .stat-number { 

            Font-size: 2rem; 

            Font-weight: 800; 

            Color: var(--accent); 

            Display: block; 

        } 

 

        .stat-label { 

            Font-size: 0.85rem; 

            Color: var(--muted); 

            Text-transform: uppercase; 

            Letter-spacing: 0.5px; 

        } 

 

        .hero-image { 

            Flex: 0 0 400px; 

            Position: relative; 

        } 

 

        .hero-image img { 

            Width: 100%; 

            Border-radius: 12px; 

            Box-shadow: 0 20px 40px rgba(0,0,0,0.4); 

            Object-fit: cover; 

            Height: 500px; 

            Object-position: center top; 

        } 

 

        Section { 

            Padding: 5rem 2rem; 

            Max-width: 1100px; 

            Margin: 0 auto; 

        } 

 

        .section-header { 

            Margin-bottom: 3rem; 

            Position: relative; 

        } 

 

        .section-header h2 { 

            Font-size: 2.5rem; 

            Font-weight: 700; 

            Margin-bottom: 1rem; 

            Display: inline-block; 

        } 

 

        .section-header h2::after { 

            Content: ‘’; 

            Display: block; 

            Width: 60px; 

            Height: 4px; 

            Background: var(--accent); 

            Margin-top: 0.5rem; 

            Border-radius: 2px; 

        } 

 

        .section-header p { 

            Color: var(--muted); 

            Max-width: 600px; 

            Font-size: 1.05rem; 

        } 

 

        .services-grid { 

            Display: grid; 

            Grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); 

            Gap: 2rem; 

        } 

 

        .service-card { 

            Background: var(--secondary); 

            Border: 1px solid rgba(255,255,255,0.05); 

            Border-radius: 12px; 

            Padding: 2.5rem; 

            Transition: all 0.3s; 

            Position: relative; 

            Overflow: hidden; 

        } 

 

        .service-card::before { 

            Content: ‘’; 

            Position: absolute; 

            Top: 0; 

            Left: 0; 

            Width: 100%; 

            Height: 3px; 

            Background: var(--accent); 

            Transform: scaleX(0); 

            Transition: transform 0.3s; 

        } 

 

        .service-card:hover { 

            Transform: translateY(-5px); 

            Border-color: rgba(233, 69, 96, 0.3); 

            Box-shadow: 0 15px 30px rgba(0,0,0,0.3); 

        } 

 

        .service-card:hover::before { 

            Transform: scaleX(1); 

        } 

 

        .service-icon { 

            Width: 50px; 

            Height: 50px; 

            Background: rgba(233, 69, 96, 0.1); 

            Border-radius: 10px; 

            Display: flex; 

            Align-items: center; 

            Justify-content: center; 

            Margin-bottom: 1.5rem; 

            Font-size: 1.5rem; 

        } 

 

        .service-card h3 { 

            Font-size: 1.3rem; 

            Margin-bottom: 1rem; 

            Color: var(--text); 

        } 

 

        .service-card p { 

            Color: var(--muted); 

            Font-size: 0.95rem; 

            Line-height: 1.7; 

            Margin-bottom: 1.5rem; 

        } 

 

        .service-tags { 

            Display: flex; 

            Flex-wrap: wrap; 

            Gap: 0.5rem; 

        } 

 

        .tag { 

            Background: rgba(255,255,255,0.05); 

            Padding: 0.4rem 0.8rem; 

            Border-radius: 20px; 

            Font-size: 0.8rem; 

            Color: var(--muted); 

            Border: 1px solid rgba(255,255,255,0.1); 

        } 

 

        .work-grid { 

            Display: grid; 

            Grid-template-columns: repeat(auto-fit, minmax(350px, 1fr)); 

            Gap: 2rem; 

        } 

 

        .work-item { 

            Background: var(--secondary); 

            Border-radius: 12px; 

            Overflow: hidden; 

            Border: 1px solid rgba(255,255,255,0.05); 

            Transition: all 0.3s; 

        } 

 

        .work-item:hover { 

            Transform: translateY(-5px); 

            Box-shadow: 0 20px 40px rgba(0,0,0,0.4); 

        } 

 

        .work-image { 

            Height: 220px; 

            Background: linear-gradient(135deg, var(--card) 0%, var(--secondary) 100%); 

            Position: relative; 

            Overflow: hidden; 

            Display: flex; 

            Align-items: center; 

            Justify-content: center; 

        } 

 

        .work-image::after { 

            Content: attr(data-category); 

            Position: absolute; 

            Top: 1rem; 

            Left: 1rem; 

            Background: rgba(0,0,0,0.6); 

            Padding: 0.4rem 1rem; 

            Border-radius: 20px; 

            Font-size: 0.75rem; 

            Font-weight: 600; 

            Text-transform: uppercase; 

            Letter-spacing: 0.5px; 

        } 

 

        .work-placeholder { 

            Font-size: 3rem; 

            Opacity: 0.3; 

        } 

 

        .work-content { 

            Padding: 2rem; 

        } 

 

        .work-content h3 { 

            Font-size: 1.3rem; 

            Margin-bottom: 0.5rem; 

        } 

 

        .work-content p { 

            Color: var(--muted); 

            Font-size: 0.95rem; 

            Margin-bottom: 1.5rem; 

            Line-height: 1.6; 

        } 

 

        .work-metrics { 

            Display: flex; 

            Gap: 2rem; 

            Padding-top: 1.5rem; 

            Border-top: 1px solid rgba(255,255,255,0.1); 

        } 

 

        .metric { 

            Text-align: center; 

        } 

 

        .metric-value { 

            Font-size: 1.5rem; 

            Font-weight: 700; 

            Color: var(--accent); 

            Display: block; 

        } 

 

        .metric-label { 

            Font-size: 0.75rem; 

            Color: var(--muted); 

            Text-transform: uppercase; 

        } 

 

        .timeline { 

            Position: relative; 

            Padding-left: 2rem; 

        } 

 

        .timeline::before { 

            Content: ‘’; 

            Position: absolute; 

            Left: 0; 

            Top: 0; 

            Bottom: 0; 

            Width: 2px; 

            Background: linear-gradient(to bottom, var(--accent), transparent); 

        } 

 

        .timeline-item { 

            Position: relative; 

            Padding-bottom: 3rem; 

            Padding-left: 2rem; 

        } 

 

        .timeline-item::before { 

            Content: ‘’; 

            Position: absolute; 

            Left: -2rem; 

            Top: 0.5rem; 

            Width: 12px; 

            Height: 12px; 

            Background: var(--accent); 

            Border-radius: 50%; 

            Border: 3px solid var(--primary); 

            Box-shadow: 0 0 0 3px rgba(233, 69, 96, 0.3); 

        } 

 

        .timeline-date { 

            Font-size: 0.85rem; 

            Color: var(--accent); 

            Font-weight: 600; 

            Margin-bottom: 0.5rem; 

            Display: block; 

        } 

 

        .timeline-item h3 { 

            Font-size: 1.2rem; 

            Margin-bottom: 0.25rem; 

        } 

 

        .timeline-item .company { 

            Color: var(--muted); 

            Font-size: 0.95rem; 

            Margin-bottom: 1rem; 

            Display: block; 

        } 

 

        .timeline-item p { 

            Color: var(--muted); 

            Font-size: 0.95rem; 

            Line-height: 1.7; 

            Margin-bottom: 1rem; 

        } 

 

        .achievements { 

            List-style: none; 

        } 

 

        .achievements li { 

            Padding-left: 1.5rem; 

            Position: relative; 

            Margin-bottom: 0.5rem; 

            Color: var(--text); 

            Font-size: 0.9rem; 

        } 

 

        .achievements li::before { 

            Content: ‘→’; 

            Position: absolute; 

            Left: 0; 

            Color: var(--accent); 

            Font-weight: bold; 

        } 

 

        .skills-container { 

            Display: grid; 

            Grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); 

            Gap: 3rem; 

        } 

 

        .skill-category h3 { 

            Font-size: 1.1rem; 

            Margin-bottom: 1.5rem; 

            Color: var(--accent); 

            Text-transform: uppercase; 

            Letter-spacing: 1px; 

            Font-size: 0.9rem; 

        } 

 

        .skill-list { 

            List-style: none; 

        } 

 

        .skill-list li { 

            Padding: 0.8rem 0; 

            Border-bottom: 1px solid rgba(255,255,255,0.05); 

            Display: flex; 

            Justify-content: space-between; 

            Align-items: center; 

            Font-size: 0.95rem; 

        } 

 

        .skill-level { 

            Width: 80px; 

            Height: 4px; 

            Background: rgba(255,255,255,0.1); 

            Border-radius: 2px; 

            Overflow: hidden; 

        } 

 

        .skill-fill { 

            Height: 100%; 

            Background: var(--accent); 

            Border-radius: 2px; 

        } 

 

        .testimonials-grid { 

            Display: grid; 

            Grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); 

            Gap: 2rem; 

        } 

 

        .testimonial { 

            Background: var(--secondary); 

            Padding: 2.5rem; 

            Border-radius: 12px; 

            Border: 1px solid rgba(255,255,255,0.05); 

            Position: relative; 

        } 

 

        .testimonial::before { 

            Content: ‘”’; 

            Position: absolute; 

            Top: 1rem; 

            Right: 2rem; 

            Font-size: 4rem; 

            Color: var(--accent); 

            Opacity: 0.2; 

            Font-family: Georgia, serif; 

            Line-height: 1; 

        } 

 

        .testimonial-text { 

            Font-size: 1rem; 

            Line-height: 1.8; 

            Margin-bottom: 2rem; 

            Color: var(--text); 

            Font-style: italic; 

        } 

 

        .testimonial-author { 

            Display: flex; 

            Align-items: center; 

            Gap: 1rem; 

        } 

 

        .author-avatar { 

            Width: 50px; 

            Height: 50px; 

            Border-radius: 50%; 

            Background: var(--card); 

            Display: flex; 

            Align-items: center; 

            Justify-content: center; 

            Font-weight: 700; 

            Color: var(--accent); 

            Border: 2px solid rgba(233, 69, 96, 0.3); 

        } 

 

        .author-info h4 { 

            Font-size: 1rem; 

            Margin-bottom: 0.25rem; 

        } 

 

        .author-info span { 

            Font-size: 0.85rem; 

            Color: var(--muted); 

        } 

 

        .contact-container { 

            Display: grid; 

            Grid-template-columns: 1fr 1fr; 

            Gap: 4rem; 

            Align-items: start; 

        } 

 

        .contact-info h3 { 

            Font-size: 1.8rem; 

            Margin-bottom: 1rem; 

        } 

 

        .contact-info > p { 

            Color: var(--muted); 

            Margin-bottom: 2rem; 

            Line-height: 1.8; 

        } 

 

        .contact-methods { 

            Display: flex; 

            Flex-direction: column; 

            Gap: 1.5rem; 

        } 

 

        .contact-method { 

            Display: flex; 

            Align-items: center; 

            Gap: 1rem; 

            Padding: 1.5rem; 

            Background: var(--secondary); 

            Border-radius: 10px; 

            Border: 1px solid rgba(255,255,255,0.05); 

            Transition: all 0.3s; 

            Text-decoration: none; 

            Color: var(--text); 

        } 

 

        .contact-method:hover { 

            Border-color: rgba(233, 69, 96, 0.3); 

            Transform: translateX(5px); 

        } 

 

        .contact-icon { 

            Width: 50px; 

            Height: 50px; 

            Background: rgba(233, 69, 96, 0.1); 

            Border-radius: 10px; 

            Display: flex; 

            Align-items: center; 

            Justify-content: center; 

            Font-size: 1.3rem; 

        } 

 

        .contact-details h4 { 

            Font-size: 1rem; 

            Margin-bottom: 0.25rem; 

        } 

 

        .contact-details span { 

            Font-size: 0.9rem; 

            Color: var(--muted); 

        } 

 

        .contact-form { 

            Background: var(--secondary); 

            Padding: 2.5rem; 

            Border-radius: 12px; 

            Border: 1px solid rgba(255,255,255,0.05); 

        } 

 

        .form-group { 

            Margin-bottom: 1.5rem; 

        } 

 

        .form-group label { 

            Display: block; 

            Margin-bottom: 0.5rem; 

            Font-size: 0.9rem; 

            Font-weight: 500; 

        } 

 

        .form-group input, 

        .form-group textarea { 

            Width: 100%; 

            Padding: 0.9rem; 

            Background: var(--primary); 

            Border: 1px solid rgba(255,255,255,0.1); 

            Border-radius: 6px; 

            Color: var(--text); 

            Font-family: inherit; 

            Font-size: 0.95rem; 

            Transition: border-color 0.3s; 

        } 

 

        .form-group input:focus, 

        .form-group textarea:focus { 

            Outline: none; 

            Border-color: var(--accent); 

        } 

 

        .form-group textarea { 

            Min-height: 120px; 

            Resize: vertical; 

        } 

 

        Footer { 

            Border-top: 1px solid rgba(255,255,255,0.1); 

            Padding: 3rem 2rem; 

            Text-align: center; 

            Color: var(--muted); 

            Font-size: 0.9rem; 

        } 

 

        .social-links { 

            Display: flex; 

            Justify-content: center; 

            Gap: 1rem; 

            Margin-bottom: 1.5rem; 

        } 

 

        .social-links a { 

            Width: 40px; 

            Height: 40px; 

            Border-radius: 50%; 

            Background: var(--secondary); 

            Display: flex; 

            Align-items: center; 

            Justify-content: center; 

            Text-decoration: none; 

            Color: var(--muted); 

            Border: 1px solid rgba(255,255,255,0.1); 

            Transition: all 0.3s; 

        } 

 

        .social-links a:hover { 

            Background: var(--accent); 

            Color: white; 

            Border-color: var(--accent); 

            Transform: translateY(-3px); 

        } 

 

        .mobile-menu-btn { 

            Display: none; 

            Background: none; 

            Border: none; 

            Color: var(--text); 

            Font-size: 1.5rem; 

            Cursor: pointer; 

        } 

 

        @media (max-width: 900px) { 

            .hero { 

                Flex-direction: column; 

                Text-align: center; 

                Gap: 3rem; 

            } 

 

            .hero h1 { 

                Font-size: 2.5rem; 

            } 

 

            .hero-stats { 

                Justify-content: center; 

            } 

 

            .hero-image { 

                Flex: none; 

                Width: 100%; 

                Max-width: 350px; 

            } 

 

            .contact-container { 

                Grid-template-columns: 1fr; 

            } 

 

            .nav-links { 

                Display: none; 

            } 

 

            .mobile-menu-btn { 

                Display: block; 

            } 

        } 

 

        @media (max-width: 600px) { 

            .hero h1 { 

                Font-size: 2rem; 

            } 

 

            .section-header h2 { 

                Font-size: 1.8rem; 

            } 

 

            .services-grid, 

            .work-grid { 

                Grid-template-columns: 1fr; 

            } 

        } 

 

        Html { 

            Scroll-behavior: smooth; 

        } 

 

        ::selection { 

            Background: var(--accent); 

            Color: white; 

        } 

    </style> 

</head> 

<body> 

 

    <nav> 

        <div class=”nav-container”> 

            <a href=”#” class=”logo”>Ahmed Khalil</a> 

            <ul class=”nav-links”> 

                <li><a href=”#services”>Services</a></li> 

                <li><a href=”#work”>Work</a></li> 

                <li><a href=”#about”>Experience</a></li> 

                <li><a href=”#contact”>Contact</a></li> 

            </ul> 

            <button class=”mobile-menu-btn”>☰</button> 

        </div> 

    </nav> 

 

    <section class=”hero”> 

        <div class=”hero-content”> 

            <div class=”hero-badge”>Available for Projects</div> 

            <h1>Marketing Strategist & <span>Business Developer</span></h1> 

            <p>I help businesses grow through strategic marketing, exceptional customer experiences, and smart business development. 8+ years turning ideas into revenue across Dubai and MENA markets.</p> 

             

            <div class=”hero-buttons”> 

                <a href=”#work” class=”btn-primary”>See My Work</a> 

                <a href=”#contact” class=”btn-secondary”>Get in Touch</a> 

            </div> 

 

            <div class=”hero-stats”> 

                <div class=”stat”> 

                    <span class=”stat-number”>15K+</span> 

                    <span class=”stat-label”>Community Built</span> 

                </div> 

                <div class=”stat”> 

                    <span class=”stat-number”>42</span> 

                    <span class=”stat-label”>Happy Clients</span> 

                </div> 

                <div class=”stat”> 

                    <span class=”stat-number”>8+</span> 

                    <span class=”stat-label”>Years Experience</span> 

                </div> 

            </div> 

        </div> 

 

        <div class=”hero-image”> 

            <img src=”photo.jpg” alt=”Ahmed Khalil in Dubai”> 

        </div> 

    </section> 

 

    <section id=”services”> 

        <div class=”section-header”> 

            <h2>What I Do</h2> 

            <p>Three core pillars that drive business growth: attracting customers, keeping them happy, and building lasting partnerships.</p> 

        </div> 

 

        <div class=”services-grid”> 

            <div class=”service-card”> 

                <div class=”service-icon”>📈</div> 

                <h3>Digital Marketing</h3> 

                <p>Strategic campaigns that actually convert. I specialize in Meta advertising, content strategy, and building engaged online communities from scratch.</p> 

                <div class=”service-tags”> 

                    <span class=”tag”>Meta Ads</span> 

                    <span class=”tag”>Content Strategy</span> 

                    <span class=”tag”>SEO</span> 

                    <span class=”tag”>Analytics</span> 

                </div> 

            </div> 

 

            <div class=”service-card”> 

                <div class=”service-icon”>💬</div> 

                <h3>Customer Experience</h3> 

                <p>Great marketing brings them in, great service keeps them. I design customer journeys that build loyalty and turn buyers into advocates.</p> 

                <div class=”service-tags”> 

                    <span class=”tag”>CRM</span> 

                    <span class=”tag”>Community Mgmt</span> 

                    <span class=”tag”>Retention</span> 

                    <span class=”tag”>Support Systems</span> 

                </div> 

            </div> 

 

            <div class=”service-card”> 

                <div class=”service-icon”>🤝</div> 

                <h3>Business Development</h3> 

                <p>Finding opportunities and closing deals. From lead generation to partnership building, I focus on sustainable revenue growth.</p> 

                <div class=”service-tags”> 

                    <span class=”tag”>Lead Gen</span> 

                    <span class=”tag”>B2B Sales</span> 

                    <span class=”tag”>Partnerships</span> 

                    <span class=”tag”>Market Research</span> 

                </div> 

            </div> 

        </div> 

    </section> 

 

    <section id=”work”> 

        <div class=”section-header”> 

            <h2>Featured Projects</h2> 

            <p>Real results from real work. Here’s how I’ve helped businesses grow their presence and revenue.</p> 

        </div> 

 

        <div class=”work-grid”> 

            <div class=”work-item”> 

                <div class=”work-image” data-category=”E-Commerce”> 

                    <div class=”work-placeholder”>🛍️</div> 

                </div> 

                <div class=”work-content”> 

                    <h3>New Look Style Growth</h3> 

                    <p>Took a new online store from zero social presence to 15,000 engaged followers. Managed daily content, customer inquiries, and paid campaigns that drove actual sales.</p> 

                    <div class=”work-metrics”> 

                        <div class=”metric”> 

                            <span class=”metric-value”>15K</span> 

                            <span class=”metric-label”>Followers</span> 

                        </div> 

                        <div class=”metric”> 

                            <span class=”metric-value”>6.8%</span> 

                            <span class=”metric-label”>Engagement</span> 

                        </div> 

                        <div class=”metric”> 

                            <span class=”metric-value”>3x</span> 

                            <span class=”metric-label”>ROI</span> 

                        </div> 

                    </div> 

                </div> 

            </div> 

 

            <div class=”work-item”> 

                <div class=”work-image” data-category=”F&B”> 

                    <div class=”work-placeholder”>🍔</div> 

                </div> 

                <div class=”work-content”> 

                    <h3>Wild Burger Community</h3> 

                    <p>Built a local restaurant’s social presence from scratch. Created content that resonated with locals, managed daily community engagement, and ran promotions that filled seats.</p> 

                    <div class=”work-metrics”> 

                        <div class=”metric”> 

                            <span class=”metric-value”>14K</span> 

                            <span class=”metric-label”>New Fans</span> 

                        </div> 

                        <div class=”metric”> 

                            <span class=”metric-value”>40%</span> 

                            <span class=”metric-label”>Traffic ↑</span> 

                        </div> 

                        <div class=”metric”> 

                            <span class=”metric-value”>2</span> 

                            <span class=”metric-label”>Locations</span> 

                        </div> 

                    </div> 

                </div> 

            </div> 

 

            <div class=”work-item”> 

                <div class=”work-image” data-category=”Finance”> 

                    <div class=”work-placeholder”>💼</div> 

                </div> 

                <div class=”work-content”> 

                    <h3>Royal Citadel Sales</h3> 

                    <p>Leading sales team in competitive financial services. Personally closed 23 high-net-worth deals while mentoring team to exceed targets through relationship-based selling.</p> 

                    <div class=”work-metrics”> 

                        <div class=”metric”> 

                            <span class=”metric-value”>23</span> 

                            <span class=”metric-label”>Deals Closed</span> 

                        </div> 

                        <div class=”metric”> 

                            <span class=”metric-value”>19</span> 

                            <span class=”metric-label”>Team Supports</span> 

                        </div> 

                        <div class=”metric”> 

                            <span class=”metric-value”>Top</span> 

                            <span class=”metric-label”>Performer</span> 

                        </div> 

                    </div> 

                </div> 

            </div> 

        </div> 

    </section> 

 

    <section id=”about”> 

        <div class=”section-header”> 

            <h2>My Journey</h2> 

            <p>From architecture to marketing to sales leadership—bringing creative precision to business growth.</p> 

        </div> 

 

        <div class=”timeline”> 

            <div class=”timeline-item”> 

                <span class=”timeline-date”>July 2024 – Present</span> 

                <h3>Sales Manager</h3> 

                <span class=”company”>Royal Citadel Financial Services, Dubai UAE</span> 

                <p>Leading and mentoring sales team in high-competition financial services market. Focus on high-net-worth client acquisition and relationship building.</p> 

                <ul class=”achievements”> 

                    <li>Personally closed 23 HNW client deals</li> 

                    <li>Supported team in securing additional 19 clients</li> 

                    <li>Developed client-centric prospecting strategies</li> 

                    <li>Analyzed performance metrics to improve conversion rates</li> 

                </ul> 

            </div> 

 

            <div class=”timeline-item”> 

                <span class=”timeline-date”>April 2024 – September 2024</span> 

                <h3>Freelance Sales Officer</h3> 

                <span class=”company”>Financial Broker, Dubai UAE</span> 

                <p>Consulted clients on banking products including personal and business loans. Managed full sales cycle from qualification to approval.</p> 

                <ul class=”achievements”> 

                    <li>Conducted detailed financial needs assessments</li> 

                    <li>Coordinated with banks for faster processing</li> 

                    <li>Maintained compliance with banking policies</li> 

                    <li>Improved loan approval success rates</li> 

                </ul> 

            </div> 

 

            <div class=”timeline-item”> 

                <span class=”timeline-date”>March 2017 – December 2024</span> 

                <h3>Digital Marketing Specialist</h3> 

                <span class=”company”>New Look Style Online Store, Egypt</span> 

                <p>Built brand’s digital presence from ground up. Managed social media, paid ads, and customer service—handling everything from content to complaints.</p> 

                <ul class=”achievements”> 

                    <li>Grew Facebook from 0 to 15,000+ engaged followers</li> 

                    <li>Managed daily content, stories, and community engagement</li> 

                    <li>Optimized paid campaigns for maximum ROI</li> 

                    <li>Handled customer inquiries to build brand loyalty</li> 

                </ul> 

            </div> 

 

            <div class=”timeline-item”> 

                <span class=”timeline-date”>June 2018 – May 2020</span> 

                <h3>Social Media Marketer</h3> 

                <span class=”company”>Wild Burger Ismailia, Egypt</span> 

                <p>Owned full content calendar and community management for local restaurant. Focus on driving foot traffic through engaging local content.</p> 

                <ul class=”achievements”> 

                    <li>Grew followers by 14,000 in two years</li> 

                    <li>Designed visual content and promotional campaigns</li> 

                    <li>Managed daily posting and community engagement</li> 

                    <li>Collaborated with management on offers and events</li> 

                </ul> 

            </div> 

 

            <div class=”timeline-item”> 

                <span class=”timeline-date”>February 2017 – February 2018</span> 

                <h3>Project Architect</h3> 

                <span class=”company”>Ehaf Consulting Engineers, Egypt</span> 

                <p>Led architectural projects from concept to completion. Developed visual communication skills and attention to detail that now inform my marketing work.</p> 

                <ul class=”achievements”> 

                    <li>Managed projects ensuring compliance and quality</li> 

                    <li>Created design presentations and visual materials</li> 

                    <li>Coordinated with multidisciplinary teams</li> 

                    <li>Applied architectural thinking to brand building</li> 

                </ul> 

            </div> 

        </div> 

    </section> 

 

    <section> 

        <div class=”section-header”> 

            <h2>Skills & Tools</h2> 

            <p>The practical abilities I bring to every project.</p> 

        </div> 

 

        <div class=”skills-container”> 

            <div class=”skill-category”> 

                <h3>Marketing</h3> 

                <ul class=”skill-list”> 

                    <li> 

                        Meta Advertising 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 95%”></div></div> 

                    </li> 

                    <li> 

                        Content Creation 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 90%”></div></div> 

                    </li> 

                    <li> 

                        Google Ads 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 85%”></div></div> 

                    </li> 

                    <li> 

                        SEO & Analytics 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 80%”></div></div> 

                    </li> 

                    <li> 

                        Email Marketing 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 85%”></div></div> 

                    </li> 

                </ul> 

            </div> 

 

            <div class=”skill-category”> 

                <h3>Sales & BD</h3> 

                <ul class=”skill-list”> 

                    <li> 

                        Lead Generation 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 95%”></div></div> 

                    </li> 

                    <li> 

                        Client Relations 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 95%”></div></div> 

                    </li> 

                    <li> 

                        Negotiation 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 90%”></div></div> 

                    </li> 

                    <li> 

                        CRM Management 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 85%”></div></div> 

                    </li> 

                    <li> 

                        Market Research 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 80%”></div></div> 

                    </li> 

                </ul> 

            </div> 

 

            <div class=”skill-category”> 

                <h3>Customer Care</h3> 

                <ul class=”skill-list”> 

                    <li> 

                        Community Management 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 95%”></div></div> 

                    </li> 

                    <li> 

                        Conflict Resolution 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 90%”></div></div> 

                    </li> 

                    <li> 

                        Support Systems 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 85%”></div></div> 

                    </li> 

                    <li> 

                        Retention Strategy 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 88%”></div></div> 

                    </li> 

                    <li> 

                        Feedback Analysis 

                        <div class=”skill-level”><div class=”skill-fill” style=”width: 85%”></div></div> 

                    </li> 

                </ul> 

            </div> 

        </div> 

    </section> 

 

    <section style=”background: var(--secondary); margin: 0; max-width: 100%; padding: 5rem 2rem;”> 

        <div style=”max-width: 1100px; margin: 0 auto;”> 

            <div class=”section-header”> 

                <h2>What People Say</h2> 

                <p>Feedback from clients and colleagues I’ve worked with.</p> 

            </div> 

 

            <div class=”testimonials-grid”> 

                <div class=”testimonial”> 

                    <p class=”testimonial-text”>Ahmed doesn’t just run ads—he understands customer psychology. He turned our social media into a real community that actually buys. The ROI speaks for itself.</p> 

                    <div class=”testimonial-author”> 

                        <div class=”author-avatar”>MR</div> 

                        <div class=”author-info”> 

                            <h4>Mohammed Rashid</h4> 

                            <span>Owner, New Look Style</span> 

                        </div> 

                    </div> 

                </div> 

 

                <div class=”testimonial”> 

                    <p class=”testimonial-text”>Working with Ahmed on Wild Burger was a game-changer. He handled everything from posting to customer complaints, freeing us up to focus on the food. Our regulars found us through his work.</p> 

                    <div class=”testimonial-author”> 

                        <div class=”author-avatar”>AK</div> 

                        <div class=”author-info”> 

                            <h4>Ahmed Khaled</h4> 

                            <span>Co-founder, Wild Burger</span> 

                        </div> 

                    </div> 

                </div> 

 

                <div class=”testimonial”> 

                    <p class=”testimonial-text”>Rare to find someone who can both strategize marketing and close high-value sales. Ahmed brings the full package—creative thinking with business results.</p> 

                    <div class=”testimonial-author”> 

                        <div class=”author-avatar”>SW</div> 

                        <div class=”author-info”> 

                            <h4>Samir Wilson</h4> 

                            <span>Director, Royal Citadel</span> 

                        </div> 

                    </div> 

                </div> 

            </div> 

        </div> 

    </section> 

 

    <section id=”contact”> 

        <div class=”section-header”> 

            <h2>Let’s Work Together</h2> 

            <p>Have a project in mind? I’m currently open to new opportunities in Dubai and remote work.</p> 

        </div> 

 

        <div class=”contact-container”> 

            <div class=”contact-info”> 

                <h3>Get in Touch</h3> 

                <p>Whether you need marketing strategy, sales leadership, or customer experience improvements—I’d love to hear about your challenges and how I can help.</p> 

                 

                <div class=”contact-methods”> 

                    <a href=mailto:kheliooo10@gmail.com class=”contact-method”> 

                        <div class=”contact-icon”>✉️</div> 

                        <div class=”contact-details”> 

                            <h4>Email</h4> 

                            <span>kheliooo10@gmail.com</span> 

                        </div> 

                    </a> 

 

                    <a href=tel:+971551501520 class=”contact-method”> 

                        <div class=”contact-icon”>📱</div> 

                        <div class=”contact-details”> 

                            <h4>Phone</h4> 

                            <span>+971 55 150 1520</span> 

                        </div> 

                    </a> 

 

                    <div class=”contact-method” style=”cursor: default;”> 

                        <div class=”contact-icon”>📍</div> 

                        <div class=”contact-details”> 

                            <h4>Location</h4> 

                            <span>Dubai, UAE (Open to Remote)</span> 

                        </div> 

                    </div> 

                </div> 

            </div> 

 

            <form class=”contact-form” onsubmit=”event.preventDefault(); alert(‘Thanks for reaching out! I\’ll get back to you soon.’);”> 

                <div class=”form-group”> 

                    <label for=”name”>Your Name</label> 

                    <input type=”text” id=”name” placeholder=”John Smith” required> 

                </div> 

                 

                <div class=”form-group”> 

                    <label for=”email”>Email Address</label> 

                    <input type=”email” id=”email” placeholder=john@company.com required> 

                </div> 

                 

                <div class=”form-group”> 

                    <label for=”message”>Tell me about your project</label> 

                    <textarea id=”message” placeholder=”I need help with…” required></textarea> 

                </div> 

                 

                <button type=”submit” class=”btn-primary” style=”width: 100%; border: none; cursor: pointer;”>Send Message</button> 

            </form> 

        </div> 

    </section> 

 

    <footer> 

        <div class=”social-links”> 

            <a href=”#” title=”LinkedIn”>in</a> 

            <a href=”#” title=”Twitter”>X</a> 

            <a href=”#” title=”Instagram”>📷</a> 

        </div> 

        <p>&copy; 2025 Ahmed Khalil. Built with care in Dubai.</p> 

    </footer> 

 

    <script> 

        Document.querySelectorAll(‘a[href^=”#”]’).forEach(anchor => { 

            Anchor.addEventListener(‘click’, function € { 

                e.preventDefault(); 

                const target = document.querySelector(this.getAttribute(‘href’)); 

                if (target) { 

                    target.scrollIntoView({ 

                        behavior: ‘smooth’, 

                        block: ‘start’ 

                    }); 

                } 

            }); 

        }); 

 

        Const mobileBtn = document.querySelector(‘.mobile-menu-btn’); 

        Const navLinks = document.querySelector(‘.nav-links’); 

         

        mobileBtn.addEventListener(‘click’, () => { 

            navLinks.style.display = navLinks.style.display === ‘flex’ ? ‘none’ : ‘flex’; 

            if (navLinks.style.display === ‘flex’) { 

                navLinks.style.position = ‘absolute’; 

                navLinks.style.top = ‘100%’; 

                navLinks.style.left = ‘0’; 

                navLinks.style.right = ‘0’; 

                navLinks.style.flexDirection = ‘column’; 

                navLinks.style.background = ‘var(--primary)’; 

                navLinks.style.padding = ‘1rem 2rem’; 

                navLinks.style.borderTop = ‘1px solid rgba(255,255,255,0.1)’; 

            } 

        }); 

 

        Window.addEventListener(‘scroll’, () => { 

            Const nav = document.querySelector(‘nav’); 

            If (window.scrollY > 50) { 

                Nav.style.boxShadow = ‘0 2px 20px rgba(0,0,0,0.3)’; 

            } else { 

                Nav.style.boxShadow = ‘none’; 

            } 

        }); 

    </script> 

 

</body> 

</html> 

 
