# メモ

- プロンプト設計

[Clineプロンプトガイド](https://docs.cline.bot/improving-your-prompting-skills/prompting)

# AIツールの整理

## モデル

| モデル名 | 提供元    | 参照先                                                            | 備考                                                                             |
| -------- | --------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| GPT      | OpenAI    | <https://platform.openai.com/docs/models>                         |                                                                                  |
| Claude   | Anthropic | <https://docs.anthropic.com/ja/docs/about-claude/models/overview> |                                                                                  |
| Gemini   | Google    | <https://ai.google.dev/gemini-api/docs/models?hl=ja>              | APIの無料枠がある（[参照](https://ai.google.dev/gemini-api/docs/pricing?hl=ja)） |
| Llama    | Meta      | <https://www.llama.com/>                                          |                                                                                  |

## ツール

### チャットボット

| ツール名   | URL                             | 備考・メモ                                | 感想                                                                                   |
| ---------- | ------------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------- |
| ChatGPT    | <https://chatgpt.com>           | Deep Research、Canvas、GPTs、カスタム指示 | カスタム指示の影響か人間味のある回答を出力してくれるため、親しみやすく使用頻度が高い。 |
| Claude     | <https://claude.ai>             |                                           |                                                                                        |
| Gemini     | <https://gemini.google.com>     | Deep Research、カスタムGem、Canvas        |                                                                                        |
| Copilot    | <https://copilot.microsoft.com> | Microsoft開発                             |                                                                                        |
| Perplexity | <https://www.perplexity.ai/>    | AI検索エンジン                            |                                                                                        |

### AIアシスタント/エージェント

| ツール名               | 参照先                                                                                                        | 概要                                                                        | 補足情報            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------- |
| GitHub Copilot         | <https://github.com/features/copilot>                                                                         | ツール、VSCode拡張機能                                                      |                     |
| Devin 2.0              | <https://devin.ai/>                                                                                           | SWEエージェント                                                             |                     |
| Roo Code               | <https://marketplace.visualstudio.com/items?itemName=RooVeterinaryInc.roo-cline>                              | VSCode拡張機能                                                              |                     |
| Cursor                 | <https://www.cursor.com/ja>                                                                                   | エディタ                                                                    |                     |
| OpenAI Codex CLI       | <https://help.openai.com/en/articles/11096431-openai-codex-cli-getting-started>                               | CLI/エージェント                                                            |                     |
| Claude CLI             | <https://docs.anthropic.com/ja/docs/claude-code/cli-usage>                                                    | CLI/エージェント                                                            |                     |
| Amazon Q Developer CLI | <https://aws.amazon.com/jp/blogs/news/introducing-the-enhanced-command-line-interface-in-amazon-q-developer/> | CLI/エージェント                                                            | 無料枠あり                    |
| SWE-Agent              | <https://swe-agent.com/latest/>                                                                               | SWEエージェント/GitHubリポジトリの問題（Issue）解決を自動化するエージェント | OSSで無料で利用可能 |
| Gemini Code Assist     | <https://marketplace.visualstudio.com/items?itemName=Google.geminicodeassist>                                 | VSCode拡張機能/アシストのみ                                                 |                     |
| Windsurf               | <https://windsurf.com/editor>                                                                                 | エディタ                                                                    |                     |
| Cline                  | <https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev>                                  | VSCode拡張機能                                                              |                     |
| Windsurf Plugin        | <https://marketplace.visualstudio.com/items?itemName=Codeium.codeium>                                         | VSCode拡張機能                                                              |                     |
| Amazon Q               | <https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.amazon-q-vscode>                       | VSCode拡張機能/アシストのみ                                                 |                     |

### コードレビュー

プルリクエストで自動的にコードレビューを実施する

| ツール名                      | URL                                                                                             | 補足情報                                                                    |
| ----------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| GitHub Copilot                | <https://docs.github.com/ja/copilot/using-github-copilot/code-review/using-copilot-code-review> | Visual Studio Code内のレビューは無料だが、GitHub上でのレビューはPremium機能 |
| Gemini Code Assist for GitHub | <https://developers.google.com/gemini-code-assist/docs/review-github-code?hl=ja>                | 無料                                                                        |
| CodeRabbit                    | <https://www.coderabbit.ai/ja>                                                                  | 無料プランあり、APIキー（OpenAI）は別途必要                                 |

### デザイン

| ツール名     | URL                                                   | 概要                                                  |
| ------------ | ----------------------------------------------------- | ----------------------------------------------------- |
| v0 by Vercel | <https://v0.dev/>                                     | Reactベース＆Tailwind CSS対応のUIデザインとコード生成 |
| Figma AI     | <https://www.figma.com/ja-jp/ai/>                     | Figmaによるデザイン作成をAIによって自動化できる機能   |
| Canva        | <https://www.canva.com/ja_jp/features/generative-ai/> | グラフィックデザインツールCanvaに含まれる生成AI機能   |

### その他のツール

| ツール名         | URL                           | 概要                                                           | 備考・補足情報 |
| ---------------- | ----------------------------- | -------------------------------------------------------------- | -------------- |
| Bolt.new         | <https://bolt.new/>           | テキストのみでフルスタックアプリケーションを開発できるAIツール |                |
| Google AI Studio | <https://aistudio.google.com> | Googleが開発者に提供しているAI開発プラットフォーム             | APIキーの発行  |

## MCP（Multi-Context Platform）サーバー

| ツール     | 用途                         |
| ---------- | ---------------------------- |
| GitHub     | ソースコードのバージョン管理 |
| Figma      | UI/UX設計                    |
| Playwright | E2Eテストの自動化            |
| PostgreSQL | データベース                 |
| Perplexity | リサーチ・検索支援           |
| Notion     | ドキュメント・ナレッジ管理   |

## 用語

| 用語                                 | 内容                                                                                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| AI Ready                             | AIが使いやすい設計・構造（責務分離、要件明確化、ドメイン言語の整理）を指す思想。                                                             |
| Vibe Coding                          | AIとの即興的・共創的なコーディングを重視する開発体験の概念。                                                                                 |
| Agent2Agent (A2A)                    | 複数AIエージェントが連携するためのプロトコル設計思想。LangGraphなどと接続。                                                                  |
| LLM Orchestration                    | 複数のLLMやツールを組み合わせて、複雑なワークフローや推論チェーンを構築する技術。                                                            |
| Prompt Engineering                   | AIモデルから望ましい出力を得るために、入力プロンプトを設計・最適化する技術。                                                                 |
| RAG (Retrieval-Augmented Generation) | 外部の知識ベースから情報を検索し、それを元にAIが回答を生成する手法。幻覚（Hallucination）を低減する。                                        |
| Fine-tuning                          | 既存のAIモデルを特定のデータセットで再学習させ、特定のタスクやドメインに特化させる手法。                                                     |
| Hallucination                        | AIが事実に基づかない、もっともらしいが誤った情報を生成すること。                                                                             |
| プロンプト                           | AIモデルへの指示や質問。AIの出力品質を左右する重要な要素。                                                                                   |
| トークン                             | AIがテキストを処理する際の最小単位。単語や文字、記号などがトークンとして扱われる。コンテキスト長の単位としても使われる。                     |
| コンテキスト長                       | AIモデルが一度に処理できる情報の量（トークン数）。これが長いほど、より多くの情報を参照して推論できる。                                       |
| ファインチューニング                 | 汎用モデルを特定のデータで再学習させ、特定のタスクやドメインに最適化すること。                                                               |
| MLOps                                | 機械学習 (Machine Learning) と運用 (Operations) を組み合わせた造語。機械学習モデルの開発から運用までのライフサイクルを管理するプラクティス。 |
| SWE Agents                           | AIを活用してソフトウェア開発における種々のタスクを自律的に遂行するエージェント（ソフトウェア的代理人）                                       |

## その他

| 項目名                                  | 概要                                                                                                                                             | 備考                                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Github Copilot Workspace                | 自然言語で記載した Issue を元に、仕様の策定から実装、ビルド、デバッグなど、その後の工程を Copilot が自動的に実行してくれる開発者向けの AI ツール | [2024/04〜テクニカルプレビュー](https://github.blog/jp/2024-04-30-github-copilot-workspace/) |
| [Dify](https://dify.ai/jp)              | ノーコードながら高度なAI/ML機能を駆使したAIエージェントの開発ができる                                                                            |                                                                                              |
| Amazon Bedrock                          | さまざまな生成AIの基盤モデルをAPI経由で利用できるサービス                                                                                        |                                                                                              |
| LangChain                               | LLMを用いたアプリケーション開発を効率的に行うためのライブラリ                                                                                    |                                                                                              |
| LangGraph                               | LangChainのツール群に含まれる一つで、各LLMエージェントのステップなどをグラフ化して状態管理を行うためのツール                                     |                                                                                              |
| Langfuse                                | LLMエンジニアリングプラットフォーム                                                                                                              |                                                                                              |
| GPT-Engineer                            | Chat GPTを介して自然言語によって簡単にアプリを開発できる無料のオープンソースAIサービス                                                           |                                                                                              |
| [BLACKBOX.AI](https://www.blackbox.ai/) | コーディングやデバッグなどプログラマの作業を補助するツール                                                                                       |                                                                                              |
| DeepSeek                                | 中国のDeepSeek AIによって開発された大規模言語モデル（LLM）                                                                                       |                                                                                              |
| CodePlan | リポジトリレベルのコーディング作業を解決するフレームワーク。2023年以降話題がない。 |

## 参考

| タイトル                                                                                        | 備考                   |
| ----------------------------------------------------------------------------------------------- | ---------------------- |
| [GitHub Copilot を完全に使いこなす会](https://zenn.dev/microsoft/articles/github_copilot_intro) | GitHub Copilotの使い方 |
|                                                                                                 |                        |
