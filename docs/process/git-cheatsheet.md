# Gitのコマンド一覧

## 作業の型（毎回この順で行う）
| 順 | コマンド | やること |
|---|---|---|
| 1 | `git switch main` | 正式版に移る |
| 2 | `git pull` | PCの正式版をGitHubと同じにする |
| 3 | `git switch -c 下書き版の名前` | 正式版から下書き版を作って移る |
| 4 | （VSCodeでファイルを作る・直す） | |
| 5 | `git add ファイルのパス` | commitに含めるファイルを選ぶ |
| 6 | `git commit -m "メッセージ"` | 下書き版に保存する |
| 7 | `git push -u origin 下書き版の名前` | GitHubに載せる（2回目からは `git push` だけ） |
| 8 | `gh pr create --base main --head 下書き版の名前 --title "…" --body $body --reviewer 承認者` | Pull Requestを作る |
| 9 | （レビュー → 差し戻しがあれば 4〜7 → Approve → ブラウザでmerge） | |
| 10 | `git switch main` → `git pull` → `git branch -d 下書き版の名前` | 後片付け |

## 状態を確かめる
| コマンド | 分かること |
|---|---|
| `git status -sb` | 今いる版と、変わったファイル |
| `git lg` | 版の付箋の位置と、mergeの形（`git log --oneline --graph --all` の別名） |
| `git branch` | PCにある版の名前の一覧（今いる版に `*`） |
| `git diff --stat` | まだ `git add` していない変更のファイル一覧 |
| `git diff --staged` | `git add` した変更の中身 |

## 間違えたとき
| コマンド | やること | 注意 |
|---|---|---|
| `git restore --staged ファイルのパス` | `git add` を取り消す。編集は残る | |
| `git restore ファイルのパス` | 編集を取り消す | 編集が消え、戻せない |
| `git branch -m 新しい名前` | 今いる版の名前を変える | pushする前に行う |

## 一覧の画面で
- 1画面ずつの表示（`(END)` が出る）は `q` で閉じる

## 設定（最初に1回だけ行ったもの）

### PCのGitの設定（`C:\Users\tkr\.gitconfig` に書かれる）
| 設定したコマンド | 内容 | 設定がない場合に本来すべきこと |
|---|---|---|
| `git config --global user.name "takaru1q84"` | commitに残る名前 | （必須。ないとcommitできない） |
| `git config --global user.email "337575527+takaru1q84@users.noreply.github.com"` | commitに残るメールアドレスを、GitHubの公開用のアドレスにする | （本当のメールアドレスが公開される） |
| `git config --global alias.lg "log --oneline --graph --all"` | `git lg` という別名を作る | 毎回 `git log --oneline --graph --all` と打つ |
| `git config --global fetch.prune true` | `git pull`・`git fetch` のたびに、GitHubにもうない版の付箋を自動で消す | 後片付けで `git fetch --prune` を打つ |

設定の中身は `git config --global --list` で確かめられる。

### GitHub CLIの設定
| 設定したコマンド | 内容 |
|---|---|
| `gh auth login` | GitHub CLIでGitHubにログインする。このログイン情報は `git push` でも使われる |

### GitHubのアカウントの設定（自分のアイコン → Settings）
| 場所 | 設定 | 内容 |
|---|---|---|
| Emails | Keep my email addresses private | 本当のメールアドレスを公開しない |
| Emails | Block command line pushes that expose my email | 本当のメールアドレスが残ったcommitのpushを止める |

### GitHubのリポジトリの設定（リポジトリ → Settings）
| 場所 | 設定 | 内容 | 設定がない場合に本来すべきこと |
|---|---|---|---|
| General → Pull Requests | Automatically delete head branches | mergeしたら、GitHub上の下書き版を自動で消す | merge後に「Delete branch」を押す |
| Collaborators | 承認者（drdrdr053）を招待 | 承認者がレビューとApproveをできるようにする | （必須。ないとレビュアーに指定できない） |