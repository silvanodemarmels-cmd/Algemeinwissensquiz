# Algemeinwissensquiz
Beantworte alle Fragen richtig um die erste Zahl zu bekommen
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<title>Interaktives Quiz</title>
<style>
body { font-family: Arial, sans-serif; background: #f0f0f0; padding: 20px; }
h2 { color: #333; }
.category { display: none; margin-bottom: 30px; }
.category.active { display: block; }
input { padding: 8px; width: 200px; margin-right: 10px; }
button { padding: 8px 12px; }
.error-message { color: red; display: none; margin-top: 5px; }
.correct-message { color: green; margin-top: 5px; }
</style>
</head>
<body>

<h1>🔹 Quiz Challenge 🔹</h1>

<div id="q1" class="category active">
  <h2>1. Was ist die chemische Bezeichnung von Gold?</h2>
  <input type="text" id="input1">
  <button onclick="check(1)">Antwort prüfen</button>
  <p id="err1" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q2" class="category">
  <h2>2. Welches menschliche Organ verbraucht pro Tag am meisten Energie?</h2>
  <input type="text" id="input2">
  <button onclick="check(2)">Antwort prüfen</button>
  <p id="err2" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q3" class="category">
  <h2>3. Welches Land hat die meisten Inseln der Welt?</h2>
  <input type="text" id="input3">
  <button onclick="check(3)">Antwort prüfen</button>
  <p id="err3" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q4" class="category">
  <h2>4. Welcher Planet im Sonnensystem hat die meisten Monde?</h2>
  <input type="text" id="input4">
  <button onclick="check(4)">Antwort prüfen</button>
  <p id="err4" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q5" class="category">
  <h2>5. Wie viele Tasten hat ein Klavier?</h2>
  <input type="text" id="input5">
  <button onclick="check(5)">Antwort prüfen</button>
  <p id="err5" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q6" class="category">
  <h2>6. Wer ist Rekordweltmeister in Fussball?</h2>
  <input type="text" id="input6">
  <button onclick="check(6)">Antwort prüfen</button>
  <p id="err6" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q7" class="category">
  <h2>7. Was ist das schnellste Tier der Welt?</h2>
  <input type="text" id="input7">
  <button onclick="check(7)">Antwort prüfen</button>
  <p id="err7" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q8" class="category">
  <h2>8. Was ist das einzige Säugetier, dass nicht springen kann?</h2>
  <input type="text" id="input8">
  <button onclick="check(8)">Antwort prüfen</button>
  <p id="err8" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q9" class="category">
  <h2>9. Was ist Wagyu?</h2>
  <input type="text" id="input9">
  <button onclick="check(9)">Antwort prüfen</button>
  <p id="err9" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="q10" class="category">
  <h2>10. Welche Farbe erhält man, wenn man blau und gelb mischt?</h2>
  <input type="text" id="input10">
  <button onclick="check(10)">Antwort prüfen</button>
  <p id="err10" class="error-message">Falsch! Versuche es noch einmal.</p>
</div>

<div id="done" class="category">
  <h2>🎉 Herzlichen Glückwunsch! Du hast alle Fragen richtig beantwortet!</h2>
  <p>Deine Zahl ist 48</p>
</div>

<script>
const answers = {
  1: "au",
  2: "gehirn",
  3: "schweden",
  4: "saturn",
  5: "88",
  6: "brasilien",
  7: "gepard",
  8: "elefant",
  9: "fleisch",
  10: "grün"
};

function check(qNum) {
  const input = document.getElementById(`input${qNum}`).value.trim().toLowerCase();
  const error = document.getElementById(`err${qNum}`);
  if (input === answers[qNum]) {
    error.style.display = "none";
    document.getElementById(`q${qNum}`).classList.remove("active");
    const next = qNum + 1;
    if (next <= 10) {
      document.getElementById(`q${next}`).classList.add("active");
    } else {
      document.getElementById("done").classList.add("active");
    }
  } else {
    error.style.display = "block";
  }
  document.getElementById(`input${qNum}`).value = "";
}
</script>

</body>
</html>
