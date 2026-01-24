<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MD Pollob - Personal Website</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            overflow-x: hidden;
        }
        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
        }
        a {
            text-decoration: none;
            color: inherit;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            z-index: 100;
            padding: 20px 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: #ff6b35;
        }
        .nav-links {
            list-style: none;
            display: flex;
            gap: 30px;
        }
        .nav-links li a {
            transition: color 0.3s;
        }
        .nav-links li a:hover {
            color: #ff6b35;
        }
        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }
        .hamburger div {
            width: 25px;
            height: 3px;
            background: #333;
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            position: relative;
            overflow: hidden;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://source.unsplash.com/featured/?person,warm') no-repeat center/cover;
            opacity: 0.3;
            z-index: -1;
        }
        .hero-content {
            z-index: 1;
            animation: fadeInUp 1s ease-out;
        }
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
        }
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }
        .btn {
            background: #ff6b35;
            color: white;
            padding: 15px 30px;
            border-radius: 50px;
            transition: transform 0.3s, box-shadow 0.3s;
            display: inline-block;
        }
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(255, 107, 53, 0.3);
        }

        /* Sections */
        section {
            padding: 100px 0;
            opacity: 0;
            transform: translateY(50px);
            transition: opacity 0.6s, transform 0.6s;
        }
        section.visible {
            opacity: 1;
            transform: translateY(0);
        }
        .about, .skills, .portfolio, .contact {
            background: white;
            margin: 20px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            padding: 50px;
        }
        .about {
            display: flex;
            align-items: center;
            gap: 50px;
        }
        .about img {
            width: 300px;
            height: 300px;
            border-radius: 50%;
            object-fit: cover;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        .skills {
            text-align: center;
        }
        .skill-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }
        .skill-item {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
            padding: 30px;
            border-radius: 15px;
            transition: transform 0.3s;
        }
        .skill-item:hover {
            transform: scale(1.05);
        }
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        .portfolio-item {
            background: #f9f9f9;
            border-radius: 15px;
            overflow: hidden;
            transition: transform 0.3s;
        }
        .portfolio-item:hover {
            transform: translateY(-10px);
        }
        .portfolio-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        .contact form {
            max-width: 500px;
            margin: 0 auto;
        }
        .contact input, .contact textarea {
            width: 100%;
            padding: 15px;
            margin-bottom: 20px;
            border: none;
            border-radius: 10px;
            background: #f5f5f5;
            font-family: inherit;
        }

        /* Illustrations (CSS-based) */
        .illustration {
            position: absolute;
            width: 100px;
            height: 100px;
            background: linear-gradient(45deg, #ff6b35, #f7931e);
            border-radius: 50%;
            opacity: 0.1;
            animation: float 6s ease-in-out infinite;
        }
        .illustration:nth-child(1) { top: 20%; left: 10%; }
        .illustration:nth-child(2) { top: 60%; right: 10%; }
        .illustration:nth-child(3) { bottom: 20%; left: 20%; }

        /* Animations */
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: white;
                padding: 20px;
                box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            }
            .nav-links.active {
                display: flex;
            }
            .hamburger {
                display: flex;
            }
            .hero h1 {
                font-size: 2rem;
            }
            .about {
                flex-direction: column;
                text-align: center;
            }
            .about img {
                width: 200px;
                height: 200px;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav class="container">
            <div class="logo">MD Pollob</div>
            <ul class="nav-links">
                <li><a href="#hero">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#portfolio">Portfolio</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <div></div>
                <div></div>
                <div></div>
            </div>
        </nav>
    </header>

    <section id="hero" class="hero">
        <div class="illustration"></div>
        <div class="illustration"></div>
        <div class="illustration"></div>
        <div class="hero-content">
            <h1>Hello, I'm MD Pollob</h1>
            <p>A passionate storyteller, creator, and dreamer. I believe in the power of connection, creativity, and making the world a little warmer, one idea at a time.</p>
            <a href="#about" class="btn">Get to Know Me</a>
        </div>
    </section>

    <section id="about" class="about container">
        <img src="https://source.unsplash.com/featured/?portrait,warm" alt="MD Pollob">
        <div>
            <h2>About Me</h2>
            <p>Hi there! I'm MD Pollob, a curious soul with a heart for adventure and innovation. Whether it's crafting digital experiences or sharing stories that touch the soul, I pour my passion into everything I do. Life's too short not to chase dreams and build meaningful connections.</p>
            <p>When I'm not creating, you'll find me exploring nature, reading heartfelt books, or sipping coffee while pondering the universe. Let's connect and make something beautiful together.</p>
        </div>
    </section>

    <section id="skills" class="skills container">
        <h2>My Skills</h2>
        <div class="skill-grid">
            <div class="skill-item">
                <h3>Creativity</h3>
                <p>Turning ideas into emotional, visual stories.</p>
            </div>
            <div class="skill-item">
                <h3>Tech Wizardry</h3>
                <p>Building responsive websites and apps with love.</p>
            </div>
            <div class="skill-item">
                <h3>Storytelling</h3>
                <p>Crafting narratives that resonate and inspire.</p>
            </div>
            <div class="skill-item">
                <h3>Empathy</h3>
                <p>Understanding people to create human-centered solutions.</p>
            </div>
        </div>
    </section>

    <section id="portfolio" class="portfolio container">
        <h2>My Portfolio</h2>
        <div class="portfolio-grid">
            <div class="portfolio-item">
                <img src="https://source.unsplash.com/featured/?design,creative" alt="Project 1">
                <div style="padding: 20px;">
                    <h3>Creative Design Project</h3>
                    <p>A heartfelt design that blends emotion and functionality.</p>
                </div>
            </div>
            <div class="portfolio-item">
                <img src="https://source.unsplash.com/featured/?web,modern" alt="Project 2">
                <div style="padding: 20px;">
                    <h3>Modern Web App</h3>
                    <p>An interactive experience built with care and innovation.</p>
                </div>
            </div>
            <div class="portfolio-item">
                <img src="https://source.unsplash.com/featured/?story,book" alt="Project 3">
                <div style="padding: 20px;">
                    <h3>Storytelling Campaign</h3>
                    <p>Connecting hearts through powerful narratives.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="contact container">
        <h2>Let's Connect</h2>
        <p>Ready to chat? Drop me a message—I'm all ears!</p>
        <form action="#" method="post">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="email" placeholder="Your Email" required>
            <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
            <button type="submit" class="btn">Send Message</button>
        </form>
    </section>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Mobile menu toggle
        function toggleMenu() {
            document.querySelector('.nav-links').classList.toggle('active');
        }

        // Scroll animations
        const sections = document.querySelectorAll('section');
        const observer = new IntersectionObserver(entries => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, { threshold: 0.1 });
        sections.forEach(section => observer.observe(section));
    </script>
</body>
</html>
