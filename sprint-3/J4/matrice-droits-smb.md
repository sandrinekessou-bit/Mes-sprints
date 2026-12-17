# Matrice des droits NTFS et partage - Sonagri

Règle appliquée : partage large (Contrôle total pour Tout le monde), NTFS fin par groupe. Les droits ne sont gérés qu'à un seul endroit.

| Partage | Chemin | Groupe | Droit NTFS | Partage SMB | Testé le / résultat |
|---|---|---|---|---|---|
| Public$ | C:\Partages\Public | Utilisateurs du domaine | Lecture | Contrôle total | Non testé |
| Compta$ | C:\Partages\Compta | GS_Comptabilite | Modifier | Contrôle total | Non testé |
| Qualite$ | C:\Partages\Qualite | GS_Qualite | Modifier | Contrôle total | 2026-12-18 : m.akpovi (membre) écrit un fichier = OK ; k.salifou (hors groupe) = Access is denied |
| Direction$ | C:\Partages\Direction | GS_Direction | Modifier | Contrôle total | Non testé |

Notes :
- Héritage rompu sur les 4 dossiers (sinon les droits par défaut de C:\ donneraient accès à tous les utilisateurs).
- SYSTEM et Administrators gardent le Contrôle total (sinon même l'administrateur serait bloqué) : ils apparaissent donc dans l'audit.
