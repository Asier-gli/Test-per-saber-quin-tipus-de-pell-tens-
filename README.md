# Test-per-saber-quin-tipus-de-pell-tens-
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Test de Tipus de Pell</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #eef2f5;
      padding: 20px;
    }
    .container {
      max-width: 800px;
      background: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      margin: auto;
    }
    h1, h2 {
      text-align: center;
    }
    .question {
      margin-bottom: 20px;
    }
    .question p {
      font-weight: bold;
    }
    button {
      width: 100%;
      padding: 12px;
      background: #3b82f6;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover {
      background: #2563eb;
    }
    .result {
      margin-top: 30px;
      padding: 20px;
      border-radius: 10px;
      display: none;
      background: #f0f9ff;
    }
    .highlight {
      color: #1d4ed8;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Test de Tipus de Pell</h1>
    <p style="text-align:center">Respon amb sinceritat per obtenir un diagnòstic orientatiu.</p>

    <div class="question">
      <p>1. Com notes la pell al despertar?</p>
      <input type="radio" name="q1" value="seca"> Tibant o aspra<br>
      <input type="radio" name="q1" value="grasa"> Molt brillant<br>
      <input type="radio" name="q1" value="mixta"> Brillant només a la zona T<br>
      <input type="radio" name="q1" value="normal"> Confortable i equilibrada
    </div>

    <div class="question">
      <p>2. Amb quina freqüència necessites hidratar-te la pell?</p>
      <input type="radio" name="q2" value="seca"> Diverses vegades al dia<br>
      <input type="radio" name="q2" value="normal"> Un cop al dia<br>
      <input type="radio" name="q2" value="grasa"> Gairebé mai
    </div>

    <div class="question">
      <p>3. Tens porus visibles o granets?</p>
      <input type="radio" name="q3" value="grasa"> Sovint<br>
      <input type="radio" name="q3" value="mixta"> Només en algunes zones<br>
      <input type="radio" name="q3" value="normal"> Rarament
    </div>

    <div class="question">
      <p>4. La teva pell reacciona amb vermellors o picor?</p>
      <input type="radio" name="q4" value="sensible"> Sí, amb facilitat<br>
      <input type="radio" name="q4" value="normal"> No habitualment
    </div>

    <div class="question">
      <p>5. Com queda la pell després de rentar-la?</p>
      <input type="radio" name="q5" value="seca"> Molt tibant<br>
      <input type="radio" name="q5" value="grasa"> Encara més brillant<br>
      <input type="radio" name="q5" value="normal"> Equilibrada
    </div>

    <div class="question">
      <p>6. Com notes la pell al final del dia?</p>
      <input type="radio" name="q6" value="grasa"> Amb excés de greix<br>
      <input type="radio" name="q6" value="mixta"> Greix a la zona T<br>
      <input type="radio" name="q6" value="seca"> Resseca o incòmoda
    </div>

    <div class="question">
      <p>7. Tens descamació o zones aspres?</p>
      <input type="radio" name="q7" value="seca"> Sí, sovint<br>
      <input type="radio" name="q7" value="normal"> De tant en tant<br>
      <input type="radio" name="q7" value="grasa"> Mai
    </div>

    <button onclick="calcularResultado()">Obtenir diagnòstic</button>

    <div class="result" id="result"></div>
  </div>

  <script>
    function calcularResultado() {
      const respuestas = document.querySelectorAll('input[type="radio"]:checked');
      if (respuestas.length < 5) {
        alert('Si us plau, respon totes les preguntes');
        return;
      }

      let contador = { seca: 0, grasa: 0, mixta: 0, normal: 0, sensible: 0 };
      respuestas.forEach(r => contador[r.value]++);

      let tipoPiel = Object.keys(contador).reduce((a, b) => contador[a] > contador[b] ? a : b);

      let info = {
        seca: {
          titulo: 'PELL SECA',
          descripcion: 'La pell seca produeix menys sèu del necessari, per això sol sentir-se tibant i apagada.',
          ingredientes: 'Ácido hialurónico, ceramidas, glicerina, manteca de karité, escualano.',
          marcas: 'CeraVe Crema Hidratante, La Roche-Posay Lipikar Baume AP+, Neutrogena Hydro Boost (piel seca).'
        },
        grasa: {
          titulo: 'PELL GREIXOSA',
          descripcion: 'La pell greixosa produeix excés de sèu, cosa que pot causar brillantors, porus dilatats i acne.',
          ingredientes: 'Niacinamida, ácido salicílico, zinc, ácido azelaico.',
          marcas: 'La Roche-Posay Effaclar Mat, Bioderma Sébium, The Ordinary Niacinamide + Zinc.'
        },
        mixta: {
          titulo: 'PELL MIXTA',
          descripcion: 'Combina zones seques i zones greixoses, especialment a la zona T.',
          ingredientes: 'Niacinamida, ácido hialurónico, aloe vera.',
          marcas: 'Clinique Dramatically Different Gel, CeraVe Loción Facial, Vichy Aqualia Light.'
        },
        sensible: {
          titulo: 'PELL SENSIBLE',
          descripcion: 'Reacciona fàcilment a productes, canvis climàtics o estrès.',
          ingredientes: 'Avena coloidal, pantenol, aloe vera, centella asiática.',
          marcas: 'Avène Tolérance, La Roche-Posay Toleriane, A-Derma Exomega.'
        },
        normal: {
          titulo: 'PELL NORMAL',
          descripcion: 'Pell equilibrada, amb bona hidratació i poques imperfeccions.',
          ingredientes: 'Antioxidantes, ácido hialurónico, vitaminas C y E.',
          marcas: 'CeraVe Loción Facial, Neutrogena Hydro Boost, L’Oréal Revitalift Light.'
        }
      };

      const r = info[tipoPiel];
      const resultDiv = document.getElementById('result');
      resultDiv.style.display = 'block';
      resultDiv.innerHTML = `
        <h2 class="highlight">${r.titulo}</h2>
        <p><strong>Descripció:</strong> ${r.descripcion}</p>
        <p><strong>Ingredients recomanats:</strong> ${r.ingredientes}</p>
        <p><strong>Marques i cremes específiques:</strong> ${r.marcas}</p>
        <p><em>Consell:</em> Utilitza protector solar diàriament i adapta la rutina segons l’estació.</p>
      `;
    }
  </script>
</body>
</html>
