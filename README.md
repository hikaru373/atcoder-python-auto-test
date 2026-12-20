## 注意
**※対応言語：Python / C++（ご要望があれば、今後追加していく予定です）** <br>
**※以下の問題には対応しておりません。今後実装予定です。**
- 誤差ありの問題（例：[ABC350 E](https://atcoder.jp/contests/abc350/tasks/abc350_e?lang=ja)）
- 答えが複数ある問題（例：[ABC488 B](https://atcoder.jp/contests/abc488/tasks/abc488_b)）

<br>

# 目次
1. [概要](#overview)
2. [背景](#background)
3. [主な機能](#features)
4. [セットアップ手順](#setup)
5. [使い方](#usage)
6. [ディレクトリ構成](#structure)
7. [データ構造](#data-format)
8. [使用技術](#tech)
9. [終わりに](#closing)
<br><br><br>
<a id="overview"></a>
# ① 概要
<video src="https://github.com/user-attachments/assets/af7469ff-66e5-408a-8f07-f7b63d9a6a40" controls width="100%">
</video>

Pythonで作成した自動テストプログラムです。
拡張機能[「AtCoder Sample Copy」](https://chromewebstore.google.com/detail/atcoder-sample-copy/bjankhpbegjhlkihejjacecbnhbmhhef)と連携することで、AtCoderのサンプル入出力を利用したテストを効率化できます。<br>
本サービスの利用により発生した損害や不利益について、開発者は一切の責任を負いません。あらかじめご了承ください。
<br><br><br>
<a id="background"></a>
# ② 背景
AtCoderで問題を解く際、サンプル入出力をローカル環境でテストするために、問題ページから入力例・出力例を一つずつコピーする必要がありました。<br>
拡張機能[「AtCoder Sample Copy」](https://chromewebstore.google.com/detail/atcoder-sample-copy/bjankhpbegjhlkihejjacecbnhbmhhef)と組み合わせることで、AtCoderのサンプルテストをより効率的に実行できるようにすることを目指しています。
<br><br><br>
<a id="features"></a>
# ③ 主な機能
- 拡張機能[「AtCoder Sample Copy」](https://chromewebstore.google.com/detail/atcoder-sample-copy/bjankhpbegjhlkihejjacecbnhbmhhef)に対応したサンプル入出力の自動テスト
- 実行結果の判定（AC、WA、RE、TLE、CE）
- Python・C++に対応（`.py` `.cpp`）
- コマンドラインによるファイル・制限時間などを変更可能
<br><br><br>
<a id="setup"></a>
# ④ セットアップ手順
<video src="https://github.com/user-attachments/assets/381e889b-cf3e-42b6-8e02-e972305d50e7" controls width="100%">
</video>

[Chrome 拡張機能](https://chromewebstore.google.com/detail/atcoder-sample-copy/bjankhpbegjhlkihejjacecbnhbmhhef)<br>
[自動テストプログラム](https://github.com/hikaru373/atcoder-python-auto-test/releases/latest)

### 動作環境
- Python 3.9 以上
- g++（C++20対応、C++のみ）※AtCoderの環境に近づけるため、C++23対応を推奨
<br><br><br>
<a id="usage"></a>
# ⑤ 使い方
<video src="https://github.com/user-attachments/assets/bc915eb8-0ff6-4da8-ab31-5caa341d4045" controls width="100%">
</video>


![使い方画像](https://github.com/user-attachments/assets/0f0e34a9-8d03-489f-8e90-073cfef12e14)
※画像は生成AIを使用して作成しています。

### コマンド
```
python auto-test.py [実行ファイル] [サンプルファイル] [秒数]
```
引数は順不同で、省略した項目はデフォルト値が使われます。

| 引数 | 説明 | デフォルト |
| --- | --- | --- |
| 実行ファイル | テストする解答ファイル（`.py` `.cpp`） | `main.py` |
| サンプルファイル | サンプル入出力を書いたファイル（`.txt`） | `sample.txt` |
| 秒数 | TLE判定の制限時間（0より大きい数値） | `2.0` |
| `-h`, `--help` | 使い方を表示して終了 | |

例：
```
python auto-test.py
python auto-test.py main.cpp
python auto-test.py a.py a.txt 3
```
<br><br><br>
<a id="structure"></a>
# ⑥ ディレクトリ構成
<pre>
atcoder-python-auto-test
├── .gitignore
├── LICENSE
├── README.md
├── auto-test.py
├── tests
│    └── test_auto_test.py
└── .github
     ├── PULL_REQUEST_TEMPLATE.md
     ├── workflows
     │    └── ci.yml
     └── ISSUE_TEMPLATE
          ├── bug.yml
          ├── documentation.yml
          └── enhancement.yml

</pre>
<br><br><br>
<a id="data-format"></a>
# ⑦ データ構造
入力例と出力例を1組ずつ順番に記述し、複数のサンプルにも対応しています。<br>
```
入力例1

出力例1

入力例2

出力例2
...
```
<br><br><br>
<a id="tech"></a>
# ⑧ 使用技術
- **フロントエンド**：なし
- **バックエンド**：Python
- **データベース**：なし
- **インフラ**：ローカル環境
- **バージョン管理**：Git / GitHub
- **動作確認環境**：Ubuntu / macOS / Windows、Python 3.9〜3.13（GitHub Actionsで自動テスト）

### 選定理由
- **Python**：AtCoderで使用する言語として普段から利用しており、実行処理や入出力の比較を簡潔に実装できるため。

<br><br><br>
<a id="closing"></a>
# ⑨ 終わりに
最後までご覧いただき、ありがとうございました。<br>
バグ報告や機能要望などがございましたら、以下よりお気軽にご連絡ください。
<br>
- [お問い合わせフォーム](https://forms.gle/deKPjNbf3YAGCCjE7)
- [GitHub Issues](https://github.com/hikaru373/atcoder-python-auto-test/issues)
- [メール](mailto:star3.14wars.sh@gmail.com)
