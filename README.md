# 👻 Módulo de Seguridad Ghost
**Herramienta de Endurecimiento de Seguridad de Windows y Azure Basada en PowerShell**

> **Endurecimiento proactivo de seguridad para endpoints de Windows y entornos Azure.** Ghost proporciona funciones de endurecimiento basadas en PowerShell que pueden ayudar a reducir vectores de ataque comunes al deshabilitar servicios y protocolos innecesarios.

## ⚠️ Advertencias Importantes

**PRUEBAS REQUERIDAS**: Siempre pruebe Ghost en entornos no productivos primero. Deshabilitar servicios puede afectar funciones comerciales legítimas.

**NO HAY GARANTÍAS**: Aunque Ghost apunta a vectores de ataque comunes, ninguna herramienta de seguridad puede prevenir todos los ataques. Este es un componente en una estrategia de seguridad integral.

**IMPACTO OPERACIONAL**: Algunas funciones pueden afectar la funcionalidad del sistema. Revise cuidadosamente cada configuración antes del despliegue.

**EVALUACIÓN PROFESIONAL**: Para entornos de producción, consulte con expertos en seguridad para asegurar que las configuraciones estén alineadas con las necesidades de su organización.

## 📊 Panorama de Seguridad

El daño por ransomware alcanzó **$57 mil millones en 2025**, la investigación muestra que muchos ataques exitosos explotan servicios básicos de Windows y configuraciones incorrectas. Los vectores de ataque comunes incluyen:

- **90% de incidentes de ransomware** involucran explotación de RDP
- **Vulnerabilidades SMBv1** habilitaron ataques como WannaCry y NotPetya
- **Macros de documentos** permanecen como método primario de entrega de malware
- **Ataques basados en USB** continúan apuntando a redes air-gap
- **Abuso de PowerShell** ha aumentado significativamente en años recientes

## 🛡️ Funciones de Seguridad de Ghost

Ghost proporciona **16 funciones de endurecimiento de Windows** más **integración de seguridad Azure**:

### Endurecimiento de Endpoint de Windows

| Función | Propósito | Consideraciones |
|----------|---------|----------------|
| `Set-RDP` | Gestiona acceso Remote Desktop | Puede afectar administración remota |
| `Set-SMBv1` | Controla protocolo SMB heredado | Necesario para sistemas muy antiguos |
| `Set-AutoRun` | Controla AutoPlay/AutoRun | Puede afectar conveniencia del usuario |
| `Set-USBStorage` | Limita dispositivos de almacenamiento USB | Puede afectar uso legítimo de USB |
| `Set-Macros` | Controla ejecución de macros de Office | Puede afectar documentos con macros habilitadas |
| `Set-PSRemoting` | Gestiona remoting de PowerShell | Puede afectar gestión remota |
| `Set-WinRM` | Controla Windows Remote Management | Puede afectar administración remota |
| `Set-LLMNR` | Gestiona protocolo de resolución de nombres | Generalmente seguro deshabilitar |
| `Set-NetBIOS` | Controla NetBIOS sobre TCP/IP | Puede afectar aplicaciones heredadas |
| `Set-AdminShares` | Gestiona recursos compartidos administrativos | Puede afectar acceso remoto a archivos |
| `Set-Telemetry` | Controla recolección de datos | Puede afectar capacidades diagnósticas |
| `Set-GuestAccount` | Gestiona cuenta de invitado | Generalmente seguro deshabilitar |
| `Set-ICMP` | Controla respuestas ping | Puede afectar diagnósticos de red |
| `Set-RemoteAssistance` | Gestiona Remote Assistance | Puede afectar operaciones de help desk |
| `Set-NetworkDiscovery` | Controla descubrimiento de red | Puede afectar navegación de red |
| `Set-Firewall` | Gestiona Windows Firewall | Crítico para seguridad de red |

### Seguridad de Nube Azure

