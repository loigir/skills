# A3 — Registre des loyers Québec

**Spécification d'application — MVP-0**
**Version :** 0.2 (ébauche de travail)
**Date :** 2026-07-08

---

## 1. Positionnement

A3 **n'est pas** une base publique de loyers.

C'est un **système de vérification décisionnel**, légal-borné, privacy-first et
auditable, qui aide un locataire à savoir si son dossier présente un signal de
vérification — sans jamais rendre de verdict juridique ni publier de donnée brute.

**Formule produit :**

> Rent fact ≠ legal signal ≠ public claim ≠ concierge guidance ≠ system decision

```
A3 Decision =
    Trusted Data
  + Explicit Logic
  + Authorized Action
  + Enforced Security
  + Auditable Evidence
```

Chaque maillon est distinct et traçable : une observation de loyer (fact) ne
devient un signal légal que si la logique explicite du DecisionGate le permet;
un signal ne devient une action que si elle est autorisée par le consentement
et le rôle; et tout cela laisse une trace d'audit.

**Décision produit finale :** A3 est construit comme une
**policy-driven rent verification platform**, pas comme une
public searchable rent database.

## 2. Base réglementaire à respecter

Le produit encode ce cadre; il doit être validé par un juriste avant lancement
et versionné dans le PolicyDecisionService (voir §14).

- **Section G du bail (TAL).** Le locateur doit indiquer au nouveau locataire le
  loyer le plus bas payé au cours des 12 mois précédant le bail, ou le loyer
  fixé par le Tribunal.
- **Fixation du loyer du nouveau locataire (art. 1950 C.c.Q.).** Le nouveau
  locataire peut demander au TAL de fixer son loyer s'il paie plus que le
  montant indiqué ou déjà fixé. **Délais :**
  - **10 jours** après la conclusion du bail, si la section G a été remplie;
  - **2 mois** après le début du bail, si l'avis n'a pas été remis;
  - **2 mois** après la découverte d'une **fausse déclaration**.
- **Exemptions (clause F / art. 1955 C.c.Q.).** Immeubles récents (5 ans) et
  cas particuliers : la fixation ne s'applique pas → état `EXEMPTION_RISK`.
- **Fixation 2026.** Le TAL a publié les règles et pourcentages applicables à la
  fixation de loyer en 2026, avec une **nouvelle méthode applicable aux avis
  donnés à compter du 1er janvier 2026**. MVP-0 n'implémente pas le calcul
  (réservé à MVP-1); il référence la méthode à titre informatif seulement.
- **Loi 25 — protection des renseignements personnels dès la conception.**
  Protection de la collecte à la destruction; usage limité à une **finalité
  déterminée**; **destruction ou anonymisation** lorsque la finalité est
  accomplie. Concrètement pour A3 : ÉFVP avant lancement, responsable de la
  protection des renseignements personnels désigné, consentement explicite et
  granulaire (§11, étape 4), politiques de rétention exécutées par des jobs
  (§12), registre d'incidents, hébergement au Canada (idéalement au Québec).

## 3. Utilisateurs

| Rôle | Objectif |
|---|---|
| **Locataire** | Vérifier si son nouveau loyer semble contestable |
| **Ancien locataire** | Soumettre un loyer précédent avec preuve |
| **Concierge A3** | Vérifier, modérer, guider — sans donner d'avis juridique |
| **Admin conformité** | Gérer politiques, rétention, audit, litiges |
| **Public** | Voir uniquement des indicateurs agrégés, jamais un dossier brut |

Le rôle est un intrant du DecisionGate : la même donnée n'a pas la même
visibilité selon qui la consulte (RBAC + visibilité au niveau des champs).

## 4. MVP-0 strict

### Inclus

1. Landing page
2. Intake locataire
3. Consentement explicite
4. Soumission de loyer
5. Upload de preuve
6. Extraction semi-automatique (OCR assisté, validation humaine)
7. DecisionGate
8. Statut de confiance
9. ConciergeCase
10. AuditEvent
11. Tableau admin minimal
12. CoverageExperiment : 100 dossiers / 30 jours

