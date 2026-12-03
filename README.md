# CRADLIA

Veilleuse intelligente qui reconnaît les pleurs de bébé et réagit (lumière, berceuse, bercement doux) sans jamais envoyer l'audio sur le réseau.
Le projet combine de l'Edge AI sur Raspberry Pi 4 pour le son et du TinyML sur Arduino Uno pour l'état du lit.

Projet TinyMLOps, module Robotique et IA, 4e année IA, ESPRIT.

## Équipe AIRIS 4IA1

| Rôle | Nom |
|---|---|
| Cheffe de projet | Sarra Boussaidi |
| Données | Ferdaoues Kachouri |
| Modèle | Fatma Zahra Dorgham |
| Embarqué | Eya Laabidi |
| MLOps | Dina Charfi |
| Simulation et tests | Islem Darghouth |

Encadrant : AMMAR AHMED

## Principe

Deux modèles, un par carte, reliés par un module de décision sur le Pi.

- **Modèle A, Edge AI sur Raspberry Pi 4** : un DS-CNN int8 (LiteRT) classe chaque seconde de son (log-Mel 40 × 49) en PLEURS, VOCALISATION, PAROLE ADULTE ou AUTRE.
- **Modèle B, TinyML sur Arduino Uno** : un MLP 4-16-3 int8 écrit en C classe l'état du lit (CALME, AGITÉ, LIT VIDE) à partir des distances mesurées par un capteur à ultrasons HC-SR04.
- **Fusion** : des pleurs confirmés sur 3 fenêtres avec un lit occupé déclenchent la veilleuse, la berceuse et le bercement. Avec un lit vide, rien ne se passe. Si les pleurs continuent, le parent est notifié. Une parole adulte arrête tout.

L'audio est analysé puis effacé sur place. Seules des statistiques sont publiées en MQTT local.

## Matériel

- Raspberry Pi 4 (Raspberry Pi OS 64 bits, microSD 32 Go, alimentation 5 V / 3 A)
- Arduino Uno REV3, relié au Pi par USB
- Microphone USB ou MEMS I2S INMP441
- Capteur à ultrasons HC-SR04
- Servo SG90 avec bielle sur lit maquette, alimenté séparément en 5 V / 2 A
- LED RGB et 3 résistances de 220 Ω
- Petite enceinte sur la sortie jack du Pi
- Bouton poussoir d'acquittement

## Structure du dépôt

```
docs/     cahier des charges et documents du projet
code/     code du Pi et sketch de l'Uno (à venir)
data/     jeux de données et enregistrements (à venir)
models/   modèles entraînés et exportés (à venir)
```

## Documents

- [Cahier des charges (Word)](docs/CRADLIA_cahier_des_charges.docx)
- [Cahier des charges (PDF)](docs/CRADLIA_cahier_des_charges.pdf)