| Función | Propósito | Requisitos |
|----------|---------|--------------|
| `Set-AzureSecurityDefaults` | Habilita seguridad básica de Azure AD | Permisos de Microsoft Graph |
| `Set-AzureConditionalAccess` | Configura políticas de acceso | Licenciamiento Azure AD P1/P2 |
| `Set-AzurePrivilegedUsers` | Audita cuentas privilegiadas | Permisos de Global Admin |

### Opciones de Despliegue Empresarial

| Método | Caso de Uso | Requisitos |
|--------|----------|--------------|
| **Ejecución Directa** | Pruebas, entornos pequeños | Derechos de admin local |
| **Group Policy** | Entornos de dominio | Admin de dominio, gestión GP |
| **Microsoft Intune** | Dispositivos gestionados en la nube | Licenciamiento Intune, Graph API |

## 🚀 Inicio Rápido

### Evaluación de Seguridad
```powershell
# Cargar módulo Ghost
Invoke-WebRequest 'https://raw.githubusercontent.com/jimrtyler/Ghost/main/Ghost.ps1' -OutFile .\Ghost.ps1
Get-Content .\Ghost.ps1
. .\Ghost.ps1

# Verificar postura de seguridad actual
Get-Ghost
```

### Endurecimiento Básico (Pruebe Primero)
```powershell
# Endurecimiento esencial - pruebe primero en entorno de laboratorio
Set-Ghost -SMBv1 -AutoRun -Macros

# Revisar cambios
Get-Ghost
```

### Despliegue Empresarial
```powershell
# Despliegue Group Policy (entornos de dominio)
Set-Ghost -SMBv1 -AutoRun -GroupPolicy

# Despliegue Intune (dispositivos gestionados en la nube)
Set-Ghost -SMBv1 -RDP -USBStorage -Intune
```

## 📋 Métodos de Instalación

### Opción 1: Descarga Directa (Pruebas)
```powershell
Invoke-WebRequest 'https://raw.githubusercontent.com/jimrtyler/Ghost/main/Ghost.ps1' -OutFile .\Ghost.ps1
Get-Content .\Ghost.ps1
. .\Ghost.ps1
```

### Opción 2: Instalación de Módulo
```powershell
# Instalar desde PowerShell Gallery (cuando esté disponible)
Install-Module Ghost -Scope CurrentUser
Import-Module Ghost
```

### Opción 3: Despliegue Empresarial
```powershell
# Copiar a ubicación de red para despliegue Group Policy
# Configurar scripts PowerShell de Intune para despliegue en la nube
```

## 💼 Ejemplos de Casos de Uso

### Pequeña Empresa
```powershell
# Protección básica con impacto mínimo
Set-Ghost -SMBv1 -AutoRun -Macros -ICMP
```

### Entorno de Atención Médica
```powershell
# Endurecimiento enfocado en HIPAA
Set-Ghost -SMBv1 -RDP -USBStorage -AdminShares -Telemetry
```

### Servicios Financieros
```powershell
# Configuración de alta seguridad
Set-Ghost -RDP -SMBv1 -AutoRun -USBStorage -Macros -PSRemoting -AdminShares
```

### Organización Cloud-First
```powershell
# Despliegue gestionado por Intune
Connect-IntuneGhost -Interactive
Set-Ghost -SMBv1 -RDP -AutoRun -Macros -Intune
```

## 🔍 Detalles de Funciones

### Funciones de Endurecimiento Principales

#### Servicios de Red
- **RDP**: Bloquea acceso a escritorio remoto o aleatoriza puerto
- **SMBv1**: Deshabilita protocolo heredado de compartición de archivos
- **ICMP**: Previene respuestas ping para reconocimiento
- **LLMNR/NetBIOS**: Bloquea protocolos heredados de resolución de nombres

#### Seguridad de Aplicaciones
- **Macros**: Deshabilita ejecución de macros en aplicaciones Office
- **AutoRun**: Previene ejecución automática desde medios removibles

