

Persona (Clase Abstracta): Define los atributos id, nombre y edad. Provee los métodos constructores y getters/setters base.

Doctor (Hereda de Persona): Añade la variable especialidad.

Paciente (Hereda de Persona): Añade la variable sintomas.

Cita (Clase): Asocia un objeto Doctor, un objeto Paciente, e incluye las variables fecha y hora.

Manejo de Base de Datos: Cuenta con métodos de lectura y escritura en la carpeta /db para garantizar que la información no se pierda al cerrar la aplicación.

INICIO PROGRAMA SistemaClinica

  // Inicialización de la persistencia y estructuras
  LLAMAR función verificarYGenerarBaseDatos()
  CREAR lista doctores
  CREAR lista pacientes
  CREAR lista citas
  DEFINIR variable opcion = 0

  // Ciclo principal del sistema
  MIENTRAS opcion NO SEA IGUAL A 4 HACER:
    IMPRIMIR "--- SISTEMA DE GESTIÓN DE CLÍNICA ---"
    IMPRIMIR "1. Registrar Doctor"
    IMPRIMIR "2. Registrar Paciente"
    IMPRIMIR "3. Agendar Cita"
    IMPRIMIR "4. Salir"
    LEER opcion

    SEGUN opcion HACER:
      
      CASO 1: // Registrar Doctor
        LEER idDoc, nomDoc, edadDoc, especialidad
        CREAR objeto nuevoDoctor heredando de Persona
        AGREGAR nuevoDoctor a lista doctores
        LLAMAR función guardarEnArchivo("db/doctores.csv")
        IMPRIMIR "Doctor registrado con éxito."
      
      CASO 2: // Registrar Paciente
        LEER idPac, nomPac, edadPac, sintomas
        CREAR objeto nuevoPaciente heredando de Persona
        AGREGAR nuevoPaciente a lista pacientes
        LLAMAR función guardarEnArchivo("db/pacientes.csv")
        IMPRIMIR "Paciente registrado con éxito."
      
      CASO 3: // Agendar Cita
        SI (lista doctores ESTÁ VACÍA) O (lista pacientes ESTÁ VACÍA) ENTONCES
          IMPRIMIR "Error: Debes tener al menos 1 Doctor y 1 Paciente."
        SINO
          LEER idCita, fecha, hora
          ASIGNAR docAsignado = obtener primer Doctor disponible
          ASIGNAR pacAsignado = obtener primer Paciente disponible
          CREAR objeto nuevaCita implementando GestorCitas
          AGREGAR nuevaCita a lista citas
          LLAMAR método agendarCita() mostrando mensaje de éxito
          LLAMAR función guardarEnArchivo("db/citas.csv")
        FIN SI
      
      CASO 4: // Salir
        IMPRIMIR "Cerrando el sistema. ¡Hasta luego!"
      
      OTRO CASO:
        IMPRIMIR "Opción no válida."
    
    FIN SEGUN
  FIN MIENTRAS

FIN PROGRAMA