### Exclus MVP-0

- Recherche publique par adresse exacte
- Carte publique des loyers
- Historique complet par logement
- IA juridique autonome
- Publication automatique
- Recommandation TAL définitive
- Scraping massif non autorisé
- Marketplace
- Comptes propriétaires

**Rappel :** en MVP-0, la cible de dossiers publiables publiquement est **0**
(§15). Toute la plomberie de visibilité publique existe (classes, k-anonymat)
mais reste fermée — c'est du future-proofing pour MVP-2/3, pas une fonctionnalité.

## 5. Objets métier

| Objet | Rôle |
|---|---|
| `Submission` | Une session de soumission d'un utilisateur (wizard complété ou non) |
| `EvidencePointer` | Référence chiffrée vers une preuve stockée (jamais la preuve inline) |
| `RentObservation` | Un fait de loyer normalisé (montant, période, logement approximé) |
| `Claim` | Une affirmation dérivée (« la section G semble incohérente ») liée à ses preuves |
| `DecisionGate` | Évaluation policy-driven d'une donnée ou d'un dossier |
| `LegalRiskAssessment` | Évaluation des signaux légaux (délais, exemptions) — jamais un verdict |
| `ConsentRecord` | Consentement explicite : finalité, durée, visibilité, retrait |
| `VisibilityClass` | Classe de visibilité attachée à chaque donnée (§8) |
| `RetentionPolicy` | Règle de conservation/destruction attachée à chaque donnée |
| `AuditEvent` | Événement signé, append-only |
| `ConciergeCase` | Dossier routé vers un humain pour guidance |
| `ModerationCase` | Dossier routé pour vérification/litige (contestation, PII, abus) |
| `CoverageExperiment` | Cadre de mesure du pilote (cohorte, fenêtre, métriques) |

Principes transversaux :

- **Toute donnée porte** une `VisibilityClass`, une `RetentionPolicy` et un
  `ConsentRecord` parent. Une donnée orpheline de l'un des trois est un bug.
- **Rien n'est supprimé silencieusement** : les suppressions passent par
  `delete_scheduled` + job de rétention + `AuditEvent`.
- `Claim` est toujours dérivé et jamais saisi directement : il pointe vers les
  `RentObservation`/`EvidencePointer` qui le soutiennent.

## 6. Workflow principal

```
User starts
    ↓
ConsentRecord            (aucun stockage avant consentement)
    ↓
Submission
    ↓
EvidencePointer          (upload chiffré, scan PII)
    ↓
FeatureExtraction        (OCR semi-auto : loyer, dates, adresse, section G)
    ↓
RentObservation draft
    ↓
DecisionGate
    ↓
Output:
  - NoPublish
  - NeedsReview
  - PrivateGuidance
  - AggregatedSignal
  - ConciergeCase
```

Chaque flèche émet un `AuditEvent`. L'extraction est **semi-automatique** :
l'OCR propose, l'utilisateur ou le concierge confirme; aucun champ extrait ne
devient une `RentObservation` publiable sans confirmation humaine en MVP-0.

## 7. DecisionGate

Chaque donnée passe par une porte de décision.

**Input :**

```
rent_amount
lease_start_date
section_g_amount
address_fragment
evidence_type
consent_scope
user_role
confidence_score
```

