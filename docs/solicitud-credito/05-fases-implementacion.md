# Fases de Implementación — Solicitud de Crédito Carfiable

## Resumen de fases

| Fase | Nombre | Duración | Prioridad |
|---|---|---|---|
| 1 | Infraestructura y rutas base | 2-3 días | 🔴 Bloqueante |
| 2 | Formulario Step 1-3 con validaciones | 3-4 días | 🔴 Bloqueante |
| 3 | Integraciones API (Sepomex, RFC) | 2 días | 🔴 Bloqueante |
| 4 | Upload de documentos a DO Spaces | 2-3 días | 🔴 Bloqueante |
| 5 | Google Sheets + n8n webhook | 2 días | 🟡 Importante |
| 6 | Steps 4-7 + pre-calificación | 3-4 días | 🔴 Bloqueante |
| 7 | Página de éxito + animaciones | 2 días | 🟡 UX |
| 8 | Testing, mobile, optimización | 3-4 días | 🔴 Bloqueante |

**Total estimado: 19-24 días de trabajo (3-4 semanas)**

---

## FASE 1 — Infraestructura y rutas base (2-3 días)

### Objetivos
- [ ] Crear estructura de carpetas `/pages/solicitud`
- [ ] Componente orquestador `CreditApplicationPage.tsx`
- [ ] Hook `useCreditForm` (estado global con zustand o Context)
- [ ] Integración con React Router (ruta `/solicitud`)
- [ ] Componente `StepIndicator`
- [ ] Sistema de navegación entre pasos

### Tareas

1. **Crear estructura de carpetas**
   ```
   src/pages/solicitud/
   ├── CreditApplicationPage.tsx      (orquestador principal)
   ├── components/
   │   ├── StepIndicator.tsx
   │   ├── StepNavigation.tsx
   │   ├── DraftSaveIndicator.tsx
   │   └── SuccessPage.tsx
   ├── steps/
   │   ├── Step1Vehicle.tsx
   │   ├── Step2Personal.tsx
   │   ├── Step3Address.tsx
   │   ├── Step4Employment.tsx
   │   ├── Step5References.tsx
   │   ├── Step6Documents.tsx
   │   └── Step7Review.tsx
   ├── hooks/
   │   ├── useCreditForm.ts
   │   ├── useSepomex.ts
   │   ├── useDocumentUpload.ts
   │   └── useDraftSave.ts
   ├── services/
   │   ├── sheetsService.ts
   │   ├── webhookService.ts
   │   └── spacesService.ts
   ├── schemas/
   │   └── creditFormSchema.ts
   ├── types/
   │   └── creditApplication.ts
   └── utils/
       └── formatters.ts
   ```

2. **Configurar estado global (Zustand)**
   ```typescript
   // src/pages/solicitud/hooks/useCreditForm.ts
   // Store con persistencia en localStorage
   ```

3. **Agregar ruta en App.tsx**
   ```typescript
   <Route path="/solicitud" element={<CreditApplicationPage />} />
   <Route path="/solicitud/exito" element={<SuccessPage />} />
   ```

4. **Crear StepIndicator responsivo**
   - Móvil: "Paso 3 de 7 | Progreso visual"
   - Desktop: Números conectados horizontales

### Entregables
- ✅ Estructura carpetas lista
- ✅ Componente orquestador funcional
- ✅ Navegación entre pasos
- ✅ Borrador se guarda en localStorage

---

## FASE 2 — Formulario Steps 1-3 + validaciones (3-4 días)

### Objetivos
- [ ] Implementar Step 1: Vehículo (búsqueda + detalle crédito)
- [ ] Implementar Step 2: Datos personales
- [ ] Implementar Step 3: Domicilio (con Sepomex)
- [ ] Validaciones locales con Zod
- [ ] Feedback en tiempo real

### Tareas

**Step 1 — Vehículo**
- [ ] Tab búsqueda catálogo Supabase (query brand/model/year)
- [ ] Tab texto libre (brand/model/year/price)
- [ ] Inputs enganche, mensualidad deseada, historial buró
- [ ] Checkbox atrasos + campo detalle
- [ ] Input bancos
- [ ] Validaciones Zod + error messages

**Step 2 — Personal**
- [ ] Input nombre completo (validar 2+ palabras)
- [ ] Date picker nacimiento (18-75 años)
- [ ] Input RFC con máscara + validación
- [ ] Input teléfono 10 dígitos
- [ ] Input email
- [ ] Select estado civil
- [ ] Select nivel escolaridad
- [ ] Errores inline con colores

