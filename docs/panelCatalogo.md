Este panel gestiona los datos dentro de un solo proyecto de GCP/Firebase.

Autenticación (¡Importante!)

Este panel no usará tu base de datos SQL central. Cada proyecto (inquilino) debe tener su propia gestión de usuarios. La solución estándar para esto es Firebase Authentication.

    Propósito: Asegurar quién puede editar los productos de esta tienda.

    Lógica: Usarás el servicio de "Autenticación por Email/Contraseña" de Firebase. Es seguro, está gestionado y es independiente para cada proyecto.

Vista 1: Login (/login)

    Propósito: Iniciar sesión en el panel de esta tienda.

    Componentes:

        Campo: email.

        Campo: password.

        Botón: "Iniciar Sesión".

    Lógica: Llama a la función signInWithEmailAndPassword de Firebase Auth.

Vista 2: Dashboard (/)

Esta es la pantalla principal del editor de la tienda.

    Propósito: Acceso rápido a las secciones principales.

    Componentes (Tarjetas de navegación):

        Tarjeta: "Configuración de la Tienda" (lleva a la Vista 3).

        Tarjeta: "Gestionar Productos" (lleva a la Vista 4).

        Tarjeta: "Gestionar Categorías" (opcional, lleva a la Vista 6).

Vista 3: Configuración de la Tienda (/configuracion)

Aquí se edita el documento configuracion/tienda en Firestore.

    Propósito: Cambiar el look-and-feel y el comportamiento del motor.

    Componentes (un formulario grande):

        Sección: "Datos Generales"

            Campo: nombreTienda (Texto).

            Campo: logoUrl (Texto, o un "uploader" de imágenes).

            Campo: moneda (Selector, ej: "MXN", "USD").

        Sección: "Estilos"

            Campo: colores.primario (Selector de color).

            Campo: colores.secundario (Selector de color).

            Campo: colores.texto (Selector de color).

        Sección: "Comportamiento del Motor" (¡Clave!)

            Selector: comportamientoInventario (Opciones: estatico, optimista, dinamico).

            Campo: apiEndpoints.checkStock (Texto, se muestra si es dinamico).

            Campo: apiEndpoints.validarPedido (Texto, se muestra si es optimista o dinamico).

        Botón: "Guardar Configuración".

    Lógica: Al cargar, lee el documento configuracion/tienda de Firestore y rellena el formulario. Al guardar, actualiza ese mismo documento.

Vista 4: Lista de Productos (/productos)

Aquí se gestiona la colección productos en Firestore.

    Propósito: Ver todos los productos y navegar para crear/editar.

    Componentes:

        Botón: "Añadir Nuevo Producto" (lleva a la Vista 5).

        Campo: "Buscar producto..." (Filtra la lista).

        Tabla de Productos:

            Columna: Imagen (miniatura).

            Columna: nombre (ej. "Playera Roja").

            Columna: precio (ej. "$350.00").

            Columna: Stock (opcional, ej. "100").

            Columna: Acciones (Botón "Editar" que lleva a la Vista 5).

Vista 5: Editor de Producto (/productos/nuevo o /productos/[id])

Esta es la pantalla más compleja, donde se crea o edita un producto (documento) en la colección productos.

    Propósito: Gestionar todos los detalles de un solo producto.

    Componentes:

        Sección: "Información Básica"

            Campo: nombre (Texto).

            Campo: slug (Texto, autogenerado a partir del nombre).

            Campo: descripcion (Editor de texto enriquecido).

        Sección: "Precios"

            Campo: precio (Número).

            Campo: precioOferta (Número, opcional).

        Sección: "Inventario" (Opcional)

            Campo: stock (Número).

        Sección: "Media"

            Campo: imagenes (Uploader de múltiples imágenes, guarda las URLs en un array).

        Sección: "Organización"

            Campo: tags (Selector múltiple, ej. "ropa", "verano").

            Campo: categoria (Selector, lee de la colección categorias).

        Sección: "Atributos (Variantes)" (El "Traje a Medida")

            Botón: "Añadir Atributo" (ej. "Talla").

            Genera dinámicamente:

                Campo: nombre (Texto, ej. "Talla").

                Campo: opciones (Input de "tags", ej. "S", "M", "L").

            (Esto construye el array atributos en el JSON).

        Botón: "Guardar Producto".

        Botón: "Eliminar Producto".

    Lógica: Si es /productos/[id], lee el documento del producto de Firestore y rellena todos los campos. Al guardar, escribe/actualiza ese documento.