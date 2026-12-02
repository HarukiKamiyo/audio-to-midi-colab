# Audio to MIDI (Logic Pro + Google Colab / YourMT3+ × Google Drive)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HarukiKamiyo/audio-to-midi-colab/blob/main/audio_to_midi.ipynb)

Logic Pro の **Stem Splitter** で分離したドラム・ベース・ギター音源（または原曲そのままの音声ファイル）を、Google Colab（無料 GPU）上の **YourMT3+** を使って MIDI（`.mid`）に一括変換するためのノートブックです。

**Google Drive 連携** に対応しているため、スマホからでも「音源を Drive に入れる → Colab で全セル実行」だけで変換できます。

---

## 全体のワークフロー

1. **音源の準備（Mac / スマホ）**
   - Logic Pro の **「プロセッシング」→「ステムスプリッター」** などで分離したドラム・ベース・ギター音源（または原曲ファイル）を書き出す
   - Google Drive の **`マイドライブ/audio-to-midi/input`** に音源（`.wav` / `.mp3` / `.m4a` / `.flac` など）を入れる
     - ※ フォルダが存在しない場合は、Colab の初回実行時に自動作成されます
2. **Google Colab（このリポジトリの `audio_to_midi.ipynb`）**
   - ランタイムを **T4 GPU** に設定し、**「ランタイム」→「すべてのセルを実行」** を実行（スマホからでも操作可能）
   - `input` フォルダ内の未変換ファイルをまとめて MIDI 化し、**`マイドライブ/audio-to-midi/output`** に自動保存します
     - **`曲名.mid`**：全トラック入りの MIDI（ギター・ベース・原曲まるごとの場合はこちら）
     - **`曲名_drums_only.mid`**：ドラムトラックのみ抽出した MIDI（ドラムが検出された場合のみ自動作成）
3. **Logic Pro（仕上げ）**
   - Google Drive の `output` フォルダから `.mid` を取得し、Logic Pro のソフトウェア音源トラック（ドラムなら **Drum Kit Designer** など）にドラッグ＆ドロップ
   - 曲の BPM に合わせて微調整して完成

---

## GitHub から直接 Google Colab で開く方法

上部の **「Open in Colab」バッジ**、または以下の URL からワンクリックで Google Colab を起動できます。

```text
https://colab.research.google.com/github/HarukiKamiyo/audio-to-midi-colab/blob/main/audio_to_midi.ipynb
```

---

## `.ipynb` を Git 管理するときのコツ

`.ipynb` ファイルにはセルの「実行ログ」や「実行番号」も JSON 内に保存されます。そのままコミットすると差分（diff）が読みにくくなるため、コミット前に以下のどちらかを推奨します。

- **Colab 上で操作する場合**：メニューの **「編集」→「出力をすべて消去」** を押してから保存・コミット
- **ローカルで自動化する場合**：`pip install nbstripout` 後に `nbstripout --install` を実行（コミット時に出力ログを自動で除去してくれます）
