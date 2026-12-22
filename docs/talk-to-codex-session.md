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

## PR に画像を貼るときのルール

Codex に PR や Issue へ画面の画像を貼ってもらうときは、次のルールを本文に書いて送ります。Claude Code が自分で貼るときも同じです。

### 変更前と変更後を並べる

- 見た目が変わる PR には、**変更前と変更後の両方**を貼る。新しい画面で変更前がないときは、変更後だけを貼り「新しい画面」と書く。
- 変更前と変更後は、**同じ画面・同じデータ・同じ画面幅・同じ範囲**で撮る。違うのは変更した部分だけにする。
- 画面ごとに見出しを付け、左（上）を変更前、右（下）を変更後にする。
- スマホは表で横に並べる。PC は横に並べると文字が読めないので、縦に並べる。

### 画面からはみ出ない大きさにする

`![説明](URL)` で貼ると元の大きさのまま表示され、2 倍の解像度で撮ったスマホの画像は 1 画面に収まりません。`<img>` で `width` を指定します。

| 画像 | `width` の上限 | 並べ方 |
| --- | --- | --- |
| スマホ | 300 | 横に 2 枚 |
| PC | 800 | 縦に 2 枚 |

- **表示の高さは 700px まで**にする。上限の幅で 700px を超えるときは、`700 × 元の幅 ÷ 元の高さ` まで `width` を下げる。
- それで文字が読めなくなる縦長の画像は、変更した部分だけを切り抜いてから貼る。
- `height` は指定しない（縦横の比が崩れるため）。変更前と変更後の `width` は同じにする。

### 書き方

スマホ:

```html
<table>
  <tr><th>変更前</th><th>変更後</th></tr>
  <tr>
    <td><img src="<変更前のURL>" width="300" alt="月カレンダー 変更前（スマホ）"></td>
    <td><img src="<変更後のURL>" width="300" alt="月カレンダー 変更後（スマホ）"></td>
  </tr>
</table>
```

PC:

```html
<p><b>変更前</b></p>
<img src="<変更前のURL>" width="800" alt="月カレンダー 変更前（PC）">

<p><b>変更後</b></p>
<img src="<変更後のURL>" width="800" alt="月カレンダー 変更後（PC）">
```

貼ったあとに PR のページを開き、画像が表示されること、1 枚が 1 画面に収まること、変更前と変更後が逆になっていないことを確かめます。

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
