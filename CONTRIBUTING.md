# Contribuer à Le Circographe

Le code et la documentation de référence sont dans [core](https://github.com/LeCircographe-asso/core). En cas de doute, `core/docs` fait foi.

## Démarrer

```bash
git clone https://github.com/LeCircographe-asso/core.git
cd core
bundle install
bin/rails db:prepare
bin/dev
```

Prérequis : la version de Ruby indiquée dans `.ruby-version`, SQLite, Foreman.

Avant de coder, lire le [glossaire](https://github.com/LeCircographe-asso/core/blob/dev/docs/glossary.md) et le [modèle de domaine](https://github.com/LeCircographe-asso/core/blob/dev/docs/domain_model.md).

## Branches

| Branche | Rôle |
|---|---|
| `dev` | Intégration. Toutes les PR partent de `dev` et y reviennent |
| `staging` | Préproduction, déployée automatiquement |
| `main` | Production. Jamais de merge ni de push manuel : passer par le workflow `deploy-promote-to-main` (Actions → Run workflow) |

Branches de travail : `<type>/<description-courte>`, par exemple `feat/free-contribution-terms`, `fix/payment-rounding`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/), en anglais :

```
<type>(<scope>): <description>
```

Types : `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci`, `style`, `build`.

## Avant d'ouvrir une PR

```bash
bin/rubocop
bin/brakeman --no-pager
bin/ci_test
```

La CI lance les mêmes vérifications sur chaque PR vers `dev`.

## Règles

- Tests : RSpec uniquement.
- Authentification : native Rails 8, pas Devise.
- Une PR = une modification cohérente : code, migration, tests et doc ensemble.
