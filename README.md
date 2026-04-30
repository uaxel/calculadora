# 🧮 Calculadora en Python desde cero

Tutorial completo para hacer una calculadora básica en la terminal con Python.
Hecho por **Uaxel** — Día 1 aprendiendo a programar.

---

## 📋 Requisitos

- Python instalado → [python.org](https://www.python.org/downloads/)
- VS Code instalado → [code.visualstudio.com](https://code.visualstudio.com/)

---

## 📁 Cómo empezar

1. Abrí VS Code
2. Creá una carpeta nueva en tu escritorio llamada `calculadora`
3. Abrí esa carpeta en VS Code → **Archivo → Abrir carpeta**
4. Creá un archivo nuevo llamado `calculadora.py`

---

## 🚀 Paso a paso

### PASO 1 — El mensaje de bienvenida

Empezamos con lo más básico: mostrar un mensaje en pantalla.

```python
print("Bienvenido a mi calculadora")
```

**¿Qué hace `print()`?**
Le dice a Python que muestre algo en pantalla. Todo lo que ponés entre los paréntesis y las comillas se va a mostrar en la terminal.

Para ejecutarlo:
- Abrí la terminal en VS Code → **Terminal → Nueva Terminal**
- Escribí `python calculadora.py` y apretá Enter

---

### PASO 2 — Pedir números al usuario

Ahora necesitamos que el usuario pueda ingresar los números.

```python
print("Bienvenido a mi calculadora")

numero1 = float(input("Ingresá el primer número: "))
numero2 = float(input("Ingresá el segundo número: "))

print("Número 1:", numero1)
print("Número 2:", numero2)
```

**¿Qué es `input()`?**
Le pregunta algo al usuario y guarda lo que escribe en una **variable**.

**¿Qué es una variable?**
Es como una cajita donde guardamos información para usarla después. En este caso `numero1` y `numero2` guardan los números que escribe el usuario.

**¿Por qué usamos `float()`?**
`input()` siempre guarda lo que el usuario escribe como texto (STRING). Si el usuario escribe "5", para Python eso es el texto "5", no el número 5. `float()` convierte ese texto en un número decimal para poder hacer matemática con él.

> 💡 También existe `int()` para convertir a número entero (sin decimales), pero con `float()` nuestra calculadora acepta tanto números enteros como decimales.

---

### PASO 3 — El menú de opciones

Agregamos un menú para que el usuario elija qué operación quiere hacer.

```python
print("Bienvenido a mi calculadora")

print("¿Qué operación querés realizar?")
print("1. Suma")
print("2. Resta")
print("3. Multiplicación")
print("4. División")

opcion = input("Elegí una opción (1/2/3/4): ")

numero1 = float(input("Ingresá el primer número: "))
numero2 = float(input("Ingresá el segundo número: "))
```

Mostramos las opciones con `print()` y guardamos lo que elige el usuario con `input()` en la variable `opcion`.

---

### PASO 4 — Las operaciones matemáticas

Calculamos los resultados de las 4 operaciones y los guardamos en variables.

```python
suma = numero1 + numero2
resta = numero1 - numero2
multiplicacion = numero1 * numero2
```

**Los operadores en Python:**
| Operador | Operación |
|----------|-----------|
| `+` | Suma |
| `-` | Resta |
| `*` | Multiplicación |
| `/` | División |

> 💡 Calculamos todo antes de mostrar los resultados para tenerlos listos cuando el usuario elija la operación.

---

### PASO 5 — Mostrar el resultado correcto con if/elif/else

Ahora le decimos a Python qué resultado mostrar según lo que eligió el usuario.

```python
if opcion == "1":
    print("La suma es:", round(suma, 2))
elif opcion == "2":
    print("La resta es:", round(resta, 2))
elif opcion == "3":
    print("La multiplicación es:", round(multiplicacion, 2))
elif opcion == "4":
    if numero2 == 0:
        print("Error: no se puede dividir por cero")
    else:
        division = numero1 / numero2
        print("La división es:", round(division, 2))
else:
    print("Opción inválida")
```

**¿Qué es `if/elif/else`?**
- `if` → **"SI"** pasa esto, hacé esto
- `elif` → **"SI NO, pero SI"** pasa esto otro, hacé esto otro
- `else` → **"EN CUALQUIER OTRO CASO"**, hacé esto

**⚠️ Importante — `=` vs `==`:**
- `=` se usa para **asignar** un valor a una variable → `numero1 = 5`
- `==` se usa para **comparar** si dos cosas son iguales → `if opcion == "1"`

**⚠️ Importante — La sangría:**
Todo lo que va adentro de un `if`, `elif` o `else` necesita tener una sangría (Tab). Si no la ponés, Python tira un error.

**¿Por qué controlamos la división por cero?**
Si el usuario intenta dividir por cero, Python tira un error llamado `ZeroDivisionError` y el programa se rompe. Con el `if numero2 == 0` evitamos eso y le avisamos amablemente al usuario.

**¿Qué hace `round()`?**
Redondea el resultado a la cantidad de decimales que le decís. `round(resultado, 2)` redondea a 2 decimales para que los resultados queden limpios. Sin esto, operaciones como `1.5 - 2.3` pueden dar `-0.7999999999999998` en vez de `-0.8`.

---

## ✅ Código completo

```python
print("Bienvenido a mi calculadora")

print("¿Qué operación querés realizar?")
print("1. Suma")
print("2. Resta")
print("3. Multiplicación")
print("4. División")

opcion = input("Elegí una opción (1/2/3/4): ")

numero1 = float(input("Ingresá el primer número: "))
numero2 = float(input("Ingresá el segundo número: "))

suma = numero1 + numero2
resta = numero1 - numero2
multiplicacion = numero1 * numero2

if opcion == "1":
    print("La suma es:", round(suma, 2))
elif opcion == "2":
    print("La resta es:", round(resta, 2))
elif opcion == "3":
    print("La multiplicación es:", round(multiplicacion, 2))
elif opcion == "4":
    if numero2 == 0:
        print("Error: no se puede dividir por cero")
    else:
        division = numero1 / numero2
        print("La división es:", round(division, 2))
else:
    print("Opción inválida")
```

---

## 📚 Lo que aprendiste

| Concepto | ¿Para qué sirve? |
|----------|-----------------|
| `print()` | Mostrar texto en pantalla |
| `input()` | Pedirle datos al usuario |
| `float()` | Convertir texto a número decimal |
| `int()` | Convertir texto a número entero |
| **Variables** | Guardar datos para usarlos después |
| `+` `-` `*` `/` | Operaciones matemáticas |
| `round()` | Redondear decimales |
| `if/elif/else` | Tomar decisiones |

---

## 🔜 Próximo paso

Ponerle una interfaz gráfica con botones usando **Tkinter** para que se vea como una calculadora de verdad.

---

*Tutorial hecho por Uaxel — github.com/uaxel*
