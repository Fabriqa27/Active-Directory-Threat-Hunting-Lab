# Configuración de Sysmon y notas de validación

La captura histórica de instalación muestra que Sysmon validó un archivo de esquema 4.50 y que el esquema del binario era 4.91. También registra el inicio del controlador y del servicio. El XML completo que se cargó queda pendiente de recuperación.

El [fragmento LSASS](sysmon_lsass_rule.xml) ilustra una regla `ProcessAccess` para `C:\Windows\system32\lsass.exe`. Tiene `RuleGroup` como raíz y está destinado a integrarse dentro de `EventFiltering`. Se comprobó que está bien formado como XML. Para usar `sysmon64.exe -c` hace falta una configuración completa.

En una revisión controlada se deben cotejar inclusiones y exclusiones de `ProcessAccess`, las relaciones de grupo y las reglas que mantienen el resto de la telemetría. El esquema efectivo se puede consultar con `sysmon64.exe -s` usando el binario del laboratorio. La integración del fragmento y su efecto en los eventos quedan pendientes. [Documentación de Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

## Referencias para el endurecimiento

Ejemplos documentales para auditar las cuentas que permiten autenticación sin preautenticación y ajustar una cuenta autorizada. La prueba del efecto en los eventos posteriores queda pendiente.

```powershell
Get-ADUser -Filter 'DoesNotRequirePreAuth -eq $true' -Properties DoesNotRequirePreAuth
Set-ADAccountControl -Identity '<cuenta-aprobada-en-el-lab>' -DoesNotRequirePreAuth $false
```

En Windows, `RunAsPPL` pertenece a `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`. Una captura registra el ajuste a `1` como `REG_DWORD`. Otra registra un acceso denegado en un intento posterior. Para corroborar el estado de LSA Protection tras reiniciar, Microsoft documenta el evento de sistema WinInit 12. Ese evento ayudaría a interpretar la denegación junto con el contexto de la prueba. [Set-ADAccountControl](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountcontrol?view=windowsserver2025-ps) · [LSA Protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection)
