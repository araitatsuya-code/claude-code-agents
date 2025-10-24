# Claude Code カスタムエージェント集

Claude Codeの開発ワークフローを強化するカスタムエージェントのコレクションです。

## 利用可能なエージェント

### 開発・アーキテクチャ

- **fullstack-design-architect** - フルスタックアプリケーションの新機能実装や既存機能の修正に関する詳細な設計書を作成
- **research-first-developer** - 実装前に必ずリサーチを行い、推測に頼らない開発を実現
- **serena-code-navigator** - Serena MCPを活用したセマンティックコード検索・理解・編集

### コード品質・レビュー

- **fact-check-reviewer** - 最新のWebソースを参照してコードレビューを実施
- **smart-searcher** - 開発に関する質問に対する効率的なWeb検索戦略

### プルリクエスト・変更管理

- **pr-creator** - 'feature_<issue_number>' 命名規則に従ったfeatureブランチからGitHub Pull Requestを作成
- **change-explainer-jp** - コード変更、git diff、修正内容を日本語で分かりやすく説明

### テスト

- **regression-test-creator** - 包括的なリグレッションテストを作成
- **regression-test-runner** - リグレッションテストを実行して結果をレポート
- **picking-report-tester** - ピッキングレポート機能専用のテスター

## インストール方法

### オプション1: .claude/agentsディレクトリにクローン

```bash
# リポジトリをクローン
git clone https://github.com/YOUR_USERNAME/claude-code-agents.git

# プロジェクトの.claudeディレクトリにエージェントをコピー
mkdir -p .claude/agents
cp claude-code-agents/agents/* .claude/agents/
```

### オプション2: 個別のエージェントをダウンロード

`agents/` ディレクトリから必要なエージェントファイルを個別にダウンロードして、プロジェクトの `.claude/agents/` ディレクトリに配置します。

### オプション3: シンボリックリンク（複数プロジェクト間で共有する場合）

```bash
# 中央の場所にリポジトリをクローン
git clone https://github.com/YOUR_USERNAME/claude-code-agents.git ~/claude-code-agents

# プロジェクトにシンボリックリンクを作成
ln -s ~/claude-code-agents/agents .claude/agents
```

## 使い方

インストール後、これらのエージェントはClaude Codeで自動的に利用可能になります。タスクに応じてTaskツールを通じて呼び出されます。

例：
- PRを作成する必要がある場合、Claude Codeは `pr-creator` エージェントを使用します
- 詳細な設計ドキュメントが必要な場合、`fullstack-design-architect` エージェントが使用されます
- 日本語での変更説明が必要な場合、`change-explainer-jp` エージェントが呼び出されます

## コントリビュート

改善や新しいエージェント定義のプルリクエストを歓迎します。

## ライセンス

MIT License - これらのエージェントを自由に使用・修正してください。
