Esta web esta hecha con fines educativos

# Elite Fútbol Kits — Tienda Online & Panel de Gestión

Aplicación web full-stack desarrollada para **Elite Fútbol Kits** (`@elitefutbol_kits`), un proyecto de venta de camisetas de fútbol retro y de temporada actual.

> 📌 **Estado del proyecto:** Funcional en entorno local y actualmente en fase final de preparación para su despliegue en servidor.

---

## 💡 Historia y propósito del proyecto
Este proyecto nace de una iniciativa personal que comencé con 15 años gestionando pedidos de forma manual y a través de Instagram con proveedor directo. Con el objetivo de facilitar el proceso de compra a mis clientes habituales y, al mismo tiempo, aplicar lo aprendido en desarrollo web uniendo dos de mis pasiones (la programación y el fútbol), construí esta plataforma desde cero apoyándome en herramientas de desarrollo moderno e IA para acelerar el prototipado y estructurar la lógica.

---

## ⚙️ Funcionalidades principales

### 1. Tienda Online (Frontend)
* **Catálogo dinámico:** Carga en tiempo real los productos disponibles desde el servidor, mostrando modelos orientativos en stock.
* **Cesta de la compra persistente:** Gestión de productos y cantidades almacenada en el navegador mediante `localStorage`.
* **Checkout directo por WhatsApp:** Al finalizar el pedido, la web genera automáticamente un mensaje estructurado con el resumen de la cesta y redirige a WhatsApp para concretar talla, personalización (nombre y dorsal) o encargar modelos fuera de catálogo.

### 2. Panel de Administración (`admin.html`)
* **Gestión de inventario:** Permite añadir nuevas camisetas, eliminar productos agotados y clasificar el catálogo por categorías.
* **Subida de imágenes:** Integración con el backend para almacenar las fotografías de cada camiseta directamente en el servidor.

---

## 🛠️ Tecnologías utilizadas
* **Frontend:** HTML5, CSS3 (Flexbox & Grid), JavaScript Vanilla (`Fetch API`, `localStorage`).
* **Backend:** Node.js, Express, Multer (gestión de subida de archivos).
* **Persistencia de datos:** Sistema basado en archivos JSON (`stock.json`).

---

## 📂 Estructura del proyecto

```text
proyectoEFK-root/
├── files/                  # Frontend público de la tienda
│   ├── index.html          # Página principal y catálogo
│   ├── style.css           # Estilos y diseño responsive
│   ├── script.js           # Lógica de catálogo, carrito y enlace a WhatsApp
│   └── img/                # Logotipos e identidad visual
│
└── proyectoEFK/            # Backend y panel de administración
    ├── server.js           # Servidor Node.js / Express y endpoints de la API
    ├── admin.html          # Interfaz de gestión de stock
    ├── stock.json          # Base de datos del inventario
    ├── package.json        # Dependencias del proyecto
    └── uploads/            # Imágenes del catálogo subidas desde el panel
