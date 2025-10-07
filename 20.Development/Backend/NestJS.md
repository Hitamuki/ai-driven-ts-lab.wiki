## NestJS

### 特徴

- TypeScriptファースト
  - TypeScriptによる型安全なコーディングが可能で、開発中のエラーを早期に検知できるため、プロダクトの信頼性が向上
- モジュールシステム
  - アプリケーションを機能ごとに分割するモジュール設計が採用されており、責務が明確になる。これにより、各機能の開発やテストが効率的に行える。
- 依存性注入（DI）
  - DIコンテナにより、コンポーネント間の依存関係が明示的に管理され、テスト容易性や保守性が向上
- 豊富な拡張機能
  - DTOやControllerといったプレゼンテーション層の実装が容易なほか、GraphQL、WebSocket、Microservicesといった多様な拡張機能が用意され、幅広いユースケースに対応できる

## アーキテクチャ

- モノレポ × DDD × CQRSを意識したい

## ToDo

- ディレクトリ構成
- モジュール構成
- 認証処理

## 参照

| リンク | 備考 |
| - | - |
| [TypeORM vs Sequelize vs Prisma](https://tsurutan.me/articles/type-orm-vs-sequelize-vs-prisma) |  |
| [NestJSと戦術的DDDのいいとこどりをしてバックエンドTypescriptの設計をした話](https://zenn.dev/ficilcom/articles/typescript-ddd-nest-backend) |  |
|  |  |
|  |  |