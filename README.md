# このレポジトリについて
- https://github.com/being24/latex-template-ja を参考にしています.
  - devcontainerで環境を閉じています.
- INIADの学部生向けの卒業論文テンプレートです.
- LuaLaTeX + jlreq でビルドします. 完成イメージは [main.pdf](main.pdf) を参照してください.
- 同じ体裁の Typst 版もあります: [typst-graduation-thesis](https://github.com/custard-1855/typst-graduation-thesis)
  - Docker と devcontainer が要らず, Typst の実行ファイルだけでビルドできます.

# 使い方
## ツールの用意
### git
- gitの確認: `git --version`

### gh
- ghのインストール: `brew install gh`
- 認証: `gh auth login`

### Docker と VS Code
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) をインストールして起動しておく.
- [VS Code](https://code.visualstudio.com/) に拡張機能 [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) を入れる.

## レポジトリ作成
このレポジトリはテンプレートです. `gh repo create`で流用できます.
`gh repo create my_graduation_thesis --template="custard-1855/template_graduation_thesis" --private --clone`

## 環境の起動 (devcontainer)
1. VS Code で作成したレポジトリのフォルダを開く.
2. コマンドパレット (`Cmd/Ctrl + Shift + P`) から `Dev Containers: Reopen in Container` を実行する.
   - 初回はイメージ (`ghcr.io/being24/latex-docker`) のダウンロードに時間がかかります.
3. コンテナ内で以下のビルド・lintが使えます.

## ビルド
| コマンド | 内容 |
| --- | --- |
| `latexmk main.tex` (コンテナ内) | `main.pdf` を生成 |
| LaTeX Workshop の `Build LaTeX project` | 同上 (VS Code から) |
| `make` (ホスト側) | Docker経由で `main.pdf` を生成 |
| `make watch` | ファイル変更を監視して自動ビルド |
| `make clean` | 中間ファイルを削除 |

- ソースコード掲載に `minted` を使うため, `--shell-escape` を有効にしています (`.latexmkrc` 設定済み).
- TikZの図は `figures/` で単体ビルドしてPDFにしてから読み込みます (例: `cd figures && lualatex sample.tex`).

## 文章校正 (textlint)
| コマンド | 内容 |
| --- | --- |
| `npm install` (または `bin/install_textlint.sh`) | textlintのインストール (初回のみ) |
| `make lint` | `*/*.tex` をチェック |
| `make fix` | 自動修正できる指摘を修正 |

- 表記ゆれのルールは `prh.yml` に追加できます (句読点は「，．」に統一).
- `figures/` (TikZのソース) は `.textlintignore` でチェック対象外にしています.

## 参考文献 (BibTeX)
文献の情報を `references.bib` に一度書いておくと, 本文ではキーを指定するだけで引用できます.
番号付け, 並べ替え, 文献一覧の整形はすべて自動です.

### 1. `references.bib` に登録する
Google Scholar や論文誌のページの「BibTeX」出力を貼り付けます. 内容は原典と照らし合わせて確認してください.

```bibtex
% 論文誌
@article{ferriol2023fermi,
  author  = {Ferriol-Galm{\'e}s, Miquel and Paillisse, Jordi and Su{\'a}rez-Varela, Jos{\'e} and Rusek, Krzysztof and Xiao, Shihan and Shi, Xiang and Cheng, Xiangle and Barlet-Ros, Pere and Cabellos-Aparicio, Albert},
  title   = {{RouteNet-Fermi}: Network Modeling With Graph Neural Networks},
  journal = {IEEE/ACM Transactions on Networking},
  volume  = {31},
  number  = {6},
  pages   = {3080--3095},
  year    = {2023},
  doi     = {10.1109/TNET.2023.3269983},
}

% 国際会議
@inproceedings{ferriol2022erlang,
  author    = {Ferriol-Galm{\'e}s, Miquel and Rusek, Krzysztof and Su{\'a}rez-Varela, Jos{\'e} and Xiao, Shihan and Shi, Xiang and Cheng, Xiangle and Barlet-Ros, Pere and Cabellos-Aparicio, Albert},
  title     = {{RouteNet-Erlang}: A Graph Neural Network for Network Performance Evaluation},
  booktitle = {Proc. IEEE INFOCOM 2022},
  pages     = {2018--2027},
  year      = {2022},
  doi       = {10.1109/INFOCOM48880.2022.9796944},
}
```

- 1行目の `ferriol2023fermi` が引用に使うキーです. 「第一著者の姓 + 年 + キーワード」にすると重複しにくくなります.
- 著者は `姓, 名` の形で書き, `and` でつなぎます. 団体名は `{{3GPP}}` のように二重の波括弧で囲みます.
- 大文字を保ちたい固有名詞や略語は `{}` で囲みます.
- ページ範囲は `--` でつなぎます.

### 2. 本文で引用する
```latex
RouteNet-Fermi はネットワークをモデル化する GNN である\cite{ferriol2023fermi}．
関連する手法がある\cite{ferriol2022erlang,ferriol2023fermi}．
```

### 3. ビルドする
`latexmk main.tex` (または `make`) を実行します. `biber` の実行と再コンパイルは `latexmk` が行います.

### 試してみる
- 引用の順番を入れ替えてビルドすると, 本文と文献一覧の番号が引用順に振り直されます.
- `\cite` を消すと, その文献は一覧からも消えます. `references.bib` に残しておいて問題ありません.
- 表示の体裁は `bibliography.bbx` と `classes/INIAD_modern.cls` の `biblatex` のオプションで一括して変わります. `references.bib` や本文を直す必要はありません.

番号の代わりに `??` やキーがそのまま出る場合は, キーの綴りと `.bib` の波括弧・カンマを確認してください.

## 書き換える箇所
テンプレートから作成したら, 以下を自分の内容に書き換えてください. 各ファイルの `% ここを書き換える` が目印です.

| ファイル | 内容 |
| --- | --- |
| `main.tex` | タイトル・氏名・学籍番号・指導教員・日付, 章の構成 |
| `sections/00_abstract.tex` | 概要 (論文要旨) |
| `sections/01_introduction.tex` 〜 `05_discussion.tex` | 本文の各章 |
| `sections/appendix.tex`, `code/` | 付録・ソースコード |
| `references.bib` | 参考文献 |
| `figures/` | 図 (`sample.tex` / `sample.pdf` は削除してよい) |
| `main.pdf` | サンプルの完成例. 自分の論文をビルドすると上書きされます |

その他の主なファイル:
- `classes/INIAD_modern.cls`: 体裁 (表紙・見出し・余白など) の定義
- `bibliography.bbx`: 参考文献の表示スタイル
- `bin/diff.sh`: `latexdiff` で版ごとの差分PDFを作成
