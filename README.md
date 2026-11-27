<div align="center">

# 🐣 Stork Counters

**Countdowns for the moments that matter: track pregnancies until the due date and kids' ages, with family statistics on a dashboard.**

![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Inertia.js](https://img.shields.io/badge/Inertia.js-1.x-9553E9)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![PHPUnit](https://img.shields.io/badge/tested_with-PHPUnit-3C9CD7)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ What it does

Stork Counters lets a parent create **counters** for:

- 🤰 **Pregnancies**: set a due date, add one or more babies (twins, triplets 👶👶), optionally with gender, and see **how many days are left**.
- 🧒 **Kids**: name, gender and birthday, so you always know their exact age.

On top of that it shows **statistics** with interactive charts:

- 📊 Aggregated overview of all counters
- 📅 Pregnancies by due month
- 🎂 Kids grouped by age

<!-- 📸 Add screenshots here — recruiters love visuals:
<p align="center">
  <img src="docs/screenshots/dashboard.png" width="45%" />
  <img src="docs/screenshots/statistics.png" width="45%" />
</p>
-->

## 🛠 Tech stack

| Layer | Tech |
|---|---|
| Backend | **Laravel 11**, PHP 8.2, Eloquent ORM, Sanctum |
| Frontend | **React 18** via **Inertia.js** (SPA feel, no separate API layer) |
| Styling | Tailwind CSS, Headless UI, Heroicons |
| Charts | Recharts |
| Auth | Laravel Breeze (register, login, email verification, password reset) |
| Tooling | Vite, Ziggy (named routes in JS), Laravel Pint, Debugbar |
| Testing | PHPUnit: unit and feature tests |

## 🏗 Architecture highlights

Some design decisions worth a look:

- **Repository pattern**: `app/Repositories/CounterRepository.php` keeps persistence logic out of the controllers, which stay thin.
- **Transactional writes**: creating a pregnancy writes the `Pregnancy`, its `Counter` and every `Fetus` inside **one DB transaction**, so there are never half-created records.
- **Polymorphic counters**: one `counters` table points to different domain entities (`kid` / `pregnancy`) through `type` + `type_id`, so you can add new counter types without changing the schema.
- **Form Request validation**: `StoreKidCounterRequest` and `StorePregnancyCounterRequest` keep validation declarative and separate from the controllers.
- **Domain logic in models**: e.g. the `days_left` accessor on `Pregnancy`, covered by unit tests with `Carbon::setTestNow()` for deterministic dates.
- **Ownership by user**: every record is scoped to the authenticated parent, with cascade deletes on the foreign keys.

### Data model

```mermaid
erDiagram
    USERS ||--o{ COUNTERS : owns
    USERS ||--o{ KIDS : "is parent of"
    USERS ||--o{ PREGNANCIES : has
    PREGNANCIES ||--|{ FETUSES : contains
    COUNTERS }o--|| KIDS : "type = kid"
    COUNTERS }o--|| PREGNANCIES : "type = pregnancy"

    COUNTERS { string name  string type  bigint type_id }
    KIDS { string name  enum gender  date birthday }
    PREGNANCIES { date termin_date }
    FETUSES { enum gender }
```

## 🚀 Getting started

**Requirements:** PHP 8.2+, Composer, Node 18+ (SQLite by default, no DB server needed)

```bash
# 1. Clone
git clone https://github.com/yottooo/stork-counters.git
cd stork-counters

# 2. Install dependencies
composer install
npm install

# 3. Environment
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate

# 4. Run (two terminals)
php artisan serve   # → http://localhost:8000
npm run dev         # Vite dev server with HMR
```

Open **http://localhost:8000**, register an account, and create your first counter 🎉

## 🧪 Running tests

```bash
php artisan test
```

This covers the auth flows (registration, login, password reset, email verification), profile management and pregnancy date logic.

## 🗺 Roadmap

- [ ] 🐳 Dockerize the app (multi-stage build)
- [ ] ⚙️ CI with GitHub Actions: lint (Pint), tests, build
- [ ] ☁️ Deploy to AWS ECS (Fargate) with infrastructure as code in **Terraform**
- [ ] 📸 Screenshots and a live demo link
- [ ] 🔔 Notifications when a due date is approaching

## 👤 Author

**Yo** · Backend / Full-stack developer (PHP · Laravel · Node · React)
[GitHub @yottooo](https://github.com/yottooo)

## 📄 License

[MIT](https://opensource.org/licenses/MIT)
