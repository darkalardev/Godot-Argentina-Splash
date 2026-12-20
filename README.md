# Godot Argentina Splash
Un archivo de video en formato `.ogv` listo para integrarse en **Godot Engine** como pantalla de inicio (*splash screen*), diseñado para representar a la industria Argentina de videojuegos.

## Cómo importarlo en Godot
1. Arrastrá el archivo `.ogv` a la carpeta de tu proyecto en el sistema de archivos de Godot.
2. En tu escena de inicio, agregá un nodo **`ColorRect`** como fondo y asignale el color hexadecimal **`#121212`** para que se fusione sin cortes con el video.
3. Agregá un nodo **`VideoStreamPlayer`** por encima, asignale el archivo `.ogv` en la propiedad **Stream** y activá **Autoplay** y **Expand** (ajustando el *Layout* a *Full Rect*).

## Errores comunes (Proyecto editable)
- **Clips en rojo (*Media Offline*) en DaVinci Resolve:** Si clonás el repositorio para editar el proyecto original y los archivos aparecen desconectados, seleccioná los clips en rojo en el *Media Pool*, hacé **clic derecho > Relink Selected Clips** y apuntá a la carpeta `Media` del repositorio.

## Edición y composición
- La animación del logo y el recorte de la bandera sobre la silueta vectorial están armados íntegramente mediante nodos en la pestaña **Fusion** de **DaVinci Resolve**, lo que permite ajustar el encuadre, la escala o reemplazar los clips base de forma no destructiva desde el archivo de proyecto.

## Contribuciones y uso libre
- **Uso libre:** Cualquier desarrollador es libre de utilizar este *splash screen* en sus proyectos personales o comerciales.
- **Compartí tu versión:** Te invitamos a crear y subir tu propia variante del video dentro de la carpeta `Videos/` mediante un **Pull Request (PR)** para que otros desarrolladores de la comunidad también puedan utilizarla, así como enviar mejoras sobre los archivos existentes.
- **Sin contenido generado con IA:** Por favor, no envíes videos generados o editados con inteligencia artificial. Buscamos que todas las variantes sean creadas y animadas de forma manual por artistas y desarrolladores de la comunidad.

## Juegos que utilizan esta representación
¿Tu juego usa este *splash screen*? ¡Sumalo a la lista enviando un **PR** con el `README.md` actualizado!

- **[Envido](https://store.steampowered.com/app/3872160/Envido/)** — Desarrollado por **Gaucho Forge**.
