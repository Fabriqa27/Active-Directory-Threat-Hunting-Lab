# Reglas Sigma y búsquedas de Splunk

Las reglas conservan sus UUID, fechas y lógica de detección. Siguen en estado `experimental`. Los nombres describen las señales que seleccionan. Atribuir una coincidencia a una herramienta o a una sesión concreta requiere más contexto.

| Regla | Predicado | Límites de cobertura |
| --- | --- | --- |
| [LSASS](lsass_process_access.yml) · [SPL](../queries/lsass_access.spl) | Sysmon 10 y destino con sufijo `\lsass.exe` | Windows y el software de seguridad generan accesos legítimos. La política `ProcessAccess` puede excluir eventos |
| [AS-REP](asrep_roasting_rc4.yml) · [SPL](../queries/asrep_roasting.spl) | Security 4768, `TicketEncryptionType='0x17'` y `PreAuthType='0'` | Las cuentas heredadas pueden coincidir. Otros cifrados y campos sin extraer quedan fuera |
| [SharpHound](sharphound_enumeration.yml) · [SPL](../queries/sharphound_enumeration.spl) | Sysmon 1 por nombre original o línea de comandos, o Sysmon 11 por sufijo `_BloodHound.zip` | Ejercicios autorizados y archivos con el mismo nombre pueden coincidir. Salidas personalizadas o un EID 11 ausente pueden quedar fuera |

## Qué muestran las búsquedas históricas

**LSASS.** La [búsqueda inicial](../screenshots/05-blueteam-sysmon-acceso-lsass.png) filtra `EventCode=10` y destino `lsass.exe` y muestra tres eventos. La [consulta de contexto](../screenshots/21-blueteam-lsass-campos-acceso.png) devuelve 29 resultados en otra ventana y proyecta `SourceImage`, `TargetImage`, `GrantedAccess` y `CallTrace`. Entre las filas visibles figuran `svchost.exe` y `Sysmon64.exe` como origen. La captura conserva los permisos y el tramo visible de la pila. No atribuye esos accesos a Mimikatz ni justifica aún una exclusión en la regla.

**Kerberos.** En las [filas visibles del Security 4768](../screenshots/06-blueteam-kerberos-rc4-historico.png) aparecen juntos `TicketEncryptionType=0x17`, `PreAuthType=0` y `Status=0x0`. La consulta histórica filtró por RC4 y devolvió **332 resultados**. El tipo de preautenticación y el estado se proyectaron como columnas. La captura permite comprobar la combinación por fila dentro de lo visible. La [muestra AES256 de referencia](../screenshots/02-blueteam-kerberos-referencia-aes256.png) es independiente y muestra `0x12` con `PreAuthType=2` y `Status=0x0`. Quedan pendientes una prueba empírica de la regla y de la SPL final con eventos representativos. [Evento 4768 en Microsoft Learn](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4768)

Una [comprobación histórica de autenticación Kerberos](../screenshots/26-blueteam-kerberos-validation.png) muestra dos filas de Security 4768 en DC01 para el servicio `krbtgt`, con `PreAuthType=2` y `Status=0x0`. Esa tabla omite el tipo de cifrado. Corresponde a una comprobación histórica separada de la muestra AES256 y del filtro RC4. La prueba posterior al endurecimiento sigue pendiente.

![Tabla histórica de Security 4768 con dos filas del servicio krbtgt](../screenshots/26-blueteam-kerberos-validation.png)

*La consulta proyecta el host, la cuenta genérica, el servicio, la dirección de origen, el tipo de preautenticación y el estado.*

**SharpHound.** La [consulta histórica](../screenshots/11-blueteam-sharphound-resultado-historico.png) seleccionaba `EventCode=1` o `11` y usaba como alternativas el nombre original y un filtro amplio de ZIP. Proyectó la fecha, host, `Image`, `CommandLine`, `ParentImage` y `User`. En el único resultado visible aparece `SharpHound.exe`. El código de evento se omitió de la tabla y no se puede asignar a esa fila. La regla actual separa la rama de proceso de la rama de creación de archivo con sufijo `_BloodHound.zip`. No hay correlación entre ramas por proceso ni por tiempo. La rama de archivo aún debe verificarse con Sysmon 11.

![PowerShell mostrando el avance y cierre de la recolección de SharpHound](../screenshots/09-redteam-sharphound-salida-consola.png)

*La consola informa 3.603 objetos procesados y el fin de la ejecución. La cifra mide el avance que reporta la herramienta. El perfil ficticio que confirmó el autor queda visible. Las opciones de la invocación permanecen ocultas.*

![Explorador de Windows con los tipos JSON y tamaños comprimidos del archivo](../screenshots/10-redteam-sharphound-listado-zip.png)

*El listado conserva los siete tipos de JSON, sus tamaños y el prefijo con la fecha y hora del ejercicio. Para verificar objetos, relaciones o cobertura haría falta inspeccionar contenido autorizado y depurado.*

## Revisión con Sigma CLI

Sigma CLI 4.1.2, pySigma 2.4.0 y el backend Splunk 3.0.0 comprobaron la estructura de las tres reglas y generaron su SPL con `splunk_windows`. La comprobación reportó cero errores de regla o condición y cinco avisos. Cuatro señalan el uso de la fuente Sysmon específica en las selecciones de EID 1, 10 y 11. Se conserva por su correspondencia con el canal de Windows y para mantener las ramas de SharpHound en una sola regla. El quinto señala el `'0'` de `PreAuthType` como cadena. Se conserva porque Microsoft documenta el campo de Windows como cadena Unicode.

El pipeline mapea `EventID` a `EventCode` y genera fuentes `WinEventLog:`. Las consultas manuales usan las fuentes `XmlWinEventLog:` del laboratorio y añaden `index="ad_lab"`, el host `DC01` en 4768 y columnas de contexto. En SharpHound, la conversión usa `IN` para las dos subcadenas de comando. La consulta manual expresa las alternativas con `OR`. Los predicados de detección conservan su intención. Los filtros de fuente e índice afectan a qué eventos recibe la búsqueda.

La revisión estructural y la conversión se completaron en la intervención anterior. Siguen pendientes la ejecución de las consultas finales en Splunk, la comprobación de los campos extraídos y la evaluación empírica de las tres reglas con eventos representativos. [Especificación Sigma](https://sigmahq.io/sigma-specification/specification/sigma-rules-specification.html) · [Pipeline Windows del backend Splunk](https://github.com/SigmaHQ/pySigma-backend-splunk/blob/main/sigma/pipelines/splunk/splunk.py)
