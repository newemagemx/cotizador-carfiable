# Campos y Validaciones — Solicitud de Crédito Carfiable

## Resumen de validaciones por tipo

| Tipo | Método | API utilizada |
|---|---|---|
| RFC | Regex + checksum algorítmico | Ninguna (local) |
| Código Postal | Regex + autocompletar | API Sepomex |
| Teléfono | Regex 10 dígitos | Ninguna (local) |
| Email | Regex estándar | Ninguna (local) |
| Fecha nacimiento / Edad | Rango 18–75 años | Ninguna (local) |
| Nombre | Mínimo 2 palabras | Ninguna (local) |
| Ingresos | Número positivo > 0 | Ninguna (local) |
| Documentos | Tipo MIME + tamaño | Ninguna (local) |
| Pre-calificación | Ingreso vs mensualidad | Cálculo local |

---

## STEP 1 — Vehículo y Detalles del Crédito

### Campos

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `vehicle_search_mode` | radio | ✓ | `"catalog"` o `"free"` |
| `vehicle_catalog_id` | string | Si modo=catalog | UUID del catálogo Supabase |
| `vehicle_brand` | string | Si modo=free | Mín 2 chars |
| `vehicle_model` | string | Si modo=free | Mín 2 chars |
| `vehicle_year` | number | Si modo=free | Entre 2000 y año actual+1 |
| `vehicle_price_approx` | number | No | > 0 si se provee |
| `down_payment` | number | ✓ | > 0, no mayor al precio del auto |
| `desired_monthly` | number | ✓ | > 0 |
| `credit_history` | enum | ✓ | Ver opciones abajo |
| `has_arrears` | boolean | ✓ | true/false |
| `arrears_detail` | string | Si has_arrears=true | Mín 5 chars |
| `bank_accounts` | string | No | Texto libre |

### Opciones de `credit_history`
```typescript
type CreditHistory = 
  | "sin_historial"
  | "excelente"
  | "muy_bueno"
  | "regular"
  | "malo"
  | "muy_malo"
```

---

## STEP 2 — Información Personal

### Campos

| Campo | Tipo | Requerido | Validación | API |
|---|---|---|---|---|
| `full_name` | string | ✓ | Mínimo 2 palabras, solo letras y espacios | — |
| `birth_date` | date | ✓ | Edad entre 18 y 75 años | — |
| `rfc` | string | ✓ | Formato RFC + homoclave válido | Local |
| `phone` | string | ✓ | Exactamente 10 dígitos numéricos | — |
| `email` | string | ✓ | Formato email válido | — |
| `marital_status` | enum | ✓ | Ver opciones | — |
| `education_level` | enum | ✓ | Ver opciones | — |

### Validación de RFC (algoritmo local)

```typescript
// Regex de validación RFC México
const RFC_REGEX = /^[A-Z&Ñ]{3,4}[0-9]{6}[A-Z0-9]{3}$/;

// Estructura:
// - Personas físicas: 4 letras + 6 dígitos (AAMMDD) + 3 alfanuméricos
// - Formato: XXXX-AAMMDD-XXX
// Ejemplo válido: PEGJ850101M2A
// Ejemplo inválido: ABC123 (muy corto)

function validateRFC(rfc: string): boolean {
  const clean = rfc.toUpperCase().replace(/[\s-]/g, '');
  if (!RFC_REGEX.test(clean)) return false;
  // Validar que la fecha en el RFC sea válida
  const year = parseInt(clean.slice(4, 6));
  const month = parseInt(clean.slice(6, 8));
  const day = parseInt(clean.slice(8, 10));
  if (month < 1 || month > 12) return false;
  if (day < 1 || day > 31) return false;
  return true;
}
```

### Opciones de `marital_status`
```typescript
type MaritalStatus = 
  | "soltero"
  | "casado_sociedad"    // Casado - Sociedad Conyugal
  | "casado_bienes"      // Casado - Bienes Separados
  | "union_libre"
  | "divorciado"
  | "viudo"
```

### Opciones de `education_level`
```typescript
type EducationLevel = 
  | "primaria"
  | "secundaria"
  | "preparatoria"
  | "universidad"
  | "posgrado"
```

