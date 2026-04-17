# Integraciones — Solicitud de Crédito Carfiable

## 1. DigitalOcean Spaces (almacenamiento de documentos)

### Configuración

DigitalOcean Spaces es compatible con la API S3 de AWS. Se usa `@aws-sdk/client-s3`.

```bash
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

### Servicio de upload

```typescript
// src/pages/solicitud/services/spacesService.ts

import { S3Client, PutObjectCommand, ObjectCannedACL } from "@aws-sdk/client-s3";

const spacesClient = new S3Client({
  endpoint: import.meta.env.VITE_DO_SPACES_ENDPOINT,
  region: import.meta.env.VITE_DO_SPACES_REGION,
  credentials: {
    accessKeyId: import.meta.env.VITE_DO_SPACES_ACCESS_KEY,
    secretAccessKey: import.meta.env.VITE_DO_SPACES_SECRET_KEY,
  },
});

export async function uploadDocument(
  file: File,
  folio: string,
  docType: "ine" | "comprobante_domicilio" | "estado_cuenta",
  onProgress?: (percent: number) => void
): Promise<string> {
  const ext = file.name.split(".").pop()?.toLowerCase() ?? "jpg";
  const now = new Date();
  const year = now.getFullYear();
  const month = String(now.getMonth() + 1).padStart(2, "0");
  const key = `solicitudes/${year}/${month}/${folio}/${docType}.${ext}`;

  const command = new PutObjectCommand({
    Bucket: import.meta.env.VITE_DO_SPACES_BUCKET,
    Key: key,
    Body: file,
    ContentType: file.type,
    ACL: "private" as ObjectCannedACL,
  });

  await spacesClient.send(command);

  return `${import.meta.env.VITE_DO_SPACES_ENDPOINT}/${import.meta.env.VITE_DO_SPACES_BUCKET}/${key}`;
}
```

> **Nota de seguridad:** Las credenciales de DO Spaces no deben exponerse en el cliente en producción. La arquitectura ideal es:
> 1. Frontend solicita una URL pre-firmada a una Supabase Edge Function
> 2. Edge Function genera la URL con las credenciales del servidor
> 3. Frontend hace PUT directo a DO Spaces con esa URL
>
> Para MVP inicial las variables `VITE_*` son aceptables con bucket privado.

### Permisos del bucket

```
Bucket: privado (no público)
CORS configurado para el dominio de la app:
  AllowedOrigins: ["https://cotizador.carfiable.mx", "http://localhost:5173"]
  AllowedMethods: ["PUT", "POST", "GET"]
  AllowedHeaders: ["*"]
  MaxAgeSeconds: 3000
```

---

## 2. Google Sheets (registro de solicitudes)

### Arquitectura recomendada

**No se hace desde el frontend** — las credenciales de Google son secretas y no pueden exponerse en el cliente.

```
Frontend → Supabase Edge Function → Google Sheets API v4
```

### Pasos de configuración

1. Crear proyecto en [Google Cloud Console](https://console.cloud.google.com)
2. Habilitar **Google Sheets API**
3. Crear **Service Account** → descargar JSON de credenciales
4. Compartir la hoja de cálculo con el email de la Service Account (Editor)
5. Guardar `GOOGLE_SERVICE_ACCOUNT_EMAIL` y `GOOGLE_PRIVATE_KEY` en secrets de Supabase

### Supabase Edge Function

```typescript
// supabase/functions/append-to-sheets/index.ts

import { serve } from "https://deno.land/std@0.177.0/http/server.ts";
import { JWT } from "https://deno.land/x/djwt@v2.8/mod.ts";

const SPREADSHEET_ID = Deno.env.get("SHEETS_SPREADSHEET_ID")!;
const SHEET_NAME = "Solicitudes";

serve(async (req) => {
  const application = await req.json();

  const token = await getGoogleToken();
  
  const values = formatRowForSheets(application);
  
  const response = await fetch(
    `https://sheets.googleapis.com/v4/spreadsheets/${SPREADSHEET_ID}/values/${SHEET_NAME}!A:Z:append?valueInputOption=USER_ENTERED`,
    {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ values: [values] }),
    }
  );

  if (!response.ok) {
    return new Response("Error writing to sheets", { status: 500 });
  }

  return new Response("OK", { status: 200 });
});

