# 🌮 Botanero Azteca — Carta de Alérgenos

Sistema de gestión y publicación de alérgenos para **Botanero Azteca**, Valdebebas · Madrid.

Cumple con el **Reglamento (UE) nº 1169/2011** sobre información alimentaria.

---

## 📂 Archivos

| Archivo | Descripción |
|---|---|
| `alergenos_admin.html` | **App de gestión** — agregar/editar platillos, categorías y alérgenos |
| `carta_alergenos_botanero_azteca.html` | **Carta imprimible** — PDF A4 horizontal por secciones |
| `carta_alergenos_web.html` | **Versión web** — generada desde la app de gestión (no editar manualmente) |

---

## 🚀 Uso

### App de gestión (`alergenos_admin.html`)
Abre el archivo en el navegador. Desde ahí puedes:
- ➕ Agregar / editar / eliminar platillos
- 📂 Crear nuevas categorías
- ✅ Marcar alérgenos como **Contiene** o **Puede contener**
- 👁 Vista previa de la carta final
- 🖨 Imprimir PDF (A4 horizontal)
- 🌐 **Exportar Web** → genera `carta_alergenos_web.html` lista para subir

### Publicar en la web
1. Abre `alergenos_admin.html`
2. Actualiza los platillos que necesites
3. Clic en **🌐 Exportar Web**
4. Sube el archivo descargado `carta_alergenos_web.html` a este repo en la carpeta raíz
5. GitHub Pages lo publicará automáticamente en:  
   **https://tdhmadrid.github.io/botanero-alergenos/**

---

## 🌐 GitHub Pages

La carta web está disponible en:  
👉 **https://tdhmadrid.github.io/botanero-alergenos/**

Para activar GitHub Pages:
1. Ve a **Settings → Pages**
2. Source: `Deploy from a branch`
3. Branch: `main` / `/ (root)`
4. Guarda

---

## 💾 Backup de datos

Desde la app de gestión puedes exportar e importar un archivo `.json` con todos los platillos y categorías para hacer backup o trasladar los datos entre dispositivos.

---

*Botanero Azteca · Valdebebas, Madrid*
