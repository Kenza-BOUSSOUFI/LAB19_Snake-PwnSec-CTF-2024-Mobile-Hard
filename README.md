# LAB19_Snake-PwnSec-CTF-2024-Mobile-Hard

# Patch Smali pour bypasser les détections (Root / Emulator / Frida)

# 1. Décompilation

<img width="945" height="305" alt="image" src="https://github.com/user-attachments/assets/8a85c0d9-0312-4946-91f3-d182ca819f5a" />

# 2. Pour bypasser, On va :

Remplacer la condition par un goto qui saute directement à la partie "safe".

Forcer le retour de la fonction de détection à 0 (false) en modifiant la valeur de retour (const/4 v0, 0x0 suivi de return v0).

Méthode initial:

<img width="945" height="542" alt="image" src="https://github.com/user-attachments/assets/364dc08b-d035-4b72-83de-cec0629c1672" />

Remplacée par:

<img width="945" height="269" alt="image" src="https://github.com/user-attachments/assets/567885cd-fe69-4864-8b02-6c49362f6737" />

# 3. Recompilation

<img width="945" height="210" alt="image" src="https://github.com/user-attachments/assets/8a7938b7-cd9b-4fa6-9cd8-54e2aaffda64" />

# 4. Signature de l'APK (nécessaire pour l'installation)

<img width="945" height="338" alt="image" src="https://github.com/user-attachments/assets/da54e4da-9164-45a9-9a18-e5170c1d8120" />

<img width="945" height="86" alt="image" src="https://github.com/user-attachments/assets/e35c59f8-68eb-439c-9fe5-2c45af4aa6d5" />

# 5. Installe la version patchée :

<img width="945" height="222" alt="image" src="https://github.com/user-attachments/assets/f49b4c1f-a297-4c91-9fa7-4c5ef719011b" />

# 6. Création du dossier et le fichier sur le stockage externe de l’appareil :

par la commande: adb shell mkdir -p /sdcard/Snake avec le payload suivant: !!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaaake"]

# 7. Transfère le fichier sur l’appareil :

<img width="945" height="53" alt="image" src="https://github.com/user-attachments/assets/ca7c422e-7446-4de1-a057-58f746ce652e" />

# 8. Démarre MainActivity en passant l’extra Intent requis :

<img width="1067" height="76" alt="image" src="https://github.com/user-attachments/assets/75dd45bc-53e4-440c-a7dd-9b66eda901fb" />

<img width="501" height="939" alt="image" src="https://github.com/user-attachments/assets/296b4574-eb8d-4617-a77b-df10f462c844" />

# 9.  Récupération du flag via logcat:

<img width="1081" height="578" alt="image" src="https://github.com/user-attachments/assets/f9e460bb-8a95-42bd-93b4-3569aa4ab8b1" />


Flag > PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}






