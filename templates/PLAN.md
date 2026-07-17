# PLAN: <一言でタスク名>

<!-- 実装者(Codex/GPT-5.6 Sol)はこのファイルだけを見て作業します。逸脱禁止。 -->

1. <要件1: 検証可能な形で書く。例: wordfreq.py に --min-len N オプションを追加(N 文字未満の単語を除外、default 1、既存挙動は不変)>
2. <要件2: テスト。例: test_wordfreq.py に --min-len のテストを2本以上追加(境界 N=1 と N>1)>
3. 全テスト green(`python3 -m pytest`)
4. 実装の前に、仕様の曖昧な点を agmsg で architect に質問し、回答を受けてから実装する
5. 完了したら agmsg で architect に "DONE: <テスト結果1行>" を送る
