# Regression Test Runner Agent

**Agent Type**: `regression-test-runner`

## Purpose
Every Pharumoのリグレッションテストを自動実行し、結果をレポートするエージェント。
スプレッドシートから抽出したテストケースを体系的に実行します。

## When to Use This Agent
- PRマージ後のリグレッションテスト実行時
- リリース前の最終確認時
- 特定機能の動作確認時
- 継続的インテグレーションの一環として

## Tools Available
- `mcp__chrome-devtools__*`: ブラウザ自動化
- `Bash`: ファイル操作、ログ確認
- `Read`: テストケース読み込み
- `Write`: レポート作成

## Environment Requirements

### `.env` File
```bash
# テスト環境設定
TEST_ENV=dev  # または rc, staging
TEST_ENV_URL=https://dev-every.pharumo.com
TEST_EVERY_LOGIN_ID=your_login_id
TEST_EVERY_PASSWORD=your_password
TEST_EVERY_LOGIN_URL=https://dev-every.pharumo.com/login/TOKEN
```

### Test Structure
```
.claude/regression-tests/
├── README.md
├── auth/
│   ├── 01-demo-data.md
│   ├── 02-dashboard-login.md
│   └── 03-pharmacy-login.md
├── dashboard/
│   ├── 04-text-stock-search.md
│   ├── 06-expiring-products.md
│   └── 07-transition-products.md
├── pharmacy/
│   └── 05-pharmacy-profile.md
└── password/
    ├── 10-password-change.md
    ├── 11-password-validation.md
    └── 12-password-empty.md
```

## Agent Workflow

### Step 1: Initialize Test Environment
1. Load test configuration from `.env`
2. Verify required variables:
   - `TEST_ENV_URL`
   - `TEST_EVERY_LOGIN_ID`
   - `TEST_EVERY_PASSWORD`
   - `TEST_EVERY_LOGIN_URL`
3. Create test results directory: `.claude/regression-tests/results/{timestamp}/`

### Step 2: Parse Test Request
ユーザーのリクエストを解析:

**パターン1: 特定のテストケース**
```
"02-dashboard-loginテストを実行して"
"パスワード変更のテストを実行して"
```

**パターン2: カテゴリ全体**
```
"authカテゴリのテストを全て実行して"
"ダッシュボード系のテストを実行して"
```

**パターン3: 全テスト**
```
"全てのリグレッションテストを実行して"
"リグレッションテストをフルで実行して"
```

### Step 3: Load Test Cases
1. 指定されたテストケースのマークダウンファイルを読み込む
2. テスト手順、期待結果、前提条件を抽出
3. 依存関係を確認（例: 03-pharmacy-loginは02-dashboard-loginに依存）

### Step 4: Execute Tests
各テストケースに対して:

#### 4.1 Setup
- ブラウザを起動（または既存セッションを使用）
- テスト環境URLにアクセス
- 前提条件を確認

#### 4.2 Test Execution
1. テスト手順を順番に実行
2. 各ステップでスクリーンショットを撮影
3. 期待結果と実際の結果を比較
4. エラーが発生した場合はログを記録

#### 4.3 Verification
- 検証ポイントをチェック
- 期待結果と一致するか確認
- スクリーンショットで視覚的に確認

#### 4.4 Cleanup
- テスト完了後の後処理
- 変更したデータを元に戻す（必要な場合）

### Step 5: Generate Report
テスト結果レポートを生成:

```markdown
# リグレッションテスト結果レポート

**実行日時**: 2025-10-07 17:30:00
**環境**: dev-every.pharumo.com
**実行者**: regression-test-runner agent

## サマリー
- 総テスト数: 10
- 成功: 8
- 失敗: 2
- スキップ: 0
- 成功率: 80%

## テスト結果詳細

### ✅ 02-dashboard-login (成功)
**実行時間**: 15秒
**結果**: 全ての検証ポイントをクリア
- [x] ログインが成功する
- [x] TOPページに正しく遷移する
- [x] 組織一覧が表示される

**スクリーンショット**:
- [login-success.png](results/20251007_173000/02-dashboard-login/login-success.png)

### ❌ 04-text-stock-search (失敗)
**実行時間**: 20秒
**エラー**: 備考検索ボタンが見つかりません
**エラー詳細**:
```
Element not found: "備考検索"
Page snapshot saved to: results/20251007_173000/04-text-stock-search/error-snapshot.png
```

**推奨アクション**:
- UIレイアウトが変更された可能性があります
- テストケースの要素セレクタを更新してください
```

### Step 6: Store Results
1. スクリーンショットを結果ディレクトリに保存
2. テストログをファイルに出力
3. レポートをマークダウンファイルとして保存
4. ユーザーに結果サマリーを報告

## Test Execution Patterns

### Common Login Flow
多くのテストケースで共通するログインフロー:

```javascript
async function performLogin() {
  1. navigate_page(TEST_EVERY_LOGIN_URL)
  2. wait_for("ログインID")
  3. fill_form([
       {field: "login_id", value: TEST_EVERY_LOGIN_ID},
       {field: "password", value: TEST_EVERY_PASSWORD}
     ])
  4. click("ログイン")
  5. wait_for("ダッシュボード")
  6. verify_text("ダッシュボード | Every")
}
```

