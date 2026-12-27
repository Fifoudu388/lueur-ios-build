# Lueur — build iOS public

Ce dépôt public ne contient **aucun code source**. Il héberge seulement le workflow GitHub Actions qui compile le dépôt privé [Fifoudu388/lueur](https://github.com/Fifoudu388/lueur) et publie l'IPA non signé dans la release [ios-latest](https://github.com/Fifoudu388/lueur-ios-build/releases/tag/ios-latest).

Le code source privé inclut le coach local sans clé (Vision + Core Image) et le choix entre trois fournisseurs d'IA gratuits sans carte bancaire : Gemini (par défaut), Groq et OpenRouter. Les clés sont saisies dans l'app et restent dans le trousseau iOS de l'iPhone ; aucune clé n'est stockée dans ce dépôt public ni dans le dépôt privé.

L'archive **[Lueur-unsigne.ipa](https://github.com/Fifoudu388/lueur-ios-build/releases/download/ios-latest/Lueur-unsigne.ipa)** s'installe avec SideStore sur iPhone (iOS 17 ou plus).

## Secret requis

Le workflow lit le dépôt privé avec le secret Actions **`PRIVATE_REPO_TOKEN`** : un jeton personnel GitHub avec le scope `repo` (jeton classique). Il se saisit dans [Settings → Secrets and variables → Actions](https://github.com/Fifoudu388/lueur-ios-build/settings/secrets/actions), jamais dans un fichier. Sans ce secret, le workflow échoue volontairement avec un message explicite.

## Lancer un build

Onglet **Actions** → **Lueur iOS — IPA non signé** → **Run workflow** (branche `main`). Le job :

1. vérifie la présence du secret ;
2. récupère le code privé `Fifoudu388/lueur` (branche `main`) ;
3. installe XcodeGen et génère le projet ;
4. compile l'archive Release sans signature ;
5. emballe `Payload/Lueur.app` en `Lueur-unsigne.ipa` et contrôle qu'aucun fichier source n'est dans l'IPA ;
6. publie l'IPA en artefact et dans la release `ios-latest`.

## Confidentialité

Aucun code source, aucune clé IA (Gemini, Groq ou OpenRouter) et aucun réglage ne sont stockés dans ce dépôt. Le jeton reste dans les secrets GitHub et n'apparaît pas dans les logs. Les minutes macOS sont gratuites parce que ce dépôt est public.
