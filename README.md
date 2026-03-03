# 16 — Proyecto Final: Cliente React en TypeScript

## Objetivo

Construir la app React que consume la API del ejercicio 15, con tipado end-to-end usando los tipos compartidos.

## Contexto

Este es el ejercicio donde todo se conecta. El frontend importa los tipos del paquete shared (o del backend directamente), llama a la API del ejercicio 15 y muestra la UI tipada de principio a fin.

## Requisitos

### Funcionalidad
- Login con email/password, token guardado en memoria (no localStorage)
- Lista de artículos con búsqueda y paginación
- Vista de detalle de artículo
- Formulario para crear/editar artículo (solo si tienes permisos)
- Botón de publicar (solo para editor/admin)
- Manejo correcto de estados: loading, error, vacío

### Requisitos técnicos
- [ ] Tipos importados de `@blog/shared` o un fichero compartido
- [ ] Cliente HTTP tipado (`src/api/client.ts`)
- [ ] Hook `useApi<T>` con discriminated union de estados
- [ ] Context de autenticación (`AuthContext`) tipado
- [ ] Formularios con `useForm<T>` y validación con Zod
- [ ] Sin ningún `any`
- [ ] Componente genérico `List<T>` para todas las listas
- [ ] `npm run typecheck` pasa sin errores

## Estructura sugerida

```
16-ts-client-final/
├── src/
│   ├── api/
│   │   ├── client.ts
│   │   └── articles.ts
│   ├── components/
│   │   ├── ArticleCard.tsx
│   │   ├── ArticleForm.tsx
│   │   ├── ArticleList.tsx
│   │   ├── Button.tsx
│   │   ├── List.tsx
│   │   └── Spinner.tsx
│   ├── context/
│   │   └── AuthContext.tsx
│   ├── hooks/
│   │   ├── useApi.ts
│   │   └── useForm.ts
│   ├── pages/
│   │   ├── LoginPage.tsx
│   │   ├── ArticlesPage.tsx
│   │   └── ArticleDetailPage.tsx
│   ├── schemas/
│   │   └── article.ts     ← los mismos schemas de Zod del backend
│   ├── App.tsx
│   └── main.tsx
├── tsconfig.json
└── package.json
```

## El momento "aha" de TypeScript fullstack

Cuando termines este ejercicio, prueba esto:

1. Ve al fichero de tipos compartidos y añade un campo obligatorio a `Article`
2. Guarda
3. Mira cómo el compilador te señala EXACTAMENTE todos los sitios del frontend  
   (y del backend) que necesitas actualizar

Eso es lo que hace que TypeScript valga la pena en un proyecto fullstack.

## Criterios de evaluación

- [ ] La app se conecta a la API del ejercicio 15
- [ ] El flujo de login/logout funciona
- [ ] Los estados loading/error/vacío se muestran correctamente
- [ ] El formulario valida con Zod antes de enviar
- [ ] Sin ningún `any` (`npm run typecheck` pasa limpio)
- [ ] Cambiar un tipo en shared provoca errores de compilación en el cliente
