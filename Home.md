# Chill-Vet Wiki 🐾

> **Estado:** Documentación en desarrollo progresivo según avance del proyecto.
>  
> **Desarrolladores:**  
> - Nicolás Felipe Godoy Alarcón  
> - José Daniel Salcedo Gutiérrez  
> - Juan David Salgado Prieto

---

## Índice

1. [Introducción](#introducción)
2. [Instalación](#instalación)
3. [Ejecución y primeros pasos](#ejecución-y-primeros-pasos)
4. [Manual de Usuario](#manual-de-usuario)
5. [Arquitectura y Estructura de Paquetes](#arquitectura-y-estructura-de-paquetes)
6. [Modelo de Datos y UML](#modelo-de-datos-y-uml)
7. [Colaboración y Flujo de Trabajo](#colaboración-y-flujo-de-trabajo)
8. [FAQ y Solución de Problemas](#faq-y-solución-de-problemas)
9. [Créditos](#créditos)

---

## Introducción

**Chill-Vet** es una aplicación de escritorio con interfaz gráfica para gestionar de manera eficiente todos los procesos de una veterinaria: registro de mascotas, control de estadías, gestión de dueños, personal, citas, historial médico, turnos y mucho más.  
Incluye visualización de reportes, análisis básico de datos y exportación/importación, todo en una experiencia local y sencilla.

---

## Instalación

### Prerrequisitos

- Python 3.10 o superior instalado.
- Pip (gestor de paquetes Python).
- Git (opcional, para clonar el repositorio).

### Instalación paso a paso

```bash
# 1. Clona el repositorio
git clone https://github.com/tuusuario/chillvet.git
cd chillvet

# 2. Instala las dependencias del proyecto
pip install -r requirements.txt

### Ejecución y Primeros Pasos

Para iniciar el programa:
```bash
python main.py
```
Al abrir la app, tendrás acceso a la pantalla principal donde puedes gestionar todos los recursos de la veterinaria mediante la interfaz gráfica.

### Manual de Usuario

#### Registro y gestión de mascotas
- Accede al módulo de Mascotas.
- Registrar mascota: Completa nombre, especie, raza, edad, peso y asigna a un dueño registrado.
- Editar/Eliminar: Busca una mascota y selecciona la opción correspondiente.
#### Gestión de Dueños
- Accede al módulo de Dueños.
- Agregar dueño: Ingresa nombre, teléfono y correo electrónico.
- Visualizar mascotas de un dueño: Haz clic en un dueño para ver su lista de mascotas.
#### Gestión de Veterinarios y Citas
- Accede al módulo de Veterinarios para gestionar el personal.
- Desde Mascotas o Dueños, accede a “Agendar cita”.
- Selecciona fecha/hora, mascota y veterinario, y añade motivo de consulta.
#### Control de estadía
- Marca la entrada de una mascota al ingresar, y la salida al salir.
- Se calcula y almacena el tiempo de estadía automáticamente.
#### Historial Médico
- Accede a la ficha de cada mascota para visualizar, registrar y buscar eventos/entradas médicas (vacunas, tratamientos, consultas).
#### Consultas, reportes y exportación
- Utiliza la pestaña de estadísticas para ver gráficos de atención, frecuencias o tiempos de estadía.
- Exportar datos: Todos los módulos permiten exportar información a archivos CSV o Excel desde la barra de opciones.
#### Arquitectura y Estructura de Paquetes
El sistema sigue el paradigma de **Programación Orientada a Objetos** (POO) y está organizado modularmente:
```text
pet_manager/
│
├── core/
│   ├── __init__.py
│   └── sistema.py                 # SistemaVeterinaria: orquestador central
│
├── models/
│   ├── __init__.py
│   ├── persona.py                 # Clase abstracta Persona
│   ├── dueno.py                   # Clase Dueño (hereda de Persona)
│   ├── veterinario.py             # Clase Veterinario (hereda de Persona)
│   ├── mascota.py                 # Clase Mascota
│   └── cita.py                    # Clase Cita
│
├── services/
│   ├── __init__.py
│   ├── gestor_citas.py            # GestorCitas: gestión de citas (CRUD básico)
│   └── calendario.py              # Calendario: visualización y gestión de disponibilidad
│
├── persistence/
│   ├── __init__.py
│   └── gestor_datos.py            # GestorDatos: lectura/escritura con pandas y CSV
│
├── utils/
│   ├── __init__.py
│   └── validaciones.py            # Funciones de validación (emails, teléfonos, fechas, etc)
│
├── gui/
│   ├── __init__.py
│   ├── ventana_principal.py       # Ventana principal de la aplicación
│   ├── ventana_citas.py           # Interfaz para gestionar citas
│   └── ventana_mascotas_duenos.py # Interfaz para mascotas y dueños
│
├── data/
│   ├── citas.csv                  # Archivo CSV con las citas (persistencia)
│   └── mascotas.csv               # Archivo CSV con las mascotas (persistencia)
│
├── main.py                        # Punto de entrada de la aplicación
├── requirements.txt               # Dependencias del proyecto
└── README.md                      # Documentación principal
```
---

### Modelo de Datos y UML

La aplicación utiliza el siguiente modelo de clases para representar los distintos objetos y relaciones dentro de la veterinaria:

#### Entidades principales

- **SistemaVeterinaria**
  - ACTUALIZAR
- **Mascota**
  - id, nombre, especie, raza, edad, peso, dueno_id, historial_id
- **Dueño**
  - id, nombre, teléfono, correo electrónico, lista de mascotas
- **Veterinario**
  - id, nombre, especialidad, código
- **Cita**
  - id, fecha, hora, mascota_id, veterinario_id, motivo, estado
- **GestorCitas**
  - ACTUALIZAR
- **GestorDatos**
  - ACTUALIZAR
- **Calendario**
  - ACTUALIZAR
#### Relaciones
## Herencia 
* **Persona** <|-- **Dueno**
* **Persona** <|-- **Veterinario**
## Agregación
* **SistemaVeterinaria** o-- **GestorCitas**
* **SistemaVeterinaria** o-- **Calendario**
## Dependencia: 
* **SistemaVeterinaria** ..> **GestorDatos**
* **GestorCitas ..> Cita**
* **Calendario ..> Cita**
## Asociación 
* **Cita -- Mascota**
* **Cita -- Veterinario**


#### Diagrama UML

```mermaid
classDiagram
direction LR

class Dueno {
  +id_dueno: str
  +nombre: str
  +telefono: str
  +email: str
  +direccion: str
  +actualizar_datos(nombre, telefono, email, direccion) void
}

class Mascota {
  +id_mascota: str
  +nombre: str
  +especie: str
  +raza: str
  +edad: int
  +sexo: str
  +peso: float
  +id_dueno: str
  +actualizar_datos(...) void
}

class Veterinario {
  +id_veterinario: str
  +nombre: str
  +especialidad: str
  +telefono: str
  +email: str
  +actualizar_datos(...) void
}

class Cita {
  +id_cita: str
  +fecha_hora: str
  +motivo: str
  +estado: str
  +id_mascota: str
  +id_veterinario: str
  +reprogramar(nueva_fecha_hora) void
  +cancelar() void
  +confirmar() void
}

class HistorialMedico {
  +id_historial: str
  +id_mascota: str
  +fecha: str
  +diagnostico: str
  +tratamiento: str
  +observaciones: str
  +actualizar_registro(...) void
}

class ValidadorDatos {
  +validar_id_unico(id_valor, coleccion) bool
  +validar_email(email) bool
  +validar_telefono(telefono) bool
  +validar_referencias(id_mascota, id_veterinario) bool
}

class GestorDuenos {
  +duenos: list
  +crear_dueno(dueno) bool
  +obtener_dueno(id_dueno) Dueno
  +actualizar_dueno(id_dueno, ...) bool
  +eliminar_dueno(id_dueno) bool
  +listar_duenos() list
}

class GestorMascotas {
  +mascotas: list
  +crear_mascota(mascota) bool
  +obtener_mascota(id_mascota) Mascota
  +actualizar_mascota(id_mascota, ...) bool
  +eliminar_mascota(id_mascota) bool
  +listar_mascotas() list
  +listar_por_dueno(id_dueno) list
}

class GestorVeterinarios {
  +veterinarios: list
  +crear_veterinario(vet) bool
  +obtener_veterinario(id_veterinario) Veterinario
  +actualizar_veterinario(id_veterinario, ...) bool
  +eliminar_veterinario(id_veterinario) bool
  +listar_veterinarios() list
}

class Calendario {
  +citas_por_fecha: list
  +verificar_conflicto(id_veterinario, fecha_hora) bool
  +visualizar_por_dia(fecha) list
  +visualizar_por_mes(anio, mes) list
}

class GestorCitas {
  +citas: list
  +calendario: Calendario
  +agendar_cita(cita) bool
  +cancelar_cita(id_cita) bool
  +reprogramar_cita(id_cita, nueva_fecha_hora) bool
  +obtener_citas_por_fecha(fecha) list
  +listar_citas() list
}

class MainWindow {
  +iniciar() void
  +mostrar_menu_principal() void
}

class MascotasDuenosView {
  +mostrar_form_mascota() void
  +mostrar_form_dueno() void
  +listar_registros() void
}

class CitasView {
  +mostrar_form_cita() void
  +listar_citas() void
  +cancelar_cita() void
  +reprogramar_cita() void
}

Dueno "1" <-- "0..*" Mascota : pertenece_a
Mascota "1" <-- "0..*" HistorialMedico : tiene
Mascota "1" <-- "0..*" Cita : agenda
Veterinario "1" <-- "0..*" Cita : atiende

GestorDuenos ..> Dueno
GestorMascotas ..> Mascota
GestorVeterinarios ..> Veterinario
GestorCitas ..> Cita
GestorCitas *-- Calendario

GestorDuenos ..> ValidadorDatos
GestorMascotas ..> ValidadorDatos
GestorVeterinarios ..> ValidadorDatos
GestorCitas ..> ValidadorDatos

MainWindow ..> MascotasDuenosView
MainWindow ..> CitasView
MascotasDuenosView ..> GestorMascotas
MascotasDuenosView ..> GestorDuenos
CitasView ..> GestorCitas
```
---
# Diseño del proyecto:
En este apartado se mirara un poco como funciona cada apartado y el flujo de trabajo en cada uno.

## Core

El core se encarga de coordinar el proyecto y aquí se explicará cómo lo hace:
Antes de separar por secciones, hay que aclarar que el constructor (__init__) es general para toda la clase: cuando se crea el sistema, se entregan dos listas vacías (duenos y mascotas) y se instancia el gestor_citas, esto con fin de poder utilizarlos más adelante en cualquiera de las tres secciones.

### Dueños
Se crea un método que verifica en una lista si existe el id del dueño en la lista de "duenos"; si no existe, lo agrega a la lista y después retorna un "True", esto con fin de indicarle a quien llamó al método que la creación del dueño fue exitosa (si ya existía, retorna "False" y no lo agrega). Seguido a esto se hace un método para buscar el dueño, esto funciona recorriendo toda la lista buscando el id (usando un next() con una expresión generadora, que hace lo mismo que un for pero en una sola línea); si lo encuentra devuelve el resultado, si no lo encuentra, devuelve un none. Por último, devuelve una copia de la lista, con fin de que si por alguna razón la tratan de modificar, no modificará nada de la estructura del programa.

### Mascota
La primera validación que se hace en este apartado es crear un método que verifique si existe el id de la mascota en la lista, pero además de esto a partir de esa validación se revisa si existe el id del dueño en la lista de "dueno", esto con fin de poder relacionar la mascota con el dueño y además de que exista un dueño mínimo para una mascota; esta relación mascota-dueño es lo que se buscaba en esta parte del core. También existen los métodos para buscar una mascota por id y listar todas las mascotas, igual que en la sección de Dueños. Por último, se filtra la lista completa de mascotas y se devuelven solo las que pertenecen a un dueño específico, en el dado caso de que el dueño tenga dos mascotas se le adjuntarán esas dos mascotas.

### Cita
La primera validación que hace cita es comprobar si realmente existe la mascota (hace otra verificación); en dado caso que sí exista el id de la mascota, le deja al módulo de gestor de citas el agendado de la misma. Para cancelar y listar las citas no se hace ninguna validación previa en el core, se le deja el trabajo directamente a gestor de citas; este apartado solo sirve para dejarle el trabajo a gestor de citas pero tener una conexión entre las cosas.

