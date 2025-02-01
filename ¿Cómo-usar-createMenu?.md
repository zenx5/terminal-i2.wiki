# ¿Cómo usar `createMenu`?

## Sintaxis
```javascript
import { createMenu } from 'terminal-i2';

const menu = createMenu(config);
```

## Descripción
Este es el método que te permite crear los menús interactivos. Retorna una instancia de `Menu` con la cual puedes invocar algunos métodos para configurar la interfaz de tu menú como quieras.
Entre los métodos que puedes ejecutar desde esta instancia estan:
- `head`: Define el título del menú.
- `item`: Define una opción simple que retorna la posición del item.
- `input`: Define una opción con entrada de texto.
- `bool`: Define una opción con dos opciones toggleables.
- `select`: Define una opción con un selector que permite escoger entre _n_ valores.
- `number`: Define una opción con un input exclusivo para números.
- `custom`: Define tu propia opción, y establece tu mismo el comportamiento.

## Objecto de Configuración
```javascript
const defaultOptionsMenu:typeOptionsMenu = {
    title: "",
    options: [],
    markedOption: 1,
    colorTitle: "green",
    colorOption: "white",
    bgColorOption: "",
    colorOptionHover: "red",
    bgColorOptionHover: "bgYellow"
}
```
### Tipado
* Objecto de Configuración
  ```typescript
  type typeOptionsMenu = {
      title?: string,
      options?: typeOption[],
      markedOption?: number,
      colorTitle?: string,
      colorOption?: string,
      bgColorOption?: string,
      colorOptionHover?: string,
      bgColorOptionHover?: string
  }

* Objecto de Opciones
  ```typescript
  type typeOptionCustom = 0
  type typeOptionLabel = 1
  type typeOptionInput = 2
  type typeOptionBool = 3
  type typeOptionSelect = 4
  type typeOptionNumber = 5

  type typeOption = {
      label: string
      type: typeOptionCustom | typeOptionLabel | typeOptionInput | typeOptionBool | typeOptionSelect | typeOptionNumber
      value?: any
      name?: string
  }

