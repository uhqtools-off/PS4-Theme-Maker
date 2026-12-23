```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#101827">
    <title>PKG Maker — Créateur de thèmes PS4</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: "Segoe UI", Arial, sans-serif;
            background: #0b1120;
            color: #e5edf8;
            line-height: 1.7;
        }

        a {
            color: #65b5ff;
            text-decoration: none;
        }

        .container {
            width: min(1100px, 90%);
            margin: auto;
        }

        header {
            padding: 90px 0 75px;
            text-align: center;
            background:
                radial-gradient(circle at 50% 0%, #244b79 0%, transparent 55%),
                linear-gradient(135deg, #111c30, #0b1120);
            border-bottom: 1px solid #26364d;
        }

        .logo {
            width: 75px;
            height: 75px;
            margin: 0 auto 25px;
            border-radius: 20px;
            background: linear-gradient(135deg, #42a5ff, #2364c7);
            display: grid;
            place-items: center;
            font-size: 25px;
            font-weight: 800;
            box-shadow: 0 10px 40px #238cff40;
        }

        h1 {
            font-size: clamp(42px, 8vw, 65px);
            letter-spacing: -2px;
            color: #fff;
        }

        .subtitle {
            color: #a9bad0;
            font-size: 19px;
            margin: 15px auto 30px;
        }

        .buttons {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .button {
            display: inline-block;
            padding: 12px 22px;
            border-radius: 9px;
            background: #2586e8;
            color: white;
            font-weight: 600;
            transition: .2s ease;
        }

        .button:hover {
            background: #4aa3ff;
            color: white;
            transform: translateY(-3px);
        }

        .button.secondary {
            background: #1b2a40;
            border: 1px solid #344964;
        }

        .button.secondary:hover {
            background: #263d5a;
        }

        .button.discord {
            background: #5865F2;
        }

        .button.discord:hover {
            background: #7280ff;
        }

        section {
            padding: 65px 0;
        }

        h2 {
            font-size: 29px;
            margin-bottom: 18px;
            color: #fff;
        }

        .intro {
            color: #a9bad0;
            max-width: 800px;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 18px;
            margin-top: 30px;
        }

        .card {
            padding: 25px;
            background: #131f32;
            border: 1px solid #263951;
            border-radius: 14px;
            transition: .2s ease;
        }

        .card:hover {
            transform: translateY(-4px);
            border-color: #398bd8;
        }

        .card h3 {
            color: #7fc1ff;
            margin-bottom: 10px;
        }

        .card p {
            color: #a9bad0;
            font-size: 14px;
        }

        .steps {
            margin-top: 25px;
            padding-left: 22px;
            color: #b7c6d9;
        }

        .steps li {
            margin: 12px 0;
        }

        .notice {
            margin-top: 25px;
            padding: 20px;
            background: #17283e;
            border-left: 4px solid #3999f2;
            border-radius: 8px;
            color: #b8cce3;
        }

        .code {
            margin-top: 20px;
            padding: 18px;
            background: #080e19;
            border: 1px solid #263951;
            border-radius: 10px;
            color: #8ecaff;
            overflow-x: auto;
            font-family: Consolas, monospace;
        }

        footer {
            padding: 30px 0;
            text-align: center;
            color: #71839b;
            border-top: 1px solid #26364d;
            font-size: 13px;
        }

        @media (max-width: 600px) {
            header {
                padding: 65px 0;
            }

            section {
                padding: 45px 0;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="container">

        <div class="logo">PKG</div>

        <h1>PKG Maker</h1>

        <p class="subtitle">
            Créez vos propres thèmes PlayStation 4 et exportez-les au format PKG.
        </p>

        <div class="buttons">

            <a class="button"
               href="https://github.com/TON-PSEUDO/PKG-Maker"
               target="_blank"
               rel="noopener noreferrer">
                GitHub
            </a>

            <a class="button discord"
               href="https://discord.gg/TON-INVITATION"
               target="_blank"
               rel="noopener noreferrer">
                Rejoindre le Discord
            </a>

            <a class="button secondary" href="#features">
                Découvrir le logiciel
            </a>

        </div>
    </div>
</header>

<main class="container">

    <section>
        <h2>À propos</h2>

        <p class="intro">
            PKG Maker est un logiciel Windows développé en C++ dont l'objectif
            est de simplifier la création de thèmes personnalisés pour
            PlayStation 4. Importez vos propres images, vidéos et musiques,
            personnalisez votre thème et préparez son export au format PKG.
        </p>
    </section>

    <section id="features">
        <h2>Fonctionnalités</h2>

        <div class="grid">

            <div class="card">
                <h3>Importation multimédia</h3>
                <p>
                    Importez vos images, vidéos et musiques pour personnaliser
                    votre thème.
                </p>
            </div>

            <div class="card">
                <h3>Thèmes personnalisés</h3>
                <p>
                    Créez des thèmes statiques ou dynamiques selon les formats
                    pris en charge.
                </p>
            </div>

            <div class="card">
                <h3>Personnalisation</h3>
                <p>
                    Configurez les fonds, les couleurs, les aperçus et les
                    paramètres de votre thème.
                </p>
            </div>

            <div class="card">
                <h3>Export PKG</h3>
                <p>
                    Préparez un package PS4 compatible à partir des ressources
                    générées et des outils nécessaires.
                </p>
            </div>

        </div>
    </section>

    <section>
        <h2>Installation</h2>

        <p class="intro">
            Téléchargez la dernière version disponible depuis la section
            Releases du dépôt GitHub.
        </p>

        <ol class="steps">
            <li>Ouvrez la page GitHub du projet.</li>
            <li>Accédez à la section Releases.</li>
            <li>Téléchargez l'archive ou l'exécutable disponible.</li>
            <li>Extrayez les fichiers si nécessaire.</li>
            <li>Lancez PKGMaker.exe.</li>
        </ol>
    </section>

    <section>
        <h2>Compilation depuis les sources</h2>

        <p class="intro">
            Le projet utilise C++, Qt 6 et CMake.
            Les dépendances nécessaires doivent être installées avant
            la compilation.
        </p>

        <div class="code">
            git clone https://github.com/TON-PSEUDO/PKG-Maker.git<br>
            cd PKG-Maker<br>
            cmake -S . -B build<br>
            cmake --build build --config Release
        </div>
    </section>

    <section>
        <h2>Configuration et compatibilité</h2>

        <div class="notice">
            La création de packages PS4 nécessite des ressources au bon format
            ainsi que des outils de packaging compatibles et légalement obtenus.
            La compatibilité finale doit être vérifiée sur une console adaptée.
        </div>
    </section>

    <section>
        <h2>Contribuer au projet</h2>

        <p class="intro">
            Les contributions sont les bienvenues ! Vous pouvez signaler un bug,
            proposer une fonctionnalité ou participer au développement via GitHub.
            Vous pouvez également rejoindre notre serveur Discord pour échanger
            autour du projet.
        </p>

    </section>

</main>

<footer>
    <div class="container">
        PKG Maker — Projet indépendant et non affilié à Sony Interactive Entertainment.
        <br>
        © 2026 PKG Maker. Tous droits réservés.
    </div>
</footer>

</body>
</html>
```
