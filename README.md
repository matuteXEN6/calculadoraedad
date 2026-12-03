# calculadoraedad

Actividad 1: de revisión integral (Python y C++) del Laboratorio de Programación (LPR),
5.º año 3.º grupos A-B, EEST N.º 1 "Eduardo Ader", Vicente López (2026).

**Autor:** Mateo Roberts
**Profesor:** Mansilla Muñoz York Elías

## Descripción

Programa que calcula la edad exacta de una persona a partir de su fecha de nacimiento
(día, mes y año) y de la fecha actual del ejercicio (8/7/2026). Antes de calcular, aplica un
**filtro de consistencia** que verifica que la fecha exista en el calendario real:

- año entre 1900 y 2026,
- mes entre 1 y 12,
- día entre 1 y 31, con meses de 30 días (abril, junio, septiembre y noviembre),
- febrero con 28 o 29 días según el año sea bisiesto o no,
- la fecha de nacimiento no puede ser posterior a la fecha actual.

El mismo algoritmo se resuelve en **Python** y en **C++** para poder compararlos.

## Estructura del proyecto

```
calculadoraedad/
├── .gitignore
├── README.md
├── LICENSE
├── docs/
│   └── InformeProyectoCalculadoraEdad.pdf
├── proyecto_cpp/
│   └── main.cpp
└── proyecto_python/
    └── main.py
```

## Cómo ejecutarlo

**Python** (3.8 o superior):

```bash
python proyecto_python/main.py
```

**C++** (g++ con soporte C++11 o superior):

```bash
g++ -Wall -Wextra -o calculadora proyecto_cpp/main.cpp
./calculadora          # en Windows: calculadora.exe
```

También se puede pegar el contenido de `main.cpp` en [OnlineGDB](https://www.onlinegdb.com/)
si el equipo no permite compilar localmente.

## Ejemplo

```
Ingrese Dia de nacimiento: 15
Ingrese Mes de nacimiento: 3
Ingrese Anio de nacimiento: 2008

[SISTEMA] Fecha de hoy: 8/7/2026
[SISTEMA] Edad calculada: 18 anos.
```

## Licencia

Distribuido bajo licencia MIT. Ver el archivo `LICENSE`.
