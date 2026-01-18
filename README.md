<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Campoboy Cinema | Multilingual Movies</title>
    <style>
        /* CSS Reset & General Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0f0f0f;
            color: white;
            line-height: 1.6;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 5%;
            background: linear-gradient(to bottom, rgba(0,0,0,0.8), transparent);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #e50914; /* Cinema Red */
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .lang-select {
            background: #222;
            color: white;
            padding: 5px 10px;
            border-radius: 4px;
            border: 1px solid #444;
        }

        /* Hero Section */
        .hero {
            height: 60vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), 
                        url('https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
        }

        /* Movie Section */
        .container {
            padding: 40px 5%;
        }

        .section-title {
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-left: 4px solid #e50914;
            padding-left: 10px;
        }

        .movie-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 20px;
        }

        /* Movie Card */
        .movie-card {
            background: #1a1a1a;
            border-radius: 8px;
            overflow: hidden;
            transition: transform 0.3s ease;
            cursor: pointer;
        }

        .movie-card:hover {
            transform: scale(1.05);
        }

        .movie-poster {
            width: 100%;
            height: 300px;
            background-color: #333;
            object-fit: cover;
        }

        .movie-info {
            padding: 15px;
        }

        .movie-info h3 {
            font-size: 1rem;
            margin-bottom: 5px;
        }

        .movie-tags {
            font-size: 0.8rem;
            color: #aaa;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .movie-grid { grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">Campoboy Cinema</div>
        <div>
            <select class="lang-select">
                <option value="en">English</option>
                <option value="es">Español</option>
                <option value="fr">Français</option>
                <option value="hi">हिन्दी</option>
            </select>
        </div>
    </nav>

    <header class="hero">
        <h1>Unlimited Movies & Explanations</h1>
        <p>Your favorite cinema explained in every language. Explore the deep meanings behind the masterpieces.</p>
    </header>

    <main class="container">
        <h2 class="section-title">Trending Now</h2>
        
        <div class="movie-grid">
            <div class="movie-card">
                <img src="https://via.placeholder.com/200x300" alt="Movie Poster" class="movie-poster">
                <div class="movie-info">
                    <h3>Interstellar</h3>
                    <div class="movie-tags">Sci-Fi • English/Spanish</div>
                </div>
            </div>

            <div class="movie-card">
                <img src="https://via.placeholder.com/200x300" alt="Movie Poster" class="movie-poster">
                <div class="movie-info">
                    <h3>Parasite</h3>
                    <div class="movie-tags">Thriller • Korean/English</div>
                </div>
            </div>

            <div class="movie-card">
                <img src="https://via.placeholder.com/200x300" alt="Movie Poster" class="movie-poster">
                <div class="movie-info">
                    <h3>Inception</h3>
                    <div class="movie-tags">Action • Hindi/English</div>
                </div>
            </div>

            <div class="movie-card">
                <img src="https://via.placeholder.com/200x300" alt="Movie Poster" class="movie-poster">
                <div class="movie-info">
                    <h3>The Joker</h3>
                    <div class="movie-tags">Drama • Multilingual</div>
                </div>
            </div>
        </div>
    </main>

</body>
</html>
