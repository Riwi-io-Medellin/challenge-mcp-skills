# Reto: Construye, Conecta y Potencia con Lovable, Bolt y MCP

Bienvenido al reto definitivo para integrar plataformas No-Code/AI, control de versiones y el poder de Model Context Protocol (MCP) junto con agentes locales como Antigravity.

En este reto demostrarás tu capacidad para orquestar herramientas modernas de desarrollo, conectando el flujo desde la concepción en la nube hasta el refinamiento en local usando agentes de IA.

---

## Objetivos del Reto

1. **Creación Rápida:** Construir la base de una plataforma utilizando **Lovable** o **Bolt.new**.
2. **Control de Versiones:** Conectar tu plataforma generada a un repositorio en **GitHub**.
3. **Desarrollo Local:** Descargar (clonar) el proyecto a tu entorno local.
4. **Skills con Antigravity:** Usar tu agente local (Antigravity) para crear rutinas/"skills" dentro de tu proyecto local.
5. **Integración MCP Multicanal:** Conectar e interactuar simultáneamente con los MCPs de **Lovable/Bolt**, **Supabase** y **GitHub**.

---

## Paso a Paso del Reto

### Fase 1: Creación en la Nube y Sincronización
1. Ingresa a [Lovable](https://lovable.dev/) o [Bolt.new](https://bolt.new/).
2. Con un buen prompt, pide la creación de una aplicación base. Ejemplo: *"Una plataforma tipo dashboard para gestionar tareas de un equipo, con autenticación, modo oscuro y una tabla de tareas"*.
3. En la interfaz de Lovable/Bolt, utiliza la opción para **conectar con GitHub**.
4. Autoriza la conexión, crea el repositorio desde allí y verifica que el código base esté subido a tu cuenta de GitHub.

### Fase 2: Configuración Local
1. Abre tu terminal y clona el repositorio recién creado:
   ```bash
   git clone https://github.com/tu-usuario/tu-repo.git
   cd tu-repo
   ```
2. Instala las dependencias y corre el proyecto para asegurar que funciona en tu máquina:
   ```bash
   npm install
   npm run dev
   ```

### Fase 3: Potenciando con Antigravity (Local)
1. Inicia **Antigravity** (tu asistente local) dentro de la carpeta del proyecto.
2. Pídele al agente que analice el código base y pídale que **cree una carpeta `.agents/skills`**.
3. Pídele a Antigravity que genere al menos dos "Skills" (instrucciones en Markdown) para dominar el proyecto. Por ejemplo:
   - Un skill de cómo organizar los componentes en este nuevo proyecto.
   - Un skill de cómo crear nuevos endpoints o consumir el MCP de Supabase.

### Fase 4: Conexión de MCPs en Cascada
Para que tu entorno local sea superpoderoso, debes conectar y utilizar servidores MCP.
1. **GitHub MCP**: Úsalo para buscar código, listar issues o crear PRs directamente desde el chat de tu agente.
2. **Supabase MCP**: Conecta tu base de datos de Supabase y usa el MCP para crear tablas o aplicar migraciones desde el agente.
3. **Lovable/Bolt MCP**: Si la plataforma provee su servidor MCP, conéctalo para sincronizar el estado o pedir consejos de arquitectura específicos de la herramienta.

*Tarea de la fase 4:* Usa los 3 MCPs en conjunto. Por ejemplo:
> *"Revisa los issues en GitHub (GitHub MCP) para ver qué tabla nos falta, crea esa tabla y sus políticas en Supabase (Supabase MCP) y actualiza el código frontend según las convenciones de la plataforma (Lovable MCP / Antigravity)."*

---

## Criterios de Aceptación

Para dar el reto por finalizado, debes entregar o demostrar:
- [ ] URL del repositorio en GitHub con el código base generado por Lovable/Bolt.
- [ ] Evidencia (captura o log) del proyecto clonado y corriendo en `localhost`.
- [ ] Carpeta `.agents/skills` en el repositorio con al menos 2 skills generados por Antigravity.
- [ ] Evidencia de comandos ejecutados a través de los servidores MCP (ej: creación de tablas vía Supabase MCP, lectura de repositorios con GitHub MCP).

¡Éxitos! Orquestar estas herramientas te dará superpoderes de desarrollo.
