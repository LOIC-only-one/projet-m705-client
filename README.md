# Vidéothèque · front-end

Interface web de la vidéothèque (Flask + Jinja) qui consomme les trois API du [back-end](https://github.com/LOIC-only-one/projet-m705-serveur). Les jetons JWT restent dans des cookies `HttpOnly` + `SameSite=Strict` et sont renouvelés automatiquement.

## Pages

| Page | Contenu |
|---|---|
| `/catalogue` | Films disponibles (importés depuis TMDB) |
| `/films/<id>` | Fiche d'un film : exemplaires, emprunt |
| `/videotheque` | Mes exemplaires et mes emprunts |
| `/account` | Profil, mot de passe, suppression du compte |
| `/admin` | Gestion des utilisateurs |
| `/login`, `/register` | Connexion et inscription |

## Configuration

`API_AUTH_URL`, `API_USER_URL`, `API_CATALOG_URL` (par défaut `http://api-<service>:8000`).

## Lancer

Le front se lance avec le reste de la pile depuis le [dépôt serveur](https://github.com/LOIC-only-one/projet-m705-serveur#lancer-en-local) : cloner les deux dépôts côte à côte, puis `docker compose -f compose.test.yml up -d --build` dans `projet-m705-serveur`.

Tests (sans base de données, les API sont simulées) :

```bash
cd front-index && pip install -r requirements.txt pytest && python -m pytest
```

---

Projet réalisé par [Loïc Maurer](https://github.com/LOIC-only-one) et [NTQQQQ](https://github.com/NTQQQQ).
