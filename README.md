# FADIA NOVA — application Cloudflare (base fonctionnelle)

Cette version fournit :
- API catalogue public et création de commandes avec prix recalculés côté serveur.
- Dépôt de reçu via jeton secret remis à la cliente, stockage R2 privé (binding `RECEIPTS`).
- Administration protégée par mot de passe PBKDF2, cookie HttpOnly/Secure, sessions stockées en D1.
- Tableau de bord `/admin` pour consulter les commandes, voir les reçus privés, valider/refuser les paiements, ajouter/supprimer des produits.
- Aucun traitement de paiement automatique : vérifier l'arrivée effective des fonds dans Wave/Orange Money.

## Important avant toute mise en production
Le système est une base complète de démarrage, mais il faut effectuer la configuration et les tests de sécurité avant d'accepter des commandes réelles. Les notifications WhatsApp automatiques ne sont pas activées; elles nécessitent un fournisseur WhatsApp Business. Le front-end Netlify existant doit aussi être connecté à ces routes API.

## Ressources Cloudflare à créer
1. D1 database `fadia_nova`.
2. R2 bucket privé `fadia-nova-receipts`.
3. Worker nommé `fadia-nova-api`.
4. Dans Worker > Settings > Bindings : D1 binding `DB` -> `fadia_nova`; R2 binding `RECEIPTS` -> `fadia-nova-receipts`.
5. Dans Worker > Settings > Variables, définir `ALLOWED_ORIGIN` avec l'origine exacte du site Netlify (ex. `https://votre-site.netlify.app`). Ne pas utiliser de joker.
6. Déployer le Worker et exécuter `schema.sql` dans la console D1.

## Création du compte administrateur
Après création du schéma et déploiement, envoyer une seule requête POST vers `/api/admin/setup` avec JSON:
`{"email":"TON_EMAIL","password":"UNE_PHRASE_SECRÈTE_LONGUE_DE_14_CARACTÈRES_MINIMUM"}`
Cette route ne fonctionne qu'une fois, tant qu'aucun admin n'existe. Ne pas partager le mot de passe avec ChatGPT et ne jamais l'ajouter à GitHub.
Puis se connecter à `/admin/login`.

## Routes principales
- `GET /api/health`
- `GET /api/products`
- `POST /api/orders`
- `POST /api/orders/{id}/receipt` multipart: `receipt` + `order_access_token`
- `GET /api/admin/orders`
- `GET /api/admin/admin-products` (voir note: la route catalogue admin est `/api/admin/products`)
- `POST /api/admin/products`
- `DELETE /api/admin/products/{id}`
- `PUT /api/admin/orders/{id}` JSON `{ "payment_status": "approved" | "rejected" | "pending_verification" | "awaiting_receipt" }`
- `GET /api/admin/orders/{id}/receipt` (privé, session admin obligatoire)

## Limites à connaître
- Les frais de livraison sont transmis à la création de commande; pour un lancement réel, le front doit les calculer/afficher correctement et il est préférable de les fixer côté serveur selon la destination.
- Les quantités sont contrôlées au moment de la commande, mais le stock n'est pas encore décrémenté automatiquement : il faut valider ce flux avant lancement.
- Ajouter des produits via le tableau admin fonctionne; édition détaillée et upload d'images produit restent à compléter.
- Prévoir une politique de confidentialité, conditions de vente, sauvegardes/export D1 et tests de charge.