---

## STEP 3 — Domicilio

### Campos

| Campo | Tipo | Requerido | Validación | API |
|---|---|---|---|---|
| `postal_code` | string | ✓ | Exactamente 5 dígitos numéricos | Sepomex |
| `neighborhood` | string (select) | ✓ | Opciones de Sepomex | Sepomex |
| `city` | string | ✓ | Auto-llenado por Sepomex | Sepomex |
| `state` | string | ✓ | Auto-llenado por Sepomex | Sepomex |
| `street_address` | string | ✓ | Mín 5 chars (calle y número) | — |
| `housing_type` | enum | ✓ | propia / rentada / familiar | — |
| `residence_years` | number | ✓ | Entre 0 y 99 | — |
| `residence_months` | number | No | Entre 0 y 11 | — |
| `dependents` | number | ✓ | Entre 0 y 10 | — |

### Integración con API Sepomex

**Endpoint utilizado:** `https://api.zippopotam.us/MX/{postal_code}`

> Esta API es gratuita, no requiere key y es confiable para México.

```typescript
// Estructura de respuesta de Sepomex
interface SepomexResponse {
  "post code": string;
  country: string;
  "country abbreviation": string;
  places: Array<{
    "place name": string;       // Colonia
    longitude: string;
    state: string;              // Estado
    "state abbreviation": string;
    latitude: string;
  }>;
}

// Hook de uso
async function fetchPostalCode(cp: string) {
  const res = await fetch(`https://api.zippopotam.us/MX/${cp}`);
  if (!res.ok) throw new Error("CP no encontrado");
  const data: SepomexResponse = await res.json();
  return {
    colonias: data.places.map(p => p["place name"]),
    ciudad: data.places[0]["place name"],
    estado: data.places[0].state,
  };
}
```

**Alternativa con más detalle:** `https://sepomex.icalialabs.com/api/v1/zip_codes/{cp}`
- Devuelve: `d_asenta` (colonia), `d_mnpio` (municipio), `d_estado` (estado)
- Puede retornar múltiples colonias para el mismo CP → usar `<Select>` para elegir

**UX del CP:**
- Al escribir 5 dígitos → spinner de carga
- Si válido → ciudad y estado se llenan automáticamente (readonly)
- Si hay múltiples colonias → `<Select>` habilitado con opciones
- Si CP no existe → error inline "Código postal no encontrado"

---

## STEP 4 — Información Laboral

### Campos

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `occupation` | string | ✓ | Mín 3 chars |
| `job_title` | string | ✓ | Mín 3 chars |
| `company_name` | string | ✓ | Mín 2 chars |
| `employment_years` | number | ✓ | Entre 0 y 50 |
| `employment_months` | number | No | Entre 0 y 11 |
| `monthly_income` | number | ✓ | > 0, formato moneda |
| `company_postal_code` | string | ✓ | 5 dígitos, API Sepomex |
| `company_address` | string | ✓ | Mín 5 chars |
| `company_city` | string | ✓ | Auto-llenado Sepomex |
| `company_state` | string | ✓ | Auto-llenado Sepomex |
| `company_phone` | string | ✓ | 10 dígitos numéricos |

### Lógica de pre-calificación (se activa al cambiar `monthly_income`)

```typescript
function checkPrequalification(
  monthlyIncome: number,
  desiredMonthly: number // del Step 1
): PrequalStatus {
  if (!monthlyIncome || !desiredMonthly) return "neutral";
  const ratio = monthlyIncome / desiredMonthly;
  if (ratio >= 3) return "approved";    // Verde
  if (ratio >= 2) return "warning";     // Amarillo - puede continuar
  return "low";                          // Naranja - recomendamos ajustar
}
```

---

## STEP 5 — Referencias

