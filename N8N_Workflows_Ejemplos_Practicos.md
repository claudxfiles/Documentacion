# 🔄 N8N - Workflows y Ejemplos Prácticos

## 📋 Índice
1. [Workflows para E-commerce](#workflows-para-e-commerce)
2. [Automatización de Marketing](#automatización-de-marketing)
3. [DevOps y Monitoreo](#devops-y-monitoreo)
4. [Gestión de Contenido](#gestión-de-contenido)
5. [Workflows Financieros](#workflows-financieros)
6. [Recursos Humanos](#recursos-humanos)
7. [Workflows de Datos](#workflows-de-datos)
8. [Plantillas Reutilizables](#plantillas-reutilizables)

---

## 🛒 Workflows para E-commerce

### 1. Procesamiento Automático de Pedidos

```mermaid
flowchart TD
    Webhook[🎣 Shopify Webhook<br/>Nuevo Pedido]
    ParseOrder[📋 Parsear Datos del Pedido]
    ValidateStock[📊 Validar Stock]
    StockCheck{📦 ¿Stock Disponible?}
    BackorderEmail[📧 Email Backorder]
    ProcessPayment[💳 Procesar Pago]
    PaymentCheck{💰 ¿Pago Exitoso?}
    PaymentFailEmail[❌ Email Pago Fallido]
    CreateShipment[📦 Crear Envío]
    UpdateInventory[📊 Actualizar Inventario]
    SendConfirmation[✅ Email Confirmación]
    NotifyTeam[👥 Notificar Equipo Ventas]
    UpdateCRM[💼 Actualizar CRM]
    
    Webhook --> ParseOrder
    ParseOrder --> ValidateStock
    ValidateStock --> StockCheck
    StockCheck -->|No| BackorderEmail
    StockCheck -->|Sí| ProcessPayment
    ProcessPayment --> PaymentCheck
    PaymentCheck -->|No| PaymentFailEmail
    PaymentCheck -->|Sí| CreateShipment
    CreateShipment --> UpdateInventory
    UpdateInventory --> SendConfirmation
    SendConfirmation --> NotifyTeam
    NotifyTeam --> UpdateCRM
    
    style Webhook fill:#2ecc71
    style ProcessPayment fill:#e74c3c
    style SendConfirmation fill:#74b9ff
    style NotifyTeam fill:#f39c12
```

**Nodos N8N Utilizados:**
- 🎣 **Webhook Trigger**: Recibir notificación de nuevo pedido
- ⚙️ **Set Node**: Extraer y formatear datos del pedido
- 🌐 **HTTP Request**: Validar stock en sistema de inventario
- ❓ **IF Node**: Condicionales para stock y pago
- 📧 **Email Send**: Notificaciones por email
- 💼 **HubSpot**: Actualizar información del cliente
- 💬 **Slack**: Notificar al equipo de ventas

### 2. Gestión de Carritos Abandonados

```mermaid
flowchart LR
    CartEvent[🛒 Evento Carrito<br/>Google Analytics]
    WaitTime[⏳ Esperar 1 hora]
    CheckStatus[🔍 Verificar Estado]
    StillAbandoned{❓ ¿Aún Abandonado?}
    FirstEmail[📧 Email Recordatorio 1]
    Wait24h[⏳ Esperar 24h]
    SecondEmail[📧 Email Descuento 10%]
    Wait48h[⏳ Esperar 48h]
    FinalEmail[📧 Email Descuento 20%]
    ConversionCheck[📊 Verificar Conversión]
    
    CartEvent --> WaitTime
    WaitTime --> CheckStatus
    CheckStatus --> StillAbandoned
    StillAbandoned -->|Sí| FirstEmail
    StillAbandoned -->|No| ConversionCheck
    FirstEmail --> Wait24h
    Wait24h --> SecondEmail
    SecondEmail --> Wait48h
    Wait48h --> FinalEmail
    FinalEmail --> ConversionCheck
    
    style CartEvent fill:#e74c3c
    style FirstEmail fill:#74b9ff
    style SecondEmail fill:#f39c12
    style FinalEmail fill:#2ecc71
```

**Configuración Específica:**
```json
{
  "waitNode": {
    "amount": 1,
    "unit": "hours"
  },
  "emailSequence": [
    {
      "delay": "1h",
      "discount": "0%",
      "subject": "¿Olvidaste algo en tu carrito?"
    },
    {
      "delay": "24h",
      "discount": "10%",
      "subject": "¡10% de descuento en tu carrito!"
    },
    {
      "delay": "48h",
      "discount": "20%",
      "subject": "Última oportunidad - 20% OFF"
    }
  ]
}
```

### 3. Monitoreo de Reseñas y Reputación

```mermaid
graph TB
    Reviews[⭐ Monitor Reseñas]
    
    Reviews --> Google[🔍 Google Reviews]
    Reviews --> Amazon[📦 Amazon Reviews]
    Reviews --> Facebook[📘 Facebook Reviews]
    Reviews --> TrustPilot[🛡️ TrustPilot]
    
    Google --> ProcessG[📊 Procesar Google]
    Amazon --> ProcessA[📊 Procesar Amazon]
    Facebook --> ProcessF[📊 Procesar Facebook]
    TrustPilot --> ProcessT[📊 Procesar TrustPilot]
    
    ProcessG --> Sentiment[🎭 Análisis Sentimiento]
    ProcessA --> Sentiment
    ProcessF --> Sentiment
    ProcessT --> Sentiment
    
    Sentiment --> Positive{😊 ¿Positiva?}
    Positive -->|Sí| ThankYou[💝 Email Agradecimiento]
    Positive -->|No| Negative[😞 Reseña Negativa]
    
    Negative --> AlertTeam[🚨 Alertar Equipo]
    Negative --> ResponseTemplate[📝 Plantilla Respuesta]
    Negative --> ScheduleCall[📞 Programar Llamada]
    
    ThankYou --> ShareSocial[📱 Compartir en Redes]
    ThankYou --> Newsletter[📧 Incluir en Newsletter]
    
    style Reviews fill:#6c5ce7
    style Positive fill:#2ecc71
    style Negative fill:#e74c3c
    style ThankYou fill:#74b9ff
```

---

## 📢 Automatización de Marketing

### 1. Nurturing de Leads por Email

```mermaid
flowchart TD
    NewLead[👤 Nuevo Lead<br/>Formulario Web]
    SegmentLead[🎯 Segmentar Lead]
    LeadScore[📊 Calcular Lead Score]
    ScoreCheck{📈 ¿Score > 50?}
    HighScore[🔥 Lead Caliente]
    LowScore[❄️ Lead Frío]
    
    HighScore --> SalesAlert[🚨 Alertar Ventas]
    HighScore --> PremiumSequence[💎 Secuencia Premium]
    
    LowScore --> NurturingSequence[🌱 Secuencia Nurturing]
    
    NurturingSequence --> Email1[📧 Email Bienvenida]
    Email1 --> Wait3Days[⏳ Esperar 3 días]
    Wait3Days --> Email2[📧 Contenido Educativo]
    Email2 --> Wait7Days[⏳ Esperar 7 días]
    Wait7Days --> Email3[📧 Caso de Éxito]
    Email3 --> Wait14Days[⏳ Esperar 14 días]
    Wait14Days --> Email4[📧 Oferta Especial]
    
    PremiumSequence --> DirectCall[📞 Llamada Directa]
    PremiumSequence --> PersonalizedEmail[💌 Email Personalizado]
    
    style NewLead fill:#2ecc71
    style HighScore fill:#e74c3c
    style LowScore fill:#74b9ff
    style SalesAlert fill:#f39c12
```

**Lead Scoring Logic:**
```javascript
// Function Node para calcular Lead Score
const leadData = $json;
let score = 0;

// Company size
if (leadData.company_size >= 100) score += 30;
else if (leadData.company_size >= 50) score += 20;
else if (leadData.company_size >= 10) score += 10;

// Industry
const highValueIndustries = ['technology', 'finance', 'healthcare'];
if (highValueIndustries.includes(leadData.industry)) score += 25;

// Job title
const decisionMakers = ['ceo', 'cto', 'director', 'manager'];
if (decisionMakers.some(title => 
    leadData.job_title.toLowerCase().includes(title))) score += 20;

// Budget indicated
if (leadData.budget >= 10000) score += 25;
else if (leadData.budget >= 5000) score += 15;

return [{json: {...leadData, lead_score: score}}];
```

### 2. Automatización de Redes Sociales

```mermaid
graph LR
    ContentCalendar[📅 Calendario Contenido<br/>Google Sheets]
    ParseContent[📋 Parsear Contenido]
    ScheduleCheck[⏰ Verificar Horario]
    TimeToPost{🕐 ¿Hora de Publicar?}
    
    TimeToPost -->|Sí| MultiPost[📱 Publicar en Múltiples Plataformas]
    TimeToPost -->|No| WaitNext[⏳ Esperar Siguiente Check]
    
    MultiPost --> Twitter[🐦 Twitter]
    MultiPost --> LinkedIn[💼 LinkedIn]
    MultiPost --> Facebook[📘 Facebook]
    MultiPost --> Instagram[📷 Instagram]
    
    Twitter --> TwitterAnalytics[📊 Analytics Twitter]
    LinkedIn --> LinkedInAnalytics[📊 Analytics LinkedIn]
    Facebook --> FacebookAnalytics[📊 Analytics Facebook]
    Instagram --> InstagramAnalytics[📊 Analytics Instagram]
    
    TwitterAnalytics --> Report[📋 Reporte Consolidado]
    LinkedInAnalytics --> Report
    FacebookAnalytics --> Report
    InstagramAnalytics --> Report
    
    Report --> SendReport[📧 Enviar Reporte Semanal]
    
    WaitNext --> ScheduleCheck
    
    style ContentCalendar fill:#74b9ff
    style MultiPost fill:#2ecc71
    style Report fill:#e84393
```

### 3. A/B Testing Automático de Emails

```mermaid
flowchart TD
    Campaign[📧 Nueva Campaña Email]
    CreateVariants[🔀 Crear Variantes A/B]
    SplitAudience[👥 Dividir Audiencia]
    
    SplitAudience --> GroupA[👤 Grupo A - 25%]
    SplitAudience --> GroupB[👤 Grupo B - 25%]
    SplitAudience --> GroupWait[👥 Grupo Espera - 50%]
    
    GroupA --> SendA[📧 Enviar Variante A]
    GroupB --> SendB[📧 Enviar Variante B]
    
    SendA --> WaitResults[⏳ Esperar 4 horas]
    SendB --> WaitResults
    
    WaitResults --> AnalyzeResults[📊 Analizar Resultados]
    AnalyzeResults --> Winner{🏆 ¿Ganador Claro?}
    
    Winner -->|Sí| SendWinner[📧 Enviar Ganadora al 50%]
    Winner -->|No| SendBoth[📧 Enviar Ambas al 25% c/u]
    
    SendWinner --> FinalReport[📋 Reporte Final]
    SendBoth --> FinalReport
    
    style Campaign fill:#2ecc71
    style CreateVariants fill:#74b9ff
    style Winner fill:#f39c12
    style FinalReport fill:#e84393
```

**Métricas de Evaluación:**
```javascript
// Function Node para determinar ganador
const variantA = $json.variantA;
const variantB = $json.variantB;

const metricsA = {
  openRate: variantA.opens / variantA.sent,
  clickRate: variantA.clicks / variantA.opens,
  conversionRate: variantA.conversions / variantA.clicks
};

const metricsB = {
  openRate: variantB.opens / variantB.sent,
  clickRate: variantB.clicks / variantB.opens,
  conversionRate: variantB.conversions / variantB.clicks
};

// Score compuesto
const scoreA = (metricsA.openRate * 0.3) + (metricsA.clickRate * 0.4) + (metricsA.conversionRate * 0.3);
const scoreB = (metricsB.openRate * 0.3) + (metricsB.clickRate * 0.4) + (metricsB.conversionRate * 0.3);

const winner = scoreA > scoreB ? 'A' : 'B';
const confidenceLevel = Math.abs(scoreA - scoreB) / Math.max(scoreA, scoreB);

return [{json: {
  winner: winner,
  confidence: confidenceLevel,
  shouldSendWinner: confidenceLevel > 0.1,
  metricsA: metricsA,
  metricsB: metricsB
}}];
```

---

## ⚙️ DevOps y Monitoreo

### 1. Pipeline CI/CD Automatizado

```mermaid
flowchart LR
    GitPush[📤 Git Push<br/>GitHub Webhook]
    RunTests[🧪 Ejecutar Tests]
    TestResult{✅ ¿Tests OK?}
    BuildDocker[🐳 Build Docker Image]
    PushRegistry[📦 Push a Registry]
    DeployStaging[🎭 Deploy Staging]
    SmokeTests[💨 Smoke Tests]
    SmokeResult{🔍 ¿Smoke OK?}
    DeployProd[🚀 Deploy Producción]
    HealthCheck[❤️ Health Check]
    NotifySuccess[✅ Notificar Éxito]
    NotifyFailure[❌ Notificar Fallo]
    
    GitPush --> RunTests
    RunTests --> TestResult
    TestResult -->|No| NotifyFailure
    TestResult -->|Sí| BuildDocker
    BuildDocker --> PushRegistry
    PushRegistry --> DeployStaging
    DeployStaging --> SmokeTests
    SmokeTests --> SmokeResult
    SmokeResult -->|No| NotifyFailure
    SmokeResult -->|Sí| DeployProd
    DeployProd --> HealthCheck
    HealthCheck --> NotifySuccess
    
    style GitPush fill:#74b9ff
    style TestResult fill:#f39c12
    style DeployProd fill:#2ecc71
    style NotifySuccess fill:#00b894
    style NotifyFailure fill:#e74c3c
```

**Configuración Jenkins Integration:**
```json
{
  "jenkins": {
    "url": "https://jenkins.company.com",
    "job": "frontend-deploy",
    "parameters": {
      "branch": "{{$json.ref}}",
      "environment": "production",
      "notify_slack": true
    }
  },
  "healthChecks": [
    {
      "url": "https://api.app.com/health",
      "expectedStatus": 200,
      "timeout": 30000
    }
  ]
}
```

### 2. Monitoreo de Aplicaciones

```mermaid
graph TB
    Monitoring[📊 Sistema Monitoreo]
    
    Monitoring --> Metrics[📈 Métricas]
    Monitoring --> Logs[📝 Logs]
    Monitoring --> Uptime[⏱️ Uptime]
    Monitoring --> Performance[⚡ Performance]
    
    Metrics --> CPU[💻 CPU Usage]
    Metrics --> Memory[💾 Memory Usage]
    Metrics --> Disk[💿 Disk Usage]
    Metrics --> Network[🌐 Network]
    
    CPU --> CPUAlert{⚠️ CPU > 80%?}
    Memory --> MemAlert{⚠️ Memory > 90%?}
    Disk --> DiskAlert{⚠️ Disk > 85%?}
    
    CPUAlert -->|Sí| AlertPagerDuty[📞 PagerDuty Alert]
    MemAlert -->|Sí| AlertPagerDuty
    DiskAlert -->|Sí| AlertPagerDuty
    
    Uptime --> UptimeCheck[🔍 HTTP Check]
    UptimeCheck --> UptimeResult{✅ ¿Responde?}
    UptimeResult -->|No| IncidentCreation[🚨 Crear Incidente]
    
    Performance --> ResponseTime[⏱️ Response Time]
    ResponseTime --> ResponseAlert{🐌 > 2 segundos?}
    ResponseAlert -->|Sí| SlackAlert[💬 Slack Alert]
    
    IncidentCreation --> StatusPage[📊 Actualizar Status Page]
    IncidentCreation --> TeamNotification[👥 Notificar Equipo]
    
    style Monitoring fill:#6c5ce7
    style AlertPagerDuty fill:#e74c3c
    style IncidentCreation fill:#ff6b6b
    style SlackAlert fill:#f39c12
```

### 3. Backup Automático y Verificación

```mermaid
flowchart TD
    Schedule[⏰ Cron Schedule<br/>Diario 2 AM]
    DatabaseBackup[💾 Backup Database]
    FileBackup[📁 Backup Files]
    CompressFiles[🗜️ Comprimir Archivos]
    UploadS3[☁️ Subir a S3]
    VerifyBackup[✅ Verificar Integridad]
    BackupTest[🧪 Test Restore]
    TestResult{🔍 ¿Test OK?}
    CleanOldBackups[🧹 Limpiar Backups Antiguos]
    SendReport[📧 Enviar Reporte]
    AlertFailure[🚨 Alertar Fallo]
    
    Schedule --> DatabaseBackup
    Schedule --> FileBackup
    DatabaseBackup --> CompressFiles
    FileBackup --> CompressFiles
    CompressFiles --> UploadS3
    UploadS3 --> VerifyBackup
    VerifyBackup --> BackupTest
    BackupTest --> TestResult
    TestResult -->|Sí| CleanOldBackups
    TestResult -->|No| AlertFailure
    CleanOldBackups --> SendReport
    AlertFailure --> SendReport
    
    style Schedule fill:#74b9ff
    style VerifyBackup fill:#2ecc71
    style TestResult fill:#f39c12
    style AlertFailure fill:#e74c3c
```

---

## 📊 Workflows de Datos

### 1. ETL de Datos de Ventas

```mermaid
flowchart LR
    Sources[📊 Fuentes de Datos]
    
    Sources --> Salesforce[☁️ Salesforce]
    Sources --> Shopify[🛒 Shopify]
    Sources --> GoogleAnalytics[📈 Google Analytics]
    Sources --> Database[💾 Database]
    
    Salesforce --> ExtractSF[📤 Extract SF Data]
    Shopify --> ExtractShop[📤 Extract Shop Data]
    GoogleAnalytics --> ExtractGA[📤 Extract GA Data]
    Database --> ExtractDB[📤 Extract DB Data]
    
    ExtractSF --> Transform[🔄 Transform Data]
    ExtractShop --> Transform
    ExtractGA --> Transform
    ExtractDB --> Transform
    
    Transform --> Normalize[📏 Normalizar]
    Normalize --> Validate[✅ Validar Calidad]
    Validate --> Enrich[💎 Enriquecer Datos]
    Enrich --> LoadDW[📦 Cargar Data Warehouse]
    LoadDW --> UpdateBI[📊 Actualizar BI Dashboard]
    UpdateBI --> NotifyTeam[📧 Notificar Equipo]
    
    style Sources fill:#6c5ce7
    style Transform fill:#74b9ff
    style Validate fill:#2ecc71
    style LoadDW fill:#e84393
```

**Transformación de Datos:**
```javascript
// Function Node para normalizar datos de ventas
const salesData = $json;

// Normalizar formato de fecha
const normalizeDate = (dateStr) => {
  const date = new Date(dateStr);
  return date.toISOString().split('T')[0];
};

// Normalizar moneda
const normalizeAmount = (amount, currency) => {
  const exchangeRates = {
    'USD': 1,
    'EUR': 1.18,
    'GBP': 1.38,
    'CLP': 0.0013
  };
  return amount * (exchangeRates[currency] || 1);
};

const transformedData = salesData.map(sale => ({
  id: sale.id || sale.order_id,
  date: normalizeDate(sale.date || sale.created_at),
  amount_usd: normalizeAmount(sale.amount, sale.currency),
  customer_id: sale.customer_id || sale.customerId,
  product_category: sale.product_category || 'uncategorized',
  sales_channel: sale.channel || 'online',
  region: sale.region || 'unknown'
}));

return transformedData.map(data => ({json: data}));
```

### 2. Monitoreo de Calidad de Datos

```mermaid
graph TB
    DataQuality[🔍 Monitoreo Calidad Datos]
    
    DataQuality --> Completeness[📊 Completitud]
    DataQuality --> Accuracy[🎯 Precisión]
    DataQuality --> Consistency[🔄 Consistencia]
    DataQuality --> Timeliness[⏰ Oportunidad]
    
    Completeness --> MissingFields[❓ Campos Faltantes]
    Completeness --> NullValues[🚫 Valores Nulos]
    
    Accuracy --> DataTypes[🔢 Tipos de Datos]
    Accuracy --> Ranges[📏 Rangos Válidos]
    Accuracy --> Formats[📋 Formatos]
    
    Consistency --> Duplicates[🔄 Duplicados]
    Consistency --> References[🔗 Referencias]
    
    Timeliness --> Freshness[🆕 Frescura]
    Timeliness --> Delays[⏳ Retrasos]
    
    MissingFields --> QualityAlert{⚠️ ¿Calidad < 95%?}
    NullValues --> QualityAlert
    DataTypes --> QualityAlert
    Ranges --> QualityAlert
    Duplicates --> QualityAlert
    Freshness --> QualityAlert
    
    QualityAlert -->|Sí| DataTeamAlert[🚨 Alertar Equipo Datos]
    QualityAlert -->|No| QualityReport[📊 Reporte Calidad]
    
    DataTeamAlert --> AutoFix[🔧 Auto-corrección]
    AutoFix --> QualityReport
    
    style DataQuality fill:#6c5ce7
    style QualityAlert fill:#f39c12
    style DataTeamAlert fill:#e74c3c
    style QualityReport fill:#2ecc71
```

---

## 💰 Workflows Financieros

### 1. Procesamiento de Facturas

```mermaid
flowchart TD
    InvoiceReceived[📧 Factura Recibida<br/>Email con PDF]
    ExtractPDF[📄 Extraer Datos PDF]
    OCRProcessing[🔍 Procesamiento OCR]
    ValidateData[✅ Validar Datos]
    ValidationResult{📊 ¿Datos Válidos?}
    ManualReview[👀 Revisión Manual]
    CheckPO[📋 Verificar Purchase Order]
    POMatch{🔍 ¿Coincide PO?}
    ApprovalNeeded[👤 Requiere Aprobación]
    AutoApprove[✅ Aprobación Automática]
    ProcessPayment[💳 Procesar Pago]
    UpdateAccounting[📊 Actualizar Contabilidad]
    NotifyVendor[📧 Notificar Proveedor]
    
    InvoiceReceived --> ExtractPDF
    ExtractPDF --> OCRProcessing
    OCRProcessing --> ValidateData
    ValidateData --> ValidationResult
    ValidationResult -->|No| ManualReview
    ValidationResult -->|Sí| CheckPO
    ManualReview --> CheckPO
    CheckPO --> POMatch
    POMatch -->|No| ApprovalNeeded
    POMatch -->|Sí| AutoApprove
    ApprovalNeeded --> ProcessPayment
    AutoApprove --> ProcessPayment
    ProcessPayment --> UpdateAccounting
    UpdateAccounting --> NotifyVendor
    
    style InvoiceReceived fill:#74b9ff
    style ValidationResult fill:#f39c12
    style AutoApprove fill:#2ecc71
    style ProcessPayment fill:#e84393
```

### 2. Reconciliación Bancaria Automática

```mermaid
graph LR
    BankAPI[🏦 API Banco]
    AccountingSystem[💼 Sistema Contable]
    
    BankAPI --> FetchTransactions[📥 Obtener Transacciones]
    AccountingSystem --> FetchEntries[📥 Obtener Asientos]
    
    FetchTransactions --> NormalizeBank[📏 Normalizar Datos Banco]
    FetchEntries --> NormalizeAccounting[📏 Normalizar Contabilidad]
    
    NormalizeBank --> MatchEngine[🔍 Motor de Coincidencias]
    NormalizeAccounting --> MatchEngine
    
    MatchEngine --> AutoMatch[✅ Coincidencias Automáticas]
    MatchEngine --> PossibleMatches[❓ Posibles Coincidencias]
    MatchEngine --> Unmatched[❌ Sin Coincidencias]
    
    AutoMatch --> ReconciliationReport[📊 Reporte Reconciliación]
    PossibleMatches --> ManualReview[👀 Revisión Manual]
    Unmatched --> Investigation[🔍 Investigación]
    
    ManualReview --> ReconciliationReport
    Investigation --> ReconciliationReport
    
    style BankAPI fill:#74b9ff
    style MatchEngine fill:#6c5ce7
    style AutoMatch fill:#2ecc71
    style Investigation fill:#e74c3c
```

---

## 👥 Recursos Humanos

### 1. Onboarding de Empleados

```mermaid
flowchart TD
    NewHire[👤 Nuevo Empleado<br/>HR System Trigger]
    CreateAccounts[🔐 Crear Cuentas]
    SetupEmail[📧 Configurar Email]
    SetupSlack[💬 Configurar Slack]
    SetupTools[🛠️ Configurar Herramientas]
    
    CreateAccounts --> SetupEmail
    CreateAccounts --> SetupSlack
    CreateAccounts --> SetupTools
    
    SetupEmail --> SendWelcome[📨 Email Bienvenida]
    SetupSlack --> AddChannels[📢 Agregar a Canales]
    SetupTools --> AssignLicenses[📄 Asignar Licencias]
    
    SendWelcome --> ScheduleMeetings[📅 Programar Reuniones]
    AddChannels --> IntroTeam[👥 Presentar al Equipo]
    AssignLicenses --> TrainingPlan[📚 Plan de Entrenamiento]
    
    ScheduleMeetings --> OnboardingTasks[📋 Tareas Onboarding]
    IntroTeam --> OnboardingTasks
    TrainingPlan --> OnboardingTasks
    
    OnboardingTasks --> TrackProgress[📊 Seguir Progreso]
    TrackProgress --> ProgressCheck{📈 ¿100% Completo?}
    ProgressCheck -->|No| SendReminder[📧 Enviar Recordatorio]
    ProgressCheck -->|Sí| CompletionCertificate[🏆 Certificado Completado]
    
    SendReminder --> TrackProgress
    CompletionCertificate --> NotifyManager[📧 Notificar Manager]
    
    style NewHire fill:#2ecc71
    style CreateAccounts fill:#74b9ff
    style OnboardingTasks fill:#f39c12
    style CompletionCertificate fill:#e84393
```

### 2. Gestión de Ausencias

```mermaid
graph TB
    LeaveRequest[📝 Solicitud Ausencia<br/>Formulario Web]
    ValidateRequest[✅ Validar Solicitud]
    CheckBalance[📊 Verificar Saldo Días]
    BalanceOK{💰 ¿Saldo Suficiente?}
    
    BalanceOK -->|No| RejectRequest[❌ Rechazar Solicitud]
    BalanceOK -->|Sí| ManagerApproval[👤 Aprobación Manager]
    
    ManagerApproval --> ApprovalDecision{✅ ¿Aprobada?}
    ApprovalDecision -->|No| RejectRequest
    ApprovalDecision -->|Sí| ApproveRequest[✅ Aprobar Solicitud]
    
    ApproveRequest --> UpdateCalendar[📅 Actualizar Calendario]
    ApproveRequest --> NotifyTeam[👥 Notificar Equipo]
    ApproveRequest --> UpdatePayroll[💰 Actualizar Nómina]
    ApproveRequest --> SetOutOfOffice[📧 Configurar Fuera de Oficina]
    
    RejectRequest --> NotifyEmployee[📧 Notificar Empleado]
    
    UpdateCalendar --> SendConfirmation[✅ Enviar Confirmación]
    NotifyTeam --> SendConfirmation
    UpdatePayroll --> SendConfirmation
    SetOutOfOffice --> SendConfirmation
    
    style LeaveRequest fill:#74b9ff
    style ManagerApproval fill:#f39c12
    style ApproveRequest fill:#2ecc71
    style RejectRequest fill:#e74c3c
```

---

## 🎭 Plantillas Reutilizables

### Template: Error Handling Universal

```mermaid
graph TB
    Process[⚡ Proceso Principal]
    Error[❌ Error Detectado]
    
    Error --> LogError[📝 Log Error]
    LogError --> ErrorType{🏷️ Tipo Error}
    
    ErrorType --> Temporary[⏳ Error Temporal]
    ErrorType --> Permanent[🚫 Error Permanente]
    ErrorType --> Unknown[❓ Error Desconocido]
    
    Temporary --> Retry[🔄 Reintentar]
    Permanent --> Escalate[⬆️ Escalar]
    Unknown --> Investigate[🔍 Investigar]
    
    Retry --> RetryCount{🔢 ¿< Max Reintentos?}
    RetryCount -->|Sí| WaitBackoff[⏳ Backoff Wait]
    RetryCount -->|No| Escalate
    
    WaitBackoff --> Process
    
    Escalate --> NotifyTeam[👥 Notificar Equipo]
    Escalate --> CreateTicket[🎫 Crear Ticket]
    Escalate --> AlertManager[🚨 Alertar Manager]
    
    Investigate --> DataCollection[📊 Recopilar Datos]
    DataCollection --> AutoAnalysis[🤖 Análisis Automático]
    AutoAnalysis --> Escalate
    
    style Process fill:#2ecc71
    style Error fill:#e74c3c
    style Retry fill:#f39c12
    style Escalate fill:#6c5ce7
```

### Template: Multi-Platform Notification

```mermaid
graph LR
    Notification[📢 Notification Trigger]
    
    Notification --> Priority{⚠️ Prioridad}
    
    Priority --> Low[📝 Baja]
    Priority --> Medium[📧 Media]
    Priority --> High[🚨 Alta]
    Priority --> Critical[🔴 Crítica]
    
    Low --> Email[📧 Email]
    
    Medium --> Email
    Medium --> Slack[💬 Slack]
    
    High --> Email
    High --> Slack
    High --> SMS[📱 SMS]
    
    Critical --> Email
    Critical --> Slack
    Critical --> SMS
    Critical --> PagerDuty[📞 PagerDuty]
    Critical --> Teams[👥 Microsoft Teams]
    
    Email --> TrackDelivery[📊 Track Delivery]
    Slack --> TrackDelivery
    SMS --> TrackDelivery
    PagerDuty --> TrackDelivery
    Teams --> TrackDelivery
    
    TrackDelivery --> DeliveryReport[📋 Delivery Report]
    
    style Notification fill:#6c5ce7
    style Low fill:#2ecc71
    style Medium fill:#f39c12
    style High fill:#ff6b6b
    style Critical fill:#8b0000
```

---

## 📚 Configuraciones Avanzadas

### Configuración de Webhook Robusto

```json
{
  "webhook": {
    "path": "/webhook/orders",
    "httpMethod": "POST",
    "responseMode": "responseNode",
    "authentication": "headerAuth",
    "options": {
      "ignoreBots": true,
      "rawBody": false
    }
  },
  "validation": {
    "requiredHeaders": ["x-signature"],
    "signatureValidation": true,
    "ipWhitelist": ["192.168.1.0/24", "10.0.0.0/8"]
  },
  "errorHandling": {
    "maxRetries": 3,
    "retryDelay": 5000,
    "backoffStrategy": "exponential"
  }
}
```

### Configuración de Rate Limiting

```javascript
// Function Node para implementar rate limiting
const rateLimitKey = $json.source + '_' + $json.action;
const currentTime = Date.now();
const timeWindow = 60 * 1000; // 1 minuto
const maxRequests = 100;

// Obtener o inicializar contador
let requestCount = $context('global', 'rateLimits.' + rateLimitKey) || {
  count: 0,
  windowStart: currentTime
};

// Resetear ventana si ha pasado el tiempo
if (currentTime - requestCount.windowStart > timeWindow) {
  requestCount = {
    count: 1,
    windowStart: currentTime
  };
} else {
  requestCount.count++;
}

// Guardar contador actualizado
$context('global', 'rateLimits.' + rateLimitKey, requestCount);

// Verificar límite
if (requestCount.count > maxRequests) {
  throw new Error(`Rate limit exceeded: ${requestCount.count}/${maxRequests} requests in window`);
}

return [{json: {...$json, rateLimitStatus: requestCount}}];
```

---

*Esta documentación proporciona workflows prácticos y plantillas reutilizables para implementar automatizaciones robustas con N8N* ⚡🔄
