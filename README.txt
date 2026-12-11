BAMAKO SOUGOUBA — Boutique web
================================

CONTENU
- index.html : page de la boutique
- style.css : design responsive pour téléphone et ordinateur
- app.js : filtres, recherche, panier et commande WhatsApp
- products.js : configuration et catalogue des produits

IMPORTANT AVANT PUBLICATION
1. Ouvrez products.js dans un éditeur de texte.
2. Remplacez whatsappNumber par le numéro WhatsApp professionnel au format international, chiffres uniquement.
   Exemple de format : 223XXXXXXXX (remplacez par votre vrai numéro).
3. Ajoutez vos vrais produits dans window.PRODUCTS avec un nom, une catégorie,
   une description validée, un prix en FCFA et éventuellement une image.
4. Ne publiez pas de prix ou de promesses cosmétiques non vérifiés.

AJOUTER UN PRODUIT — EXEMPLE
{
  id: 1,
  name: "Nom réel du produit",
  category: "Crèmes pour le visage",
  description: "Description vérifiée du produit.",
  price: 5000,
  image: "images/nom-image.jpg",
  type: "jar"
}

OUVRIR LE SITE
- Pour un aperçu simple, ouvrez index.html dans un navigateur.
- Pour une mise en ligne, importez le dossier dans un hébergeur de site statique
  (par exemple Netlify ou GitHub Pages).
- Le site est une version statique HTML/CSS/JavaScript : aucun serveur Node.js n'est requis.

LIMITES ACTUELLES
- Le catalogue est vide tant que les produits réels ne sont pas ajoutés.
- Le numéro WhatsApp doit être configuré.
- Les paiements en ligne, la gestion de stock et l'administration sécurisée ne sont pas inclus.
- Le bouton de commande envoie une demande WhatsApp; il ne prélève aucun paiement.