**Règles (évaluation ordonnée; la première règle bloquante l'emporte, les
règles de signal s'accumulent) :**

```
IF no consent                          → reject storage           (bloquant)
IF evidence contains unredacted PII    → restricted_admin         (bloquant pour toute autre visibilité)
IF address exact + single observation  → no public display        (bloquant public)
IF k-anonymity < 30                    → suppress public benchmark (bloquant public)
IF confidence < threshold              → needs_review
IF section G absent                    → legal_signal_possible
IF delay expired                       → concierge_guidance_only
```

**Propriétés exigées :**

- **Déterminisme :** mêmes intrants + même `policy_version` ⇒ même sortie.
- **Rejouabilité :** chaque décision stocke `input_hash` + `policy_version`;
  on peut ré-évaluer un dossier après un changement de politique, ce qui crée
  une **nouvelle** décision (les décisions sont immuables).
- **Escalade humaine :** `human_review_required` est une sortie de première
  classe, pas une exception.

**Notes de conception :**

- Le seuil k-anonymat = 30 est volontairement conservateur (les pratiques
  courantes vont de 5 à 10). En MVP-0 il est sans effet (rien n'est public);
  il sera réévalué avec l'ÉFVP avant MVP-2.
- « delay expired » se calcule à partir des règles de l'art. 1950 (§2) : le
  moteur de délais produit des **dates concrètes** par dossier
  (voir `LegalRiskAssessment`), et distingue les trois régimes
  (10 jours / 2 mois / 2 mois post-découverte).

## 8. Classes de visibilité

| Classe | Description |
|---|---|
| `private_user` | Visible au soumissionnaire |
| `restricted_admin` | Visible modération seulement |
| `concierge_only` | Visible au conseiller interne |
| `aggregate_public` | Visible seulement en statistique |
| `no_publish` | Jamais publié |
| `delete_scheduled` | À supprimer selon rétention |

Règles :

- La visibilité s'applique **au niveau du champ**, pas seulement du dossier
  (ex. : adresse exacte `restricted_admin`, fragment d'adresse `private_user`,
  montant agrégé `aggregate_public`).
- Une classe ne peut être **élargie** (vers plus public) que par une décision
  du DecisionGate; elle peut être **restreinte** par n'importe quel humain
  autorisé, immédiatement et sans gate.
- `delete_scheduled` est terminal : seul le job de rétention y touche.

## 9. Sorties utilisateur

**Ne jamais dire :**

> « Vous avez légalement droit à X. »

**Dire :**

> « Selon les informations fournies, votre dossier présente un signal de
> vérification. A3 ne remplace pas un avis juridique ni une décision du TAL. »

**États possibles :**

```
INSUFFICIENT_DATA
SECTION_G_MISSING
SECTION_G_INCONSISTENT
POSSIBLE_RENT_GAP
DELAY_RISK
EXEMPTION_RISK
NEEDS_CONCIERGE_REVIEW
NO_ACTION_SUGGESTED
```

Chaque état est accompagné :

- du **niveau de confiance** des données qui le fondent;
- des **dates de délai concrètes** quand elles s'appliquent (`DELAY_RISK` doit
  afficher la date limite calculée, pas une règle abstraite);
- d'une **prochaine action sécurisée** (compléter le dossier, parler au
  concierge, consulter le TAL ou un comité logement) — jamais « déposez un
  recours »;
- du disclaimer standard, dans un français simple.

Les formulations sont des **gabarits versionnés approuvés par le juriste** —
le concierge choisit et adapte, il ne rédige pas librement les portions légales.

## 10. UI MVP-0

### Pages

```
/               Landing
/verifier       Wizard de vérification
/soumettre      Soumission loyer + preuve
/resultat/:id   Résultat privé
/concierge      Cas à traiter
/admin          Audit + règles + modération
```

### Navigation

- Accueil
- Vérifier mon loyer
- Soumettre une preuve
- Mes dossiers
- Confidentialité
- Admin (rôle requis)

`/resultat/:id` est privé : id non devinable + lien lié à la session/au courriel
vérifié. Aucune page publique n'expose de dossier brut.

## 11. Wizard

**Étape 1 — Logement**

- Ville
- Quartier approximatif
- Adresse partielle
- Type de logement
- Nombre de chambres
- Date de début du bail

**Étape 2 — Loyer**

