# Programación – Apuntes

Índice provisorio del curso. Lenguaje: [Go](https://go.dev/).

## Setup

### Windows

1. Instalar Go (cualquiera de las dos):
   - Terminal: `winget install -e --id GoLang.Go`
   - Instalador: descargar el `.msi` desde <https://go.dev/dl/>
1. Cerrar y abrir una terminal nueva (para que tome el `PATH`).
1. Verificar: `go version`
1. Editor: [VS Code](https://code.visualstudio.com/) + extensión **Go**.

### Linux (Arch / CachyOS)

```bash
sudo pacman -S go
go version
```

## Índice

### 01 - Introducción y entorno
- Qué es un programa: entrada, proceso, salida.
- Terminal básica: `cd`, `ls`/`dir`, rutas.
- `go run`, `go build`, primer "Hola mundo".
- Leer errores del compilador.

### 02 - Lógica y diagramas de flujo
- Componentes de un diagrama de flujo.
- Pseudocódigo.
- Seguimiento (traza) de un algoritmo a mano.

### 03 - Variables y tipos
- `var`, `:=`, constantes.
- Tipos básicos: `int`, `float64`, `string`, `bool`.
- Entrada y salida con `fmt`.
- `go fmt`: el código se formatea igual para todos.

### 04 - Condiciones
- `if` / `else`, operadores lógicos y de comparación.
- `switch`.

### 05 - Ciclos
- `for` (el único ciclo de Go) en sus tres formas.
- `break`, `continue`.

### 06 - Arreglos y slices
- Arreglos de tamaño fijo vs slices.
- `len`, `append`, `range`.

### 07 - Matrices
- Slices de slices.
- Recorridos por fila y columna.

### 08 - Funciones
- Parámetros, retorno, múltiples retornos.
- Errores como valor: `value, err`.

### 09 - Paquetes y módulos
- `go mod init`, paquetes propios.
- Biblioteca estándar: `strings`, `strconv`, `math`, `slices`.
- Documentar código con comentarios.

### 10 - Structs
- Tipos propios para agrupar datos.

### 11 - Punteros
- `&` y `*`: modificar un valor desde una función.
- Structs por puntero, `nil`.
- Sin aritmética de punteros.

### 12 - Maps
- Clave/valor, recorrer, verificar si existe una clave.

### 13 - Recursividad
- Caso base y caso recursivo.
- Recursión vs ciclo.

### 14 - Testing
- `go test`, tests de tabla.

### 15 - Errores comunes y depuración
- Errores de compilación vs errores en ejecución.
- `panic`, índice fuera de rango, `nil`.

### 16 - Contraste con Python
- El mismo programa en Go y en Python: tipado, sintaxis, ejecución.
