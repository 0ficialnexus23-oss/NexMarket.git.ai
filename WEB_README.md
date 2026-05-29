# NexMarket Web Interface - Documentación

## 📋 Descripción General

NexMarket proporciona una interfaz web completa y moderna para navegar, buscar y explorar un marketplace de segunda mano. La interfaz incluye varias páginas HTML optimizadas para dispositivos de escritorio, tablet y móvil.

## 📁 Archivos HTML

### 1. **index.html** - Página Principal / Marketplace
- **Descripción**: Landing page y tienda principal de NexMarket
- **Funcionalidades**:
  - Búsqueda en tiempo real de productos
  - Filtrado por categorías (9 categorías diferentes)
  - Visualización de grid de productos responsivo
  - Modal de detalle de producto
  - Sistema de favoritos (localStorage)
  - Estadísticas de plataforma (50K+ productos, 12K+ vendedores)
  - Navbar sticky con acciones rápidas
  - Footer con enlaces de navegación
- **Componentes**:
  - Hero section con CTA
  - Categorías scrollables
  - Product cards (imagen, badge, favorito, título, precio, ubicación)
  - Modal de detalle con información del vendedor
  - Footer con 4 secciones + redes sociales

### 2. **about.html** - Acerca de NexMarket
- **Descripción**: Página de información sobre la empresa
- **Secciones**:
  - Misión y visión de NexMarket
  - 6 valores principales (Confianza, Velocidad, Sostenibilidad, etc.)
  - Estadísticas de la plataforma (50K+ productos, 80K+ usuarios)
  - Equipo (4 miembros con roles y descripciones)
  - Timeline de hitos históricos (6 eventos)
  - CTA para ir a marketplace
- **Características**:
  - Diseño responsivo
  - Cards de valores con hover effect
  - Timeline visual con íconos
  - Gradiente de colores (cyan/magenta)

### 3. **contact.html** - Contacto y Soporte
- **Descripción**: Página para contactar con NexMarket
- **Secciones**:
  - Formulario de contacto (nombre, email, asunto, mensaje)
  - 4 tarjetas de contacto (Email, Teléfono, Oficina, Horarios)
  - Enlaces a redes sociales (Facebook, Twitter, Instagram, LinkedIn, WhatsApp)
  - Sección FAQ con 6 preguntas frecuentes acordeón
- **Funcionalidades**:
  - Formulario interactivo (validación HTML5)
  - FAQ expandibles/colapsables
  - Campos de contacto múltiples (email, teléfono, ubicación)
  - Horarios de atención

### 4. **faq.html** - Preguntas Frecuentes
- **Descripción**: Centro de conocimiento con preguntas frecuentes organizadas
- **Categorías**:
  - Para Compradores (5 preguntas)
  - Para Vendedores (5 preguntas)
  - Seguridad (4 preguntas)
  - Pagos y Facturación (3 preguntas)
  - Soporte Técnico (4 preguntas)
- **Funcionalidades**:
  - Búsqueda en tiempo real de preguntas
  - Filtrado por categoría
  - Acordeón expandible para respuestas
  - 21 preguntas en total con respuestas completas
  - CTA para contactar soporte

### 5. **terms.html** - Términos y Condiciones
- **Descripción**: Documento legal con términos de servicio
- **Secciones**:
  - Introducción
  - Uso del Servicio (elegibilidad, conducta, cumplimiento legal)
  - Cuentas y Registro
  - Contenido y Transacciones
  - Responsabilidades (Vendedor, Comprador, NexMarket)
  - Privacidad y Datos
  - Limitación de Responsabilidad
  - Terminación de Cuenta
  - Cambios en Términos
  - Contacto Legal
- **Características**:
  - Tabla de contenidos con enlaces internos
  - Estructura legal profesional
  - Links de contacto para consultas

## 🎨 Diseño y Estilos

### Paleta de Colores
- **Primario**: `#00d9ff` (Cyan) - CTA, acentos
- **Secundario**: `#ff1493` (Magenta) - Gradientes, destacados
- **Acento**: `#ffd700` (Gold) - Estrellas, ratings
- **Fondo Oscuro**: `#0a0a0a` (Principal)
- **Fondo Superficies**: `#121212` (Cards)
- **Texto Primario**: `#ffffff` (Blanco)
- **Texto Secundario**: `#b0b0b0` (Gris claro)
- **Bordes**: `rgba(255,255,255,0.05)` (Glass-morphism)

### Tipografía
- **Headings**: Poppins (600, 700, 800)
- **Body**: Inter (300, 400, 500, 600, 700)
- **Tamaños**:
  - H1: 48px
  - H2: 32px
  - H3: 18-20px
  - Body: 14-16px

