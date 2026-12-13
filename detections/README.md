# Reglas Sigma y búsquedas de Splunk

Las reglas conservan sus UUID, fechas y lógica de detección. Siguen en estado `experimental`. Los nombres describen las señales que seleccionan. Atribuir una coincidencia a una herramienta o a una sesión concreta requiere más contexto.

| Regla | Predicado | Límites de cobertura |
| --- | --- | --- |
| [LSASS](lsass_process_access.yml) · [SPL](../queries/lsass_access.spl) | Sysmon 10 y destino con sufijo `\lsass.exe` | Windows y el software de seguridad generan accesos legítimos. La política `ProcessAccess` puede excluir eventos |
| [AS-REP](asrep_roasting_rc4.yml) · [SPL](../queries/asrep_roasting.spl) | Security 4768, `TicketEncryptionType='0x17'` y `PreAuthType='0'` | Las cuentas heredadas pueden coincidir. Otros cifrados y campos sin extraer quedan fuera |
| [SharpHound](sharphound_enumeration.yml) · [SPL](../queries/sharphound_enumeration.spl) | Sysmon 1 por nombre original o línea de comandos, o Sysmon 11 por sufijo `_BloodHound.zip` | Ejercicios autorizados y archivos con el mismo nombre pueden coincidir. Salidas personalizadas o un EID 11 ausente pueden quedar fuera |

En LSASS, `SourceImage`, `GrantedAccess` y `CallTrace` ayudan a revisar la coincidencia. Sigue pendiente una línea base para decidir exclusiones. Para Kerberos, `Status` se proyecta como columna. La referencia histórica muestra `Status=0x0` con `PreAuthType=2`. Hace falta verificar `PreAuthType=0` junto con RC4 en los eventos de interés. [Evento 4768 en Microsoft Learn](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4768)

Para SharpHound, la rama EID 11 se incorporó después de la búsqueda histórica centrada en EID 1. Las ramas son independientes y carecen de correlación por proceso o por tiempo. T1087.002 orienta el análisis al descubrimiento de cuentas del dominio. Alcance de la enumeración y relaciones de confianza requieren evidencia específica.

## Revisión con Sigma CLI

Sigma CLI 4.1.2, pySigma 2.4.0 y el backend Splunk 3.0.0 comprobaron y convirtieron las tres reglas con `splunk_windows`. La comprobación reportó cero errores de regla o condición y cinco avisos. Cuatro señalan el uso de la fuente Sysmon específica en las selecciones de EID 1, 10 y 11. Se conserva por su correspondencia con el canal de Windows y para mantener las ramas de SharpHound en una sola regla. El quinto señala el `'0'` de `PreAuthType` como cadena. Se conserva porque Microsoft documenta el campo de Windows como cadena Unicode.

El pipeline mapea `EventID` a `EventCode` y genera fuentes `WinEventLog:`. Las consultas manuales usan las fuentes `XmlWinEventLog:` del laboratorio y añaden `index="ad_lab"`, el host `DC01` en 4768 y columnas de contexto. En SharpHound, la conversión usa `IN` para las dos subcadenas de comando. La consulta manual expresa las alternativas con `OR`. Los predicados de detección conservan su intención. Los filtros de fuente e índice afectan a qué eventos recibe la búsqueda.

La conversión local produjo SPL. Quedan pendientes la ejecución en Splunk, la corroboración de campos extraídos y la evaluación con eventos representativos. [Especificación Sigma](https://sigmahq.io/sigma-specification/specification/sigma-rules-specification.html) · [Pipeline Windows del backend Splunk](https://github.com/SigmaHQ/pySigma-backend-splunk/blob/main/sigma/pipelines/splunk/splunk.py)
