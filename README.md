# BioSync: Health and Wellness Management Platform

BioSync is a wellness and nutrition application built as a university team project at **ESPRIT** (Software Engineering, 3rd year). It combines a JavaFX desktop application with a web platform and helps users, coaches and administrators follow nutrition, health and certifications in one place.

> **Source code is not published here.** BioSync is a team project owned by the team repository below, and it is still being finalized. This repository documents the project and my contribution.
> Team repository: https://github.com/Mhdyy-h/Project-PI-java-3a

## Features

- **Authentication and role-based access**: user, coach and admin dashboards
- **User management**: create, edit and manage accounts (admin)
- **Nutrition module**: food catalogue, meal logging (add, view, edit meals), nutrition dashboard
- **Coach space**: coach dashboard, follow-up of users and their meals
- **Certification requests**: coaches submit certification requests, admins review them
- **Smart recommendations**: AI-generated nutrition advice (Google Gemini API)
- **Alerts and notifications**: SMS alerts (Twilio API)
- **Health score**: a "chrono score" computed from user data
- **PDF export** of reports

## Tech stack

| Layer | Technologies |
| --- | --- |
| Desktop client | Java, JavaFX 21 (FXML), Maven |
| Web platform | Symfony |
| Database | MySQL (JDBC) |
| Integrations | Google Gemini API, Twilio SMS, iText (PDF) |
| Tools | Git, GitHub |

## Architecture

The desktop app follows an MVC layout: `controller` (JavaFX controllers), `model` (entities), `dao` (database access) and `service` (business logic and external APIs), with FXML views in `resources/view`.

## My contribution

- Developed the application with **Symfony** (web) and **JavaFX** (desktop)
- Built the **meals and foods management** module (food catalogue, meal logging)
- Integrated **smart features and external APIs** (AI recommendations, SMS alerts)
- Worked on **data visualization** and well-being tracking dashboards

## Screenshots

### Desktop application (JavaFX)

**Meal tracking**: meals list with calories, average ChronoScore, filters, PDF export and personalized recommendations.
![Meals](docs/screenshots/desktop-meals.png)

**Nutrition dashboard**: score evolution and daily calories, with macronutrient breakdown per day.
![Nutrition dashboard](docs/screenshots/desktop-nutrition-dashboard-macros.png)

**ChronoScore details**: each meal is scored out of 14 on timing, nutrition, balance, interaction and risk.
![ChronoScore details](docs/screenshots/desktop-chronoscore-details.png)

**Food management with an AI assistant**: CRUD on foods, and an assistant that fills the form automatically from a food name.
![Foods and AI assistant](docs/screenshots/desktop-foods-ai-assistant.png)

**Coach view**: follow-up of the users supervised by a coach.
![Coach view](docs/screenshots/desktop-coach-view.png)

### Web platform (Symfony)

**Admin space**: user supervision with access to each user's meals and nutrition dashboard.
![Web admin](docs/screenshots/web-admin-users.png)

## Team

University project by a team of ESPRIT students. See the team repository linked above for all contributors.