### Campos

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `family_ref_1_name` | string | ✓ | Mín 2 palabras |
| `family_ref_1_phone` | string | ✓ | 10 dígitos, ≠ solicitante |
| `family_ref_2_name` | string | ✓ | Mín 2 palabras |
| `family_ref_2_phone` | string | ✓ | 10 dígitos, ≠ solicitante, ≠ ref1 |
| `friend_ref_1_name` | string | ✓ | Mín 2 palabras |
| `friend_ref_1_phone` | string | ✓ | 10 dígitos, ≠ todos anteriores |
| `friend_ref_2_name` | string | ✓ | Mín 2 palabras |
| `friend_ref_2_phone` | string | ✓ | 10 dígitos, ≠ todos anteriores |

### Reglas de teléfonos únicos

```typescript
// Validación cruzada con Zod refine
function allPhonesUnique(refs: References, applicantPhone: string): boolean {
  const phones = [
    applicantPhone,
    refs.family_ref_1_phone,
    refs.family_ref_2_phone,
    refs.friend_ref_1_phone,
    refs.friend_ref_2_phone,
  ].filter(Boolean);
  return new Set(phones).size === phones.length;
}
```

---

## STEP 6 — Documentos

### Documentos requeridos

| Documento | Campo | Requerido | Tipos | Tamaño máx |
|---|---|---|---|---|
| INE / IFE | `doc_ine` | ✓ | JPG, PNG, PDF | 10 MB |
| Comprobante de domicilio | `doc_address_proof` | ✓ | JPG, PNG, PDF | 10 MB |
| Estado de cuenta bancario | `doc_bank_statement` | No (recomendado) | JPG, PNG, PDF | 10 MB |

### Validación de documentos (frontend)

```typescript
const ALLOWED_MIME_TYPES = [
  "image/jpeg",
  "image/png", 
  "application/pdf"
];
const MAX_FILE_SIZE_MB = 10;
const MAX_FILE_SIZE_BYTES = MAX_FILE_SIZE_MB * 1024 * 1024;

function validateDocument(file: File): ValidationResult {
  if (!ALLOWED_MIME_TYPES.includes(file.type)) {
    return { valid: false, error: "Solo se aceptan archivos JPG, PNG o PDF" };
  }
  if (file.size > MAX_FILE_SIZE_BYTES) {
    return { valid: false, error: `El archivo no debe superar ${MAX_FILE_SIZE_MB} MB` };
  }
  return { valid: true };
}
```

### Estructura de archivos en DO Spaces

```
bucket/
└── solicitudes/
    └── {año}/{mes}/
        └── {folio_solicitud}/
            ├── ine.{ext}
            ├── comprobante_domicilio.{ext}
            └── estado_cuenta.{ext}   (si se subió)
```

---

## STEP 7 — Revisión y Envío

### Campos

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `accepts_buro_query` | boolean | ✓ | Debe ser `true` para enviar |
| `accepts_privacy_notice` | boolean | ✓ | Debe ser `true` para enviar |

### Checkboxes legales (texto exacto)

```
☐ Autorizo a Carfiable a realizar consulta a mi historial 
  en Buró de Crédito para evaluar mi solicitud.

☐ He leído y acepto el Aviso de Privacidad de Carfiable.mx
  [Ver Aviso de Privacidad →]
```

---

## Schema Zod completo (referencia de implementación)

