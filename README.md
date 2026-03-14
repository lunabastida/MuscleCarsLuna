# 🚗 IRON ROAD MOTORS — Classic American Cars

> Tienda de autos americanos clásicos con autenticación simulada via `localStorage`

## 🔗 Links
- **GitHub:** `https://github.com/TU-USUARIO/iron-road-motors`
- **Netlify:** `https://TU-PROYECTO.netlify.app`

---

## ✅ Funcionalidades

### 🔐 Autenticación Simulada (localStorage)
| Función | Descripción |
|---|---|
| Registro | Crea cuenta con nombre, correo y contraseña |
| Login | Verifica credenciales contra localStorage |
| Sesión persistente | Auto-login al recargar la página |
| Logout | Limpia sesión y guarda el carrito |

### 🛒 Carrito de Compras (Client-Side State)
- Agregar autos al "garaje"
- Modificar cantidad por vehículo
- Eliminar artículos
- Total calculado en tiempo real
- **Carrito persistido por usuario** en localStorage

### 🏎️ Catálogo
- 12 autos clásicos americanos
- Filtros: Muscle / Luxury / Sport / Pony Car
- Animaciones con IntersectionObserver al hacer scroll

### 💳 Checkout
- Resumen del pedido
- Dirección de envío
- Tarjeta simulada con formato automático

---

## 🛠️ Stack Tecnológico

```
HTML5 + CSS3 + Vanilla JavaScript
localStorage (auth + cart state)
Google Fonts: Bebas Neue + Barlow Condensed
IntersectionObserver API (reveal on scroll)
CSS Animations + Custom Cursor
```

---

## 📦 Deploy en Netlify

1. Sube a GitHub
2. En Netlify → **New site from Git**
3. Build command: *(vacío)*
4. Publish directory: `.` (punto)
5. **Deploy** ✅

---

**Práctica:** Prototipado Rápido — Carrito de Compras con Auth Simulada
