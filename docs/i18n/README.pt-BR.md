# TagLedger

[English](../../README.md) · [简体中文](../../README.zh-CN.md)

O TagLedger registra as tags Git de uma dependência em um arquivo de referência. A verificação indica quais tags foram criadas, removidas ou passaram a apontar para outro objeto. Para tags anotadas, o relatório distingue o objeto da anotação do destino final.

## Instalação

Use Python 3.11 ou posterior e Git 2.30 ou posterior. Na pasta com o código-fonte, instale a ferramenta no ambiente Python que será usado para rodá-la.

```console
python -m pip install .
tagledger --version
```

## Teste em um repositório local

No PowerShell, crie um repositório descartável, registre uma primeira tag e depois acrescente outra. O exemplo funciona sem rede e configura a identidade apenas para o commit de teste.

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

O relatório mostra `v1.1.0` como `added`. A ferramenta retorna `0` porque a inclusão é informativa. O código `1` indica divergência em uma versão fixa ou um alerta que exige revisão. O código `2` indica erro de entrada, do Git ou de gravação do relatório.

## Verificação de uma dependência

Passe o caminho do repositório ou a URL Git ao comando `snapshot`. Confira a origem da lista inicial de tags antes de compartilhar o arquivo de referência. Para permitir que um alias como `stable` se mova, informe `--mutable stable` ao registrar a referência. Depois de revisar as diferenças, use `advance --yes` para salvar a nova referência. Caso uma tag de versão fixa tenha mudado, também é necessário passar `--accept-changes`.

O comando `verify` consulta as referências e preserva o arquivo de referência. IDs de objetos mostram o que mudou. A autenticidade de uma versão deve ser verificada por outra fonte. Mantenha credenciais fora das URLs e confira se os relatórios contêm caminhos locais ou nomes de repositórios privados antes de compartilhá-los.

[Licença MIT](../../LICENSE) · [Como contribuir](../../CONTRIBUTING.md) · [Arquitetura](../../ARCHITECTURE.md)
