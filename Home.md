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

- Actualizar

#### Relaciones

- Actualizar
#### Diagrama UML

```mermaid
classDiagram
    direction TB

    namespace core {
        class SistemaVeterinaria {
            -gestor_mascotas: GestorMascotas
            -gestor_duenos: GestorDuenos
            -gestor_veterinarios: GestorVeterinarios
            -gestor_citas: GestorCitas
            -json_manager: JSONManager
            +iniciar_sistema()
            +cerrar_sistema()
        }
    }

    namespace models {
        class Persona {
            <<Abstract>>
            #id: string
            #nombre: string
        }
        class Dueno {
            +telefono: string
            +email: string
            +mascotas_ids: list
        }
        class Veterinario {
            +especialidad: string
        }
        class Mascota {
            +id: string
            +nombre: string
            +especie: string
            +dueno_id: string
            +historial_id: string
        }
        class Cita {
            +id: string
            +fecha_hora: datetime
            +mascota_id: string
            +veterinario_id: string
        }
        class HistorialMedico {
            +id: string
            +entradas: list
        }
    }

    namespace services {
        class Gestor {
            <<Abstract>>
            #elementos: dict
            +obtener_por_id(id)
            +obtener_todos()
        }
        class GestorMascotas
        class GestorDuenos
        class GestorVeterinarios
        class GestorCitas
    }

    namespace persistence {
        class JSONManager {
            +guardar_datos(archivo, datos)
            +cargar_datos(archivo)
        }
    }

    models.Persona <|-- models.Dueno
    models.Persona <|-- models.Veterinario
    services.Gestor <|-- services.GestorMascotas
    services.Gestor <|-- services.GestorDuenos
    services.Gestor <|-- services.GestorVeterinarios
    services.Gestor <|-- services.GestorCitas

    core.SistemaVeterinaria o-- services.GestorMascotas
    core.SistemaVeterinaria o-- services.GestorDuenos
    core.SistemaVeterinaria o-- services.GestorVeterinarios
    core.SistemaVeterinaria o-- services.GestorCitas
    
    core.SistemaVeterinaria ..> persistence.JSONManager : usa
    services.GestorDuenos ..> models.Dueno : gestiona
    services.GestorMascotas ..> models.Mascota : gestiona
    services.GestorCitas ..> models.Cita : gestiona
    models.Dueno "1" -- "*" models.Mascota : tiene (por ID)
    models.Cita "1" -- "1" models.Mascota : para
    models.Cita "1" -- "1" models.Veterinario : con
    models.Mascota "1" -- "1" models.HistorialMedico : tiene
```


---
