L'installation de Tailwind CSS dans un projet React avec Vite est devenue beaucoup plus simple avec la sortie de **Tailwind CSS v4**, qui s'intègre désormais directement comme un plugin Vite.

Voici les étapes à suivre pour une installation propre en 2026 :

### 1. Créer le projet (si ce n'est pas déjà fait)
Ouvrez votre terminal et lancez la création de votre projet :
```bash
npm create vite@latest mon-projet -- --template react
cd mon-projet
npm install
```

### 2. Installer Tailwind CSS
Installez Tailwind et son plugin dédié pour Vite :
```bash
npm install tailwindcss @tailwindcss/vite
```

### 3. Configurer le plugin dans Vite
Ouvrez le fichier `vite.config.js` (ou `.ts`) à la racine de votre projet et ajoutez le plugin Tailwind :

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
})
```

### 4. Importer Tailwind dans votre CSS
Allez dans votre fichier CSS principal (généralement `src/index.css`) et remplacez tout son contenu par cette unique ligne :

```css
@import "tailwindcss";
```

> **Note :** Avec la version 4, vous n'avez plus besoin de créer un fichier `tailwind.config.js` pour les projets standards. Tailwind détecte automatiquement vos fichiers source.

### 5. Vérifier que cela fonctionne
Modifiez votre fichier `App.jsx` pour tester une classe Tailwind :

```jsx
function App() {
  return (
    <h1 className="text-3xl font-bold underline text-blue-600">
      Hello Tailwind!
    </h1>
  )
}
```

Lancez enfin votre serveur de développement :
```bash
npm run dev
```

---

### Résumé des fichiers clés
| Fichier | Action |
| :--- | :--- |
| **`vite.config.js`** | Ajouter `tailwindcss()` dans la liste des plugins. |
| **`src/index.css`** | Ajouter `@import "tailwindcss";`. |
| **`src/main.jsx`** | Vérifier que `import './index.css'` est présent. |

