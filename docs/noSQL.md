// Estructura de la base de datos de Firestore
// (Esta estructura se replica en CADA proyecto de GCP)

{
  // Colección Raíz: 'configuracion'
  // Almacena la configuración general de esta tienda específica
  "configuracion": {
    
    // Documento: 'tienda' (Solo hay uno)
    "tienda": {
      "nombreTienda": "Mi Tienda Increíble",
      "logoUrl": "https://cdn.ejemplo.com/logo.png",
      "moneda": "MXN",
      "colores": {
        "primario": "#004AAD",
        "secundario": "#EEEEEE",
        "texto": "#333333"
      },
      // INSTRUCCIÓN CLAVE PARA EL MOTOR
      // "estatico": El motor solo usa localStorage.
      // "optimista": El motor usa localStorage y valida al pagar.
      // "dinamico": El motor valida stock en CADA "añadir al carrito".
      "comportamientoInventario": "optimista",
      "apiEndpoints": {
         // Opcional: si el comportamiento lo requiere
         "checkStock": "/api/stock/check",
         "validarPedido": "/api/pedidos/validar"
      }
    }
  },

  // Colección Raíz: 'productos'
  // Cada documento es un producto
  "productos": {
    
    // Documento: 'prod_abc123' (ID autogenerado por Firestore)
    "prod_abc123": {
      "nombre": "Playera Roja",
      "slug": "playera-roja", // Para la URL
      "precio": 350.00,
      "precio_oferta": 299.00, // Opcional
      "descripcion": "Una playera de algodón suave.",
      "imagenes": [
        "https://cdn.ejemplo.com/playera_roja_frente.jpg",
        "https://cdn.ejemplo.com/playera_roja_lado.jpg"
      ],
      "tags": ["ropa", "verano", "oferta"],
      "stock": 100, // Opcional (solo para inventario dinámico)
      "atributos": [
        { "nombre": "Talla", "opciones": ["S", "M", "L"] },
        { "nombre": "Color", "opciones": ["Rojo", "Azul", "Verde"] }
      ]
    },

    // Documento: 'prod_xyz789' (Ejemplo de traje a medida)
    "prod_xyz789": {
      "nombre": "Licencia de Software Antivirus",
      "slug": "software-antivirus",
      "precio": 1200.00,
      "descripcion": "Licencia de 1 año para 3 dispositivos.",
      "imagenes": [
        "https://cdn.ejemplo.com/software_caja.jpg"
      ],
      "tags": ["software", "seguridad"],
      "atributos": [
        { "nombre": "Plataforma", "opciones": ["Windows", "MacOS"] },
        { "nombre": "Duración", "opciones": ["1 Año", "2 Años"] }
      ]
    }
  },

  // Colección Raíz: 'categorias' (Opcional pero recomendado)
  "categorias": {
    "cat_abc123": {
      "nombre": "Ropa",
      "slug": "ropa",
      "subcategorias": [
        { "nombre": "Playeras", "slug": "playeras" },
        { "nombre": "Pantalones", "slug": "pantalones" }
      ]
    }
  }
}