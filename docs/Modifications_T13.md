# Modifications T13

## Fichiers existants modifiés

- `rpi/main.py` : démarrage optionnel avec --mqtt, chemins du paquet partagé.
- `rpi/modules/gestion_transactions.py` : méthode de lecture lister_transactions().

Aucun fichier source existant supprimé. Code STM32 (dont T10), comptes CSV et transactions CSV inchangés par rapport au ZIP fourni.

## Fichiers ajoutés

- `DEMARRER_T13.md`
- `docs/Apercu_T13.png`
- `docs/T13_Supervision_MQTT.md`
- `pc_supervision/Lancer_DEMO.bat`
- `pc_supervision/main.py`
- `pc_supervision/visuel.py`
- `requirements_t13.txt`
- `rpi/modules/supervision_mqtt.py`
- `rpi/test_supervision_mqtt.py`
- `t13/__init__.py`
- `t13/serveur.py`
- `t13/service.py`
- `t13/transport.py`
- `tests/t13/integration_mqtt.py`
- `tests/t13/test_fenetre.py`
- `tests/t13/test_raccord.py`
- `tests/t13/test_service.py`

## Validation effectuée

- 12 tests T13 (protocole, fenêtre Qt hors écran, persistance, raccord aux comptes dans un dossier temporaire).
- Broker MQTT local réel : connexion, publication, isolation équipe 2/3, crédit retransmis et reconnexion après interruption du broker.
- Tests T10 C et 3 tests du codec Python : réussis.
- Scripts existants d'intégration RFID et de paiement : réussis.
- Capture réelle du rendu PyQt6 vérifiée.

Pas de test sur le broker du cégep depuis cet environnement, sur le Pi physique ou sur la mécanique. Le thème est validé sous Qt/Linux; la police et les dimensions peuvent légèrement varier sur Windows. Le code supporte Paho 1.6 et 2.x; le test réseau a été exécuté avec Paho 2.2.
