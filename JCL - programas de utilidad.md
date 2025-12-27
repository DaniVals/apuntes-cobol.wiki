## ¿Qué son los programas de utilidad?
Dentro de los entornos *Mainframe*, existen programas ya preparados para ayudar con la gestión de los trabajos.

Estos programas de utilidad **se llaman en pasos**, que **preparan pasos** posteriores, **facilitan funcionalidades** del entorno Mainframe, **ayudan a debuguear** o muchas otras aplicaciones.

### Ejemplo practico

Ejemplo que **prepara ficheros** y **muestra resultados**:
```jcl
//* paso de utilidad para preparar los ficheros de entrada del paso principal
//AYUDA1 EXEC {utilidad que gestiona ficheros}
//* paso principal de nuestro trabajo
//PASO1  EXEC {programa propio}
//* paso de utilidad que muestra el resultado del paso principal
//AYUDA2 EXEC {utilidad que muestra ficheros}
```