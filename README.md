# dotfiles

macOS環境の設定ファイル(dotfiles)を管理するリポジトリ。

## 構成

| ディレクトリ / ファイル | 内容 |
|---|---|
| [homebrew/](homebrew/) | Brewfile(CLIツール・アプリ・Mac App Storeアプリの一括インストール) |
| [zsh/](zsh/) | .zshrc(alias、peco連携など) |
| [git/](git/) | .gitconfig、.gitignore_global、git hooks |
| [vim/](vim/) | .vimrc |
| [iterm2/](iterm2/) | iTerm2の設定ファイル(plist) |
| [peco/](peco/) | pecoのキーマップ設定 |
| [eslint/](eslint/) | ESLintの設定 |
| [bash/](bash/) | .bashrc、.bash_profile(現在はzshを使用) |
| [sublimetext/](sublimetext/) | Sublime Text 3の設定(過去に使用) |
| [atom/](atom/) | Atomのパッケージ一覧(開発終了のため未使用) |
| [dotfiles.sh](dotfiles.sh) | シンボリックリンクを一括作成するスクリプト |

## 新しいMacでのセットアップ

### 1. Xcode Command Line Tools

```sh
xcode-select --install
```

### 2. Homebrewのインストールとパッケージの一括インストール

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 3. リポジトリのクローン

dotfiles.shがこのパスを前提にしているので、配置場所は `~/workspace/rukurx/dotfiles` にする。

```sh
mkdir -p ~/workspace/rukurx
git clone https://github.com/rukurx/dotfiles.git ~/workspace/rukurx/dotfiles
```

### 4. パッケージのインストール

```sh
cd ~/workspace/rukurx/dotfiles/homebrew
brew bundle
```

※ Mac App Store経由のアプリ(mas)はApp Storeへのサインインが必要。

### 5. シンボリックリンクの作成

`.vimrc` / `.zshrc` / `.gitconfig` のリンクを一括で作成する。

```sh
sh ~/workspace/rukurx/dotfiles/dotfiles.sh
```

dotfiles.shに含まれていない設定は個別にリンクする。

```sh
# gitのグローバルignore
ln -s ~/workspace/rukurx/dotfiles/git/.gitignore_global ~/.gitignore_global

# pecoのキーマップ
mkdir -p ~/.peco
ln -s ~/workspace/rukurx/dotfiles/peco/.peco/config.json ~/.peco/config.json
```

### 6. デフォルトシェルをzshにする

```sh
echo $(which zsh) | sudo tee -a /etc/shells
chsh -s $(which zsh)
```

### 7. iTerm2に設定を読み込む

iTerm2の Settings → General → Settings で「Load preferences from a custom folder or URL」にチェックを入れ、`~/workspace/rukurx/dotfiles/iterm2` を指定する。

## 各設定の詳細

セットアップの詳細やメンテナンス方法は各ディレクトリのREADMEを参照。

- [homebrew/README.md](homebrew/README.md) — Homebrewの基本操作
- [zsh/README.md](zsh/README.md) — iTerm2のカラー設定など
- [git/README.md](git/README.md) / [git/hooks/README.md](git/hooks/README.md)
- [peco/README.md](peco/README.md)
