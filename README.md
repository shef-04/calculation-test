# calculation-test
Nvidia製GPUを使ったライブラリPyTorchの計算のテスト、比較はnumpyなど

# 技術スタックまとめ
今回使用した技術はすべてChatGPUなどのAIを活用しながら環境構築 + 実行をサポートしてもらった。


## 環境

* **OS**: Windows 10 / 11 (64bit)
* **GPU**: NVIDIA GeForce RTX 4060 Ti
* **ドライババージョン**: 572.61
* **CUDAバージョン**: 12.8
* **ChatGPT**: PLUSプラン（基本どんなAIでも答えてくれると思う）

## 言語・ツール

* **Python**: 3.1x 系
* **パッケージ管理**: [uv](https://github.com/astral-sh/uv) による仮想環境・依存関係管理
* **主要ライブラリ**: PyTorch, NumPy, その他機械学習・数値計算系ライブラリ

## 特徴

* `uv` を利用してシンプルに環境構築可能
* GPU (CUDA) を用いた Python プログラムの高速計算が可能
* OS/ドライバ/GPU情報を明示し、再現性を担保



## uv コマンド・チートシート

| 目的 | コマンド | 使うタイミング / 説明 | 補足 |
|---|---|---|---|
| プロジェクト初期化 | `uv init` | リポジトリ直下で初期化して `pyproject.toml` などを作成 | 既存プロジェクトなら不要 |
| 依存の同期 | `uv sync` | `pyproject.toml` / `uv.lock` に基づいて環境を同期 | 初回に `.venv` と `uv.lock` が生成される |
| パッケージ追加 | `uv add torch` | 依存を追加して即同期 | バージョン固定：`uv add torch==2.4.*` |
| 開発用依存追加 | `uv add --dev pytest` | dev 依存（テスト等）を追加 | セクションは `dev-dependencies` へ |
| パッケージ削除 | `uv remove torch` | 依存を削除して同期 | |
| 依存更新（安全） | `uv up` | 互換範囲内で最新版へ更新 | `uv.lock` を再生成 |
| 依存更新（指定） | `uv up torch` | 特定パッケージのみ更新 | |
| スクリプト/コマンド実行 | `uv run python -m src` | `.venv` を自動検出して実行 | `uv run pytest -q` なども可 |
| 仮想環境作成 | `uv venv` | 手動で `.venv` を作る場合 | 通常は `uv sync` で自動生成で十分 |
| Python バージョン固定 | `uv python pin 3.12` | `.python-version` を生成/更新 | チームの再現性向上 |
| Python 実行 | `uv python --version` | プロジェクトで使う Python を確認 | `uv python find` で解決パス確認 |
| 依存ツリー表示 | `uv tree` | 依存関係の可視化 | トラブルシュートに有用 |
| 要件ファイル書き出し | `uv export -o requirements.txt` | pip 用にエクスポート | 本番やCIで `pip` を使う場合 |
| lock 再生成 | `uv lock` | 手動で `uv.lock` を再作成 | 通常は `uv up` / `uv add` で自動更新 |
| キャッシュ削除 | `uv cache clean` | ダウンロードキャッシュを掃除 | 容量圧迫時に |
| パスで追加 | `uv add -P ./packages/my_lib` | ローカルパッケージを依存に追加 | 相対/絶対パス対応 |
| extras 付き追加 | `uv add 'fastapi[all]'` | extras を含めて追加 | クォート推奨 |


# PyTorch インストールについて
今回使用しているNvidia製GPUを利用するためCUDAドライバを公式からインストールする必要がある。<br>