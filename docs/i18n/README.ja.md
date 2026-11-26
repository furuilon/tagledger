# TagLedger

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [コントリビューション](../../CONTRIBUTING.md)

Git リポジトリのタグとオブジェクト ID を JSON に保存し、あとから取り直した一覧と比較します。依存先でタグが追加、削除、移動、再作成されたときに確認できます。`verify` は参照を読み取って差分を報告し、ベースラインの更新は別の操作で行います。

## インストール

Python 3.11 以上と Git 2.30 以上が必要です。TagLedger のソースディレクトリで実行します。

```console
python -m pip install .
tagledger --version
```

## タグの記録と確認

例の URL を、事前に確認したリポジトリの URL に置き換えます。ローカル Git リポジトリのパスも指定できます。

```console
tagledger snapshot https://github.com/OWNER/REPOSITORY.git --output .tagledger/repository.json --mutable stable
tagledger verify .tagledger/repository.json
```

この例では `stable` を移動し得るタグとして登録しています。リポジトリの運用に合わせて `--mutable` の指定を調整してください。結果を保存するには `verify` に `--html` または `--sarif` と保存先を渡します。既存の出力ファイルは既定で上書きされません。

- `0`：エラーと警告はありません。追加タグが情報として表示されることがあります。
- `1`：固定バージョンのタグが変わったか、確認が必要な警告があります。
- `2`：入力、Git の実行、またはレポートの書き込みでエラーが発生しました。

オブジェクト ID は Git オブジェクトを識別するためのものです。最初のベースラインを記録する前に、リリース元の信頼できる情報を確認してください。ベースラインやレポートには、リポジトリの URL やパス、タグ名が含まれる場合があります。共有前に内容を確認し、URL に認証情報を含めないでください。

ライセンスは [MIT](../../LICENSE) です。
