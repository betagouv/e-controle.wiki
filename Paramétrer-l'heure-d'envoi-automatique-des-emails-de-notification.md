Dans l'admin Django;
A ce jour paramétrer pour un envoie à 8h30 le lendemain, uniquement pour les contrôleurs.

## Periodic task
1. Aller dans l’admin django
2. Periodic tasks
3. Periodic tasks
4. Ajouter periodic tasks
5. Nom : “envoi d’email tous les jours à 8h” (exemple)
6. Dans Task (registered), choisir “reporting…”
7. Dans Crontab cliquer sur “+”
8. Renseigner “Hour:” par “8”
9. Renseigner “Timezone” par “Europe/Paris”
10. Enregistrer
11. Enregistrer
12. Supprimer les periodic task inutiles sauf “celery.backend…” 
  - cocher
  - Action : supprimer
  - Envoyer
  - Oui j’en suis sûre
13. Accueil
14. Profil utilisateurs
15. Choisir un contrôleur
16. Cocher “envoie rapport de fichiers
17. Enregistrer