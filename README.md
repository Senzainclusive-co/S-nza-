<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sénza Inclusive | Skincare & Maquillaje</title>
    <meta name="description" content="Belleza que estimula los sentidos y cuida a todos por igual. Diseño inclusivo para personas con discapacidad visual, motriz y auditiva.">
    
    <!-- Fuentes: Montserrat (Títulos) e Inter (Cuerpo) para legibilidad -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    
    <!-- Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <style>
        /* --- VARIABLES Y RESET --- */
        :root {
            /* Paleta basada en el material visual */
            --bg-color: #FAFAFA; /* Blanco roto muy suave */
            --primary-beige: #D4C5B0; /* Beige Premium */
            --soft-pink: #F4C2C2; /* Rosa Pastel suave */
            --deep-green: #6B8E78; /* Inspirado en el labial / Menta */
            --text-dark: #2C2C2C;
            --text-muted: #666666;
            --white: #FFFFFF;
            
            --font-heading: 'Montserrat', sans-serif;
            --font-body: 'Inter', sans-serif;
            
            --transition: all 0.3s ease;
            --shadow: 0 4px 20px rgba(0,0,0,0.05);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-body);
            background-color: var(--bg-color);
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        a { text-decoration: none; color: inherit; transition: var(--transition); }
        ul { list-style: none; }
        img { max-width: 100%; display: block; }

        /* --- ACCESIBILIDAD VISUAL --- */
        /* Foco alto para navegación por teclado (Crucial para la misión) */
        *:focus-visible {
            outline: 3px solid var(--deep-green);
            outline-offset: 4px;
        }

        /* --- UTILIDADES --- */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section-padding {
            padding: 80px 0;
        }

        .btn {
            display: inline-block;
            padding: 14px 32px;
            border-radius: 50px;
            font-family: var(--font-heading);
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            border: none;
        }

        .btn-primary {
            background-color: var(--text-dark);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: var(--deep-green);
            transform: translateY(-2px);
        }

        .btn-outline {
            border: 2px solid var(--text-dark);
            background: transparent;
            color: var(--text-dark);
        }

        .btn-outline:hover {
            background: var(--text-dark);
            color: var(--white);
        }

        .section-title {
            font-family: var(--font-heading);
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--text-dark);
            text-align: center;
        }

        .section-subtitle {
            text-align: center;
            color: var(--deep-green);
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 3rem;
            display: block;
        }

        /* --- HEADER --- */
        header {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.03);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }

        .logo {
            font-family: var(--font-heading);
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-dark);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .logo span { color: var(--deep-green); }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            font-weight: 500;
            font-size: 0.95rem;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--deep-green);
            transition: width 0.3s;
        }

        .nav-links a:hover::after { width: 100%; }

        /* --- HERO SECTION --- */
        .hero {
            background: linear-gradient(135deg, #FFF0F5 0%, #FFF 100%);
            min-height: 90vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .hero-text h1 {
            font-family: var(--font-heading);
            font-size: 3.5rem;
            line-height: 1.1;
            margin-bottom: 1.5rem;
        }

        .hero-text p {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            max-width: 500px;
        }

        .hero-image {
            position: relative;
        }

        .hero-image img {
            border-radius: 20px;
            box-shadow: 20px 20px 0px var(--soft-pink);
            width: 100%;
            height: auto;
            object-fit: cover;
        }

        /* --- SOBRE NOSOTROS (BRAND VALUES) --- */
        .brand-values {
            background-color: var(--white);
        }

        .values-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .value-card {
            padding: 2.5rem;
            background: var(--bg-color);
            border-radius: 16px;
            text-align: center;
            border: 1px solid rgba(0,0,0,0.03);
            transition: var(--transition);
        }

        .value-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow);
            border-color: var(--primary-beige);
        }

        .value-icon {
            font-size: 3rem;
            color: var(--deep-green);
            margin-bottom: 1.5rem;
        }

        .value-card h3 {
            font-family: var(--font-heading);
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        /* --- PRODUCTOS (DISEÑO INCLUSIVO) --- */
        .products {
            background-color: #F8F4F0; /* Tono beige muy claro */
        }

        .product-highlight {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            margin-bottom: 4rem;
        }
        
        .product-highlight.reverse {
            direction: rtl; /* Invertir orden visual */
        }
        
        .product-highlight.reverse .product-info {
            direction: ltr; /* Mantener texto legible */
        }

        .product-img-wrapper {
            background: #2C2C2C; /* Fondo oscuro como en la imagen del labial */
            border-radius: 200px 200px 20px 20px;
            padding: 3rem;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            height: 400px;
        }

        .product-img-wrapper img {
            max-height: 350px;
            filter: drop-shadow(0 10px 20px rgba(0,0,0,0.5));
        }

        .product-info h3 {
            font-size: 2rem;
            margin-bottom: 1rem;
        }

        .accessibility-tag {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--soft-pink);
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 1rem;
        }

        /* --- ALIANZAS & SOSTENIBILIDAD --- */
        .alliances {
            background: var(--white);
            text-align: center;
        }

        .logos-grid {
            display: flex;
            justify-content: center;
            gap: 3rem;
            flex-wrap: wrap;
            margin-top: 3rem;
            opacity: 0.7;
        }
        
        .logo-placeholder {
            font-family: var(--font-heading);
            font-weight: 700;
            font-size: 1.2rem;
            color: var(--text-muted);
            border: 2px solid #ddd;
            padding: 20px 40px;
            border-radius: 10px;
        }

        .manifesto-box {
            background: linear-gradient(to right, var(--soft-pink), #fff);
            padding: 4rem 2rem;
            border-radius: 20px;
            margin-top: 4rem;
            text-align: left;
        }

        .manifesto-content {
            max-width: 600px;
            margin: 0 auto;
        }

        /* --- CONTACTO --- */
        .contact {
            background: var(--bg-color);
        }

        .contact-form {
            max-width: 600px;
            margin: 0 auto;
            background: var(--white);
            padding: 3rem;
            border-radius: 20px;
            box-shadow: var(--shadow);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            font-size: 0.9rem;
        }

        .form-input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-family: var(--font-body);
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-input:focus {
            border-color: var(--deep-green);
            outline: none;
            box-shadow: 0 0 0 3px rgba(107, 142, 120, 0.1);
        }

        /* --- FOOTER --- */
        footer {
            background: var(--text-dark);
            color: var(--white);
            padding: 4rem 0 2rem;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        .footer-col h4 {
            font-family: var(--font-heading);
            margin-bottom: 1.5rem;
            color: var(--primary-beige);
        }

        .footer-col ul li { margin-bottom: 0.8rem; }
        .footer-col a { color: #ccc; }
        .footer-col a:hover { color: var(--white); }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.9rem;
            color: #888;
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 768px) {
            .hero-content, .product-highlight, .product-highlight.reverse {
                grid-template-columns: 1fr;
                text-align: center;
                gap: 2rem;
            }
            
            .product-highlight.reverse { direction: ltr; }

            .hero-text h1 { font-size: 2.5rem; }
            
            .nav-links { display: none; } /* En producción se implementaría menú hamburguesa */
            
            .product-img-wrapper {
                height: 300px;
                border-radius: 20px;
            }
            
            .logo-placeholder { padding: 15px 25px; font-size: 1rem; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">
                    <i class="ph ph-sparkle" style="color: var(--soft-pink);"></i>
                    SÉNZA <span>inclusive</span>
                </a>
                <ul class="nav-links">
                    <li><a href="#hero">Inicio</a></li>
                    <li><a href="#nosotros">Nosotros</a></li>
                    <li><a href="#productos">Productos</a></li>
                    <li><a href="#alianzas">Aliados</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
                <a href="#contacto" class="btn btn-primary" style="display: none; @media(min-width: 768px){display:inline-block;}">Contáctanos</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="hero" class="hero">
        <div class="container hero-content">
            <div class="hero-text">
                <h1>Belleza que estimula los sentidos y cuida a todos por igual</h1>
                <p>Maquillaje y skincare diseñado para devolver el acceso a la belleza. Sin barreras, sin ayuda, solo tú.</p>
                <a href="#productos" class="btn btn-primary">Descubrir Colección</a>
                <a href="#nosotros" class="btn btn-outline" style="margin-left: 10px;">Nuestra Misión</a>
            </div>
            <div class="hero-image">
                <!-- Imagen representativa de mujeres diversidad e inclusión -->
                <img src="https://picsum.photos/seed/senza-women/600/500" alt="Mujeres sonriendo mostrando diversidad e inclusión">
            </div>
        </div>
    </section>

    <!-- Sobre Nosotros (Brand Values) -->
    <section id="nosotros" class="section-padding brand-values">
        <div class="container">
            <span class="section-subtitle">Nuestra Esencia</span>
            <h2 class="section-title">Diseñado pensando en ti</h2>
            
            <div class="values-grid">
                <div class="value-card">
                    <div class="value-icon"><i class="ph ph-shield-check"></i></div>
                    <h3>Segura</h3>
                    <p>Fórmulas hipoalergénicas y empaques ergonómicos que transmiten confianza y facilitan el agarre seguro.</p>
                </div>
                <div class="value-card">
                    <div class="value-icon"><i class="ph ph-heart"></i></div>
                    <h3>Genuina</h3>
                    <p>Sin filtros, sin promesas vacías. Belleza real que celebra la autenticidad de cada persona.</p>
                </div>
                <div class="value-card">
                    <div class="value-icon"><i class="ph ph-hands-clapping"></i></div>
                    <h3>Sensible</h3>
                    <p>Entendemos tus necesidades. Creamos productos que responden a la realidad de la discapacidad.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Productos (Highlight del Labial Inclusivo) -->
    <section id="productos" class="section-padding products">
        <div class="container">
            <span class="section-subtitle">Innovación & Accesibilidad</span>
            <h2 class="section-title">Skincare & Maquillaje</h2>

            <!-- Producto 1 -->
            <div class="product-highlight">
                <div class="product-img-wrapper">
                    <!-- Placeholder visual para el labial verde con braille -->
                    <img src="https://picsum.photos/seed/lipstick/400/400" alt="Labial con diseño táctil braille">
                </div>
                <div class="product-info">
                    <div class="accessibility-tag">
                        <i class="ph ph-chat-circle-dots"></i> Empaque con Braille
                    </div>
                    <h3>Labial Táctil - Menta Fresca</h3>
                    <p>Un diseño revolucionario con superficie texturizada para identificación al tacto. Etiquetas en braille y apertura asistida para una experiencia totalmente autónoma.</p>
                    <br>
                    <ul style="margin-bottom: 1.5rem; list-style: disc; padding-left: 20px; color: var(--text-muted);">
                        <li>Alto contraste visual</li>
                        <li>Textura identificativa</li>
                        <li>Fórmula larga duración</li>
                    </ul>
                    <a href="#contacto" class="btn btn-outline">Más Detalles</a>
                </div>
            </div>

            <!-- Producto 2 (Placeholder para balance) -->
            <div class="product-highlight reverse">
                <div class="product-img-wrapper" style="background: #F4C2C2;">
                    <img src="https://picsum.photos/seed/cream/400/400" alt="Crema facial hidratante">
                </div>
                <div class="product-info">
                    <div class="accessibility-tag">
                        <i class="ph ph-drop"></i> Easy Dispenser
                    </div>
                    <h3>Crema Hidratante Universal</h3>
                    <p>Dosificador ergonómico de una sola mano, diseñado específicamente para personas con motricidad reducida. Nutrición profunda sin complicaciones.</p>
                    <br>
                    <a href="#contacto" class="btn btn-outline">Más Detalles</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Alianzas & Sostenibilidad -->
    <section id="alianzas" class="section-padding alliances">
        <div class="container">
            <h2 class="section-title">Alianzas Estratégicas</h2>
            <p style="max-width: 600px; margin: 0 auto; color: var(--text-muted);">Trabajamos con líderes de la industria para hacer la belleza accesible en todo Bogotá y Colombia.</p>
            
            <div class="logos-grid">
                <div class="logo-placeholder">NATURA</div>
                <div class="logo-placeholder">FUNDACIÓN SALDARRIAGA CONCHA</div>
                <div class="logo-placeholder">INTERAPIDÍSIMO</div>
            </div>

            <!-- Manifiesto -->
            <div class="manifesto-box">
                <div class="manifesto-content">
                    <h3>Manifiesto de Sostenibilidad</h3>
                    <h4 style="color: var(--deep-green); margin-bottom: 1rem;">Un negocio sostenible no deja a nadie atrás</h4>
                    <p>Nuestro compromiso va más allá de la belleza. Implementamos sistemas de reutilización, empaques 100% reciclables con información en braille, y fórmulas Cruelty Free. Creemos en una cadena de valor que incluye a personas con discapacidad en cada etapa del proceso.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contacto -->
    <section id="contacto" class="section-padding contact">
        <div class="container">
            <span class="section-subtitle">Hablemos</span>
            <h2 class="section-title">¿Tienes alguna duda?</h2>
            
            <form class="contact-form" onsubmit="event.preventDefault(); alert('Gracias por contactarnos. Responderemos pronto.');">
                <div class="form-group">
                    <label for="name" class="form-label">Nombre</label>
                    <input type="text" id="name" class="form-input" required aria-required="true">
                </div>
                <div class="form-group">
                    <label for="email" class="form-label">Correo Electrónico</label>
                    <input type="email" id="email" class="form-input" required aria-required="true">
                </div>
                <div class="form-group">
                    <label for="message" class="form-label">Mensaje</label>
                    <textarea id="message" rows="4" class="form-input" required aria-required="true"></textarea>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">Enviar Mensaje</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <h4>SÉNZA inclusive</h4>
                    <p style="color: #ccc; font-size: 0.9rem;">Bogotá, Colombia</p>
                    <p style="color: #ccc; font-size: 0.9rem;">Belleza para todos, sin excepciones.</p>
                </div>
                <div class="footer-col">
                    <h4>Enlaces</h4>
                    <ul>
                        <li><a href="#hero">Inicio</a></li>
                        <li><a href="#nosotros">Nosotros</a></li>
                        <li><a href="#productos">Tienda</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Legal</h4>
                    <ul>
                        <li><a href="#">Política de Privacidad</a></li>
                        <li><a href="#">Términos y Condiciones</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Síguenos</h4>
                    <div style="display: flex; gap: 1rem;">
                        <a href="#"><i class="ph ph-instagram-logo" style="font-size: 1.5rem;"></i></a>
                        <a href="#"><i class="ph ph-facebook-logo" style="font-size: 1.5rem;"></i></a>
                        <a href="#"><i class="ph ph-linkedin-logo" style="font-size: 1.5rem;"></i></a>
                    </div>
                </div>
            </div>
            <div class="copyright">
                &copy; 2023 Sénza Inclusive. Todos los derechos reservados.
            </div>
        </div>
    </footer>

</body>
</html>
