# MathBridge
Open-source mathematics education platform

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MathBridge - Ensino de Matemática</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f6fb;
    color: #1e293b;
}

header {
    background: #172554;
    color: white;
    padding: 25px 8%;
}

header h1 {
    font-size: 30px;
}

header p {
    margin-top: 8px;
    color: #bfdbfe;
}

main {
    max-width: 1100px;
    margin: 40px auto;
    padding: 20px;
}

.intro {
    margin-bottom: 35px;
}

.intro h2 {
    font-size: 28px;
    margin-bottom: 12px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 3px 15px #00000010;
}

.card h3 {
    color: #1d4ed8;
    margin-bottom: 12px;
}

.card p {
    line-height: 1.6;
    color: #64748b;
}

.calculator {
    margin-top: 35px;
    background: white;
    padding: 25px;
    border-radius: 12px;
}

input, button {
    padding: 12px;
    margin: 8px 5px 8px 0;
    border-radius: 6px;
    border: 1px solid #cbd5e1;
}

button {
    background: #2563eb;
    color: white;
    cursor: pointer;
    border: none;
}

button:hover {
    background: #1d4ed8;
}

#result {
    margin-top: 15px;
    font-weight: bold;
}

footer {
    text-align: center;
    padding: 25px;
    color: #64748b;
}
</style>
</head>

<body>

<header>
    <h1>MathBridge</h1>
    <p>Conectando pessoas ao conhecimento matemático.</p>
</header>

<main>

<section class="intro">
    <h2>Aprenda matemática de forma simples</h2>
    <p>Uma plataforma gratuita e de código aberto dedicada ao ensino e à aprendizagem da matemática.</p>
</section>

<section class="grid">

    <div class="card">
        <h3>Álgebra</h3>
        <p>Aprenda equações, expressões algébricas, polinômios e sistemas lineares.</p>
    </div>

    <div class="card">
        <h3>Cálculo</h3>
        <p>Explore limites, derivadas, integrais e aplicações matemáticas.</p>
    </div>

    <div class="card">
        <h3>Geometria</h3>
        <p>Estude figuras, áreas, volumes, vetores e geometria analítica.</p>
    </div>

    <div class="card">
        <h3>Estatística</h3>
        <p>Conheça probabilidade, distribuições, variância e análise de dados.</p>
    </div>

</section>

<section class="calculator">
    <h2>Calculadora matemática</h2>
    <p>Digite dois números para realizar uma operação.</p>

    <input type="number" id="n1" placeholder="Primeiro número">
    <input type="number" id="n2" placeholder="Segundo número">

    <br>

    <button onclick="calcular('+')">Somar</button>
    <button onclick="calcular('-')">Subtrair</button>
    <button onclick="calcular('*')">Multiplicar</button>
    <button onclick="calcular('/')">Dividir</button>

    <p id="result"></p>
</section>

</main>

<footer>
    <p>MathBridge © 2026 - Projeto Open Source</p>
    <p>Desenvolvido para democratizar o ensino da matemática.</p>
</footer>

<script>
function calcular(operacao) {
    const a = Number(document.getElementById("n1").value);
    const b = Number(document.getElementById("n2").value);
    const resultado = document.getElementById("result");

    if (
        document.getElementById("n1").value === "" ||
        document.getElementById("n2").value === ""
    ) {
        resultado.textContent = "Digite os dois números.";
        return;
    }

    let r;

    switch (operacao) {
        case "+":
            r = a + b;
            break;
        case "-":
            r = a - b;
            break;
        case "*":
            r = a * b;
            break;
        case "/":
            if (b === 0) {
                resultado.textContent = "Não é possível dividir por zero.";
                return;
            }
            r = a / b;
            break;
    }

    resultado.textContent = "Resultado: " + r;
}
</script>

</body>
</html>
