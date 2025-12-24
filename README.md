<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anime Photo Collection</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Anime Photo Collection</h1>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    <section id="home">
        <h2>Welcome to Our Anime Photo Collection</h2>
        <p>Explore stunning anime-inspired photos. Dark theme for a cool vibe!</p>
    </section>

    <section id="gallery">
        <h2>Photo Gallery</h2>
        <div class="gallery-grid">
            <div class="photo">
                <img src="https://via.placeholder.com/300x400?text=Anime+Girl+1" alt="Anime Photo 1">
                <p>Naruto Scene</p>
            </div>
            <div class="photo">
                <img src="https://via.placeholder.com/300x400?text=Anime+Girl+2" alt="Anime Photo 2">
                <p>One Piece Adventure</p>
            </div>
            <div class="photo">
                <img src="https://via.placeholder.com/300x400?text=Anime+Girl+3" alt="Anime Photo 3">
                <p>Attack on Titan</p>
            </div>
            <div class="photo">
                <img src="https://via.placeholder.com/300x400?text=Anime+Girl+4" alt="Anime Photo 4">
                <p>My Hero Academia</p>
            </div>
            <div class="photo">
                <img src="https://via.placeholder.com/300x400?text=Anime+Girl+5" alt="Anime Photo 5">
                <p>Demon Slayer</p>
            </div>
            <div class="photo">
                <img src="https://via.placeholder.com/300x400?text=Anime+Girl+6" alt="Anime Photo 6">
                <p>Studio Ghibli</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <form id="contact-form">
            <label for="name">Name:</label>
            <input type="text" id="name" required>
            <label for="email">Email:</label>
            <input type="email" id="email" required>
            <label for="message">Message:</label>
            <textarea id="message" required></textarea>
            <button type="submit">Send</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2023 Anime Photo Collection. All rights reserved.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #000; /* Black background */
    color: #fff; /* White text */
}

header {
    background-color: #111; /* Dark gray header */
    color: white;
    padding: 1rem;
    text-align: center;
    border-bottom: 2px solid #333;
}

nav ul {
    list-style: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin: 0 1rem;
}

nav a {
    color: #fff;
    text-decoration: none;
}

nav a:hover {
    color: #ff6600; /* Orange accent on hover */
}

section {
    padding: 2rem;
    max-width: 1200px;
    margin: 0 auto;
}

#home {
    text-align: center;
    background-color: #222; /* Slightly lighter black */
    padding: 3rem 2rem;
    border-radius: 10px;
    margin-bottom: 2rem;
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1rem;
}

.photo {
    background-color: #333; /* Dark card background */
    border: 1px solid #555;
    padding: 1rem;
    text-align: center;
    border-radius: 8px;
    transition: transform 0.3s;
}

.photo:hover {
    transform: scale(1.05); /* Slight zoom on hover */
}

.photo img {
    width: 100%;
    height: auto;
    border-radius: 5px;
}

.photo p {
    margin-top: 0.5rem;
    color: #ccc; /* Light gray text */
}

form {
    display: flex;
    flex-direction: column;
    max-width: 400px;
    margin: 0 auto;
    background-color: #222;
    padding: 1rem;
    border-radius: 8px;
}

input, textarea {
    margin-bottom: 1rem;
    padding: 0.5rem;
    background-color: #444;
    color: #fff;
    border: 1px solid #666;
    border-radius: 5px;
}

button {
    background-color: #ff6600;
    color: white;
    border: none;
    padding: 0.5rem 1rem;
    cursor: pointer;
    border-radius: 5px;
}

button:hover {
    background-color: #e55a00;
}

footer {
    background-color: #111;
    color: white;
    text-align: center;
    padding: 1rem;
    border-top: 2px solid #333;
}
document.getElementById('contact-form').addEventListener('submit', function(e) {
    e.preventDefault();
    alert('Thank you for your message! We\'ll get back to you soon.');
    // In a real app, send data to a server here
});
