## Githubの導入についてーソフトウエア開発の効率化を目指してー

### Githubとは？
ホームページ上でgitリポジトリ、Wiki、Issue（進捗状況を共有する掲示板のようなもの）を管理できるサービス

### Githubの種類
* Github社でサーバが用意されるタイプ（**機密性の懸念があれば不適**）
 - 全世界で公開される無料版
 - プライベート無料版（仲間内だけで公開、１人５個まで）
 - プライベート有料版
*  有料版で研究室内のサーバにデータがおけるタイプ
 * Github Japanが提供するサービス
    * リポジトリのみの提供
    * リポジトリ数で価格が決まる。1リポジトリ1月あたり2,700円
    * 教育用ライセンスで利用可能かも
 * Github Enterprise（**←この利用を検討**）
    * ユーザ数で価格が決まる。
    * リポジトリ数が複数個提供されるのであれば、研究室のサーバ設定の情報管理にも使用したい。
    * サーバのオンライン管理、各種ツール（Jenkinsなど）との連携のアドバイスあり？
    * マクニカネットワークス社（Github Japanの総代理店）より提供

→サービスの詳細、見積は問い合わせ中

### Githubの利点
* ソフトウエア開発のデファクトスタンダードであること。
* Wikiの書式は、標準的なmarkdownやreStructedText

→将来的にGithubが廃れたとしても、新たなバージョン管理システムのファイル形式へのコンバータが作成されるはず。

* Subversionで作られたリポジトリもインポート可能。（これまで安藤さんが作成されてきた履歴も移行できる。）

* Issueにおいて、課題に対する対応コミットとの対応を記述できる。
* コマンドやホームページ上だけでなく、PCで使えるGithub DesktopというGUIツールあり。

#### Subversionと比較したときのGitの利点
* 任意の変更単位でコミットできる。リモートリポジトリ（サーバ上）とローカルリポジトリ（PC上）に分かれているため。
* ブランチの扱いが容易

### Githubの欠点
- Wikiの出力結果が少し見づらい（例：この文章）。
→将来的に改善されるはず。
- バイナリファイル（画像、動画など）の管理には不適
- コマンドの書式がやや複雑
 * 対応法
    * コマンドのエイリアスを作成する。
    * 使い方のメモを用意する。
    * ややこしいリポジトリの操作は、坂下の方で代行する。

### MODYLASのブランチ案
* `release`: 公開版（ソースコードの一部のみ）
* `master`: 非公開の安定版（研究室でのみ共有、論文作成に使用）
* `develop`: 開発中の最新版（不安定かも）
* 任意のブランチ名: 開発中のトピック

### Githubに登録するユーザ
* コミットするのは、20人？　10人？
* コミットしないユーザは、masterブランチをブラウザ上からダウンロードして使用する。

### 導入計画
- Githubのデータを置く専用のサーバを用意
- ビルド、テスト（単体、結合、全体）の自動化
 - Jenkinsと連携した自動実行。
 - テストが通らなければ、masterブランチにマージしない。バグの混入を防ぐため。

### 購入したい書籍
**Fortran**
* Clerman, Norman S. and Spector, Walter (2012). Modern Fortran: Style and Usage. Cambridge University Press.
* Markus, Arjen (2012). Modern Fortran in Practice. Cambridge University Press.
* Kernighan, Brian W. and Pike, Rob (1999). The Practice of Programming. Addison-Wesley.
* Oliveira, Suely and Stewart, David (2006). Writing Scientific Software: A Guide to Good Style. Cambridge University Press.
* Rouson, D., J. Xia, and X. Xu (2011), Scientific Software Design: The Object-Oriented Way. Cambridge University Press.

**MPI**
Snir, Marc and Gropp, William (1998) MPI: The Complete Reference (2-volume set). The MIT Press.
