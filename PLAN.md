# Plan: WhatsApp Web Wrapper avec Wails3

## ⏱️ Estimation de temps (sans AI)
**Ingénieur expérimenté (4 ans) débutant en Go**: ~20-30 heures
- Setup/structures Go: 2-3h
- Intégration WebView WhatsApp Web: 2-3h
- Notifications OS (Windows): 3-4h
- Système de tray menu: 2-3h
- Système de gestion des médias: 4-5h (le plus complexe)
- Système de cookies/persistance: 2-3h
- Tests & debugging: 3-5h

---

## 📁 Arborescence du projet final

```
Gotsapp/
├── go.mod / go.sum
├── main.go
├── Taskfile.yml
├── README.md
│
├── backend/
│   ├── app.go                 # Struct principale de l'app Wails
│   ├── services/
│   │   ├── notification/
│   │   │   ├── notifications.go      # Service notifications (interface générique)
│   │   │   └── toaster_windows.go    # Implémentation Windows Toast
│   │   ├── storage/
│   │   │   ├── cookie_manager.go     # Sauvegarde/restauration cookies JSON
│   │   │   ├── media_manager.go      # Téléchargement & stockage médias
│   │   │   └── paths.go              # Chemins utilisateur standardisés
│   │   ├── system/
│   │   │   ├── tray.go               # Menu système/tray (systray)
│   │   │   ├── events.go             # Émission d'événements vers frontend
│   │   │   └── app_state.go          # État global (visible/hidden)
│   │   └── whatsapp/
│   │       └── web_bridge.go         # Futur: pont Go<->JS avancé
│   ├── utils/
│   │   ├── logger.go
│   │   └── constants.go
│   └── config/
│       └── config.go
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── public/
│   │   └── style.css
│   └── src/
│       ├── main.ts
│       ├── vite-env.d.ts
│       ├── components/
│       │   ├── MediaSaver.ts         # Intercepte & sauvegarde médias
│       │   └── CookieHandler.ts      # Gère transmission cookies
│       ├── services/
│       │   ├── api.ts                # Wails runtime API (notifications, storage)
│       │   └── whatsapp.ts           # Logique WhatsApp Web spécifique
│       └── utils/
│           └── logger.ts
│
└── build/
    ├── windows/
    │   └── (NSIS, manifest, config)
    └── (darwin, linux, android, ios - inchangés pour cette phase)
```

---

## 🔄 Phases de développement

### **Phase 1: Structure Go & Services de base** (2-3h)
**Objectif**: Infrastructure complète et bindings Wails

1. Mettre à jour `go.mod`: remplacer "changeme" par "github.com/votreusername/gotsapp"
2. Créer structure `backend/services/*/` (packages vides)
3. Implémenter `backend/services/storage/paths.go`:
   - `GetAppDataPath()` → `%APPDATA%/Gotsapp/`
   - `GetMediaPath()` → `Documents/Gotsapp/Media/`
   - `GetCookiePath()` → `AppData/Gotsapp/cookies.json`
4. Créer `backend/app.go` avec struct centralisée
5. Mettre à jour `main.go` pour lier App à Wails et initialiser services
6. Supprimer `greetservice.go`

**Dépendance**: Aucune (Phase 1 bloquante, les autres peuvent commencer après)

---

### **Phase 2: Notifications OS (Windows)** (3-4h)
**Objectif**: Toast Notifications natif Windows

1. Ajouter `github.com/go-toast/toast` à `go.mod`
2. Implémenter `backend/services/notification/toaster_windows.go`:
   - `SendNotification(title, message string) error`
   - Utiliser le package toast pour Windows 10/11
3. Implémenter `backend/services/notification/notifications.go`:
   - Interface générique (prép. cross-plateforme)
   - Wrapper Windows
4. Exposer dans `App`: méthode publique `SendNotification(title, message string) error`
5. Tester: `wails3 dev` → appeler depuis console JS

**Dépendance**: Phase 1

---

### **Phase 3: Gestion des cookies** (2-3h)
**Objectif**: Persister cookies entre sessions

1. Implémenter `backend/services/storage/cookie_manager.go`:
   - `SaveCookies(data []byte) error` → JSON dans `cookies.json`
   - `LoadCookies() ([]byte, error)` → récupérer à startup
2. Exposer dans `App`: `SaveCookies(cookies string) error` et `LoadCookies() string`
3. Frontend `src/services/CookieHandler.ts`:
   - Au startup: appeler `LoadCookies()` → injecter dans le navigateur
   - Avant fermeture: sauvegarder via `SaveCookies()`
4. Intégrer dans `src/main.ts`: orchestrer l'ordre d'appel

**Dépendance**: Phase 1

---

### **Phase 4: Système de médias** (4-5h) ⚠️ COMPLEXE
**Objectif**: Intercepter & télécharger automatiquement les médias

1. Implémenter `backend/services/storage/media_manager.go`:
   - `SaveMedia(filename string, data []byte) error`
   - Créer répertoires automatiquement
   - Organiser par date: `Media/2026-05-22/image.jpg`
2. Frontend `src/components/MediaSaver.ts`:
   - MutationObserver sur le DOM WhatsApp
   - Détecter téléchargements (blobs, images, vidéos)
   - Intercepter `fetch()` pour les requêtes média
   - Base64-encoder et envoyer au Go via `SaveMedia()`
3. Cas 2: Intercepter XHR/Fetch globalement pour capturer tous les média en transit
4. Intégrer dans `src/main.ts`
5. Tester avec un vrai compte WhatsApp Web

**Pièges**: Possible CORS/restriction WhatsApp → solution fallback

**Dépendance**: Phase 1

---

### **Phase 5: Tray Menu & Contrôles système** (2-3h)
**Objectif**: Menu système, toggle visibilité, optimisation

