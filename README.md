\# UACJ Screensaver – TinyTapeout



Este proyecto implementa un screensaver tipo DVD usando salida VGA, adaptado para TinyTapeout, mostrando el texto:



\- \*\*UACJ\*\* en la parte superior

\- \*\*A.M.G\*\* en la parte inferior



El diseño está basado en el proyecto:



> “DVD Screensaver with Tiny Tapeout Logo (Tiny VGA)” – TinyTapeout 130, por Uri Shaked.



\## Descripción



El sistema genera una señal VGA (640x480) y dibuja un logo que rebota dentro de la pantalla.  

Se reemplazó el logo original de TinyTapeout por letras personalizadas usando una ROM de bits (`bitmap\_rom.v`).



\## Módulos principales



\- `tt\_um\_tinytapeout\_logo\_screensaver.v`  

&#x20; Módulo top para TinyTapeout. Conecta VGA, ROM y lógica de movimiento.



\- `vga\_sync\_generator.v`  

&#x20; Genera las señales `hsync`, `vsync`, y las coordenadas `pix\_x`, `pix\_y`.



\- `bitmap\_rom.v`  

&#x20; Define los píxeles que forman las letras \*\*UACJ\*\* y \*\*A.M.G\*\* en un espacio de 128x128.



\- `palette.v`  

&#x20; Asigna colores a partir de un índice de color.



\## Características



\- Resolución lógica: 128x128 para el logo.

\- Movimiento tipo screensaver (rebote en los bordes).

\- Cambio de color al rebotar.

\- Compatible con las restricciones de TinyTapeout (1 tile).



\## Créditos



\- Diseño base: \*\*Uri Shaked\*\* – “DVD Screensaver with Tiny Tapeout Logo (Tiny VGA)” (TinyTapeout 130).

\- Adaptación y personalización: \*\*Angélica Morales Gallegos\*\*, Universidad Autónoma de Ciudad Juárez (UACJ).



