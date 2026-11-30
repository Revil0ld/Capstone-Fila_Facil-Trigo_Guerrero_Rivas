# Capstone-Fila_Fácil-Trigo_Guerrero_Rivas
Fila Fácil

Fila Fácil es una aplicación móvil para consultar supermercados cercanos y compartir información de aforo. El mapa combina un catálogo de locales con datos colaborativos de presencia, filtros, favoritos y herramientas de comunicación y moderación.

## PRODUCT VISION – FILA FÁCIL
- Para personas que compran en supermercados
- Que necesitan conocer el aforo antes de decidir dónde comprar
- El producto Fila Fácil
- Es una aplicación móvil colaborativa
- Que permite consultar supermercados cercanos y estimaciones de aforo
- A diferencia de acudir al supermercado sin información previa
- Nuestro producto reúne mapa, filtros y datos compartidos por usuarios para facilitar la decisión.

## Descripción funcional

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

## Requisitos tecnologicos

- Node.js compatible con `--experimental-strip-types` (Node 22.6 o posterior recomendado).
- npm.
- Un proyecto Supabase configurado con el esquema y las migraciones de este repositorio.
- Para ejecutar en un dispositivo, Expo Go para las funciones compatibles.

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


## Integrantes y roles

| Integrante | Rol / responsabilidad |
|---|---|
| Gonzalo Guerrero | Producto y priorización |
| Cristobal Trigo | Aplicación móvil |
| Cristobal Trigo | Backend y datos (Supabase) |
| Ariel Rivas | QA y documentación |

## Metodología

Metodologia Agíl

## Arquitectura y documentación

- [Diagrama UML de secuencia]:(Fase 2/Evidencias Proyecto/Evidencias de Documentacion/UML's/UML flujo colores por aforo supermercado.pdf): búsqueda de supermercados y carga de aforo en el mapa nativo.
- [Diagramas UML adicionales](Fase 2/Evidencias Proyecto/Evidencias de Documentacion/UML's): casos de uso, chat y votaciones.
- [Diagrama Arquitectura](Fase 2/Evidencias Proyecto/Evidencias de Documentacion/Diagrama arquitectura FF.pdf): Diagramas de componentes y entidades.
- [Diagrama modelo de datos](Fase 2/Evidencias Proyecto/Evidencias de Documentacion/Diagrama Entidad - Relación.pdf): Diagrama de relación entre tabla de base de datos

## Datos y servicios externos

El catálogo es importado desde OpenStreetMap siguiendo realizando una inyeccion a supabase. Esa guía describe una operación que modifica la base de datos configurada; úsala solo contra el entorno deseado y con credenciales apropiadas.

El mapa emplea teselas de OpenStreetMap y servicios externos; su disponibilidad depende de conexión y de dichos proveedores.
