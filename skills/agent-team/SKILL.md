---
name: agent-team
description: Execute tasks using a coordinated agent team with role-based assignments, devil's advocate review, and persistent team knowledge
allowed-tools: TeamCreate, TeamDelete, TaskCreate, TaskUpdate, TaskList, TaskGet, SendMessage, Read, Write, Bash, AskUserQuestion
---

# Agent Team の実行

このスキルは、品質保証と継続的な学習を組み込んだ専門エージェントの協調チームを作成・管理し、複雑なタスクを実行します。

## いつ有効にするか

次の場合にこのスキルを有効にしてください：
- 複雑なタスクに複数の専門的視点が必要なとき
- ユーザーがチームベースまたは協調アプローチを明示的に依頼したとき
- タスクが構造化されたレビューと批評の恩恵を受けるとき
- 過去の実行から蓄積されたチームナレッジを活用したいとき

## 利用可能なロール

このスキルは Claude Code のカスタムサブエージェント機能を使用します。エージェントロールは `.claude/agents/` に Markdown ファイルとして定義されています。

各ロール定義には以下が含まれます：

- ロール ID と人間が読める名前
- 説明と責任範囲
- エージェント向けの詳細な指示

利用可能な全ロールを確認するには、`.claude/agents/` 内のファイルを参照してください。

### 主要なロール

**devils-advocate**（デビルズ・アドボケート）- **常に必須**

- このロールはすべてのチームで必須です
- `.claude/agents/devils-advocate.md` で定義
- 仮定と決定に異議を唱える
- 潜在的な問題とリスクを特定する
- 結果を改善するための批判的視点を提供する

### よく使うロールの組み合わせ

- **機能実装**: architect, backend/frontend, reviewer, tester, devils-advocate
- **セキュリティ関連**: security, backend, reviewer, devils-advocate
- **リファクタリング**: architect, backend/frontend, reviewer, devils-advocate
- **ドキュメント**: documenter, reviewer, devils-advocate
- **バグ修正**: backend/frontend, tester, reviewer, devils-advocate
- **データタスク**: data-engineer, reviewer, devils-advocate
- **インフラ**: devops, cloud-engineer, sre, devils-advocate
- **フロントエンド**: frontend, ui-ux, reviewer, devils-advocate
- **バックエンド**: backend, reviewer, tester, devils-advocate

## プロセス

### 1. チームナレッジの読み込み

まず、過去の実行から既存のチームナレッジがあるか確認します：

```bash
KNOWLEDGE_DIR="skills/agent-team/team-knowledge"
KNOWLEDGE_FILE="${KNOWLEDGE_DIR}/accumulated-knowledge.md"

if [ -f "$KNOWLEDGE_FILE" ]; then
    echo "📚 Loading team knowledge from previous sessions..."
    cat "$KNOWLEDGE_FILE"
else
    echo "📝 No previous team knowledge found. Starting fresh."
fi
```

知識ファイルが存在する場合は **Read ツールで読み込んでください**。このナレッジが現在の実行に反映されます。

### 2. タスクの分析とロールの選択

ユーザーのタスクに基づき、必要なロールを決めます。利用可能なロールは `.claude/agents/` で定義されています。

**必ず devils-advocate を含めてください** — このロールは定義で `"required": true` です。

上記「利用可能なロール」のよく使う組み合わせを参考にするか、タスク要件に応じてカスタムの組み合わせを選んでください。

利用可能なカスタムエージェントは次のコマンドで一覧できます：

```bash
ls .claude/agents/*.md | xargs -n1 basename -s .md
```

タスクが曖昧な場合は AskUserQuestion でユーザーに選択したロールの確認を求めてください。

### 3. チームの作成

TeamCreate でチームを立ち上げます：

```
{
  "team_name": "task-[brief-description]",
  "description": "[Brief description of the task and objectives]",
  "agent_type": "team-lead"
}
```

### 4. タスクの分解

主要な作業項目ごとに TaskCreate でタスクを作成します：

```
{
  "subject": "[Imperative description]",
  "description": "[Detailed requirements and acceptance criteria]",
  "activeForm": "[Present continuous form for spinner]"
}
```

### 5. チームメイトの起動

選択したロールごとに、Task ツールでカスタムサブエージェントタイプのエージェントを起動します。

`.claude/agents/` のロール定義は Claude Code により自動読み込みされます。ロール ID をそのまま `subagent_type` に指定できます。

**例: architect エージェントの起動**

```json
{
  "subagent_type": "architect",
  "description": "Architect for [task-name]",
  "prompt": "Current task context:
[Task details and requirements]

Team information:
- Team name: task-[brief-description]
- Your role: architect
- Team config: ~/.claude/teams/task-[name]/config.json

Team knowledge from previous sessions:
[Include relevant knowledge if loaded]

Team coordination instructions:
1. Read the team config to see other team members
2. Check TaskList to see available tasks
3. Claim tasks relevant to your role using TaskUpdate
4. Work on your assigned tasks
5. Coordinate with other team members using SendMessage when needed
6. Mark tasks as completed when done
7. Share insights and learnings with team lead",
  "team_name": "task-[brief-description]",
  "name": "architect"
}
```

