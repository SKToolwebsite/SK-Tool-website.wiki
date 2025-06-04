<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GrowTube - Boost Your YouTube Subscribers</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #FF0000;
            --primary-dark: #CC0000;
            --secondary: #282828;
            --light: #f9f9f9;
            --dark: #212121;
            --gray: #606060;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Roboto', Arial, sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--dark);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            display: flex;
            align-items: center;
        }

        .logo i {
            color: var(--primary);
            font-size: 2rem;
            margin-right: 10px;
        }

        .logo h1 {
            font-size: 1.8rem;
            font-weight: 700;
        }

        .logo span {
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .cta-button {
            background-color: var(--primary);
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: 600;
            transition: background-color 0.3s;
        }

        .cta-button:hover {
            background-color: var(--primary-dark);
            color: white;
        }

        /* Hero Section */
        .hero {
            padding: 150px 0 80px;
            text-align: center;
            background: linear-gradient(135deg, #f9f9f9 0%, #e9e9e9 100%);
        }

        .hero h2 {
            font-size: 3rem;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--gray);
            max-width: 700px;
            margin: 0 auto 40px;
        }

        .hero-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
        }

        .hero-buttons .cta-button {
            font-size: 1.1rem;
            padding: 12px 30px;
        }

        .secondary-button {
            background-color: white;
            color: var(--dark);
            padding: 12px 30px;
            border-radius: 5px;
            font-weight: 600;
            border: 1px solid var(--gray);
            transition: all 0.3s;
        }

        .secondary-button:hover {
            background-color: #f0f0f0;
            color: var(--dark);
        }

        /* Features Section */
        .features {
            padding: 80px 0;
            background-color: white;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-title h3 {
            font-size: 2.2rem;
            margin-bottom: 15px;
        }

        .section-title p {
            color: var(--gray);
            max-width: 600px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .feature-card {
            background-color: var(--light);
            border-radius: 10px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }

        .feature-icon {
            background-color: var(--primary);
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 20px;
        }

        .feature-card h4 {
            font-size: 1.4rem;
            margin-bottom: 15px;
        }

        .feature-card p {
            color: var(--gray);
        }

        /* How It Works */
        .how-it-works {
            padding: 80px 0;
            background-color: var(--light);
        }

        .steps {
            display: flex;
            flex-direction: column;
            max-width: 800px;
            margin: 0 auto;
        }

        .step {
            display: flex;
            margin-bottom: 40px;
            align-items: flex-start;
        }

        .step-number {
            background-color: var(--primary);
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            margin-right: 20px;
            flex-shrink: 0;
        }

        .step-content h4 {
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        .step-content p {
            color: var(--gray);
        }

        /* Testimonials */
        .testimonials {
            padding: 80px 0;
            background-color: white;
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background-color: var(--light);
            border-radius: 10px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .testimonial-header {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
        }

        .testimonial-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            margin-right: 15px;
        }

        .testimonial-info h5 {
            font-size: 1.1rem;
            margin-bottom: 5px;
        }

        .testimonial-info p {
            color: var(--gray);
            font-size: 0.9rem;
        }

        .testimonial-rating {
            color: #FFD700;
            margin-bottom: 10px;
        }

        .testimonial-text {
            color: var(--dark);
            font-style: italic;
        }

        /* Pricing */
        .pricing {
            padding: 80px 0;
            background-color: var(--light);
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            max-width: 1000px;
            margin: 0 auto;
        }

        .pricing-card {
            background-color: white;
            border-radius: 10px;
            padding: 40px 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .pricing-card.popular {
            border: 2px solid var(--primary);
            position: relative;
        }

        .popular-badge {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            background-color: var(--primary);
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .pricing-card h4 {
            font-size: 1.5rem;
            margin-bottom: 20px;
        }

        .price {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .price span {
            font-size: 1rem;
            color: var(--gray);
        }

        .pricing-features {
            list-style: none;
            margin-bottom: 30px;
        }

        .pricing-features li {
            padding: 10px 0;
            border-bottom: 1px solid #eee;
            color: var(--gray);
        }

        .pricing-features li:last-child {
            border-bottom: none;
        }

        /* CTA Section */
        .cta-section {
            padding: 100px 0;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            text-align: center;
        }

        .cta-section h3 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .cta-section p {
            max-width: 600px;
            margin: 0 auto 40px;
            opacity: 0.9;
        }

        .cta-section .cta-button {
            background-color: white;
            color: var(--primary);
            font-size: 1.1rem;
            padding: 15px 40px;
        }

        .cta-section .cta-button:hover {
            background-color: #f0f0f0;
        }

        /* Footer */
        footer {
            background-color: var(--secondary);
            color: white;
            padding: 60px 0 20px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h4 {
            font-size: 1.2rem;
            margin-bottom: 20px;
            position: relative;
            padding-bottom: 10px;
        }

        .footer-column h4::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 40px;
            height: 2px;
            background-color: var(--primary);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 10px;
        }

        .footer-links a {
            color: #aaa;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: white;
        }

        .social-links {
            display: flex;
            gap: 15px;
        }

        .social-links a {
            color: white;
            background-color: rgba(255, 255, 255, 0.1);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background-color 0.3s;
        }

        .social-links a:hover {
            background-color: var(--primary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h2 {
                font-size: 2.2rem;
            }

            .hero-buttons {
                flex-direction: column;
                gap: 15px;
            }

            .hero-buttons .cta-button,
            .hero-buttons .secondary-button {
                width: 100%;
            }
        }
    </style>
</head>

<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <i class="fab fa-youtube"></i>
                    <h1>Grow<span>Tube</span></h1>
                </div>
                <ul class="nav-links">
                    <li><a href="#features">Features</a></li>
                    <li><a href="#how-it-works">How It Works</a></li>
                    <li><a href="#testimonials">Testimonials</a></li>
                    <li><a href="#pricing">Pricing</a></li>
                    <li><a href="#" class="cta-button">Get Started</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h2>Grow Your YouTube Channel Faster</h2>
            <p>GrowTube helps YouTubers gain real, engaged subscribers with our proven growth strategies and optimization tools.</p>
            <div class="hero-buttons">
                <a href="#" class="cta-button">Start Free Trial</a>
                <a href="#" class="secondary-button">Learn More</a>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <div class="section-title">
                <h3>Powerful Features to Grow Your Channel</h3>
                <p>Our comprehensive toolkit provides everything you need to attract more subscribers and grow your audience.</p>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h4>Advanced Analytics</h4>
                    <p>Track your channel's performance with detailed analytics to understand what content drives the most subscribers.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-search"></i>
                    </div>
                    <h4>Keyword Research</h4>
                    <p>Find high-traffic, low-competition keywords to optimize your videos and get discovered by more viewers.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-thumbs-up"></i>
                    </div>
                    <h4>Engagement Boost</h4>
                    <p>Increase likes, comments, and watch time with our engagement optimization tools to rank higher in YouTube's algorithm.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-bullseye"></i>
                    </div>
                    <h4>Targeted Promotion</h4>
                    <p>Get your videos in front of the right audience with our targeted promotion system that matches your content with interested viewers.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-tags"></i>
                    </div>
                    <h4>Tag Optimization</h4>
                    <p>Generate the perfect tags for each video to maximize discoverability without keyword stuffing.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-robot"></i>
                    </div>
                    <h4>AI Thumbnail Generator</h4>
                    <p>Create eye-catching thumbnails that increase click-through rates using our AI-powered design tool.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section class="how-it-works" id="how-it-works">
        <div class="container">
            <div class="section-title">
                <h3>How GrowTube Works</h3>
                <p>Getting more subscribers has never been easier. Follow these simple steps to start growing.</p>
            </div>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <div class="step-content">
                        <h4>Connect Your Channel</h4>
                        <p>Securely connect your YouTube account in just a few clicks. We use YouTube's official API for complete safety.</p>
                    </div>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <div class="step-content">
                        <h4>Analyze Your Content</h4>
                        <p>Our system analyzes your videos to identify strengths, weaknesses, and growth opportunities.</p>
                    </div>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <div class="step-content">
                        <h4>Get Personalized Recommendations</h4>
                        <p>Receive customized suggestions for improving titles, descriptions, tags, and thumbnails.</p>
                    </div>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <div class="step-content">
                        <h4>Implement & Grow</h4>
                        <p>Apply our recommendations and watch your subscriber count grow as your videos reach more viewers.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials" id="testimonials">
        <div class="container">
            <div class="section-title">
                <h3>What Our Users Say</h3>
                <p>Thousands of YouTubers have grown their channels with GrowTube. Here's what some of them have to say.</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card">
                    <div class="testimonial-header">
                        <img src="https://randomuser.me/api/portraits/women/32.jpg" alt="Sarah J." class="testimonial-avatar">
                        <div class="testimonial-info">
                            <h5>Sarah J.</h5>
                            <p>Tech Reviews</p>
                        </div>
                    </div>
                    <div class="testimonial-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="testimonial-text">"GrowTube helped me double my subscribers in just 3 months! The keyword research tools are incredible and the thumbnail generator saves me so much time."</p>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-header">
                        <img src="https://randomuser.me/api/portraits/men/45.jpg" alt="Mike T." class="testimonial-avatar">
                        <div class="testimonial-info">
                            <h5>Mike T.</h5>
                            <p>Fitness Coach</p>
                        </div>
                    </div>
                    <div class="testimonial-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="testimonial-text">"I went from 1,000 to 50,000 subscribers in a year thanks to GrowTube's optimization suggestions. The analytics dashboard is worth the price alone!"</p>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-header">
                        <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Priya K." class="testimonial-avatar">
                        <div class="testimonial-info">
                            <h5>Priya K.</h5>
                            <p>Cooking Channel</p>
                        </div>
                    </div>
                    <div class="testimonial-rating">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                    </div>
                    <p class="testimonial-text">"The engagement tools helped me build a loyal community. My watch time increased by 300% and I'm finally monetized!"</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing -->
    <section class="pricing" id="pricing">
        <div class="container">
            <div class="section-title">
                <h3>Simple, Transparent Pricing</h3>
                <p>Choose the plan that fits your channel's needs. Start with a 7-day free trial.</p>
            </div>
            <div class="pricing-grid">
                <div class="pricing-card">
                    <h4>Starter</h4>
                    <div class="price">$19<span>/month</span></div>
                    <ul class="pricing-features">
                        <li>Up to 10,000 subscribers</li>
                        <li>Basic analytics</li>
                        <li>Keyword research</li>
                        <li>Tag optimization</li>
                        <li>Email support</li>
                    </ul>
                    <a href="#" class="secondary-button">Get Started</a>
                </div>
                <div class="pricing-card popular">
                    <div class="popular-badge">Most Popular</div>
                    <h4>Pro</h4>
                    <div class="price">$49<span>/month</span></div>
                    <ul class="pricing-features">
                        <li>Up to 100,000 subscribers</li>
                        <li>Advanced analytics</li>
                        <li>AI Thumbnail Generator</li>
                        <li>Engagement tools</li>
                        <li>Priority support</li>
                        <li>Video SEO audit</li>
                    </ul>
                    <a href="#" class="cta-button">Get Started</a>
                </div>
                <div class="pricing-card">
                    <h4>Enterprise</h4>
                    <div class="price">$99<span>/month</span></div>
                    <ul class="pricing-features">
                        <li>Unlimited subscribers</li>
                        <li>All Pro features</li>
                        <li>Dedicated account manager</li>
                        <li>Custom reporting</li>
                        <li>24/7 VIP support</li>
                        <li>Competitor analysis</li>
                    </ul>
                    <a href="#" class="secondary-button">Get Started</a>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
        <div class="container">
            <h3>Ready to Grow Your YouTube Channel?</h3>
            <p>Join thousands of creators who are growing their audience faster with GrowTube. Start your free trial today.</p>
            <a href="#" class="cta-button">Start Free Trial</a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <div class="logo">
                        <i class="fab fa-youtube"></i>
                        <h1>Grow<span>Tube</span></h1>
                    </div>
                    <p style="margin-top: 20px; color: #aaa;">The ultimate toolkit for YouTube growth. Helping creators since 2023.</p>
                    <div class="social-links" style="margin-top: 20px;">
                        <a href="#"><i class="fab fa-youtube"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h4>Features</h4>
                    <ul class="footer-links">
                        <li><a href="#">Analytics</a></li>
                        <li><a href="#">Keyword Research</a></li>
                        <li><a href="#">Thumbnail Generator</a></li>
                        <li><a href="#">Tag Optimization</a></li>
                        <li><a href="#">Engagement Tools</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h4>Resources</h4>
                    <ul class="footer-links">
                        <li><a href="#">Blog</a></li>
                        <li><a href="#">YouTube Growth Guide</a></li>
                        <li><a href="#">Case Studies</a></li>
                        <li><a href="#">Help Center</a></li>
                        <li><a href="#">API Documentation</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h4>Company</h4>
                    <ul class="footer-links">
                        <li><a href="#">About Us</a></li>
                        <li><a href="#">Careers</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                        <li><a href="#">Contact Us</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2023 GrowTube. All rights reserved.</p>
            </div>
        </div>
    </footer>
</body>

</html>