function formatRowForSheets(data: CreditApplicationData): string[] {
  return [
    data.folio,
    data.submitted_at,
    data.full_name,
    data.phone,
    data.email,
    data.rfc,
    data.birth_date,
    data.marital_status,
    data.education_level,
    // Domicilio
    data.postal_code,
    data.neighborhood,
    data.city,
    data.state,
    data.street_address,
    data.housing_type,
    `${data.residence_years} años ${data.residence_months ?? 0} meses`,
    String(data.dependents),
    // Vehículo
    data.vehicle_brand ?? "",
    data.vehicle_model ?? "",
    String(data.vehicle_year ?? ""),
    String(data.down_payment),
    String(data.desired_monthly),
    data.credit_history,
    data.has_arrears ? "Sí" : "No",
    data.arrears_detail ?? "",
    data.bank_accounts ?? "",
    // Laboral
    data.occupation,
    data.job_title,
    data.company_name,
    `${data.employment_years} años`,
    String(data.monthly_income),
    data.company_phone,
    data.company_address,
    // Referencias
    data.family_ref_1_name,
    data.family_ref_1_phone,
    data.family_ref_2_name,
    data.family_ref_2_phone,
    data.friend_ref_1_name,
    data.friend_ref_1_phone,
    data.friend_ref_2_name,
    data.friend_ref_2_phone,
    // Documentos
    data.doc_ine_url,
    data.doc_address_proof_url,
    data.doc_bank_statement_url ?? "",
  ];
}
```

### Estructura de la hoja de Google Sheets

| Columna | Encabezado |
|---|---|
| A | Folio |
| B | Fecha/Hora |
| C | Nombre Completo |
| D | Teléfono |
| E | Email |
| F | RFC |
| G | Fecha Nacimiento |
| H | Estado Civil |
| I | Escolaridad |
| J | CP Domicilio |
| K | Colonia |
| L | Ciudad |
| M | Estado |
| N | Calle y Número |
| O | Tipo Vivienda |
| P | Antigüedad Domicilio |
| Q | Dependientes |
| R | Auto Marca |
| S | Auto Modelo |
| T | Auto Año |
| U | Enganche |
| V | Mensualidad Deseada |
| W | Historial Buró |
| X | Tiene Atrasos |
| Y | Detalle Atrasos |
| Z | Bancos |
| AA | Ocupación |
| AB | Puesto |
| AC | Empresa |
| AD | Antigüedad Laboral |
| AE | Ingresos Mensuales |
| AF | Tel. Empresa |
| AG | Dirección Empresa |
| AH | Ref. Familiar 1 Nombre |
| AI | Ref. Familiar 1 Tel |
| AJ | Ref. Familiar 2 Nombre |
| AK | Ref. Familiar 2 Tel |
| AL | Ref. Amigo 1 Nombre |
| AM | Ref. Amigo 1 Tel |
| AN | Ref. Amigo 2 Nombre |
| AO | Ref. Amigo 2 Tel |
| AP | URL INE |
| AQ | URL Comp. Domicilio |
| AR | URL Estado de Cuenta |

---

## 3. n8n Webhook (notificaciones y automatizaciones)

### Payload estructurado

```typescript
// src/pages/solicitud/services/webhookService.ts

export async function sendToWebhook(application: CreditApplicationData): Promise<void> {
  const payload = {
    event: "credit_application_submitted",
    timestamp: new Date().toISOString(),
    folio: application.folio,
    
    applicant: {
      full_name: application.full_name,
      phone: application.phone,
      email: application.email,
      rfc: application.rfc,
      birth_date: application.birth_date,
      marital_status: application.marital_status,
      education_level: application.education_level,
    },
    
    address: {
      street: application.street_address,
      neighborhood: application.neighborhood,
      city: application.city,
      state: application.state,
      postal_code: application.postal_code,
      housing_type: application.housing_type,
      residence_time: `${application.residence_years}y ${application.residence_months ?? 0}m`,
      dependents: application.dependents,
    },
    
    employment: {
      occupation: application.occupation,
      job_title: application.job_title,
      company_name: application.company_name,
      employment_time: `${application.employment_years}y ${application.employment_months ?? 0}m`,
      monthly_income: application.monthly_income,
      company_phone: application.company_phone,
      company_address: application.company_address,
      company_city: application.company_city,
      company_state: application.company_state,
    },
    
    vehicle_interest: {
      brand: application.vehicle_brand,
      model: application.vehicle_model,
      year: application.vehicle_year,
      catalog_id: application.vehicle_catalog_id,
    },
    
    credit_details: {
      down_payment: application.down_payment,
      desired_monthly: application.desired_monthly,
      credit_history: application.credit_history,
      has_arrears: application.has_arrears,
      arrears_detail: application.arrears_detail,
      bank_accounts: application.bank_accounts,
    },
    
    references: {
      family: [
        { name: application.family_ref_1_name, phone: application.family_ref_1_phone },
        { name: application.family_ref_2_name, phone: application.family_ref_2_phone },
      ],
      friends: [
        { name: application.friend_ref_1_name, phone: application.friend_ref_1_phone },
        { name: application.friend_ref_2_name, phone: application.friend_ref_2_phone },
      ],
    },
    
    documents: {
      ine_url: application.doc_ine_url,
      address_proof_url: application.doc_address_proof_url,
      bank_statement_url: application.doc_bank_statement_url ?? null,
    },
    
    meta: {
      source: "cotizador_carfiable",
      user_agent: navigator.userAgent,
      submitted_at: application.submitted_at,
    },
  };

  const response = await fetch(import.meta.env.VITE_CREDIT_WEBHOOK_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Carfiable-Event": "credit_application",
    },
    body: JSON.stringify(payload),
  });

  if (!response.ok) {
    throw new Error(`Webhook failed: ${response.status}`);
  }
}
```

### Sugerencia de flujo n8n

```
Trigger: Webhook recibe POST
    ↓
Nodo: Formatear datos
    ↓
