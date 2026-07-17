# codex-autopilot

要件だけ決めて、実装は AI に任せる構成です。

```
あなた ── Claude (Fable 5) と要件を壁打ち → PLAN.md にまとめる
              │
              ▼
   ┌────────────────────┐    agmsg（ローカル SQLite）   ┌──────────────────┐
   │ Codex CLI           │◄──────────────────────────►│ Claude セッション  │
   │ GPT-5.6 Sol が       │  「この仕様どちらが先?」      │ Fable が即答       │
   │ 自走で実装・テスト     │  「DONE: 6 passed」         │ 最後に独立検証     │
   └────────────────────┘                             └──────────────────┘
```

Claude と要件を固めて plan をファイルにすると、Codex 上の GPT-5.6 Sol が自走で実装します。実装中に仕様へ迷うと、Sol は [agmsg](https://github.com/fujibee/agmsg) 経由で Claude に質問を送り、回答どおりに実装を続け、完了報告まで届けます。最後は Claude 側がテストを回して独立に検証します。人間の出番は要件決めと最終確認だけです。

追加の API 課金は不要です。ChatGPT の有料プラン（Codex 枠）の権利で動きます。

*Inspired by [this tweet by @izutorishima](https://x.com/izutorishima/status/2075985878149984516). Messaging by [fujibee/agmsg](https://github.com/fujibee/agmsg).*

## 前提

- [Codex CLI](https://github.com/openai/codex) 0.144 以降（`npm install -g @openai/codex@latest`）+ `codex login`（ChatGPT 有料プラン）
- [Claude Code](https://code.claude.com)
- [agmsg](https://github.com/fujibee/agmsg)（`npx agmsg` で導入）

## セットアップ

1. **agmsg を入れる**: `npx agmsg`。Codex の `~/.codex/config.toml` に writable_roots が自動追加されます。
2. **チームに参加させる**（例: チーム名 `dev`、作業ディレクトリで実行）:

   ```bash
   ~/.agents/skills/agmsg/scripts/join.sh dev architect claude-code "$(pwd)"
   ~/.agents/skills/agmsg/scripts/join.sh dev builder   codex       "$(pwd)"
   ```

3. **skill を置く**: [`skills/flowb/SKILL.md`](skills/flowb/SKILL.md) を `~/.claude/skills/flowb/` にコピーします。以後、Claude Code で `/flowb` と打ったときだけこのフローが動きます。

## 使い方

1. Claude Code で要件を壁打ちし、[`templates/PLAN.md`](templates/PLAN.md) の形式で plan をファイル化します。
2. `/flowb` と打つと、Claude が Codex を起動して見張りに入ります。手動で試す場合は次の1行です。

   ```bash
   codex exec -m gpt-5.6-sol --sandbox workspace-write \
     "PLAN.md を読み、全項目を実装しテストを green にせよ。仕様に迷ったら \
      ~/.agents/skills/agmsg/scripts/send.sh dev builder architect '<質問>' で質問し、 \
      inbox.sh dev builder で回答を待て。完了したら DONE を送れ。" < /dev/null
   ```

3. 質問が来たら answer を返し、DONE が届いたら自分でテストを回して検証します。

## ハマりやすい点

- `codex exec` は **必ず `< /dev/null` を付けて** ください。stdin が開いたままだと入力待ちで止まります。
- Codex の sandbox は外部ネットワークが遮断されるため、テストは `python3 -m pytest` のようにローカル完結のコマンドを指示してください。
- 完了報告は自己申告です。受け取ったら必ず自分でテストを再実行して確認してください。

---

# codex-autopilot (English)

Decide the requirements, let AI do the implementation.

Brainstorm requirements with Claude (Fable 5), write the plan to a file, and GPT-5.6 Sol on Codex implements it autonomously. Mid-run, when Sol is unsure about the spec, it sends Claude a question over [agmsg](https://github.com/fujibee/agmsg) (local SQLite messaging), continues per the answer, and reports DONE. Claude then verifies independently by running the tests. Humans only decide requirements and do the final check.

No extra API billing: your ChatGPT paid plan (Codex entitlement) is enough.

## Prerequisites

[Codex CLI](https://github.com/openai/codex) >= 0.144 with `codex login`, [Claude Code](https://code.claude.com), and [agmsg](https://github.com/fujibee/agmsg) (`npx agmsg`).

## Setup

1. `npx agmsg` (it adds writable_roots to `~/.codex/config.toml` automatically).
2. Join both agents to a team from your working directory:

   ```bash
   ~/.agents/skills/agmsg/scripts/join.sh dev architect claude-code "$(pwd)"
   ~/.agents/skills/agmsg/scripts/join.sh dev builder   codex       "$(pwd)"
   ```

3. Copy [`skills/flowb/SKILL.md`](skills/flowb/SKILL.md) to `~/.claude/skills/flowb/`. The flow triggers only when you type `/flowb` in Claude Code.

## Gotchas

- Always append `< /dev/null` to `codex exec` — with stdin left open it waits for input forever.
- The Codex sandbox blocks outbound network; instruct tests that run locally (e.g. `python3 -m pytest`).
- A DONE report is self-reported. Always re-run the tests yourself before trusting it.

## License

MIT
