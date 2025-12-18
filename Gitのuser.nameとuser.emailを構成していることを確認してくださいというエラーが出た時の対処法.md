VS Codeで
**「Gitのuser.nameとuser.emailを構成（設定）していることを確認してください」**
というエラーが出るのは、**Gitにユーザー名とメールアドレスが設定されていない**ためです。
ユーザー名とメールアドレスはGitHubと一緒にしてください。
（主に `commit` しようとしたときに出ます）

---

## 対処方法（おすすめ順）

### 方法①：ターミナルで設定する（一番確実）

VS Code内のターミナル（`Ctrl + @`）または通常のターミナルで、以下を実行してください。

#### グローバル設定（通常はこちら）

```bash
git config --global user.name "あなたの名前"
git config --global user.email "you@example.com"
```

例：

```bash
git config --global user.name "Taro Yamada"
git config --global user.email "taro.yamada@gmail.com"
```

#### 設定確認

```bash
git config --global --list
```

`user.name` と `user.email` が表示されればOKです。

---

### 方法②：リポジトリ単位で設定する（プロジェクトごとに変えたい場合）

そのリポジトリのディレクトリで：

```bash
git config user.name "あなたの名前"
git config user.email "you@example.com"
```

※ `--global` を付けないのがポイントです。

---

### 方法③：VS CodeのGUIから確認（補足）

VS Code自体には **Gitのuser.name / user.emailを直接設定するUIはありません**。
そのため、基本的には **方法①（ターミナル）で設定**する必要があります。

---

## よくある原因

* Gitはインストールされているが初期設定をしていない
* 新しいPC・新しいユーザー環境
* WSL / Docker / 仮想環境を使っていて、別環境のGitが動いている

---

## まだ直らない場合に確認すること

```bash
git --version
which git   # macOS / Linux
where git   # Windows
```

→ **VS Codeが使っているGitと、設定したGitが一致しているか**を確認します。

---

必要であれば

* **Windows / macOS / Linux どれか**
* **GitHubを使っているか**

を教えてください。環境に合わせて詳しく案内します 👍
