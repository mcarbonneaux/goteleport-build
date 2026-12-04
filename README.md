# goteleport-build

Pipeline GitHub Actions qui construit [Teleport](https://github.com/gravitational/teleport)
(édition communautaire) depuis les sources upstream non modifiées, à chaque tag.

> Build **non officiel**, sans lien avec Gravitational, Inc. Le pipeline, les
> binaires et les images qu'il produit sont sous licence **GNU AGPLv3**
> (voir [Licence](#licence)).

## Utilisation

Pousser dans ce dépôt un tag portant **le même nom qu'un tag upstream** :

```bash
git tag -a v18.11.10 -m "Build Teleport v18.11.10"
git push origin v18.11.10
```

Le workflow [`.github/workflows/build-teleport.yml`](.github/workflows/build-teleport.yml)
enchaîne ces jobs :

| Job | Rôle |
| --- | --- |
| **prepare** | Vérifie que le tag existe dans `gravitational/teleport`. |
| **build-linux** (amd64, arm64) | `make -C build.assets release-<arch>` sur runners natifs, dans les buildbox officielles (CentOS 7, glibc large, FIDO2/PIV, BPF, client RDP, web UI). |
| **build-windows** | `make -C build.assets release-windows-unsigned` (cross-compilation mingw dans la buildbox Ubuntu officielle) : `tsh.exe`, `tctl.exe`, `tbot.exe`. Signature Authenticode optionnelle. |
| **docker** (teleport, tbot) | Images distroless multi-arch construites à partir des binaires Linux ([`docker/Dockerfile`](docker/Dockerfile)). |
| **operator** | Image `teleport-operator` compilée depuis les sources avec le Dockerfile upstream (`integrations/operator/Dockerfile.gha`). |
| **release** | GitHub Release avec toutes les archives, leurs `.sha256` et `SHA256SUMS`. |

On peut aussi lancer le workflow à la main (onglet *Actions* → *Build Teleport* →
*Run workflow*) en donnant le tag upstream. Dans ce cas aucune release n'est créée.

## Artefacts produits

| Fichier | Contenu |
| --- | --- |
| `teleport-vX.Y.Z-linux-{amd64,arm64}-bin.tar.gz` | `teleport`, `tctl`, `tsh`, `tbot`, `fdpass-teleport`, `teleport-update`, script `install`, exemples |
| `teleport-vX.Y.Z-linux-amd64-centos7-bin.tar.gz` | copie de l'archive amd64 (nommage upstream) |
| `teleport-update-vX.Y.Z-linux-{amd64,arm64}-bin.tar.gz` | `teleport-update` seul |
| `teleport-vX.Y.Z-windows-amd64-bin.zip` | `tsh.exe`, `tctl.exe`, `tbot.exe` |

Toutes les archives contiennent le texte de la licence AGPLv3 (`LICENSE`).

## Images Docker (linux/amd64, linux/arm64)

| Image | Usage |
| --- | --- |
| `ghcr.io/<owner>/teleport` | auth, proxy et agents (charts `teleport-cluster`, `teleport-kube-agent`) |
| `ghcr.io/<owner>/tbot` | Machine ID (chart `tbot`) |
| `ghcr.io/<owner>/teleport-operator` | opérateur Kubernetes (`teleport-cluster`, `operator.enabled=true`) |

Tags : `X.Y.Z`, plus `X.Y` et `X` pour les versions stables (les pré-versions comme
`-rc.1` n'ont que le tag complet ; pas de `latest`).

Exemple avec Helm :

```bash
helm install teleport teleport/teleport-cluster --version 18.11.10 \
  --set image=ghcr.io/<owner>/teleport \
  --set operator.enabled=true \
  --set operator.image=ghcr.io/<owner>/teleport-operator
```

```bash
helm install tbot teleport/tbot --version 18.11.10 \
  --set image=ghcr.io/<owner>/tbot
```

## Configuration

- **GHCR** : le push utilise `GITHUB_TOKEN`, rien à configurer. À la première
  publication chaque package est privé ; changer sa visibilité dans les paramètres
  du package si besoin (sinon prévoir un `imagePullSecrets` côté Kubernetes).
- **Secrets optionnels** :

  | Secret | Effet |
  | --- | --- |
  | `TELEPORT_UPDATE_ARTIFACT_SIGNATURE_PUBLIC_KEY_B64`, `TELEPORT_UPDATE_ARTIFACT_SIGNATURE_BACKUP_PUBLIC_KEY_B64` | Clés publiques intégrées à `teleport-update` pour vérifier les artefacts de mise à jour. Sans elles : build avec `TELEPORT_UPDATE_DEV_BUILD=1`. |
  | `WINDOWS_SIGNING_CERT_PFX_B64` (+ `WINDOWS_SIGNING_CERT_PASSWORD` si le PFX en a un) | Certificat de signature de code (PFX en base64) pour signer les `.exe`. Sans lui : binaires Windows non signés (SmartScreen avertira). |

## Limites

- Pas d'Enterprise : le sous-module `e` est privé.
- Pas de binaires macOS ni de Teleport Connect.
- Le job arm64 utilise le runner `ubuntu-24.04-arm`. Pour un dépôt privé, vérifier
  que votre offre GitHub donne accès aux runners arm64.
- Les mises à jour automatiques (`teleport-update`, `kube-agent-updater`) téléchargent
  par défaut les binaires officiels de Gravitational : désactivez-les ou pointez-les
  vers votre propre hébergement.
- Un build prend de l'ordre de 30 à 60 minutes par architecture.

## Licence

Ce dépôt (workflow, Dockerfile, scripts) est distribué sous licence
**GNU Affero General Public License v3.0 ou ultérieure** : voir [`LICENSE`](LICENSE).

Les binaires et images produits par ce pipeline sont compilés depuis le code source
de Teleport, lui-même sous AGPLv3 (le module `api/` est sous Apache 2.0). Ils sont
donc distribués sous **AGPLv3**. Le code source correspondant à chaque release est
celui du tag upstream de même nom :
`https://github.com/gravitational/teleport/tree/<tag>`, sans modification.

Ils ne relèvent **pas** de la « Teleport Community Edition License » : celle-ci ne
s'applique qu'aux binaires distribués par Gravitational. Les archives upstream
contiennent normalement `LICENSE-community` ; le pipeline le remplace par le texte de
l'AGPLv3.

« Teleport » est une marque de Gravitational, Inc. ; ce projet n'est ni affilié ni
approuvé par Gravitational.
