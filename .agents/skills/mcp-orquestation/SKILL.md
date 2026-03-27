---
name: MCP Multi-Agent Orquestation
description: Skill para guiar a los desarrolladores en el uso simultáneo de servidores MCP (GitHub, Supabase, etc).
---

# MCP Multi-Agent Orquestation 

Este skill está enfocado en cómo aprovechar al máximo los servidores MCP activos dentro de Antigravity para transformar el desarrollo local en una experiencia guiada por IA interactiva de inicio a fin.

## 1. El Poder de los MCPs
MCP (Model Context Protocol) permite al agente local comunicarse con herramientas externas de forma segura. En este reto/ambiente contamos con:
- **GitHub MCP:** Acceso completo al código fuente, commits, issues y pull requests remotas.
- **Supabase MCP:** Capacidad para observar infraestructuras de base de datos, métricas y correr queries.

## 2. Casos de Uso del GitHub MCP
Cuando trabajemos, indícale al agente que use estas capacidades:
- **Revisión de Código Compartido:** 
  > *"Utiliza GitHub MCP para revisar los últimos commits del repositorio y resumirme qué cambió nuestro equipo hoy en el dashboard generado por Bolt."*
- **Creación de Issues Guiada:**
  > *"Analiza este componente local. Como es un código generado y difícil de mantener, usa GitHub MCP para crear un Issue en el tracker detallando la deuda técnica."*

## 3. Casos de Uso del Supabase MCP
- **Sincronización de Tipos:**
  > *"Usa el MCP de Supabase para leer la tabla 'users' y actualizar el archivo de tipos locales de TypeScript correspondientemente."*
- **Migraciones Automáticas:**
  > *"Usa Supabase MCP para aplicar una migración que agregue una columna de 'avatar_url' a los perfiles de usuario, basándote en la sugerencia arquitectónica que obtuvimos de Lovable."*

## 4. Sinergia (El Combo Completo)
El objetivo es que los coders no cambien de pestaña. **El agente Antigravity es el puente.**

**Ejemplo de flujo avanzado:**
1. El coder clona el repo de Lovable.
2. Le pide al agente: *"Busca en GitHub un PR abierto sobre rediseño de UI (GitHub MCP), revisa los modelos en la DB de preview (Supabase MCP) y haz los cambios en el componente local, luego haz un push."*

## 5. Criterio de Uso
Como Agente utilizando este skill, debes priorizar siempre verificar la "fuente de verdad" en los MCP (GitHub para estado del repo, Supabase para datos/esquemas) antes de tomar decisiones heurísticas locales.

- [ ] ¿Verificaste el MCP antes de inventar un tipo que quizás ya está en DB?
- [ ] ¿Informaste al usuario de cambios en el repositorio que él no tiene localmente?
