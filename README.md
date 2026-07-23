# learnrECO

> Aprendizaje activo de R para el Análisis de Datos en las Ciencias Sociales (segunda edición)

Con el objetivo de generar conocimiento a partir de información, en este proyecto se persigue desarrollar recursos docentes que permitan el aprendizaje activo del análisis de datos en Ciencias Sociales por parte de los alumnos de las asignaturas que impartimos. De esta forma, por un lado, se mejorarían/facilitarían las técnicas de aprendizaje actuales del estudiantado y, por otro, se fomenta la participación del estudiantado en su propio proceso formativo.

Concretamente, se desarrollan recursos y materiales docentes que permitan al estudiante adquirir conocimientos de forma autónoma/virtual sobre el análisis de datos con el lenguaje de programación R (entorno de software libre para la computación de datos ampliamente usado en el ámbito académico y empresarial). 

La propuesta anterior se alcanza usando el paquete learnr de R, el cual permite (ver https://cran.r-project.org/web/packages/learnr/index.html) crear tutoriales interactivos usando una combinación de texto, figuras, videos, ejercicios o cuestionarios de forma que cada estudiante pueda aprender R a su propio ritmo. 

Para instalar el paquete que contiene los test desde GitHub hay que usar el paquete *remotes*:

> install.packages("remotes") # solo es necesario instalarlo la primera vez
>
> library(remotes)
>
> remotes::install_github("rnoremlas/learnrECO")

Para las asignaturas de Econometría y Econometría 1 se han creado nueve tutoriales que puedes ejecutar usando los siguientes comandos:

> learnr::run_tutorial("01 introduccion a Econometria", package= "learnrECO") # creado por Pilar Fernández
> 
> learnr::run_tutorial("02 especificacion y estimacion", package= "learnrECO") # creado por Pilar Fernández
> 
> learnr::run_tutorial("03 validacion", package= "learnrECO") # creado por Víctor Blanco Izquierdo
> 
> learnr::run_tutorial("04 explotacion", package= "learnrECO") # creado por Víctor Blanco Izquierdo
> 
> learnr::run_tutorial("05 multicolinealidad", package= "learnrECO") # creado por Román Salmerón Gómez
> 
> learnr::run_tutorial("06 heterocedasticidad", package= "learnrECO") # creado por Catalina García García
> 
> learnr::run_tutorial("07 autocorrelacion", package= "learnrECO") # creado por Catalina García García
> 
> learnr::run_tutorial("08 modelos retringidos", package= "learnrECO") # creado por Ricardo Gázquez
> 
> learnr::run_tutorial("09 test de Chow", package= "learnrECO") # creado por Ricardo Gázquez

Para la asignatura de Econometría 3 se han creado siete tutoriales que puedes ejecutar usando los siguientes comandos:

> learnr::run_tutorial("10 autoregresivos", package= "learnrECO") # creado por Alessio Gaggero
> 
> learnr::run_tutorial("11 medias moviles", package= "learnrECO") # creado por Alessio Gaggero
> 
> learnr::run_tutorial("12 ARMA", package= "learnrECO") # creado por Román Salmerón Gómez
> 
> learnr::run_tutorial("13 ARIMA", package= "learnrECO") # creado por Román Salmerón Gómez
> 
> learnr::run_tutorial("14 Transferencia", package= "learnrECO") # creado por Teresa García Muñoz
> 
> learnr::run_tutorial("15 Volatilidad", package= "learnrECO") # creado por Teresa García Muñoz
> 
> learnr::run_tutorial("16 VAR", package= "learnrECO") # creado por Teresa García Muñoz

Al ejecutar cada tutorial, si no tienes instalados los paquetes requeridos, preguntará si deseas instalarlos. Para un correcto funcionamiento hay que contestar que sí.

¡¡Esperamos que este paquete sea de tu interés!!

NOTA: cuando se instala R desde la web R for macOS (https://cran.r-project.org/bin/macosx/) no hay que instalar (ya que da fallo) la versión que tenga arm64, sino cualquier otra (por ejemplo, la que hay debajo).

NOTA: se han elaborado tutoriales que explican cómo se ha usado el paquete learnr para crear el material aquí disponible. Dichos tutoriales están disponibles escribiendo a romansg@ugr.es.

NOTA: en el enlace https://drive.google.com/file/d/11b207nD41eeCjAoevgZvfOs1hudM2jU0/view?usp=sharing hay disponible un video tutorial sobre el uso del paquete "learnrECO".