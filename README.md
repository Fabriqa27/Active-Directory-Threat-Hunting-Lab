# Active Directory Threat Hunting Lab

[Español](README.md) · [English](README.en.md)

En mi laboratorio de Active Directory, propio, controlado y autorizado, investigué en Splunk tres señales de seguridad vinculadas a LSASS, Kerberos y SharpHound. Monté el entorno en VirtualBox, configuré el envío de registros con Sysmon y Splunk Universal Forwarder, y escribí búsquedas SPL y reglas Sigma a partir de las observaciones históricas. El trabajo abarca ingesta, triaje de eventos Windows, diseño de detecciones y comprobaciones de endurecimiento.

Las capturas se sanearon para proteger datos sensibles. Los pies distinguen los recortes continuos, los montajes de regiones de una misma captura y el uso de máscaras de privacidad.

## Arquitectura del laboratorio

```mermaid
flowchart LR
    subgraph Lab["VirtualBox NAT Network 10.10.10.0/24"]
        WS["Workstation<br/>10.10.10.20"]
        DC["DC01<br/>10.10.10.10"]
        SOC["Ubuntu-SOC<br/>10.10.10.30"]
        WS -->|"LDAP / Kerberos"| DC
        WS -->|"Sysmon via Universal Forwarder · TCP 9997"| SOC
        DC -->|"Windows Security via Universal Forwarder · TCP 9997"| SOC
    end
```

| Activo | IP | Rol documentado |
| --- | --- | --- |
| DC01 | `10.10.10.10` | Windows Server 2022 Core, AD DS y DNS para `tecno.local` |
| Workstation | `10.10.10.20` | Windows 10 Pro unido al dominio, Sysmon y Splunk Universal Forwarder |
| Ubuntu-SOC | `10.10.10.30` | Ubuntu Server, Splunk Enterprise, receptor TCP `9997` e índice `ad_lab` |

La NAT Network permite comunicación interna y puede dar salida a otras redes. El [detalle de arquitectura](architecture/lab-topology.md) documenta los flujos y sus límites.

## 1. Infraestructura y BadBlood

Después de poblar el directorio con BadBlood, el recuento mostró 2.492 usuarios, 547 grupos, 223 unidades organizativas y 101 equipos. Son los totales del directorio en ese momento. El desglose por origen sigue pendiente.

![Recuentos de usuarios, grupos, unidades organizativas y equipos en Active Directory](screenshots/01-infra-recuentos-directorio.png)

*Montaje de cuatro regiones de una misma captura de los recuentos del directorio.*

## 2. Ingesta y telemetría

Splunk Enterprise 10.4.2 recibió eventos del canal Sysmon Operational de la estación y del registro Security de DC01 en `ad_lab`. Los 61 eventos corresponden a la búsqueda histórica de la captura, cuyo detalle incluye el canal operativo de Sysmon. Siguen pendientes las versiones de los forwarders, los add-ons y el valor efectivo de `useACK`.

![Búsqueda histórica de Splunk con 61 eventos y el canal Sysmon Operational visible](screenshots/07-telemetry-splunk-sysmon-operational.png)

*Montaje de dos regiones de una misma captura. Se excluyeron la consulta y el detalle de los eventos.*

![Instalador de Sysmon con esquemas 4.50 y 4.91 y mensajes de inicio del servicio](screenshots/08-telemetry-instalacion-sysmon.png)

*Recorte continuo de la instalación. Se muestran el esquema 4.50 del archivo cargado, el esquema 4.91 de Sysmon y el inicio del controlador y del servicio.*

SwiftOnSecurity fue la base documentada de la configuración. El [fragmento de Sysmon](configs/sysmon_lsass_rule.xml) ilustra una inclusión de `ProcessAccess`. El XML efectivo y su integración se tratan en las [notas de configuración](configs/README.md).

## 3. Emulación controlada

Durante *Assume Breach* usé una sesión estándar del dominio para SharpHound y Rubeus. Para la prueba separada con Mimikatz cerré esa sesión y entré con una cuenta de administrador de dominio que controlaba desde que monté AD. El cambio de sesión y los permisos preexistentes constan por confirmación directa del autor. La evidencia histórica corrobora la actividad LDAP, las respuestas AS-REP y la consola elevada de la prueba de LSASS. El material de autenticación queda privado.

![SharpHound reporta 3.603 objetos procesados y la finalización de la colección](screenshots/09-redteam-sharphound-salida-consola.png)

*Montaje de dos líneas de la misma consola. La cifra es el progreso reportado por SharpHound. Contar cuentas únicas o medir la cobertura requiere evidencia adicional.*

![Listado del ZIP de SharpHound con siete tipos de archivos JSON](screenshots/10-redteam-sharphound-listado-zip.png)

*Recorte continuo con una máscara sobre los prefijos de los nombres. El listado acredita los siete tipos de archivo. Su contenido queda por verificar.*

## 4. Investigaciones y detecciones

