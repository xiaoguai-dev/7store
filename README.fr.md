<p align="center">
  <img src="assets/hero.jpg" alt="Une supérette : le patron se tient dans l'allée avec un porte-bloc, un vendeur Shiba Inu attend derrière le comptoir" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">Comprendre les outils d'IA grâce à une supérette.</p>

<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>Français</b> · <a href="README.de.md">Deutsch</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.zh-Hans.md">简体中文</a></p>

> Si les outils d'IA vous donnent mal à la tête, voyez-les comme un jeu de gestion. Vous tenez une supérette. Vous êtes le patron ; l'IA est le vendeur.

7store est un manuel que l'on range dans le tiroir (un skill). Il n'apprend qu'une chose à l'IA : quand vous tombez sur quelque chose que vous ne comprenez pas, vous l'expliquer avec cette supérette. Chaque réponse commence par la réponse directe, utilise un élément du magasin pour expliquer pourquoi, puis vous redonne le vrai nom, pour que vous le reconnaissiez la prochaine fois qu'il apparaît à l'écran.

## Le magasin en un coup d'œil

| Ce que vous voyez dans l'outil d'IA | Ce que c'est dans le magasin |
|---|---|
| Vous (l'utilisateur) | Le patron |
| Le modèle (Claude, GPT, Gemini) | Le vendeur |
| Une conversation | Un service ; une nouvelle conversation, c'est un changement d'équipe, et le vendeur suivant ne sait rien du service précédent |
| Context | Tout ce que le vendeur a en tête pendant ce service ; plus il en garde, plus les heures supplémentaires coûtent cher |
| Instructions permanentes (comme `CLAUDE.md`) | L'affiche au mur, que chaque vendeur lit en prenant son service |
| Skill | Un manuel de procédures dans le tiroir, sorti seulement quand il le faut |

La liste complète (plugins, marketplaces, sous-agents, MCP…) se trouve dans [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md) (en anglais).

## Installation

Guide pas à pas pour chaque outil (en anglais) : [INSTALL.md](INSTALL.md)

**Il vous faut** : [Claude Code](https://docs.claude.com/en/docs/claude-code/setup), déjà installé.

1. Dans la **zone de chat** de Claude Code, collez une ligne à la fois :

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. Quand on vous demande la portée, choisissez **Install for you** (tous vos projets).
3. Ouvrez une nouvelle conversation et tapez « Comment utiliser 7store ? ». Une réponse de deux ou trois lignes signifie que c'est installé.

Ce plugin ne contient que du texte ; il n'exécute aucun programme sur votre ordinateur.

<details>
<summary>Vous n'utilisez pas Claude Code ?</summary>

Pour les outils d'IA qui lisent des dossiers de skills (comme Codex), copiez tout le dossier `skills/7store` dans le dossier de skills de cet outil. Le nom que chaque outil donne à l'affiche et aux manuels se trouve dans [`tool-names.md`](skills/7store/references/tool-names.md).

</details>

## Comment l'appeler

Aucune commande à retenir. Parlez simplement :

- « Je débute. C'est quoi, un token ? »
- « Je ne comprends pas. Donne-moi une analogie. »
- « Explique-le à la manière de 7store. »
- « Comment utiliser 7store ? »

Si vous posez la question en termes techniques ou voulez des détails techniques précis, il ne forcera pas d'analogie.

## Mettre à jour et désinstaller

- **Mettre à jour** : dans la zone de chat, tapez `/plugin`, puis Marketplaces → 7store → Update marketplace.
- **Désinstaller** : dans la zone de chat, tapez `/plugin` et retirez 7store dans Installed ; ou dans le **terminal** de votre ordinateur (pas la zone de chat) :

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>FAQ</summary>

- **Rien ne se passe après avoir collé** : vérifiez que vous collez dans la zone de chat de Claude Code, pas dans le terminal, une ligne à la fois.
- **Installé, mais pas d'analogie** : dites « explique-le à la manière de 7store » ou « je débute ».
- **Les analogies diffèrent un peu de la vidéo** : fiez-vous au tableau ici ; la vidéo est une version antérieure.

</details>

## Licence

[MIT](LICENSE)
