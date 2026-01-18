# Projet_laravel
Développement d'une plateforme permettant à des entreprises d’analyser automatiquement les avis de leurs clients

# Plateforme d'Analyse d'Avis Clients (IA)

Ce projet est une application web full-stack permettant d'analyser automatiquement le sentiment et les thématiques des avis clients.

## 👥 L'Équipe
- **Membre A** : Lead Backend (CRUD & API)
- **Membre B** : Auth, Dashboard & Tests
- **Membre C** : Service Intelligence Artificielle
- **Membre D** : Frontend Vue 3

## 🛠 Structure du Projet
- `/backend` : API REST Laravel 12
- `/frontend` : Application Vue 3 (Vite)

## 🚀 Installation

### 1. Backend (Laravel)
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
# Configurez votre base de données dans le .env puis :
php artisan migrate
php artisan serve
