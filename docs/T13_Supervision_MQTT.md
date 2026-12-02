# T13 — Supervision MQTT, thème néon tropical

## Ce qui est livré

Fenêtre **PyQt6**, pas une page web. Décor vectoriel original bleu nuit / mauve / turquoise avec palmiers et coucher de soleil, sans texte GTA ou Vice City. Les dessins s'adaptent à la fenêtre, sans images ni polices à télécharger. Les petites fenêtres disposent du défilement.

- 14 places E1.1 à E2.7, états et compteurs, transactions, anomalies, statistiques.
- Consultation et ajout de crédit RFID en centimes, identifiants uniques et journal durable côté Pi.
- Transport MQTT Paho 1.6 ou 2.x, connexion non bloquante, reconnexion automatique.
- Équipe 3, broker `10.50.86.13`, port `1883`, sans identifiants.
- Démonstration locale sans réseau et banc MQTT autonome sans CAN/GPIO.
- Raccord optionnel `rpi/main.py --mqtt` aux modèles et comptes existants.

**Limite d'intégration :** le projet fourni ne contient pas le contrôleur global complet ni le raccord ARRET_RPI / REARMEMENT_CMD. En mode intégré, les quatre commandes générales sont désactivées sur le PC et refusées explicitement par le Pi (`NON_RACCORDE`). Aucun état EN_SERVICE n'est inventé; la borne est indiquée INCONNU. Les commandes sont fonctionnelles dans le banc de simulation. T13 n'est donc pas encore une validation complète de la mécanique réelle.

L'état des places réel est celui du modèle logiciel; il n'est pas présenté comme une confirmation par capteur. Les recettes réelles sont affichées « — » : le CSV ne contient pas un journal horodaté suffisant pour les recettes journalières. Dépôts et retraits comptent les confirmations du jour selon l'heure locale du Pi. Les 100 dernières transactions au maximum sont envoyées.

## 1. Essayer le visuel sur Windows

