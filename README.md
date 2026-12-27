# Jengu_Tech Dispatch — Tableau de bord VTC 🚕

> Dispatch temps réel pour une flotte VTC à Dakar : attribution des courses aux chauffeurs en service, carte interactive et analytics.

## ✨ Fonctionnalités

- 🔐 Authentification (`LoginView`)
- 🧭 **Sidebar** : navigation entre dashboard, courses, chauffeurs, analytics
- 🚕 **Courses** : création (`CourseForm`), liste (`CourseList`), attribution à un chauffeur (`AssignmentModal`)
- 👨‍✈️ **Chauffeurs** : liste des chauffeurs et de leur statut
- 🗺️ **Carte live** des chauffeurs et courses (Leaflet)
- 📊 **Analytics** : statistiques d'activité (`StatsBar`, `AnalyticsView`)
- 🖥️ **Console d'événements** en temps réel
- ⚡ Synchronisation Supabase (`supabaseService.ts`)
- ▲ Configuration Vercel prête pour le déploiement

## 🧱 Stack

React · TypeScript · Vite · Tailwind CSS · Supabase · Leaflet · Motion · Lucide · Express

## 🚀 Installation

```bash
git clone https://github.com/Daoudasamb29/Demdashbordd.git
cd Demdashbordd
npm install
cp .env.example .env   # clés Supabase
npm run dev            # http://localhost:3000
npm run build          # build de production
```

## 📁 Structure

```
src/components/      → Dashboard, Courses, Drivers, LiveMap, Analytics, EventConsole…
src/supabaseClient.ts → client Supabase
src/supabaseService.ts → requêtes et synchronisation temps réel
src/types.ts / initialData.ts → modèles et données initiales
```

## 👤 Auteur

**Papa Daouda Samb** — [Portfolio](https://daoudasamb29.github.io/Portfolio/) · devosamb@gmail.com
