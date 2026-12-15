# Book Management System

A PHP and MySQL web application for managing books and categories (add, list, search, edit, and delete), containerized with Docker.

## Team Members

| Member name | Role | Branch |
| :--- | :--- | :--- |
| Baculinao, Mark Joseph | Frontend / UI Developer | `feature/frontend` |
| Bajamonde, Christian | DevOps / Docker Engineer | `feature/docker-setup` |
| Balagot, Jovic David | Backend Developer(s) | `feature/backend-api` |
| Balancio, Juan Paolo | Database Engineer | `feature/database` |
| Balbero, Lee Raffy Angelo | Project Lead / Repo Maintainer, QA / Documentation | `feature/qa-docs` |

## Project Structure

```text
book-management/
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── .gitignore
├── PLAN.md
├── README.md
├── database/
│   └── init.sql
└── src/
    ├── config/
    │   └── db.php
    ├── books/
    ├── categories/
    ├── assets/
    │   ├── css/
    │   └── js/
    └── index.php
