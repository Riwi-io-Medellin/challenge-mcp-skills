# Antigravity — Skills para Nuevos Coders 

Bienvenido al equipo. Esta carpeta contiene los skills que el agente de Claude (con el MCP de Lovable) usa como referencia para construir plataformas siguiendo los estándares de Antigravity.

---

## Cómo usar estos skills

1. **Lee el skill del área** en la que vas a trabajar antes de pedirle algo al agente
2. **Usa las plantillas de prompt** del skill `lovable-prompting` para instruir al agente
3. **Verifica con el checklist** al final de cada skill antes de dar una tarea por terminada

---

## Skills disponibles

| Archivo | Área | Úsalo cuando... |
|---------|------|-----------------|
| [`supabase`](./.agents/skills/supabase/SKILL.md) | Base de datos & Auth | Crees tablas, políticas RLS, autenticación o storage |
| [`tailwind-ui`](./.agents/skills/tailwind-ui/SKILL.md) | UI & Componentes | Diseñes dashboards, componentes, modo oscuro |
| [`api-integrations`](./.agents/skills/api-integrations/SKILL.md) | APIs externas | Consumas REST APIs, manejes errores, uses TanStack Query |
| [`lovable-prompting`](./.agents/skills/lovable-prompting/SKILL.md) | Agente Lovable | Vayas a pedirle al agente que construya cualquier cosa |
| [`project-structure`](./.agents/skills/project-structure/SKILL.md) | Arquitectura | Crees archivos nuevos, definas rutas o tipos compartidos |

---

## Stack de Antigravity

```
Frontend:    React + TypeScript + Vite
Estilos:     Tailwind CSS (modo oscuro con clase 'dark')
DB / Auth:   Supabase (RLS habilitado siempre)
HTTP Client: apiClient centralizado (lib/api-client.ts)
Data fetching: TanStack Query
Notificaciones: sonner (toast)
Iconos:      lucide-react
```

---

## Regla de oro

> **Ninguna llamada a `fetch`, `supabase` o `axios` debe vivir directamente en un componente.**
> Todo pasa por: `service` → `hook` → `componente`.

---

## Flujo para construir una feature nueva

```
1. Supabase     → Crear tabla + RLS policies
2. Types        → Definir interfaz TypeScript en types/index.ts
3. Service      → Crear services/[nombre].service.ts
4. Hook         → Crear hooks/use[Nombre].ts con TanStack Query
5. Componentes  → Crear en components/[feature]/
6. Página       → Crear en pages/dashboard/[feature]/
7. Ruta         → Registrar en routes/index.tsx
```

---

*Estos skills son documentos vivos — si encuentras un patrón mejor, propón el cambio al equipo.*

---

## Tutorial y Reto: Prototipo con Lovable MCP y OpenAI (Fine-tuning)

En este reto cada persona construirá su propio prototipo funcional integrando un agente (usando Lovable MCP y nuestros skills) que consumirá la API de OpenAI con un modelo de fine-tuning.

### Objetivo del Reto
1. **Crear una plataforma MVP** usando Lovable (Frontend Vite + Tailwind CSS, Backend opcional con Supabase si requiere base de datos).
2. **Integrar llamadas a la API de OpenAI** utilizando un modelo propio de *fine-tuning*.
3. **Aplicar los skills de Antigravity** para asegurar la arquitectura, UI/UX (modo oscuro, componentes base) y un manejo de red robusto (TanStack Query y `apiClient`).

### Paso a paso del Tutorial

1. **Configura tu entorno de trabajo**:
   - Analiza el skill de `lovable-prompting` antes de comenzar a pedirle instrucciones al agente de Lovable (Claude/GPT desde Lovable).
   - Ten claro tu objetivo: "Construir una aplicación interactiva (ej: chat especializado, generador de contenido) que se conecte a un endpoint de OpenAI configurado con un modelo de *fine-tuning*".

2. **Crea el andamiaje con Lovable**:
   - Pídele al agente Lovable (usando las plantillas sugeridas) que inicialice la estructura:
     > "Actúa como un desarrollador Senior en Antigravity. Crea el scaffolding para un generador de posts de IA. Quiero que uses Tailwind, modo oscuro y estructures el proyecto dividiendo la UI, Hooks y Services."
   - Asegúrate de referenciar el contenido del skill `project-structure` para validar que haya creado los directorios correctamente (`lib/`, `hooks/`, `services/`, `components/`).

3. **Integra el Cliente de API**:
   - Revisa `api-integrations`. 
   - Genera tu `apiClient` para manejar las peticiones HTTP e integra el token de OpenAI (usando variables de entorno como `VITE_OPENAI_API_KEY`). **Ojo:** Por seguridad, en producción deberías usar un backend proxy (ej. Supabase Edge Functions) para no exponer la llave. Para el prototipo, puedes usar `.env.local`.
   - Crea un servicio (`services/openai.service.ts`) que apunte específicamente al ID de tu modelo de *fine-tuning*.

4. **Desarrolla el Hook y los Componentes**:
   - Añade a tu proyecto TanStack Query (`@tanstack/react-query`).
   - Genera un `useMutation` para enviar requests a OpenAI y manejar tiempos de carga y errores usando la librería `sonner` para las tostadas.
   - Aplica los estilos del skill `tailwind-ui` (sombras suaves, bordes redondeados y UI tipo Glassmorphism).

5. **Prueba y Verifica**:
   - Solicita a tu LLM final a través de la interfaz. 
   - Revisa que el modelo fine-tuned responda de acuerdo a su entrenamiento específico en los casos de uso presentados.

### Entregables del Reto (Por persona)
- Un link a la aplicación desplegada (ej. en Vercel, Lovable host o Netlify).
- El prototipo debe permitir ingresar un "prompt" específico y retornar el resultado validando el modelo *fine-tuned*.
- Repositorio de código o vista del código (de Lovable) que siga la arquitectura recomendada en nuestros Skills (`hooks/`, `services/`, etc.).

¡Mucha suerte construyendo con Antigravity! 
