<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Arbitraje Pro</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #0d1117;
            color: #c9d1d9;
            padding: 15px;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            box-sizing: border-box;
        }
        .container {
            width: 100%;
            max-width: 420px;
            background: #161b22;
            padding: 25px;
            border-radius: 12px;
            border: 1px solid #30363d;
            box-shadow: 0 8px 24px rgba(0,0,0,0.3);
        }
        h2 {
            text-align: center;
            color: #58a6ff;
            margin-top: 0;
            margin-bottom: 20px;
            font-size: 22px;
        }
        label {
            font-weight: 600;
            display: block;
            margin-top: 15px;
            color: #8b949e;
            font-size: 14px;
        }
        input {
            width: 100%;
            padding: 12px;
            margin-top: 6px;
            box-sizing: border-box;
            background-color: #21262d;
            border: 1px solid #30363d;
            border-radius: 6px;
            color: #f0f6fc;
            font-size: 16px;
        }
        input:focus {
            outline: none;
            border-color: #58a6ff;
        }
        button {
            width: 100%;
            background-color: #238636;
            color: white;
            padding: 14px;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            margin-top: 20px;
            cursor: pointer;
            transition: background 0.2s;
        }
        button:hover {
            background-color: #2ea44f;
        }
        .result-box {
            margin-top: 20px;
            padding: 15px;
            border-radius: 6px;
            display: none;
        }
        .success {
            background-color: rgba(35, 134, 54, 0.15);
            color: #56d364;
            border: 1px solid rgba(35, 134, 54, 0.4);
        }
        .danger {
            background-color: rgba(248, 81, 73, 0.15);
            color: #ff7b72;
            border: 1px solid rgba(248, 81, 73, 0.4);
        }
        .result-item {
            margin: 10px 0;
            font-size: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .copy-btn {
            background: #21262d;
            border: 1px solid #30363d;
            color: #c9d1d9;
            padding: 4px 8px;
            font-size: 12px;
            border-radius: 4px;
            cursor: pointer;
            width: auto;
            margin: 0;
        }
        .copy-btn:hover {
            background: #30363d;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Calculadora de Apuestas</h2>
    
    <label for="presupuesto">Presupuesto Total (USDT / TRX):</label>
    <input type="number" id="presupuesto" step="any" inputmode="decimal" placeholder="Ej: 3">

    <label for="g1">Cuota Equipo 1 (G1):</label>
    <input type="number" id="g1" step="any" inputmode="decimal" placeholder="Ej: 2.025">

    <label for="g2">Cuota Equipo 2 (G2):</label>
    <input type="number" id="g2" step="any" inputmode="decimal" placeholder="Ej: 4.02">

    <button onclick="calcularApuesta()">Calcular Distribución</button>

    <div id="resultado" class="result-box"></div>
</div>

<script>
function calcularApuesta() {
    const P = parseFloat(document.getElementById('presupuesto').value);
    const G1 = parseFloat(document.getElementById('g1').value);
    const G2 = parseFloat(document.getElementById('g2').value);
    const resultDiv = document.getElementById('resultado');

    if (isNaN(P) || isNaN(G1) || isNaN(G2) || P <= 0 || G1 <= 0 || G2 <= 0) {
        resultDiv.className = "result-box danger";
        resultDiv.style.display = "block";
        resultDiv.innerHTML = "<b>Error:</b> Ingresa números válidos mayores a 0.";
        return;
    }

    const M = (1 / G1) + (1 / G2);

    if (M >= 1) {
        resultDiv.className = "result-box danger";
        resultDiv.style.display = "block";
        resultDiv.innerHTML = `
            <b>¡ALERTA! NO APOSTAR:</b><br>
            El margen es de <b>${M.toFixed(3)}</b> (debe ser menor a 1.00). 
            Esta combinación genera pérdidas aseguradas.
        `;
        return;
    }

    const apuestaG2 = (P * (1 / G2)) / M;
    const apuestaG1 = P - apuestaG2;

    const retornoG1 = apuestaG1 * G1;
    const gananciaLimpia = retornoG1 - P;

    resultDiv.className = "result-box success";
    resultDiv.style.display = "block";
    resultDiv.innerHTML = `
        <div class="result-item">
            <span><b>Apuesta G1:</b> ${apuestaG1.toFixed(2)}</span>
            <button class="copy-btn" onclick="navigator.clipboard.writeText('${apuestaG1.toFixed(2)}')">Copiar</button>
        </div>
        <div class="result-item">
            <span><b>Apuesta G2:</b> ${apuestaG2.toFixed(2)}</span>
            <button class="copy-btn" onclick="navigator.clipboard.writeText('${apuestaG2.toFixed(2)}')">Copiar</button>
        </div>
        <hr style="border:0; border-top: 1px solid rgba(240,246,252,0.1); margin:12px 0;">
        <div class="result-item"><span><b>Retorno Total:</b> ~${retornoG1.toFixed(2)}</span></div>
        <div class="result-item"><span><b>Ganancia Neta:</b> +${gananciaLimpia.toFixed(2)}</span></div>
    `;
}
</script>

</body>
</html>
