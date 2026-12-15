# Claude Code から Codex の生きているセッションと会話する

Claude Code のセッションから、すでに開いている Codex のセッションへメッセージを送り、返事を読む手順です。

- 確かめた版: `codex-cli 0.177.4`
- 確かめた向き: Claude Code → Codex に送り、Codex の返事を Claude Code が読む
- 確かめていないこと: Codex から Claude Code へ話しかける向き

## しくみ

| やること | 使うもの |
| --- | --- |
| 送る | `codex queue --thread <セッションID> --message "<本文>"` |
| 読む | `~/.codex/sessions/<年>/<月>/<日>/rollout-…-<セッションID>.jsonl` の末尾 |

`codex queue` は、既存のセッションにメッセージを積むコマンドです。積まれたメッセージは、そのセッションの利用者の発言として処理され、Codex が 1 ターン動いて返事を書きます。返事はセッションの記録ファイル（1 行 1 JSON）に追記されます。

## 手順

### 1. 相手のセッション ID を探す

記録ファイルの 1 行目に、セッションの ID・作業フォルダ・種類が入っています。作業フォルダが対象のリポジトリで、サブエージェントではないもの（`source` が文字列のもの）を選びます。

```bash
python3 - "$PWD" <<'PY'
import glob, json, os, sys, time

repo = sys.argv[1]
files = sorted(glob.glob(os.path.expanduser("~/.codex/sessions/*/*/*/*.jsonl")), key=os.path.getmtime, reverse=True)
for f in files[:200]:
    with open(f) as fh:
        p = json.loads(fh.readline()).get("payload", {})
    if p.get("cwd") != repo or isinstance(p.get("source"), dict):
        continue  # 別のフォルダ、またはサブエージェントのセッション
    print(time.strftime("%m/%d %H:%M", time.localtime(os.path.getmtime(f))), p.get("id"), f)
PY
```

いちばん上（最後に更新されたもの）が、たいてい今開いているセッションです。同じフォルダで複数開いているときは、更新時刻で見分けます。

### 2. 送る

送る前に、記録ファイルの行数を控えておきます（返事を読むときに、増えた行だけを見るため）。

```bash
THREAD=<セッションID>
FILE=$(ls ~/.codex/sessions/*/*/*/*"$THREAD".jsonl)
BEFORE=$(wc -l < "$FILE")

codex queue --thread "$THREAD" --message "<本文>"
```

成功すると `Queued message <ID> for thread <セッションID>.` と出ます。

### 3. 返事を読む

増えた行に `task_complete` が出るまで待ち、`assistant` の発言を取り出します。

```bash
python3 - "$FILE" "$BEFORE" <<'PY'
import json, sys, time

path, before = sys.argv[1], int(sys.argv[2])
deadline = time.time() + 600
while time.time() < deadline:
    with open(path) as fh:
        rows = [json.loads(line) for line in fh.readlines()[before:]]
    if any(r.get("payload", {}).get("type") == "task_complete" for r in rows):
        for r in rows:
            p = r.get("payload", {})
            if p.get("type") == "message" and p.get("role") == "assistant":
                print("".join(c.get("text", "") for c in p.get("content", []) if isinstance(c, dict)))
        break
    time.sleep(3)
else:
    print("時間内に返事が来ませんでした", file=sys.stderr)
    sys.exit(1)
PY
```

続けて会話するときは、2 と 3 を繰り返します。

## 気をつけること

- **送ったメッセージで Codex は実際に動く**。本文は利用者の指示として扱われるので、ファイルの変更やコマンドの実行もそのセッションの権限で行われます。会話だけしたいときは、本文に「ファイルの変更やコマンドの実行はしない」と書きます。
- **相手のセッションの持ち主に断ってから送る**。別の作業をしているセッションに送ると、その作業の流れに割り込みます。
- **別のプロジェクトのセッションに送らない**。手順 1 で作業フォルダを確かめてから送ります。
- **本文は外部のサービス（Codex の提供元）に送られる**。秘密の値や個人の情報を本文に入れません。
- 記録ファイルの形式と `codex queue` は、版が変わると変わることがあります。動かないときは `codex queue --help` と記録ファイルの中身を見直します。

## 確かめた結果

接続の試験として「一言だけ返答してください」と送り、7 秒後に返事が記録ファイルに追記されるのを読めました。記録には次の順で行が増えます。

1. `task_started`
2. 送った本文（`role` が `user` の `message`）
3. Codex の返事（`role` が `assistant` の `message`）
4. `task_complete`
