# substrack-fdroid

GitHub Pages repo hostující F-Droid repository pro [SubsTrack](https://github.com/kuptom/SubsTrack).

- **Repo URL (pro F-Droid klient):** `https://kuptom.github.io/substrack-fdroid/fdroid/repo/`
- **Obsah:** pouze veřejné soubory vygenerované fdroidserver (`fdroid/repo/`) — APK, index, ikony.
- **Zdrojáky aplikace:** https://github.com/kuptom/SubsTrack

## Jak se aktualizuje

Repo generuje skript v zdrojovém repozitáři:

```bash
# v SubsTrack repo:
PAGES_REPO_DIR=~/substrack-fdroid-pages bash scripts/fdroid/build-and-deploy.sh --deploy
cd ~/substrack-fdroid-pages && git push
```

**Bezpečnost:** Signing klíče (`keystore.p12`, `*.jks`, `config.yml`) nikdy
nepatří do tohoto repa — zůstávají na vývojářském stroji + v KeePass.
Podrobnosti: `SubsTrack/docs/fdroid/KEY-BACKUP.md`.