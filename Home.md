<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page personnelle - Mon Business</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background-color: #4CAF50;
            color: white;
            padding: 1rem;
            text-align: center;
        }
        .container {
            padding: 2rem;
        }
        .intro {
            text-align: center;
            margin-bottom: 2rem;
        }
        .products {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
        }
        .product {
            background-color: white;
            border: 1px solid #ddd;
            border-radius: 5px;
            width: 30%;
            margin: 1rem 0;
            padding: 1rem;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        .product img {
            max-width: 100%;
            border-bottom: 1px solid #ddd;
            margin-bottom: 1rem;
        }
        .contact {
            text-align: center;
            margin-top: 2rem;
        }
        footer {
            background-color: #4CAF50;
            color: white;
            text-align: center;
            padding: 1rem;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>
    <header>
        <h1>Bienvenue sur ma page Business</h1>
    </header>
    <div class="container">
        <div class="intro">
            <h2>À propos de moi</h2>
            <p>Je suis passionné par le business et j'adore vendre des choses. Découvrez mes produits et n'hésitez pas à me contacter pour plus d'informations.</p>
        </div>
        <div class="products">
            <div class="product">
                <img src="https://via.placeholder.com/300" alt="Produit 1">
                <h3>Produit 1</h3>
                <p>Description du produit 1.</p>
                <p><strong>Prix : 50€</strong></p>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/300" alt="Produit 2">
                <h3>Produit 2</h3>
                <p>Description du produit 2.</p>
                <p><strong>Prix : 75€</strong></p>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/300" alt="Produit 3">
                <h3>Produit 3</h3>
                <p>Description du produit 3.</p>
                <p><strong>Prix : 100€</strong></p>
            </div>
        </div>
        <div class="contact">
            <h2>Contactez-moi</h2>
            <p>Email : <a href="mailto:votre.email@example.com">votre.email@example.com</a></p>
            <p>Téléphone : <a href="tel:+123456789">+123456789</a></p>
        </div>
    </div>
    <footer>
        <p>&copy; 2024 Mon Business. Tous droits réservés.</p>
    </footer>
</body>
</html>


