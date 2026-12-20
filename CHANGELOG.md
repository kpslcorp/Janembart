# Janembart — Journal des versions

## 3.3 — 18/12/2026

**Mise à jour de sécurité importante : la mise à jour est fortement recommandée pour toutes les installations.**

- Renforcement général de la sécurité : formulaires publics, espace pro, réinitialisation du mot de passe, back-office, paiement.
- Meilleure protection des sessions et des cookies.
- Protection contre les tentatives de connexion répétées.
- Purge automatique du cache une fois par jour.
- Fichiers de log et de sauvegarde inaccessibles depuis le web.
- Corrections de plusieurs avertissements PHP 8.

### Mettre à jour une installation existante

1. Faire une sauvegarde du site et de la base de données.
2. Uploader tous les fichiers **sauf** :
   - `config.php` (absent du dépôt, propre à chaque installation) ;
   - `install.php` et `setup_process.php` (inutiles sur un annuaire déjà installé) ;
   - `.htaccess` à la racine, si tu l'as personnalisé. Dans ce cas, recopie seulement le bloc `FilesMatch` du haut du nouveau fichier dans le tien.
3. Si ton thème est personnalisé, reporte les modifications des fichiers de `bs-templates/defaut/` dans ton thème.
4. Vider le cache depuis le back-office.
5. Changer le mot de passe administrateur.
