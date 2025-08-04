<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <title>Educational Institutions Registration Platform</title>
  <style>
    body { font-family: Arial; background: #f9f9f9; margin: 0; padding: 0; }
    header, footer { background: #004080; color: white; text-align: center; padding: 20px; }
    nav { background: #e0e0e0; padding: 10px; text-align: center; }
    nav a { margin: 0 10px; color: #004080; text-decoration: none; }
    .content { padding: 20px; }
    form { max-width: 400px; margin: auto; background: white; padding: 20px; border-radius: 10px; }
    input, select, button { width: 100%; margin: 10px 0; padding: 10px; }
  </style>
</head>
<body>

  <header>
    <h1>Moroccan Educational Institutions Registration Platform</h1>
  </header>

  <nav>
    <a href="#">Home</a>
    <a href="#">Available Institutions</a>
    <a href="#">Register</a>
  </nav>

  <div class="content">
    <h2>Registration Form</h2>
    <form>
      <label>Full Name:</label>
      <input type="text" name="name" required>

      <label>Email:</label>
      <input type="email" name="email" required>

      <label>Select Institution Type:</label>
      <select name="type">
        <option>School</option>
        <option>Institute</option>
        <option>University</option>
      </select>

      <label>Institution Name:</label>
      <input type="text" name="institution" required>

      <button type="submit">Submit Application</button>
    </form>
  </div>

  <footer>
    <p>© 2025 All rights reserved</p>
  </footer>

</body>
</html>
