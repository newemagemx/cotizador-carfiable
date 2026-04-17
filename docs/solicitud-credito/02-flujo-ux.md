# Flujo y UX — Solicitud de Crédito Carfiable

## Mapa del flujo completo

```
┌─────────────────────────────────────────────────────┐
│                  ENTRADA AL FLUJO                    │
│  Botón "Solicitar crédito" desde cotizador / nav    │
└──────────────────────┬──────────────────────────────┘
                       ↓
         ┌─────────────────────────┐
         │  ¿Existe borrador?      │
         │  (localStorage check)   │
         └──────┬──────────┬───────┘
             SÍ ↓          ↓ NO
    ┌──────────────┐   ┌──────────────┐
    │ Modal:       │   │   Step 1     │
    │ "Continuar   │   │   Vehículo   │
    │  borrador?"  │   └──────────────┘
    └──────┬───────┘
           ↓
    Restaurar paso guardado
           ↓
┌──────────────────────────────────────────────────────┐
│  STEP 1 — ¿Qué auto estás buscando?                 │
│  • Buscar en catálogo (Supabase) O escribir libre   │
│  • Enganche disponible                              │
│  • Mensualidad máxima deseada                       │
│  • Historial crediticio (Buró)                      │
│  • ¿Tiene atrasos actualmente?                      │
│  • ¿En qué bancos tiene cuenta?                     │
└──────────────────────────────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  STEP 2 — Información Personal                       │
│  • Nombre completo                                   │
│  • Fecha de nacimiento (→ calcula edad)             │
│  • RFC con homoclave (validación formato + checksum) │
│  • Teléfono celular (10 dígitos)                    │
│  • Email personal                                   │
│  • Estado civil                                     │
│  • Nivel de estudios                                │
└──────────────────────────────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  STEP 3 — Domicilio                                  │
│  • Código Postal → autocompletar con API Sepomex    │
│    (colonia [select], ciudad, estado se llenan solos)│
│  • Calle y número                                   │
│  • Tipo de vivienda                                 │
│  • Antigüedad en domicilio                         │
│  • Dependientes económicos                          │
└──────────────────────────────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  STEP 4 — Información Laboral                        │
│  • Ocupación                                        │
│  • Puesto actual                                    │
│  • Nombre de la empresa                             │
│  • Antigüedad en el empleo                         │
│  • Ingresos mensuales netos ← INPUT CLAVE           │
│  • CP de empresa → autocompletar con Sepomex        │
│  • Dirección de empresa                             │
│  • Teléfono de empresa                              │
│                                                      │
│  ⚠ VALIDACIÓN DE PRE-CALIFICACIÓN AQUÍ              │
│  Si ingreso < 3x mensualidad estimada → mostrar     │
│  alerta amigable (no bloquea, solo advierte)        │
└──────────────────────────────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  STEP 5 — Referencias                                │
│  • 2 Referencias familiares (nombre + teléfono)     │
│  • 2 Referencias de amigos (nombre + teléfono)      │
│  • Teléfonos no pueden repetirse entre referencias  │
│    ni coincidir con el del solicitante              │
└──────────────────────────────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  STEP 6 — Documentos                                 │
│  • INE (obligatorio) — frente y vuelta opcionales   │
│  • Comprobante de domicilio (obligatorio)           │
│  • Estado de cuenta bancario (opcional/recomendado) │
│                                                      │
│  Cada documento:                                    │
│  - Drag & drop o tap to select                      │
│  - Tipos permitidos: JPG, PNG, PDF                  │
│  - Tamaño máximo: 10 MB por archivo                 │
│  - Preview thumbnail al subir                       │
│  - Upload inmediato a DO Spaces al seleccionar      │
│  - Indicador de progreso por archivo                │
└──────────────────────────────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  STEP 7 — Revisión y Envío                           │
│  • Resumen completo de todos los pasos              │
│  • Botón "Editar" por sección                       │
│  • Documentos subidos con preview                   │
│  • Checkbox: "Autorizo consulta de Buró de Crédito" │
│  • Checkbox: "Acepto Aviso de Privacidad"           │
│  • Botón "Enviar solicitud"                         │
└──────────────────────────────────────────────────────┘
                       ↓
         ┌──────────────────────────┐
         │  Proceso de envío:       │
         │  1. POST a n8n webhook  │
         │  2. Append a Google     │
         │     Sheets              │
         │  3. Guardar en Supabase │
         │  4. Limpiar borrador    │
         └──────────┬───────────────┘
                    ↓
┌──────────────────────────────────────────────────────┐
│  PÁGINA DE ÉXITO (/solicitud/exito)                  │
│  • Animación de éxito (checkmark animado)           │
│  • "Tu solicitud fue recibida"                      │
│  • Número de folio (generado al enviar)             │
│  • Resumen breve: nombre, auto, enganche            │
│  • Próximos pasos (qué esperar)                     │
│  • "Un asesor te contactará en menos de 24 horas"  │
│  • Botón WhatsApp para contacto inmediato           │
│  • Botón para nueva cotización                      │
└──────────────────────────────────────────────────────┘
```

