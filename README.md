# 🚀 Guía Paso a Paso: Programación Orientada a Objetos (POO) en JavaScript

Esta guía está pensada para **aprender POO en JavaScript desde cero**, sin dar nada por supuesto. Cada sección explica **qué hacer**, **por qué se hace** y **cómo ejecutar el código** para ver resultados en la consola del navegador.

---

## 🎯 Objetivo del Proyecto

Al finalizar esta guía, serás capaz de:

- Entender qué es un objeto en JavaScript
- Crear objetos de **tres formas distintas**
- Comprender y aplicar los **4 pilares de la POO**
- Invocar métodos correctamente desde JavaScript
- Visualizar resultados usando la **consola del navegador**

---

## 📂 Estructura del Proyecto

Antes de comenzar, crea una carpeta para el proyecto con la siguiente estructura:

```text
.
├── index.html          # Punto de entrada del proyecto
├── 01-creacion.js      # Formas de crear objetos
├── 02-pilares.js       # Ejemplos de los pilares de la POO
└── README.md           # Esta guía
```

---

## 🧩 Paso 1: Configurar el archivo `index.html`

Este archivo se usará **solo para cargar los scripts** y ver los resultados en la consola.

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <title>POO en JavaScript</title>
  </head>
  <body>
    <h1>POO en JavaScript</h1>

    <!-- Scripts del proyecto -->
    <script src="01-creacion.js"></script>
    <script src="02-pilares.js"></script>
  </body>
</html>
```

📌 **Importante:**

- El orden de los `<script>` importa
- Todo se mostrará usando `console.log()`

---

## 🧱 Paso 2: Creación de Objetos – Las 3 Formas

Trabajaremos ahora en el archivo `01-creacion.js`.

---

### 🔹 A. Objetos Literales

👉 Se usan cuando necesitamos **un solo objeto** con datos y comportamiento.

```javascript
const usuario = {
  nombre: 'Ana',
  saludar() {
    console.log(`Hola, soy ${this.nombre}`);
  },
};
```

#### ▶️ Cómo usarlo

```javascript
usuario.saludar();
```

🧠 `this` hace referencia al objeto que ejecuta el método.

---

### 🔹 B. Funciones Constructoras (forma clásica)

👉 Se utilizaban antes de ES6 para crear múltiples objetos similares.

```javascript
function Persona(nombre) {
  this.nombre = nombre;
}

Persona.prototype.saludar = function () {
  console.log(`Hola, soy ${this.nombre}`);
};
```

#### ▶️ Cómo crear un objeto

```javascript
const persona1 = new Persona('Carlos');
persona1.saludar();
```

📌 `new`:

- Crea un nuevo objeto
- Asigna `this`
- Retorna la instancia

---

### 🔹 C. Clases Modernas (ES6+)

👉 Es la forma recomendada actualmente.

```javascript
class PersonaModerna {
  constructor(nombre) {
    this.nombre = nombre;
  }

  saludar() {
    console.log(`Hola, soy ${this.nombre}`);
  }
}
```

#### ▶️ Cómo instanciar una clase

```javascript
const persona2 = new PersonaModerna('Lucía');
persona2.saludar();
```

---

## 🏛️ Paso 3: Los 4 Pilares de la POO

Ahora trabajaremos en el archivo `02-pilares.js`.

---

### 1️⃣ Abstracción

👉 Consiste en representar entidades del mundo real con **propiedades y métodos relevantes**, ignorando lo innecesario.

```javascript
class Heroe {
  atacar() {
    console.log('El héroe ataca');
  }
}
```

🧠 No importa _cómo_ ataca, solo que puede hacerlo.

---

### 2️⃣ Encapsulamiento

👉 Protege el estado interno del objeto.

```javascript
class HeroeSeguro {
  #vida = 100; // Propiedad privada

  recibirDanio(puntos) {
    this.#vida -= puntos;
    console.log(`Vida restante: ${this.#vida}`);
  }
}
```

#### ▶️ Uso correcto

```javascript
const heroe = new HeroeSeguro();
heroe.recibirDanio(20);
```

🚫 Esto NO es válido:

```javascript
heroe.#vida; // Error
```

---

### 3️⃣ Herencia

👉 Permite reutilizar código usando `extends`.

```javascript
class Guerrero extends HeroeSeguro {
  atacar() {
    console.log('¡Ataque con espada! ⚔️');
  }
}
```

#### ▶️ Ejecución

```javascript
const guerrero = new Guerrero();
guerrero.atacar();
guerrero.recibirDanio(30);
```

---

### 4️⃣ Polimorfismo

👉 Un mismo método puede comportarse distinto según la clase.

```javascript
class Mago extends HeroeSeguro {
  atacar() {
    console.log('¡Lanzando hechizo de fuego! 🔥');
  }
}
```

#### ▶️ Comparación

```javascript
const guerrero = new Guerrero();
const mago = new Mago();

guerrero.atacar();
mago.atacar();
```

🧠 Ambos responden a `atacar()`, pero de forma distinta.

---

## ▶️ Paso 4: Ejecutar el Proyecto

1. Abre `index.html` en tu navegador
2. Presiona **F12** o **Ctrl + Shift + I**
3. Ve a la pestaña **Console**
4. Observa los resultados de cada `console.log()`

---

## 🧪 Desafío Final

👉 Crea una clase `Arquero` que:

- Herede de `HeroeSeguro`
- Tenga su propio método `atacar()`
- Use un mensaje distinto (ej: arco y flecha 🏹)

💡 Pista:

```javascript
class Arquero extends HeroeSeguro {
  atacar() {
    console.log('¡Disparo con arco! 🏹');
  }
}
```

---

## ✅ Conclusión

Esta guía muestra cómo JavaScript implementa la POO usando **prototipos**, **clases modernas** y **buenas prácticas**. Dominar estos conceptos es clave para trabajar con frameworks como **React**, **Angular** o **Node.js**.

📘 Practica, rompe el código y experimenta. Así se aprende JavaScript de verdad 🚀
