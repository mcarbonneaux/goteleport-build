# goteleport-build

Pipeline GitHub Actions qui construit [Teleport](https://github.com/gravitational/teleport)
(édition communautaire) depuis les sources upstream, à chaque tag.

## Utilisation

Pousser dans ce dépôt un tag portant **le même nom qu'un tag upstream** :

```bash
git tag v18.11.10
git push origin v18.11.10
```

Le workflow [`.github/workflows/build-teleport.yml`](.github/workflows/build-teleport.yml) :

1. **prepare** : vérifie que le tag existe dans `gravitational/teleport`.
2. **build-linux** (amd64 et arm64, sur runners natifs) : récupère les sources au
   tag et lance la cible officielle `make -C build.assets release-<arch>`. Le build
   se fait dans les buildbox officielles de Teleport (CentOS 7, glibc large,
   FIDO2/PIV, BPF, client RDP), et les web assets sont construits dans la buildbox Node.
3. **docker** : construit une image distroless multi-arch (`linux/amd64`, `linux/arm64`)
   à partir des binaires ([`docker/Dockerfile`](docker/Dockerfile)) et la pousse sur
   `ghcr.io/<owner>/teleport`.
4. **release** : crée une GitHub Release avec les archives `.tar.gz`, leurs `.sha256`
   et un fichier `SHA256SUMS`.

On peut aussi lancer le workflow à la main (onglet *Actions* → *Build Teleport* →
*Run workflow*) en donnant le tag upstream. Dans ce cas aucune release n'est créée.

## Artefacts produits

| Fichier | Contenu |
| --- | --- |
| `teleport-vX.Y.Z-linux-{amd64,arm64}-bin.tar.gz` | `teleport`, `tctl`, `tsh`, `tbot`, `fdpass-teleport`, `teleport-update`, script `install`, exemples |
| `teleport-vX.Y.Z-linux-amd64-centos7-bin.tar.gz` | copie de l'archive amd64 (nommage upstream) |
| `teleport-update-vX.Y.Z-linux-{amd64,arm64}-bin.tar.gz` | `teleport-update` seul |

Tags de l'image Docker : `X.Y.Z`, plus `X.Y` et `X` pour les versions stables
(les pré-versions comme `-rc.1` n'ont que le tag complet ; pas de `latest`).

## Configuration

- **GHCR** : le push utilise `GITHUB_TOKEN`, rien à configurer. À la première
  publication le package est privé ; changer sa visibilité dans les paramètres du
  package si besoin.
- **Secrets optionnels** `TELEPORT_UPDATE_ARTIFACT_SIGNATURE_PUBLIC_KEY_B64` et
  `TELEPORT_UPDATE_ARTIFACT_SIGNATURE_BACKUP_PUBLIC_KEY_B64` : clés publiques
  intégrées à `teleport-update` pour vérifier les signatures des artefacts de mise à
  jour. Sans elles, le build se fait avec `TELEPORT_UPDATE_DEV_BUILD=1`
  (avertissement dans les logs).

## Limites

- Pas d'Enterprise : le sous-module `e` est privé.
- Pas de binaires macOS ni Windows (signature et notarisation Apple, toolchain
  Windows). Seulement Linux amd64 et arm64.
- Le job arm64 utilise le runner `ubuntu-24.04-arm`. Pour un dépôt privé, vérifier
  que votre offre GitHub donne accès aux runners arm64. Sinon, retirer cette entrée
  de la matrice et l'arch de l'image Docker.
- Un build prend de l'ordre de 30 à 60 minutes par architecture.
