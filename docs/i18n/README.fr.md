# TagLedger

[English](../../README.md) · [简体中文](../../README.zh-CN.md)

TagLedger enregistre les étiquettes Git d’une dépendance. Lors d’une vérification ultérieure, il indique les étiquettes ajoutées, disparues ou associées à un autre objet. Pour les étiquettes annotées, il distingue l’objet d’annotation de sa cible finale.

## Installation

Il faut Python 3.11 ou une version ultérieure et Git 2.30 ou une version ultérieure. Depuis le répertoire des sources, installez l’outil dans l’environnement Python qui servira à l’exécuter.

```console
python -m pip install .
tagledger --version
```

## Essai avec un dépôt local

Dans PowerShell, créez un dépôt de test temporaire. Enregistrez une première étiquette, puis ajoutez-en une seconde. L’exemple fonctionne sans réseau et précise l’identité Git pour le seul commit de test.

```powershell
$demo = Join-Path $env:TEMP ("tagledger-demo-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $demo | Out-Null
git -C $demo init --quiet
git -C $demo -c commit.gpgsign=false -c user.name=Demo -c user.email=demo@example.invalid commit --quiet --allow-empty -m Demo
git -C $demo -c tag.gpgsign=false tag v1.0.0
tagledger snapshot $demo --output (Join-Path $demo 'baseline.json')
git -C $demo -c tag.gpgsign=false tag v1.1.0
tagledger verify (Join-Path $demo 'baseline.json') --json (Join-Path $demo 'report.json')
```

Le rapport indique que `v1.1.0` a été ajoutée (`added`). Le code de sortie vaut `0`, car cet ajout est informatif. Le code `1` signale un changement sur une version fixe ou un avertissement à examiner. Le code `2` signale une erreur d’entrée, de Git ou d’écriture du rapport.

## Suivi d’une dépendance

Passez à `snapshot` le chemin du dépôt ou son URL Git. Vérifiez la provenance des étiquettes avant de partager la première référence. Pour autoriser le déplacement d’un alias comme `stable`, ajoutez `--mutable stable` à la création de la référence. Après examen des écarts, utilisez `advance --yes` pour actualiser celle-ci. Si une étiquette de version fixe a changé, `--accept-changes` est également nécessaire.

La commande `verify` lit les références Git et laisse le fichier de référence intact. Les identifiants d’objets permettent de constater les écarts. L’authenticité d’une version se vérifie auprès d’une source indépendante. Gardez les identifiants d’accès hors des URL et relisez les chemins locaux et noms de dépôts privés avant de diffuser un rapport.

[Licence MIT](../../LICENSE) · [Contribuer](../../CONTRIBUTING.md) · [Architecture](../../ARCHITECTURE.md)
