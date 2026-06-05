

Configurar: Clona este repositorio en tu equipo local. Asegúrate de contar con el JDK 11 o superior instalado.

Ejecutar desde Código: Abre el proyecto en IntelliJ IDEA y ejecuta la clase Main. El programa creará automáticamente la carpeta db si no existe.

Crear JAR Ejecutable (FAT JAR):

En IntelliJ, ir a File > Project Structure > Artifacts.

Seleccionar + > JAR > From modules with dependencies y elegir la clase Main.

Ir a Build > Build Artifacts... > Build.

Ejecutar JAR: Abre una terminal en la ruta del archivo generado y ejecuta: java -jar SistemaClinica.jar