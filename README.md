# Product Inventory API

Bienvenue dans le projet **Product Inventory** ! Cette API permet de gérer un inventaire de produits avec Spring Boot, PostgreSQL et Swagger UI.

---

## Prérequis

- **IDE recommandé** : IntelliJ IDEA (ou VS Code)
- **Outils de test** : Swagger UI, Postman
- **Environnement** : JDK 21, Maven, PostgreSQL

---

## Installation & Lancement

### 1. Cloner le projet

```bash
git clone <url-du-repo>
cd Product-Inventory
```

### 2. Importer dans l'IDE

- Ouvrez le dossier dans IntelliJ IDEA ou VS Code.
- Laissez l’IDE configurer les dépendances Maven automatiquement.

### 3. Configurer la base de données

- Créez une base PostgreSQL nommée `productDB` via pgAdmin ou en ligne de commande :
  ```bash
  createdb productDB
  ```
- Modifiez le fichier `src/main/resources/application.properties` si vous souhaitez utiliser un autre nom ou adapter les identifiants.

### 4. Lancer l’application

- Compilez le projet :
  ```bash
  mvn clean install
  ```
- Démarrez l’application via la classe principale annotée `@SpringBootApplication` ou :
  ```bash
  mvn spring-boot:run
  ```

---

##  Documentation interactive

- Accédez à Swagger UI : [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
- Explorez et testez tous les endpoints de l’API.

---

## Exemples d’utilisation

### Créer un produit (POST)

1. Dans Swagger UI, trouvez la section `ProductController`.
2. Cliquez sur `POST /products` puis sur **Try it out**.
3. Renseignez le corps de la requête, par exemple :
    ```json
    {
      "name": "Huile vegetale",
      "price": 10000,
      "quantity": 1
    }
    ```
4. Cliquez sur **Execute**.
5. Vérifiez la réponse : le produit créé s’affiche avec un code 200 OK.

### Lister les produits en stock faible (GET)

1. Dans Swagger UI, trouvez la section `ProductController`.
2. Cliquez sur `GET /products/low-stock` puis sur **Try it out**.
3. Cliquez sur **Execute**.
4. Les produits avec une quantité < 5 s’affichent dans la réponse (code 200 OK).

---

##  Remarques

- L’API gère automatiquement les IDs.
- Les champs obligatoires sont : `name`, `price`, `quantity`.
- Personnalisez la configuration selon vos besoins dans `application.properties`.

---

## Contact

Pour toute question ou suggestion, ouvrez une issue ou contactez moi.
+237691966716
---