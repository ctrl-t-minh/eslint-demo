# ESLint Demo — Vue 3 + TypeScript

Begleit-Demo zur Präsentation (Folie 6).

## Setup

```bash
cd demo
npm install
```

## Demo-Ablauf (passend zur Folie)

### 1. Fehler im Editor
`src/components/Counter.vue` in VS Code öffnen (mit ESLint-Extension installiert).
Rote/gelbe Unterstreichungen sind direkt sichtbar:
- `:key` fehlt im `v-for`
- `name` wird nicht verwendet
- `fetch(...)` ist ein Floating Promise
- `==` statt `===`

### 2. Terminal-Lauf
```bash
npm run lint
```
ESLint gibt alle Probleme mit Datei, Zeile, Schweregrad und Regel-Namen aus —
genau wie auf der Folie.

### 3. Regel im Detail
Beispiele zum Erklären:
- **`vue/require-v-for-key`** — Vue braucht stabile Keys, um Listen effizient zu aktualisieren.
- **`@typescript-eslint/no-floating-promises`** — Ein Promise ohne `await` / `.then` kann zu unbehandelten Fehlern führen.

### 4. Auto-Fix
```bash
npm run lint:fix
```
Behebt automatisch fixbare Probleme. Manche bleiben übrig (z. B. der fehlende `:key`)
und müssen manuell gelöst werden — guter Lehrmoment.

### 5. Config anpassen
In `eslint.config.js` z. B. die Zeile
```js
'@typescript-eslint/no-floating-promises': 'error',
```
auf `'warn'` ändern und erneut `npm run lint` laufen lassen — der Schweregrad ändert sich live.

## Hinweis zum Live-Lauf

Optional `npm run dev` parallel laufen lassen, damit man die App im Browser sehen kann,
während ESLint die Probleme meldet.