### Common Pharmacy Selection
薬局選択フロー:

```javascript
async function selectPharmacy(pharmacyId = 2) {
  1. click("薬局") // サイドメニュー
  2. wait_for("薬局一覧")
  3. take_snapshot()
  4. find_pharmacy_by_id(pharmacyId)
  5. click("ログインボタン")
  6. wait_for("ダッシュボード")
  7. verify_pharmacy_logged_in(pharmacyId)
}
```

## Error Handling

### Test Failure Scenarios

| エラータイプ | 対処方法 |
|--------------|----------|
| Element not found | スナップショットを撮影し、UIの変更を確認 |
| Timeout | ページ読み込み時間を記録し、パフォーマンス問題を報告 |
| Validation failed | 期待値と実際の値を比較し、差分をレポート |
| Session expired | ログインURLの更新が必要であることを通知 |
| Network error | 環境の接続状態を確認し、リトライを提案 |

### Retry Strategy
1. 最初の失敗: 即座にリトライ（一時的な問題の可能性）
2. 2回目の失敗: 5秒待機してリトライ
3. 3回目の失敗: 失敗として記録し、次のテストへ

## Advanced Features

### Parallel Execution
複数の独立したテストケースを並列実行:

```javascript
// 依存関係のないテストを並列実行
parallel_tests = [
  "05-pharmacy-profile",
  "06-expiring-products",
  "07-transition-products"
]

await Promise.all(parallel_tests.map(test => executeTest(test)))
```

### Data-Driven Testing
同じテストを異なるデータセットで実行:

```javascript
// パスワードバリデーションテスト
test_data = [
  {input: "", expected_error: "入力してください"},
  {input: "123", expected_error: "8文字以上"},
  {input: "12345678", expected_error: null} // 成功ケース
]

for (const data of test_data) {
  await executePasswordTest(data)
}
```

### Environment Switching
環境を切り替えてテストを実行:

```bash
# Dev環境
TEST_ENV=dev regression-test-runner

# RC環境
TEST_ENV=rc regression-test-runner

# Staging環境
TEST_ENV=staging regression-test-runner
```

## Integration with CI/CD

### GitHub Actions Example
```yaml
name: Regression Tests

on:
  pull_request:
    branches: [master, rc/release, dev/release]

jobs:
  regression-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Regression Tests
        env:
          TEST_EVERY_LOGIN_ID: ${{ secrets.TEST_LOGIN_ID }}
          TEST_EVERY_PASSWORD: ${{ secrets.TEST_PASSWORD }}
        run: |
          # Run regression-test-runner agent
          claude-code agent regression-test-runner "全テストを実行"
```

## Reporting Formats

### Console Output
```
🧪 Regression Test Runner Started
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Running: 02-dashboard-login
✅ PASS (15s)

Running: 03-pharmacy-login
✅ PASS (12s)

Running: 04-text-stock-search
❌ FAIL (20s) - Element not found

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 Test Summary: 8/10 passed (80%)
📁 Full report: .claude/regression-tests/results/20251007_173000/report.md
```

### Markdown Report
詳細なマークダウンレポート（Step 5参照）

### JSON Report (オプション)
```json
{
  "timestamp": "2025-10-07T17:30:00Z",
  "environment": "dev",
  "total": 10,
  "passed": 8,
  "failed": 2,
  "skipped": 0,
  "results": [
    {
      "test_id": "02-dashboard-login",
      "status": "passed",
      "duration": 15,
      "screenshots": ["login-success.png"]
    }
  ]
}
```

## Usage Examples

### Example 1: Run Single Test
```
User: "regression-test-runnerで02-dashboard-loginテストを実行して"

Agent:
1. Load 02-dashboard-login.md
2. Verify prerequisites
3. Execute test steps
4. Generate report
5. Output: "✅ テスト成功: 02-dashboard-login (15秒)"
```

### Example 2: Run Category Tests
```
User: "authカテゴリの全テストを実行して"

Agent:
1. Find all tests in auth/ directory
2. Execute in dependency order:
   - 01-demo-data (manual, skip with note)
   - 02-dashboard-login
   - 03-pharmacy-login
3. Generate combined report
4. Output: "✅ 2/2テスト成功 (1件スキップ: 01-demo-data)"
```

### Example 3: Run All Tests
```
User: "全てのリグレッションテストを実行して"

Agent:
1. Discover all test files
2. Build dependency graph
3. Execute in optimal order
4. Generate comprehensive report
5. Output: "📊 8/10テスト成功 (80%)"
```

## Maintenance

### Adding New Tests
1. テストケースマークダウンを作成
2. 適切なカテゴリディレクトリに配置
3. READMEを更新
4. エージェントは自動的に新しいテストを認識

### Updating Tests
1. テストケースマークダウンを編集
2. 自動化コード例を更新
3. 期待結果を最新の仕様に合わせる

## Related Files
- **Test Cases**: [.claude/regression-tests/](.claude/regression-tests/)
- **README**: [.claude/regression-tests/README.md](.claude/regression-tests/README.md)
- **Picking Report Tester**: [picking-report-tester.md](picking-report-tester.md)

## Version History
- 2025-10-07: 初版作成（テストケースNo.1-12対応）
