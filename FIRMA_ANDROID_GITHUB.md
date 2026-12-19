# Firma del APK Release de SH4D0W

El workflow genera un APK Release firmado usando cuatro GitHub Actions Secrets. No subas el archivo `.jks` ni contraseñas al repositorio.

## 1. Crear una clave de firma en tu PC

Con Java instalado, abrí PowerShell en una carpeta segura y ejecutá:

```powershell
keytool -genkeypair -v -keystore sh4d0w-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias sh4d0w
```

Elegí y guardá una contraseña segura. No la compartas ni la pegues en chats. Conservá una copia de `sh4d0w-release.jks` en un lugar seguro: la necesitarás para futuras actualizaciones de la app.

## 2. Convertir el keystore a Base64

En PowerShell, desde la carpeta donde guardaste el archivo:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes(".\sh4d0w-release.jks")) | Set-Clipboard
```

Esto copia el texto Base64 al portapapeles.

## 3. Crear cuatro secretos en GitHub

En el repositorio `SH4D0W-ANDROID` abrí:

Settings → Secrets and variables → Actions → New repository secret

Creá estos secretos (los nombres deben coincidir exactamente):

- `ANDROID_KEYSTORE_BASE64`: pegá el Base64 copiado.
- `ANDROID_KEYSTORE_PASSWORD`: contraseña del keystore.
- `ANDROID_KEY_ALIAS`: `sh4d0w`
- `ANDROID_KEY_PASSWORD`: contraseña de la clave (normalmente la misma que elegiste para el keystore).

Nunca pongas esos valores en archivos del proyecto, Issues, commits ni mensajes públicos.

## 4. Compilar

Después de guardar los cuatro secretos, subí los cambios del proyecto a `main` o ejecutá Actions → SH4D0W Android APK → Run workflow. El artefacto esperado se llama `SH4D0W-APK-RELEASE`.

## Importante

Guardá el `.jks` y sus contraseñas de forma segura. Si perdés la clave, no podrás firmar futuras actualizaciones con la misma identidad de firma. No adjuntes el `.jks` al GitHub Release: adjuntá únicamente el APK.
