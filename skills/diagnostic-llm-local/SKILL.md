---
name: diagnostic-llm-local
description: Diagnostique et corrige les performances d'un LLM exécuté en local (Ollama, llama.cpp, vLLM) — mesure réelle en tokens/s, GPU bridé malgré 100% d'utilisation, modèle qui déborde de la VRAM, modèles à raisonnement qui répondent vide, répartition des rôles entre gros et petit modèle. Couvre aussi la VRAM qui se remplit toute seule — processus serveurs orphelins après un redémarrage incomplet — qui coupe les générations en cours (erreur 502, `peer closed connection`) et fait boucler l'agent qui les subit. Utilise ce skill dès que l'utilisateur trouve son modèle local lent, se demande quel modèle choisir pour son matériel, constate des réponses vides, tronquées ou interrompues, voit une erreur 502 sur son assistant auto-hébergé, ou veut optimiser une stack IA locale — avant de proposer de changer de modèle, car la cause est presque toujours ailleurs.
---

# Diagnostic d'un LLM local

La tentation, face à un modèle lent, est de changer de modèle. C'est souvent une
erreur : le débit dépend d'abord du matériel réellement disponible, ensuite du
rapport entre la taille du modèle et la VRAM, et seulement en dernier lieu du
modèle lui-même. Mesure avant de recommander.

## Mesurer d'abord, sur le vrai chemin

Chronomètre via l'endpoint que l'application utilise réellement, pas via un
autre. Le débit en tokens/s est la seule grandeur comparable :

```python
import httpx, time
t = time.time()
r = httpx.post("http://HOTE:11434/api/chat", json={
    "model": M, "messages": [{"role":"user","content": Q}],
    "stream": False, "options": {"num_predict": 150}}, timeout=900)
d = r.json(); el = time.time()-t
print(round(d.get("eval_count",0)/el, 1), "tok/s")
```

Deux précautions, sans quoi la mesure ne veut rien dire :

- **À froid puis à chaud.** Le premier appel inclut le chargement du modèle
  (plusieurs dizaines de secondes). Mesure deux fois.
- **Sans contention.** Une installation, un téléchargement ou un autre modèle
  résident faussent tout. `ollama ps` montre ce qui occupe la mémoire ;
  `ollama stop <modèle>` libère.

Ordres de grandeur utiles : un modèle de 7–14 milliards de paramètres quantisé
qui tient en VRAM devrait produire plusieurs dizaines de tokens/s sur un GPU
récent. Quelques tokens/s signalent un problème, pas un mauvais choix de modèle.

## Le GPU peut être bridé en affichant 100 %

C'est le diagnostic le moins intuitif et le plus rentable. **Le taux
d'utilisation ne dit pas si le GPU travaille vite** — il dit qu'il est occupé.
Un GPU verrouillé dans son état de repos affiche 100 % d'utilisation tout en
tournant à un dixième de sa fréquence.

Le signal fiable est la **fréquence sous charge**. Lance une génération, puis
échantillonne pendant qu'elle tourne :

```bash
nvidia-smi --query-gpu=pstate,clocks.sm,clocks.max.sm,power.draw,temperature.gpu \
           --format=csv
```

Lecture :

| Observation | Interprétation |
|---|---|
| `clocks.sm` proche de `clocks.max.sm` | GPU sain, cherche ailleurs |
| `clocks.sm` ~10 % du max, `pstate` P8, faible consommation, **température basse** | bridage électrique, pas thermique |
| Fréquence haute, température élevée | bridage thermique — ventilation, poussière |

Un bridage électrique vient d'un budget de puissance contraint : mode économie
d'énergie, chargeur sous-dimensionné ou défectueux, batterie très basse, profil
constructeur. Sur portable, vérifie que la batterie **se charge réellement** :
branché mais `ChargeRate = 0` avec un niveau bas signale une alimentation qui ne
suit pas — et le système brime alors GPU *et* CPU.

```powershell
Get-CimInstance -Namespace root\wmi -ClassName BatteryStatus |
  Select-Object Charging, DischargeRate, ChargeRate
```

Dans ce cas, aucun choix de modèle ne compense : teste le CPU pur
(`"options": {"num_gpu": 0}`) pour le vérifier — s'il est plus lent encore, la
contrainte est globale. Dis-le clairement à l'utilisateur plutôt que de proposer
des optimisations logicielles qui ne changeront rien.

## Est-ce que le modèle tient en VRAM ?

Un modèle plus gros que la VRAM disponible est réparti entre GPU et CPU, ce qui
coûte environ un ordre de grandeur en débit.

```bash
ollama ps    # colonne PROCESSOR : "100% GPU" ou "75%/25% CPU/GPU"
```

