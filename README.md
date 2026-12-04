# audit-repos

Agent d'audit et de maintenance de mes repos GitHub publics, propulsé par Claude Code
(abonnement Pro).

## Deux rôles

- **🔍 L'Auditeur** (workflow `audit.yml`) : le 1er du mois, il lit et analyse chaque repo sans rien modifier, puis écrit les propositions et le récap.
- **🛠️ Le Développeur** (workflow `implement.yml`) : toutes les heures, et dès que je coche une case, il code, ouvre les PR, merge si la CI est verte, surveille, annule si besoin et rédige le bilan.

Ils ne se parlent qu'à travers les issues : l'Auditeur les écrit, le Développeur les traite.

- **🚑 Le Réparateur** (workflow réutilisable `reparateur.yml`) : appelé par le fichier `.github/workflows/alerte.yml` que le Développeur installe et tient à jour dans chaque repo. Dès qu'un workflow échoue sur la branche principale, il le relance. Si l'échec persiste, il annule les merges de PR arrivés depuis le dernier run réussi (un seul en général, plusieurs si des merges rapprochés ont empêché les runs intermédiaires), relance le workflow et me prévient par une issue (donc un e-mail). Si l'annulation ne suffit pas, il rétablit le changement et m'alerte. Il n'annule jamais un commit poussé directement, ni deux fois le même. Après une réparation, les autres workflows en échec sont relancés sur le code réparé. Si la panne n'est pas réglée, ou si la réparation a annulé des changements utiles, il passe la main au Développeur (label `à-développer` sur l'incident) : celui-ci analyse la panne avec Claude et propose une vraie correction, mergée si la CI est verte.

  Pour un incident, le Développeur clone aussi à côté les **dépôts liés** : mes autres dépôts que
  le dépôt en panne utilise (cités dans ses workflows, ses dépendances ou son code). Claude peut
  ainsi lire leur code et reproduire la panne sur les vraies données (un dépôt privé de données est
  placé là où les workflows le mettent, ex. `data/`, en lecture seule ; le token n'est jamais écrit
  dans le clone). Si la correction doit toucher un dépôt lié public, une **PR liée** y est ouverte :
  elle est mergée d'abord (CI verte), puis la CI de la PR principale est relancée avant son merge.
  Si la PR liée n'est pas mergée, la principale ne l'est pas non plus. Jamais `audit-securite`.

## Fonctionnement

```
1er du mois ──► Audit de chaque repo public (hors forks et archivés, nouveaux repos inclus)
                 · sécurité · maintenance · améliorations · opérationnel (fonctionnalités,
                   veille technique, méthodes, marchés)
                       │
        ┌──────────────┴───────────────┐
        ▼                              ▼
 Sécurité (tout) + maintenance  Amélioration + opérationnel
 (sauf changements majeurs)     (et changements majeurs)
        │                              │
   🤖 automatique              ☑️ je coche « Lancer » (+ commentaire facultatif)
        │                              │
        └──────────────┬───────────────┘
                       ▼
     Agent : branche, code + tests ──► PR ──► CI verte ? ──► merge automatique
                                                  │ rouge : 1 tentative de correction,
                                                  │ sinon PR laissée ouverte pour moi
                                                  ▼
                       Surveillance 48 h : si un workflow du repo casse ──► annulation
                                                  ▼
                              🛠️ Bilan détaillé par e-mail
```

## Fiabilité des déclenchements

Les passages planifiés de GitHub sont irréguliers (parfois 2 par jour au lieu de 24). Donc :

- le **Développeur se relance lui-même** quelques minutes après un passage tant qu'il reste du
  travail en cours (PR en attente de CI, tâches en file), dans la limite de 30 relances d'affilée ;
- à chaque passage, il **lance l'audit mensuel** s'il n'a pas démarré (à partir du 1er à 7 h,
  heure de Paris) ou le **relance** s'il est resté inachevé.

## Ce que je reçois par e-mail

- **📋 Récap d'audit** (début de mois) : ce qui sera traité automatiquement et ce qui
  attend ma décision.
