[مركز النخبة الاكاديمي.html](https://github.com/user-attachments/files/23416027/default.html)
1<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مركز النخبة الأكاديمي - Elite Academic Center</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
    <style>
        :root {
            --primary: #1a56db;
            --secondary: #0e2a6c;
            --accent: #f59e0b;
            --light: #f8fafc;
            --dark: #1e293b;
            --success: #10b981;
            --gradient: linear-gradient(135deg, var(--primary), var(--secondary));
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header Styles */
        header {
            background: var(--gradient);
            color: white;
            padding: 15px 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo-img {
            background: white;
            width: 70px;
            height: 70px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }
        
        .logo-img i {
            color: var(--primary);
            font-size: 2rem;
        }
        
        .logo-text h1 {
            font-size: 1.8rem;
            margin-bottom: 5px;
        }
        
        .logo-text p {
            font-size: 1rem;
            opacity: 0.9;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 25px;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            padding: 8px 0;
            position: relative;
        }
        
        nav ul li a:hover {
            color: var(--accent);
        }
        
        nav ul li a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--accent);
            transition: width 0.3s ease;
        }
        
        nav ul li a:hover::after {
            width: 100%;
        }
        
        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(10, 30, 70, 0.85), rgba(10, 30, 70, 0.9)), url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 120px 0;
            text-align: center;
            position: relative;
        }
        
        .hero-content {
            max-width: 900px;
            margin: 0 auto;
        }
        
        .hero h2 {
            font-size: 2.8rem;
            margin-bottom: 20px;
            line-height: 1.2;
        }
        
        .hero p {
            font-size: 1.3rem;
            margin: 0 auto 30px;
            opacity: 0.95;
            max-width: 700px;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--accent);
            color: white;
            padding: 14px 35px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(245, 158, 11, 0.3);
        }
        
        .btn:hover {
            background-color: #e69008;
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(245, 158, 11, 0.4);
        }
        
        /* About Section */
        .about {
            padding: 100px 0;
            background-color: white;
        }
        
        .about-content {
            display: flex;
            align-items: center;
            gap: 50px;
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-image {
            flex: 1;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .about-image img {
            width: 100%;
            height: auto;
            display: block;
            transition: transform 0.5s ease;
        }
        
        .about-image:hover img {
            transform: scale(1.05);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 60px;
            position: relative;
        }
        
        .section-title h2 {
            font-size: 2.2rem;
            color: var(--secondary);
            display: inline-block;
            padding-bottom: 10px;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background-color: var(--accent);
        }
        
        /* Services Section */
        .services {
            padding: 100px 0;
            background-color: var(--light);
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 30px;
        }
        
        .service-card {
            background-color: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            transition: all 0.3s ease;
            position: relative;
        }
        
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }
        
        .service-image {
            height: 200px;
            overflow: hidden;
        }
        
        .service-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .service-card:hover .service-image img {
            transform: scale(1.1);
        }
        
        .service-icon {
            position: absolute;
            top: 160px;
            right: 20px;
            background-color: var(--primary);
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
        }
        
        .service-content {
            padding: 30px 25px 25px;
        }
        
        .service-content h3 {
            font-size: 1.4rem;
            margin-bottom: 15px;
            color: var(--secondary);
        }
        
        .service-content p {
            color: #64748b;
            margin-bottom: 15px;
        }
        
        /* Announcement Section */
        .announcement {
            background-color: white;
            padding: 100px 0;
            text-align: center;
        }
        
        .announcement-content {
            max-width: 900px;
            margin: 0 auto;
        }
        
        .announcement h2 {
            font-size: 2rem;
            color: var(--secondary);
            margin-bottom: 20px;
        }
        
        .announcement p {
            font-size: 1.2rem;
            margin-bottom: 25px;
            color: #475569;
        }
        
        .highlight {
            background-color: #fef3c7;
            padding: 25px;
            border-radius: 10px;
            border-right: 5px solid var(--accent);
            margin: 30px 0;
            text-align: right;
        }
        
        /* Pricing Section */
        .pricing {
            padding: 100px 0;
            background: var(--gradient);
            color: white;
        }
        
        .pricing-content {
            text-align: center;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .pricing-content h2 {
            color: white;
        }
        
        .pricing-content p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            color: #e2e8f0;
        }
        
        .payment-methods {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
            flex-wrap: wrap;
        }
        
        .payment-method {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px 25px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
            backdrop-filter: blur(10px);
        }
        
        /* Contact Section */
        .contact {
            background-color: var(--light);
            padding: 100px 0;
            text-align: center;
        }
        
        .contact h2 {
            font-size: 2.2rem;
            margin-bottom: 20px;
            color: var(--secondary);
        }
        
        .contact p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            color: #475569;
        }
        
        .whatsapp-btn {
            background-color: #25D366;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 16px 35px;
            border-radius: 50px;
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.2rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(37, 211, 102, 0.3);
        }
        
        .whatsapp-btn:hover {
            background-color: #128C7E;
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(37, 211, 102, 0.4);
        }
        
        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 60px 0 20px;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }
        
        .footer-section {
            flex: 1;
            min-width: 250px;
            margin-bottom: 30px;
        }
        
        .footer-section h3 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            color: var(--accent);
        }
        
        .footer-section p, .footer-section a {
            color: #cbd5e1;
            margin-bottom: 10px;
            display: block;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-section a:hover {
            color: var(--accent);
        }
        
        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            transition: all 0.3s ease;
        }
        
        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #334155;
            color: #94a3b8;
            font-size: 0.9rem;
        }
        
        /* Animations */
        .animate-on-scroll {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s ease;
        }
        
        .animate-on-scroll.animated {
            opacity: 1;
            transform: translateY(0);
        }
        
        /* Responsive Design */
        @media (max-width: 992px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            .logo {
                margin-bottom: 15px;
                justify-content: center;
            }
            
            nav ul {
                justify-content: center;
                flex-wrap: wrap;
            }
            
            nav ul li {
                margin: 0 10px 10px;
            }
            
            .about-content {
                flex-direction: column;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
        }
        
        @media (max-width: 768px) {
            .mobile-menu {
                display: block;
                position: absolute;
                top: 20px;
                left: 20px;
            }
            
            nav {
                width: 100%;
                display: none;
            }
            
            nav.active {
                display: block;
            }
            
            nav ul {
                flex-direction: column;
                margin-top: 20px;
            }
            
            nav ul li {
                margin: 0 0 15px;
            }
            
            .hero {
                padding: 100px 0;
            }
            
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
            
            .payment-methods {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-img">
                        <i class="fas fa-graduation-cap"></i>
                    </div>
                    <div class="logo-text">
                        <h1>مركز النخبة الأكاديمي</h1>
                        <p>ELITE ACADEMIC CENTER</p>
                    </div>
                </div>
                <div class="mobile-menu">
                    <i class="fas fa-bars"></i>
                </div>
                <nav>
                    <ul>
                        <li><a href="#home">الرئيسية</a></li>
                        <li><a href="#about">عن المركز</a></li>
                        <li><a href="#services">خدماتنا</a></li>
                        <li><a href="#announcement">إعلانات</a></li>
                        <li><a href="#pricing">الأسعار</a></li>
                        <li><a href="#contact">تواصل معنا</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content animate-on-scroll">
                <h2>خطوتك الأولى نحو التفوق والريادة الجامعية!</h2>
                <p>نقدم خدمات أكاديمية متكاملة وباحترافية عالية لطلبة الدبلوم والبكالوريوس مع كادر مختص في جميع التخصصات</p>
                <a href="#contact" class="btn">اطلب خدمتك الآن</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="section-title">
                <h2>عن مركز النخبة الأكاديمي</h2>
            </div>
            <div class="about-content">
                <div class="about-text animate-on-scroll">
                    <h3>مرحباً بكم في مركز النخبة الأكاديمي</h3>
                    <p>نحن مركز متخصص في تقديم الخدمات الأكاديمية لطلبة الدبلوم والبكالوريوس، نؤمن بأن كل طالب يستحق فرصة للتفوق والتميز في مسيرته التعليمية.</p>
                    <p>بفضل كادرنا المختص ذو الخبرة الواسعة في مختلف التخصصات، نقدم حلولاً أكاديمية شاملة تلبي احتياجات الطلاب وتساعدهم على تحقيق أهدافهم التعليمية بأعلى معايير الجودة.</p>
                    <p>نفخر بتقديم خدماتنا بأسعار مناسبة تتناسب مع الوضع الاقتصادي الحالي، لأننا نؤمن بأهمية التعليم ودوره في بناء المستقبل.</p>
                </div>
                <div class="about-image animate-on-scroll">
                    <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="فريق العمل في مركز النخبة الأكاديمي">
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title">
                <h2>خدماتنا الأكاديمية</h2>
            </div>
            <div class="services-grid">
                <div class="service-card animate-on-scroll">
                    <div class="service-image">
                        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="حلول برمجية">
                    </div>
                    <div class="service-icon">
                        <i class="fas fa-laptop-code"></i>
                    </div>
                    <div class="service-content">
                        <h3>حلول برمجية شاملة</h3>
                        <p>حلول برمجية لأي لغة برمجية، إعداد مشاريع وتكاليف لجميع مساقات البرمجة، تطبيقات موبايل وذكاء اصطناعي وصفحات ويب.</p>
                    </div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-image">
                        <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="تصميم وابتكار">
                    </div>
                    <div class="service-icon">
                        <i class="fas fa-palette"></i>
                    </div>
                    <div class="service-content">
                        <h3>تصميم وابتكار</h3>
                        <p>تصميم جميع المواقع الإلكترونية، حل مشاريع وتكاليف UI/UX، إعداد مشاريع على جميع برامج Adobe.</p>
                    </div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-image">
                        <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="كتابة وبحوث">
                    </div>
                    <div class="service-icon">
                        <i class="fas fa-file-alt"></i>
                    </div>
                    <div class="service-content">
                        <h3>كتابة وبحوث</h3>
                        <p>كتابة بحوث علمية ومقالات احترافية، إعداد عروض PowerPoint وملفات Word و Excel بجودة احترافية.</p>
                    </div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-image">
                        <img src="https://images.unsplash.com/photo-1523580494863-6f3031224c94?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="مشاريع التخرج">
                    </div>
                    <div class="service-icon">
                        <i class="fas fa-graduation-cap"></i>
                    </div>
                    <div class="service-content">
                        <h3>مشاريع التخرج</h3>
                        <p>إعداد مشاريع تخرج لجميع التخصصات بدقة واحترافية عالية.</p>
                    </div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-image">
                        <img src="https://images.unsplash.com/photo-1434030216411-0b793f4b4173?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="واجبات وأنشطة">
                    </div>
                    <div class="service-icon">
                        <i class="fas fa-tasks"></i>
                    </div>
                    <div class="service-content">
                        <h3>واجبات وأنشطة</h3>
                        <p>تقديم حلول مبتكرة للأنشطة، الواجبات، والكويزات.</p>
                    </div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-image">
                        <img src="https://images.unsplash.com/photo-1586281380349-632531db7ed4?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="سيرة ذاتية">
                    </div>
                    <div class="service-icon">
                        <i class="fas fa-file-contract"></i>
                    </div>
                    <div class="service-content">
                        <h3>سيرة ذاتية</h3>
                        <p>تصميم سير ذاتية تعكس مهاراتك وتفردك.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Announcement Section -->
    <section class="announcement" id="announcement">
        <div class="container">
            <div class="announcement-content animate-on-scroll">
                <h2>🔔📣 الفصل بلش والعلامات نزلت للفصل 2025</h2>
                <p>وركز على علامات السنة الجديدة</p>
                
                <div class="highlight">
                    <p>📍 لكل طالب يعاني من انجاز المواد الدراسية، أو نزح ولم يقدر على الدراسة ولا يوجد معه انترنت 🛜</p>
                    <p>🛑 يوجد كادر مختص في المتطلبات ومواد التخصص على أعلى مستوى وشهادات دراسية عالية 📘</p>
                </div>
                
                <p>اسعارنا مناسبة وليست عالية بسبب الوضع الاقتصادي الصعب</p>
                <a href="#contact" class="btn">اطلب خدمتك الآن</a>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section class="pricing" id="pricing">
        <div class="container">
            <div class="section-title">
                <h1>أسعارنا المنافسة</h1>
            </div>
            <div class="pricing-content animate-on-scroll">
                <p>بأسعار مناسبة بسبب الأوضاع الصعبة التي يمر بها شعبنا 🤍</p>
                <p>📣 (يتوفر الدفع تطبيق ومحفظة بنفس سعر الكاش)</p>
                
                <div class="payment-methods">
                    <div class="payment-method">
                        <i class="fas fa-money-bill-wave"></i>
                        <span>الدفع نقداً</span>
                    </div>
                    <div class="payment-method">
                        <i class="fas fa-mobile-alt"></i>
                        <span>التطبيقات البنكية</span>
                    </div>
                    <div class="payment-method">
                        <i class="fas fa-wallet"></i>
                        <span>المحافظ الإلكترونية</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2 class="animate-on-scroll">للتواصل والاستفسار</h2>
            <p class="animate-on-scroll">تواصل معنا الآن للحصول على خدمات أكاديمية متميزة بأسعار مناسبة</p>
            <a href="https://wa.me/972598482639" class="whatsapp-btn animate-on-scroll">
                <i class="fab fa-whatsapp"></i>
                راسلنا على واتساب
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>مركز النخبة الأكاديمي</h3>
                    <p>ELITE ACADEMIC CENTER</p>
                    <p>نقدم خدمات أكاديمية متكاملة لطلبة الدبلوم والبكالوريوس بجودة واحترافية عالية.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
                <div class="footer-section">
                    <h3>روابط سريعة</h3>
                    <a href="#home">الرئيسية</a>
                    <a href="#about">عن المركز</a>
                    <a href="#services">خدماتنا</a>
                    <a href="#announcement">إعلانات</a>
                    <a href="#pricing">الأسعار</a>
                    <a href="#contact">تواصل معنا</a>
                </div>
                <div class="footer-section">
                    <h3>معلومات التواصل</h3>
                    <a href="https://wa.me/972598482639"><i class="fab fa-whatsapp"></i> واتساب: 972598482639</a>
                    <p><i class="fas fa-envelope"></i> info@elite-center.com</p>
                    <p><i class="fas fa-clock"></i> الأحد - الخميس: 9 ص - 5 م</p>
                </div>
            </div>
            <div class="copyright">
                <p>جميع الحقوق محفوظة &copy; 2025 مركز النخبة الأكاديمي</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            document.querySelector('nav').classList.toggle('active');
        });
        
        // Smooth Scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu after clicking a link
                    document.querySelector('nav').classList.remove('active');
                }
            });
        });
        
        // Animation on Scroll
        const animateOnScroll = () => {
            const elements = document.querySelectorAll('.animate-on-scroll');
            
            elements.forEach(element => {
                const elementTop = element.getBoundingClientRect().top;
                const elementVisible = 150;
                
                if (elementTop < window.innerHeight - elementVisible) {
                    element.classList.add('animated');
                }
            });
        };
        
        window.addEventListener('scroll', animateOnScroll);
        window.addEventListener('load', animateOnScroll);
    </script>
</body>
</html>
