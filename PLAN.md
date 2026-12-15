# Book Management System — Project Plan

## Task Distribution Plan

| Member name | Role | Assigned tasks / features | Branch name(s) | Target date |
| :--- | :--- | :--- | :--- | :--- |
| Baculinao, Mark Joseph | Frontend / UI Developer | Build forms, tables, layout, CSS, and client-side form validation for books and categories | `feature/frontend` | Dec 21, 2026 |
| Bajamonde, Christian | DevOps / Docker Engineer | Set up `Dockerfile`, `docker-compose.yml`, and `.env.example`, and verify the app runs with one command | `feature/docker-setup` | Dec 20, 2026 |
| Balagot, Jovic David | Backend Developer(s) | Implement PHP logic to add, list, search, edit, and delete books and categories | `feature/backend-api` | Dec 22, 2026 |
| Balancio, Juan Paolo | Database Engineer | Design tables, write `database/init.sql` with sample seed data, and set up the `config/db.php` connection | `feature/database` | Dec 20, 2026 |
| Balbero, Lee Raffy Angelo | Project Lead / Repo Maintainer, QA / Documentation | Create the repo, add collaborators, set branch protection, review and merge PRs, and keep the Projects board updated; test each feature, file bug Issues, and write the `README` (setup steps, screenshots, member list) | `feature/qa-docs` | Dec 23, 2026 |

## Team Agreements

* **Branch naming:** `feature/<short-name>`, `fix/<short-name>` (example: `feature/add-book`)
* **Commit message format:** short verb-first message (example: `Add search by author on book list`)
* **Review rule:** every Pull Request needs at least **1 approval from another member** before merging
* **Branch protection:** No one pushes directly to `main`

## Reviewer

feature/frontend (Mark Joseph Baculinao) → Lee Raffy Angelo Balbero
feature/docker-setup (Christian Bajamonde) → Lee Raffy Angelo Balbero
feature/backend-api (Jovic David Balagot) → Lee Raffy Angelo Balbero
feature/database (Juan Paolo Balancio) → Lee Raffy Angelo Balbero
feature/qa-docs (Lee Raffy Angelo Balbero) → Christian Bajamonde