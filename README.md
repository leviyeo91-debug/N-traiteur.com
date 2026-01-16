# Audelia Chocolaterie - Site Web

## Description
Site web e-commerce pour la chocolaterie Audelia avec thème Saint-Valentin, proposant des chocolats et pâtisseries artisanales.

**💰 Monnaie : Franc CFA (FCFA)** - Tous les prix sont affichés en Franc CFA

## Fonctionnalités

### 🛒 Panier d'achat flottant
- Ajout de produits multiples au panier
- Gestion des quantités
- Calcul automatique du total
- Persistance des données (localStorage)
- Notifications visuelles

### 📱 Gestion des commandes organisée
- **Avec panier :** Affichage du résumé du panier dans le formulaire de commande
- **Sans panier :** Formulaire traditionnel avec sélection d'un seul produit
- Intégration WhatsApp automatique
- Messages personnalisés selon le type de commande

### 🎯 Boutons d'action par produit
- **"Ajouter au panier"** : Ajoute le produit au panier flottant avec icône panier
- **"Commander"** : Pré-remplit le formulaire de commande et fait défiler vers la section contact avec icône WhatsApp, met en évidence le contrôle de quantité
- Icônes Font Awesome réalistes pour une meilleure UX

### 🎨 Design
- Thème Saint-Valentin avec cœurs flottants
- Interface responsive
- Animations fluides
- Palette de couleurs chocolat/cacao
- Boutons avec icônes intuitives
- **Expérience de commande améliorée** : Contrôle de quantité mis en évidence avec animation lors de la sélection d'un produit

## Structure des fichiers

```
/
├── index.html          # Page principale avec panier complet
├── index_old.html      # Ancienne version (sauvegarde)
├── css/
│   ├── style.css       # Styles Koppee
│   └── audelia.css     # Styles personnalisés Audelia
├── js/
├── lib/               # Bibliothèques externes
├── img/               # Images du site
├── mail/              # Scripts de contact
└── scss/              # Sources Sass
```

## Produits disponibles

1. **Crunchy Delight** - 15 000 FCFA
2. **Nem Croustillant** - 12 000 FCFA
3. **Pastelle Sucrée** - 14 000 FCFA
4. **Chocolat Crunchy** - 12 000 FCFA
5. **Nem Croustillant** - 8 000 FCFA
6. **Frite Poulet** - 10 000 FCFA
7. **Pastelle** - 9 000 FCFA

## Utilisation

### Pour les clients :
1. **Parcourir les produits** : Chaque carte produit affiche l'image, le nom, le prix et deux boutons d'action
2. **Ajouter au panier** : Cliquez sur le bouton avec l'icône panier pour ajouter plusieurs produits
3. **Commander directement** : Cliquez sur le bouton WhatsApp pour commander immédiatement un produit
4. **Finaliser la commande** : Remplissez le formulaire de contact et envoyez via WhatsApp

### Fonctionnement des boutons :
- **🛒 Ajouter au panier** : Ajoute le produit au panier flottant avec notification
- **💬 Commander** : Pré-remplit automatiquement le formulaire et fait défiler vers la section commande

### Gestion du panier :
- Le panier flottant montre le nombre d'articles
- Possibilité de modifier les quantités directement dans le panier
- Commande groupée via WhatsApp avec tous les détails

## Technologies utilisées

- **HTML5** - Structure
- **CSS3** - Styles et animations
- **JavaScript** - Interactivité et panier
- **Font Awesome** - Icônes
- **Google Fonts** - Typographie
- **localStorage** - Persistance des données
- **Terminologie française** - Pour une meilleure traduction automatique

## Contact

Pour les commandes : WhatsApp au +225 05 06 22 445
Email : contact@audelia.fr