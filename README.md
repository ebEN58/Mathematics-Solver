<!DOCTYPE html>
<html>
<head>
    <title>Math Academy</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🎓 Math Academy</h1>
    <p>Senior & Institutional Mathematics Solver</p>
</header>

<section class="solver">
    <h2>🧮 Quadratic Equation Solver</h2>
    <p>Form: ax² + bx + c = 0</p>

    <input type="number" id="a" placeholder="a">
    <input type="number" id="b" placeholder="b">
    <input type="number" id="c" placeholder="c">

    <button onclick="solveQuadratic()">Solve</button>

    <div class="output">
        <h3>Solution:</h3>
        <p id="steps"></p>
        <p id="answer"></p>
    </div>
</section>

<hr>

<section class="solver">
    <h2>📘 Differentiation Solver</h2>
    <p>Example: 3x^2 + 4x - 5</p>

    <input type="text" id="function" placeholder="Enter function">
    <button onclick="differentiate()">Differentiate</button>

    <div class="output">
        <h3>Derivative:</h3>
        <p id="derivative"></p>
    </div>
</section>

<footer>
    <p>© 2025 Math Academy</p>
</footer>

<script src="script.js"></script>
</body>
</html>