- Nouveau loyer
- Loyer inscrit à la section G
- Ancien loyer connu (si l'utilisateur le connaît)
- Services inclus / exclus (chauffage, électricité, meublé, stationnement…)

**Étape 3 — Preuve**

- Bail
- Avis section G
- Reçu
- Courriel
- Autre document

**Étape 4 — Consentement**

- Finalité
- Durée de conservation
- Visibilité
- Droit de retrait
- Acceptation explicite (aucune case pré-cochée)

**Étape 5 — Résultat**

- Statut (§9)
- Niveau de confiance
- Risque de délai (avec dates concrètes)
- Prochaine action sécurisée
- Option concierge

**Notes de conception :**

- **Adresse partielle vs exacte.** L'intake demande l'adresse partielle, mais
  une preuve (bail) contient l'adresse exacte. Résolution : l'adresse exacte
  extraite est stockée en `restricted_admin`/`private_user`; le
  `address_fragment` (quartier + type) est dérivé pour tout usage agrégé.
  L'utilisateur n'est jamais obligé de taper son adresse exacte.
- Le consentement (étape 4) est présenté **avant** tout stockage durable; les
  étapes 1–3 vivent en session tant qu'il n'est pas donné, et sont détruites
  en cas d'abandon (métrique d'abandon comptée sans conserver le contenu).
- Le wizard est utilisable sans compte; le courriel n'est demandé que pour
  retrouver « Mes dossiers » et pour l'option concierge.

## 12. Architecture technique

**Frontend**

- Next.js / React
- Interface French-first (anglais plus tard), accessible (WCAG 2.1 AA)
- Validation de formulaires côté client + serveur

**API**

- FastAPI ou Next API (monolithe modulaire en MVP-0)
- Auth (sessions + rôles)
- `PolicyDecisionService` (module central, §14)
- `EvidenceService` (upload chiffré, scan PII, extraction)
- `RentObservationService`
- `ConciergeService`
- `AuditService`

**Data**

- PostgreSQL
- Stockage objet chiffré (région canadienne) pour les preuves
- Journal d'audit append-only
- Vector search : optionnel, plus tard, jamais en MVP-0

**Sécurité**

- RBAC
- Visibilité au niveau des champs
- Chiffrement au repos (et TLS en transit)
- Événements d'audit **signés** (chaînage type hash-chain pour détecter la
  falsification)
- Jobs de rétention (exécutent les `RetentionPolicy` : purge des preuves après
  vérification, destruction/anonymisation en fin de finalité — Loi 25)

## 13. Tables principales

```
users
consent_records
submissions
evidence_pointers
rent_observations
claims
decision_gates
legal_risk_assessments
visibility_classes
retention_policies
audit_events
concierge_cases
moderation_cases
coverage_experiments
```

Contraintes structurantes :

- `rent_observations.consent_record_id` NOT NULL — pas de fait sans consentement.
- `evidence_pointers` ne contient **jamais** le document : uniquement la
  référence de stockage chiffrée, le type, le statut de vérification, les
  champs extraits confirmés et la date de purge prévue.
- `decision_gates` et `audit_events` sont **append-only** (pas d'UPDATE/DELETE
  au niveau applicatif; privilèges DB restreints en conséquence).
- Chaque table de données porte `visibility_class` et `retention_policy_id`
  (dénormalisées pour que les jobs de rétention et le RBAC n'aient pas à
  résoudre des jointures fragiles).

## 14. PolicyDecisionService

Module central. Toute lecture/écriture sensible passe par lui — les autres
services ne prennent pas de décision de visibilité ou de publication.

```ts
type A3Decision =
  | "NO_PUBLISH"
  | "NEEDS_REVIEW"
  | "PRIVATE_GUIDANCE"
  | "AGGREGATE_ONLY"
  | "CONCIERGE_CASE"
  | "DELETE_REQUIRED";
```

Chaque décision stocke :

```
decision_id
input_hash
policy_version
rules_applied
decision_output
confidence_score
visibility_class
retention_policy
human_review_required
created_at
```

