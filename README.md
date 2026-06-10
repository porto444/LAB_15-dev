LAB 15 - SQLite et gestion simple des etudiants
Application Android Java minimale de gestion des etudiants avec une base SQLite embarquee.

Architecture
projet.fst.ma.app.classes.Etudiant : modele metier.
projet.fst.ma.app.util.MySQLiteHelper : creation et mise a jour de la base SQLite.
projet.fst.ma.app.service.EtudiantService : service CRUD dedie.
projet.fst.ma.app.MainActivity : test Logcat et interface graphique.
Fonctionnalites
Ajouter un etudiant.
Chercher un etudiant par ID.
Supprimer un etudiant par ID.
Lister les etudiants.
Tester automatiquement create/read/update/delete dans Logcat avec le tag LAB15_SQLITE.
Lancer
Ouvrir ce dossier dans Android Studio, puis lancer l'application.

Depuis PowerShell :

.\gradlew.bat assembleDebug
