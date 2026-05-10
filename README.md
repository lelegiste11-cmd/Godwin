# Baccarat Bot — Stratégie #32

## Description
Bot Telegram autonome connecté au serveur Baccarat Pro.
Les prédictions sont calculées par le serveur et transmises en temps réel.

## ✅ Configuration pré-remplie

> Aucune modification nécessaire.
> - Canal configuré : `-1003741257466`
> - Format : #35


## Installation & Démarrage

```bash
npm install
npm start
```

## Déploiement (Render, Railway, Fly.io, VPS…)

Le bot détecte automatiquement le port via la variable `PORT` de l'environnement.

| Plateforme | Build | Start |
|------------|-------|-------|
| Render     | `npm install` | `npm start` |
| Railway    | `npm install` | `npm start` |
| Fly.io     | `npm install` | `npm start` |
| VPS Linux  | `npm install` | `pm2 start index.js` |

## Commandes Telegram (chat privé avec le bot)

| Commande | Description |
|----------|-------------|
| `/start` | Informations du bot |
| `/status` | État en temps réel |
| `/setformat N` | Changer le format (ex: `/setformat 7`) |
| `/testpred` | Envoyer une prédiction test |
| `/help` | Aide |

## Fonctionnement

1. Au démarrage, le bot vérifie la licence et s'enregistre silencieusement
2. Il reçoit les prédictions du serveur maître toutes les **5 secondes**
3. Chaque nouvelle prédiction est envoyée immédiatement sur le canal Telegram
4. La licence est vérifiée toutes les heures — arrêt automatique si révoquée

---
*Baccarat Prediction Pro — Licence protégée*
