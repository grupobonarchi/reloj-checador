# Reloj Checador Bonarchi (con GPS)

App web para checar entrada y salida desde el celular, con foto, GPS y hora del servidor.

- **Trabajadores:** entran con número de empleado + PIN. No necesitan cuenta.
- **Administradores:** entran con correo y contraseña (usuarios de Supabase Auth dados de alta en la tabla `admins`).
- **Datos:** Supabase (base de datos, fotos y accesos). **Publicación:** GitHub Pages.

## Archivos
- `index.html`, `app.js` — la app.
- `config.js` — URL y llave pública (anon) de Supabase.
- `supabase/001_checador.sql` — tablas, funciones, permisos, bitácora y horarios iniciales.

## Instalación
1. Crear proyecto en Supabase (región más cercana) y ejecutar `supabase/001_checador.sql`.
2. Poner la URL y la anon key del proyecto en `config.js`.
3. Crear el usuario administrador (Authentication → Users) y registrarlo:
   `insert into admins (user_id, nombre) values ('<uuid del usuario>', 'Abel');`
4. Subir este repositorio a GitHub y activar **Settings → Pages → Deploy from branch (main, /)**.
5. Abrir la app, entrar como administrador, poner la ubicación de cada obra y dar de alta al personal con su PIN.

## Reglas
- Una checada lejos del lugar se guarda, pero queda marcada como "fuera".
- 5 PIN equivocados bloquean al empleado 15 minutos; un PIN nuevo lo desbloquea.
- Toda modificación a personal, lugares o checadas queda en la tabla `bitacora`.
