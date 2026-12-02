# Drum Audio to MIDI (Logic Pro + Google Colab / YourMT3)

Logic Pro の **Stem Splitter** で分離したドラム音源（`.wav`）を、Google Colab（無料GPU）上の **YourMT3+** を使って MIDI（`.mid`）に変換するためのノートブックです。

---

## 全体のワークフロー

1. **Logic Pro（ローカル・無料）**
   - 原曲のオーディオをトラックに読み込み、リージョンを右クリック → **「プロセッシング」→「ステムスプリッター」** でドラムを分離
   - ドラムトラックをソロにして `.wav` でバウンス（書き出し）
2. **Google Colab（このリポジトリの `drum_to_midi.ipynb`）**
   - ランタイムを **T4 GPU** に設定し、セルを上から順番に実行
   - `drums.wav` をアップロード → MIDI 変換 → ドラム専用トラックを抽出してダウンロード
3. **Logic Pro（仕上げ）**
   - ダウンロードした `*_drums_only.mid` を **Drum Kit Designer** トラックにドラッグ＆ドロップ
   - 曲の BPM に合わせて微調整して完成

---

## GitHub から直接 Google Colab で開く方法

このリポジトリを自分の GitHub にプッシュしたら、以下のURLの `<ユーザー名>` と `<リポジトリ名>` を書き換えるだけで、ワンクリックで Colab を起動できます。

```text
https://colab.research.google.com/github/<ユーザー名>/<リポジトリ名>/blob/main/drum_to_midi.ipynb
```

README にバッジとして貼っておくと便利です：

```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<ユーザー名>/<リポジトリ名>/blob/main/drum_to_midi.ipynb)
```

---

## `.ipynb` を Git 管理するときのコツ

`.ipynb` ファイルにはセルの「実行ログ」や「実行番号」も JSON 内に保存されます。そのままコミットすると差分（diff）が読みにくくなるため、コミット前に以下のどちらかを推奨します。

- **Colab 上で操作する場合**：メニューの **「編集」→「出力をすべて消去」** を押してから保存・コミット
- **ローカルで自動化する場合**：`pip install nbstripout` 後に `nbstripout --install` を実行（コミット時に出力ログを自動で除去してくれます）
