# Escáner de servidor Minecraft

Página web para revisar plugins (`.jar`) o la carpeta de un servidor (`.zip`) en busca de señales de malware y permisos peligrosos. Los archivos se analizan en tu dispositivo.

## Qué revisa

- Señales de virus, troyanos y mineros
- Puertas traseras y OP forzado
- Permisos que un plugin da a todos los jugadores
- Webhooks, IPs fijas y enlaces de descarga externos
- Archivos con nombres sospechosos
- `ops.json`, export de LuckPerms y logs (si vienen en el `.zip`)
- Enlace a VirusTotal para cada `.jar`

## Cómo usarlo

1. Abre la página.
2. Toca **Elegir .zip o .jar**.
3. Espera a que el círculo llegue al 100 %.
4. Revisa las secciones: rojo es grave, amarillo conviene revisarlo.

Para revisar LuckPerms, ejecuta antes `/lp export permisos` e incluye la carpeta `plugins/LuckPerms` en el `.zip`.

## Limitaciones

No es un antivirus. Solo busca señales conocidas: un plugin malicioso puede pasar sin avisos y uno legítimo puede tenerlos. Complétalo con [MCAntiMalware](https://github.com/OpticFusion1/MCAntiMalware) y [VirusTotal](https://www.virustotal.com), y haz copias de seguridad.

## Publicarlo

En GitHub: **Settings → Pages → Deploy from a branch → main / (root)**.
