# Drum to MIDI (Logic Pro + Google Colab / YourMT3+ × Google Drive)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HarukiKamiyo/audio-to-midi-colab/blob/main/drum_to_midi.ipynb)

Logic Pro の **Stem Splitter** で分離した **ドラム音源**（`.wav` / `.mp3` / `.m4a` / `.flac`）を、Google Colab 上の **YourMT3+** を使って **ドラム専用 MIDI（GM チャンネル10）** に一括変換するためのノートブックです。

**Google Drive 連携** に対応しているため、スマホからでも「音源を Drive に入れる → Colab で全セル実行」だけで変換できます。

---

## パート別の役割分担（このリポジトリの方針）

| パート | 使用ツール | 理由 |
| --- | --- | --- |
| **ドラム** | **Logic Pro (Stem Splitter) → Google Colab (YourMT3+)** | アタック判定が得意な YourMT3+ で高精度に MIDI 化し、ドラムトラック（`is_drum=True`）だけ抽出して Drum Kit Designer に流し込む |
| **ベース** | **Logic Pro 標準機能のみ (Stem Splitter → Flex Pitch)** | 単音楽器のため、ローカル完結で 1 トラックの MIDI ＆ 4弦ベース TAB 譜を作成可能（手順は下記ドキュメント参照） |
| **ギター** | **Logic Pro (Stem Splitter) で分離して耳コピ** | 歪みギター・パワーコードは自動 MIDI 化が不向きなため、分離音源をガイドにして耳コピする |

---

## ドラム MIDI 化の全体ワークフロー

1. **ドラム音源の準備（Logic Pro → Google Drive）**
   - Logic Pro の **「プロセッシング」→「Stem Splitter」** でドラムを分離し、`.wav`（16-bit / 44.1kHz、ノーマライズ：オフ推奨）で書き出す
   - Google Drive の **`マイドライブ/audio-to-midi/input`** にドラム音源を入れる
     - ※ フォルダが存在しない場合は、Colab の初回実行時に自動作成されます
2. **Google Colab（このリポジトリの `drum_to_midi.ipynb`）**
   - ランタイムを **GPU（T4 / L4 / A100 等）** に設定し、**「ランタイム」→「すべてのセルを実行」** を実行（スマホからでも操作可能）
   - `input` フォルダ内の未変換ファイルをまとめて採譜し、**ドラムトラック（`is_drum=True`）だけ抽出した MIDI（`曲名_drums.mid`）** を **`マイドライブ/audio-to-midi/output`** に自動保存します
     - ※ 元のファイル名がすでに `_drums` で終わっている場合は重複させず `曲名.mid` として保存します
3. **Logic Pro（仕上げ）**
   - Google Drive の `output` フォルダから `.mid` を取得し、Logic Pro の **Drum Kit Designer** トラックにドラッグ＆ドロップ
   - 曲の BPM に合わせて微調整して完成

---

## 関連ドキュメント

- **[Logic Pro でベース音源を MIDI 化して TAB 譜（スコア）を作成する方法](docs/logic_pro_bass_to_tab.md)**
  - Stem Splitter → Flex Pitch → MIDI トラック作成 → クオンタイズ調整 → `TAB ベース4`（数字表示）にするまでの手順

---

## GitHub から直接 Google Colab で開く方法

上部の **「Open in Colab」バッジ**、または以下の URL からワンクリックで Google Colab を起動できます。

```text
https://colab.research.google.com/github/HarukiKamiyo/audio-to-midi-colab/blob/main/drum_to_midi.ipynb
```

---

## `.ipynb` を Git 管理するときのコツ

`.ipynb` ファイルにはセルの「実行ログ」や「実行番号」も JSON 内に保存されます。そのままコミットすると差分（diff）が読みにくくなるため、コミット前に以下のどちらかを推奨します。

- **Colab 上で操作する場合**：メニューの **「編集」→「出力をすべて消去」** を押してから保存・コミット
- **ローカルで自動化する場合**：`pip install nbstripout` 後に `nbstripout --install` を実行（コミット時に出力ログを自動で除去してくれます）
