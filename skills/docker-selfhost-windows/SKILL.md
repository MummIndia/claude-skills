---
name: docker-selfhost-windows
description: Pièges du self-hosting Docker sous Windows — installations perdues à la recréation d'un conteneur, HOME non défini par gosu, caches lents sur bind mount Windows, scripts PowerShell qui échouent silencieusement, encodage des .ps1, services hôtes qui ne redémarrent pas. Utilise ce skill dès que l'utilisateur constate un comportement inexpliqué sur une stack Docker sous Windows — une configuration ou une dépendance qui a "disparu" après un redémarrage, une fonctionnalité qui "ne marche plus" sans raison, un cache introuvable alors qu'il est installé, une commande Docker qui semble échouer dans PowerShell alors qu'elle réussit, un .ps1 qui refuse de se lancer, un service qui répond une page vide depuis le navigateur (NS_ERROR_NET_EMPTY_RESPONSE, 200 sans corps) alors qu'il fonctionne dans le conteneur — ou dès qu'il écrit un script PowerShell pilotant Docker. Ne l'utilise pas pour du Docker générique (rédiger un Dockerfile, dimensionner des ressources) : il traite les frictions propres à Windows, pas Docker en général.
---

# Self-hosting Docker sous Windows

Trois environnements se superposent ici : le conteneur Linux, l'hôte Windows, et
la couche de traduction entre les deux. La plupart des symptômes déroutants
viennent d'une frontière mal identifiée — on croit corriger dans le conteneur ce
qui se joue sur l'hôte, ou l'inverse.

## Ce qui survit à une recréation, et ce qui disparaît

C'est la source d'erreur numéro un, parce que l'échec est **différé** : tout
fonctionne, puis un `docker compose up -d` anodin efface le travail.

| Emplacement | Survit à `restart` | Survit à `up -d` (recréation) |
|---|---|---|
| Couche du conteneur (`pip install` à chaud, `apt install`) | oui | **non** |
| Image (instructions du `Dockerfile`) | oui | oui |
| Volume nommé | oui | oui |
| Bind mount (`./data:/app/data`) | oui | oui |

Conséquence : toute dépendance installée à chaud pour dépanner doit être
**reportée dans le `Dockerfile`** dans la foulée, sinon elle disparaîtra sans
prévenir. Un symptôme typique : « ça marchait hier ».

Avant de conclure qu'une configuration a été perdue, vérifie d'où elle venait :

```bash
docker exec <conteneur> python -c "import importlib.util as u; print(bool(u.find_spec('paquet')))"
```

## Où placer les caches volumineux

Un cache (npx, navigateurs Playwright, modèles) a besoin d'être à la fois
persistant et rapide. Sous Windows, les trois emplacements possibles ont chacun
un défaut :

- **Couche du conteneur** — rapide, mais effacée à chaque recréation.
- **Bind mount Windows** — persistant, mais **très lent** : lire une
  arborescence `node_modules` peut prendre une dizaine de secondes, ce qui fait
  expirer les sondes applicatives conçues pour répondre en une seconde.
- **Volume nommé Docker** — stocké côté VM Linux : persistant *et* rapide.

Pour tout cache fait de nombreux petits fichiers, choisis le volume nommé, et
pointe l'application dessus par variable d'environnement plutôt qu'en déplaçant
les chemins :

```yaml
environment:
  - npm_config_cache=/opt/npm-cache
  - PLAYWRIGHT_BROWSERS_PATH=/opt/ms-playwright
volumes:
  - npm-cache:/opt/npm-cache
```

Un volume nommé est créé vide et appartient à root : pense à le `chown` vers
l'uid applicatif après la première création.

## gosu ne définit pas HOME

Un entrypoint qui abandonne ses privilèges via `gosu` **conserve
l'environnement tel quel**. L'application tourne donc sous l'uid applicatif
(souvent 1000) tout en gardant `HOME=/root`, un dossier qu'elle n'a pas le droit
de lire.

Les symptômes sont indirects et trompeurs : un cache « introuvable » alors qu'il
existe, un outil qui ne trouve pas sa configuration, `pip install --user` qui
écrit au mauvais endroit. On cherche le problème dans l'outil, il est dans
l'environnement.

```bash
docker exec <conteneur> sh -c 'getent passwd 1000'   # le home declare
docker inspect <conteneur> | grep -i '"HOME='         # le home reel
```

S'ils divergent, aligne-les dans le compose (`HOME=/app`) plutôt que d'assouplir
les permissions de `/root`.

## PowerShell 5.1 : deux pièges qui faussent tout

**La sortie d'erreur d'un exécutable natif devient une erreur PowerShell dès
qu'on la redirige.** `docker compose up -d 2>&1` transforme les lignes de
progression — parfaitement normales — en `NativeCommandError`, et un `try/catch`
conclut à l'échec d'une commande réussie. Ne redirige pas, et juge sur le code
de retour :

