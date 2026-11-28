# Capstone-Cola_Facil-Trigo_Guerrero_Rivas
Fila Fácil

Fila Fácil es una aplicación móvil para consultar supermercados cercanos y compartir información de aforo. El mapa combina un catálogo de locales con datos colaborativos de presencia, filtros, favoritos y herramientas de comunicación y moderación.

## Funcionalidades

- Mapa de supermercados y consulta por zona visible, con ubicación del dispositivo o una zona predeterminada si no se concede el permiso.
- Filtros por cadena, aforo y favoritos.
- Registro e inicio de sesión, recuperación de contraseña y perfil.
- Actualización de presencia para estimar el aforo; la app declara permisos de ubicación en segundo plano.
- Chat por supermercado, reportes de mensajes y herramientas de administración.

## Tecnologías

- Expo SDK 57, React Native 0.86 y React 19.
- TypeScript, Expo Router y estilos con React Native.
- Supabase: PostgreSQL, Auth y funciones RPC.
- Leaflet para el mapa y OpenStreetMap como proveedor de teselas.
- Node.js, npm y EAS Build.

Las versiones instaladas están en [package.json](./package.json). La configuración de compilaciones está en [eas.json](./eas.json).

## Requisitos

- Node.js compatible con `--experimental-strip-types` (Node 22.6 o posterior recomendado).
- npm.
- Un proyecto Supabase configurado con el esquema y las migraciones de este repositorio.
- Para ejecutar en un dispositivo, Expo Go para las funciones compatibles o un development build cuando se necesiten módulos nativos no incluidos en Expo Go.

## Ejecución local

1. Instala dependencias:

   ```bash
   npm ci
   ```

2. Copia `.env.example` a `.env` y completa la URL y la clave pública (`anon`/publishable) del proyecto Supabase:

   ```dotenv
   EXPO_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=<clave-publica>
   ```

   No incluyas claves `service_role` en la aplicación. No subas `.env` al repositorio.

3. Inicia el servidor de desarrollo:

   ```bash
   npm start
   ```

   Los comandos disponibles también incluyen:

   ```bash
   npm run android
   npm run ios
   npm run web
   ```

   El mapa nativo tiene una pantalla alternativa en web; consulta las limitaciones anotadas en el [manual técnico](./docs/manual-tecnico.md).

## Validación

```bash
npm test
npx expo lint
npx tsc --noEmit
```

La suite automatizada existente contiene 13 pruebas de funciones de dominio; no es una suite de integración ni acredita el comportamiento de servicios externos. El plan manual y el alcance pendiente están en [pruebas](./docs/pruebas.md).

## Integrantes y roles

El repositorio no identifica integrantes ni asignaciones nominales. Para no atribuir responsabilidades sin evidencia, se dejan definidos los roles funcionales a completar por el equipo:

| Integrante | Rol / responsabilidad |
|---|---|
| Por asignar | Producto y priorización |
| Por asignar | Aplicación móvil |
| Por asignar | Backend y datos (Supabase) |
| Por asignar | QA y documentación |

Una persona puede cubrir más de un rol; reemplaza “Por asignar” por los nombres acordados.

## Metodología

Metodologia Agíl

## Arquitectura y documentación

- [Diagrama UML de secuencia](./docs/diagrama-uml.md): búsqueda de supermercados y carga de aforo en el mapa nativo.
- [Diagramas UML adicionales](./docs/diagramas-uml-adicionales.md): casos de uso, chat y votaciones.
- [Arquitectura y modelo de datos](./docs/arquitectura-modelo-datos.md): diagramas Mermaid de componentes y entidades.


## Datos y servicios externos

El esquema y sus cambios están representados por [esquema-public.sql](./esquema-public.sql) y las migraciones de [supabase/migrations](./supabase/migrations). El catálogo puede ser importado desde OpenStreetMap siguiendo [supabase/README.md](./supabase/README.md). Esa guía describe una operación que modifica la base de datos configurada; úsala solo contra el entorno deseado y con credenciales apropiadas.

El mapa emplea teselas de OpenStreetMap y servicios externos; su disponibilidad depende de conexión y de dichos proveedores.
