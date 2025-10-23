-- ========= TABLAS DEL PLANO DE CONTROL =========
-- ( "Directorio Telefónico" de despliegues)

CREATE EXTENSION IF NOT EXISTS "uuid-ossp"; -- Habilita la generación de UUIDs

CREATE TABLE plano_control (
    despliegue_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    nombre_cliente VARCHAR(255) NOT NULL,
    modelo VARCHAR(50) NOT NULL CHECK (modelo IN ('single_tenant', 'multi_tenant')), -- Asegura que solo sean estos valores
    id_proyecto_gcp VARCHAR(100) NOT NULL,
    email_contacto VARCHAR(255),
    version_api VARCHAR(20) NOT NULL DEFAULT 'v1.0',
    creado_en TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE usuarios_admin (
    admin_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    creado_en TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ========= TABLAS TRANSACCIONALES (PEDIDOS) =========
-- (Estas tablas existirán en CADA proyecto/despliegue)

CREATE TABLE pedidos (
    pedido_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    
    -- Si es multi-tenant, necesitas saber a qué tienda pertenece.
    -- Si es single-tenant, esta columna es redundante pero no hace daño.
    -- Opcionalmente, puedes vincularlo a 'plano_control' si esta tabla es centralizada.
    -- Para este ejemplo, asumiré que los pedidos VIVEN DENTRO de la DB de cada despliegue.
    
    cliente_nombre VARCHAR(255) NOT NULL,
    cliente_email VARCHAR(255) NOT NULL,
    cliente_direccion TEXT, -- Opcional
    total DECIMAL(10, 2) NOT NULL,
    moneda VARCHAR(10) NOT NULL DEFAULT 'MXN',
    estado VARCHAR(50) NOT NULL DEFAULT 'pendiente' CHECK (estado IN ('pendiente', 'pagado', 'enviado', 'cancelado')),
    creado_en TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE items_pedido (
    item_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    pedido_id UUID NOT NULL REFERENCES pedidos(pedido_id) ON DELETE CASCADE, -- Se borra si se borra el pedido
    
    -- Guardamos una copia "congelada" de los datos del producto
    id_producto_firestore VARCHAR(100) NOT NULL,
    nombre_producto VARCHAR(255) NOT NULL,
    precio_unitario_congelado DECIMAL(10, 2) NOT NULL,
    cantidad INTEGER NOT NULL CHECK (cantidad > 0),
    
    -- Guarda las variantes elegidas (ej: Talla: M, Color: Rojo)
    variantes_seleccionadas JSONB -- JSONB es muy eficiente en Postgres
);

-- Índices para acelerar búsquedas comunes
CREATE INDEX idx_pedidos_email ON pedidos(cliente_email);
CREATE INDEX idx_items_pedido_id ON items_pedido(pedido_id);