**Step 3 — Domicilio**
- [ ] Input CP con trigger en onChange
- [ ] Mostrar spinner mientras carga Sepomex
- [ ] Select colonias (cargar desde API)
- [ ] City y State llenan automáticamente (readonly)
- [ ] Input calle y número
- [ ] Select tipo vivienda
- [ ] Input antigüedad domicilio (años + meses)
- [ ] Input dependientes (0-10)
- [ ] Manejo de errores si CP no existe

### Dependencias nuevas
- Ninguna (ya están disponibles)

### Entregables
- ✅ Steps 1-3 completamente funcionales
- ✅ Validaciones en tiempo real
- ✅ Integración Sepomex funcionando
- ✅ Borrador se guarda tras cada cambio

---

## FASE 3 — Integraciones API (2 días)

### Objetivos
- [ ] Validación RFC con checksum
- [ ] Integración Sepomex completamente funcional
- [ ] Manejo de errores en APIs
- [ ] Caching de búsquedas (CP)

### Tareas

1. **Validación RFC**
   ```typescript
   // src/pages/solicitud/utils/rfcValidator.ts
   // - Regex formato
   // - Algoritmo checksum
   // - Tests unitarios
   ```

2. **Hook useSepomex mejorado**
   - [ ] Debounce en búsqueda
   - [ ] Cache de resultados en sessionStorage
   - [ ] Handling errores con retry
   - [ ] Spinner y estados loading/error

3. **Tests**
   ```bash
   npm test -- rfcValidator.test.ts
   npm test -- useSepomex.test.ts
   ```

### Entregables
- ✅ RFC se valida correctamente
- ✅ Sepomex rápida y con cache
- ✅ Errores manageados gracefully

---

## FASE 4 — Upload de documentos (2-3 días)

### Objetivos
- [ ] Configurar @aws-sdk/client-s3 para DO Spaces
- [ ] Componente DocumentUpload con drag & drop
- [ ] Validación tipo/tamaño archivos
- [ ] Preview de documentos
- [ ] Upload a DO Spaces
- [ ] Almacenar URLs en estado

### Tareas

1. **Instalar y configurar SDK**
   ```bash
   npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
   ```

2. **Crear spacesService.ts**
   - [ ] Inicializar cliente S3
   - [ ] Función uploadDocument
   - [ ] Generación de path con folio
   - [ ] Error handling

3. **Componente DocumentUpload**
   - [ ] Drag & drop zone
   - [ ] Tap/click para seleccionar
   - [ ] Validación MIME type (JPG/PNG/PDF)
   - [ ] Validación tamaño (<10 MB)
   - [ ] Progress bar durante upload
   - [ ] Preview thumbnail
   - [ ] Error message si falla
   - [ ] Botón "Cambiar" para resubir

4. **Step 6 — Documentos**
   - [ ] 3 instancias DocumentUpload (INE, comprobante, estado cta)
   - [ ] INE y comprobante obligatorios
   - [ ] Estado de cuenta opcional
   - [ ] Validación antes de pasar a Step 7

5. **Tests**
   - [ ] Validación de tipos de archivo
   - [ ] Validación de tamaño
   - [ ] Mock del upload

### Entregables
- ✅ Upload a DO Spaces funcional
- ✅ Preview de documentos
- ✅ Error handling robusto

---

## FASE 5 — Google Sheets + n8n (2 días)

### Objetivos
- [ ] Edge Function Supabase para Google Sheets
- [ ] Configuración credenciales Google
- [ ] Servicio de webhook para n8n
- [ ] Payload estructurado

### Tareas

1. **Configurar credenciales Google**
   - [ ] Crear proyecto Google Cloud
   - [ ] Service Account + descargar JSON
   - [ ] Habilitar Google Sheets API
   - [ ] Guardar email y private_key en Supabase secrets
   - [ ] Compartir sheet con email de service account

2. **Crear Edge Function**
   ```bash
   supabase functions new append-to-sheets
   ```
   - [ ] Autenticación con Google JWT
   - [ ] Formateo de row para sheets
   - [ ] Append a rango A:Z
   - [ ] Error handling y retry

3. **Crear Google Sheet**
   - [ ] 40+ columnas (ver documento 03-campos)
   - [ ] Header row con nombres
   - [ ] Formatos: fechas, moneda, etc.
   - [ ] Data validation en algunas columnas

