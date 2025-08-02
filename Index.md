<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Viking Gamble</title>
    <style>
        /* Reset default styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }

        /* Body and background */
        body {
            background: linear-gradient(135deg, #1e3a8a, #60a5fa);
            color: #ffffff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow-x: hidden;
        }

        /* Header */
        header {
            text-align: center;
            padding: 2rem;
            width: 100%;
            background: rgba(0, 51, 102, 0.7);
            backdrop-filter: blur(10px);
            position: fixed;
            top: 0;
            z-index: 1000;
        }

        header h1 {
            font-size: 2.5rem;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        nav {
            margin-top: 1rem;
        }

        nav a {
            color: #ffffff;
            text-decoration: none;
            margin: 0 1rem;
            font-size: 1.1rem;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: #93c5fd;
        }

        /* Main content */
        main {
            margin-top: 120px;
            padding: 2rem;
            width: 100%;
            max-width: 1200px;
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            justify-content: center;
        }

        .card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 2rem;
            width: 100%;
            max-width: 350px;
            text-align: center;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
        }

        .card h2 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
        }

        .card p {
            font-size: 1rem;
            line-height: 1.5;
            color: #e0f7fa;
        }

        .card button {
            background: #2563eb;
            border: none;
            color: #ffffff;
            padding: 0.8rem 1.5rem;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 1rem;
            font-size: 1rem;
            transition: background 0.3s ease;
        }

        .card button:hover {
            background: #1e40af;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 1rem;
            background: rgba(0, 51, 102, 0.7);
            backdrop-filter: blur(10px);
            width: 100%;
            position: relative;
            margin-top: 2rem;
        }

        footer p {
            font-size: 0.9rem;
        }

        /* Responsive design */
        @media (max-width: 768px) {
            header h1 {
                font-size: 1.8rem;
            }

            nav a {
                display: block;
                margin: 0.5rem 0;
            }

            main {
                margin-top: 100px;
                padding: 1rem;
            }

            .card {
                max-width: 100%;
            }
        }

        @media (max-width: 480px) {
            header h1 {
                font-size: 1.5rem;
            }

            nav a {
                font-size: 0.9rem;
            }

            .card h2 {
                font-size: 1.5rem;
            }

            .card p {
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Viking Gamble</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#games">Games</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>
        <section class="card">
            <h2>Welcome to Viking Gamble</h2>
            <p>Embark on an epic adventure with our thrilling Viking-themed games. Test your luck and conquer the reels!</p>
            <button onclick="alert('Join the adventure!')">Play Now</button>
        </section>

        <section class="card">
            <h2>Our Games</h2>
            <p>Explore a variety of slot games, table games, and more, all inspired by the fearless Viking spirit.</p>
            <button onclick="alert('Discover our games!')">View Games</button>
        </section>

        <section class="card">
            <h2>About Us</h2>
            <p>Viking Gamble brings the excitement of Norse mythology to your fingertips with a secure and fun gaming experience.</p>
            <button onclick="alert('Learn more about us!')">Learn More</button>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 Viking Gamble. All rights reserved.</p>
    </footer>

    <script>
        // Basic interactivity (e.g., smooth scrolling for nav links)
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const section = document.querySelector(this.getAttribute('href'));
                if (section) {
                    section.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>
