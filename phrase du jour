<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Phrase du jour</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: #f5f5f5;
        display: flex;
        align-items: center;
        justify-content: center;
        height: 100vh;
        margin: 0;
        color: #333;
        text-align: center;
        padding: 20px;
    }
    .quote {
        font-size: 2.5rem;
        max-width: 900px;
        line-height: 1.3;
    }
</style>
</head>
<body>

<div class="quote" id="quote">Chargement de la phrase...</div>

<script>
    const quotes = [
        "Chaque jour est une nouvelle chance d’avancer.",
        "Tu es plus capable que tu ne le penses.",
        "Les petits pas mènent aux grandes réussites.",
        "Le succès commence par une décision : continuer.",
        "Tu n'as pas besoin d’être parfait, juste persévérant.",
        "Chaque difficulté est une opportunité de grandir.",
        "Priorise ton progrès, pas la perfection.",
        "Tu gères déjà tellement plus que tu ne le réalises.",
        "Ce que tu fais aujourd’hui construit ton demain.",
        "Reste calme, respire, avance.",
        "Tu peux tout apprendre, étape par étape.",
        "La motivation te lance, l’habitude te porte.",
        "Le courage, c’est continuer même quand c’est dur.",
        "Fais de ton mieux, et ton mieux suffit.",
        "Le changement commence toujours par une petite action.",
        "Tu as le droit d’aller à ton rythme.",
        "Tu as déjà survécu à 100% de tes jours difficiles.",
        "Ta valeur ne dépend pas de ta productivité.",
        "Chaque effort compte, même les petits.",
        "Tu es sur le bon chemin, continue."
    ];

    function getDailyRandomQuote() {
        const today = new Date();
        const seed = today.getFullYear() * 1000 + today.getMonth() * 50 + today.getDate();
        const index = seed % quotes.length;
        return quotes[index];
    }

    document.getElementById("quote").textContent = getDailyRandomQuote();
</script>

</body>
</html>
