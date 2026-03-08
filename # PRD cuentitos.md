# PRD.md

## Contexto y objetivo
El MVP “Cuentitos” busca facilitar que padres o cuidadores lean cuentos personalizados a sus hijos, permitiendo agregar uno o varios nombres y la edad de cada niño, y creando una experiencia interactiva y atractiva con colores neutros, pasteles y emoticonos flotando. El objetivo es que los usuarios puedan crear y leer un cuento completo y luego generar uno nuevo fácilmente.

## Usuario objetivo
Padres o cuidadores que quieran leer cuentos personalizados a niños pequeños.

## Caso de uso principal
El usuario ingresa uno o varios nombres y edades de los niños, selecciona la temática del cuento, lee el cuento página por página y, al finalizar, tiene la opción de crear un nuevo cuento.

## Alcance

### In scope
- Personalización del cuento con uno o varios nombres y edades de los niños.  
- Selección de la temática del cuento.  
- Lectura del cuento página por página con transición tipo libro.  
- Modo día y noche.  
- Colores neutros y pasteles, con emoticonos flotando de fondo.  
- Botón para crear un nuevo cuento al finalizar.

### Out of scope
- Narración automática por voz.  
- Login o perfiles avanzados de usuario.  
- Integraciones con tiendas o compras dentro de la app.  
- Animaciones complejas más allá de la transición tipo libro.  
- Guardado de historias anteriores.

## Requisitos funcionales
1. FR-01: El usuario puede ingresar uno o varios nombres y edades de los niños.  
2. FR-02: El usuario puede seleccionar la temática del cuento.  
3. FR-03: La app muestra el cuento página por página con transición tipo libro, incluyendo todos los nombres ingresados.  
4. FR-04: El usuario puede alternar entre modo día y noche.  
5. FR-05: Al finalizar el cuento, la app muestra un botón para crear un nuevo cuento.

## Requisitos no funcionales
- Rendimiento básico: transiciones suaves sin lag perceptible.  
- Seguridad mínima: no se recopilan datos sensibles.  
- Compatibilidad: móvil (iOS y Android).  
- Accesibilidad: texto legible y colores adecuados para niños.

## Métrica de éxito
- Un padre puede crear y leer un cuento completo sin problemas, incluyendo todos los nombres de los niños.  
- El botón “Crear otro cuento” funciona correctamente al final del cuento.  
- Usuarios completan al menos un cuento sin errores de la app.

## Dependencias y riesgos
- Dependencias: librerías básicas para interfaz y transición de páginas.  
- Riesgos: errores en la personalización de múltiples nombres o edades, problemas de visualización en diferentes tamaños de pantalla.

## Open questions / Suposiciones
- Se asume un único tipo de usuario: padres o cuidadores.  
- Se asume un único flujo crítico: creación y lectura de un cuento con varios niños.  
- Contenido del cuento predefinido, sin generador complejo de historias.  
- Restricciones: móvil (iOS y Android), sin login, sin narración por voz, contenido apropiado para niños.