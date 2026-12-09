# 常駐プロセスから特定のセッションに知らせる

SessionStart フックで常駐プロセスを起動しておき、何か起きたら常駐からセッションに知らせを送る
（待ち状態のセッションを起こす）パターンのやり方とハマりどころ。送り方は 2 通りある。

| 送り先 | 方法 | 費用・速さ |
|---|---|---|
| **常駐を起動したセッション自身** | [受け口に直接書き込む](#a-受け口に直接書き込む自分のセッションへ) | トークン不要・一瞬 |
| 別のセッション | [`claude -p` を中継役にする](#b-claude--p-を中継役にする別のセッションへ) | 1 回約 7 千トークン・約 8 秒 |

自分のセッションへ知らせるなら A を使う。B は A が使えないとき（送り先が別のセッション）のためのもの。

## 前提

- **受け手のセッションは auto mode で動かす。** このパターンは auto mode でしか成立しない。
  受け手が許可確認を飛ばすモード（bypassPermissions など）だと、ほかのセッションからのメッセージは
  受け取りの確認で止まり、ユーザーが答えるまで届かない（[公式資料](https://code.claude.com/docs/en/cross-session-messaging#control-inbound-messages)）
- 受け手のセッションは `/rename` で名前を付けておく（下の「名前の無いセッションに送らない」）
- 届いたメッセージは「別のセッションからのメッセージ」として扱われる。ユーザーの承認の代わりにはならず、
  本文の `/compact` などのコマンドも実行されない

## 常駐プロセスの起動（A・B 共通）

- SessionStart の matcher は `startup|resume` にする。`clear` と `compact` でも起こすと起動処理が無駄に走る
- 起動処理は冪等にする（動いていなければ起こすだけ）。フックの timeout は起動を待てる長さにする
- セッションから切り離して起動する。stdin は空（`DEVNULL` / `/dev/null`）、stdout と stderr はログファイルへ

| | Windows | macOS |
|---|---|---|
| 切り離し方 | `subprocess.Popen` に `CREATE_NEW_PROCESS_GROUP \| DETACHED_PROCESS`、`close_fds=True` | `subprocess.Popen(start_new_session=True)`（setsid 相当）。手で起動するなら `nohup … < /dev/null &` |
| 二重起動の確認 | pid ファイル + その pid のコマンドラインを `Get-CimInstance Win32_Process` で確かめる | `ps -A -ww -o pid=,ppid=,lstart=,command=` で全プロセスを見て判断する |

寿命の決め方は 2 通りある。

- **セッションに合わせる**（A ではこちら）: 常駐に Claude Code 本体の PID（`CLAUDE_PID`）を渡し、
  その PID が消えたら自分で終了する。別のセッションに付いた常駐が既にあれば、死んだセッションのものなら
  付け直し、生きているものなら付けない
- **セッションが終わっても残す**: 止めるコマンドを別に用意し、確かめた pid だけを止める

知らせることがあるときだけ送り、定期の送信はしない。何件あっても 1 通にまとめる（長すぎるものは切る）。

## A. 受け口に直接書き込む（自分のセッションへ）

セッションから起動されたプロセス（フック、Bash、それらが起動した常駐）には、Claude Code が次を渡している。
どちらも[公式資料](https://code.claude.com/docs/en/cross-session-messaging#the-sessions-inbox-socket)に
「スクリプトやフックからセッションに投稿する」ためのものとして書かれている。

| 環境変数 | 中身 |
|---|---|
| `CLAUDE_CODE_MESSAGING_SOCKET` | そのセッションの受け口。macOS / Linux は Unix ソケット、Windows は名前付きパイプ（`\\.\pipe\LOCAL\cc-msg-…`） |
| `CLAUDE_CODE_MESSAGING_TOKEN` | 受け口の合言葉。**秘密なので、ファイルにもログにも書かない** |

受け口を開き、次の 2 行を書いて閉じる。

1. 認証行 `{"type":"auth","token":"<CLAUDE_CODE_MESSAGING_TOKEN>"}`（Windows では必須。無いと切られる。macOS / Linux では省略できる）
2. 本文 `{"type":"user","message":{"role":"user","content":"<知らせる文>"}}`

```python
import json, os

def notify(text):
    sock = os.environ["CLAUDE_CODE_MESSAGING_SOCKET"]
    token = os.environ["CLAUDE_CODE_MESSAGING_TOKEN"]
    data = (json.dumps({"type": "auth", "token": token}) + "\n"
            + json.dumps({"type": "user", "message": {"role": "user", "content": text}},
                         ensure_ascii=False) + "\n")
    with open(sock, "r+b", buffering=0) as f:   # Windows の名前付きパイプはファイルとして開ける
        f.write(data.encode("utf-8"))
```

macOS / Linux の Unix ソケット（macOS は `/tmp/cc-socks/<数字>.sock`）は `open` では開けないので、
`AF_UNIX` で接続して同じ 2 行を送る。受け口は何も返さないので、送ったら閉じてよい。

```python
import socket

def write_inbox(sock, data):   # data は上と同じ 2 行を encode("utf-8") したもの
    s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
    s.connect(sock)
    s.sendall(data)
    s.close()
```

macOS 26.7・2.1.340 で、セッションの Bash から直接送っても、`start_new_session=True` で切り離した
子プロセスから送っても届いた。認証行を省いても届いたが、Windows と同じく**認証行は常に付ける**
（公式資料では、macOS は投稿したプロセスが終了済みだとトークンで判定するとあるため）。

- 受け手は、待ち状態ならすぐ新しいターンを始め、作業中なら次の区切りで受け取る
- **受け口を開くのは送る文ができてから。** 30 秒以内に 1 行を送らないと切られる
- トークンで「自分の子プロセスからの投稿」と確認できたものは、受け手のモードに関係なく届く。ただし
  設定 `crossSessionInbound`（accept / hold / refuse）を置いている場合はその値に従う（公式資料）
- **`/clear` してもトークンと受け口は変わらない。** セッション ID は変わるが、`startup|resume` で起動した常駐は
  `/clear` の後もそのまま送れる（Windows 11・2.1.339 で確認）
- 届いたメッセージには送り手の名前や返信先が付かない（ほかのセッションからのものと同じ注意書きは付く）
- 送れるのは常駐を起動したセッションだけ。別のセッションのトークンは手に入らない（手に入れようとしない）

**弱い所:** 2 行目（本文）の形は公式資料に無い（Claude Code の本体の中にある例をまねたもの）。
更新で変わると届かなくなるので、送信の失敗はログに残す。本文を JSON にせず平文の 1 行で送ると届かなかった
（Windows・2.1.337 の例）。

## B. claude -p を中継役にする（別のセッションへ）

> **ドキュメントに無い内部仕様に頼っている。** `~/.claude/sessions/<PID>.json` の形式と `uds:` 宛先は
> 公式に説明されていない。Claude Code 2.1.339〜2.1.340（Windows 11 / macOS 26.7）で確かめたもので、
> 仕様が変われば動かなくなる。

### 宛先の求め方

受け手のセッションの Bash の環境変数 `CLAUDE_PID`、`CLAUDE_CODE_SESSION_ID` を登録しておき、
`~/.claude/sessions/<PID>.json` の `messagingSocketPath` を引いて、宛先を **`uds:<messagingSocketPath>`** にする。

- **名前宛てにしない。** 再起動した直後は名前が自動生成（`nameSource: "derived"`）で、名前宛てでは届かない
- 送るたびに json を引き直す（再起動で PID と受け口が変わるため）
- 受け手は PID で特定する。cwd だけで選ぶと、同じフォルダに複数セッションがあるとき取り違える

### 中継役のコマンド

```bash
claude -p -n <中継役の名前> --model haiku --max-turns 3 \
  --tools SendMessage --allowedTools SendMessage \
  --strict-mcp-config --setting-sources "" \
  --disable-slash-commands --no-session-persistence \
  --system-prompt "You relay one message with the SendMessage tool. Nothing else." \
  < prompt.txt
```

- **cwd は CLAUDE.md の無い空のフォルダ**にする（ワークスペースの外）
- **プロンプトは stdin で渡す**（`--allowedTools` は値をいくつでも取るので、位置引数のプロンプトが飲み込まれる）
- プロンプトには、宛先・本文・「送れたら `sent` とだけ答える」に加えて、
  **「`uds:` で始まる宛先は SendMessage の正規のアドレス」と明記する**（書かないと Haiku が送らないことがある）
- 出力に `sent` があれば成功とみなし、失敗したら知らせを未処理のまま残して次の周期で送り直す
- `--permission-mode` は付けなくてよい（既定のまま auto mode の受け手に保留なしで届いた）
- Windows・2.1.339 でこのコマンドのまま届くことを確かめた（約 8 秒、入力約 7 千トークン）

| オプション | 理由 |
|---|---|
| `--tools SendMessage` / `--allowedTools SendMessage` | 使えるツールを SendMessage だけにする |
| `--strict-mcp-config` | MCP サーバーを読まない |
| `--setting-sources ""` | 設定ファイルを読まない。**SessionStart フックも読まなくなるので、入れ子の再発火が止まる** |
| `--disable-slash-commands` | スキルとコマンドの一覧を読まない |
| `--no-session-persistence` | `~/.claude/projects` に会話ファイルを溜めない |
| `--model haiku` / `--max-turns 3` | 中継には十分。費用と時間を抑える |

## ハマりどころ

- **何も絞らずに `claude -p` を起動すると、1 回で約 20 万トークンを読む。** B のオプションと空のフォルダで
  数千トークンまで減る
- **入れ子の `claude -p` でも SessionStart フックが走る。** 常駐の起動処理が動き、起床が約 10 秒遅れた例がある。
  `--setting-sources ""` でフックを読ませないか、フック側で環境変数を見て抜ける
- **名前の無いセッションに送らない。** 開いたばかりで `/rename` する前のセッションに知らせが割り込むと、
  名前を付けられなくなった。名前が付いていない・宛先の候補が無いときは送らずに次の周期へ持ち越す
- **Windows: コンソールの無い常駐から `claude -p` などを起動すると、毎回コンソールのウィンドウが開く。**
  `creationflags` に `CREATE_NO_WINDOW` を付ける
- **Windows: PC を再起動すると、pid ファイルの pid が別のプロセスに使い回される。** pid だけでなく
  コマンドラインまで確かめる
- **macOS: `ps` の `lstart` はロケールとタイムゾーンで書式が変わる。** 固定してから読む
