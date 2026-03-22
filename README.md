# shaaf-yair-kittim
Shaaf Yair Kittim is a movie and AI-powered website designed to display movie content, provide search functionality, and deliver an interactive user experience.
<!DOCTYPE html>
<html>
<head>
    <title>Shaaf Yair Kittim Movies</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: #0b0f19;
            color: white;
        }

        header {
            background: #111827;
            padding: 15px;
            text-align: center;
        }

        header h1 {
            color: #e50914;
        }

        nav {
            background: black;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: #e50914;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        .container {
            padding: 15px;
        }

        .movie {
            background: #1f2937;
            margin: 15px 0;
            padding: 15px;
            border-radius: 10px;
        }

        iframe {
            border-radius: 10px;
        }

        footer {
            background: black;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>

<body>

<header>
    <h1>🎬 Shaaf Yair Kittim</h1>
    <p>Latest Movies • Reviews • Trailers</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Trending</a>
    <a href="#">Movies</a>
    <a href="#">Contact</a>
</nav>

<div class="container">

    <div class="movie">
        <h2>🔥 Avatar: The Way of Water</h2>
        <p>⭐ Rating: 4.5/5</p>
        <p>Amazing sci-fi adventure with stunning visuals.</p>

        <iframe width="100%" height="200"
        src="https://www.youtube.com/embed/d9MyW72ELq0"
        allowfullscreen></iframe>
    </div>

    <div class="movie">
        <h2>🔥 Fast X</h2>
        <p>⭐ Rating: 4/5</p>
        <p>High-speed action and intense drama continues.</p>

        <iframe width="100%" height="200"
        src="https://www.youtube.com/embed/32RAq6JzY-w"
        allowfullscreen></iframe>
    </div>

</div>

<footer>
    <p>© 2026 Shaaf Yair Kittim Movies</p>
</footer>

</body>
</html>