# Shrine App - Tarea 2

Una aplicación de comercio electrónico desarrollada con Flutter siguiendo los principios de Material Design Components (MDC).

## Descripción

Shrine es una aplicación de e-commerce que implementa las mejores prácticas de Material Design. La aplicación incluye:

- **Pantalla de Login** con campos de texto personalizados y botones con formas biseladas
- **Vista de Productos** con layout asimétrico y tarjetas de productos
- **Menú de Categorías** con backdrop animado
- **Navegación fluida** con animaciones personalizadas
- **Tema personalizado** con colores y tipografías de Material Design

## Características Implementadas

### MDC-101: Fundamentos de Material Design
- ✅ Estructura básica de la aplicación
- ✅ Pantalla de login con campos de texto
- ✅ Navegación entre pantallas
- ✅ Botones con estilos personalizados

### MDC-102: Estructura y Layout
- ✅ Vista de productos con grid asimétrico
- ✅ Tarjetas de productos con información
- ✅ Layout responsivo
- ✅ Imágenes placeholder con colores dinámicos

### MDC-103: Theming y Colores
- ✅ Tema personalizado con colores de Shrine
- ✅ Tipografías personalizadas
- ✅ Bordes con esquinas cortadas (CutCornersBorder)
- ✅ Botones con formas biseladas
- ✅ Elevación y sombras

### MDC-104: Componentes Avanzados
- ✅ Backdrop con animaciones fluidas
- ✅ Menú de categorías interactivo
- ✅ Título animado en la AppBar
- ✅ Transiciones personalizadas
- ✅ Filtrado de productos por categoría

## Tecnologías Utilizadas

- **Flutter**: Framework de desarrollo multiplataforma
- **Dart**: Lenguaje de programación
- **Material Design Components**: Sistema de diseño de Google
- **Git**: Control de versiones

## Estructura del Proyecto

```
lib/
├── main.dart                 # Punto de entrada de la aplicación
├── app.dart                  # Configuración principal y tema
├── login.dart                # Pantalla de inicio de sesión
├── home.dart                 # Pantalla principal con productos
├── backdrop.dart             # Componente backdrop con animaciones
├── category_menu_page.dart   # Menú de categorías
├── colors.dart               # Definición de colores del tema
├── model/
│   ├── product.dart          # Modelo de datos de producto
│   └── products_repository.dart # Repositorio de productos
└── supplemental/
    ├── asymmetric_view.dart  # Vista asimétrica de productos
    ├── cut_corners_border.dart # Borde con esquinas cortadas
    ├── product_card.dart     # Tarjeta individual de producto
    └── product_columns.dart  # Columnas de productos
```

## Instalación y Ejecución

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/angelu333/Tarea2Sherine.git
   cd Tarea2Sherine
   ```

2. **Instalar dependencias:**
   ```bash
   flutter pub get
   ```

3. **Ejecutar la aplicación:**
   ```bash
   flutter run
   ```

## Funcionalidades

### Pantalla de Login
- Campos de texto con bordes personalizados
- Botones con elevación y formas biseladas
- Validación básica de campos
- Navegación a la pantalla principal

### Pantalla Principal
- Vista asimétrica de productos
- Tarjetas con placeholders coloridos
- Menú backdrop animado
- Filtrado por categorías

### Menú de Categorías
- Lista de categorías disponibles
- Indicador visual de categoría activa
- Filtrado dinámico de productos
- Animaciones fluidas

### Animaciones
- Backdrop con transiciones suaves
- Título animado en la AppBar
- Iconos con transformaciones
- Transiciones entre estados

## Capturas de Pantalla

*[Aquí puedes agregar capturas de pantalla de tu aplicación]*

## Autor

**Ángel** - [angelu333](https://github.com/angelu333)

## Licencia

Este proyecto está bajo la Licencia Apache 2.0 - ver el archivo [LICENSE](LICENSE) para más detalles.

## Agradecimientos

- Material Design Components team por los recursos y documentación
- Flutter team por el excelente framework
- Google por el sistema de diseño Material Design