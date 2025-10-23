Fase 2: Diseño del Super Panel (Plano de Control)

Esta aplicación es tu centro de mando. Su único trabajo es gestionar los despliegues (tu "Directorio Telefónico") y disparar acciones (como "actualizar" o "generar JSON estático").

Vista 1: Login (/login)

Es la puerta de entrada.

    Propósito: Proteger toda la aplicación.

    Componentes:

        Campo: email (vinculado a tu tabla usuarios_admin en SQL).

        Campo: password.

        Botón: "Iniciar Sesión".

    Lógica: Al enviar, llama a un endpoint de SvelteKit (/api/auth/login) que valida el hash de la contraseña contra la DB. Si es exitoso, crea una cookie de sesión segura (HttpOnly).

Vista 2: Dashboard de Despliegues (/)

Esta es la pantalla principal después de iniciar sesión.

    Propósito: Ver todas tus tiendas (inquilinos) de un vistazo.

    Lógica: Esta página llama a un endpoint de SvelteKit que lee la tabla plano_control de tu base de datos SQL.

    Componentes:

        Un botón grande: "Nuevo Despliegue" (lleva a la Vista 3).

        Una Tabla de Despliegues:

            Columna: Nombre Cliente (ej. "Zapatería MX").

            Columna: Modelo (ej. "Single-Tenant" o "Multi-Tenant").

            Columna: ID Proyecto GCP (ej. proyecto-zapateria-mx).

            Columna: Versión API (ej. "v1.2").

            Columna: Acciones (un botón de "Gestionar" que lleva a la Vista 4).

Vista 3: Formulario de Nuevo Despliegue (/despliegues/nuevo)

Aquí es donde "registras" una nueva tienda en tu sistema.

    Propósito: Añadir una nueva fila a tu tabla plano_control.

    Componentes (Un formulario sencillo):

        Campo: Nombre del Cliente.

        Selector: Modelo (opciones: "Single-Tenant", "Multi-Tenant").

        Campo: ID del Proyecto en Google Cloud (GCP).

        Campo: Email de Contacto del Cliente.

        Botón: "Guardar Despliegue".

    Lógica: Al guardar, envía los datos a un endpoint de SvelteKit (/api/despliegues/crear) que los valida e inserta en la tabla plano_control de SQL.

Vista 4: Gestión de Despliegue (/despliegues/[id])

Esta es la pantalla más importante. Es el centro de control para una sola tienda.

    Propósito: Ver el estado de una tienda y ejecutar acciones en ella.

    Lógica: Carga los datos del despliegue_id específico.

    Componentes (divididos en "tarjetas"):

        Tarjeta 1: "Información"

            Muestra los datos (Nombre, Modelo, ID Proyecto)

        Tarjeta 2: "Acciones de Mantenimiento" (El núcleo de tu idea)

            Texto: "Versión Actual de API: v1.2".

            Selector: "Actualizar a versión:" (Opciones: "v1.3", "v1.4").

            Botón: "Ejecutar Actualización" (Este es el botón que llama al script gcloud en tu backend).

        Tarjeta 3: "Gestión de Catálogo"

            ¡AQUÍ ESTÁ LA MAGIA!

            Un botón: "Generar manifiesto.json Estático" (Esto solo aparece si el Modelo es "Single-Tenant").

                Lógica: Llama a un endpoint (/api/generar-estatico/[id]) que ejecuta la Cloud Function para crear y subir el JSON al CDN.

            Un enlace: "Editar Catálogo de Productos"

                Lógica: Este enlace te lleva al otro Super Panel (el que edita productos en Firestore), que desplegaremos por separado para cada cliente. (ej. admin-zapateria.tu-dominio.com).