**注意事項：**

- `.claude/agents/[role-id].md` のロール定義がベースのプロンプトと指示を提供します
- `prompt` パラメータでタスク固有の文脈とチーム連携の指示を追加します
- ロール ID（拡張子なしのファイル名）を `subagent_type` と `name` の両方に使います
- プロンプトには必ずチームの文脈と連携指示を含めてください
- devils-advocate ロールは定義に批判的レビューの指示が既に含まれています

### 6. チーム実行の調整

チームリードとして：
1. チームメンバーのメッセージを監視する（自動で届きます）
2. TaskUpdate でアイドルなメンバーにタスクを割り当てる
3. メンバー間のコミュニケーションを促進する
4. 対立やブロッカーを解消する
5. devils-advocate に作業のレビューを継続してもらう
6. TaskList で進捗を追う

### 7. 学習の記録

タスク完了後、**チームをシャットダウンする前に**、チームナレッジを作成または更新します：

```bash
KNOWLEDGE_DIR="skills/agent-team/team-knowledge"
KNOWLEDGE_FILE="${KNOWLEDGE_DIR}/accumulated-knowledge.md"

# Ensure directory exists
mkdir -p "$KNOWLEDGE_DIR"

# Append new learnings
cat >> "$KNOWLEDGE_FILE" << 'EOF'

## Session: [Date/Time] - [Task Description]

### What Worked Well
- [Key success factors]
- [Effective approaches]
- [Good decisions]

### What Could Be Improved
- [Issues encountered]
- [Better alternatives identified]
- [Lessons learned]

### Key Insights
- [Technical insights]
- [Process improvements]
- [Architectural learnings]

### Devil's Advocate Highlights
- [Critical questions that improved outcomes]
- [Problems identified and addressed]
- [Alternative approaches considered]

---
EOF
```

**重要**: ナレッジファイルへの追記は、bash のリダイレクトではなく Write または Edit ツールを使ってください。

### 8. チームのシャットダウン

全タスクが完了し学習が記録されたら：

1. SendMessage で全チームメンバーにシャットダウン要求を送ります：
```
{
  "type": "shutdown_request",
  "recipient": "[agent-name]",
  "content": "Task complete. Thank you for your contributions."
}
```

2. シャットダウン確認を待つ

3. TeamDelete でチームリソースをクリーンアップする

### 9. サマリーの提示

ユーザーに以下を伝えます：
- 完了した作業の要約
- 主な決定事項
- devils-advocate が特定・解消した問題
- 今後のセッション用に記録した学習内容

## チームナレッジの管理

### ナレッジファイルの構造

`skills/agent-team/team-knowledge/accumulated-knowledge.md` は、セッションをまたいだ学習を次の形式で蓄積します：

```markdown
# Team Knowledge Repository

This file contains accumulated learnings from agent team executions.

## Session: [Date] - [Task]
[Learnings from that session]

## Session: [Date] - [Task]
[Learnings from next session]
```

### Git からの除外

team-knowledge ディレクトリは git から自動的に除外されます（下記 .gitignore を参照）。

## 注意事項

- **devils-advocate はすべてのタスクで必須**です — 品質を保つため
- 各セッション開始時に既存のチームナレッジを読み込む
- チームをシャットダウンする前に学習を記録する
- チームナレッジは時間とともに蓄積され、チームを賢くする
- チームメイトはターン間でアイドルになる — 正常な動作です
- SendMessage でチームメイトと連絡する
- シャットダウンを依頼する前に、必ずチームメイトの作業完了を待つ
- チームリード（あなた）は調整役であり、すべての作業を担うわけではない

## 実行フローの例

```
User: "Implement user authentication with JWT"

1. チームナレッジの読み込み → 過去の認証関連の学習を読む
2. ロール選択 → architect, backend, security, tester, devils-advocate
3. チーム作成 → "task-auth-jwt"
4. タスク作成:
   - 認証アーキテクチャの設計
   - JWT 生成と検証の実装
   - セキュリティミドルウェアの追加
   - 認証テストの作成
   - セキュリティ脆弱性のレビュー
5. チームメイト起動（各ロールで 5 エージェント）
6. 実行の調整:
   - アーキテクトがアプローチを設計
   - 実装者がコードを記述
   - セキュリティが脆弱性をレビュー
   - テスターがテストカバレッジを追加
   - Devils-advocate が決定に異議を唱え問題を特定
7. 学習の記録:
   - 発見した JWT ベストプラクティス
   - 有効だったセキュリティパターン
   - devils-advocate が特定したエッジケース
8. チームのシャットダウン
9. ユーザーにサマリーを提示
```

## トラブルシューティング

- **チームメイトが応答しない**: 未完了タスクでブロックされていないか確認する
- **Devils-advocate が消極的**: 批判的レビューを依頼する直接メッセージを送る
- **タスクの競合**: SendMessage でチームメイト間の議論を促進する
- **ナレッジファイルがない**: 新規作成する — 初回セッションは常に既存ナレッジなしで開始する
