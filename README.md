# API 20E – Aide à l'identification

Application Streamlit destinée à l'aide à l'interprétation des réactions API 20E.

## Déploiement sur Streamlit Community Cloud
- Dépôt GitHub public requis pour ce parcours simple.
- Fichier principal : `app.py`
- Dépendances : `requirements.txt`

Dans Streamlit Community Cloud, choisir le dépôt, la branche `main` et le fichier `app.py`.

## Important
- Application publique : toute personne possédant le lien peut l'ouvrir.
- Le code de ce dépôt public est visible par tous.
- Ne saisissez, ne téléversez et ne stockez aucune donnée patient ou information nominative/confidentielle.
- Les résultats sont une aide à l'identification et doivent être vérifiés par le biologiste.
- L'hébergement gratuit peut avoir des limites de ressources, de disponibilité et de persistance des fichiers temporaires.


## Version PWA (application web installable)

Le dossier `docs/` contient une enveloppe PWA installable (manifest, service worker et icônes).
Elle ouvre l'application Streamlit existante dans un cadre intégré. L'application métier reste hébergée sur Streamlit Community Cloud ; une connexion Internet est nécessaire pour l'utiliser. Le mode hors ligne ne permet pas de réaliser les identifications.

### Publication de la PWA avec GitHub Pages
1. Envoyer ce projet sur GitHub en conservant le dossier `docs/`.
2. Dans le dépôt GitHub : **Settings → Pages**.
3. Choisir **Deploy from a branch**, branche `main`, dossier `/docs`, puis **Save**.
4. Attendre l'adresse GitHub Pages affichée par GitHub.
5. Ouvrir cette adresse dans Chrome sur Android, puis menu ⋮ → **Installer l'application** ou **Ajouter à l'écran d'accueil**.

L'URL Streamlit actuellement connue est configurée dans `docs/index.html`. Si l'adresse de l'application change, modifier la constante `app_url` dans ce fichier avant publication.

### Limites et sécurité
- Cette PWA est une enveloppe installable ; elle ne transforme pas Streamlit en application native et ne fournit pas de fonctionnement hors connexion du moteur.
- La lecture automatique des couleurs des 20 cupules n'est pas encore implémentée dans le moteur actuel. La page photo de l'application existante affiche l'image et demande une saisie manuelle.
- Les résultats restent une aide à l'identification et nécessitent validation biologique.
- Ne pas téléverser de données patient identifiantes.
