# T10 Bras L298N — integration CAN de banc

Version livree : bras temporise non bloquant + CAN ESA v1.6.
Le code de deploiement/retraction valide sur banc est integre dans stm32_haut.
Il ne remplace pas les fonctions de rotation/elevation des autres equipes.
Cette version ne commande pas le moteur de hauteur au demarrage : son ancien
aller-retour automatique a ete retire pour isoler les essais du bras.

## Installation
1. Sauvegarder le projet actuel. Importer stm32_haut via File > Import >
   Existing Projects into Workspace, ou reporter les fichiers modifies ci-dessous.
2. Conserver la configuration CAN1 deja presente : PD0 RX, PD1 TX, 500 kbit/s.
   PCLK1=42 MHz, prescaler=6, BS1=10 TQ, BS2=3 TQ : 42e6/(6*14)=500000.
3. Le .ioc est actualise pour PB1/PC5/PD2. Les sorties initiales sont a zero.
4. Compiler dans STM32CubeIDE puis programmer avec le 12 V moteur coupe.
5. Au reset, aucun mouvement. En mode CAN le bouton bleu ne lance plus
   les mouvements : il provoque un arret global lorsqu'il n'y a pas de verrou.
   Lorsque l'arret est deja verrouille, un nouvel appui confirme localement
   les conditions du rearmement (apres verification humaine du banc).

Fichiers STM32 ajoutes : bras.h/.c, bras_can.h/.c, bras_can_hal.h/.c.
Fichiers STM32 modifies : Core/Src/main.c, Core/Inc/main.h, stm_haut.ioc.
Le pilote stepper_driver.c/.h est conserve sans changement.
Raspberry Pi : nouveau codec communications/bras_can.py et console test_bras_can.py;
recepteur_can.py dispose du signal bras_etat_recu(seq,resultat,position,defaut)
et de envoyer_commande_bras(sequence, action). La coordination T11/T12 et les
heartbeats de l'application complete restent a integrer : aucun timer global
n'a ete ajoute a l'interface PyQt existante.

## Cablage moteur et bus
- PB1 -> ENA (cavalier ENA retire, utiliser la broche alignee avec IN1/IN2).
- PC5 -> IN1; PD2 -> IN2; masse STM32/L298N/alimentation commune.
- Rouge verin -> OUT1; noir -> OUT2. Alimentation externe 12 V.
- Cavalier regulateur 5V-EN installe, borne +5V du module non raccordee.
- Rappel 10 kohms ENA-GND conseille pour garantir la desactivation au reset.
- PD0/PD1 vont au transceiver CAN du support, PAS directement a CANH/CANL.
- Relier CANH a CANH, CANL a CANL et la reference GND entre equipements.
- Bus termine par 120 ohms a chaque extremite, pas sur chaque noeud.
  Hors tension, environ 60 ohms entre CANH/CANL avec deux terminaisons de 120.
- Le Raspberry Pi a besoin d'une interface CAN operationnelle, nommee can0
  ci-dessous. Le modele exact de cette interface n'est pas fourni.

## Essai Raspberry Pi
Arreter l'autre application de test/coordinatrice avant de lancer cette console :
un seul emetteur de heartbeat RPi sur le bus. La console reste ouverte et emet
HEARTBEAT_RPI toutes les 500 ms, sans demander de mouvement automatiquement.

Si can0 existe deja mais n'est pas configure (adapter le nom d'interface) :

```sh
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000
sudo ip link set can0 up
cd rpi
python3 test_bras_can.py --interface can0 --banc-isole
```

La console utilise uniquement la bibliotheque standard Python sous Linux.
Commandes a saisir une par ligne :
- `etat` : lecture, sans mouvement.
- `deployer` : 2500 ms de sortie par defaut.
- `retracter` : 2500 ms de rentree par defaut.
- `arreter` : interrompre le bras, sans verrou global (BRAS_CMD action 0).
- `stop` : ARRET_RPI, arret global verrouille.
- `rearmer` : demande CAN, exige d'abord la confirmation par le bouton bleu.
- `synchro` : demander les etats moteurs; cette version repond pour le bras.
- `quitter` ou Ctrl+C : emet un arret global avant fermeture.

Pendant les essais, tige libre, mecanisme sans charge, alimentation limitee
comme lors des essais precedents. Ne pas appuyer sur le bouton bleu pour
commander un sens : il sert maintenant a l'arret et a la confirmation locale.

## Trames et resultats
BRAS_CMD 0x120, DLC3 : sequence, action (0/1/2/3), reserve=0.
Le recepteur ignore l'octet reserve meme s'il est non nul, selon la convention v1.6.
BRAS_ETAT 0x220, DLC4 : sequence, resultat, position logique, defaut.
Resultat : 0 refuse, 1 accepte/en cours, 2 termine, 3 interrompu, 4 defaut.
Position : 0 inconnue, 1 retractee estimee, 2 deployee estimee, 3 en mouvement.

Exemple pour sequence 1 et deploiement :
- Emission : 120#010100
- Acceptation : 220#01010300
- Fin temporisee : 220#01020200
Le heartbeat RPi doit continuer pendant le mouvement. La console s'en charge.
Une lecture terminee au repos peut avoir resultat=2 et position=0 : cela termine
la demande de lecture, pas un mouvement ni une prise de reference.
Une lecture en mouvement donne resultat=1. Une synchro utilise sequence=0xFF.
Les etats finaux conservent le numero de la commande initiale, meme si une autre
commande a ete refusee ou si une lecture a eu lieu entre-temps.
Une repetition de la commande active n'allonge pas sa duree; une repetition de
la derniere commande terminee renvoie sa reponse en cache. Ce cache est limite
a la derniere operation, invalide sur arret ou rearmement : ce n'est pas une
historique de toutes les sequences. Ne pas reutiliser une sequence pour une
nouvelle operation tant que cette operation est encore active ou en cache.

