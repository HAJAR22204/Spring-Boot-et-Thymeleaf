# Gestion des Produits — Spring Boot + Thymeleaf + MySQL

Application web CRUD développée avec Spring Boot 3.5.13, 
Thymeleaf et MySQL. Elle permet de gérer un catalogue de produits 
(ajout, affichage, modification, suppression).

---

## Technologies utilisées

- Java 25 / Spring Boot 3.5.13
- Spring Data JPA + Hibernate 6.6
- Thymeleaf 3.1
- MySQL + phpMyAdmin
- Lombok
- Maven

---

## Architecture du projet
```
src/main/java/ma/example/demo/
├── controller/
│   └── ProductController.java   # Gestion des requêtes HTTP
├── model/
│   └── Product.java             # Entité JPA
├── repository/
│   └── ProductRepository.java   # Accès base de données
└── DemoApplication.java         # Point d'entrée

src/main/resources/
├── templates/
│   ├── index.html               # Liste des produits
│   ├── add-product.html         # Formulaire ajout
│   └── update-product.html      # Formulaire modification
└── application.properties       # Configuration
```

---

## Configuration

Base de données MySQL à créer avant le lancement :
```sql
CREATE DATABASE productdb;
```
<img width="1602" height="907" alt="image" src="https://github.com/user-attachments/assets/afd7d91b-e052-4a37-b308-0a662e9c5f56" />


Fichier `application.properties` :
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/productdb
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false
```

---

## Lancement
```bash
mvn spring-boot:run
```

Puis ouvrir : http://localhost:8080

---

## Fonctionnalités

| Fonction | URL | Méthode |
|---|---|---|
| Liste des produits | `/` | GET |
| Formulaire ajout | `/new-product` | GET |
| Enregistrer produit | `/save-product` | POST |
| Formulaire modification | `/edit-product/{id}` | GET |
| Mettre à jour | `/update-product/{id}` | POST |
| Supprimer | `/delete-product/{id}` | GET |

---

## Résultats obtenus

### Page d'accueil — Liste des produits

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e7469afb-7b1a-423b-81a2-65fedc804fda" />

La page principale affiche tous les produits enregistrés 
dans un tableau avec les colonnes Nom, Prix (MAD), Description, 
et les actions Modifier / Supprimer. Quand aucun produit 
n'existe, le message "Aucun produit enregistré" s'affiche.

### Formulaire d'ajout

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e94483a4-4872-481d-b43f-f877a16cccbc" />

Le formulaire accessible via `/new-product` permet de saisir 
le nom, le prix et la description d'un nouveau produit. 
La validation côté serveur (Hibernate Validator) empêche 
la soumission si un champ est vide ou si le prix est invalide — 
les messages d'erreur s'affichent en rouge directement 
sous chaque champ concerné.

### Insertion en base
Deux produits ont été insérés avec succès lors des tests :

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/96930435-61ff-4e94-b80d-da4eef491483" />

| # | Nom | Prix (MAD) | Description |
|---|---|---|---|
| 1 | Laptop Dell Inspiron | 8500.99 | Ordinateur portable 15 pouces, 16Go RAM, SSD 512Go |
| 2 | Souris Logitech MX Master | 450.00 | Souris sans fil ergonomique avec molette precision |

La table `product` a été créée automatiquement par Hibernate 
au premier lancement (`ddl-auto=update`), ce qui a été 
confirmé via phpMyAdmin.

### Suppression
La suppression fonctionne via un lien GET sur `/delete-product/{id}`. 
Après suppression, l'utilisateur est redirigé vers la liste 
mise à jour. Les tests ont confirmé que les enregistrements 
sont bien retirés de la base MySQL.

### Modification
Le formulaire de modification pré-remplit les champs avec 
les données existantes du produit sélectionné. Après 
validation, les changements sont persistés et l'utilisateur 
est redirigé vers la liste.

---

## Points techniques notables

- Utilisation de `redirect:/` après chaque POST pour éviter 
  la re-soumission du formulaire (pattern PRG — Post/Redirect/Get)
- Lombok (`@Data`, `@NoArgsConstructor`, `@AllArgsConstructor`) 
  élimine le boilerplate des getters/setters
- Spring Boot 3.x impose `jakarta.*` au lieu de `javax.*` 
  pour les imports JPA et Validation
- Le driver MySQL est `com.mysql:mysql-connector-j` 
  (nouveau groupId depuis Boot 3)

---
