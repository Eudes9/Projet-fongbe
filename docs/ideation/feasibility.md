# Étude de faisabilité tripartite — Gbè

> On identifie ce que le problème impose à toute solution et les options qu'il laisse ouvertes. Le choix entre ces options relève de la phase 2.

## 1. Faisabilité technique

### Ce que le problème impose
- Fonctionner pour des personnes qui ne lisent pas → interaction **vocale** de bout en bout
- Téléphones d'entrée de gamme, connectivité faible ou intermittente
- Environnements bruyants, accents et voix variés
- Langue **tonale** : une erreur de ton change le sens du mot
- Mots empruntés au français dans les échanges

### Dépendances externes
| Dépendance | Rôle | Disponibilité | Risque |
|---|---|---|---|
| Corpus fongbe (~370 h, dont ~106 h validées) | Reconnaissance vocale | Open source — licence à préciser | |
| Synthèse vocale fongbe | Diffusion des messages | _à investiguer_ | |
| Opérateurs télécoms (appels, SMS) | Canal | _à investiguer_ | |
| Messageries (WhatsApp Business…) | Canal | _à investiguer_ | |

### Options ouvertes (à trancher en phase 2)
| Question | Options |
|---|---|
| Canal | Application mobile / messagerie / serveur vocal interactif |
| Traitement | Sur le téléphone (hors ligne) / sur serveur |

### Points de blocage potentiels
- Qualité de la reconnaissance sur des voix et conditions réelles
- Absence ou faiblesse de la synthèse vocale fongbe

## 2. Faisabilité juridique et réglementaire
| Sujet | Analyse | Conséquence / coût |
|---|---|---|
| Données personnelles traitées (voix, contenu des messages) | Base légale : _à définir_ | |
| Données sensibles éventuelles | | |
| RGPD (si traitement depuis l'UE) | | |
| Loi béninoise (Code du numérique, APDP) | Hébergement, déclarations | |
| AI Act | Risque limité probable, obligation de transparence | |
| Consentement de personnes non lettrées | Consentement oral, traçabilité | |
| Droits sur le corpus et services tiers | Licence : _à préciser_ | |

## 3. Viabilité économique
### Coûts principaux (ordres de grandeur, hypothèses explicites)
| Poste | Ordre de grandeur | Hypothèse |
|---|---|---|
| Hébergement et calcul | | |
| Coûts télécoms | | |
| Annotation de nouvelles données | | |
| Accompagnement terrain des organisations | | |
| Conformité (juridique, hébergement local) | | |

### Revenus et financement
| Source | Ordre de grandeur | Hypothèse |
|---|---|---|
| Abonnement organisations (B2B) | | |
| Marchés publics / programmes nationaux (B2G) | | |
| Bailleurs, fondations | | |

## 4. Cohérence des trois axes
_Ex. l'hébergement local imposé par la loi a un coût ; une licence non commerciale exclut la vente directe._

## 5. Hypothèse la plus risquée et plan de traitement
**Hypothèse :** _ex. des acteurs publics ou associatifs financeront une solution complémentaire aux outils souverains, et les utilisateurs adopteront le canal vocal._

**Plan :** entretiens avec décideurs (ASIN, ONG, coopératives) + test « Magicien d'Oz » sans code.