## Arrets et rearmement
La perte du heartbeat RPi >=1500 ms verrouille les mouvements. Le retour du
heartbeat ne redemarre et ne rearme rien. Une absence de heartbeat initiale
refuse les mouvements; l'etat pret exige un RPi en etat 1 ou 2.
Les ARRET 0x001..0x004 et les DEFAUT critiques 0x010..0x013 verrouillent aussi.
Un defaut CAN (bus-off, file RX pleine, FIFO en debordement, TX bloquee 500 ms)
provoque un arret local. Les notifications ne peuvent pas etre garanties tant
que le bus est physiquement en panne.
En verrouillage : verifier le banc, restaurer la communication, appuyer une fois
sur le bouton bleu puis envoyer `rearmer`. Reponse 0x051 : seq, 1 accepte, 0;
sinon seq, 0 refuse, motif. La position reste inconnue et rien ne redemarre.
Cette confirmation humaine ne remplace pas la validation des capteurs du futur
mecanisme integre. Les autres equipes doivent mutualiser ce rearmement au niveau
Haut; la presente reponse ne confirme que les conditions locales implementees.

Codes locaux provisoires, le protocole exige leur validation par l'equipe :
- 0x01 : interverrouillage local perdu (issu du pilote bras).
- 0x02 : defaut externe du pilote.
- 0x10 : format/action/sequence conflictuelle.
- 0x11 : autre mouvement du bras en cours.
- 0x12 : conditions de depart/rearmement non satisfaites.
- 0x20 : heartbeat RPi perdu.
- 0x21 : transport CAN defaillant/sature.
- 0x22 : arret global verrouille.
Lors d'un arret global le resultat final peut etre defaut (4) : la position est
invalidee et le mouvement verrouille; BRAS_CMD action0 produit interrompu (3).

## Limites d'integration a conserver visibles
Le hook BrasCAN_ConditionsLocales verifie que le moteur de hauteur existant
ne bouge pas, n'a pas de commande en file et n'est pas en defaut. Il ne sait pas
encore verifier les niveaux, orientations, degagements ou la rotation T09.
Avant l'integration mecanique, remplacer ce hook par l'arbitrage commun et
faire refuser aux modules T08/T09 les mouvements incompatibles avec une
position du bras inconnue ou non retractee. Les courts mouvements verticaux
avec bras deploye doivent etre autorises explicitement selon l'alignement.
Aucune commande CAN elevation/rotation n'est implementee par ce module.
Le bouton ne peut pas rearmer une panne persistante du pilote stepper.

Les deux durees par defaut de 2500 ms sont celles de l'essai utilisateur,
pas une confirmation de position ni une calibration complete du mecanisme.
Seul un rapport cyclique de 100 % est accepte par Bras_Configurer() : pas de
PWM partiel, compte tenu de la reserve du fabricant PA-MC2 sans fin de course
externe. Les ID CAN et les tailles des trames ne changent pas.
Les arrets sont traites dans la boucle principale; aucune fonction d'arret
d'urgence materiel n'est ajoutee. Une boucle bloquee ne peut pas assurer ces
arrets. Appeler BrasCAN_HAL_Update souvent et conserver un arret materiel adapte.
La reserve des files evite de demarrer sans place pour les retours, mais un
bus surcharge/panne ne garantit pas une notification distante en <=500 ms.
La file TX ne remplace pas une garantie d'ACK applicatif. Les essais de latence,
charge du bus et arrets physiques restent a faire sur banc.

## Validation reproductible sur ordinateur
Depuis la racine :

```sh
sh tests/t10/run.sh
```

Tests du coeur C avec HAL simulee : acceptation/fin, refus occupe, lecture pendant
mouvement, doublon, arret, rearmement manuel, heartbeat perdu et retour tardif,
format invalide, octet reserve ignore, defaut transport, saturation et debordement
du compteur de temps. Tests Python du codec. Les fichiers STM32 modifies ont
aussi passe une verification syntaxique contre les vrais en-tetes HAL du projet.
Pas de compilation/link complet ARM ni d'essai physique CAN dans cette session.

## Liste d'essais physiques
1. Reset : aucun moteur ne bouge.
2. `etat` : reponse avec position inconnue, pas de mouvement.
3. `deployer` : acceptation rapide puis fin distincte avec meme sequence.
4. Pendant un deploiement : `etat`, puis `retracter` : lecture sans perte de
   sequence, commande opposee refusee; le premier mouvement finit normalement.
5. `retracter` : acceptation puis fin, sans bloquer les heartbeats.
6. `arreter` pendant un mouvement : moteur coupe et position inconnue.
7. `stop` : verrou; `deployer` refuse; retour de heartbeat seul sans effet.
8. Bouton bleu puis `rearmer` : accepte, aucun redemarrage; nouvelle commande
   explicite necessaire. Sans appui local : rearmement refuse.
9. Pour simuler la perte de heartbeat en conservant le bus physique : suspendre
   le processus console (Ctrl+Z) pendant un mouvement. Le bras doit etre coupe
   au seuil nominal de 1,5 s depuis le dernier heartbeat. Reprendre avec `fg`,
   puis verifier que rien ne redemarre automatiquement.
10. Valider separement avec les equipes l'arbitrage des moteurs et les references
    avant de raccorder toute la mecanique.
