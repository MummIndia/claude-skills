---
name: audit-depot-public
description: Audite un dépôt Git avant de le rendre public, de le pousser sur GitHub ou de lui appliquer une licence — recherche de secrets et de données personnelles, adéquation du .gitignore, détection de contenu tiers non licencié, choix et pose de la licence, puis vérification depuis l'extérieur. Utilise systématiquement ce skill dès que l'utilisateur veut publier ou pousser un dépôt Git, créer un fork public, ouvrir un projet, poser une licence sur un dépôt existant, ou demande si un dépôt est "propre" ou "prêt à publier" — même s'il ne parle pas explicitement de sécurité. Il s'agit d'auditer un dépôt réel : ne l'utilise pas pour une question théorique sur les licences, ni pour publier autre chose qu'un dépôt.
---

# Audit d'un dépôt avant publication

Publier est irréversible. Un secret poussé reste dans l'historique même après
suppression du fichier, et une licence ouverte ne se retire pas des copies déjà
diffusées. L'audit se fait donc **avant** le push, pas après.

L'ordre compte : d'abord ce qui est exposé, ensuite ce qu'on a le droit
d'ouvrir, enfin la licence. Poser une licence sur du contenu tiers est pire que
ne rien poser du tout — on accorde alors à autrui des droits qu'on n'a pas.

## 1. Ce qui partirait réellement

Ne juge pas sur le contenu du dossier mais sur ce que git suit :

```bash
git ls-files                    # ce qui partira
git status --porcelain          # ce qui n'est pas encore suivi
```

Un `.gitignore` ne désindexe rien : un fichier déjà suivi le reste, même après
ajout d'une règle. Vérifie explicitement :

```bash
git ls-files | git check-ignore --stdin     # suivis mais désormais ignorés = incohérence
```

Cherche les secrets et les données personnelles dans les fichiers suivis
uniquement (exclure les binaires) : clés d'API (`sk-`, `ghp_`, `github_pat_`,
`AKIA`), blocs `BEGIN ... PRIVATE KEY`, mots de passe, jetons, adresses e-mail,
numéros de téléphone, et **chemins absolus contenant le nom d'utilisateur**.

Ces derniers sont les plus faciles à oublier : un script avec
`C:\Users\Prénom\...` révèle une identité et rend le script inutilisable
ailleurs. Deux problèmes pour le prix d'un.

## 2. Le .gitignore protège-t-il l'avenir ?

Un dépôt peut être propre aujourd'hui et fuiter demain. Vérifie que ces motifs
sont couverts, et ajoute-les sinon :

```
.env / .env.*        *.key / *.pem / *.p12 / *.pfx
credentials*.json    client_secret*.json    *token*.json    .netrc
.claude/ .vscode/ .idea/        (configuration locale, chemins machine)
```

Après ajout, confirme que rien de déjà suivi ne devient incohérent, et que les
fichiers visés disparaissent bien de `git status`.

## 3. Contenu tiers — l'étape qu'on saute

Avant toute licence, demande-toi d'où vient chaque fichier que l'utilisateur
n'a pas écrit lui-même : gabarits copiés, `CLAUDE.md` repris d'ailleurs,
jeux de données, images, polices.

Un dépôt GitHub **sans fichier LICENSE** n'est pas libre : c'est *tous droits
réservés* par défaut. Vérifie :

```bash
curl -s https://api.github.com/repos/OWNER/REPO | grep -A3 '"license"'
```

`"license": null` signifie qu'on ne peut ni republier ni licencier ce contenu,
même en citant la source. L'attribution est une bonne pratique, pas une
autorisation. Trois issues : demander une licence à l'auteur, réécrire, ou
exclure le fichier.

Si tu réécris : change la structure, l'angle et les exemples, pas seulement les
mots. Une traduction ou une paraphrase reste une œuvre dérivée. Les *idées*
générales ne sont pas protégeables, seule leur rédaction l'est.

## 4. Choisir la licence

Le type de contenu commande, pas la préférence :

| Contenu | Licence | Pourquoi |
|---|---|---|
| Code | MIT, Apache-2.0 | conçues pour le logiciel (garantie, brevets) |
| Documents, données, PDF | CC BY 4.0 | conçues pour l'écrit ; Creative Commons déconseille CC pour du code |
| Dépôt mixte | les deux | `LICENSE` (CC BY) + `LICENSE-MIT`, expliqué dans le README |

CC BY plutôt que CC0 quand l'auteur a intérêt à ce que son nom circule avec le
travail — associations, plaidoyer, portfolio. CC0 abandonne l'attribution.

Récupère toujours le texte légal officiel, ne le rédige pas de mémoire :

```bash
curl -sL -o LICENSE "https://creativecommons.org/licenses/by/4.0/legalcode.txt"
```

Deux points à trancher avec l'utilisateur, jamais à sa place :

- **Qui détient les droits ?** Une personne ou une organisation. Si le dépôt
  se présente comme le travail d'une association mais que la licence attribue à
  un individu, la contradiction doit être levée avant publication.
- **Que faut-il exclure ?** Logos, noms et marques ne sont généralement pas
  ceux de l'auteur et relèvent du droit des marques, pas du droit d'auteur.
  Mentionne-les explicitement comme non couverts.

Une licence qui *invite* à la réutilisation va plus loin qu'une licence qui
l'autorise : dis dans le README **quoi reprendre et quoi remplacer**.

## 5. Vérifier depuis l'extérieur

Le local ne prouve rien sur ce qui est publié. Contrôle après le push — et
méfie-toi de trois pièges qui produisent de faux résultats :

**`raw.githubusercontent.com` sert un cache de plusieurs minutes.** Un contrôle
juste après un push peut renvoyer l'ancienne version. Utilise l'API :

```bash
curl -sH "Accept: application/vnd.github.raw" \
  https://api.github.com/repos/OWNER/REPO/contents/CHEMIN
```

**L'API anonyme est limitée à 60 appels/heure.** Un audit multi-dépôts l'épuise
vite, et les refus arrivent en HTTP 403 qui ressemblent à des fichiers absents.
Surveille le quota, et bascule sur les dépôts locaux (après avoir vérifié que
`git rev-parse HEAD` correspond à `git ls-remote`) plutôt que d'attendre.

```bash
curl -s https://api.github.com/rate_limit | grep '"remaining"'
```

**`commande && echo "OK"`** affiche « OK » dès que le *dernier* maillon réussit.
Après un pipe (`git push | tail`), le `tail` réussit toujours. Juge sur
`$LASTEXITCODE` ou sur l'état réel (`git status -sb`, comparaison de SHA), pas
sur un message que tu as toi-même écrit.

Vérifie enfin la cohérence de ce qui est publié : la licence détectée par
GitHub correspond-elle au README ? Les liens internes pointent-ils vers des
fichiers existants ? Le contenu tiers a-t-il bien disparu ?

## Rendre compte

Distingue nettement **ce qui est exposé aujourd'hui** (un secret publié appelle
une rotation immédiate, pas seulement une suppression) de **ce qui pourrait
l'être demain** (prévention). Cette distinction change ce que l'utilisateur doit
faire dans l'heure.

Signale aussi tes propres erreurs de méthode si tu en commets : un contrôle
faussé par un cache ou un quota vaut moins qu'un contrôle refait proprement, et
l'utilisateur doit savoir sur quoi repose ta conclusion.
