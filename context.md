# Context

This file contains the context and information about the project.

## Project Overview
- **Name**: RRServices
- **Location**: D:\Users\daci0\Documents\AI\RRServices
- **Type**: AI/ML Services Project

## Current Status
- Initialized on: 2026-06-05
- Status: Active development

## Project Structure
```text
├── .env                  <-- Variables de entorno (URLs, API Keys de Supabase - OWASP)
├── .gitignore            <-- Exclusión de .env y node_modules
├── context.md            <-- Este archivo de contexto maestro unificado
├── README.md             <-- Documentación general de uso
└── src/
    ├── config/           <-- Conexión segura a Supabase
    ├── gateway/          <-- Funciones API y consultas SQL (Servicios, Facturas, Tracker)
    ├── components/       <-- Elementos reutilizables de la interfaz (Tablas, Botones, Formularios)
    ├── views/
    │   ├── dashboard.html <-- Vista unificada y métricas de cierre diario
    │   ├── services.html  <-- Formulario de Servicios Varios y Cajas
    │   └── tracker.html   <-- Panel en Tiempo Real de Trámites (CVR Services)
    └── assets/
        ├── css/          <-- Estilos y paleta de colores de estados
        └── js/           <-- Lógica global y exportador local a CSV/Excel(To be filled as the project develops)

## Notes
(To be filled as needed)

## Database Schema
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 1. CONFIGURACIÓN GLOBAL DEL SISTEMA (OWASP - No Hardcoding)
CREATE TABLE system_settings (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    setting_key TEXT NOT NULL UNIQUE, 
    setting_value TEXT NOT NULL,      
    description TEXT,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. MAESTRO ÚNICO DE CLIENTES (Unificado para todos los servicios)
CREATE TABLE clients (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    full_name TEXT NOT NULL UNIQUE, -- Limpieza con trim() y toUpperCase() en frontend
    email TEXT UNIQUE,
    phone TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. TARIFAS DE CAJAS POR DIMENSIONES (Paquetería)
CREATE TABLE box_rates (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    dimensions TEXT NOT NULL UNIQUE, -- Ej: '18x18x18'
    base_price NUMERIC(12, 2) NOT NULL DEFAULT 0.00,
    insurance_amount NUMERIC(12, 2) NOT NULL DEFAULT 0.00,
    is_active BOOLEAN DEFAULT TRUE
);

-- 4. CATÁLOGO UNIFICADO DE SERVICIOS GENERALES
CREATE TABLE services_catalog (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    service_name TEXT NOT NULL UNIQUE, 
    base_price NUMERIC(12, 2) DEFAULT 0.00,
    category TEXT CHECK (category IN ('SERVICES', 'INSURANCE', 'TAXES', 'TRACKER'))
);

-- 5. CABECERA DE FACTURAS Y TRANSACCIONES ANUALES
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    invoice_number TEXT UNIQUE NOT NULL, -- Secuencia única obligatoria del sistema
    reference_number TEXT, -- Tracking number de paquetería o DOC2 de trámites
    client_id UUID REFERENCES clients(id) ON DELETE RESTRICT,
    issue_date DATE DEFAULT CURRENT_DATE,
    estimated_shipping_date TIMESTAMPTZ, -- Próximo viernes 1:00 PM por defecto en cajas
    coupon_applied BOOLEAN DEFAULT FALSE,
    discount_amount NUMERIC(12, 2) DEFAULT 0.00, -- Consumido desde system_settings
    insurance_charged NUMERIC(12, 2) DEFAULT 0.00,
    total_amount NUMERIC(12, 2) NOT NULL DEFAULT 0.00,
    balance_due NUMERIC(12, 2) NOT NULL DEFAULT 0.00, -- Control de balances contables
    is_voided BOOLEAN DEFAULT FALSE,
    comments TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 6. SEGUIMIENTO DE TRÁMITES (Tracker - CVR Services)
CREATE TABLE tracker_tasks (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    invoice_id UUID REFERENCES invoices(id) ON DELETE CASCADE,
    client_id UUID REFERENCES clients(id) ON DELETE RESTRICT,
    task_status TEXT NOT NULL CHECK (task_status IN ('DONE', 'MAILED', 'ERROR', 'SENT', 'READY', 'INCOMP', 'ABANDONED')),
    location TEXT NOT NULL CHECK (location IN ('OFFI', 'DOM')),
    all_docs BOOLEAN DEFAULT FALSE,
    sent BOOLEAN DEFAULT FALSE,
    mailed BOOLEAN DEFAULT FALSE,
    error_flag BOOLEAN DEFAULT FALSE,
    at_office BOOLEAN DEFAULT FALSE,
    received BOOLEAN DEFAULT FALSE,
    returned_to_sos BOOLEAN DEFAULT FALSE,
    note_n TEXT,
    note_c TEXT,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 7. DETALLE DE SERVICIOS DE LA FACTURA
CREATE TABLE invoice_items (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    invoice_id UUID REFERENCES invoices(id) ON DELETE CASCADE,
    service_id UUID REFERENCES services_catalog(id) ON DELETE RESTRICT,
    box_rate_id UUID REFERENCES box_rates(id) ON DELETE RESTRICT, 
    custom_dimensions TEXT, 
    quantity INTEGER NOT NULL DEFAULT 1 CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL,
    subtotal NUMERIC(12, 2) GENERATED ALWAYS AS (quantity * unit_price) STORED
);

-- 8. REGISTRO MULTIPAGO
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    invoice_id UUID REFERENCES invoices(id) ON DELETE CASCADE,
    payment_method TEXT NOT NULL CHECK (payment_method IN ('CASH', 'CREDIT_CARD', 'ZELLE', 'MONEY_ORDER', 'CHECK')),
    amount NUMERIC(12, 2) NOT NULL CHECK (amount > 0),
    transaction_ref TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices globales de rendimiento
CREATE INDEX idx_invoices_number ON invoices(invoice_number);
CREATE INDEX idx_tracker_status ON tracker_tasks(task_status);
CREATE INDEX idx_clients_name ON clients(full_name);