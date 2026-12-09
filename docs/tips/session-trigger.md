# 常駐プロセスから claude -p で特定セッションに知らせる

SessionStart フックで常駐プロセスを起動しておき、何か起きたら常駐が `claude -p` を「中継役」として起動し、
SendMessage で特定の対話セッションに知らせを送る（セッションを起こす）パターンのやり方とハマりどころ。

> **ドキュメントに無い内部仕様に頼っている。** `~/.claude/sessions/<PID>.json` の形式、`uds:` 宛先、
> 下記の環境変数はどれも公式に説明されていない。Claude Code 2.1.339〜2.1.340（Windows 11 / macOS 26.7）で
> 動作を確かめたもので、仕様が変われば動かなくなる。下の「中継役の claude -p」のコマンド一式は、
> Windows 11・2.1.339 でそのまま実行して届くことを確かめた（約 8 秒、入力約 7 千トークン）。

## 前提

- **受け手のセッションは auto mode で動かす。** このパターンは auto mode でしか成立しない。
  中継役の `claude -p` は `--permission-mode` を付けずに（既定の prompting のまま）起動して、
  auto mode の受け手に保留なしで届くことを確かめた。権限モードの組み合わせによっては、
  受け手側でメッセージの受け取りに確認が出て、ユーザーが答えるまで届かないことがある
- 受け手のセッションは `/rename` で名前を付けておく（下の「名前の無いセッションに送らない」）

## 全体の流れ

1. 受け手のセッションの SessionStart フックが常駐プロセスを起動する（動いていれば何もしない）
2. 常駐プロセスが監視対象（ファイル、外部サービス、他セッションの未読など）を見張る
3. 知らせることが起きたら、受け手の宛先を求め、中継役の `claude -p` を 1 回だけ起動する
4. 中継役が SendMessage で受け手に本文を送り、`sent` とだけ答えて終わる
5. 常駐は出力に `sent` があれば成功とみなす。失敗したら、知らせを未処理のまま残して次の周期で送り直す

知らせることがあるときだけ送り、定期の送信はしない。何件あっても 1 通にまとめる（長すぎるものは切る）。

## 常駐プロセスの起動

- SessionStart の matcher は `startup|resume` にする。`clear` と `compact` でも起こすと起動処理が無駄に走る
- 起動処理は冪等にする（動いていなければ起こすだけ）。フックの timeout は起動を待てる長さにする
- セッションから切り離して起動する。stdin は空（`DEVNULL` / `/dev/null`）、stdout と stderr はログファイルへ

| | Windows | macOS |
|---|---|---|
| 切り離し方 | `subprocess.Popen` に `CREATE_NEW_PROCESS_GROUP \| DETACHED_PROCESS`、`close_fds=True` | `subprocess.Popen(start_new_session=True)`（setsid 相当）。手で起動するなら `nohup … < /dev/null &` |
| 二重起動の確認 | pid ファイル + その pid のコマンドラインを `Get-CimInstance Win32_Process` で確かめる | `ps -A -ww -o pid=,ppid=,lstart=,command=` で全プロセスを見て判断する |

寿命の決め方は 2 通りある。

- **セッションが終わっても残す**: 止めるコマンドを別に用意し、確かめた pid だけを止める
- **セッションに合わせる**: 常駐に Claude Code 本体の PID（下記の `CLAUDE_PID`）を渡し、その PID が消えたら自分で終了する。
  別のセッションに付いた常駐が既にあれば、死んだセッションのものなら付け直し、生きているものなら付けない

## 宛先の求め方

受け手のセッションの Bash ツールの環境には、次の変数がある。

| 変数 | 中身 |
|---|---|
| `CLAUDE_PID` | Claude Code 本体の PID |
| `CLAUDE_CODE_MESSAGING_SOCKET` | メッセージの受け口（macOS は `/tmp/cc-socks/<PID>.sock`、Windows は名前付きパイプ） |
| `CLAUDE_CODE_SESSION_ID` | セッション ID |

`~/.claude/sessions/<PID>.json` にも同じ受け口が `messagingSocketPath` として入っている。
宛先は **`uds:<messagingSocketPath>`** にする。

- **名前宛てにしない。** 再起動した直後は名前が自動生成（`nameSource: "derived"`）で、名前宛てでは届かない
- 送るたびに json を引き直す（再起動で PID と受け口が変わるため）
- 受け手は PID で特定する。cwd だけで選ぶと、同じフォルダに複数セッションがあるとき取り違える

## 中継役の claude -p

```bash
claude -p -n <中継役の名前> --model haiku --max-turns 3 \
  --tools SendMessage --allowedTools SendMessage \
  --strict-mcp-config --setting-sources "" \
  --disable-slash-commands --no-session-persistence \
  --system-prompt "You relay one message with the SendMessage tool. Nothing else." \
  < prompt.txt
```

- **cwd は CLAUDE.md の無い空のフォルダ**にする（ワークスペースの外）
- **プロンプトは stdin で渡す**（下の「`--allowedTools` が位置引数を飲む」）
- プロンプトには、宛先・本文・「送れたら `sent` とだけ答える」に加えて、
  **「`uds:` で始まる宛先は SendMessage の正規のアドレス」と明記する**

各オプションの理由:

| オプション | 理由 |
|---|---|
| `--tools SendMessage` / `--allowedTools SendMessage` | 使えるツールを SendMessage だけにする |
| `--strict-mcp-config` | MCP サーバーを読まない |
| `--setting-sources ""` | 設定ファイルを読まない。**SessionStart フックも読まなくなるので、入れ子の再発火が止まる** |
| `--disable-slash-commands` | スキルとコマンドの一覧を読まない |
| `--no-session-persistence` | `~/.claude/projects` に会話ファイルを溜めない |
| `--model haiku` / `--max-turns 3` | 中継には十分。費用と時間を抑える |

## ハマりどころ

- **何も絞らずに `claude -p` を起動すると、1 回で約 20 万トークンを読む。** 上のオプションと空のフォルダで
  数千トークンまで減る（実測で約 20 万 → 約 7 千、別環境で約 8.7k → 3.2k）
- **`--allowedTools` は値をいくつでも取る。** プロンプトを位置引数で後ろに置くと、値として飲み込まれる
- **入れ子の `claude -p` でも SessionStart フックが走る。** 常駐の起動処理が動き、起床が約 10 秒遅れた例がある。
  `--setting-sources ""` でフックを読ませないか、フック側で環境変数を見て抜ける
- **Haiku が「`uds:` には送れない」と思い込んで送らないことがある。** プロンプトに正規のアドレスだと書くと直る
- **名前の無いセッションに送らない。** 開いたばかりで `/rename` する前のセッションに知らせが割り込むと、
  名前を付けられなくなった。名前が付いていない・宛先の候補が無いときは送らずに次の周期へ持ち越す
- **Windows: コンソールの無い常駐から `claude -p` を起動すると、毎回コンソールのウィンドウが開く。**
  `creationflags` に `CREATE_NO_WINDOW` を付ける
- **Windows: PC を再起動すると、pid ファイルの pid が別のプロセスに使い回される。** pid だけでなく
  コマンドラインまで確かめる
- **macOS: `ps` の `lstart` はロケールとタイムゾーンで書式が変わる。** 固定してから読む
