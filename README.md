# HTML-Day-15
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Portfolio</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #4CAF50;
            color: white;
            padding: 20px;
        }

        nav ul {
            list-style: none;
            padding: 0;
            display: flex;
        }

        nav li {
            margin-right: 20px;
        }

        nav a {
            color: white;
            text-decoration: none;
        }

        section {
            padding: 20px;
        }

        img.profile {
            max-width: 150px;
            border-radius: 50%;
        }

        table, th, td {
            border: 1px solid black;
            border-collapse: collapse;
            padding: 8px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 15px;
        }

        input, textarea {
            width: 100%;
            padding: 8px;
            margin: 5px 0 15px 0;
        }

        button {
            padding: 10px 20px;
        }
    </style>
</head>
<body>

    <!-- Task 1: Header & Navigation -->
    <header>
        <h1>John Doe</h1>
        <nav>
            <ul>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Task 2: About Me Section -->
    <section id="about">
        <h2>About Me</h2>
        <img src="https://via.placeholder.com/150" alt="Profile Image" class="profile">
        <p>Hello! I'm John Doe, a passionate web developer learning HTML, CSS, and JavaScript. I enjoy building websites and improving my coding skills every day.</p>
    </section>

    <!-- Task 3: Skills Section -->
    <section id="skills">
        <h2>Skills</h2>
        <ul>
            <li>&#10003; HTML</li>
            <li>&#10003; CSS</li>
            <li>&#10003; JavaScript</li>
            <li>&#10003; Responsive Design</li>
            <li>&#10003; Basic SEO</li>
        </ul>
    </section>

    <!-- Task 4: Projects Section -->
    <section id="projects">
        <h2>Projects</h2>
        <table>
            <tr>
                <th>Project Name</th>
                <th>Description</th>
                <th>Link</th>
            </tr>
            <tr>
                <td>Portfolio Website</td>
                <td>My personal portfolio to showcase my projects and skills.</td>
                <td><a href="#">View Project</a></td>
            </tr>
            <tr>
                <td>Todo App</td>
                <td>A simple JavaScript app to manage daily tasks.</td>
                <td><a href="#">View Project</a></td>
            </tr>
        </table>
    </section>

    <!-- Task 5: Contact Form -->
    <section id="contact">
        <h2>Contact Me</h2>
        <form>
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>

            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>

            <label for="message">Message:</label>
            <textarea id="message" name="message" rows="5" required></textarea>

            <button type="submit" aria-label="Submit Contact Form">Submit</button>
        </form>
    </section>

    <!-- Task 6: Footer -->
    <footer>
        <p>Contact Info: johndoe@example.com | +123 456 7890</p>
        <p>&copy; 2026 John Doe</p>
        <p><a href="#about" style="color: white;">Back to Top</a></p>
    </footer>

</body>
</html>
