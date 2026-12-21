# CombatSync

**Una plataforma. Todas las competencias.**

Prototipo ecuatoriano independiente de gestión de deportes de combate: eventos, inscripciones, llaves y carteleras, rankings por organización y categoría, atletas, academias, mesa de control y tutorial obligatorio por rol.

[Ver CombatSync en GitHub Pages](https://israelnietop-del.github.io/PAGINA-OFICIAL-FEAMM/)

## Alcance
- FEAMM, EMMA Extreme, IABA, Allianza y El Glorioso se presentan como circuitos de demostración, sin afirmar afiliación ni autorización institucional.
- Allianza y El Glorioso tienen datos y modalidades pendientes de validación.
- Atletas, eventos, resultados y rankings de ejemplo son ficticios.
- La aplicación conserva los datos de prueba en el navegador mediante localStorage. No dispone todavía de autenticación real ni sincronización entre dispositivos.
- Se conserva la ruta del repositorio y la clave de almacenamiento de la versión anterior para mantener los enlaces y los datos locales existentes.

## Desarrollo
Sitio estático en HTML, CSS y JavaScript. Abre `index.html` en un navegador. La ruta histórica `competencias.html` lleva a la mesa de control.

## Directorio de Guayas
La portada y la sección Academias incluyen GOYE MMA Academy (perfil aportado por su responsable) y seis escuelas identificadas mediante referencias públicas. Cada ficha conserva su fuente, y el directorio de academias ficticias está separado. No se asignan atletas, puntos, resultados ni afiliaciones a las academias reales. No constituye un ranking de equipos.

La interfaz incluye animaciones de entrada y navegación, estados de interacción y compatibilidad con la preferencia de movimiento reducido del sistema.