#### Gestión Remota
- **PSRemoting**: Deshabilita sesiones remotas de PowerShell
- **WinRM**: Detiene Windows Remote Management
- **Remote Assistance**: Bloquea conexiones de asistencia remota

#### Control de Acceso
- **Admin Shares**: Deshabilita recursos compartidos C$, ADMIN$
- **Guest Account**: Deshabilita acceso de cuenta de invitado
- **USB Storage**: Restringe uso de dispositivos USB

### Integración Azure
```powershell
# Conectar a tenant de Azure
Connect-AzureGhost -Interactive

# Habilitar valores predeterminados de seguridad
Set-AzureSecurityDefaults -Enable

# Configurar acceso condicional
Set-AzureConditionalAccess -BlockLegacyAuth -RequireMFA

# Auditar usuarios privilegiados
Set-AzurePrivilegedUsers -AuditOnly
```

### Integración Intune (Nuevo en v2)
```powershell
# Conectar a Intune
Connect-IntuneGhost -Interactive

# Desplegar vía políticas Intune
Set-IntuneGhost -Settings @{
    RDP = $true
    SMBv1 = $true
    USBStorage = $true
    Macros = $true
}
```

## ⚠️ Consideraciones Importantes

### Requisitos de Pruebas
- **Entorno de Laboratorio**: Pruebe primero todas las configuraciones en entorno aislado
- **Despliegue Gradual**: Despliegue gradualmente para identificar problemas
- **Plan de Rollback**: Asegúrese de poder revertir cambios si es necesario
- **Documentación**: Registre qué configuraciones funcionan para su entorno

### Impacto Potencial
- **Productividad del Usuario**: Algunas configuraciones pueden afectar flujos de trabajo diarios
- **Aplicaciones Heredadas**: Sistemas antiguos pueden requerir protocolos específicos
- **Acceso Remoto**: Considere el impacto en administración remota legítima
- **Procesos de Negocio**: Verifique que las configuraciones no rompan funciones críticas

### Limitaciones de Seguridad
- **Defensa en Profundidad**: Ghost es una capa de seguridad, no una solución completa
- **Gestión Continua**: La seguridad requiere monitoreo y actualizaciones continuas
- **Entrenamiento de Usuario**: El control técnico debe emparejarse con conciencia de seguridad
- **Evolución de Amenazas**: Nuevos métodos de ataque pueden eludir protecciones actuales

## 🎯 Ejemplos de Escenarios de Ataque

Aunque Ghost apunta a vectores de ataque comunes, la prevención específica depende de implementación y pruebas apropiadas:

### Ataques Estilo WannaCry
- **Mitigación**: `Set-Ghost -SMBv1` deshabilita el protocolo vulnerable
- **Consideraciones**: Asegúrese de que ningún sistema heredado requiera SMBv1

### Ransomware Basado en RDP
- **Mitigación**: `Set-Ghost -RDP` bloquea acceso a escritorio remoto
- **Consideraciones**: Puede requerir métodos alternativos de acceso remoto

### Malware Basado en Documentos
- **Mitigación**: `Set-Ghost -Macros` deshabilita ejecución de macros
- **Consideraciones**: Puede afectar documentos legítimos con macros habilitadas

### Amenazas Entregadas por USB
- **Mitigación**: `Set-Ghost -USBStorage -AutoRun` restringe funcionalidad USB
- **Consideraciones**: Puede afectar uso legítimo de dispositivos USB

## 🏢 Características Empresariales

### Soporte Group Policy
```powershell
# Aplicar configuraciones vía registro Group Policy
Set-Ghost -SMBv1 -RDP -AutoRun -GroupPolicy

# Las configuraciones se aplican en todo el dominio después de actualización GP
gpupdate /force
```

### Integración Microsoft Intune
```powershell
# Crear políticas Intune para configuraciones Ghost
Set-IntuneGhost -Settings $GhostSettings -Interactive

# Las políticas se despliegan automáticamente a dispositivos gestionados
```

