<!DOCTYPE html>
<html>
<head>
<title>My Simple Website</title>
</head>
<body>
<h1>Welcome to my website!</h1>
<p>This is a basic homepage.</p>
</body>
</html>
git add index.html
git commit -m "Initial commit: basic homepage"
git branch -M main
# Assuming you have a remote repository set up (e.g., on GitHub)
# git remote add origin <repository_url>
# git push -u origin main
git checkout -b feature/footer
<!DOCTYPE html>
<html>
<head>
<title>My Simple Website</title>
</head>
<body>
<h1>Welcome to my website!</h1>
<p>This is a basic homepage.</p>
<footer>
<p>&copy; 2024 My Website</p>
</footer>
</body>
</html>
git add index.html
git commit -m "Add footer section"
git checkout main
git checkout -b feature/navbar
<!DOCTYPE html>
<html>
<head>
<title>My Simple Website</title>
</head>
<body>
<nav>
<a href="#">Home</a> | <a href="#">About</a> | <a href="#">Contact</a>
</nav>
<h1>Welcome to my website!</h1>
<p>This is a basic homepage.</p>
</body>
</html>
git add index.html
git commit -m "Add navigation bar"
git checkout main
git merge feature/footer
git merge feature/navbar
<p>This is the homepage with a footer.</p>
<p>This is the homepage with a navigation bar.</p>git checkout main
git merge feature/footer
git merge feature/navbar
<<<<<<< HEAD
<p>This is a basic homepage.</p>
=======
<p>This is the homepage with <!DOCTYPE html>
<html>
<head>
<title>My Simple Website</title>
</head>
<body>
<h1>Welcome to my website!</h1>
<p>This is a basic homepage.</p>
</body>
</html>
git add index.html
git commit -m "Initial commit: basic homepage"
git branch -M main
# Assuming you have a remote repository set up (e.g., on GitHub)
# git remote add origin <repository_url>
# git push -u origin main
git checkout -b feature/footer
<!DOCTYPE html>
<html>
<head>
<title>My Simple Website</title>
</head>
<body>
<h1>Welcome to my website!</h1>
<p>This is a basic homepage.</p>
<footer>
<p>&copy; 2024 My Website</p>
</footer>
</body>
</html>
git add index.html
git commit -m "Add footer section"
git checkout main
git checkout -b feature/navbar
<!DOCTYPE html>
<html>
<head>
<title>My Simple Website</title>
</head>
<body>
<nav>
<a href="#">Home</a> | <a href="#">About</a> | <a href="#">Contact</a>
</nav>
<h1>Welcome to my website!</h1>
<p>This is a basic homepage.</p>
</body>
</html>
git add index.html
git commit -m "Add navigation bar"
git checkout main
git merge feature/footer
git merge feature/navbar
<p>This is the homepage with a footer.</p>
<p>This is the homepage with a navigation bar.</p>git checkout main
git merge feature/footer
git merge feature/navbar
<<<<<<< HEAD
<p>This is a basic homepage.</p>
=======
<p>This is the homepage with a navigation bar.</p>
>>>>>>> feature/navbar
<p>This is the homepage with a navigation bar and footer.</p>
git add index.html
git commit -m "Resolve merge conflict"
git push origin maina navigation bar.</p>
>>>>>>> feature/navbar
<p>This is the homepage with a navigation bar and footer.</p>
git add index.html
git commit -m "Resolve merge conflict"
git push origin main