Exigences :

- **Politiques versionnées** : les règles (§7) vivent dans une définition
  déclarative versionnée (fichier de politique en revue de code), pas éparpillées
  dans le code applicatif. `policy_version` référence ce fichier.
- **Ré-évaluation** : changement de politique ⇒ possibilité de rejouer les
  dossiers ouverts; les anciennes décisions restent intactes.
- **Testabilité** : suite de cas de politique (goldens) — chaque règle a des
  cas limites testés (délais à J-0/J+1, section G vide vs 0 $, k=29 vs k=30…).

## 15. Métriques MVP-0

| Métrique | Cible |
|---|---|
| Starts | 100 |
| Soumissions complètes | 30+ |
| Preuves valides | 20+ |
| Cas concierge | 10+ |
| Taux d'abandon du wizard | < 60 % |
| Dossiers publiables publiquement | **0 en MVP-0** |
| Incidents de confidentialité | 0 |
| Temps de revue admin | < 10 min / dossier |

Le `CoverageExperiment` (100 dossiers / 30 jours) encadre la mesure : cohorte,
fenêtre, sources de recrutement (comités logement, bouche-à-oreille), et un
journal des frictions du wizard (étape d'abandon, champs incompris).

## 16. Red lines

- Aucun loyer exact public par logement en MVP-0
- Aucun nom de locataire ou de propriétaire public
- Aucun verdict juridique automatique
- Aucun claim sans preuve ou consentement
- Aucun modèle IA qui invente une règle TAL
- Aucun stockage illimité de documents sensibles
- Aucun benchmark public si la cellule est trop petite
- Aucun scraping agressif ou non autorisé

Ces lignes rouges sont encodées comme règles bloquantes du DecisionGate quand
c'est possible, et comme contrôles de revue (checklist de release) sinon.

## 17. Roadmap

**MVP-0 — Verification Core**
Objectif : tester la confiance, la collecte, les gates, la modération.

**MVP-1 — Private Clause G Assistant**
Ajout : génération de rapport privé, calculs (méthode de fixation TAL 2026),
documents exportables (dossier prêt à apporter au TAL ou à un comité logement).

**MVP-2 — Aggregated Observatory**
Ajout : statistiques publiques anonymisées par quartier / type / période
(k-anonymat appliqué, ÉFVP mise à jour).

**MVP-3 — Public Registry Layer**
Ajout **seulement si** cadre légal, privacy review et gouvernance validés.

## 18. Risques et questions ouvertes

| Risque / question | Note |
|---|---|
| **Capacité concierge** | 10+ cas sur 30 jours est gérable; définir dès MVP-0 le script concierge (gabarits juridiques approuvés) et le SLA interne. |
| **Délais courts (10 jours)** | La valeur de `DELAY_RISK` dépend de la vitesse : viser un résultat de wizard immédiat même à confiance basse, raffiné ensuite par le concierge. Un rappel courriel opt-in avant l'échéance est un candidat MVP-1 à fort impact. |
| **Fausse déclaration section G** | Le régime « 2 mois après découverte » exige de dater la découverte — champ explicite du dossier, saisi par l'utilisateur, jamais inféré. |
| **Exemption clause F** | En MVP-0, `EXEMPTION_RISK` peut s'appuyer sur la déclaration de l'utilisateur (année de construction connue?); l'enrichissement via le rôle d'évaluation foncière (données ouvertes) est un candidat MVP-1. |
| **Statut OBNL vs entreprise** | Impacte la confiance des comités logement et le recrutement de la cohorte pilote. À trancher avant le pilote. |
| **Coexistence avec les registres citoyens existants** | A3 est complémentaire (vérification décisionnelle vs base ouverte); éviter toute communication qui laisse croire à une base publique. |
| **Validation juridique** | Gabarits de sortie (§9), règles de délais (§7), position Loi 25 (ÉFVP) : trois livrables juridiques bloquants avant tout utilisateur réel. |