### Breakpoints Responsivos
- **Mobile**: < 640px
- **Tablet**: 640px - 1000px
- **Desktop**: > 1000px

### Características CSS
- CSS Grid para layouts
- Flexbox para componentes
- Glass-morphism (backdrop-filter)
- Gradientes lineales
- Animaciones suaves (transitions 0.3s)
- Hover effects en botones e interactivos

## 🔧 Funcionalidades JavaScript

### index.html
```javascript
- renderProducts()        // Renderiza grid de productos
- toggleFavorite()       // Agrega/quita favoritos (localStorage)
- openModal()           // Abre detalles de producto
- closeModal()          // Cierra modal
- setupEventListeners() // Configura eventos
- filterByCategory()    // Filtra por categoría
```

### contact.html / faq.html
```javascript
- toggleFaq()           // Abre/cierra respuestas FAQ
- filterFaqs()         // Busca en FAQs
- filterByCategory()   // Filtra por categoría
- handleSubmit()       // Maneja envío de formulario
```

## 📱 Características Responsivas

### Mobile (< 640px)
- Layout de 1 columna
- Tipografía reducida
- Buttons full-width
- Padding reducido
- Hero con stack vertical

### Tablet (640px - 1000px)
- Layout de 2 columnas para productos
- Navegación adaptada
- Espaciado intermedio
- Grid products: 2 cols

### Desktop (> 1000px)
- Layout óptimo de 3 columnas
- Navegación horizontal completa
- Máximo ancho de 1400px
- Grid products: 3 cols

## 💾 Almacenamiento Local

### localStorage
```javascript
// Favoritos
nex_favorites: [productId1, productId2, ...]
```

## 🚀 Cómo Usar

### Abrir Páginas Localmente
1. Descarga o clona el repositorio
2. Abre `index.html` en tu navegador
3. Navega entre páginas usando los enlaces en la barra de navegación

### Navegar Entre Páginas
- **Header Navigation**: Inicio, Acerca de, Contacto, FAQ
- **Footer Links**: Enlaces a todas las secciones
- **Internal Links**: Entre páginas relacionadas

### Funcionar Offline
- Todas las páginas funcionan sin servidor
- Las imágenes son de Unsplash (requieren internet)
- localStorage funciona localmente

## 📊 Datos de Ejemplo

### Productos Incluidos
1. iPhone 13 Pro - €799 (Electrónica)
2. PlayStation 5 - €450 (Gaming)
3. Bicicleta Trek - €320 (Deportes)
4. MacBook Pro 14" M1 - €1200 (Electrónica)
5. Silla Gamer Herman Miller - €280 (Hogar)
6. Harry Potter Colección - €45 (Libros)
7. Cámara Canon EOS R - €880 (Electrónica)
8. Patinete Xiaomi - €199 (Vehículos)
9. Nike Jordan 1 - €120 (Moda)

### Vendedores
- Apple Premium Store
- Gaming Zone
- Sports Equipment
- Tecnología Store
- Oficina Moderna
- Librería Vintage
- Fotografía Pro
- Urban Mobility
- Sneaker Collector

## 🔐 Seguridad y Privacidad

- No se almacenan datos personales en el frontend
- localStorage solo almacena IDs de favoritos
- Links a redes sociales son externos
- Formularios no envían datos automáticamente
- Todas las imágenes son de dominio público

## 🎯 Mejoras Futuras

- [ ] Integración con API backend
- [ ] Autenticación de usuarios
- [ ] Sistema de carrito de compra
- [ ] Pagos en línea (Stripe)
- [ ] Chat en tiempo real
- [ ] Notificaciones push
- [ ] Modo oscuro/claro (toggle)
- [ ] Internacionalización (i18n)
- [ ] PWA (Progressive Web App)
- [ ] Análisis de Google

## 🛠️ Stack Técnico

- **HTML5**: Semántica moderna
- **CSS3**: Grid, Flexbox, Gradientes, Animaciones
- **JavaScript Vanilla**: Sin dependencias externas
- **Font Awesome 6.4.0**: Iconografía
- **Google Fonts**: Tipografía
- **Unsplash API**: Imágenes de productos

## 📝 Licencia

© 2026 NexMarket. Todos los derechos reservados.

## 👥 Contacto

- **Email**: info@nexmarket.com
- **Teléfono**: +34 900 123 456
- **Website**: nexmarket.com
- **Redes**: @nexmarket

---

**Creado con ❤️ para la comunidad de marketplace de segunda mano**
