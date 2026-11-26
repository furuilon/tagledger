# TagLedger

TagLedger hält fest, worauf die Git-Tags einer Abhängigkeit beim Anlegen der Referenz zeigen. Bei einer späteren Prüfung meldet das Werkzeug hinzugekommene oder verschwundene Tags sowie geänderte Objekt-IDs. Bei annotierten Tags werden das Tag-Objekt und das endgültige Ziel getrennt verglichen.

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [Mitwirken](../../CONTRIBUTING.md)

## Installation

Benötigt werden Python 3.11 oder neuer und Git ab Version 2.30. Die Installation erfolgt im TagLedger-Quellverzeichnis, am besten in einer virtuellen Python-Umgebung.

```console
python -m pip install .
tagledger --version
```

## Einen Vergleich ausprobieren

Befehle in einem leeren Arbeitsordner ausführen. Das Beispiel erstellt dort ein Repository mit einem Tag und erfordert keinen Netzwerkzugriff.

```console
git init demo-repo
git -C demo-repo -c user.name=Example -c user.email=example@example.invalid commit --allow-empty --no-gpg-sign -m "Initial commit"
git -C demo-repo -c tag.gpgSign=false tag v1.0.0
tagledger snapshot ./demo-repo --output baseline.json
tagledger verify baseline.json --html tag-report.html --sarif tag-report.sarif
```

`snapshot` erstellt die Referenzdatei. `verify` liest sie, vergleicht die aktuellen Tags und schreibt die angegebenen Berichte. Hinzugekommene Tags können als Information erscheinen, ohne die Prüfung fehlschlagen zu lassen.

| Code | Ergebnis von `verify` |
| --- | --- |
| `0` | Keine Fehler oder Warnungen |
| `1` | Abweichung bei einem Versions-Tag oder Warnung zur Prüfung |
| `2` | Fehler bei Eingabe, Git-Aufruf oder Ausgabe |

## Für eine Abhängigkeit verwenden

Gib einen lokalen Repository-Pfad oder die Git-URL der Abhängigkeit an. Für bewegliche Tags wie `stable` lässt sich bei der Aufnahme der Referenz `--mutable stable` angeben. Prüfe die erste Aufnahme anhand einer vertrauenswürdigen Quelle. Eine unveränderte Objekt-ID sagt nichts über Signaturen oder die Herkunft eines Releases aus.

Für erneute Prüfungen wählst du neue Berichtspfade. Bereits vorhandene Berichte lassen sich mit `--overwrite` ersetzen. `verify` lässt die Referenzdatei unangetastet. Aktualisiere sie nach Sichtung der Unterschiede mit `tagledger advance baseline.json --yes`. Bei Abweichungen an festen Versions-Tags ist zusätzlich `--accept-changes` erforderlich.

Verwende für entfernte Repositorys HTTPS oder SSH. Zugangsdaten gehören in den Git-Credential-Helper oder SSH-Agenten. Die Referenzdatei und Berichte können lokale Pfade, Repository-Namen und interne Tags enthalten. Prüfe diese Angaben vor dem Teilen.

[Technische Grenzen und Transportarten](../../README.md#limits) · [MIT-Lizenz](../../LICENSE)
