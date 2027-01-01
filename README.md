# homebrew-findertools
Handy toolbar utilities for macOS Finder (light/dark themes) 

## インストール

```sh
brew tap n-ando/findertools
brew install --cask n-ando/findertools/findertools
```

全機能を使えるように、以下の依存関係もインストールされます。

| アプリ | Formula | Cask |
| --- | --- | --- |
| NewText、NewMD、NewTerminal | macOS 標準機能のみ | — |
| FinderZIP | sevenzip、python3 | — |
| NewVSCode | — | visual-studio-code |
| AnyToPDF | pandoc | mactex、microsoft-word、microsoft-powerpoint |
| Shlink | ffmpeg、ghostscript、imagemagick | — |

MacTeX と Office アプリを含むため、ダウンロードとインストールには時間がかかります。Word と PowerPoint の利用には別途ライセンスと初期設定が必要です。

Homebrew の Office 一式と Word・PowerPoint の単体版は競合します。MacTeX も BasicTeX や MacTeX No GUI と競合します。既存の環境を維持する場合は、[FinderTools の DMG](https://github.com/n-ando/FinderTools/releases) から各アプリを直接コピーして、不足しているツールだけを追加できます。
