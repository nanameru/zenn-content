---
title: "Claude Codeで日本語コミットメッセージを確実にさせる方法"
emoji: "🤖"
type: "tech"
topics: ["claudecode", "git", "commitlint", "husky", "ai"]
published: true
---

## はじめに

Claude Code（Anthropic公式のCLIツール）は、コードの生成からコミットまで自動で行ってくれる強力なAIエージェントです。しかし、デフォルトでは英語のコミットメッセージを生成することが多く、日本語チームで運用する場合に困ることがあります。

この記事では、**Husky + Commitlint + カスタムルール**を使って、Claude Codeが必ず日本語でコミットメッセージを書くようにする方法を紹介します。

## 完成イメージ

設定後は、以下のように動作します。

```bash
# ❌ 英語のみ → 拒否される
git commit -m "feat: add dark mode support"
# → エラー: コミットメッセージは日本語で記述してください

# ✅ 日本語 → 通る
git commit -m "feat: ダークモード対応を追加"
```

Claude Codeも同じルールに従うため、自動的に日本語でコミットメッセージを生成するようになります。

## 仕組みの全体像

```
git commit
  ↓
Husky (commit-msg フック)
  ↓
Commitlint
  ├── @commitlint/config-conventional（型チェック: feat, fix 等）
  └── japanese-subject（カスタムルール: 日本語必須チェック）
  ↓
通過 → コミット成功 / 失敗 → コミット拒否
```

Claude Codeはgitフックを尊重するため、commitlintが拒否すると**自動的に日本語でリトライ**してくれます。

## セットアップ

### 1. パッケージのインストール

```bash
# npm の場合
npm install -D husky @commitlint/cli @commitlint/config-conventional

# pnpm の場合
pnpm add -D husky @commitlint/cli @commitlint/config-conventional
```

### 2. Huskyの初期化

```bash
npx husky init
```

### 3. commit-msg フックの作成

`.husky/commit-msg` ファイルを作成します。

```bash
echo 'npx --no -- commitlint --edit $1' > .husky/commit-msg
```

### 4. Commitlint設定ファイルの作成

プロジェクトルートに `commitlint.config.cjs` を作成します。

```js:commitlint.config.cjs
module.exports = {
  extends: ["@commitlint/config-conventional"],
  plugins: [
    {
      rules: {
        "japanese-subject": (parsed, when) => {
          const { subject } = parsed;
          if (!subject) {
            return [false, "subject is empty"];
          }
          // 日本語文字（ひらがな、カタカナ、漢字）を含むかチェック
          const hasJapanese =
            /[\u3040-\u309F\u30A0-\u30FF\u4E00-\u9FAF]/.test(subject);
          const result = hasJapanese;
          const pass = when === "never" ? !result : result;
          if (!pass) {
            return [
              false,
              "コミットメッセージは日本語で記述してください（例: feat: 新機能を追加）",
            ];
          }
          return [true];
        },
      },
    },
  ],
  rules: {
    // 日本語チェック（error レベル）
    "japanese-subject": [2, "always"],
    // subjectの大文字小文字チェックを無効化（日本語には不要）
    "subject-case": [0],
    // ヘッダー・本文の長さ制限を緩和（日本語は文字数が少なくても情報量が多い）
    "header-max-length": [0],
    "body-max-line-length": [0],
    // subjectが空でないこと
    "subject-empty": [2, "never"],
    // 許可するコミットタイプ
    "type-enum": [
      2,
      "always",
      [
        "feat",     // 新機能
        "fix",      // バグ修正
        "docs",     // ドキュメント
        "style",    // フォーマット
        "refactor", // リファクタリング
        "perf",     // パフォーマンス改善
        "test",     // テスト
        "chore",    // その他
        "build",    // ビルド
        "ci",       // CI
        "revert",   // リバート
      ],
    ],
  },
};
```

### 5. 動作確認

```bash
# テスト: 英語のみ → 拒否されるはず
echo "feat: add new feature" | npx commitlint
# → ✖ コミットメッセージは日本語で記述してください

# テスト: 日本語 → 通るはず
echo "feat: 新機能を追加" | npx commitlint
# → (エラーなし)
```

## カスタムルールの解説

核心部分はこの正規表現です。

```js
const hasJapanese = /[\u3040-\u309F\u30A0-\u30FF\u4E00-\u9FAF]/.test(subject);
```

| Unicodeレンジ | 対象 | 例 |
|---|---|---|
| `\u3040-\u309F` | ひらがな | あ、い、う |
| `\u30A0-\u30FF` | カタカナ | ア、イ、ウ |
| `\u4E00-\u9FAF` | CJK統合漢字 | 新、機、能 |

**1文字でも**日本語が含まれていればOKなので、以下のような混在スタイルも許容されます。

```bash
# ✅ すべて通る
"feat: ダークモード対応を追加"
"fix: APIエンドポイントのバグを修正"
"refactor: useEffect依存配列を修正"
```

## CLAUDE.md での補強（推奨）

gitフックだけでも動作しますが、`CLAUDE.md` に明示的に書いておくと、Claude Codeが最初から日本語でコミットメッセージを生成してくれるため、リトライが不要になります。

```md:CLAUDE.md
## コミット規約

このプロジェクトは**Conventional Commits**（日本語版）を採用。
英語のコミットメッセージは commitlint により自動的に拒否される。

### 形式

\```
<type>: <日本語の説明>

[optional body]
\```

### 例

\```bash
git commit -m "feat: PDF→PPTX変換機能を追加"
git commit -m "fix: 画像アップロードエラーを修正"
git commit -m "docs: セットアップ手順を更新"
\```
```

:::message
`CLAUDE.md` はプロジェクトルートに置くと、Claude Codeが自動的に読み込みます。チームで共有するなら git にコミットし、個人設定なら `~/.claude/CLAUDE.md` に置きます。
:::

## なぜこの方法が効くのか

Claude Codeはgitの操作を行う際、以下の流れで動作します。

1. コード変更を完了
2. `git add` でステージング
3. `git commit -m "メッセージ"` を実行
4. **pre-commit / commit-msg フックが実行される**
5. フックが失敗した場合、Claude Codeはエラーメッセージを読み取り**自動修正**する

つまり、commitlintが「日本語で書いてください」というエラーを返すと、Claude Codeはそれを理解して日本語のコミットメッセージで再試行します。

`CLAUDE.md` との合わせ技により、**最初から日本語で書く + 万が一英語で書いてもフックで拒否**という二重の安全策になります。

## pre-commit フックとの併用

コミットメッセージの言語だけでなく、コードの品質チェックも同時に行うのがおすすめです。

```bash:.husky/pre-commit
# Biome でコードの lint + format を自動修正
npx @biomejs/biome check --write --staged --no-errors-on-unmatched --files-ignore-unknown=true || true
```

この設定なら、Claude Codeがコミットするたびに自動的にコードがフォーマットされます。

## まとめ

| 要素 | 役割 |
|---|---|
| **Husky** | gitフックを管理。commit時に自動でcommitlintを実行 |
| **Commitlint** | コミットメッセージの形式をチェック |
| **japanese-subject ルール** | 日本語の文字（ひらがな・カタカナ・漢字）の存在を検証 |
| **CLAUDE.md** | Claude Codeに最初から日本語で書くよう指示 |

この4つを組み合わせることで、Claude Codeが**確実に日本語でコミットメッセージを生成**するようになります。セットアップは5分程度で完了するので、日本語チームでClaude Codeを活用している方はぜひ試してみてください。
