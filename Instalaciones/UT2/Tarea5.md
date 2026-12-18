# NIVEL BASICO

1. Notepad++ = Notepad++.Notepad++
   VLC media player = VideoLAN.VLC
   7-Zip = 7zip.7zip
2. `winget install 7zip.7zip` (instalación / actualización de 7-Zip 26.06)
3. `winget show VideoLAN.VLC` (información del paquete VLC media player 3.0.24)

# NIVEL INTERMEDIO

4. `winget upgrade` y `winget upgrade Notepad++.Notepad++` (actualización de Notepad++ a 8.9.9.1)
5. `winget uninstall 7zip.7zip` (desinstalación de 7-Zip 26.06)
6. Exportación de paquetes con `winget export -o apps.json` (JSON generado con WinGet 1.30.320 y avisos de paquetes no disponibles en orígenes)

# NIVEL AVANZADO

8. `winget search Node.js` y `winget install OpenJS.NodeJS.LTS --version 26.15.0`
9. `winget install Google.Chrome --silent --accept-package-agreements --accept-source-agreements` (descarga cancelada)
10. Gestión de orígenes de winget:
    1. `winget source list`
    2. `winget source remove msstore`
    3. `winget source reset --force`
````[cite: 42, 43, 44, 45, 46, 47]