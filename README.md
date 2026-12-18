# Emotio
Bienvenido/a a Emotio, una aplicación para registrar emociones y realizar otras actividades para trabajar la inteligencia emocional. Es un proyecto dentro de la asignatura de Lenguajes de Marca y Sistemas de Gestión de la Información, para el Grado Superior de Desarrollo de Aplicaciones Web (DAW) en La Salle FP Online.

<img width="240" height="240" alt="bubble" src="https://github.com/user-attachments/assets/236ddad4-16e9-4783-b957-05ee2b2aa92c" />
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/aef6dd04-da25-4fce-9fbc-63bd1658ca17" />

## Tarea 1: Planificación, arquitectura y documentación
Aquí se definirá el concepto de la aplicación rellenando la siguiente tabla técnica de planificación:

| Requisitos | Encabezado 2 |
|--------------|--------------|
| Temática       | Registro de emociones y otras actividades para trabajar la inteligencia emocional.|
| Objetivo       | Permitir al usuario registrar sus emociones junto con un emoticono, a través de un calendario, entender y regular sus emociones con otras actividades.|
| Tarjet       | Abierto a todas las personas que quieran trabajar en sí mismas y autoconocerse.|
| Alcance       | Nacional o hispanohablante, se realizará en español solamente.|
| Nombre del sitio      | Emotio |
| Logo del sitio       | Burbujas |
| Paleta de colores      | Primario: #f6ccd7 , los demás se pueden observar en la imagen de arriba |
| Nombre y URL API externa      | [https://cdn.jsdelivr.net/gh/GomezMig03/MotivationalAPI/es.json](https://cdn.jsdelivr.net/gh/GomezMig03/MotivationalAPI/es.json) |
| Tipografía títulos       | "Quicksand", "Segoe UI", sans-serif (h1: 2rem - 32px , h2: 1.5rem - 24px , h3: 1.125rem - 18px |
| Tipografía secundaria      | "Nunito", "Segoe UI", sans-serif (body: 1rem - 16px) |
| Repositorio GitHub     | [https://github.com/paolafucheng/Emotio.git](https://github.com/paolafucheng/Emotio.git)|
| Despliegue Vercel      | [https://emotio-calendar.vercel.app](https://emotio-calendar.vercel.app) |

Además, he de destacar que se ha trabajado con un control de versiones de Git y Github, realizando aproximadamente 10 o más commits.

### Estructura del proyecto
El proyecto está organizado en diferentes carpetas para facilitar la distribución y el mantenimiento de los archivos.

```text
/
├── index.html
├── diario.html
├── herramientas.html
├── contacto.html
├── registro.html
├── README.md
│
├── css/
│   └── styles.css
│
├── js/
│   ├── main.js
│   ├── api.js
│   ├── diario.js
│   └── formularios.js
│
└── assets/
```

**Descripción de los archivos**
- **HTML:** contiene las diferentes páginas de la aplicación.
- **css/styles.css:** contiene los estilos y el diseño visual.
- **js/main.js:** gestiona las funcionalidades generales.
- **js/api.js:** gestiona las conexiones y consultas a APIs.
- **js/diario.js:** contiene la lógica relacionada con el diario emocional.
- **js/formularios.js:** gestiona la validación y el funcionamiento de los formularios.
- **assets/:** almacena imágenes, iconos y otros recursos gráficos.

### Boceto o esquema del diseño mobile
<img width="1080" height="1920" alt="Emotio - Mobile" src="https://github.com/user-attachments/assets/4b236fdd-4e8e-4487-b4aa-2c25ae04361f" />
[Link para ver el Boceto Mobile completo en Canva](https://canva.link/xqp64nf48ufvtbv)

### Boceto o esquema del diseño para escritorio
<img width="2560" height="1664" alt="Emotio - Desk" src="https://github.com/user-attachments/assets/22f11e4e-164b-4f72-9044-0568b4d4712f" />
[Link para ver el Boceto Desktop completo en Canva](https://canva.link/k73n81pchc5ucg2)

### Funcionamiento de la web
- **Inicio:** es el landing page de la app, para que te unas a Emotio.
- **Diario:** en el signo (+) se añaden registros con fecha, título, emoción, logro y agradecimiento del día. Los registros se ven del más reciente al más antiguo, se pueden filtrar por emociones y hacer una búsqueda con palabras claves.
- **Herramientas:** contiene la rueda de las emociones, para conocerlas e indentificarlas de manera apropiada. Además, tiene recursos para descar como:
  - Técnicas de respiración
  - Semáforo emocional
  - Nube de los sueños
  - Árbol de fortalezas
  - Tarta de la vida
- **Contáctanos:** para comunicarse con el creador y administrador de la app para dudas, sugerencias o errores.
- **Iniciar sesión:** necesario para conectarse y registrar en el diario.

[Vídeo de demostración de la app](https://canva.link/bhd2si3yvs8pwa4)

<img width="1440" height="900" alt="Screenshot 2026-12-18 at 23 25 28" src="https://github.com/user-attachments/assets/69750742-b8a4-4925-a18e-d6af849d2c2d" />
<img width="1440" height="900" alt="Screenshot 2026-12-18 at 23 25 38" src="https://github.com/user-attachments/assets/3c5710b8-ad4e-456f-9e64-ed16d3272188" />
<img width="1440" height="900" alt="Screenshot 2026-12-18 at 23 25 47" src="https://github.com/user-attachments/assets/f9cd8bbf-132a-43d1-9fee-fd819a25c977" />
<img width="1440" height="900" alt="Screenshot 2026-12-18 at 23 25 58" src="https://github.com/user-attachments/assets/19d08e19-ccd7-4b43-85ba-765988472bed" />
<img width="1440" height="900" alt="Screenshot 2026-12-18 at 23 26 07" src="https://github.com/user-attachments/assets/07416920-87b5-476b-a66f-50c9d8a99ecc" />
<img width="1440" height="900" alt="Screenshot 2026-12-18 at 23 26 16" src="https://github.com/user-attachments/assets/fce9903a-70a7-4a86-85db-f7e9bc4206a7" />

## Declaración Transparente de IA
Utilicé la IA para ayudarme en el código de styles.css, ya que se me dificulta entender la parte responsive. Además, Claude fue quién me dio la API, la cual es [https://cdn.jsdelivr.net/gh/GomezMig03/MotivationalAPI/es.json](https://cdn.jsdelivr.net/gh/GomezMig03/MotivationalAPI/es.json) y al principio me dio una errónea que era: sp de Spain en vez de es de España.

## Bibliografía
- [https://psicologiaymente.com/psicologia/juegos-inteligencia-emocional-adultos](https://psicologiaymente.com/psicologia/juegos-inteligencia-emocional-adultos)
- [https://cdn.jsdelivr.net/gh/GomezMig03/MotivationalAPI/es.json](https://cdn.jsdelivr.net/gh/GomezMig03/MotivationalAPI/es.json)

Hecho por: Paola Fucheng