```powershell
docker compose up -d | Out-Null
if ($LASTEXITCODE -eq 0) { "OK" } else { "echec $LASTEXITCODE" }
```

**Les `.ps1` sont lus en ANSI, pas en UTF-8, sauf BOM.** Un tiret cadratin ou un
guillemet typographique enregistré en UTF-8 se décode alors en octets dont l'un
(`0x94`) est interprété par PowerShell comme un **guillemet fermant**. Placé
dans une chaîne, il la termine prématurément et rend le script incompilable —
avec des erreurs pointant plusieurs lignes plus loin, ce qui égare le diagnostic.

Garde les scripts en ASCII pur. Et valide la syntaxe sans exécuter :

```powershell
$e=$null; $t=$null
[System.Management.Automation.Language.Parser]::ParseFile($chemin,[ref]$t,[ref]$e)
$e | ForEach-Object { "Ligne $($_.Extent.StartLineNumber) : $($_.Message)" }
```

Ce contrôle vaut d'être systématique : un script qui n'est lancé qu'en cas de
besoin peut être cassé depuis des mois sans que personne le sache.

## Git Bash et les binaires Windows

`MSYS_NO_PATHCONV=1` désactive la conversion des chemins — indispensable pour
`docker exec ... /app/fichier`, qui serait sinon réécrit en chemin Windows. Mais
les binaires Windows (`curl.exe`, `nvidia-smi`) ne comprennent alors plus
`/c/Users/...`.

Règle pratique : chemins POSIX pour ce qui s'exécute **dans** le conteneur,
chemins Windows (`C:/Users/...`) pour ce que traite un binaire Windows, dans la
même commande si nécessaire.

## Réponses vides depuis l'hôte : soupçonne le VPN

Un symptôme déroutant : le navigateur affiche `NS_ERROR_NET_EMPTY_RESPONSE` (ou
un équivalent), et une requête depuis l'hôte renvoie un `200 OK` **sans corps**.
La connexion s'établit, les en-têtes arrivent, la charge utile disparaît.

Le test qui tranche compare les deux côtés de la frontière, sur la même URL :

```bash
docker exec <conteneur> curl -s -o /dev/null -w "%{size_download}\n" http://localhost:<port>/<page>
curl -s -o /dev/null -w "%{size_download}\n" http://127.0.0.1:<port>/<page>
```

Des octets à l'intérieur, zéro depuis l'hôte : l'application va bien, c'est le
chemin réseau qui casse. Le suspect habituel est un **client VPN**. Les tunnels
de type WireGuard réduisent la MTU, et les paquets de données — plus gros que
les en-têtes — sont écartés, d'où un corps vide plutôt qu'une erreur franche.

```powershell
Get-NetAdapter | Where-Object Status -eq 'Up'   # une interface tunnel active ?
```

Le remède durable n'est pas de couper le VPN mais de faire sortir le trafic
concerné du tunnel : la plupart des clients proposent une exclusion par
application (*split tunneling*). Y placer Docker Desktop suffit généralement.

### Ton outil de mesure peut être dans la panne

Piège corollaire, coûteux : après une exclusion par application, seuls les
programmes listés sont épargnés. Un `curl` lancé depuis un terminal qui n'y
figure pas continue de recevoir des réponses vides — et fait conclure à tort que
le correctif a échoué, alors que le navigateur de l'utilisateur fonctionne.

Quand un correctif dépend de l'application cliente, valide-le avec un client
**représentatif de l'usage réel** — un vrai navigateur — plutôt qu'avec l'outil
en ligne de commande le plus pratique. Et symétriquement, méfie-toi du cache
navigateur dans l'autre sens : une page qui s'affiche encore ne prouve pas que
le service répond.

## Ce que Docker ne redémarre pas

`restart: unless-stopped` ne couvre que les conteneurs. Les services hôtes dont
dépend la stack — Ollama, un serveur de diffusion, un tunnel — ne repartent pas
tout seuls après un redémarrage, et leur absence se manifeste par des erreurs
applicatives, pas par un conteneur arrêté.

Sous Windows, une entrée du dossier Démarrage peut par ailleurs être **présente
mais désactivée** :

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\StartupFolder'
# premier octet : 2 ou 6 = actif, 3 = desactive
```

Un lanceur qui démarre les dépendances dans l'ordre, attend que chacune réponde,
puis ouvre l'application, épargne ce diagnostic à chaque redémarrage. Fais-le
attendre sur un **port TCP** plutôt que sur une requête HTTP : une application
protégée par authentification répond 302, ce que PowerShell interprète parfois
comme un échec de connexion.
