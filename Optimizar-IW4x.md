# Cliente
- Optimizar el cliente para un mejor rendimiento (tanto de FPS como de Conexión).
- Recuerda que todos los Call of Duty se basan en el mismo Motor (**Id Tech 3** / **Quake III engine**), así que puedes buscar información sobre CoD, CoD: UO, CoD 2, CoD 4: MW, etc. y puede servirte para este CoD. :P 
- ![](https://img.shields.io/badge/Estado-En%20Construcci%C3%B3n-red.svg?logo=github&logoColor=FFF&colorA=0e0e0e&colorB=ff3366&style=flat)

## Paso #01: Entrar al juego y configurar algunas opciones.
- **Coming Soon ™**


## Paso #02: Configurar la CFG del juego.
- **Coming Soon ™**


## Paso #03: Configurar las opciones de la GPU (NVIDIA / AMD / INTEL)
- **Coming Soon ™**

***


# Servidor
- Optimizar el servidor para un mejor rendimiento (especialmente mejoras de Conexión).
- Recuerda que todos los Call of Duty se basan en el mismo Motor (**Id Tech 3** / **Quake III engine**), así que puedes buscar información sobre CoD, CoD: UO, CoD 2, CoD 4: MW, etc. y puede servirte para este CoD. :P 

## Paso #01: Eliminar archivos innecesarios
- El servidor ocupará menos espacio, tendrá mejores tiempos de carga y mayor estabilidad.
- Deberás eliminar todos los archivos / carpetas, excepto:
```
// Juego Base : Archivos Globales
- main\iw_00.iwd
- binkw32.dll
- mss32.dll


// Juego Base : Archivos de Idioma
// Alemán ......: german
// Español .....: spanish
// Francés .....: french
// Inglés ......: english
// Italiano ....: italian
// Japonés .....: japanese
// Polaco ......: polish
// Ruso ........: russian
// Cada uno tiene su propio "localization.txt"
- zone\english\code_post_gfx_mp.ff
- zone\english\code_pre_gfx_mp.ff
- zone\english\common_mp.ff
- zone\english\dlc1_ui_mp.ff
- zone\english\dlc2_ui_mp.ff
- zone\english\localized_code_post_gfx_mp.ff
- zone\english\localized_code_pre_gfx_mp.ff
- zone\english\localized_common_mp.ff
- zone\english\localized_ui_mp.ff
- zone\english\mp_afghan.ff
- zone\english\mp_afghan_load.ff
- zone\english\mp_boneyard.ff
- zone\english\mp_boneyard_load.ff
- zone\english\mp_brecourt.ff
- zone\english\mp_brecourt_load.ff
- zone\english\mp_checkpoint.ff
- zone\english\mp_checkpoint_load.ff
- zone\english\mp_derail.ff
- zone\english\mp_derail_load.ff
- zone\english\mp_estate.ff
- zone\english\mp_estate_load.ff
- zone\english\mp_favela.ff
- zone\english\mp_favela_load.ff
- zone\english\mp_highrise.ff
- zone\english\mp_highrise_load.ff
- zone\english\mp_invasion.ff
- zone\english\mp_invasion_load.ff
- zone\english\mp_nightshift.ff
- zone\english\mp_nightshift_load.ff
- zone\english\mp_quarry.ff
- zone\english\mp_quarry_load.ff
- zone\english\mp_rundown.ff
- zone\english\mp_rundown_load.ff
- zone\english\mp_rust.ff
- zone\english\mp_rust_load.ff
- zone\english\mp_subbase.ff
- zone\english\mp_subbase_load.ff
- zone\english\mp_terminal.ff
- zone\english\mp_terminal_load.ff
- zone\english\mp_underpass.ff
- zone\english\mp_underpass_load.ff
- zone\english\patch_code_pre_gfx_mp.ff
- zone\english\patch_mp.ff
- zone\english\ui_mp.ff
- localization.txt


// DLC 1 : Stimulus Pack
- zone\dlc\mp_compact.ff
- zone\dlc\mp_compact_load.ff
- zone\dlc\mp_complex.ff
- zone\dlc\mp_complex_load.ff
- zone\dlc\mp_crash.ff
- zone\dlc\mp_crash_load.ff
- zone\dlc\mp_overgrown.ff
- zone\dlc\mp_overgrown_load.ff
- zone\dlc\mp_storm.ff
- zone\dlc\mp_storm_load.ff


// DLC 2 : Resurgence Pack
- zone\dlc\mp_abandon.ff
- zone\dlc\mp_abandon_load.ff
- zone\dlc\mp_fuel2.ff
- zone\dlc\mp_fuel2_load.ff
- zone\dlc\mp_strike.ff
- zone\dlc\mp_strike_load.ff
- zone\dlc\mp_trailerpark.ff
- zone\dlc\mp_trailerpark_load.ff
- zone\dlc\mp_vacant.ff
- zone\dlc\mp_vacant_load.ff


// IW4x : 0.6.0
- iw4x.exe
- iw4x\images\icon.png
- iw4x\images\logo.bmp
- iw4x\images\splash.bmp
- iw4x\iw4x_00.iwd
- zone\patch\co_hunted_load.ff
- zone\patch\favela_escape_load.ff
- zone\patch\iw4x_code_post_gfx_mp.ff
- zone\patch\iw4x_localized_english.ff
- zone\patch\iw4x_localized_french.ff
- zone\patch\iw4x_localized_russian.ff
- zone\patch\iw4x_localized_spanish.ff
- zone\patch\iw4x_patch_mp.ff
- zone\patch\iw4x_team_militia.ff
- zone\patch\iw4x_team_opforce_airborne.ff
- zone\patch\iw4x_team_opforce_arctic.ff
- zone\patch\iw4x_team_opforce_composite.ff
- zone\patch\iw4x_team_seals_udt.ff
- zone\patch\iw4x_team_socom_141_arctic.ff
- zone\patch\iw4x_team_socom_141_desert.ff
- zone\patch\iw4x_team_socom_141_forest.ff
- zone\patch\iw4x_team_us_army.ff
- zone\patch\iw4x_ui_mp.ff
- zone\patch\iw4_credits_load.ff
- zone\patch\mp_rust_long_load.ff
- zone\patch\mp_shipment.ff
- zone\patch\mp_shipment_load.ff
- zone\patch\mp_shipment_long_load.ff
- zone\patch\oilrig_load.ff
- zone\patch\patch_co_hunted.ff
- zone\patch\patch_mp_bloc.ff
- zone\patch\patch_mp_bloc_sh.ff
- zone\patch\patch_mp_bog_sh.ff
- zone\patch\patch_mp_cargoship.ff
- zone\patch\patch_mp_cargoship_sh.ff
- zone\patch\patch_mp_crash_tropical.ff
- zone\patch\patch_mp_cross_fire.ff
- zone\patch\patch_mp_estate_tropical.ff
- zone\patch\patch_mp_fav_tropical.ff
- zone\patch\patch_mp_firingrange.ff
- zone\patch\patch_mp_killhouse.ff
- zone\patch\patch_mp_nuked.ff
- zone\patch\patch_mp_rust_long.ff
- zone\patch\patch_mp_shipment.ff
- zone\patch\patch_mp_shipment_long.ff
- zone\patch\patch_mp_storm_spring.ff
- zone\patch\patch_oilrig.ff
- iw4x.dll


// DLC 3 : Nuketown
- main\iw_dlc3_00.iwd
- zone\dlc\mp_nuked.ff
- zone\dlc\mp_nuked_load.ff


// DLC 4 : Classics Pack #1
- main\iw_dlc4_00.iwd
- main\iw_dlc4_01.iwd
- zone\dlc\mp_bloc.ff
- zone\dlc\mp_bloc_load.ff
- zone\dlc\mp_cargoship.ff
- zone\dlc\mp_cargoship_load.ff
- zone\dlc\mp_cross_fire.ff
- zone\dlc\mp_cross_fire_load.ff


// DLC 5 : Classics Pack #2
- main\iw_dlc5_00.iwd
- main\iw_dlc5_01.iwd
- zone\dlc\mp_bog_sh.ff
- zone\dlc\mp_bog_sh_load.ff
- zone\dlc\mp_killhouse.ff
- zone\dlc\mp_killhouse_load.ff


// DLC 6 : Freighter
- main\iw_dlc6_00.iwd
- zone\dlc\mp_cargoship_sh.ff
- zone\dlc\mp_cargoship_sh_load.ff


// DLC 7 : Resurrection Pack
- main\iw_dlc7_00.iwd
- zone\dlc\mp_firingrange.ff
- zone\dlc\mp_firingrange_load.ff
- zone\dlc\mp_rust_long.ff
- zone\dlc\mp_rust_long_load.ff
- zone\dlc\mp_shipment_long.ff
- zone\dlc\mp_shipment_long_load.ff


// DLC 8 : Recycled Pack
- main\iw_dlc8_00.iwd
- zone\dlc\mp_bloc_sh.ff
- zone\dlc\mp_bloc_sh_load.ff
- zone\dlc\mp_crash_tropical.ff
- zone\dlc\mp_crash_tropical_load.ff
- zone\dlc\mp_estate_tropical.ff
- zone\dlc\mp_estate_tropical_load.ff
- zone\dlc\mp_fav_tropical.ff
- zone\dlc\mp_fav_tropical_load.ff
- zone\dlc\mp_storm_spring.ff
- zone\dlc\mp_storm_spring_load.ff


// DLC 9 : SP to MP
- zone\english\co_hunted.ff
- zone\english\favela_escape.ff [No funciona]
- zone\english\iw4_credits.ff
- zone\english\oilrig.ff
```
- Y ahora debes abrir estos archivos con [WinRAR](https://www.winrar.es/) o [7-Zip](https://www.7-zip.org/):
```
- iw4x\iw4x_00.iwd
  * Eliminar solamente las carpetas "images" y "vision"

- main\iw_00.iwd
  * Eliminar todo excepto el archivo "fileSysCheck.cfg"

- main\iw_dlc3_00.iwd
  * Eliminar solamente las carpetas "images" y "sound"

- main\iw_dlc4_00.iwd
  * Eliminar solamente la carpeta "images"

- main\iw_dlc5_00.iwd
  * Eliminar solamente las carpetas "images" y "sound"

- main\iw_dlc5_01.iwd
  * Eliminar solamente la carpeta "images"

- main\iw_dlc8_00.iwd
  * Eliminar solamente la carpeta "images"
```

## Paso #02: Agregar / Editar algunos comandos en el BAT y CFG
- Te recomiendo usar un editor de texto más "avanzado" que el **Bloc de notas** o **WordPad**, algo como [Notepad++](https://notepad-plus-plus.org/).
- Los archivos que vas a editar, son: `Iniciar-Servidor-Dedicado-Match.bat`, `Iniciar-Servidor-Dedicado-Party.bat` y `Servidor.cfg`.
  - Suponiendo que estás usando el [IW4x-Servidor-Dedicado-CFG.zip](../../IW4x/blob/master/Servidor/IW4x-Servidor-Dedicado-CFG.zip).
    - ⚠️ No tendrás que editar nada, los archivos proporcionados incluyen todo. :P 