---

## Comportamiento del borrador (localStorage)

```
Evento: onChange en cualquier campo
  → useDraftSave hook dispara debounce (800ms)
  → Serializa estado actual a JSON
  → Guarda en localStorage key: "carfiable_credit_draft"
  → Incluye: { step, formData, timestamp }

Al cargar /solicitud:
  → Verifica si existe draft
  → Si draft.timestamp < 7 días → ofrecer continuar
  → Si draft.timestamp > 7 días → borrar silenciosamente
  → Modal: "Tienes una solicitud en progreso ¿Continuar o empezar de nuevo?"

Al enviar exitosamente:
  → Limpiar localStorage.removeItem("carfiable_credit_draft")
```

---

## Lógica de pre-calificación (Step 4)

```
Regla: ingreso_mensual >= mensualidad_deseada × 3

Si NO se cumple:
  → Mostrar componente <PrequalWarning />
  → Texto: "Tu ingreso declarado podría ser bajo para la mensualidad que buscas.
             Puedes continuar, pero te recomendamos ajustar el enganche o 
             considerar un auto de menor valor."
  → Color: amarillo/naranja (warning, no error)
  → El usuario PUEDE continuar (no bloquea)
  → Si ajusta ingresos y ya cumple → ocultar automáticamente

Si se cumple:
  → Mostrar indicador verde: "Tu perfil de ingreso es adecuado ✓"
```

---

## Navegación entre pasos

| Acción | Comportamiento |
|---|---|
| Botón "Continuar" | Valida campos del step actual → avanza |
| Botón "Atrás" | Regresa sin validar → mantiene datos |
| Click en número de paso (StepIndicator) | Solo permite ir a pasos ya completados |
| Botón "Editar" en Step 7 | Navega directo al paso correspondiente |
| Refresh de página | Restaura desde borrador de localStorage |
| URL directa `/solicitud` | Siempre inicia en Step 1 (o borrador si existe) |

---

## Transiciones y animaciones

Usar `Framer Motion` (ya instalado):

```
Cambio de step:
  → Step saliente: slide-out hacia la izquierda + fade out
  → Step entrante: slide-in desde la derecha + fade in
  → Duración: 250ms, easing: easeInOut

Al avanzar: slide hacia izquierda
Al retroceder: slide hacia derecha

Barra de progreso:
  → Animación de llenado gradual (spring animation)

Página de éxito:
  → Checkmark animado con stroke-dasharray
  → Confetti o partículas ligeras (Framer Motion)
  → Cards con stagger animation (cada elemento entra con delay)
```

---

## Diseño del Step Indicator (móvil)

```
Móvil (≤768px):
┌─────────────────────────────────────────┐
│  Paso 3 de 7   ████████░░░░░░░ 43%      │
│  Domicilio                              │
└─────────────────────────────────────────┘

Desktop (>768px):
┌──────────────────────────────────────────────────────┐
│  ①Auto  ②Personal  ③Domicilio  ④Laboral  ⑤Refs  ⑥Docs  ⑦Revisión │
│  ✓      ✓          ●           ○         ○      ○    ○          │
└──────────────────────────────────────────────────────┘
```

---

## Diseño de cards de documentos (Step 6)

```
Estado vacío:
┌─────────────────────────────────────┐
│    📄                               │
│    INE / Identificación oficial     │
│    Obligatorio                      │
│                                     │
│    [ Seleccionar archivo ]          │
│    o arrastra aquí                  │
│    JPG, PNG o PDF · Máx 10 MB       │
└─────────────────────────────────────┘

Estado subiendo:
┌─────────────────────────────────────┐
│    📄 ine_frente.jpg                │
│    ████████████░░░░  72%            │
│    Subiendo...                      │
└─────────────────────────────────────┘

Estado completado:
┌─────────────────────────────────────┐
│  [preview thumbnail]   ✓ Subido     │
│  ine_frente.jpg                     │
│  2.3 MB                 [ Cambiar ] │
└─────────────────────────────────────┘

Estado error:
┌─────────────────────────────────────┐
│    ⚠️  Error al subir               │
│    El archivo es mayor a 10 MB      │
│    [ Intentar de nuevo ]            │
└─────────────────────────────────────┘
```

---

## Página de éxito

```
┌─────────────────────────────────────┐
│                                     │
│         ✅ (animación)              │
│                                     │
│   ¡Solicitud enviada con éxito!     │
│                                     │
│   Folio: CF-2024-00847             │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ Auto: Honda Civic 2020      │   │
│  │ Enganche: $45,000           │   │
│  │ Solicitante: Juan Pérez     │   │
│  └─────────────────────────────┘   │
│                                     │
│  📋 ¿Qué sigue?                    │
│  1. Un asesor revisará tu solicitud │
│  2. Te contactaremos en < 24 hrs   │
│  3. Podrías necesitar documentos   │
│     adicionales                     │
│                                     │
│  [ 💬 Contactar por WhatsApp ]     │
│  [ Hacer una cotización ]           │
│                                     │
└─────────────────────────────────────┘
```
