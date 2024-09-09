Welcome to the SAMUEL_GODZILLA wiki!
script.jsdocument.addEventListener("DOMContentLoaded", function() {
    const filmes = [
        { title: "Godzilla (1954)", description: "O primeiro filme que apresentou Godzilla ao mundo." },
        { title: "Godzilla vs. King Ghidorah (1991)", description: "Uma batalha épica entre Godzilla e um de seus maiores rivais." },
        { title: "Godzilla (2014)", description: "A revitalização de Godzilla para uma nova geração de fãs." },
        { title: "Godzilla: King of the Monsters (2019)", description: "Godzilla enfrenta Mothra, Rodan e King Ghidorah." },
    ];

    const listaFilmes = document.getElementById("lista-filmes");

    filmes.forEach(filme => {
        const listItem = document.createElement("li");
        listItem.innerHTML = `<strong>${filme.title}</strong>: ${filme.description}`;
        listaFilmes.appendChild(listItem);
    });
});
styles.cssbody {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
}

header {
    background-color: #333;
    color: #fff;
    padding: 15px;
    text-align: center;
}

header h1 {
    margin: 0;
}

nav ul {
    list-style-type: none;
    margin: 0;
    padding: 0;
}

nav ul li {
    display: inline;
    margin-right: 10px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
}

section {
    padding: 20px;
}

section h2 {
    color: #333;
}

footer {
    background-color: #333;
    color: #fff;
    text-align: center;
    padding: 10px 0;
    position: fixed;
    bottom: 0;
    width: 100%;
}
index.html<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Godzilla - Filmes e História</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Godzilla</h1>
        <nav>
            <ul>
                <li><a href="#historia">História</a></li>
                <li><a href="#filmes">Filmes</a></li>
                <li><a href="#curiosidades">Curiosidades</a></li>
            </ul>
        </nav>
    </header>

    <section id="historia">
        <h2>História de Godzilla</h2>
        <p>Godzilla, o Rei dos Monstros, é uma criatura fictícia criada pela Toho em 1954. O monstro se tornou um ícone da cultura pop e estrelou vários filmes ao longo das décadas.</p>
    </section>

    <section id="filmes">
        <h2>Filmes de Godzilla</h2>
        <ul id="lista-filmes">
            <!-- Lista de filmes será carregada aqui -->
        </ul>
    </section>

    <section id="curiosidades">
        <h2>Curiosidades</h2>
        <p>Godzilla foi originalmente concebido como uma metáfora para as armas nucleares após os bombardeios atômicos de Hiroshima e Nagasaki.</p>
    </section>

    <footer>
        <p>&copy; 2024 - Godzilla Fanpage</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
