# Plan General — Solicitud de Crédito Carfiable

## Objetivo

Reemplazar el formulario WordPress estático de `wp.carfiable.mx/solicitud-de-credito/` por una solicitud de crédito moderna, interactiva y mobile-first, integrada dentro de la app React del cotizador existente (`cotizador-carfiable`).

---

## Contexto del proyecto

| Elemento | Detalle |
|---|---|
| **Empresa** | Carfiable.mx — crédito automotriz para seminuevos |
| **Tipo de solicitante** | Solo personas físicas |
| **Tipo de crédito** | Únicamente autos seminuevos |
| **Dispositivo principal** | Móvil (mobile-first) |
| **Ubicación en proyecto** | Nueva ruta `/solicitud` dentro del cotizador React |
| **Estado actual** | Formulario HTML monolítico sin pasos ni validaciones reales |

---

## Problemas del formulario actual

1. Un solo scroll interminable — sin pasos ni progreso visual
2. Sin validaciones de datos (RFC, CP, teléfono, etc.)
3. Sin integración con catálogo de autos (texto libre)
4. Documentos sin validación de tipo ni peso
5. Sin guardado de borrador
6. Sin integración con Google Sheets, webhook o almacenamiento de documentos
7. No responsive / no mobile-first
8. Sin retroalimentación al solicitante sobre su perfil
9. Sin página de confirmación post-envío

---

## Arquitectura general

```
React App (cotizador-carfiable)
│
├── /solicitud                    ← Nueva ruta principal
│   ├── CreditApplicationPage     ← Orquestador del wizard
│   ├── steps/
│   │   ├── Step1Vehicle.tsx      ← Auto + detalles del crédito
│   │   ├── Step2Personal.tsx     ← Datos personales
│   │   ├── Step3Address.tsx      ← Domicilio (con API Sepomex)
│   │   ├── Step4Employment.tsx   ← Información laboral
│   │   ├── Step5References.tsx   ← Referencias familiares y amigos
│   │   ├── Step6Documents.tsx    ← Subida de documentos
│   │   └── Step7Review.tsx       ← Revisión antes de enviar
│   ├── components/
│   │   ├── StepIndicator.tsx
│   │   ├── DocumentUpload.tsx
│   │   ├── PrequalWarning.tsx
│   │   └── SuccessPage.tsx
│   ├── hooks/
│   │   ├── useCreditForm.ts      ← Estado global del wizard
│   │   ├── useSepomex.ts         ← API código postal
│   │   ├── useDocumentUpload.ts  ← Upload a DO Spaces
│   │   └── useDraftSave.ts       ← localStorage draft
│   ├── services/
│   │   ├── sheetsService.ts      ← Google Sheets API
│   │   ├── webhookService.ts     ← n8n webhook
│   │   └── spacesService.ts      ← DigitalOcean Spaces
│   ├── schemas/
│   │   └── creditFormSchema.ts   ← Zod schemas por step
│   └── types/
│       └── creditApplication.ts  ← TypeScript types
```

---

## Stack tecnológico

### Ya disponible en el proyecto
| Tecnología | Uso |
|---|---|
| React 18 + TypeScript | Framework base |
| Vite | Build tool |
| shadcn/ui + Radix UI | Componentes UI |
| Tailwind CSS | Estilos |
| React Hook Form + Zod | Manejo y validación de formularios |
| Framer Motion | Animaciones entre pasos |
| Supabase | Base de datos + catálogo de autos |
| React Router DOM | Rutas |
| Sonner | Toast notifications |

### Nuevas dependencias a agregar
| Paquete | Propósito |
|---|---|
| `@aws-sdk/client-s3` | Upload a DigitalOcean Spaces (compatible S3) |
| `react-dropzone` | Drag & drop para documentos |
| `googleapis` | Google Sheets API v4 |

> **DigitalOcean Spaces** es 100% compatible con la API de S3, por lo que `@aws-sdk/client-s3` funciona perfectamente configurando el endpoint de DO.

---

## Variables de entorno requeridas

```env
# DigitalOcean Spaces
VITE_DO_SPACES_ENDPOINT=https://<region>.digitaloceanspaces.com
VITE_DO_SPACES_BUCKET=<nombre-del-bucket>
VITE_DO_SPACES_ACCESS_KEY=<access-key>
VITE_DO_SPACES_SECRET_KEY=<secret-key>
VITE_DO_SPACES_REGION=<region>          # ej: nyc3

# Google Sheets (a través de Supabase Edge Function)
SHEETS_SPREADSHEET_ID=<id-del-sheet>
GOOGLE_SERVICE_ACCOUNT_EMAIL=<email>
GOOGLE_PRIVATE_KEY=<private-key>

# n8n Webhook
VITE_CREDIT_WEBHOOK_URL=<url-del-webhook-n8n>

# Sepomex API (gratuita)
VITE_SEPOMEX_API_URL=https://api.zippopotam.us/MX
```

> Las credenciales de Google Sheets y Spaces deben vivir en variables de servidor (Supabase Edge Function), nunca expuestas al cliente. Solo `VITE_*` van al frontend.

---

## Paleta de colores (del cotizador existente)

```css
--primary:    hsl(210 100% 50%)   /* #0080FF — Azul Carfiable */
--background: hsl(210 40% 98%)    /* Fondo claro */
--foreground: hsl(222.2 84% 4.9%) /* Texto oscuro */
--border:     hsl(214.3 31.8% 91.4%)
--radius:     0.75rem
```

> Verificar y actualizar contra los colores reales de carfiable.mx antes de producción.

---

## Principios de diseño UX

1. **Mobile-first** — diseñado para 375px, adaptado para desktop
2. **Un concepto por paso** — no saturar al usuario con muchos campos a la vez
3. **Progreso visible** — barra de avance siempre presente
4. **Borrador automático** — localStorage guarda el estado entre sesiones
5. **Feedback inmediato** — validaciones en tiempo real, no solo al submit
6. **Lenguaje humano** — mensajes de error claros y amigables, sin tecnicismos
7. **Advertencia temprana** — si el ingreso no cubre 3x la mensualidad estimada, avisar antes de continuar
8. **Éxito celebrado** — pantalla de confirmación con animación y próximos pasos claros

---

## Ruta de navegación

```
/              ← Cotizador existente (sin cambios)
/seller        ← Vendedor existente (sin cambios)
/solicitud     ← Nueva: solicitud de crédito
/solicitud/exito  ← Nueva: página de confirmación
```
