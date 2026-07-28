# SPRA PROJECT ── 第7班 アスパラガス収穫・搬入ロボット

知能メカトロニクス通論Ⅲ（2026年度）第7班が製作した3機のロボット
**SPRA3 ／ SPRA4h ／ SPRA4c** の記録サイトです。

| 機体 | 競技 | 役割 |
|---|---|---|
| **SPRA3** | 中間競技 | 上方カメラでアスパラ模型の座標を認識し、2本の棒で指し示す固定型 |
| **SPRA4h** | 最終競技 | ステレオ視で収穫可否を判定し、伸縮アームで摘み取る（harvest） |
| **SPRA4c** | 最終競技 | 超音波センサで追従し、カゴで受け取って運ぶ（carry） |

---

## ファイル構成

```
ウェブページ/
├── index.html          トップ（3機体の概要・競技課題・比較・振り返り・メンバー）
├── spra3.html          SPRA3  中間競技の固定型ロボット
├── spra4h.html         SPRA4h 収穫ロボット
├── spra4c.html         SPRA4c 搬入ロボット
├── README.md           このファイル
├── .nojekyll           GitHub Pages の Jekyll 処理を無効化する空ファイル
└── assets/
    ├── style.css       共通スタイルシート（1枚だけ）
    └── img/
        ├── spra3-main.jpg      SPRA3 全体
        ├── spra4h-main.jpg     SPRA4h 全体
        ├── spra4c-main.jpg     SPRA4c 全体
        ├── arm-retracted.jpg   伸縮アーム（縮んだ状態）
        ├── arm-extended.jpg    伸縮アーム（伸びた状態）
        ├── field.jpg           最終競技フィールド
        └── course.jpg          走行コース（黒線のループ）
```

- 外部のライブラリ・フォント・CDN は一切使っていません。このフォルダだけで完結します。
- `index.html` をダブルクリックすればブラウザでそのまま確認できます。

---

## GitHub での公開手順（GitHub Pages）

### 1. リポジトリを作る

GitHub で新しいリポジトリを作成します（例：`spra-project`）。

- **Public** にしてください。Private だと Pages が使えない場合があります。
- README や .gitignore の自動生成は **チェックを外して** おくと手順が簡単です。

### 2. このフォルダを push する

このフォルダ（`ウェブページ`）の中身が**リポジトリの直下**に来るようにします。
PowerShell でこのフォルダを開き、次を実行してください。

```powershell
cd "C:\Users\Tsuchiya\Desktop\最終競技プレゼン\ウェブページ"

git init
git add .
git commit -m "SPRA Project サイトを追加"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
git push -u origin main
```

`<ユーザー名>` と `<リポジトリ名>` は自分のものに置き換えてください。

> 初回は GitHub のログインを求められます。ブラウザが開いたら認証してください。

### 3. Pages を有効にする

1. リポジトリのページで **Settings** を開く
2. 左メニューの **Pages** を選ぶ
3. **Source** を `Deploy from a branch` にする
4. **Branch** を `main` ／ フォルダを `/ (root)` にして **Save**

1〜2分待つと、同じ画面に公開URLが表示されます。

```
https://<ユーザー名>.github.io/<リポジトリ名>/
```

### 4. 更新するとき

ファイルを直したら、同じフォルダで次を実行するだけです。

```powershell
git add .
git commit -m "内容を修正"
git push
```

push から1分ほどで公開ページに反映されます。

---

## つまずいたときは

| 症状 | 確認すること |
|---|---|
| ページは出るが**画像が表示されない** | `assets/img/` ごと push されているか。`git status` で未追跡ファイルがないか確認する |
| **404** が出る | Settings → Pages の Branch が `main` ／ `/ (root)` になっているか。`index.html` がリポジトリ直下にあるか |
| **CSS が効かない**（文字だけの画面になる） | `assets/style.css` が push されているか。`.nojekyll` が置かれているか |
| 反映が遅い | GitHub Pages のビルドに数分かかることがあります。ブラウザの強制再読み込み（Ctrl + F5）も試してください |

---

## 素材について

掲載している写真はすべて第7班が撮影したものです。
元データは `最終競技プレゼン` フォルダ内の `中間競技画像` ／ `最終競技画像` ／ `アーム伸縮機構` にあります。
