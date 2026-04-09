# tp10
<img width="1461" height="637" alt="0" src="https://github.com/user-attachments/assets/72f14eab-f767-4298-bd0e-d8b0dc2c7f92" />
<img width="1477" height="433" alt="1" src="https://github.com/user-attachments/assets/547def83-acb7-41aa-b8fd-c448b6375bfb" />
<img width="977" height="452" alt="2" src="https://github.com/user-attachments/assets/8c9f45f4-3adb-40f8-8799-c6e429549ce1" />
<img width="848" height="82" alt="3" src="https://github.com/user-attachments/assets/506ac30b-c6b6-4b97-b1a1-b0da29dc4578" />
<img width="771" height="68" alt="4" src="https://github.com/user-attachments/assets/c7811a74-fc73-4320-8490-680be933eff9" />

Conclusion finale
Après analyse de l’ensemble des logs et captures, voici l’état final de votre environnement :

✅ Ce qui fonctionne correctement
Composant	Statut
MobSF	✅ Lancé sur WSL, accessible sur http://127.0.0.1:8000
Émulateur Android	✅ Opérationnel, rooté, accessible via ADB (emulator-5554)
ADB	✅ Communication Windows ↔ Émulateur établie
Frida (Windows)	✅ Installé (v17.9.1) et commandes accessibles
frida-server (Android)	✅ Présent dans /data/local/tmp/
UnCrackable-Level3.apk	✅ Installé sur l’émulateur (owasp.mstg.uncrackable3)
Scripts JS	✅ hello.js et hello_native.js présents dans Downloads
