# Extension IsDiak Cloud pour Gemini CLI

[English](README.md)

Cette extension relie [Gemini CLI](https://geminicli.com) au serveur MCP d’IsDiak Cloud : Gemini peut alors gérer
votre hébergement web, vos DNS et domaines, vos boîtes mail, vos organisations et vos projets IsDiak Cloud. Vous vous
connectez avec votre compte IsDiak Cloud (OAuth 2.1 avec PKCE) : l’extension ne conserve ni clé d’API ni mot de passe.

## Installer

```bash
gemini extensions install https://github.com/IsDiak-Cloud/isdiak-cloud-gemini-extension
```

Gemini CLI n’active les serveurs MCP que dans un dossier approuvé. Créez un dossier réservé à IsDiak Cloud, lancez
`gemini` depuis ce dossier et approuvez-le (« Trust folder »), plutôt que d’approuver tout votre dossier personnel.

## Se connecter

Dans Gemini CLI, tapez :

```text
/mcp auth isdiak-cloud
```

Votre navigateur ouvre la page de connexion d’IsDiak Cloud : connectez-vous, puis acceptez l’accès demandé par
« Gemini CLI ». La connexion revient sur `http://127.0.0.1:7777/oauth/callback` : le port 7777 de votre poste doit
être libre pendant la connexion. Vérifiez l’état du serveur avec `/mcp list`.

## Ce que Gemini peut faire

Chaque action se fait avec votre propre rôle dans chaque organisation dont vous êtes membre, relu par l’API à chaque
appel : Gemini ne fait jamais plus que votre compte. Gemini vous demande de confirmer avant de créer, modifier ou
supprimer quoi que ce soit.

## Retirer l’extension

```bash
gemini extensions uninstall isdiak-cloud
```

## Documentation et support

- Guide : https://www.isdiak.cloud/docs/fr/api-publique/mcp
- Support : https://www.isdiak.cloud/docs/fr/aide/contacter-support

Ce dépôt est publié automatiquement depuis le dépôt de la plateforme IsDiak Cloud : une modification faite ici
directement est remplacée à la version suivante.

## Licence

MIT, voir [LICENSE](LICENSE). Copyright (c) 2026 ISDIAK CONSULTING.
