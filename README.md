# lueur

dix pédales d'effet sur un seul board, par **drann**.
VST3 · Audio Unit · CLAP · application autonome — Mac (Apple Silicon et Intel) et Windows.

## télécharger

Va dans **[Releases](../../releases/latest)** et prends le fichier de ton ordi :

| système | fichier | installation |
|---|---|---|
| Mac (macOS 11+) | `lueur-x.y.z-macOS.pkg` | double-clic → Continuer → Installer → mot de passe |
| Windows 10/11 (64 bits) | `lueur-x.y.z-Windows.exe` | double-clic → Suivant → Installer |

### si l'ordi bloque l'installateur

lueur n'est pas (encore) signé par Apple ni par Microsoft, c'est normal :

- **Mac** : « impossible de vérifier le développeur » → Réglages Système → Confidentialité et sécurité → en bas, **Ouvrir quand même**.
- **Windows** : « Windows a protégé votre ordinateur » → **Informations complémentaires** → **Exécuter quand même**.

## dans ton logiciel

- **Ableton Live** : Réglages → Plug-ins → active *Utiliser les dossiers système VST3* (et *Audio Units* sur Mac) → **Rescanner** (sur Mac, Option + Rescanner pour un scan complet). lueur est rangé sous **drann**.
- **Logic** : relance Logic → Audio Units → drann → lueur.
- **FL Studio / Reaper / Bitwig** : relance un scan des plugins.

Emplacements : Mac `/Library/Audio/Plug-Ins/` (VST3, Components, CLAP) · Windows `C:\Program Files\Common Files\VST3` et `…\CLAP`.

Tes presets perso sont dans *Musique / Lueur / Presets* (un fichier `.lueur` par preset).

## désinstaller

- **Mac** : supprime `lueur.vst3`, `lueur.component` et `lueur.clap` dans `/Library/Audio/Plug-Ins/`.
- **Windows** : Paramètres → Applications → lueur (drann) → Désinstaller.

---

© 2026 drann. Tous droits réservés. Ce dépôt ne contient que les installateurs.
