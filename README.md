# Caso-Forense-Digital-Reconstrucci-n-de-Incidente-y-Cadena-de-Custodia
Investigación forense digital (DFIR): adquisición, cadena de custodia, integridad (SHA-256), línea de tiempo y análisis de artefactos con enfoque OPSEC.
# DFIR — Investigación de Incidente (Red, Memoria y Registro)

Examen final de **Análisis Forense** (Universidad Mayor). Selección de evidencias clave para entrevista técnica: acceso expuesto, actividad FTP, inyección en memoria, C2 y trazabilidad de ejecución.

## Evidencias seleccionadas

<details open>
  <summary>01 · Red — Acceso HTTP autenticado y exposición (P3)</summary>
  <br>
  <img src="eef1.png" alt="Autenticación HTTP y exposición" width="820">
  <p><em>HTTP/1.1 200 OK sobre Hipcam (190.160.57.65) con parámetros FTP expuestos en final.pcapng.</em></p>
</details>

<details open>
  <summary>02 · Red — Cuentas FTP y navegación CWD (P7)</summary>
  <br>
  <img src="eef2.png" alt="Cuentas y directorios FTP" width="820">
  <p><em>Autenticación FTP (xforce, axr) y exploración de rutas en /home/axr.</em></p>
</details>

<details open>
  <summary>03 · Red — Carga FTP STOR (P8)</summary>
  <br>
  <img src="eef3.png" alt="Carga FTP STOR" width="820">
  <p><em>Transferencia saliente STOR de Libro-Hacking-Etico-Teoria-Practicas.</em></p>
</details>

<details open>
  <summary>04 · Red — Descarga / exfiltración FTP RETR (P9)</summary>
  <br>
  <img src="eef4.png" alt="Descarga FTP RETR" width="820">
  <p><em>Recuperación de cacert.der, config.exp e info.zip.</em></p>
</details>

<details open>
  <summary>05 · Memoria — Inyección en zip.exe vía malfind (P13)</summary>
  <br>
  <img src="eef5.png" alt="Malfind zip.exe" width="820">
  <p><em>Región RWX (0x230000) y cabecera MZ en PID 2736 (TECMAYOR-TI1, Win7SP1x64).</em></p>
</details>

<details open>
  <summary>06 · Memoria — C2 y sesiones hacia 192.168.134.128 (P15)</summary>
  <br>
  <img src="eef6.png" alt="Netscan C2" width="820">
  <p><em>Conexión ESTABLISHED en puerto 7777 (zip.exe) y actividad FTP (21/20).</em></p>
</details>

<details open>
  <summary>07 · Memoria — Árbol de procesos pstree (P16)</summary>
  <br>
  <img src="eef7.png" alt="Árbol de procesos" width="820">
  <p><em>Relación cmd.exe (2920) -> ftp.exe (2704) y ejecución de zip.exe (2736).</em></p>
</details>

<details open>
  <summary>08 · Memoria — Caché URL en explorer.exe (P21)</summary>
  <br>
  <img src="eef8.png" alt="Caché URL explorer.exe" width="820">
  <p><em>Registro de descargas HTTP sin cifrado desde 192.168.19.130:8000.</em></p>
</details>

<details open>
  <summary>09 · Memoria — Cmdline y correlación netscan (P22)</summary>
  <br>
  <img src="eef9.png" alt="Cmdline y netscan zip.exe" width="820">
  <p><em>Validación de C:\Users\Administrador\Desktop\zip.exe y sesión activa hacia :7777.</em></p>
</details>

## Respaldo completo
- [Informe pericial (`examen_final_Palma_Juan.pdf`)](./examen_final_Palma_Juan.pdf)
