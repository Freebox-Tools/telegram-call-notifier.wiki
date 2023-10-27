Si vous ne souhaitez pas utiliser l'instance déjà hébergée de Call Notifier, vous pouvez héberger le service sur votre propre infrastructure.  
Ces étapes permettent l'hébergement du bot Telegram, vous devrez aussi suivre les étapes pour héberger l'[API](https://github.com/Freebox-Tools/api-notifier).

## Prérequis

- [Node.js](https://nodejs.org/fr/) (version 18 ou supérieure)
- Un compte [Telegram](https://telegram.org/)
- Un compte [Supabase](https://supabase.com/dashboard/sign-in) (gratuit)
- [Ffmpeg](https://ffmpeg.org/download.html) pour traiter l'audio
- [Python](https://www.python.org/downloads/) pour la transcription des vocaux (facultatif)

## Configurer la base de données

> Cette base de donnée est commune pour le bot Telegram, le bot Discord et l'API. Si vous avez déjà créer un projet Supabase, vous pouvez passer cette étape.

1. Rendez-vous le site de [Supabase](https://supabase.com/dashboard/sign-in) pour créer un compte.
2. Créer un projet et rendez-vous dans les paramètres de celui-ci, puis dans l'onglet "API".
3. Vous pourrez noter les informations suivantes : URL du projet, clé "anon public".
4. Rendez-vous ensuite dans "Table editor" et créer les 3 tables suivantes :

`uniquecode` | `users` | `users` | `status`
:----:|:----:|:----:|:----:
![image](https://github.com/el2zay/wikis/assets/41506568/5798038d-0503-4aae-b9ed-8031ee6a6dc3) | ![image_2](https://github.com/el2zay/wikis/assets/41506568/bcb073cb-9e85-4e53-be5b-4e24e3ad1e4c) | ![image_3](https://github.com/Freebox-Tools/telegram-call-notifier/assets/41506568/2599aba8-783e-4374-9643-93f65ce5a74c) | ![image_4](https://github.com/Freebox-Tools/telegram-call-notifier/assets/41506568/9f0687c9-9bc0-4dd0-8725-bde01f408723)


5. Une fois ces tables ajoutées et configurées avec les bonnes valeurs et les bons types, rendez-vous dans "Authentification" puis dans l'onglet "Policies".
6. Ajoutez cette règle pour chaque table de votre base de données :
![image](https://github.com/el2zay/wikis/assets/41506568/d3d46d07-60ec-4609-b2c2-338d03cb97a9)

## Création du bot Telegram.

1. Commencez une conversation avec [BotFather](https://t.me/BotFather)
2. Exécutez la commande /newbot et donnez un nom à votre bot et un pseudo unique. 
> Gardez bien le token généré, sachez que ce token est privé et qu'il ne doit pas être dévoilé.

3. Facultatif : pour afficher le menu de commande, faites dans BotFather la commande /setcommands, sélectionnez votre bot, puis collez le texte ci-dessous. 

```
voicemail - Ecouter le dernier vocal. 
contact - Récupérer le numéro d’un contact. 
createcontact - Créer un contact. 
deletecontact - Supprimer un contact. 
mynumber - Connaître votre numéro fixe.
wps - Activer le wps. 
logout - Déconnecter votre freebox au bot.
```

## Installation

1. Cloner le repository
```sh
git clone https://github.com/Freebox-Tools/telegram-call-notifier.git
```

2. Installer les dépendances
```sh
cd telegram-call-notifier
npm install
# ou "pnpm install" si vous utilisez pnpm
```

3. Créer un fichier `.env` à la racine du projet, et y ajouter les variables suivantes :
```sh
BOT_TOKEN=token_du_bot_telegram # Token du bot Telegram, obtenu avec BotFather

SUPABASE_LINK=https://****.supabase.co
SUPABASE_PUBLIC_KEY=<longue clé d'accès à l'API, privée contrairement à ce que le nom indique, permet un accès complet à la base de données, voir la partie sur Supabase>
```

4. Lancer le bot
```sh
npm start
# ou vous pouvez utiliser pm2 pour le lancer en arrière plan
pm2 start index.js --name "Telegram Call Notifier"
```