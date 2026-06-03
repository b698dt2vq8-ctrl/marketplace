# 🛍️ VerdeShop — Tienda Online en GitHub Pages

Tienda online 100% estática que funciona desde GitHub Pages. Los productos y categorías se editan desde un panel admin que guarda los cambios directamente en el repositorio mediante la GitHub API.

---

## 📁 Estructura del proyecto

```
/
├── index.html          → Tienda pública (catálogo de productos)
├── admin.html          → Panel de administración
├── data/
│   ├── products.json   → Lista de productos
│   └── categories.json → Lista de categorías
└── README.md
```

---

## 🚀 Cómo publicar en GitHub Pages

1. **Sube el proyecto a un repositorio de GitHub** (puede ser público o privado).

2. Ve a **Settings → Pages** en tu repositorio.

3. En "Source" selecciona la rama `main` y la carpeta `/ (root)`.

4. Haz clic en **Save**. En unos minutos tu tienda estará en:
   ```
   https://tu-usuario.github.io/nombre-repo/
   ```

---

## ⚙️ Configuración inicial

### 1. Configura tu número de WhatsApp
En `index.html`, cerca del final del archivo, edita:
```js
const CONFIG = {
  githubRepo: "tu-usuario/nombre-repo",  // ← tu repositorio
  githubBranch: "main",
  whatsapp: "5355555555",                // ← tu número sin +
  storeName: "VerdeShop",               // ← nombre de tu tienda
};
```

### 2. Cambia el nombre de la tienda
Busca y reemplaza `VerdeShop` en `index.html` y `admin.html` con el nombre que quieras.

---

## 🔐 Cómo usar el panel Admin

1. Abre `admin.html` desde tu GitHub Pages.

2. **Crea un Personal Access Token** en GitHub:
   - Ve a GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Clic en "Generate new token"
   - Marca el permiso `repo` (acceso completo al repositorio)
   - Copia el token generado (solo se muestra una vez)

3. En el login del panel, ingresa:
   - El token generado
   - Tu repositorio (formato: `usuario/nombre-repo`)
   - La rama (`main`)

4. ✅ Ya puedes crear, editar y eliminar productos y categorías. Cada cambio se guarda como un commit en tu repositorio automáticamente.

> ⚠️ **El token se guarda solo en tu navegador** (`localStorage`). Nadie más puede verlo. Aun así, no compartas tu pantalla mientras accedes al panel.

---

## 📦 Estructura de un producto (products.json)

```json
{
  "id": 1,
  "name": "Nombre del producto",
  "category": "id-de-categoria",
  "price": 19.99,
  "currency": "$",
  "description": "Descripción breve.",
  "emoji": "📦",
  "image": "https://url-de-imagen.jpg",
  "available": true
}
```

| Campo       | Descripción                                      |
|-------------|--------------------------------------------------|
| `id`        | Número único (se genera automáticamente)         |
| `name`      | Nombre visible en la tienda                      |
| `category`  | Debe coincidir con un `id` de categories.json    |
| `price`     | Precio numérico                                  |
| `currency`  | Símbolo: `$`, `€`, `CUP`, `MLC`                 |
| `emoji`     | Ícono mostrado si no hay imagen                  |
| `image`     | URL de imagen (opcional, deja `""` si no usas)   |
| `available` | `true` = disponible, `false` = agotado           |

---

## 🏷️ Estructura de una categoría (categories.json)

```json
{
  "id": "tech",
  "name": "Tecnología",
  "icon": "💻"
}
```

---

## 💡 Consejos

- **Imágenes**: Puedes subir imágenes a la carpeta `/img` del repositorio y usar rutas relativas como `img/producto1.jpg`, o usar URLs externas (Imgur, Cloudinary, etc.).
- **Nombre y colores**: Los colores principales están en las variables CSS `:root` en ambos archivos HTML.
- **Sin backend**: No hay servidor, base de datos ni hosting de pago. Todo es gratis con GitHub Pages.
- **Seguridad del admin**: El panel es de uso personal desde tu dispositivo. El token de GitHub nunca se envía a ningún servidor tuyo.

---

## 🛠️ Tecnologías usadas

- HTML5 + CSS3 + JavaScript vanilla
- GitHub API v3 (para leer/escribir JSON)
- GitHub Pages (hosting gratuito)
- Google Fonts (Playfair Display + DM Sans)

---

*Creado con ❤️ para VerdeShop*
