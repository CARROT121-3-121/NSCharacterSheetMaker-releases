<div align="center">

<img src="docs/icon.png" width="112" alt="NSCharacterSheetMaker">

# NSCharacterSheetMaker

**モンスターを、正面・横・背面で。**

「苔むした岩の甲羅を背負う亀」—— 短い文言から、ゲームのモンスターの **キャラクターシート（多面図）** を作ります。
AI が文言を画像モデル用のプロンプトに書き起こし、あなたの PC の ComfyUI が絵にして、面ごとの透過 PNG に切り分けます。

[![最新版](https://img.shields.io/github/v/release/CARROT121-3-121/NSCharacterSheetMaker-releases?label=%E6%9C%80%E6%96%B0%E7%89%88&color=138a5a)](../../releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-6f6a62)
![ComfyUI](https://img.shields.io/badge/ComfyUI-Desktop-a39d93)

[**ダウンロード**](../../releases/latest) · [入れ方](#入れ方) · [できること](#できること) · [よくある質問](#よくある質問)

</div>

---

## できること

### 🧩 1 枚に並べて描くから、姿がそろう
- 面ごとに別々に作ると、色や模様が面ごとに変わってしまいます。NSCharacterSheetMaker は **1 枚の絵に正面・横・背面を並べて描かせ** ます
- 4 面（正面・斜め前・横・背面）にもできます

### ✂️ 面ごとの透過 PNG に切り分ける
- 背景を AI（BiRefNet）で消し、**面ごとの透過 PNG** にして保存します
- どの面も **同じ大きさで、足元の高さがそろって** います。そのままアニメーションや SpriteSheet の元にできます
- 面の順や向きが違っていたら、画面で名前を付け替えられます
- 手元のシートの画像を落として、切り分けだけ使うこともできます

### 🎨 画風を決めておく
- 「アニメ調」「フラット（ドット絵の元）」のように、**画風に名前を付けて残せます**
- 毎回書くのは「どんなモンスターか」だけ

### ✍️ AI がプロンプトを書く
- 書く AI は **Ollama（この PC の中）** か、**ログイン済みの Claude Code** から選べます
- AI を使わず、英語のプロンプトを自分で書くこともできます

### 🔄 自動の更新
- 起動時に新しい版を確かめ、見つかると上に知らせが出ます

---

## 入れ方

> [!IMPORTANT]
> 絵を作るのは **[Comfy Desktop](https://www.comfy.org/download)**（ComfyUI）です。先に入れて一度起動し、初回のセットアップを済ませてください（そのあとは閉じていて構いません）。
> NVIDIA の GPU（VRAM 8GB 以上）を想定しています。

1. [最新版](../../releases/latest) から **`NSCharacterSheetMaker-setup-<版>.exe`** を落として実行
2. 「Windows によって PC が保護されました」と出たら **「詳細情報」→「実行」**（署名していないためです）
3. スタートメニューの **NSCharacterSheetMaker** から起動
4. **設定** で、画像モデル（Anima がおすすめ）と、背景を消す BiRefNet をダウンロード（数 GB あります）
5. プロンプトを書く AI を用意する。どちらか一方で足ります
   - **[Ollama](https://ollama.com/download)** を入れる
   - **[Claude Code](https://docs.anthropic.com/claude-code)** を入れてログインしておく（使用量はそのアカウントの枠から）

ComfyUI と Ollama は、アプリが必要なときに裏で起こします。NSPictureMaker・NSSoundMaker と同じ ComfyUI を使い回し、ほかが使っている最中は止めません。

---

## データの置き場所

| | |
|---|---|
| 作ったキャラクター | `ドキュメント\NSCharacterSheetMaker`（設定で変えられます。1 体 1 フォルダ） |
| 設定・画風 | `%APPDATA%\NSCharacterSheetMaker` |
| 画像モデル | Comfy Desktop のモデルの置き場所（ほかの ComfyUI の作業と共用） |

どれも更新やアンインストールでは消えません。

---

## よくある質問

<details>
<summary><b>作った絵はゲームや商用に使えますか？</b></summary>

使えるかどうかは **画像モデルごとのライセンス** で決まります。商用で使う前に、各モデルの配布元の条件を確かめてください。
NSCharacterSheetMaker 自身は、作った絵に何の権利も主張しません。
</details>

<details>
<summary><b>警告が出ますが、安全ですか？</b></summary>

コード署名の証明書を持っていないため、Windows が「発行元が分からない」と警告します。
落とし先がこのリポジトリの Releases であることを確かめてから進めてください。
</details>

<details>
<summary><b>ソースコードは？</b></summary>

公開していません。このリポジトリは配布物（Releases）だけを置く場所です。
</details>

---

## おことわり

- 個人の開発物です。ComfyUI・Ollama・各画像モデルの開発元・Anthropic の公式製品ではなく、関係もありません。「Claude」「Claude Code」は Anthropic の商標です
- 自分たちで使うために作っているもので、**動作の保証やサポートはありません**。使うことで生じた問題について責任を負えません