### Reportes de Cumplimiento
```powershell
# Generar reporte de evaluación de seguridad
Get-Ghost | Export-Csv -Path "SecurityAudit-$(Get-Date -Format 'yyyy-MM-dd').csv"

# Reporte de postura de seguridad Azure
Get-AzureGhost | Out-File "AzureSecurityReport.txt"
```

## 📚 Mejores Prácticas

### Antes del Despliegue
1. **Documentar Estado Actual**: Ejecutar `Get-Ghost` antes de cambios
2. **Probar Cuidadosamente**: Validar en entorno no productivo
3. **Planear Rollback**: Saber cómo revertir cada configuración
4. **Revisión de Stakeholders**: Asegurar que unidades de negocio aprueben cambios

### Durante el Despliegue
1. **Enfoque Gradual**: Desplegar primero a grupos piloto
2. **Monitorear Impacto**: Observar quejas de usuarios o problemas del sistema
3. **Documentar Problemas**: Registrar cualquier problema para referencia futura
4. **Comunicar Cambios**: Informar a usuarios sobre mejoras de seguridad

### Después del Despliegue
1. **Evaluación Regular**: Ejecutar periódicamente `Get-Ghost` para verificar configuraciones
2. **Actualizar Documentación**: Mantener configuraciones de seguridad actuales
3. **Revisar Efectividad**: Monitorear incidentes de seguridad
4. **Mejora Continua**: Ajustar configuraciones basado en panorama de amenazas

## 🔧 Solución de Problemas

### Problemas Comunes
- **Errores de Permisos**: Asegurar sesión PowerShell elevada
- **Dependencias de Servicios**: Algunos servicios pueden tener dependencias
- **Compatibilidad de Aplicaciones**: Probar con aplicaciones de negocio
- **Conectividad de Red**: Verificar que acceso remoto aún funcione

### Opciones de Recuperación
```powershell
# Re-habilitar servicios específicos si es necesario
Set-RDP -Enable
Set-SMBv1 -Enable
Set-AutoRun -Enable
Set-Macros -Enable
```

## 👨‍💻 Sobre el Autor

**Jim Tyler** - Microsoft MVP para PowerShell
- **YouTube**: [@PowerShellEngineer](https://youtube.com/@PowerShellEngineer) (10,000+ suscriptores)
- **Newsletter**: [PowerShell.News](https://powershell.news) - Inteligencia de seguridad semanal
- **Autor**: "PowerShell for Systems Engineers"
- **Experiencia**: Décadas de automatización PowerShell y seguridad Windows

## 📄 Licencia y Descargo de Responsabilidad

### Licencia MIT
Ghost se proporciona bajo la Licencia MIT para uso, modificación y distribución gratuitos.

### Descargo de Responsabilidad de Seguridad
- **Sin Garantía**: Ghost se proporciona "tal como está" sin garantía de ningún tipo
- **Pruebas Requeridas**: Siempre pruebe en entornos no productivos primero
- **Orientación Profesional**: Consulte con profesionales de seguridad para despliegues de producción
- **Impacto Operacional**: Los autores no son responsables de ninguna interrupción operacional
- **Seguridad Integral**: Ghost es un componente en una estrategia de seguridad completa

### Soporte
- **GitHub Issues**: [Reportar errores o solicitar características](https://github.com/jimrtyler/Ghost/issues)
- **Documentación**: Use `Get-Help <function> -Full` para ayuda detallada
- **Comunidad**: Foros de comunidad PowerShell y seguridad

---

**🔒 Fortalezca su postura de seguridad con Ghost - pero siempre pruebe primero.**

```powershell
# Comience con evaluación, no con suposiciones
Get-Ghost
```

**⭐ ¡Dé una estrella a este repositorio si Ghost ayuda a mejorar su postura de seguridad!**