Extraire le ZIP dans un nouveau dossier. Ouvrir un terminal à la racine `Projet_ESA_A2026-main` (celle qui contient `rpi`, `pc_supervision` et `t13`).

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements_t13.txt
.\.venv\Scripts\python.exe pc_supervision\main.py --demo
```

Le compte **123456** contient **12,50 $**. Les ajouts de crédit ne touchent aucun fichier réel. La borne démarre HORS_SERVICE : cliquer « Remettre en service ». L'arrêt verrouille la simulation. La réinitialisation exige la confirmation de l'intervention et revient HORS_SERVICE; elle ne redémarre pas l'opération. Le banc est réinitialisé à chaque lancement.

## 2. Banc MQTT Pi ↔ PC

Ne lancer qu'UN producteur RPi pour l'équipe 3 à la fois : soit le banc, soit le projet intégré. Ne pas lancer les anciens scripts de publication d'état en parallèle.

Sur le Pi, installer les dépendances si nécessaire :

```bash
sudo apt install python3-pyqt6 python3-paho-mqtt
```

Depuis la racine du projet sur le Pi :

```bash
python3 rpi/test_supervision_mqtt.py --broker 10.50.86.13 --equipe 3
```

Sur le PC :

```powershell
.\.venv\Scripts\python.exe pc_supervision\main.py
```

Ce banc publie explicitement `simulation: true`. Il ne pilote pas T10 et n'utilise aucun compte réel. Le broker de classe a été joignable depuis votre Pi, mais pas depuis votre PC au dernier essai : il reste à corriger cet accès réseau avec le labo. Le mode `--demo` fonctionne sans cet accès.

On peut aussi lancer `python3 pc_supervision/main.py` dans le bureau graphique du Pi pour essayer la fenêtre avec le broker, en attendant l'accès du PC. Une session SSH sans affichage graphique ne suffit pas.

## 3. Raccorder aux données du projet

Arrêter le banc précédent. Démarrer normalement l'application existante sur le Pi en ajoutant :

```bash
python3 rpi/main.py --mqtt
```

Pour le parcours simulé déjà présent dans le projet :

```bash
python3 rpi/main.py --simuler-depot --mqtt
```

Sans `--mqtt`, le lancement historique reste disponible. Les variables `MQTT_BROKER`, `MQTT_PORT`, `MQTT_EQUIPE` remplacent les valeurs par défaut. Les commandes générales ne sont pas raccordées même avec `--simuler-depot`; le banc autonome est le mode prévu pour tester leur logique.

La consultation et le crédit en mode intégré utilisent **la même instance GestionComptes que la borne**. Le crédit modifie donc les comptes réels (ou les comptes temporaires du banc RFID avec `--simuler-depot`). Une confirmation est demandée avant le crédit dans la fenêtre.

## Contrat JSON v1 proposé — à faire valider par l'équipe

Préfixe obligatoire : `esa/Equipe_3/`. MQTT 3.1.1, QoS 1, sessions propres, commandes et réponses **non retained**. Une réponse acceptée ne prouve pas la fin d'une opération : l'état publié fait foi.

| Suffixe | Sens | Champs spécifiques |
|---|---|---|
| `etat` | RPi → PC | `etat`, `commandes_disponibles` (liste), `source` |
| `places` | RPi → PC | `places` (objet des 14 états), `source` |
| `transactions` | RPi → PC | `transactions` (liste), `statistiques`, `periode` |
| `anomalies` | RPi → PC | `anomalies` (liste de `{code, message}`); liste vide = aucune signalée |
| `commande` | PC → RPi | `id_commande`, `commande`, `expiration`, éventuellement `intervention_confirmee` |
| `comptes/commande` | PC → RPi | mêmes champs de base, `rfid`, éventuellement `montant_centimes` |
| `commande/reponse` | RPi → PC | `id_commande`, `acceptee`, `code`, `message` |
| `comptes/reponse` | RPi → PC | mêmes champs, `rfid`, `solde_centimes` si succès |

Les instantanés ont `version: 1`, `session` (UUID du processus RPi), `horodatage` (secondes Unix), `simulation` (booléen). États des places : `libre`, `reserve`, `occupe`, `defaut`, `maintenance`, `inconnu`.

Commande exemple (remplacer l'expiration par l'heure Unix courante + 30 s) :

```json
{"id_commande":"uuid-unique", "commande":"AJOUTER_CREDIT", "rfid":123456, "montant_centimes":500, "expiration":1796230000}
```

`id_commande` : texte de 1 à 128 caractères. `rfid` : entier positif ou nul. `montant_centimes` : entier strictement positif, pas un flottant ni un booléen. `expiration` : nombre Unix dans les 120 prochaines secondes; le PC utilise 30 secondes. Les horloges PC/Pi doivent être synchronisées. `intervention_confirmee` doit être exactement `true` pour une réinitialisation.

Codes : `OK`, `NON_RACCORDE`, `JSON_INVALIDE`, `MESSAGE_INVALIDE`, `ID_INVALIDE`, `ID_REUTILISE`, `COMMANDE_INCONNUE`, `COMMANDE_EXPIREE`, `COMMANDE_RETAINED`, `RFID_INVALIDE`, `COMPTE_INCONNU`, `MONTANT_INVALIDE`, `SECURITE_NON_VALIDEE`, `SYSTEME_NON_PRET`, `OPERATION_EN_COURS`, `ARRET_VERROUILLE`, `RESULTAT_INCERTAIN`, `STOCKAGE_INDISPONIBLE`.

Un JSON illisible ou un identifiant invalide reçoit `id_commande: null`, car aucun identifiant valide ne peut être corrélé. Une demande sur un autre topic n'est pas traitée. Les demandes conservées par le broker sont refusées.

### Répétitions, crédit et interruptions

Le journal `rpi/donnees/t13_commandes.sqlite3` (dans le dossier effectif des comptes) enregistre l'intention avant l'effet puis la réponse. Une retransmission identique avec le même ID retourne la réponse enregistrée sans appliquer le crédit deux fois. Réutiliser le même ID pour un autre contenu est refusé. Ne pas supprimer ce journal pendant l'exploitation.

Après une interruption entre intention et réponse, le résultat est incertain : la même demande n'est pas réexécutée automatiquement. Examiner le solde et `operations_comptes.csv` (clé `MQTT:<id_commande>`) avant correction manuelle. Cela protège des doubles crédits malgré les écritures CSV non transactionnelles du module existant. Une absence de réponse après 10 s n'est pas un refus : vérifier le compte avant de créer un nouveau crédit. Le PC ne réessaie jamais automatiquement une commande applicative.

### Connexion et fraîcheur

Les quatre instantanés sont republiés toutes les 2 secondes et à chaque reconnexion du Pi. Le PC se réabonne à la reconnexion et récupère les instantanés sous 2 secondes normalement. Aucun ancien état retained n'est utilisé. Après 8 secondes sans état, les commandes sont désactivées; les places et tableaux périmés sont marqués inconnus. Le solde est effacé à la perte de liaison; utiliser « Consulter » pour le relire après reconnexion.

Les callbacks Paho ne modifient pas directement les modèles ou les widgets : des signaux Qt remettent le traitement dans le thread de l'application. Une perte MQTT ne suspend pas la boucle locale ni les opérations existantes. Ce réseau sans authentification est celui demandé pour le projet; il ne constitue pas une protection contre un autre client de classe qui publierait volontairement dans le même préfixe.

## Raccords restant à faire avec l'équipe

Remplacer `StationnementExistant.commander()` et sa publication d'état par le contrôleur global validé. Il devra bloquer les nouvelles transactions hors service, annuler les réservations non confirmées, attendre la fin d'une transaction confirmée (incluant le retrait manuel), envoyer ARRET_RPI et valider les retours avant toute réussite. REINITIALISER devra vérifier défauts, intervention, rétraction sûre, références verticale/angulaire, puis REARMEMENT_CMD; aucune reprise automatique. Les identifiants et octets CAN ne sont pas inventés dans cette livraison.

## Vérifications reproductibles

```bash
python3 -m unittest discover -s tests/t13 -v
sh tests/t10/run.sh
```

Sous Linux sans écran : `QT_QPA_PLATFORM=offscreen`. Le test réseau optionnel décrit dans `tests/t13/integration_mqtt.py` utilise un broker local de test, jamais celui de la classe.

Documentation Paho consultée : https://eclipse.dev/paho/files/paho.mqtt.python/html/client.html
