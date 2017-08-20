## 環境構築 (Emacs)

### Emacsのバージョン

2017年8月現在での推奨バージョンは現行安定版の`25.2`です。Emacs 24系を利用する場合は、少くとも`24.3`を使ってください。

* `php-mode.el`の最低要求バージョンは`24`です。
  * Travis CIによる自動テストの最低バージョンは`24.3`なので、**それ以下のバージョンでの動作は保障されません**。

#### macOS

macOSに標準インストールのEmacs `/usr/bin/emacs` は**古すぎる**ので**利用しないでください**。このバージョン`22.1.1`は2007年にリリースされたバージョンです。最新のphp-modeが動作しないばかりか、昨今リリースされたEmacs Lispパッケージを利用できません。また、現代のUnicodeを含むファイルの編集には、完全に不適です。

[Homebrew](https://brew.sh/index_ja.html)を使ってEmacsの最新安定版をインストールすることができます。インストール時は`brew info emacs`でビルトオプションを確認してください。`--with-cocoa`を有効化するとGUI版のEmacsが有効化されます。

> 2017年8月時点での推奨オプションは `brew install emacs --with-cocoa --with-gnutls --with-imagemagick@6 --with-modules` です。このオプションは将来的に追加・削除される可能性が高いため、`brew info`でのオプションの確認を推奨します。
