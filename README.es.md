# Going Deeper: Save Importer

Un mod no oficial para Android que permite importar de nuevo a **Going
Deeper** los mundos que hayas exportado.

[**Descargar la última
versión**](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases/latest)
· [Informar de un
problema](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/issues)

**Idiomas:** [English](README.md) · [Русский](README.ru.md) ·
[Português](README.pt.md) · [Español](README.es.md)

------------------------------------------------------------------------

## Qué hace el mod

Going Deeper permite exportar mundos, pero no incluye una opción
integrada para volver a importarlos. Este mod añade un selector de
archivos al botón **About** del menú de ajustes del juego.

### Funciones

-   Importa copias de seguridad de mundos en sus respectivas ranuras de
    guardado.
-   Elimina automáticamente el prefijo `gd_save_` que el juego añade al
    exportar.
-   Acepta archivos cuyo nombre ya tenga el formato interno, sin el
    prefijo.
-   Elimina los prefijos `gd_save_` repetidos al principio del nombre
    del archivo.
-   Quita los espacios al principio y al final del nombre del archivo.

## Cómo importar un mundo

1.  Exporta tu mundo desde Going Deeper o copia una copia de seguridad
    en el dispositivo.
2.  Abre el juego y entra en **Settings** (Ajustes).
3.  Pulsa **About**.
4.  Selecciona el archivo de guardado `.bin` en el selector de archivos
    de Android. **No hace falta cambiarle el nombre.**
5.  Espera a que aparezca la confirmación `Imported: ...`.
6.  Abre el mundo importado desde el menú **Load** del juego.

El mod guarda el archivo en la ranura correspondiente. El mundo no se
abre automáticamente.

### Ejemplos de nombres de archivo

  Tipo de guardado       Nombre exportado          Nombre que utiliza el juego
  ---------------------- ------------------------- -----------------------------
  Campaña                `gd_save_su_sa_ca.bin`    `su_sa_ca.bin`
  Supervivencia          `gd_save_su_sa_su.bin`    `su_sa_su.bin`
  Sandbox --- ranura 1   `gd_save_su_sa_sa1.bin`   `su_sa_sa1.bin`
  Sandbox --- ranura 2   `gd_save_su_sa_sa2.bin`   `su_sa_sa2.bin`
  Sandbox --- ranura 3   `gd_save_su_sa_sa3.bin`   `su_sa_sa3.bin`
  Guardado de misión     `gd_save_su_sa_m?.bin`    `su_sa_m?.bin`

El carácter `?` del nombre de una misión representa el identificador de
la ranura correspondiente. Selecciona el archivo con el nombre que
genera el juego; no necesitas modificarlo.

También se aceptan archivos que ya tengan el nombre interno, sin el
prefijo (por ejemplo, `su_sa_ca.bin`).

> **Importante:** la importación reemplaza el guardado existente en la
> ranura correspondiente. Si quieres conservar tu mundo actual, exporta
> una copia de seguridad antes de importar.

## Instalación

El juego utiliza una arquitectura Split APKs, por lo que el mod se
distribuye como un paquete `.apks`.

1.  Descarga el archivo `.apks` más reciente desde [GitHub
    Releases](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases/latest).
2.  Instala una aplicación para instalar paquetes split APK, como
    [SAI](https://github.com/Aefyr/SAI) o [App
    Manager](https://github.com/MuntashirAkon/AppManager).
3.  Abre el instalador, selecciona el paquete `.apks` descargado y
    completa la instalación.
4.  Inicia Going Deeper y sigue los pasos de importación anteriores.

## Compatibilidad

-   Plataforma: Android
-   Versión del juego: **Going Deeper 0.9.1** (última versión publicada)
-   Formato del paquete: `.apks` (paquete split APK)

Consulta las notas de cada lanzamiento para conocer los cambios
específicos de cada versión del juego.

## Contenido del repositorio

Este repositorio contiene los archivos del parche de importación de
guardados y la documentación. Las versiones listas para instalar se
publican por separado en
[Releases](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases).

## Aviso legal

Este es un proyecto comunitario no oficial y no está afiliado ni cuenta
con el respaldo del desarrollador de Going Deeper. Going Deeper y su
contenido original pertenecen a sus respectivos titulares de derechos.