4. **Webhook service**
   - [ ] Función sendToWebhook con payload estructurado
   - [ ] Retry logic si falla
   - [ ] No bloquea el flujo principal

5. **Tests**
   - [ ] Mock de Google API
   - [ ] Validar estructura de payload

### Entregables
- ✅ Google Sheet recibe datos en tiempo real
- ✅ n8n webhook recibe payload correcto
- ✅ No bloquea envío si falla

---

## FASE 6 — Steps 4-7 + Pre-calificación (3-4 días)

### Objetivos
- [ ] Step 4: Información laboral (con Sepomex CP empresa)
- [ ] Step 5: Referencias (validación teléfonos únicos)
- [ ] Step 7: Revisión y envío
- [ ] Lógica de pre-calificación
- [ ] Generación de folio

### Tareas

**Step 4 — Laboral**
- [ ] Inputs: ocupación, puesto, empresa, antigüedad
- [ ] Input ingresos mensuales (validar > 0)
- [ ] CP empresa con Sepomex (auto-fill ciudad/estado)
- [ ] Input dirección, teléfono empresa
- [ ] **AQUÍ ocurre pre-calificación**: si ingreso < 3x mensualidad → mostrar warning

**Step 5 — Referencias**
- [ ] 2 referencias familiares (nombre + tel)
- [ ] 2 referencias amigos (nombre + tel)
- [ ] Validar que todos los teléfonos sean únicos
- [ ] Validar teléfonos ≠ teléfono del solicitante
- [ ] Errores cruzados con Zod refine

**Step 7 — Revisión**
- [ ] Mostrar resumen de todos los pasos
- [ ] Botones "Editar" por sección → navega al step
- [ ] Previews de documentos subidos
- [ ] 2 checkboxes: Buró de Crédito + Aviso Privacidad
- [ ] Botón "Enviar solicitud"
- [ ] Spinner durante envío

**Pre-calificación**
- [ ] Componente `<PrequalWarning />`
- [ ] Mostrar solo si ingreso < 3x mensualidad
- [ ] Color amarillo/naranja
- [ ] Desaparece automáticamente si ingreso se ajusta
- [ ] NO bloquea continuación

**Generación de folio**
- [ ] Formato: CF-YYYYMM-XXXX
- [ ] Generar antes de enviar
- [ ] Guardar en aplicación

### Entregables
- ✅ Steps 4-7 completos
- ✅ Pre-calificación funcionando
- ✅ Validación de referencias únicos
- ✅ Folio generado correctamente

---

## FASE 7 — Página de éxito + animaciones (2 días)

### Objetivos
- [ ] Componente SuccessPage en `/solicitud/exito`
- [ ] Animaciones con Framer Motion
- [ ] Resumen de solicitud
- [ ] Próximos pasos claros
- [ ] Botones de acción

### Tareas

1. **SuccessPage.tsx**
   - [ ] Checkmark animado (SVG con stroke-dasharray)
   - [ ] Texto "¡Solicitud enviada con éxito!"
   - [ ] Mostrar folio (copiar al portapapeles)
   - [ ] Card con resumen: nombre, auto, enganche
   - [ ] Sección "Próximos pasos" (3-4 bullets)
   - [ ] Botón WhatsApp para contacto
   - [ ] Botón para nueva cotización
   - [ ] Botón regreso a inicio

2. **Animaciones**
   - [ ] Checkmark: stroke animation + confetti ligero
   - [ ] Cards: stagger animation (entran una por una)
   - [ ] Transiciones suaves con Framer Motion
   - [ ] No excesivo (mantener profesionalismo)

3. **Responsive**
   - [ ] Móvil: centrado, readable
   - [ ] Desktop: espaciado adecuado

### Entregables
- ✅ SuccessPage funcional y atractiva
- ✅ Animaciones fluidas
- ✅ Móvil y desktop optimizados

---

## FASE 8 — Testing, mobile, optimización (3-4 días)

### Objetivos
- [ ] Pruebas end-to-end (Playwright/Cypress)
- [ ] Optimización mobile (responsive, touch)
- [ ] Performance (bundle size, carga)
- [ ] Accesibilidad (a11y)
- [ ] Documentación de usuario

### Tareas