| Investigación | Actividad documentada | Eventos o resultados observados | Validación estructural y conversión | Prueba empírica pendiente |
| --- | --- | --- | --- | --- |
| LSASS · [T1003.001](https://attack.mitre.org/techniques/T1003/001/) | Ejercicio separado con permisos administrativos preexistentes | Búsqueda histórica con `EventCode=10` y tres eventos | [Sigma experimental](detections/lsass_process_access.yml) · SPL generada | Probar la regla y la [SPL del laboratorio](queries/lsass_access.spl) sobre eventos con campos de acceso |
| AS-REP Roasting · [T1558.004](https://attack.mitre.org/techniques/T1558/004/) | Respuestas AS-REP desde la sesión estándar | Security 4768 y muestras distintas con RC4 y AES256 | [Sigma experimental](detections/asrep_roasting_rc4.yml) · SPL generada | Probar la regla y la [SPL del laboratorio](queries/asrep_roasting.spl) con RC4 y `PreAuthType=0` en el mismo evento |
| SharpHound · [T1087.002](https://attack.mitre.org/techniques/T1087/002/) | Colección LDAP y listado de archivos de salida | Una fila visible con `SharpHound.exe` en la búsqueda histórica de Sysmon 1 | [Sigma experimental](detections/sharphound_enumeration.yml) · SPL generada | Probar la regla y la [SPL del laboratorio](queries/sharphound_enumeration.spl), incluida la rama nueva para Sysmon 11 |

Sigma CLI reportó cero errores de regla o condición y cinco avisos. Cuatro apuntan a fuentes Sysmon específicas y uno a `PreAuthType` como cadena numérica. Convirtió las tres reglas a SPL. Las [notas de detección](detections/README.md) explican esas decisiones, los filtros locales y los límites de cobertura.

### Acceso a LSASS

El recorte conserva el código de evento y el recuento visible. Identificar el proceso de destino o atribuir los eventos a Mimikatz requiere campos adicionales. Windows y el software de seguridad también generan accesos legítimos a LSASS.

![Búsqueda en Splunk con EventCode 10 y tres eventos](screenshots/05-blueteam-sysmon-acceso-lsass.png)

*Montaje de dos regiones de la misma captura. Conserva el filtro visible y el recuento de resultados.*

### Kerberos

Las dos capturas muestran muestras distintas. Una presenta `PreAuthType=2` y AES256 `0x12`. La otra presenta RC4 `0x17`. Confirmar RC4 junto a `PreAuthType=0`, o sostener un *downgrade*, requiere evidencia adicional.

![Muestra Kerberos con PreAuthType 2 y cifrado AES256 0x12](screenshots/02-blueteam-kerberos-referencia-aes256.png)

*Recorte continuo de dos columnas de la muestra de referencia.*

![Columna TicketEncryptionType con filas RC4 0x17](screenshots/06-blueteam-kerberos-rc4-historico.png)

*Recorte continuo de la muestra RC4, independiente de la referencia AES256.*

### SharpHound

La fila conserva una coincidencia visible con `SharpHound.exe` en `CommandLine`. El código del evento queda fuera del recorte. La rama Sysmon 11 requiere telemetría de creación de archivos y puede omitir nombres personalizados.

![Resultado histórico de Splunk con SharpHound.exe visible en CommandLine](screenshots/11-blueteam-sharphound-resultado-historico.png)

*Montaje de regiones de una misma captura con máscaras sobre la ruta y otros valores.*

## 5. Endurecimiento

La consulta posterior al cambio de AD devolvió cero usuarios con `DoesNotRequirePreAuth` en el alcance consultado. Verificar el efecto sobre eventos 4768 posteriores sigue pendiente.

![Consulta con recuento cero para DoesNotRequirePreAuth después del cambio](screenshots/03-remediation-preautenticacion-recuento-posterior.png)

*Montaje de regiones de una misma captura con la propiedad consultada y el recuento.*

Quedó registrado el ajuste de `RunAsPPL` a `1` y un intento posterior con acceso denegado. Vincular ese fallo con LSA Protection requiere comprobar el arranque protegido de LSASS y el contexto del intento, por ejemplo mediante WinInit 12. Credential Guard quedó fuera de la práctica en Windows 10. [LSA Protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) · [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure)

![Cambio de registro RunAsPPL a 1 con confirmación de la operación](screenshots/04-remediation-lsa-runasppl-ajuste.png)

*Montaje de regiones de una misma captura con el valor y la confirmación.*

![Consola con acceso denegado en un intento posterior de Mimikatz](screenshots/12-remediation-intento-posterior-denegado.png)

*Recorte continuo con máscaras sobre la ruta y los argumentos. La causa de la denegación sigue pendiente.*

## Lecciones del laboratorio

El canal y los campos disponibles delimitan lo que una búsqueda puede detectar. La conversión a SPL ayuda a comprobar la lógica, pero las diferencias de fuente y las extracciones locales se resuelven contrastando eventos reales. Para evaluar un control de endurecimiento, conviene conservar tanto el estado efectivo del control como la evidencia de un intento posterior comparable.

## Créditos y licencia

Laboratorio, reglas y documentación originales de **Fabricio Quesada Araya**. El entorno emplea VirtualBox, Windows, BadBlood, Sysmon y Splunk. Se reconoce la configuración de SwiftOnSecurity como referencia. La [licencia MIT](LICENSE) cubre las contribuciones originales licenciables del autor. Las capturas, interfaces, marcas, referencias y herramientas de terceros se rigen por los derechos y licencias aplicables.
