# KATZE - Frontend

Interfaz de usuario para **KATZE**, la comunidad de adopción felina. Este proyecto es una aplicación web estática moderna, diseñada con un enfoque "Mobile First" y altamente responsiva, que consume la API del backend para gestionar la autenticación.

##  Diseño y Tecnologías

*   **HTML5 Semántico:** Estructura limpia y accesible.
*   **Tailwind CSS (CDN):** Estilos utilitarios para un diseño rápido, moderno y responsivo.
*   **JavaScript (Vanilla):** Lógica del lado del cliente para consumo de API (Fetch), manejo del DOM y gestión de sesiones (`localStorage`).
*   **Google Fonts:** Tipografía *Plus Jakarta Sans*.
*   **Material Symbols:** Iconografía moderna de Google.

## Pantallas Principales

1.  **Landing Page (`index.html`):** Página de inicio con gatos destacados y llamada a la acción.
2.  **Auth (`form.html`):**
    *   Sistema de **Login** y **Registro** integrado en una misma vista.
    *   Lógica para detección de roles (`Adoptante` vs `Rescatista`).
    *   Conexión directa con la API desplegada en Render.
3.  **Panel Adoptante (`PanelAdoptante.html`):** Dashboard para usuarios que buscan adoptar, ver estado de solicitudes y seguimiento.
4.  **Panel Rescatista (`Panel_Rescatista.html`):** Dashboard administrativo para gestionar ingresos de nuevos gatos y revisar solicitudes.
5.  **Galería (`AdoptarCats.html`):** Listado de gatos con filtros visuales.

## Integración con Backend

El frontend consume la API alojada en Render: `https://pr-backend-kn71.onrender.com/api`

La lógica principal de conexión se encuentra en `form.html`. El flujo de autenticación funciona así:

1.  El usuario ingresa credenciales.
2.  Se envía petición `POST` a `/auth/login` o `/auth/register`.
3.  Si es exitoso, se guarda el `JWT Token` en el `localStorage`.
4.  El sistema detecta el rol del usuario (array `roles` en la respuesta JSON).
5.  **Redirección inteligente:**
    *   Rol `admin` o `rescatista` -> Redirige a `Panel_Rescatista.html`.
    *   Rol `adoptante` -> Redirige a `PanelAdoptante.html`.

## Cómo ejecutarlo

Al ser estático, no requiere instalación de dependencias de Node.js para visualizarse.

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/idapaza-dev/PR-LAYOUT.git
    ```

2.  **Abrir:**
    *   Simplemente abre el archivo `index.html` en tu navegador.
    *   O usa una extensión como **Live Server** en VS Code para una mejor experiencia.

## Configuración

1.  Abre el archivo `form.html`.
2.  Busca la constante `API_URL` en el script al final del archivo.
3.  Cambia la URL:
    ```javascript
    // const API_URL = "https://pr-backend-kn71.onrender.com/api";
    const API_URL = "http://localhost:3000/api";
    ```

---
Diseño y desarrollo por [idapaza-dev](https://github.com/idapaza-dev).