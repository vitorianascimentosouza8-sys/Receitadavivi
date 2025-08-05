from pathlib import Path
import shutil

# Criar estrutura de pastas
project_name = "receitas-da-vivi"
base_path = Path("/mnt/data") / project_name
img_path = base_path / "imagens"
base_path.mkdir(exist_ok=True)
img_path.mkdir(exist_ok=True)

# Conteúdo do index.html
html_content = """
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Receitas da Vivi</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Receitas da Vivi</h1>
        <p>Bolo de Chocolate Simples e Delicioso 🍫</p>
    </header>
    <main>
        <section class="ingredientes">
            <h2>Ingredientes</h2>
            <ul>
                <li>3 ovos</li>
                <li>2 xícaras de açúcar</li>
                <li>2 xícaras de farinha de trigo</li>
                <li>1 xícara de chocolate em pó</li>
                <li>1 xícara de leite</li>
                <li>1/2 xícara de óleo</li>
                <li>1 colher (sopa) de fermento</li>
            </ul>
            <img src="imagens/ingredientes.jpg" alt="Ingredientes do bolo">
        </section>
        <section class="preparo">
            <h2>Modo de Preparo</h2>
            <ol>
                <li>Pré-aqueça o forno a 180°C.</li>
                <li>Em uma tigela, misture os ovos, açúcar, leite e óleo.</li>
                <li>Adicione a farinha e o chocolate em pó peneirados.</li>
                <li>Misture bem até ficar homogêneo e adicione o fermento por último.</li>
                <li>Despeje em uma forma untada e leve ao forno por cerca de 35-40 minutos.</li>
                <li>Espere esfriar, desenforme e aproveite!</li>
            </ol>
            <img src="imagens/preparo.jpg" alt="Bolo sendo preparado">
        </section>
        <section class="final">
            <h2>Resultado Final</h2>
            <img src="imagens/bolo.jpg" alt="Bolo pronto">
        </section>
    </main>
    <footer>
        <p>Feito com carinho por Vivi 💕</p>
    </footer>
</body>
</html>
"""

# Conteúdo do style.css
css_content = """
body {
    font-family: 'Arial', sans-serif;
    background-color: #fff0f5;
    color: #333;
    margin: 0;
    padding: 0;
}
header {
    background-color: #ffc0cb;
    text-align: center;
    padding: 2em;
}
header h1 {
    margin: 0;
    font-size: 2.5em;
    color: #8b0000;
}
main {
    padding: 2em;
}
h2 {
    color: #8b0000;
}
ul, ol {
    background-color: #fff;
    padding: 1em;
    border-radius: 10px;
}
img {
    display: block;
    max-width: 100%;
    height: auto;
    margin: 1em 0;
    border-radius: 10px;
}
footer {
    text-align: center;
    padding: 1em;
    background-color: #ffe4e1;
    color: #8b0000;
}
"""

# Salvar os arquivos
(base_path / "index.html").write_text(html_content, encoding="utf-8")
(base_path / "style.css").write_text(css_content, encoding="utf-8")

# Imagens exemplo para o projeto
shutil.copy("/mnt/data/sample_images/bolo1.jpg", img_path / "bolo.jpg")
shutil.copy("/mnt/data/sample_images/ingredientes.jpg", img_path / "ingredientes.jpg")
shutil.copy("/mnt/data/sample_images/preparo.jpg", img_path / "preparo.jpg")