Nodo: Enviar email a asesor asignado (o a equipo general)
    ↓
Nodo: Crear contacto/deal en CRM (HubSpot, Zoho, etc.)
    ↓
Nodo: Enviar WhatsApp al solicitante (via Twilio/Meta)
    ↓
Nodo: Log en Google Sheets (opcional, como backup)
```

---

## 4. Supabase (persistencia de solicitudes)

### Nueva tabla requerida

```sql
-- supabase/migrations/create_credit_applications.sql

create table credit_applications (
  id uuid default gen_random_uuid() primary key,
  folio text unique not null,
  
  -- Solicitante
  full_name text not null,
  phone text not null,
  email text not null,
  rfc text not null,
  birth_date date not null,
  marital_status text not null,
  education_level text not null,
  
  -- Domicilio
  postal_code text,
  neighborhood text,
  city text,
  state text,
  street_address text,
  housing_type text,
  residence_years integer,
  residence_months integer,
  dependents integer,
  
  -- Laboral
  occupation text,
  job_title text,
  company_name text,
  employment_years integer,
  employment_months integer,
  monthly_income numeric,
  company_phone text,
  company_address text,
  company_city text,
  company_state text,
  company_postal_code text,
  
  -- Vehículo de interés
  vehicle_catalog_id uuid references cars(id),
  vehicle_brand text,
  vehicle_model text,
  vehicle_year integer,
  
  -- Crédito
  down_payment numeric,
  desired_monthly numeric,
  credit_history text,
  has_arrears boolean,
  arrears_detail text,
  bank_accounts text,
  
  -- Referencias (JSONB)
  references jsonb,
  
  -- Documentos
  doc_ine_url text,
  doc_address_proof_url text,
  doc_bank_statement_url text,
  
  -- Legal
  accepts_buro_query boolean not null default false,
  accepts_privacy_notice boolean not null default false,
  
  -- Estado
  status text not null default 'pending',  -- pending | reviewing | approved | rejected
  
  -- Metadata
  submitted_at timestamptz not null default now(),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- Índices
create index on credit_applications(phone);
create index on credit_applications(email);
create index on credit_applications(folio);
create index on credit_applications(submitted_at desc);
```

### Generación de folio

```typescript
// Formato: CF-YYYYMM-XXXX (ej: CF-202401-0847)
function generateFolio(): string {
  const now = new Date();
  const year = now.getFullYear();
  const month = String(now.getMonth() + 1).padStart(2, "0");
  const random = Math.floor(Math.random() * 9000) + 1000;
  return `CF-${year}${month}-${random}`;
}
```

---

## 5. API Sepomex (validación y autocompletado de CP)

### Endpoints a usar

**Opción A — Zippopotam (gratuita, sin key):**
```
GET https://api.zippopotam.us/MX/{cp}
```

**Opción B — Sepomex IcaliaLabs (más detalle, gratuita):**
```
GET https://sepomex.icalialabs.com/api/v1/zip_codes/{cp}
```

### Hook React

```typescript
// src/pages/solicitud/hooks/useSepomex.ts

import { useState } from "react";

interface SepomexData {
  colonias: string[];
  ciudad: string;
  estado: string;
}

export function useSepomex() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function lookupPostalCode(cp: string): Promise<SepomexData | null> {
    if (cp.length !== 5) return null;
    setLoading(true);
    setError(null);
    try {
      const res = await fetch(`https://api.zippopotam.us/MX/${cp}`);
      if (!res.ok) {
        setError("Código postal no encontrado");
        return null;
      }
      const data = await res.json();
      return {
        colonias: data.places.map((p: any) => p["place name"]),
        ciudad: data.places[0]["place name"],
        estado: data.places[0].state,
      };
    } catch {
      setError("Error al consultar el código postal");
      return null;
    } finally {
      setLoading(false);
    }
  }

  return { lookupPostalCode, loading, error };
}
```

---

## Diagrama de flujo de integraciones al enviar

```
Usuario hace click en "Enviar solicitud"
              │
              ▼
    ┌─────────────────┐
    │ Validar Step 7  │
    │ (checkboxes)    │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────────┐
    │  Generar folio      │
    │  CF-YYYYMM-XXXX     │
    └────────┬────────────┘
             │
             ▼
    ┌──────────────────────────────────┐
    │  Ejecutar en paralelo:           │
    │  ① POST a n8n webhook            │
    │  ② POST a Edge Function Sheets   │
    │  ③ INSERT en Supabase            │
    └──────────┬───────────────────────┘
               │
    ┌──────────┴──────────┐
    │ ¿Alguno falló?       │
    └──────┬──────┬────────┘
         SÍ │    │ NO
            │    ▼
            │  Limpiar borrador localStorage
            │  Redirigir a /solicitud/exito
            ▼
    Mostrar error toast
    "Ocurrió un error. Por favor intenta de nuevo."
    (NO se limpia el borrador — datos preservados)
```

> **Estrategia de resiliencia:** Si el webhook de n8n falla, igual guardar en Supabase y Sheets. El webhook no debe bloquear el flujo principal. Usar `Promise.allSettled()` en lugar de `Promise.all()`.
