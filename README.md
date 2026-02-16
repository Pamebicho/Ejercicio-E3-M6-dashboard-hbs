🛠️ E3-M6 — Servidor Express con Handlebars (HBS)

Aplicación desarrollada con Node.js y Express que combina contenido estático y renderizado dinámico mediante el motor de plantillas Handlebars (HBS).

El proyecto demuestra el uso profesional de:

Middleware para archivos estáticos

Motor de vistas

Parciales reutilizables

Condicionales

Listas anidadas

Helpers personalizados

🎯 Objetivo del Proyecto

Construir un servidor web capaz de:

Servir contenido estático.

Generar vistas dinámicas desde el backend.

Aplicar lógica condicional en plantillas.

Reutilizar componentes mediante parciales.

Extender Handlebars con helpers personalizados.

🧱 Arquitectura General

El flujo del sistema es el siguiente:

Cliente (Navegador)
↓
Servidor Express
↓
Motor de Plantillas (HBS)
↓
HTML Renderizado

📂 Estructura del Proyecto
E3-M6-dashboard-hbs/
│
├── app.js
├── package.json
├── package-lock.json
├── .gitignore
│
├── public/
│ ├── index.html
│ └── style.css
│
└── views/
├── perfil.hbs
├── dashboard.hbs
└── partials/
├── header.hbs
└── footer.hbs

⚙️ Configuración del Servidor
1️⃣ Archivos Estáticos

Se utiliza:

app.use(express.static(path.join(\_\_dirname, "public")));

Permite servir directamente:

http://localhost:3000/

2️⃣ Motor de Vistas

Configuración del motor Handlebars:

app.set("view engine", "hbs");

Las vistas se renderizan mediante:

res.render("nombreVista", data);

3️⃣ Parciales (Reutilización de Componentes)

Registro de parciales:

hbs.registerPartials(path.join(\_\_dirname, "views/partials"));

Permite reutilizar componentes como:

{{> header}}
{{> footer}}

4️⃣ Condicionales y Listas

Se utilizan estructuras como:

{{#if condition}}
{{/if}}

{{#each collection}}
{{/each}}

Permitiendo renderizado dinámico basado en datos del servidor.

5️⃣ Helper Personalizado

Se implementó el helper priorityClass:

hbs.registerHelper("priorityClass", function(priority) {
if (priority === "alta") return "priority-high";
if (priority === "media") return "priority-medium";
return "priority-low";
});

Su función es asignar estilos según prioridad de tareas.

📌 Rutas Disponibles
Ruta Descripción
/ Página estática inicial
/perfil Vista dinámica simple
/dashboard Dashboard dinámico avanzado
🚀 Instalación

Clonar repositorio:

git clone <https://github.com/Pamebicho/Ejercicio-E3-M6-dashboard-hbs>

Instalar dependencias:

npm install

Ejecutar servidor en modo desarrollo:

npm run dev

Servidor disponible en:

http://localhost:3000
