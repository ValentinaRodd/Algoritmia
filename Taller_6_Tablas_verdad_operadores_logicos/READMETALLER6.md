# Taller 6 . Tablas de Verdad y Operadores Lógicos en Lógica de Programación

**Estudiante:** Laura Valentina Casas Rodríguez

**Documento:** 1000002879

**Programa:** Tecnólogo en análisis y desarrollo software

**Instructor:** Diego Hernando Casallas Vanegas

**Fecha de entrega:** 

---

## 📑 Contenido

1. [📖 Parte 1: ¿Qué es una tabla de verdad?](#-parte-1-qué-es-una-tabla-de-verdad)
2. [🔤 Convenciones](#-convenciones)
3. [✏️ Parte 2: Ejercicios resueltos](#️-parte-2-ejercicios-resueltos)
   - [🟢 Nivel básico](#-nivel-básico)
   - [🟡 Nivel intermedio](#-nivel-intermedio)
   - [🔴 Nivel avanzado](#-nivel-avanzado)
4. [💭 Reflexión final](#-reflexión-final)

---

## 📖 Parte 1: ¿Qué es una tabla de verdad?

Una tabla de verdad es una lista de todas las combinaciones posibles de valores **V** (Verdadero) y **F** (Falso) de las variables de una condición, esta es donde se anota el resultado de la expresión completa para cada una. Con *n* variables hay 2ⁿ filas. 🔢

Los tres operadores básicos son:

| ⚙️ Operador | 🏷️ Nombre | 📏 Regla | 🥤 Ejemplo del libro |
|:---:|---|---|---|
| **Y** | AND | Verdadero solo si **ambas** son verdaderas | "Una gaseosa **Y** un pan" |
| **O** | OR | Verdadero si **al menos una** es verdadera | "Una gaseosa **O** una bolsa de leche" |
| **NO** | NOT | Invierte el valor de verdad | `NO (a > 5)` |

Las tablas de verdad importan porque las condiciones son el punto donde un programa decide qué hacer. 🤔 Escribirlas de memoria produce errores de paréntesis y de prioridad entre operadores. La tabla obliga a revisar cada caso antes de programar, y cada fila funciona como un caso de prueba. ✅

---

## 🔤 Convenciones

- ✔️ **V** = Verdadero, ❌ **F** = Falso.
- 🔠 Cuando una condición es larga, las variables se nombran con una letra y se indica la equivalencia al inicio de cada ejercicio.
- 🖍️ Las filas marcadas en **negrita** son las que dan Verdadero.

---

## ✏️ Parte 2: Ejercicios

### 🟢 Nivel básico

#### 🧩 Ejercicio 1: Operador Y

📌 **Condición:** `(edad >= 18) Y (tiene_licencia = Verdadero)`

| 🎂 E (edad ≥ 18) | 🪪 L (tiene licencia) | ✅ E Y L |
|:---:|:---:|:---:|
| F | F | F |
| F | V | F |
| V | F | F |
| V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Puede_Conducir
Variables
    Entero: edad
    Lógico: tiene_licencia
Inicio
    Escriba "¿Qué edad tiene?"
    Lea edad
    Escriba "¿Tiene licencia de conducción? (Verdadero/Falso)"
    Lea tiene_licencia
    Si (edad >= 18) Y (tiene_licencia = Verdadero) Entonces
        Escriba "Puede conducir."
    Sino
        Escriba "No puede conducir."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Puede conducir solo si tiene 18 años o más **y** tiene licencia. 🚗

---

#### 🧩 Ejercicio 2: Operador O

📌 **Condición:** `(dia = "sábado") O (dia = "domingo")`

| 🟨 S (es sábado) | 🟦 D (es domingo) | 🎉 S O D |
|:---:|:---:|:---:|
| F | F | F |
| F | V | **V** |
| V | F | **V** |
| V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Es_Fin_De_Semana
Variables
    Cadena: dia
Inicio
    Escriba "Digite el día de la semana:"
    Lea dia
    Si (dia = "sábado") O (dia = "domingo") Entonces
        Escriba "Es fin de semana."
    Sino
        Escriba "No es fin de semana."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Es fin de semana si el día es sábado o domingo. 🏖️ La fila V-V no ocurre en la realidad, pero la tabla la incluye porque el operador O la evaluaría como verdadera.

---

#### 🧩 Ejercicio 3: Operador NO

📌 **Condición:** `NO (esta_lloviendo)`

| 🌧️ esta_lloviendo | ☀️ NO esta_lloviendo |
|:---:|:---:|
| F | **V** |
| V | F |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Salir_Sin_Paraguas
Variables
    Lógico: esta_lloviendo
Inicio
    Escriba "¿Está lloviendo? (Verdadero/Falso)"
    Lea esta_lloviendo
    Si NO esta_lloviendo Entonces
        Escriba "Puede salir sin paraguas."
    Sino
        Escriba "Mejor lleve el paraguas."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Puede salir sin paraguas solo cuando no llueve. ☂️

---

#### 🧩 Ejercicio 4: Y con NO

📌 **Condición:** `tengo_dinero Y NO (esta_cerrado)`

| 💰 D (tengo dinero) | 🔒 C (está cerrado) | 🔓 NO C | 🛒 D Y NO C |
|:---:|:---:|:---:|:---:|
| F | F | V | F |
| F | V | F | F |
| V | F | V | **V** |
| V | V | F | F |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Puedo_Comprar
Variables
    Lógico: tengo_dinero, esta_cerrado
Inicio
    Escriba "¿Tiene dinero? (Verdadero/Falso)"
    Lea tengo_dinero
    Escriba "¿La tienda está cerrada? (Verdadero/Falso)"
    Lea esta_cerrado
    Si tengo_dinero Y NO esta_cerrado Entonces
        Escriba "Puede comprar."
    Sino
        Escriba "No puede comprar."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Puede comprar solo si tiene dinero y la tienda está abierta. 🏪

---

#### 🧩 Ejercicio 5: O con NO

📌 **Condición:** `NO (tengo_tarea) O (es_fin_de_semana)`

| 📚 T (tengo tarea) | 🎮 F (fin de semana) | 🔄 NO T | 🎉 NO T O F |
|:---:|:---:|:---:|:---:|
| F | F | V | **V** |
| F | V | V | **V** |
| V | F | F | F |
| V | V | F | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Puedo_Salir_A_Jugar
Variables
    Lógico: tengo_tarea, es_fin_de_semana
Inicio
    Escriba "¿Tiene tarea pendiente? (Verdadero/Falso)"
    Lea tengo_tarea
    Escriba "¿Es fin de semana? (Verdadero/Falso)"
    Lea es_fin_de_semana
    Si NO tengo_tarea O es_fin_de_semana Entonces
        Escriba "Puede salir a jugar."
    Sino
        Escriba "Primero termine la tarea."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Puede salir si no tiene tarea o si es fin de semana. Solo se queda cuando tiene tarea y es entre semana. 📖

---

### 🟡 Nivel intermedio

#### 🧩 Ejercicio 6: Acceso a un sistema

📌 **Condición:** `password_correcta Y NO (cuenta_bloqueada)`

| 🔑 password_correcta | 🚫 cuenta_bloqueada | 🔓 NO cuenta_bloqueada | 🏁 Resultado |
|:---:|:---:|:---:|:---:|
| F | F | V | F |
| F | V | F | F |
| V | F | V | **V** |
| V | V | F | F |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Acceso_Sistema
Variables
    Lógico: password_correcta, cuenta_bloqueada
Inicio
    Escriba "¿La contraseña es correcta? (Verdadero/Falso)"
    Lea password_correcta
    Escriba "¿La cuenta está bloqueada? (Verdadero/Falso)"
    Lea cuenta_bloqueada
    Si password_correcta Y NO cuenta_bloqueada Entonces
        Escriba "Acceso concedido."
    Sino
        Escriba "Acceso denegado."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Una cuenta bloqueada nunca deja entrar, aunque la contraseña sea correcta. 🔐

---

#### 🧩 Ejercicio 7: Descuento en una tienda

📌 **Condición:** `(compra_mayor_100 Y cliente_frecuente) O compra_mayor_200`

| 🛍️ A (compra > 100) | ⭐ F (frecuente) | 💎 G (compra > 200) | A Y F | 🏷️ (A Y F) O G |
|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F |
| F | F | V | F | **V** |
| F | V | F | F | F |
| F | V | V | F | **V** |
| V | F | F | F | F |
| V | F | V | F | **V** |
| V | V | F | V | **V** |
| V | V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Calcular_Descuento
Variables
    Real: compra
    Lógico: cliente_frecuente
Inicio
    Escriba "Digite el valor de la compra:"
    Lea compra
    Escriba "¿Es cliente frecuente? (Verdadero/Falso)"
    Lea cliente_frecuente
    Si (compra > 100 Y cliente_frecuente) O (compra > 200) Entonces
        Escriba "Tiene descuento."
    Sino
        Escriba "No tiene descuento."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Hay descuento si la compra supera 100 y el cliente es frecuente, o si supera 200 sin importar lo demás. 💸

---

#### 🧩 Ejercicio 8: Aprobación de un crédito

📌 **Condición:** `(ingresos_mayores_1000 Y sin_deudas) O tiene_fiador`

| 💵 I (ingresos > 1000) | 📉 S (sin deudas) | 🤝 Fi (fiador) | I Y S | 🏦 (I Y S) O Fi |
|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F |
| F | F | V | F | **V** |
| F | V | F | F | F |
| F | V | V | F | **V** |
| V | F | F | F | F |
| V | F | V | F | **V** |
| V | V | F | V | **V** |
| V | V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Aprobar_Credito
Variables
    Real: ingresos
    Lógico: sin_deudas, tiene_fiador
Inicio
    Escriba "Digite los ingresos mensuales:"
    Lea ingresos
    Escriba "¿No tiene deudas? (Verdadero/Falso)"
    Lea sin_deudas
    Escriba "¿Tiene fiador? (Verdadero/Falso)"
    Lea tiene_fiador
    Si (ingresos > 1000 Y sin_deudas) O tiene_fiador Entonces
        Escriba "Crédito APROBADO."
    Sino
        Escriba "Crédito NEGADO."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** El fiador funciona como alternativa que no depende de los ingresos. 🙌

---

#### 🧩 Ejercicio 9: Validación de un triángulo

📌 **Condición:** `(a + b > c) Y (a + c > b) Y (b + c > a)`

📐 Llamo **X** = `a + b > c`, **Y** = `a + c > b`, **Z** = `b + c > a`.

| X | Y | Z | 🔺 Resultado |
|:---:|:---:|:---:|:---:|
| F | F | F | F |
| F | F | V | F |
| F | V | F | F |
| F | V | V | F |
| V | F | F | F |
| V | F | V | F |
| V | V | F | F |
| V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Validar_Triangulo
Variables
    Real: a, b, c
Inicio
    Escriba "Digite el lado a:"
    Lea a
    Escriba "Digite el lado b:"
    Lea b
    Escriba "Digite el lado c:"
    Lea c
    Si (a > 0) Y (b > 0) Y (c > 0) Y (a + b > c) Y (a + c > b) Y (b + c > a) Entonces
        Escriba "Los lados SÍ forman un triángulo."
    Sino
        Escriba "Los lados NO forman un triángulo."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Solo se cumple cuando las tres desigualdades son verdaderas. Se agrega la verificación de lados positivos, porque la desigualdad por sí sola no la detecta. 📏

---

#### 🧩 Ejercicio 10: Clasificación de un número

📌 **Condición:** `(es_positivo Y es_par) O (es_negativo Y es_impar)`

| ➕ P (positivo) | 2️⃣ Pa (par) | ➖ N (negativo) | 1️⃣ I (impar) | P Y Pa | N Y I | 🏁 Resultado |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | V | F | F | F | F |
| F | F | V | V | F | V | **V** |
| F | V | F | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | V | F | F | F | F |
| F | V | V | V | F | V | **V** |
| V | F | F | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | V | F | F | F | F |
| V | F | V | V | F | V | **V** |
| V | V | F | F | V | F | **V** |
| V | V | F | V | V | F | **V** |
| V | V | V | F | V | F | **V** |
| V | V | V | V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Clasificar_Numero
Variables
    Entero: n
Inicio
    Escriba "Digite un número entero:"
    Lea n
    Si (n > 0 Y n MOD 2 = 0) O (n < 0 Y n MOD 2 <> 0) Entonces
        Escriba "El número es especial."
    Sino
        Escriba "El número no es especial."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Es especial si es positivo y par, o negativo e impar. Varias filas son imposibles (ser positivo y negativo a la vez) y el cero no cumple ninguno de los dos casos. 0️⃣

---

### 🔴 Nivel avanzado

#### 🧩 Ejercicio 11: Login con múltiples condiciones

📌 **Condición original:** `usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado)`

🧱 Para evitar 32 filas, agrupo en tres bloques:
- **A** = `usuario_correcto Y password_correcta` 🔐
- **B** = `NO cuenta_bloqueada` 🚫
- **C** = `correo_verificado O telefono_verificado` 📧

La condición queda como **A Y B Y C**.

| 🔐 A (credenciales) | 🚫 B (no bloqueada) | 📧 C (verificado) | 🏁 Resultado |
|:---:|:---:|:---:|:---:|
| F | F | F | F |
| F | F | V | F |
| F | V | F | F |
| F | V | V | F |
| V | F | F | F |
| V | F | V | F |
| V | V | F | F |
| V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Login_Usuario
Variables
    Lógico: usuario_correcto, password_correcta, cuenta_bloqueada
    Lógico: correo_verificado, telefono_verificado
Inicio
    Escriba "¿El usuario es correcto? (Verdadero/Falso)"
    Lea usuario_correcto
    Escriba "¿La contraseña es correcta? (Verdadero/Falso)"
    Lea password_correcta
    Escriba "¿La cuenta está bloqueada? (Verdadero/Falso)"
    Lea cuenta_bloqueada
    Escriba "¿Verificó el correo? (Verdadero/Falso)"
    Lea correo_verificado
    Escriba "¿Verificó el teléfono? (Verdadero/Falso)"
    Lea telefono_verificado
    Si (usuario_correcto Y password_correcta) Y NO cuenta_bloqueada Y (correo_verificado O telefono_verificado) Entonces
        Escriba "Inicio de sesión EXITOSO."
    Sino
        Escriba "Inicio de sesión FALLIDO."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** El login funciona solo si las credenciales son correctas, la cuenta no está bloqueada y hay al menos una verificación completada. 🎫

---

#### 🧩 Ejercicio 12: Elegibilidad para una beca

📌 **Condición:** `(promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones)`

| 📊 Pa (≥ 8.5) | ✅ S (sin reprobadas) | 🏆 Pb (≥ 9.0) | 📰 T (publicaciones) | Pa Y S | Pb Y T | 🏁 Resultado |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | V | F | F | F | F |
| F | F | V | V | F | V | **V** |
| F | V | F | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | V | F | F | F | F |
| F | V | V | V | F | V | **V** |
| V | F | F | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | V | F | F | F | F |
| V | F | V | V | F | V | **V** |
| V | V | F | F | V | F | **V** |
| V | V | F | V | V | F | **V** |
| V | V | V | F | V | F | **V** |
| V | V | V | V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Elegibilidad_Beca
Variables
    Real: promedio
    Entero: materias_reprobadas, publicaciones
Inicio
    Escriba "Digite el promedio del estudiante:"
    Lea promedio
    Escriba "Digite el número de materias reprobadas:"
    Lea materias_reprobadas
    Escriba "Digite el número de publicaciones:"
    Lea publicaciones
    Si (promedio >= 8.5 Y materias_reprobadas = 0) O (promedio >= 9.0 Y publicaciones >= 2) Entonces
        Escriba "Es elegible para la beca."
    Sino
        Escriba "No es elegible para la beca."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Es elegible con promedio de al menos 8.5 y sin reprobadas, o con al menos 9.0 y dos publicaciones. Todo promedio ≥ 9.0 también cumple ≥ 8.5, así que algunas filas son formales. 🎓

---

#### 🧩 Ejercicio 13: Acceso a sala VIP

📌 **Condición:** `(tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores))`

| 🎟️ I (invitación) | 🔞 M (mayor) | 🪪 S (socio) | 👶 Me (con menores) | I Y M | S Y NO Me | 🏁 Resultado |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | V | F | F | **V** | **V** |
| F | F | V | V | F | F | F |
| F | V | F | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | V | F | F | **V** | **V** |
| F | V | V | V | F | F | F |
| V | F | F | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | V | F | F | **V** | **V** |
| V | F | V | V | F | F | F |
| V | V | F | F | **V** | F | **V** |
| V | V | F | V | **V** | F | **V** |
| V | V | V | F | **V** | **V** | **V** |
| V | V | V | V | **V** | F | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Acceso_Sala_VIP
Variables
    Lógico: tiene_invitacion, es_mayor, es_socio, acompanado_menores
Inicio
    Escriba "¿Tiene invitación? (Verdadero/Falso)"
    Lea tiene_invitacion
    Escriba "¿Es mayor de edad? (Verdadero/Falso)"
    Lea es_mayor
    Escriba "¿Es socio del club? (Verdadero/Falso)"
    Lea es_socio
    Escriba "¿Está acompañado de menores? (Verdadero/Falso)"
    Lea acompanado_menores
    Si (tiene_invitacion Y es_mayor) O (es_socio Y NO acompanado_menores) Entonces
        Escriba "Puede entrar a la sala VIP."
    Sino
        Escriba "No puede entrar a la sala VIP."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** Entra quien tiene invitación y es mayor, o quien es socio y no viene acompañado de menores. Un socio con menores queda fuera, pero una persona con invitación y mayor de edad entra aunque venga con menores. 🥂

---

#### 🧩 Ejercicio 14: Contraseña segura

📌 **Condición:** `longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial`

🔒 Son cuatro variables (16 combinaciones), pero como todo va unido por **Y**, solo una fila da Verdadero.

| 📏 longitud_ok | 🔠 mayúscula | 🔢 número | ✨ especial | 🏁 Resultado |
|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F |
| ... | ... | ... | ... | F |
| F | V | V | V | F |
| V | F | V | V | F |
| V | V | F | V | F |
| V | V | V | F | F |
| **V** | **V** | **V** | **V** | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Validar_Contrasena
Variables
    Entero: longitud
    Lógico: tiene_mayuscula, tiene_numero, tiene_especial
Inicio
    Escriba "Digite la longitud de la contraseña:"
    Lea longitud
    Escriba "¿Tiene al menos una mayúscula? (Verdadero/Falso)"
    Lea tiene_mayuscula
    Escriba "¿Tiene al menos un número? (Verdadero/Falso)"
    Lea tiene_numero
    Escriba "¿Tiene al menos un carácter especial? (Verdadero/Falso)"
    Lea tiene_especial
    Si (longitud >= 8) Y tiene_mayuscula Y tiene_numero Y tiene_especial Entonces
        Escriba "Contraseña SEGURA."
    Sino
        Escriba "Contraseña NO segura."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** La contraseña es segura solo si cumple los cuatro requisitos. Con que falle uno, ya no lo es. 🛡️

---

#### 🧩 Ejercicio 15: Alerta de temperatura

📌 **Condición:** `(temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte)`

| 🥵 a (temp > 40) | 💧 b (humedad > 80) | 🥶 c (temp < 0) | 🌬️ d (viento fuerte) | a Y b | c Y d | 🏁 Resultado |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| F | F | F | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | V | F | F | F | F |
| F | F | V | V | F | V | **V** |
| F | V | F | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | V | F | F | F | F |
| F | V | V | V | F | V | **V** |
| V | F | F | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | V | F | F | F | F |
| V | F | V | V | F | V | **V** |
| V | V | F | F | V | F | **V** |
| V | V | F | V | V | F | **V** |
| V | V | V | F | V | F | **V** |
| V | V | V | V | V | V | **V** |

<details>
<summary>💻 Pseudocódigo</summary>

```
Algoritmo Alerta_Temperatura
Variables
    Real: temperatura, humedad
    Lógico: viento_fuerte
Inicio
    Escriba "Digite la temperatura (°C):"
    Lea temperatura
    Escriba "Digite la humedad (%):"
    Lea humedad
    Escriba "¿Hay viento fuerte? (Verdadero/Falso)"
    Lea viento_fuerte
    Si (temperatura > 40 Y humedad > 80) O (temperatura < 0 Y viento_fuerte) Entonces
        Escriba "¡ALARMA ACTIVADA!"
    Sino
        Escriba "Sin alarma."
    Fin_Si
Fin
```

</details>

💡 **Conclusión:** La alarma se activa con calor extremo y humedad alta, o con frío extremo y viento fuerte. Temperatura mayor a 40 y menor a 0 no pueden darse a la vez, así que las filas donde *a* y *c* son verdaderas juntas son formales. 🌡️

---

## 💭 Reflexión final

Lo más difícil no fue el resultado final, sino ordenar bien las combinaciones y no olvidar ninguna para que quedaran bien. Con cuatro variables, una fila mal escrita cambia todo. Agrupar variables (como en el ejercicio 11) y descartar filas que no se dan en la realidad hace el trabajo manejable sin perder rigor.

🚦 Las condiciones son el punto donde un programa decide qué hacer, y un error ahí puede dejar entrar a quien no debía o bloquear a quien sí. Escribir la tabla antes del código funciona como prueba previa: cada fila es un caso que el programa debe manejar bien.

