# 🛠️ Cotizador de Tubos

Sistema de cotización de precios para tubos de acero, con cálculo dinámico de descuentos y generación de PDF profesional.

## 🚀 Demo en Vivo

Para ver la aplicación funcionando, simplemente abre el archivo `index.html` en tu navegador o despliégalo en GitHub Pages.

## 📋 Características

- ✅ **Catálogo completo:** 79 tipos de tubos clasificados en:
  - Tubos Redondos (41 productos)
  - Tubos Cuadrados (20 productos)
  - Tubos Rectangulares (18 productos)

- 🔍 **Filtro por categoría:** Dropdown para filtrar y mostrar solo la categoría deseada

- 💰 **Sistema de descuentos:**
  - Descuento 1: 10%
  - Descuento 2: 15%
  - Los descuentos se suman y aplican sobre el precio base

- 📊 **Dos columnas de precios:**
  - **Descuento Especial:** Precio con descuentos aplicados
  - **BCV:** Precio calculado con factor cambiario configurable (× 1.40 por defecto)

- 🔐 **Panel de administrador:**
  - Acceso protegido por contraseña
  - Configuración del factor BCV
  - Persistencia de configuración en navegador

- 📄 **Generación de PDF:**
  - Cotizaciones profesionales con logo
  - Incluye datos del cliente y vendedor
  - Desglose completo de productos y totales
  - Optimizado para descarga en móviles (iOS/Android)

- 📱 **Diseño responsive:**
  - Totalmente funcional en escritorio
  - Compatible con dispositivos móviles iOS y Android
  - Optimizado para tablets

## 🎯 Uso

### Para Vendedores

1. Abre el archivo `index.html` en tu navegador
2. Haz clic en **"Ir a Sección Vendedor"**
3. Selecciona los descuentos aplicables (10% y/o 15%)
4. Usa el filtro de categoría para encontrar productos más fácilmente
5. Ingresa las cantidades deseadas
6. Completa los datos del cliente (nombre, RIF, teléfono)
7. Ingresa tu nombre como vendedor
8. Haz clic en **"📄 Descargar PDF"** para generar la cotización

### Para Administradores

1. Abre el archivo `index.html` en tu navegador
2. Ingresa la contraseña de administrador: `admin123`
3. Modifica el **Factor BCV** según el tipo de cambio actual
4. Haz clic en **"Guardar Factor"**
5. El factor se guardará en el navegador para futuras sesiones

## 🔧 Instalación

### Opción 1: Uso Local
```bash
# Descarga el archivo
git clone https://github.com/TU_USUARIO/cotizador-tubos.git

# Abre el archivo index.html en tu navegador favorito
```

### Opción 2: GitHub Pages
1. Sube el proyecto a tu repositorio de GitHub
2. Ve a **Settings** → **Pages**
3. Selecciona la rama `main` y carpeta `/root`
4. Tu cotizador estará disponible en: `https://TU_USUARIO.github.io/cotizador-tubos/`

## 📦 Archivos del Proyecto

```
cotizador-tubos/
├── index.html              # Aplicación principal (standalone)
├── cotizador-tubos.html    # Copia de respaldo del cotizador
└── README.md               # Este archivo
```

## 🔐 Credenciales

- **Contraseña de Administrador:** `admin123`

> ⚠️ **Nota de seguridad:** Para uso en producción, se recomienda cambiar la contraseña en el código fuente (línea 226 del archivo `index.html`).

## 💡 Tecnologías Utilizadas

- **HTML5:** Estructura de la aplicación
- **CSS3:** Diseño responsive y estética moderna
- **JavaScript (Vanilla):** Lógica de negocio y cálculos dinámicos
- **jsPDF:** Generación de documentos PDF
- **jsPDF-AutoTable:** Tablas profesionales en PDF
- **LocalStorage:** Persistencia de configuración

## 📱 Compatibilidad

- ✅ Chrome (Desktop & Mobile)
- ✅ Firefox (Desktop & Mobile)
- ✅ Safari (Desktop, iPhone, iPad)
- ✅ Edge
- ✅ Opera
- ✅ Samsung Internet

## 🤝 Contribuciones

Este es un proyecto privado para uso interno. Para sugerencias o reportes de errores, contacta al administrador del sistema.

## 📄 Licencia

Uso privado - Todos los derechos reservados.

## 📞 Soporte

Para soporte técnico o consultas, contacta al equipo de desarrollo.

---

**Versión:** 1.0.0  
**Última actualización:** Junio 2026
