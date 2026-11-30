# Bitácora de firma del APK

Registro técnico de la firma del APK release (Guía 16, camino A: asistente de Android Studio).

| Dato | Valor |
|---|---|
| Llave (keystore) | `firma/cappucare-release.jks` |
| Alias | `cappucare` |
| Algoritmo | RSA 2048 bits, firma SHA256withRSA |
| Certificado | `CN=Nicolas Fuentes, OU=DSY1105-001V, O=Duoc UC, L=San Bernardo, ST=Region Metropolitana, C=CL` |
| Fecha de creación | 28-11-2026 |
| Válido hasta | 22-11-2051 (25 años) |
| Huella SHA-256 del certificado | `29f4d4cb516ce52748e9edc266537cad8ecdf2b3e850df01d40e78c1d7326be8` |
| Huella SHA-1 del certificado | `5df20906feb924deb7fe57bc85381a14912cb789` |
| Esquemas de firma | V1 (JAR), V2 y V3 |
| APK firmado | `app/release/app-release.apk` (variante release, versión 3.1, versionCode 4) |

## Cómo se generó

1. **Build > Generate Signed App Bundle or APK… > APK > Create new…**: se creó la llave con el alias `cappucare` y los datos del certificado de la tabla.
2. Variante **release** > **Create**. El APK queda en `app/release/app-release.apk`.
3. Esta versión de Android Studio ya no muestra las casillas V1/V2 y, como `minSdk = 24`, firma solo con V2. Para cumplir V1 + V2 (Guía 16) se volvió a firmar el mismo APK con `apksigner`:

   ```
   apksigner sign --ks firma\cappucare-release.jks --ks-key-alias cappucare --v1-signing-enabled true --v2-signing-enabled true app\release\app-release.apk
   ```

4. Verificación:

   ```
   apksigner verify --min-sdk-version 23 --verbose --print-certs app\release\app-release.apk
   ```

   Se usa `--min-sdk-version 23` porque, sin esa opción, `apksigner` solo revisa los esquemas que usa Android 7.0 o superior y muestra V1 como `false` aunque la firma V1 esté en el APK.

Las contraseñas de la llave **no** se guardan en el repositorio.
