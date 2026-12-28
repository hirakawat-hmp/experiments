<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/header-dark.svg">
    <img src=".github/assets/header-light.svg" alt="experiments" width="100%">
  </picture>
</h1>

日々の雑多な実験や、プロジェクトの種になるコードを置くリポジトリです。

ルートは薄く保ち、各ディレクトリは単体で完結させます。ブランチの切り方は自由です。

## ルートのルール

### 1. 置いてよいもの

- `README.md`、`CLAUDE.md`、`.gitignore`、`.github/` 程度に限ります。
- 依存定義（`package.json`、`pyproject.toml` など）は各ディレクトリに置きます。

### 2. workflow

- ファイル名は `.github/workflows/<ディレクトリ名>-<用途>.yml` にします。
- `paths` を指定し、そのディレクトリか workflow 自身が変わったときだけ動かします。
- `working-directory` に対象のディレクトリを指定します。
- 定期実行する場合は、いつ止めるかをそのディレクトリの README に書きます。

`image-search` というディレクトリのテストなら、`.github/workflows/image-search-test.yml` を次のように書きます。

```yaml
name: image-search-test
on:
  pull_request:
    paths:
      - "image-search/**"
      - ".github/workflows/image-search-test.yml"
permissions:
  contents: read
defaults:
  run:
    working-directory: image-search
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./test.sh
```

### 3. シークレット

- 値はコミットしません。必要な変数名だけを、各ディレクトリの `.env.example` に書きます。
- GitHub Secrets は全実験で共有されるため、名前の頭にディレクトリ名を付けます。ハイフンは使えないので、大文字とアンダースコアに直します（例: `image-search` なら `IMAGE_SEARCH_API_KEY`）。

## 各ディレクトリのルール

### 4. 命名

- `kebab-case` で、内容が分かる名前にします。日付や連番は不要です。

### 5. README

各ディレクトリに `README.md` を置き、次の3点を書きます。

- 目的
- 動かし方
- 状態（実験中・終了・独立済み）

### 6. 独立性

- 他の実験のコードは直接 import せず、必要ならコピーします。
- 大きなデータや生成物はコミットしません。

## ライフサイクル

### 7. 終了と独立

- 実験を終えたら、対応する workflow と GitHub Secrets も消します。
- 継続して運用するものや、単体で公開するものは、別リポジトリに切り出します。

## 公開リポジトリとしての注意

- 非公開の情報や個人情報は、コード、サンプルデータ、コミットメッセージ、Issue、PR のどこにも書きません。
- 一度 push したものは、後から消しても履歴やコピーに残ります。シークレットを push してしまったら、消すだけでなく、すぐに無効化して再発行します。
- workflow のログと成果物（artifact）も公開されます。シークレットや取得したデータを出力しません。
- fork からの PR のコードを、Secrets を使える状態で実行しません。`pull_request_target` と `workflow_run` は Secrets を使えるため、PR のコードを動かす用途には使いません。
