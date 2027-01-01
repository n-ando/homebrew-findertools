# homebrew-findertools
Handy toolbar utilities for macOS Finder (light/dark themes) 

## インストール

```sh
brew tap n-ando/findertools
brew install --cask n-ando/findertools/findertools
```

以下の依存関係もインストールされます。

| アプリ | Formula | Cask |
| --- | --- | --- |
| NewText、NewMD、NewTerminal | macOS 標準機能のみ | — |
| FinderZIP | sevenzip、python3 | — |
| NewVSCode | — | visual-studio-code |
| AnyToPDF | pandoc | mactex |
| Shlink | ffmpeg、ghostscript、imagemagick | — |

Microsoft Office は自動インストールされません。AnyToPDF で Word 文書を PDF に変換するには Microsoft Word、PowerPoint 資料を変換するには Microsoft PowerPoint を別途ご用意ください。Shlink での縮小にはどちらも不要です。

MacTeX は BasicTeX や MacTeX No GUI と競合します。既存の環境を維持する場合は、[FinderTools の DMG](https://github.com/n-ando/FinderTools/releases) から各アプリを直接コピーして、不足しているツールだけを追加できます。