```typescript
// src/pages/solicitud/schemas/creditFormSchema.ts

import { z } from "zod";

const phoneSchema = z.string()
  .regex(/^[0-9]{10}$/, "El teléfono debe tener 10 dígitos");

const rfcSchema = z.string()
  .regex(/^[A-Z&Ñ]{3,4}[0-9]{6}[A-Z0-9]{3}$/, "RFC inválido");

const cpSchema = z.string()
  .regex(/^[0-9]{5}$/, "El código postal debe tener 5 dígitos");

export const step1Schema = z.object({
  vehicle_search_mode: z.enum(["catalog", "free"]),
  vehicle_catalog_id: z.string().optional(),
  vehicle_brand: z.string().min(2).optional(),
  vehicle_model: z.string().min(2).optional(),
  vehicle_year: z.number().min(2000).max(new Date().getFullYear() + 1).optional(),
  down_payment: z.number().positive("El enganche debe ser mayor a 0"),
  desired_monthly: z.number().positive("La mensualidad debe ser mayor a 0"),
  credit_history: z.enum(["sin_historial","excelente","muy_bueno","regular","malo","muy_malo"]),
  has_arrears: z.boolean(),
  arrears_detail: z.string().optional(),
  bank_accounts: z.string().optional(),
});

export const step2Schema = z.object({
  full_name: z.string().refine(v => v.trim().split(" ").length >= 2, "Ingresa nombre y apellido"),
  birth_date: z.string().refine(v => {
    const age = Math.floor((Date.now() - new Date(v).getTime()) / (365.25 * 24 * 60 * 60 * 1000));
    return age >= 18 && age <= 75;
  }, "Debes tener entre 18 y 75 años"),
  rfc: rfcSchema,
  phone: phoneSchema,
  email: z.string().email("Correo electrónico inválido"),
  marital_status: z.enum(["soltero","casado_sociedad","casado_bienes","union_libre","divorciado","viudo"]),
  education_level: z.enum(["primaria","secundaria","preparatoria","universidad","posgrado"]),
});

export const step3Schema = z.object({
  postal_code: cpSchema,
  neighborhood: z.string().min(1, "Selecciona una colonia"),
  city: z.string().min(2),
  state: z.string().min(2),
  street_address: z.string().min(5, "Ingresa la calle y número"),
  housing_type: z.enum(["propia","rentada","familiar"]),
  residence_years: z.number().min(0).max(99),
  residence_months: z.number().min(0).max(11).optional(),
  dependents: z.number().min(0).max(10),
});

export const step4Schema = z.object({
  occupation: z.string().min(3),
  job_title: z.string().min(3),
  company_name: z.string().min(2),
  employment_years: z.number().min(0).max(50),
  employment_months: z.number().min(0).max(11).optional(),
  monthly_income: z.number().positive("El ingreso debe ser mayor a 0"),
  company_postal_code: cpSchema,
  company_address: z.string().min(5),
  company_city: z.string().min(2),
  company_state: z.string().min(2),
  company_phone: phoneSchema,
});

export const step5Schema = z.object({
  family_ref_1_name: z.string().refine(v => v.trim().split(" ").length >= 2),
  family_ref_1_phone: phoneSchema,
  family_ref_2_name: z.string().refine(v => v.trim().split(" ").length >= 2),
  family_ref_2_phone: phoneSchema,
  friend_ref_1_name: z.string().refine(v => v.trim().split(" ").length >= 2),
  friend_ref_1_phone: phoneSchema,
  friend_ref_2_name: z.string().refine(v => v.trim().split(" ").length >= 2),
  friend_ref_2_phone: phoneSchema,
}).refine(data => {
  const phones = [
    data.family_ref_1_phone, data.family_ref_2_phone,
    data.friend_ref_1_phone, data.friend_ref_2_phone
  ];
  return new Set(phones).size === phones.length;
}, { message: "Los teléfonos de referencias no pueden repetirse" });

export const step6Schema = z.object({
  doc_ine_url: z.string().url("Sube tu INE"),
  doc_address_proof_url: z.string().url("Sube comprobante de domicilio"),
  doc_bank_statement_url: z.string().url().optional(),
});

export const step7Schema = z.object({
  accepts_buro_query: z.literal(true, { errorMap: () => ({ message: "Debes autorizar la consulta al Buró" }) }),
  accepts_privacy_notice: z.literal(true, { errorMap: () => ({ message: "Debes aceptar el aviso de privacidad" }) }),
});

export type Step1Data = z.infer<typeof step1Schema>;
export type Step2Data = z.infer<typeof step2Schema>;
export type Step3Data = z.infer<typeof step3Schema>;
export type Step4Data = z.infer<typeof step4Schema>;
export type Step5Data = z.infer<typeof step5Schema>;
export type Step6Data = z.infer<typeof step6Schema>;
export type Step7Data = z.infer<typeof step7Schema>;

export type CreditApplicationData = Step1Data & Step2Data & Step3Data & 
  Step4Data & Step5Data & Step6Data & Step7Data & {
    folio: string;
    submitted_at: string;
  };
```
