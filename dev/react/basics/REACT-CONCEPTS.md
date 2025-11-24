# Introducción a React

## ¿Qué es React?

- **React es una librería**, no un framework.
- Se utiliza principalmente para construir interfaces de usuario (UI).
- Se instala como una **dependencia** y se importa en el proyecto;  
  a React no le importa demasiado la estructura de carpetas, mientras pueda ser importado correctamente.

---

![Componentes en React](../../../assets/react/page-components.png)

## JSX

- La sintaxis que usa React se llama **JSX**.
- JSX **se parece a HTML**, pero **no es HTML**: es una extensión de JavaScript que luego se transforma a llamadas de React.
- Los componentes de React **retornan JSX**, no HTML puro.

---

## Virtual DOM

- React maneja un **Virtual DOM**, que es una representación en memoria del DOM real.
- Cuando hay cambios en el estado o las props:
  - React actualiza primero el Virtual DOM.
  - Compara la versión nueva con la anterior.
  - Aplica solo los cambios necesarios en el **DOM físico/real**.

Esto hace que las actualizaciones sean más eficientes.

---

## Componentes, Props y Hooks

- Un componente es una **función (o clase)** que recibe datos y retorna JSX.
- Los componentes pueden recibir **propiedades (props)**:
  - Son los datos que cambian entre un render y otro.
- React tiene **hooks**, que son funciones especiales para:
  - Manejar **estado** (`useState`).
  - Ejecutar efectos secundarios (`useEffect`).
  - Y muchas otras cosas.
- No es necesario usar hooks en todos los componentes, solo en los que lo requieran.

---

## Ejemplo de componente con `useState`

```jsx
import { useState } from "react";

export const Counter = () => {
  const [count, setCount] = useState(0);

  const handleChange = () => {
    // Forma segura de actualizar el estado basado en el valor anterior
    setCount((prevCount) => prevCount + 1);
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={handleChange}>Click</button>
    </div>
  );
};
```
