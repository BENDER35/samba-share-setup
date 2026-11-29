# Guía didáctica: samba-share-setup.sh

[Español](README.md) · [English](README_EN.md) · [Bable/Asturianu](README_AST.md) · [Guía ES](GUIA_DIDACTICA.md) · [Guía EN](GUIA_DIDACTICA_EN.md) · [Guía AST](GUIA_DIDACTICA_AST.md)

## Objetivo

Aprender a usar `samba-share-setup.sh` paso a paso, entender qué hace cada opción y saber comprobar el resultado.

## Antes de empezar

Audita, instala y configura Samba para compartir archivos e impresoras entre Linux y Windows en Ubuntu/Debian. Audit, install, and configure Samba to share files and printers between Linux and Windows on Ubuntu/Debian.

## Paso 1. Preparar el entorno

```bash
git clone https://github.com/BENDER35/samba-share-setup.git
cd samba-share-setup
chmod +x samba-share-setup.sh
```

## Paso 2. Probar sin efectos

Ejecuta primero el modo de ayuda o simulación (si existe) y lee la salida:

```bash
./samba-share-setup.sh --help
```

## Paso 3. Ejecutar un caso real

```bash
chmod +x samba-share-setup.sh
./samba-share-setup.sh --check
sudo ./samba-share-setup.sh
sudo ./samba-share-setup.sh --yes --printer --folder /srv/compartido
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
| `Permission denied` | `chmod +x samba-share-setup.sh` |
| Falta un módulo de Python | `python3 -m pip install <módulo>` |
| El espejo no sincroniza | Comprueba los secretos `GITLAB_TOKEN` / `GH_TOKEN` |

## Glosario

- **script**: archivo con instrucciones para automatizar una tarea.
- **espejo**: copia idéntica del repositorio en otra plataforma.
- **dry-run**: simulación que no modifica nada.

Para más contexto: Audita, instala y configura Samba para compartir archivos e impresoras entre Linux y Windows en Ubuntu/Debian. Audit, install, and configure Samba to share files and printers between Linux and Windows on Ubuntu/Debian..
