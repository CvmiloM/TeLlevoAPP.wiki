# Este apartado describe la configuración necesaria para el funcionamiento de la aplicación en dispositivos Android. A continuación, se detalla el archivo AndroidManifest.xml para permisos y configuraciones, así como el archivo capacitor.config.ts para la configuración de plugins específicos.

## 1. `AndroidManifest.xml`

El archivo `AndroidManifest.xml` es fundamental en cualquier aplicación de Android, ya que define permisos y otras configuraciones clave. A continuación se muestran los permisos y la configuración específica que debes incluir:


`<?xml version="1.0" encoding="utf-8"?>`
`<manifest xmlns:android="http://schemas.android.com/apk/res/android">`

    `<!-- Permisos -->`
    `<uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`
    `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`

    `<application`
        `android:allowBackup="true"`
        `android:icon="@mipmap/ic_launcher"`
        `android:label="@string/app_name"`
        `android:roundIcon="@mipmap/ic_launcher_round"`
        `android:supportsRtl="true"`
        `android:theme="@style/AppTheme">`

        `<!-- Actividad principal de la aplicación -->`
        `<activity`
            `android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|smallestScreenSize|screenLayout|uiMode"`
            `android:name=".MainActivity"`
            `android:label="@string/title_activity_main"`
            `android:theme="@style/AppTheme.NoActionBarLaunch"`
            `android:launchMode="singleTask"`
            `android:exported="true">`

            `<!-- Filtro de intentos para el lanzamiento de la aplicación -->`
            `<intent-filter>`
                `<action android:name="android.intent.action.MAIN" />`
                `<category android:name="android.intent.category.LAUNCHER" />`
            `</intent-filter>`

        `</activity>`

        `<!-- Configuración del proveedor de archivos -->`
        `<provider`
            `android:name="androidx.core.content.FileProvider"`
            `android:authorities="${applicationId}.fileprovider"`
            `android:exported="false"`
            `android:grantUriPermissions="true">`
            `<meta-data`
                `android:name="android.support.FILE_PROVIDER_PATHS"`
                `android:resource="@xml/file_paths" />`
        `</provider>`
    `</application>`

`</manifest>`

# Explicación de los Permisos

## INTERNET: Permite que la aplicación acceda a Internet, esencial para funciones que requieren conectividad en línea.
## ACCESS_FINE_LOCATION y ACCESS_COARSE_LOCATION: Son permisos necesarios para acceder a la ubicación precisa y aproximada del dispositivo, usados en funciones como el seguimiento en tiempo real.

# Configuraciones Adicionales
## La actividad principal (MainActivity) se configura para manejar diversos cambios de configuración y garantizar que la aplicación se mantenga en una sola instancia (singleTask).
## El proveedor de archivos (FileProvider) se configura para facilitar el intercambio de archivos entre la aplicación y otros servicios.
# 2. capacitor.config.ts

## Este archivo define la configuración específica de Capacitor, incluyendo el identificador de la aplicación (appId), el nombre (appName), y la configuración de plugins, como el de Geolocalización.


`import type { CapacitorConfig } from '@capacitor/cli';`

`const config: CapacitorConfig = {`
  `appId: 'io.ionic.starter',`
  `appName: 'AutoAPP',`
  `webDir: 'www',`
  `bundledWebRuntime: false,`
  `plugins: {`
    `Geolocation: {`
      `enabled: true`
    `}`
  `}`
`};`

`export default config;`