1. Ajouter `github.com/getlantern/systray` à `go.mod`
2. Implémenter `backend/services/system/tray.go`:
   - Menu: "Afficher/Masquer", "Quitter", "À propos"
   - Clic icône tray = toggle visibilité
3. Implémenter `backend/services/system/app_state.go`:
   - Tracker état (visible/hidden)
   - Émettre événements
4. Exposer dans `App`: `ShowWindow()`, `HideWindow()`, `ToggleWindow()`
5. Configurer `main.go`:
   - Fermeture fenêtre → masquer au lieu de quitter
   - Quitter depuis menu tray

**Dépendance**: Phase 1

---

### **Phase 6: Badge notification (taskbar)** (1-2h)
**Objectif**: Pastille de notification sur l'icône taskbar

1. Frontend émet événement: `unread-count-changed` (quand WhatsApp met à jour)
2. Backend écoute et met à jour badge Windows (intégration systray)
3. Optionnel: utiliser Windows API directement pour le badge

**Dépendance**: Phase 1 + Phase 5

---

### **Phase 7: Intégration WhatsApp Web** (2-3h)
**Objectif**: Charger WhatsApp Web dans la WebView

1. `frontend/index.html`:
   ```html
   <iframe id="whatsapp" src="https://web.whatsapp.com"></iframe>
   ```
2. Configurer Wails3 dans `main.go`:
   - Désactiver DevTools en production
   - User agent optimisé
   - Précharger les scripts de service (cookies, médias)
3. Hooker tous les services (phases 2-6) avant le chargement WhatsApp

**Dépendance**: Phases 1-6

---

### **Phase 8: Tests, optimisations & packaging** (3-5h)
**Objectif**: QA et build production

1. **Tests manuels**:
   - Notifications en arrière-plan ✓
   - Persistance cookies (fermer/rouvrir) ✓
   - Téléchargement médias ✓
   - Tray menu ✓
   - Badge notification ✓
2. **Optimisations**:
   - Vérifier fuites mémoire (goroutines)
   - Limiter CPU
   - Compresser frontend
3. **Packaging**:
   - Build production: `wails3 build -prod`
   - NSIS installer (déjà configuré)
4. **Documentation**: README, troubleshooting, FAQs

**Dépendance**: Phases 1-7

---

## 🎯 Patterns & architecture clé

### Pattern 1: Exposer services Go au frontend
```go
// backend/app.go
type App struct {
    NotificationService *notification.Service
    StorageService      *storage.Service
}

func (a *App) SendNotification(title, message string) error {
    return a.NotificationService.Send(title, message)
}

// main.go
app := application.New(application.Options{
    Services: []application.Service{
        application.NewService(&App{}),
    },
})
```

### Pattern 2: Transfert de données (blobs → base64)
```typescript
// frontend
const base64 = await blobToBase64(mediaBlob);
await Go.backend.App.SaveMedia("image.jpg", base64);

// backend
func (a *App) SaveMedia(filename, data string) error {
    decoded, _ := base64.StdEncoding.DecodeString(data)
    return a.StorageService.Save(filename, decoded)
}
```

### Pattern 3: Événements bidirectionnels
```go
// backend
application.EventsEmit("unread-changed", 42)

// frontend
window.addEventListener("wails:unread-changed", (e) => {
    console.log(e.detail) // 42
})
```

---

## 📋 Checklist par fichier

**À modifier**:
- [ ] `go.mod` — module name
- [ ] `main.go` — initialisation services + Wails config
- [ ] `frontend/index.html` — iframe WhatsApp
- [ ] `frontend/src/main.ts` — orchestration

**À créer** (~15 fichiers):
- [ ] `backend/app.go`
- [ ] `backend/services/notification/notifications.go`
- [ ] `backend/services/notification/toaster_windows.go`
- [ ] `backend/services/storage/paths.go`
- [ ] `backend/services/storage/cookie_manager.go`
- [ ] `backend/services/storage/media_manager.go`
- [ ] `backend/services/system/tray.go`
- [ ] `backend/services/system/events.go`
- [ ] `backend/services/system/app_state.go`
- [ ] `backend/config/config.go`
- [ ] `backend/utils/logger.go`
- [ ] `backend/utils/constants.go`
- [ ] `frontend/src/components/MediaSaver.ts`
- [ ] `frontend/src/components/CookieHandler.ts`
- [ ] `frontend/src/services/api.ts`
- [ ] `frontend/src/services/whatsapp.ts`

---

## ⚠️ Points critiques

1. **Ordre strict**: Phase 1 bloquante; Phases 2-6 parallélisables; Phase 7 après services; Phase 8 finale
2. **Dépendances Go**: `go-toast/toast`, `getlantern/systray` (test d'installation)
3. **Pièges Go débutant**:
   - Goroutines non fermées → leak mémoire
   - Pas de gestion erreurs → crash silencieux
   - Chemins hardcodés → utiliser `filepath` et `os.UserHomeDir()`
   - Race conditions sur fichiers (cookies/médias) → `sync.Mutex` si besoin
4. **CORS/Restrictions**: WhatsApp peut bloquer l'accès au DOM → plan B: intercepter network au niveau app

---

## ✅ Validation

**À chaque phase**:
- `go mod tidy` OK
- `wails3 dev` lance sans panic
- Pas de warnings compilation
- Binding JS visible: `window.go.backend.App.*`

**Validation finale**:
- [ ] Notifications OS fonctionnelles
- [ ] Cookies sauvegardés ✓ restart ✓
- [ ] Médias dans `Documents/Gotsapp/Media/` ✓
- [ ] Tray menu opérationnel
- [ ] Pas de leak mémoire (30min utilisation)
- [ ] Build .exe < 100MB
