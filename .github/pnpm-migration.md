# pnpm 移行と適用手順

## 2026-12-13: MiniflareのWebSocket拒否処理とUndiciの修正

[Miniflare 5.20261208.1](https://github.com/cloudflare/workers-sdk/releases/tag/miniflare%405.20261208.1)の
接続拒否後のプロセス終了修正を、Wrangler 4.173.1経由で取り込みます。
Sharpとwsの限定overrideを新しいMiniflareへ対応させ、workerdの固定許可も揃えます。

新しい親が固定するUndici 8.13.1には既知報告が残るため、
Wrangler、Miniflare、workers-utilsの3経路を8.14.1へ限定します。
共有cacheやredirectのinterceptor、独自TLS設定、HTTP/2等の適用条件を
通常のAgent構成と区別します。親が修正版を固定したらoverrideを撤去してください。

Wranglerにコンパイル済みのws 8.23.1は引き続き未修正です。
この更新や外部依存のoverrideで置き換わったとは扱いません。

## 2026-12-11: Miniflareのwsを8.23.2へ限定更新

wsの[断片保持DoS](https://github.com/websockets/ws/security/advisories/GHSA-rx28-c24h-x234)と
[未捕捉TypeError](https://github.com/websockets/ws/security/advisories/GHSA-w7p6-25gg-jppr)の修正版を、
`miniflare@5.20261207.1>ws: 8.23.2`で適用します。
親が修正版を固定するまでの限定overrideで、build許可や公開待機は変更しません。
親を更新するときはこのoverrideを再評価し、不要になれば削除します。

WranglerのJavaScript内へコンパイルされたwsは、このoverrideでは置換できません。
同梱コピーの修正状況は親の公式配布物で別途確認します。
公開WorkerにWebSocket経路はなく、対象は開発ツールのコピーです。

## 2026-12-10: Wranglerのremote preview保護

[Wrangler 4.172.1の公式修正](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.172.1)を
取り込み、remote previewへ開発者の資格情報を追加する前に、ブラウザーの接続元とHostを検証します。
別ポートのフロントエンドを含む異なるOriginのブラウザー要求は拒否されます。
プログラム内の`Worker.fetch()`は引き続き任意のOriginを扱えます。
通常の`dev:worker`はローカル開発の設定を維持します。

Miniflareを5.20261207.1、workerdを1.20261207.1へ更新します。
workerdのinstall.jsを点検し、許可版を正確に置き換えます。
新MiniflareもSharp 0.35.5を固定するため、Sharp 0.35.6のoverrideを新しい親だけに限定します。
公開待機・厳密なbuild許可・固定pnpmを維持し、無関係な直接依存は更新しません。

## 2026-12-09: Node.jsとform-dataのセキュリティ更新

[Node.jsの12月9日セキュリティリリース](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)に
合わせ、CIのビルド・テスト・依存監査・CodeQL抽出で使うNode.jsを22.24.0へ固定します。
作業用Nodeも公式SHASUMS256.txtと照合してから使用します。
一時的なPATH切替ではクラウド環境の既定Nodeは恒久更新されません。
GitHub Actions自身を実行するNodeはホスト側の管理対象です。
本番Workerの実行基盤はCloudflareの公式告知と別途照合します。

**このリビジョンの適用前に、Workers Buildsの`NODE_VERSION`を`22.24.0`、
`PNPM_VERSION`を`11.29.0`へ合わせ、ビルド時の実バージョンを確認してください。**
この変更では外部設定変更・ビルド起動・デプロイを行いません。

[form-dataのGHSA-wxgx-7vwv-qx7f](https://github.com/form-data/form-data/security/advisories/GHSA-wxgx-7vwv-qx7f)の
修正版4.0.7を、24時間の公開待機後に取り込みます。
依存経路は`wrangler → cloudflare → @types/node-fetch → form-data`で、
Arkhiveには未信頼のContent-Typeや独自ヘッダーをこのライブラリーへ渡す呼び出しはありません。
親の既存範囲内でlockfileだけを更新し、overrideやbuild許可は追加しません。

## 2026-12-06: Wranglerの同梱ws修正

[Wrangler 4.171.0](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.171.0)で
同梱wsを8.23.1へ更新し、GHSA-37g9-w4hg-h9qrの修正を取り込みます。
Miniflare 5.20261201.0-betaもws 8.23.1を固定するため、ws overrideは削除します。
Sharp 0.35.6のoverrideは新しいMiniflareに限定して維持します。
workerdは1.20261201.1へ更新し、install.jsを点検して許可版を置き換えます。
pnpm 11.29.0と公開待機・build許可・外部依存の保護設定を維持します。

## 2026-12-01: pnpm 11.29.0へのセキュリティ更新

現在の固定版は `pnpm@11.29.0` です。CIと同じ修正済みNode.js 22.24.0で
JavaScript版pnpmを実行します。以下のpnpm 10への移行記録は過去の状態です。

[GHSA-8phr-vrxr-cgqc](https://github.com/pnpm/pnpm/security/advisories/GHSA-8phr-vrxr-cgqc)の
アーカイブ展開時のメモリー枯渇は11.28.1で修正されました。
pnpm 10の最新10.34.9にも上限のない `gunzipSync` が残るため、
[レジストリー検証の修正](https://github.com/pnpm/pnpm/security/advisories/GHSA-vhr2-359g-qgjm)も
含み、同梱UndiciやIPアドレス解析の修正、frozen installでの外部推移依存の拒否も
取り込む11.29.0へ固定します。

`pmOnFail: error` で別版の実行を拒否し、暗黙のダウンロードを防ぎます。
pnpm 10クライアントにも別版を拒否させるため、従来の2設定も残します。
pnpm 11は従来のキーを無視する警告を出し、`pmOnFail` を使います。
`minimumReleaseAge: 1440`、`strictDepBuilds`、版を限定した `allowBuilds`、
`blockExoticSubdeps`、frozen installは維持します。

この変更はWorkers Buildsの外部設定を書き換えません。`PNPM_VERSION` が明示設定されて
いる場合、このリビジョンのビルド前に `11.29.0` へ合わせる必要があります。
本更新ではビルド起動・デプロイを行いません。

CIのsetup-nodeキャッシュは、同梱XML検証の
[GHSA-7cfw-w2rf-f3jc](https://github.com/NaturalIntelligence/fast-xml-parser/security/advisories/GHSA-7cfw-w2rf-f3jc)が
上流で修正されるまで無効にします。インストールと検証は毎回実行します。

## 固定バージョンと保護範囲

`packageManager: pnpm@10.34.7` を開発、GitHub Actions、Workers Builds で共通にします。
2026-10-20 UTC の npm 配布タグ `latest-10` と [公式リリース](https://github.com/pnpm/pnpm/releases/tag/v10.34.7)を確認しました。
最新メジャーの 12 系ではなく、[Dependabot の公式対応範囲](https://docs.github.com/en/code-security/reference/supply-chain-security/supported-ecosystems-and-repositories)にある 10 系の安定版を選びました。
Dependabot の `package-ecosystem: npm` は pnpm でも正しいため維持します。
`packageManagerStrictVersion: true` と `managePackageManagerVersions: false` で、古い pnpm の実行や暗黙の切替を避けます。pnpm を更新するときはこの設定、CI、以下の Builds 設定を一緒に見直します。

`pnpm import` で既存 `package-lock.json` を変換しました。
元の 271 個のパッケージ名・バージョンの組と integrity がすべて一致し、追加・削除・更新はありません。
依存宣言の範囲（`latest` を含む）は今回変更していません。通常の再現インストールでは解決し直さず、必ず `--frozen-lockfile` を使用します。
lockfile は `pnpm-lock.yaml` に一本化します。

`pnpm-workspace.yaml` の [pnpm 10 設定](https://pnpm.io/10.x/settings)は以下の制約を追加します。

- `allowBuilds` は esbuild 0.28.2 と workerd 1.20261012.1 だけをバージョン付きで許可。パッケージ更新時はスクリプトを再確認します。
- `strictDepBuilds: true` で未知の lifecycle script をインストールエラーにします。
- fsevents 2.3.3 は明示的に不許可。macOS 用の任意依存で、配布済み `fsevents.node` を利用するため再ビルドは不要です。
- `minimumReleaseAge: 1440` は新たな解決に1日の公開待機時間を設けます。既存の frozen lockfile の安全性を再判定する設定ではありません。
- `blockExoticSubdeps: true` は推移依存の外部 Git / tarball 等の取得元を制限します。

pnpm はサンドボックスやマルウェア検査ではありません。許可した install script、ビルド、テスト、実行時のコードは実行権限を持ちます。
esbuild/workerd の install script は任意依存が欠けると npm や直接ダウンロードにフォールバックするため、`--no-optional` は使いません。今回の通常インストールではフォールバック取得は発生していません。
レビュー、最小権限、依存監査、CodeQL を引き続き必要とします。
未知の脆弱性、公開待機期間を過ぎた侵害、許可済みの悪意あるコードは防げません。

## ネイティブ依存と検証

| パッケージ           | 固定 lock の構成と確認                                                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| TypeScript 7.0.2     | `@typescript/typescript-*` の任意依存からプラットフォーム別ネイティブコンパイラーを取得。install script なし。`tsc --version` と型検査を実行。 |
| esbuild 0.28.2       | `@esbuild/*` の任意依存を利用。`node install.js` を点検して許可し、TypeScript の変換と Vite ビルドを実行。                                     |
| sharp 0.35.5         | `@img/sharp-*` / libvips の任意依存を利用。install script なし。許可リストには加えず、WebP のエンコードと読み戻しを実行。                      |
| workerd 1.20261012.1 | `@cloudflare/workerd-*` の任意依存を利用。`node install.js` を点検して許可し、バージョン確認とローカル D1/R2 を使う結合テストを実行。          |

`pnpm run check:native` は上記4種類を現在のプラットフォーム上で実行します。Linux の GitHub CI にも含めています。
任意依存のバイナリは OS/CPU ごとに異なるため、別 OS の `node_modules` をコピーせず、その環境でインストールしてください。

```sh
pnpm --version # 10.34.7
pnpm install --frozen-lockfile
pnpm run check:native
pnpm run typecheck
pnpm run build
pnpm test
pnpm audit --audit-level=low
```

GitHub Actions のキャッシュは `pnpm-lock.yaml` をキーにした pnpm store のみです。インストールを省略しません。
監査ジョブはインストールせずに lockfile 全体（開発・任意依存を含む）を監査し、low 以上と監査未完了を失敗にします。
CodeQL の対象言語・security-extended・アップロード権限は維持しています。

## ローカル検証結果

機能追加 PR #8 を含む main `ea37c66` を基に、macOS arm64 / Node.js 22.22.2 / pnpm 10.34.7 で確認しました。

- 新しい作業ツリーでスクリプトを無効にして依存を取得・点検後、`node_modules` を削除し、frozen lockfile でクリーンインストール成功。実行された postinstall は esbuild と workerd のみ。
- `pnpm run check:native`、型検査、Vite ビルド成功。全9ファイル・131テスト成功。結合テストは一時的なローカル D1/R2 のみを使用。
- `pnpm audit --audit-level=low --json --registry=https://registry.npmjs.org` は終了コード0、info/low/moderate/high/critical すべて0。
- 変更ファイルの Prettier チェック成功。
- リポジトリ外のローカル検証用パッケージで、未知の postinstall が実行されず `ERR_PNPM_IGNORED_BUILDS` になることを確認。
- 同じ検証用プロジェクトで manifest と lockfile を不整合にし、`ERR_PNPM_OUTDATED_LOCKFILE` で停止することを確認。
- 手元の別版 pnpm 10.33.2 をこのプロジェクトで実行し、10.34.7 が必要とのエラーで停止することを確認。

## Cloudflare Workers Builds の切替（未実施）

接続済み API の GET で確認した `arkhive` の `Production main deploy` トリガーが対象です。
この PR の作業では設定変更・ビルド起動・公開を行っていません。
以下は承認後に実施する手順です。新しいトークン・資格情報・権限は不要です。

| 設定                                     | 読み取り時の値                                   | 適用する値                                                                                                     |
| ---------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Production branch                        | `main`                                           | `main`                                                                                                         |
| Root directory                           | `/`                                              | `/`                                                                                                            |
| Build variable `PNPM_VERSION`            | 未設定（イメージ既定は 10.11.1）                 | `10.34.7`                                                                                                      |
| Build variable `NODE_VERSION`            | 未設定                                           | `22`（GitHub CI と同じメジャー）                                                                               |
| Build variable `SKIP_DEPENDENCY_INSTALL` | 未設定                                           | `true`                                                                                                         |
| Build command                            | `npm run typecheck && npm run build && npm test` | `pnpm install --frozen-lockfile && pnpm run check:native && pnpm run typecheck && pnpm run build && pnpm test` |
| Deploy command                           | `npx wrangler deploy --keep-vars`                | `pnpm exec wrangler deploy --keep-vars`                                                                        |
| Build caching                            | `true`                                           | `true`（切替時に既存キャッシュをクリア）                                                                       |

Workers Builds に個別の install command 欄はないため、[自動インストールを無効化](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/#skip-dependency-install)し、build command の先頭で frozen install を実行します。
`PNPM_VERSION` を明示しないと既定の 10.11.1 は今回の `allowBuilds` に対応しません。[バージョン指定の公式説明](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/#overriding-default-versions)に従います。

1. PR の CI と差分を確認します。main は自動公開対象なので、この PR をマージする前に上表の設定変更とマージの実施順を承認します。
2. Workers の Settings → Build で上表の変数・コマンドを変更し、キャッシュをクリアします。これらはビルド時変数です。実行時 secrets や既存バインディングを変更しません。
3. 設定を読み戻して確認します。旧 main には pnpm lock がないため、この時点で旧 main の再ビルドを開始せず、他の main 更新とも切替を調整します。
4. PR をマージする許可が出たらマージし、main のビルドログで pnpm 10.34.7、frozen install、4種類のネイティブ確認、型検査・ビルド・全テストの成功を確認します。
5. 公開後の確認は別途許可された作業として実施します。切替失敗時は再公開を止め、最後に成功したデプロイを維持します。

ロールバックする場合は PR を revert して npm lock を復元し、ビルド・公開コマンドを上表の変更前に戻します。今回追加した3つの build variables も変更前の未設定に戻し、キャッシュをクリアしてから確認します。依存管理方式とコマンドは同時に揃えてください。
