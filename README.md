# samba-share-setup.sh

**Audita, instala y configura Samba para compartir archivos e impresoras entre Linux y Windows en Ubuntu/Debian.**
**Audit, install, and configure Samba to share files and printers between Linux and Windows on Ubuntu/Debian.**

---

## Documentación / Documentation

| Español | English |
|---|---|
| [README completo](README.es.md) | [Full README](README.en.md) |
| [Guía didáctica paso a paso](docs/guia-didactica.es.md) | [Step-by-step didactic guide](docs/guia-didactica.en.md) |

---

## Inicio rápido / Quick start

```bash
chmod +x samba-share-setup.sh

# Auditoría sin cambios / Audit without changes
./samba-share-setup.sh --check

# Asistente interactivo / Interactive wizard
sudo ./samba-share-setup.sh

# Compartir carpeta e impresoras sin preguntas
# Share a folder and printers without prompts
sudo ./samba-share-setup.sh --yes --printer --folder /srv/compartido
```

---

## Características / Features

- Ubuntu, Debian y derivadas / Ubuntu, Debian, and derivatives.
- GNOME, KDE, XFCE, MATE, Cinnamon, LXQt, LXDE, Budgie, Unity, CLI.
- Auditoría, instalación, configuración y verificación / Audit, install, configure, and verify.
- Carpetas autenticadas o para invitados, solo lectura o escritura / Authenticated or guest folders, read-only or writable.
- Impresoras con Samba + CUPS / Printers with Samba + CUPS.
- Descubrimiento en Windows con `wsdd` / Windows discovery with `wsdd`.
- Cortafuegos `ufw`/`firewalld` / `ufw`/`firewalld` firewall.
- Copia de seguridad y configuración reversible / Backup and reversible configuration.

---

## Licencia / License

MIT.

## Uso en Windows

- **WSL2 (recomendado):** `wsl --install`, después abre Ubuntu y ejecuta los scripts `.sh` como en Linux.
- **PowerShell nativo:** los scripts de espejo tienen versión `.ps1` en `scripts/`:

```powershell
$env:GITLAB_TOKEN = "tu-token-de-gitlab"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "tu-token-de-github"
.\scripts\mirror-to-github.ps1
```

- Si el script principal solo existe en Bash, ejecútalo desde WSL o Git Bash.


## Uso en Android

- **Termux (recomendado):** instala Termux desde F-Droid y ejecuta `pkg update && pkg install git openssh`; después clona el repositorio con `git clone <url>`.
- **Scripts de espejo para Termux:** están en `scripts/` con el sufijo `.termux.sh`:

```bash
export GITLAB_TOKEN="tu-token-de-gitlab"
./scripts/mirror-to-gitlab.termux.sh
export GH_TOKEN="tu-token-de-github"
./scripts/mirror-to-github.termux.sh
```

- Los scripts `.sh` originales también funcionan en Termux. Si alguna herramienta requiere escritorio, usa `proot-distro install ubuntu`.


## Versión Windows (.NET)

El espejo también está implementado en C#/.NET 10 en `dotnet/MirrorNet`:

```powershell
cd dotnet\MirrorNet
dotnet publish -c Release -r win-x64 --self-contained false
$env:GITLAB_TOKEN = "tu-token-de-gitlab"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=gitlab
$env:GH_TOKEN = "tu-token-de-github"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=github
```

Los repositorios de destino ya vienen configurados en `mirror.json`; también puedes indicarlos con `--repo=owner/name.git`.
