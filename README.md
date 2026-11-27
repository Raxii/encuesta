# Encuesta de la clase — Laboratorio 1

Programación Integrativa de Componentes Web · Unidad 2: React.

## Cómo ejecutar

Requisitos: Node.js 22 LTS (22.12 o superior dentro de la rama 22) y npm.

Desde la carpeta `encuesta`, abrir una terminal y ejecutar:

```bash
npm install
npm run dev
```

Abrir la dirección que Vite indica en la terminal (habitualmente http://localhost:5173).

## Alcance

Paso 4: tres paneles apilados (Registro, Preguntas y Administración), ocho componentes en `src/components` y datos originales del kit en `src/data/questions.js`. Solo `App.jsx` importa las preguntas. `Panel` y `QuestionCard` componen contenido mediante `children`. Las opciones están escritas explícitamente, sin `map`. Los formularios no guardan ni envían información; los botones son de tipo `button` y no tienen manejadores. No se utiliza estado ni rutas.

## Verificación antes de entregar

- Revisar que los tres paneles y las tres preguntas aparezcan.
- Comprobar que cada etiqueta enfoca o activa su control.
- Revisar Accessibility en DevTools: nombre del correo, descripción de ayuda, nombre de cada pregunta y descripción del progreso.
- Comprobar que la consola no tenga errores ni avisos.
- Probar `npm install` y `npm run dev` desde una copia recién clonada.

## Declaración de uso de IA

Se utilizó ChatGPT para generar una propuesta de implementación del Laboratorio 1, a partir del enunciado, los datos proporcionados por el docente y la guía de React de clase. Se solicitó mantener JSX, props, children, componentes funcionales y accesibilidad ARIA, sin adelantar estado ni eventos. La propuesta reorganiza el paso 3 en archivos independientes, conserva los datos originales y agrega los paneles, opciones y formulario de administración. Los estilos CSS son una propuesta de presentación.

Cambios y pruebas realizados personalmente por el estudiante: completar esta parte con los cambios y verificaciones que efectivamente realice antes de entregar.