1. **Testing**
   - [ ] E2E: flujo completo desde Step 1 a exito
   - [ ] Validación: campos rechazados correctamente
   - [ ] Edge cases: CP inválido, documento > 10MB, etc.
   - [ ] Pre-calificación: warning muestra/desaparece correctamente
   - [ ] Borrador: se guarda y restaura

2. **Mobile optimization**
   - [ ] Viewport: 375px mínimo
   - [ ] Touch targets: 44x44px mínimo
   - [ ] Inputs con keyboard type correcto (tel, email, number)
   - [ ] Scroll suave sin jumps
   - [ ] No horizontal scroll
   - [ ] Documento upload en móvil fluido

3. **Performance**
   - [ ] Bundle size (medir con Vite)
   - [ ] Lazy loading de steps (code splitting)
   - [ ] Optimizar imágenes/assets
   - [ ] Lighthouse score > 90

4. **Accesibilidad**
   - [ ] Colores con contraste WCAG AA
   - [ ] Labels asociados a inputs
   - [ ] Errores vinculados con aria-describedby
   - [ ] Navegación con Tab key
   - [ ] Screen reader friendly

5. **Documentación**
   - [ ] README de la feature
   - [ ] Guía para asesores (cómo ver solicitudes)
   - [ ] FAQs para solicitantes

### Entregables
- ✅ E2E tests passed
- ✅ Mobile fully responsive
- ✅ Performance optimizado
- ✅ Accesibilidad completa

---

## Checklist por fase para QA

### Fase 1 ✅
- [ ] Routing funciona, puedo navegar a `/solicitud`
- [ ] StepIndicator muestra avance correcto
- [ ] Botones atrás/siguiente funcionan
- [ ] Borrador se guarda en localStorage

### Fase 2 ✅
- [ ] Step 1: puedo buscar auto en catálogo
- [ ] Step 1: puedo escribir auto libre
- [ ] Step 2: RFC se valida al escribir
- [ ] Step 3: CP busca en Sepomex, llena ciudad/estado

### Fase 3 ✅
- [ ] RFC inválido rechazado
- [ ] CP inválido rechazado
- [ ] Sepomex caché funciona (2ª búsqueda rápida)

### Fase 4 ✅
- [ ] Puedo arrastrar documento a upload zone
- [ ] Archivo > 10MB rechazado
- [ ] Archivo .exe o .docx rechazado
- [ ] Preview muestra thumbnail
- [ ] URLs guardadas en estado

### Fase 5 ✅
- [ ] Google Sheet recibe datos al enviar
- [ ] n8n webhook recibe POST con payload correcto

### Fase 6 ✅
- [ ] Step 4: CP empresa llena ciudad/estado
- [ ] Step 5: teléfono duplicado rechazado
- [ ] Pre-calificación warning muestra si ingreso bajo
- [ ] Step 7: resumen muestra todos los datos
- [ ] Folio generado único

### Fase 7 ✅
- [ ] SuccessPage anima checkmark
- [ ] Folio visible y copiar al portapapeles funciona
- [ ] Links WhatsApp y cotización funcionan

### Fase 8 ✅
- [ ] E2E test: flujo completo pasa
- [ ] Responsive móvil 375px
- [ ] Lighthouse > 90
- [ ] ARIA labels presentes

---

## Cronograma recomendado

```
Semana 1:
  Día 1-2: Fase 1 (infraestructura)
  Día 3-4: Fase 2 (Steps 1-3)
  Día 5: Fase 3 (APIs)

Semana 2:
  Día 6-7: Fase 4 (documentos)
  Día 8-9: Fase 5 (Sheets + webhook)
  Día 10: Fase 6 (Steps 4-7)

Semana 3:
  Día 11-12: Fase 6 cont. + Fase 7 (éxito)
  Día 13-15: Fase 8 (testing + polish)

Semana 4 (si se requiere):
  Ajustes, bugfixes, documentación final
```

---

## Notas importantes

1. **Dependencias internas:** Asegurar que el catálogo de autos existe en Supabase (tabla `cars`) antes de empezar Fase 2.

2. **Secretos/Env vars:** Coordinar con DevOps la configuración de:
   - DO Spaces credentials
   - Google Service Account
   - n8n webhook URL
   - Supabase secrets

3. **Rollout:** Considerar feature flag en `/solicitud` para ir al 10% → 25% → 100% de usuarios.

4. **Monitoreo:** Setup de Sentry o similar para errores en producción.

5. **User feedback:** Posible encuesta post-envío ("¿Fue fácil llenar la solicitud?") para mejorar UX.
