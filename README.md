# Logística MandáTodo

Sistema web de gestión y seguimiento de envíos para el Caso 7 de Práctica Profesionalizante I. El proyecto aborda la carga y administración de pedidos, la validación y geolocalización de direcciones y el trabajo de operadores y choferes.

Este repositorio presenta por etapas una copia de portfolio del trabajo colaborativo del Grupo 9. La publicación conserva los commits y la autoría originales; las PRs nuevas documentan la migración a la cuenta Dinaitos y enlazan los cambios de origen.

## Copia local aislada MVP-1 · 31/10/2026

Esta configuración reemplaza los puertos de los ejemplos históricos de abajo.
Proyecto Compose: `mandatodo-mvp1-aislado`; volumen MySQL:
`mandatodo-mvp1-aislado_mysql_data`; base: `mandatodo_mvp1_aislado`.
Contenedores y red pertenecen a este proyecto; no se comparten datos con otras copias.

- Web: http://localhost:5174
- API y estado de MySQL: http://localhost:3001/api/health
- MySQL desde el host: 127.0.0.1:3308

Desde esta carpeta: `docker compose up -d` para iniciar y
`docker compose stop` para detener conservando datos. No usar `down -v`.
Las cuatro migraciones y las cuentas de prueba ya están creadas en la base nueva.
Las credenciales de seed están en el archivo local `.env` (SEED_*_PASSWORD);
las cuentas son admin@mandatodo.com, operador@mandatodo.com y chofer@mandatodo.com.
Los secretos de MySQL y JWT se generaron para esta copia y no se versionan.

También quedaron dependencias instaladas y archivos locales ignorados
`backend/.env` y `frontend/.env` para ejecución nativa.
Primero detener los servicios backend/frontend de Docker para liberar los puertos:
`docker compose stop backend frontend`. Luego, en terminales separadas:
`npm --prefix backend run dev` y `npm --prefix frontend run dev`.
MySQL sigue en Docker; Vite carga su proxy y puerto desde `frontend/.env`.

## Empezar con IA

- Frontend: React y Vite.
- Backend: Node.js y Express.
- Datos: MySQL.
- Entorno local: Docker Compose.

## Estado

Es un MVP académico, no un sistema listo para operar en producción. La importación histórica está en curso y sus etapas, fechas y referencias se registran en [docs/importacion-historica.md](docs/importacion-historica.md).

## Proyecto original y equipo

El repositorio de origen es [Practicas-Pre-Profesionales-1-Grupo-9](https://github.com/Benjabb2005/Practicas-Pre-Profesionales-1-Grupo-9). Participaron Benjamín Abbatiello, Sabrina Villano, Julián Ramos, Santiago Filipeli y Tomás Laruina.

## Arranque Docker

### Base compatible con MVP-1 (22/10/2026)

Esta rama requiere el esquema de `database/migrations/001_esquema_inicial.sql`.
Cambiar de rama no modifica las tablas del volumen MySQL. No reutilizar una base
con otro esquema ni reaplicar `init.sql`: conservarla y preparar una base separada.
En el entorno local reparado se usa `mandatodo_mvp1`; las cuentas se conservaron,
pero los clientes y pedidos anteriores permanecen en la base anterior.

Compose monta las migraciones en solo lectura. Sobre una base nueva configurada
y accesible al usuario de aplicación, ejecutar:

```powershell
docker compose exec -T backend npm run migrate
docker compose exec -T backend npm run seed
```

El runner rechaza bases heredadas sin historial. No borrar volúmenes para resolverlo.
Detalle de reparación, verificación y recuperación en `docs/tareas.md` (22/10/2026).

Crear .env desde .env.example **solo si no existe**, completar credenciales locales sin subirlas. No sobrescribir un .env existente.

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail 100 backend
```

Frontend: http://localhost:5173 · backend: http://localhost:3000 · MySQL: localhost:3307 (configurable con MYSQL_HOST_PORT en .env). Para detener sin eliminar datos: `docker compose stop`. No borrar volúmenes.

**Importante:** Compose no monta database/init.sql; iniciar MySQL no crea esas tablas. El script inicial no es una migración y no debe reaplicarse sobre datos existentes. Resolver T02 antes de habilitar persistencia.

## Ejecución nativa opcional

MySQL debe estar disponible. Copiar backend/.env.example a backend/.env solo si falta; completar con los valores de la misma base. Para Node en host contra MySQL de Docker: DB_HOST=127.0.0.1 y DB_PORT=3307 (o el MYSQL_HOST_PORT elegido); Compose usa mysql:3306 internamente.

En terminales separadas:
```powershell
npm --prefix backend run dev
npm --prefix frontend run dev
```

El backend actual puede responder / aunque MySQL falle. El frontend todavía no llama al backend, y no hay proxy Vite ni configuración CORS de aplicación.

## Documentación

- [Contexto](docs/contexto.md): fuentes, requisitos, propuestas y Clientes.
- [Arquitectura](docs/arquitectura.md): implementación verificada y brechas.
- [Pantallas](docs/pantallas.md): demo, maqueta local y flujos no observados.
- [Decisiones](docs/decisiones.md) y [tareas](docs/tareas.md): continuidad del equipo.
- [Verificación](docs/verificacion.md): comandos, alcance y resultados.
- [Desarrollo con IA](docs/desarrollo-ia.md): skills, revisión humana y colaboración.

Todo el contexto del proyecto vive en este repositorio. `temp/` recibe el material temporal (enunciados, Excel, capturas, ZIP) y está ignorada, salvo el `.gitkeep` que la conserva. Inventario de fuentes y sus límites en [fuentes](docs/fuentes.md). No se agregaron dependencias nuevas ni se ejecutaron commits, push o despliegues.
