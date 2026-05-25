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
├── core/             # Orquestación y lógica central del sistema
│   └── sistema.py
├── models/           # Definición de entidades del dominio
│   ├── mascota.py
│   ├── dueno.py
│   ├── veterinario.py
│   ├── cita.py
│   └── historial.py
├── services/         # Gestores CRUD y lógica de negocio
│   ├── gestor_mascotas.py
│   ├── gestor_duenos.py
│   ├── gestor_veterinarios.py
│   ├── gestor_citas.py
│   └── gestor_reportes.py
├── persistence/      # Serialización y capa de datos
│   └── json_manager.py
├── utils/            # Funciones auxiliares y validaciones
│   └── validaciones.py
├── main.py           # Punto de entrada de la aplicación
├── requirements.txt  # Dependencias del proyecto
└── README.md
```
---

### Modelo de Datos y UML

La aplicación utiliza el siguiente modelo de clases para representar los distintos objetos y relaciones dentro de la veterinaria:

#### Entidades principales

- **Mascota**
  - id, nombre, especie, raza, edad, peso, dueno_id, historial_id
- **Dueño**
  - id, nombre, teléfono, correo electrónico, lista de mascotas
- **Veterinario**
  - id, nombre, especialidad, código
- **Cita**
  - id, fecha, hora, mascota_id, veterinario_id, motivo, estado
- **HistorialMedico**
  - id, lista de entradas médicas (vacunas, tratamientos, consultas)

#### Relaciones

- **Dueño (1) --- (*) Mascotas**  
  Cada dueño puede tener varias mascotas, pero una mascota siempre tiene un dueño.
- **Mascota (1) --- (1) Historial Médico**  
  Cada mascota tiene un historial médico propio.
- **Cita (1) --- (1) Mascota**  
  Cada cita es para una única mascota.
- **Cita (1) --- (1) Veterinario**  
  Cada cita es atendida por un único veterinario.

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
