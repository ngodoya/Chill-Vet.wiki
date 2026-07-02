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

namespace models {
  class Dueno {
    -id_dueno: str
    -nombre: str
    -telefono: str
    -email: str
    -direccion: str
    +actualizar_datos(nombre, telefono, email, direccion) void
  }

  class Mascota {
    -id_mascota: str
    -nombre: str
    -especie: str
    -raza: str
    -edad: int
    -sexo: str
    -peso: float
    -id_dueno: str
    +actualizar_datos(...) void
  }

  class Veterinario {
    -id_veterinario: str
    -nombre: str
    -especialidad: str
    -telefono: str
    -email: str
    +actualizar_datos(...) void
  }

  class Cita {
    -id_cita: str
    -fecha_hora: datetime
    -motivo: str
    -estado: EstadoCita
    -id_mascota: str
    -id_veterinario: str
    +reprogramar(nueva_fecha_hora) void
    +cancelar() void
    +confirmar() void
  }

  class HistorialMedico {
    -id_historial: str
    -id_mascota: str
    -fecha: date
    -diagnostico: str
    -tratamiento: str
    -observaciones: str
    +actualizar_registro(...) void
  }

  class EstadoCita {
    <<enumeration>>
    PROGRAMADA
    CONFIRMADA
    CANCELADA
    ATENDIDA
  }
}

namespace services {
  class GestorDuenos {
    -duenos: dict
    +crear_dueno(dueno) bool
    +obtener_dueno(id_dueno) Dueno
    +actualizar_dueno(id_dueno, ...) bool
    +eliminar_dueno(id_dueno) bool
    +listar_duenos() list
  }

  class GestorMascotas {
    -mascotas: dict
    +crear_mascota(mascota) bool
    +obtener_mascota(id_mascota) Mascota
    +actualizar_mascota(id_mascota, ...) bool
    +eliminar_mascota(id_mascota) bool
    +listar_mascotas() list
    +listar_por_dueno(id_dueno) list
  }

  class GestorVeterinarios {
    -veterinarios: dict
    +crear_veterinario(vet) bool
    +obtener_veterinario(id_veterinario) Veterinario
    +actualizar_veterinario(id_veterinario, ...) bool
    +eliminar_veterinario(id_veterinario) bool
    +listar_veterinarios() list
  }

  class GestorCitas {
    -citas: dict
    -calendario: Calendario
    +agendar_cita(cita) bool
    +cancelar_cita(id_cita) bool
    +reprogramar_cita(id_cita, nueva_fecha_hora) bool
    +obtener_citas_por_fecha(fecha) list
    +listar_citas() list
    +listar_citas_mascota(id_mascota) list
    +listar_citas_veterinario(id_veterinario) list
  }

  class Calendario {
    -citas_por_fecha: dict
    +verificar_conflicto(id_veterinario, fecha_hora) bool
    +agregar_cita(cita) void
    +quitar_cita(cita) void
    +visualizar_por_dia(fecha) list
    +visualizar_por_mes(anio, mes) list
  }

  class ValidadorDatos {
    +validar_id_unico(id_valor, coleccion) bool
    +validar_email(email) bool
    +validar_telefono(telefono) bool
    +validar_referencias(id_mascota, id_veterinario) bool
  }

  class ReporteService {
    +citas_por_semana(citas) DataFrame
    +visitas_por_veterinario(citas) DataFrame
    +estadisticas_generales(...) DataFrame
    +generar_grafica(df, tipo) Figure
  }
}

namespace persistence {
  class GestorDatos {
    -ruta_base: str
    +cargar_duenos() DataFrame
    +guardar_duenos(df) void
    +cargar_mascotas() DataFrame
    +guardar_mascotas(df) void
    +cargar_veterinarios() DataFrame
    +guardar_veterinarios(df) void
    +cargar_citas() DataFrame
    +guardar_citas(df) void
    +cargar_historiales() DataFrame
    +guardar_historiales(df) void
    +autoguardado() void
  }
}

namespace ui {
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

  class ReportesView {
    +mostrar_reporte_tabular() void
    +mostrar_grafica() void
  }
}

Dueno "1" <-- "0..*" Mascota : pertenece_a
Mascota "1" <-- "0..*" HistorialMedico : tiene
Mascota "1" <-- "0..*" Cita : agenda
Veterinario "1" <-- "0..*" Cita : atiende
Cita --> EstadoCita

GestorDuenos ..> Dueno
GestorMascotas ..> Mascota
GestorVeterinarios ..> Veterinario
GestorCitas ..> Cita
GestorCitas *-- Calendario
Calendario ..> Cita

GestorCitas ..> ValidadorDatos
GestorMascotas ..> ValidadorDatos
GestorDuenos ..> ValidadorDatos
GestorVeterinarios ..> ValidadorDatos

GestorDuenos ..> GestorDatos : carga/guarda
GestorMascotas ..> GestorDatos : carga/guarda
GestorVeterinarios ..> GestorDatos : carga/guarda
GestorCitas ..> GestorDatos : carga/guarda

ReporteService ..> Cita
ReporteService ..> Veterinario
ReporteService ..> Mascota

MainWindow ..> MascotasDuenosView
MainWindow ..> CitasView
MainWindow ..> ReportesView
MascotasDuenosView ..> GestorMascotas
MascotasDuenosView ..> GestorDuenos
CitasView ..> GestorCitas
ReportesView ..> ReporteService
``
---