Compte la VRAM réellement libre, pas la VRAM totale : un modèle de vision ou une
session précédente peut encore l'occuper. Deux modèles utilisés en alternance
(texte et vision) ne cohabitent pas forcément — le déchargement/rechargement
ajoute une latence normale et transparente.

Vise un modèle dont le poids du fichier laisse une marge sous la VRAM
disponible, contexte compris.

## Quand la VRAM se remplit toute seule

Un symptôme trompeur : les générations sont coupées en cours de route
(`peer closed connection`, erreur 502 côté application, flux incomplet), et
l'agent qui les subit repart en boucle — ce qui ressemble à un problème de
modèle alors que c'est un problème de mémoire.

Compare toujours ce que dit `ollama ps` avec ce que dit la carte :

```bash
ollama ps                                                    # ce qu'Ollama croit charger
nvidia-smi --query-gpu=memory.used,memory.free --format=csv  # ce qui est reellement pris
nvidia-smi --query-compute-apps=pid,process_name --format=csv # qui le retient
```

Un écart franc entre les deux (un seul modèle annoncé, la VRAM pleine) signale
des **processus serveurs orphelins**. Sous Windows notamment, les modèles sont
tenus par des `llama-server.exe` enfants : tuer les processus `ollama*` laisse
ces enfants vivants avec leur allocation. Chaque redémarrage incomplet fuit
alors la valeur d'un modèle entier, et après quelques cycles la carte est pleine
alors que rien ne semble tourner.

```powershell
Get-Process -Name "ollama*","llama-server" | Stop-Process -Force
```

Deux réglages amplifient ce piège, et méritent d'être posés ensemble plutôt
qu'isolément :

- `OLLAMA_KEEP_ALIVE=-1` garde les modèles résidents — confortable, mais un
  modèle par rôle (conversation, utilitaire, embeddings, vision) finit par
  saturer. Unifier les rôles sur un même modèle libère plus que n'importe quel
  réglage.
- `OLLAMA_CONTEXT_LENGTH` multiplie le cache d'attention. Dimensionne-le sur le
  besoin réel — mesure la taille du prompt système et des schémas d'outils — au
  lieu de prendre une valeur large « au cas où » : le surplus se paie
  intégralement en mémoire.

## Modèles à raisonnement : la réponse vide

Un modèle « thinking » consomme d'abord des tokens de raisonnement, puis produit
sa réponse. Deux conséquences déroutantes :

- **Avec un plafond de tokens bas**, tout le budget part dans le raisonnement :
  la réponse revient **vide** avec `finish_reason: length`. Ce n'est pas un bug
  du modèle, c'est un budget trop court. Symptôme classique sur les tâches
  courtes (titre de conversation, résumé) où l'application plafonne les tokens.
- **Sans plafond**, la réponse arrive mais après une longue réflexion —
  plusieurs minutes sur du matériel lent, pour une question triviale.

Le désactiver change tout, mais **l'endpoint compte** : l'API native d'Ollama
honore `"think": false`, l'endpoint compatible OpenAI (`/v1/chat/completions`)
l'ignore. Vérifie sur les deux avant de conclure.

```bash
# natif : respecte think:false, separe "thinking" de "content"
POST /api/chat   {"model": M, "messages": [...], "think": false}
# compatible OpenAI : ignore think, peut renvoyer content vide
POST /v1/chat/completions
```

## Répartir les rôles plutôt qu'un modèle unique

Une application d'assistant appelle son modèle pour des usages très inégaux :
conversation, mais aussi titres de sessions, résumés, classement, extraction.
Faire porter les micro-tâches par un gros modèle à raisonnement est le pire
rapport coût/bénéfice — plusieurs minutes pour nommer une conversation.

Découpe :

| Rôle | Modèle |
|---|---|
| Conversation, recherche | le plus capable qui tienne en VRAM |
| Titres, résumés, tâches de fond | petit modèle rapide, sans raisonnement |
| Vision | modèle vision dédié |

Sur matériel contraint, privilégie pour la conversation un petit modèle **sachant
appeler des outils** plutôt qu'un modèle plus savant mais inutilisable : un
assistant qui agit lentement reste un assistant, un assistant qui n'agit pas
n'en est plus un.

## Rendre compte

Donne les chiffres mesurés, pas des impressions, et distingue ce qui relève du
logiciel de ce qui relève du matériel. Quand la cause est matérielle et
temporaire, propose une configuration adaptée à l'état actuel **et** le moyen de
revenir à la configuration nominale une fois le problème résolu — de préférence
un script qui vérifie d'abord que le matériel est effectivement rétabli, plutôt
qu'une consigne à se rappeler.
