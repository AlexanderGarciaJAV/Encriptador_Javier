# Encriptador de texto web (HTML, CSS y JavaScript)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Demo-222222?logo=githubpages&logoColor=white)

> Challenge de Oracle Next Education (ONE) - Alura Latam.

**Demo en vivo:** [alexandergarciajav.github.io/Encriptador_Javier](https://alexandergarciajav.github.io/Encriptador_Javier/)

## Descripción

Aplicación web de una sola página que encripta y desencripta texto mediante sustitución de vocales. Funciona completamente en el navegador, sin dependencias ni paso de compilación.

## Funcionalidades

- Encriptación por sustitución: `e` por `enter`, `i` por `imes`, `a` por `ai`, `o` por `ober` y `u` por `ufat`.
- Desencriptación con las reglas inversas.
- Validación de entrada: solo letras minúsculas sin acentos, con mensajes de error temporales.
- Copiar el resultado al portapapeles con un clic.
- Botones habilitados o deshabilitados según el contenido del campo.
- Diseño responsivo con media queries y botón flotante para volver al inicio en pantallas pequeñas.

## Tecnologías

- HTML5, CSS3 y JavaScript sin frameworks
- Font Awesome 6.2 (íconos) y Google Fonts (tipografía Amatic SC), cargados por CDN

## Estructura del proyecto

```text
.
|-- index.html     # Estructura de la página
|-- style.css      # Estilos y diseño responsivo
|-- main.js        # Lógica de encriptado, validación y copiado
|-- imagenes/      # Recursos gráficos e ícono
```

## Cómo ejecutarlo

No requiere instalación. Abre `index.html` en el navegador o usa la demo en vivo. Para servirlo localmente:

```bash
git clone https://github.com/AlexanderGarciaJAV/Encriptador_Javier.git
cd Encriptador_Javier
python -m http.server 8000
```

Luego visita `http://localhost:8000`.

## Ejemplo

```text
Entrada:  hola mundo
Salida:   hoberlai mufatndober
```

## Consideraciones

Es un ejercicio de aprendizaje: la sustitución de vocales no es un método de cifrado seguro y no debe usarse para proteger información sensible.

## Lo que aprendí

- Manipular el DOM y validar entradas con expresiones regulares.
- Construir una interfaz responsiva con CSS y media queries.
- Publicar un sitio estático con GitHub Pages.

## Autor

**Javier Alexander García Mariño** - Desarrollador full-stack

- Portafolio: [alexandergarciajav.github.io/CVJavierGarcia](https://alexandergarciajav.github.io/CVJavierGarcia/)
- LinkedIn: [linkedin.com/in/javieralexandergarcia](https://www.linkedin.com/in/javieralexandergarcia)
- GitHub: [AlexanderGarciaJAV](https://github.com/AlexanderGarciaJAV)
- Correo: javiergarcia200418@gmail.com
