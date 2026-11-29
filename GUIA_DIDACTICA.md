# Guía didáctica: Autoinstaller Software for Windows (Winget)

[Español](README.md) · [English](README_EN.md) · [Bable/Asturianu](README_AST.md) · [Guía ES](GUIA_DIDACTICA.md) · [Guía EN](GUIA_DIDACTICA_EN.md) · [Guía AST](GUIA_DIDACTICA_AST.md)

## Objetivo

Aprender a usar `.mirror-sync.sh` paso a paso, entender qué hace cada opción y saber comprobar el resultado.

## Antes de empezar

This project contains a PowerShell script designed to automate the basic software installation on Windows 10 and Windows 11 systems using Winget (Windows Package Manager).

## Paso 1. Preparar el entorno

```bash
git clone https://github.com/BENDER35/scr_pro.git
cd scr_pro
chmod +x .mirror-sync.sh
```

## Paso 2. Probar sin efectos

Ejecuta primero el modo de ayuda o simulación (si existe) y lee la salida:

```bash
./.mirror-sync.sh --help
```

## Paso 3. Ejecutar un caso real

```bash
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser
```

## Paso 4. Verificar

- Revisa los archivos generados y la salida por terminal.
- Comprueba que no se han modificado archivos inesperados con `git status`.
- Si algo falla, vuelve a ejecutar con `--help` y revisa los requisitos.

## Ejercicios propuestos

1. Ejecuta el script con cada opción principal y anota la diferencia.
2. Cambia un parámetro y explica cómo cambia el resultado.
3. Restaura el estado inicial con `git checkout -- .`.

## Solución de problemas

| Síntoma | Acción |
|---|---|
| `Permission denied` | `chmod +x .mirror-sync.sh` |
| Falta un módulo de Python | `python3 -m pip install <módulo>` |
| El espejo no sincroniza | Comprueba los secretos `GITLAB_TOKEN` / `GH_TOKEN` |

## Glosario

- **script**: archivo con instrucciones para automatizar una tarea.
- **espejo**: copia idéntica del repositorio en otra plataforma.
- **dry-run**: simulación que no modifica nada.

Para más contexto: This project contains a PowerShell script designed to automate the basic software installation on Windows 10 and Windows 11 systems using Winget (Windows Package Manager)..