- **🛠️ Bilan automatique**, dès que le Développeur n'a plus rien à faire seul (au plus un
  toutes les 12 h) : en tête « ✅ Terminé » et « ⏳ T'attend », puis le détail. Seuls les
  points encore ouverts au moment de l'envoi sont listés comme m'attendant.

## Décider d'une proposition

Chaque proposition d'amélioration ou opérationnelle se termine par :

- [ ] ✅ **Lancer** : l'agent la réalise et merge si la CI est verte
- [ ] ⏸ **Plus tard** : l'issue est mise de côté (fermée) ; l'Auditeur la réexamine au prochain
  audit et la rouvre si elle est toujours pertinente, sinon il la ferme avec une explication
- [ ] ❌ **Refuser** : l'issue est fermée et ne sera plus proposée

Un clic suffit. Pour ajouter des précisions, j'écris un commentaire **avant** de cocher :
l'agent le lit et le fait passer avant la proposition initiale.

Une nouvelle fonctionnalité commence par sa spécification (`docs/specs/`), commitée dans
la même PR que le code. Une piste de marché donne une analyse sourcée en commentaire,
sans code.

## Garde-fous

- **Merge automatique seulement si la CI est verte.** Sans CI dans le repo, la PR reste
  ouverte et l'agent me le signale.
- **Une seule tentative de correction** d'une CI rouge, sans jamais supprimer ni affaiblir
  un test.
- **Réparation automatique** : si un workflow de la branche principale (collecte, newsletter,
  CI…) échoue deux fois de suite, seul le merge qui l'a fait passer au rouge est annulé, puis
  le workflow est relancé (voir 🚑 Le Réparateur).
- **Changements majeurs** hors sécurité (version majeure d'une bibliothèque ou de Python, workflow de
  collecte, format de données) et efforts L/XL : toujours soumis à ma décision.
- **Failles de sécurité** : détails uniquement dans le repo privé `audit-securite`.
- **Dependabot** : mises à jour non majeures mergées si la CI est verte, une par repo et
  par heure. Si la CI d'une PR Dependabot est rouge (ex. `uv.lock` non régénéré), le
  Développeur tente une fois de la corriger avant de la signaler. Les versions majeures restent à ma décision.
- **Hygiène** : aucun fichier généré (`__pycache__`, `*.pyc`, caches, environnements virtuels)
  n'est commité ; ceux déjà présents sont retirés par une PR technique et `.gitignore` est
  complété. Les branches `agent/…` et `dependabot/…` sont supprimées une fois leur PR close
  (mes propres branches ne sont jamais touchées).
- Les tokens GitHub ne sont jamais transmis à Claude. Seules les issues créées par mon
  compte, et mes propres clics, déclenchent l'agent.

## Installation (une seule fois)

Secrets du repo (*Settings → Secrets and variables → Actions*) :

| Secret | Contenu |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | résultat de `claude setup-token` (lié à l'abonnement Pro) |
| `GH_PAT` | token GitHub *fine-grained*, *All repositories* : Contents, Issues, Pull requests, Workflows en lecture/écriture, et **Actions en lecture et écriture** (journaux d'erreur, relance des workflows réparés) |

## Lancer à la main

- *Actions → 🔍 Auditeur → Run workflow* : audit complet (`repos` vide) ou d'un seul
  repo (`repos` = `pricer`, récap marqué « test »).
- *Actions → 🛠️ Développeur → Run workflow* : fait avancer le travail sans attendre l'heure suivante.

## Tests

`python3 tests/test_agent.py` : scénarios hors ligne du Développeur (faux GitHub, sans
Claude). Ils tournent aussi automatiquement à chaque modification de l'automatisation.

## Réglages

`config.json` : catégories et efforts traités automatiquement, durée de surveillance,
intervalle minimal entre deux bilans, Dependabot, repos exclus, modèle. Les consignes de
l'agent sont dans `agent/prompts/`. L'état de l'agent est dans `state/`.
