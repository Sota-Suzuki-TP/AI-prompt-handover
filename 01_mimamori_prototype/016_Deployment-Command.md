# 016: makeによるデプロイ・公開コマンドの安全化

更新日: 2026-11-17。**操作方針は確定。P1（STAGE明示必須・未定義stageエラー）と公開ブランチ運用・statusを実装済み・未コミット。AWS上での`PUBLISH=true`切替は未検証**。devのトリガーはユーザーが手動作成済み、自動ビルドの動作は未検証。構成は[021](021_Transcription-Failure-for-Silent-data.md)を参考にし、環境・AWS操作の共通前提は[READNE](READNE.md)を参照する。発端のDNS事故の時系列・復旧記録は[013の関連事故節](013_failure-of-AIsummaraization.md#関連事故-dev用dnsの消失と復旧)にあり、ここでは再掲しない。

## 現在地

| 段階 | 状態 | 次に必要なこと |
| --- | --- | --- |
| 第1段: Makefile・CDKの実装確認、AWS現状の読み取り調査 | 完了（11月17日、読み取りのみ） | なし |
| 第2段: 問題整理・解決方針の合意 | 15:42、操作方針を確定（公開対象への通常pushは自動更新、`PUBLISH=true`で切替、deployは現状維持、status追加） | 内部設計・受入条件に沿って実装準備 |
| 第3段: 実装・dev-suzukiでの検証 | P1・公開ブランチ運用・statusを実装（下記「実装状況」）。読み取り系とローカルpushまで検証 | dev-suzukiで`PUBLISH=true`切替と戻しを実地検証（AWS書き込みあり） |
| 第4段: devの自動ビルド復旧 | 11月17日14:59、ユーザーからトリガー手動作成済みの報告 | 次の公開してよい通常更新で自動ビルド・公開結果を確認（未検証） |
| 第5段: 手順書・READNE更新、main統合 | 未着手 | 第3〜4段の完了後 |

## 環境の運用上の位置づけ（11月17日、ユーザー補足）

- dev2が現在もっとも本番用途で使われている。一方、devは共同利用の位置づけだが、実態としては一人の個別環境に近い。
- 運用上の扱いの優先度は **dev・dev-suzuki > dev2**。環境名や「本番／開発」の呼称だけから、保護の強さを決めない。
- deploy/push前の安全情報の表示は、dev・dev2・dev-suzukiで共通にする。環境ごとの表示例外を増やさず、対象stage・AWSアカウント・ドメイン・Gitの状態を毎回見えるようにする。
- ただし、AWSへの書き込み・デプロイが**dev2に影響する場合は、実行前に明示承認を得る**。これはdev2限定の既存ルールとして維持し、全stage共通の表示とは別に扱う。

## 問題の要点

1. **存在しない（`config.ts`に未定義の）stageを指定すると、エラーにならずdevの設定を流用してデプロイされる。** stack名は`MimamoriBackend-<指定stage>`のまま、ドメインだけdevの`record.mimamori.transbots.jp`になり、共有DNSのdev用CNAMEを奪う。実際に10月28日に発生した（[013](013_failure-of-AIsummaraization.md#関連事故-dev用dnsの消失と復旧)）。
2. **その状態から正しい設定で再デプロイすると、dev用CNAMEが削除される。** devを再デプロイしてもCNAMEは戻らない（CloudFormation上の差分がないため）。
3. **`STAGE`の既定値が`dev`。** `STAGE`を書き忘れた`make deploy`／`make codecommit-push`は、他メンバーが使う共有環境devへ反映される。
4. **調査時点ではdevだけ`make codecommit-push`後にAmplifyの自動ビルドが走らなかった。** AWS上でdevのCodeCommitリポジトリにAmplify用トリガーが存在しないことを確認した。14:59にユーザーが作成済みと報告、自動ビルドの復旧確認はこれから（後述）。
5. Makefileの各コマンドが「何を・どこへ・どの入力（作業ツリー／コミット済みHEAD）で」反映するかが分かりにくく、デプロイ前の確認がユーザーの注意力に依存している。

## 調査結果1: Makefileのコマンドと影響範囲

対象は`main`（`36c76b9`）の[Makefile](../../mimamori_prototype/Makefile)・[config.ts](../../mimamori_prototype/infra/cdk/config.ts)・[スタック定義](../../mimamori_prototype/infra/cdk/lib/mimamori-backend-stack.ts)。ユーザーの言う「make code-commit」は実際には`make codecommit-push`。

| コマンド | 入力 | 実際に行うこと | AWS上の影響 |
| --- | --- | --- | --- |
| `make diff` | 作業ツリー | `tsc --noEmit`後、`cdk diff MimamoriBackend-<STAGE>` | なし（読み取り） |
| `make deploy` | **作業ツリー**（未コミット変更を含む） | `amplify-validate`→`tsc`→CDKテスト→`cdk deploy`。`--require-approval broadening`、`infra/cdk/cdk-outputs.json`を上書き | CloudFormationで対象stackを更新。Lambda・DynamoDB・S3・Cognito・**Amplifyアプリ／ブランチ／カスタムドメイン（Route 53のCNAME）**を含む。Amplifyの画面ビルドは起動しない |
| `make env` | `cdk-outputs.json` | registration・auth-amplifyのローカル`.env`のCDK管理項目を書換え | なし（ローカルの接続先がAWSの当該stageへ切り替わる） |
| `make codecommit-push` | **コミット済みHEAD**（現在のブランチが何であっても） | `codecommit-connect`（`aws codecommit get-repository`、ローカルgitのcredential.helper設定、remote `codecommit`のURLを当該stageへ書換え）後、`git push codecommit HEAD:<AMPLIFY_BRANCH>` | CodeCommit `mimamori-<STAGE>-source`の`main`を更新。トリガーがあればAmplifyがビルド・公開 |
| `make bootstrap` | — | `cdk bootstrap`（`AWS_ACCOUNT_ID`必須） | CDK用の共通リソース |
| `make external-api-*`・`debug-field-post-follow-up` | — | stack出力・API Gateway・DynamoDBの参照、任意でBedrock呼出し | 主に読み取り（Bedrock実行は課金） |

`STAGE`から自動的に決まる値:

| 値 | 決まり方 | 未定義stageの場合 |
| --- | --- | --- |
| stack名 | `MimamoriBackend-<STAGE>`（[Makefile](../../mimamori_prototype/Makefile)・[config.ts](../../mimamori_prototype/infra/cdk/config.ts)） | 新しいstack名になる |
| リソース名（`mimamori-<STAGE>-*`）、CodeCommitリポジトリ名 | `<project>-<STAGE>` | 新しい名前になる |
| **カスタムドメイン** | `STAGE_PROPS_TEMPLATES[stage]`の`amplifyCustomDomain` | **`?? STAGE_PROPS_TEMPLATES.dev`によりdevの`record`を使う**（[config.ts](../../mimamori_prototype/infra/cdk/config.ts)の`resolveMimamoriStageConfig`） |

stageで決まらず、毎回のコマンド引数で決まる値:

- `AMPLIFY_BRANCH`（既定`main`）: 変えるとAmplifyブランチが**作り直し（replace）**になり、カスタムドメインの割当先も移る。
- `ENABLE_*`（Makefile既定はすべて`true`、ただし添付のみ`false`。`cdk.json`の既定値とは異なる）: 前回と違う値で実行すると機能・リソースが黙って増減する。
- `AWS_PROFILE`（既定は空＝defaultプロファイル）、`AUTH_COOKIE_PASSWORD`（Makefileに実値が既定値として記載され、全stage共通）。

その他、確認できた点:

- `make deploy`に「現在のGitブランチ・未コミット変更・対象stage・ドメイン」を表示・確認する処理はない。`broadening`承認はIAM・セキュリティグループの拡大のみが対象で、ドメイン変更では止まらない。
- [セットアップガイド](../../mimamori_prototype/docs/setup_guide.md)は`codecommit-push`を「`--force-with-lease`で送る」と説明しているが、現Makefileは通常の`git push`（非fast-forwardは拒否される）。記述の不一致。
- remote名`codecommit`は全stageで共用され、`codecommit-push`のたびにURLが書き換わる。現在のローカル設定はdev-suzukiを指している。

## 調査結果2: AWS上の調査時点の状態（11月17日、トリガー追加前・読み取りのみ）

アカウント`848226129605`、`ap-northeast-1`（Route 53は全体）。下表はトリガー追加前の観測値であり、ユーザーによる追加後の状態はP4に記録する。

| 項目 | dev | dev2 | dev-suzuki |
| --- | --- | --- | --- |
| stack状態（最終更新） | `UPDATE_COMPLETE`（11/15） | `UPDATE_COMPLETE`（11/16） | `UPDATE_ROLLBACK_COMPLETE`（11/13）※ |
| Amplifyアプリ（作成日時） | `d10odkpfl8tyke`（8/10 18:38） | `dnl6c8p8koy2w`（8/17 15:59） | `d18upi175i32ag`（10/19 16:52） |
| CodeCommitリポジトリ作成 | **8/10 21:57（アプリより後）** | 8/17 15:58（アプリより前） | 10/19 16:51（アプリより前） |
| ブランチ`main`の自動ビルド設定 | `true` | `true` | `true` |
| **CodeCommitトリガー** | **なし** | `AmplifyTrigger-dnl6c8p8koy2w` | `AmplifyTrigger-d18upi175i32ag` |
| Amplifyジョブの起動元 | 3件すべて`HEAD`（手動実行） | 主にコミットID（自動） | コミットID（自動） |
| カスタムドメイン | `record`（`AVAILABLE`） | `record2` | `record-suzuki` |
| Route 53 CNAME | 存在（10/28に手動復旧したもの） | 存在 | 存在 |

※ dev-suzukiの11/13の失敗はAI Lambdaのコンテナイメージ形式に関するエラーで、本件とは別問題。dev-suzukiのLambdaは11/13以前の版のままの可能性がある。

### devで自動ビルドが走らない理由（推定）

- AmplifyのCodeCommit連携は、リポジトリのトリガー（共有SNSトピック`amplify_codecommit_topic`宛、`customData`にアプリID）で動く。dev2・dev-suzukiにはあり、devにはない。
- dev-suzukiではアプリ作成と同時にCloudFormation経由でトリガーが設定された記録がある（CloudTrail、10/19）。
- devは**アプリが先に作られ、約3時間後にCodeCommitリポジトリが作られて接続された**。後から接続した場合にトリガーが作られなかったと考えられる。8/10はCloudTrailの保存期間（90日）外のため、作成時の記録では確認できない。
- 直近90日にdevのトリガーを削除した記録はない。devのブランチは`AMPLIFY_BRANCH`の変更により10/11・10/12・11/15（2回、`main`→`15_mail-sending`→`main`）作り直されているが、同様に作り直したdev2（10/25）ではトリガーが残っているため、作り直しは主因ではないと考えられる。
- CDKはトリガーを管理していないため、`make deploy`を繰り返しても直らない。

### 事故の仕組み（10月28日の事象への当てはめ）

1. `config.ts`にdev-suzukiがないブランチから`STAGE=dev-suzuki`で`make deploy`すると、`MimamoriBackend-dev-suzuki`のAmplifyドメイン設定が`record-suzuki`→`record`に変わる。Amplifyは`record`のCNAMEをdev-suzukiの配信先へ上書き（UPSERT）した。**devのstackは更新されていないが、devのURLがdev-suzukiの画面を表示する状態になった。**
2. 正しい設定で再デプロイすると、Amplifyは自分が設定した`record`を不要として削除し、`record-suzuki`を作り直す。結果としてdevのCNAMEが消えた。
3. devのstackを再デプロイしても、devのドメイン設定は変わっていないため更新されず、CNAMEは戻らない（devのAmplify上の表示は`AVAILABLE`のまま）。手動でCNAMEを作り直す必要があった。

## 原因の要点

| # | 原因 | 該当箇所 |
| --- | --- | --- |
| C1 | 未定義stageをエラーにせずdevの設定へフォールバックする | [config.ts](../../mimamori_prototype/infra/cdk/config.ts)の`resolveMimamoriStageConfig` |
| C2 | stage定義がGitブランチ上の`config.ts`にあり、デプロイ時に使うブランチ次第で内容が変わる | 同上 |
| C3 | `STAGE`の既定値が共有環境の`dev` | [Makefile](../../mimamori_prototype/Makefile)の`STAGE ?= dev` |
| C4 | 複数stackが同じホストゾーンを使い、サブドメインの重複・横取りを検出する仕組みがない | `config.ts`のドメイン設定、スタックの`CfnDomain` |
| C5 | デプロイ前に対象・ブランチ・差分の要約を確認させる仕組みがない | Makefileの`_amplify-deploy`・`codecommit-push` |
| C6 | 調査時点でdevのCodeCommitにAmplifyトリガーがなかった（CDK管理外）。手動作成済みの報告あり、動作未検証 | AWS上の設定 |
| C7 | stageごとに固定すべき値（`AMPLIFY_BRANCH`・`ENABLE_*`）を毎回の引数に頼っている | Makefile |

## 方針の決定事項（11月17日、ユーザー回答）

| 項目 | 決定 |
| --- | --- |
| 未定義stage | **エラーにする**（devへのフォールバック廃止）。新環境は先に`config.ts`へ定義を追加する |
| `STAGE`の指定 | **deploy・pushでは明示必須**。既存の`dev`・`dev2`・`dev-suzuki`の名前・stack・ドメイン・データを維持し、安全化だけで意図しないリソース変更を起こさない |
| deploy/push前の確認 | **全stageで共通の表示のみ**（stage別の確認入力は求めない） |
| dev2に影響するAWS書き込み | **実行前に明示承認を得る**（dev2限定の既存ルールを維持）。安全情報の表示とは別の要件 |
| CodeCommitへのpush | **現在のローカルブランチをCodeCommitの同名ブランチへ通常push**する。mainへの強制的な集約・自動forceはしない |
| devの自動ビルド復旧 | **ユーザーがトリガーを手動作成済み**（14:59報告）。自動ビルド・公開結果は未検証 |
| 公開対象への通常push | 新しいコミットをpushすると自動ビルドし、成功後に公開更新する。毎回の`PUBLISH=true`指定は不要 |
| 公開対象以外への通常push | 同名ブランチへ保存のみ。自動ビルド・公開切替を起こさない |
| 公開切替の操作 | **`make codecommit-push STAGE=... PUBLISH=true`で現在ブランチを継続的な自動公開対象にする**。旧対象の自動ビルドを無効化するなどして、以後の通常pushは保存のみとする |
| deployと公開設定 | **現在の公開対象・自動ビルド設定を維持**する。ローカルブランチに追従して変更せず、既定のmainへも戻さない。設定取得失敗・不整合時は停止 |
| 状態表示 | **`make status STAGE=...`を追加**。AWSの現在値を読み取り、環境URLの割当先・自動ビルド対象・ビルド状態とコミットを表示。deploy・push前にも共通表示 |

## 確定した解決方針

事故の再発防止を最優先とし、既存3環境の名前・stack・ドメイン・データを維持する。安全化の導入だけでは公開対象を変えない。明示的な`PUBLISH=true`による対象stage内の公開ブランチ・自動ビルド設定の変更は意図した変更として区別する。

### P1（採用）: 未定義stage・STAGE省略を拒否する

- **A1** `config.ts`: 未定義stageは`Unknown stage`として**合成時にエラー**にする（devへのフォールバック廃止）。CDKを直接実行した場合も止まる。
- **A2** Makefile: デプロイ・push系（`deploy`・`codecommit-push`等）では`STAGE`の明示を必須にする。`STAGE`が`config.ts`に定義済みかも事前に確認する。読み取り系（`diff`・`env`等）の既定値の扱いは実装時に決める。
- **A3** CDKテスト: 全stageでサブドメインが重複しないこと、未定義stageがエラーになることを検査する。

### P2（採用、表示のみ）: 実行前の確認表示

- **B1** `make deploy`・`make codecommit-push`の前に、stage・stack名・AWSアカウント／profile・Gitブランチ・HEAD・未コミット変更の有無・ドメイン・Amplifyブランチ・機能フラグを表示する。
- **B2** stage別の確認入力や表示ルールは設けず、全stageで同じ情報を表示する。dev2に影響するAWS書き込みの事前承認ルールは別途維持する。
- **B3** デプロイ前に、Route 53の対象サブドメインが他stageのAmplifyを向いていないかを確認し、向いていれば中止する。
- **B4** `codecommit-push`は現在ブランチを同名で通常pushし、送信先・コミット・Amplifyの接続状況・既存URLの公開対象を表示する。detached HEADと非fast-forwardは停止し、自動forceはしない。自動ビルドを期待する更新だけジョブ起動を確認する（未接続ブランチや変更のないpushでは起動を期待しない）。

### 公開ブランチ運用（15:42確定、16時台に実装）

「現在のブランチを同名pushする」ことと、「既存の環境URLでそのブランチを公開する」ことは別の操作。公開対象はstageごとに管理し、切替の入口は`PUBLISH=true`に集約する。

| コマンド（今後の仕様） | 動作 |
| --- | --- |
| `make deploy STAGE=...` | 現在の公開設定を維持して基盤・Lambda等を更新。公開切替はしない |
| `make codecommit-push STAGE=...` | 現在ブランチを同名push。公開対象なら自動ビルド・公開更新、対象外なら保存のみ |
| `make codecommit-push STAGE=... PUBLISH=true` | 現在ブランチを新たな自動公開対象にし、対象コミットをビルド・公開 |
| `make status STAGE=...` | AWS上の実際の公開設定を読み取り表示。AWS書き込み・ビルド起動なし |

`PUBLISH=true`はその1回だけの公開許可ではなく、以後のpushも自動公開する対象の切替を意味する。

| 操作の例（同一stage） | 結果 |
| --- | --- |
| feature-Aで`PUBLISH=true`付きpush | Aを自動公開対象にし、ビルド・公開 |
| Aで通常push | 自動ビルド・公開更新 |
| feature-Bで通常push | Bに保存のみ、Aの公開を維持 |
| Bで`PUBLISH=true`付きpush | 公開対象をAからBへ切替、ビルド・公開 |
| 以降、Bで通常push | 自動ビルド・公開更新 |
| 以降、Aで通常push | Aに保存のみ、Bの公開を維持 |
| その後`make deploy` | Bの公開設定を維持 |

**AWS側の設定も揃える**

- 未接続ブランチへのpushだけではAmplifyのビルド設定は作られない。新たな公開対象にはAmplify接続・ビルド・ドメイン割当が必要。
- ドメインを新ブランチへ割り当てるだけでは旧ブランチの自動ビルドは止まらない。旧対象の自動ビルドを無効化するなど、対象外の通常pushがビルドされない状態にする。
- `PUBLISH=false`または省略は「そのpushの自動公開を抑止」する指定ではない。現在の公開対象なら通常どおり自動更新する。AWSの自動ビルドをpushの前後だけ一時停止する方式は採らない。
- 同じコミットの再push（変更なし）は新たなビルドを起こすとは限らない。ただし初回の公開切替では、対象コミットのビルド成功を確認してから公開する必要がある。
- 自動ビルドの無効化は、既存のブランチ固有URLの非公開化・アクセス制限を意味しない。既存成果物が残ることと、新しいpushがビルドされないことを区別する。

**deployでリセットしない**

- 現行CDKはブランチ・自動ビルド・ドメイン割当を管理し、Makefileの既定は`AMPLIFY_BRANCH=main`。AWS側だけを変更する実装では、後のdeployとの不整合・巻き戻りを起こし得る。
- 公開切替と通常deployで同じ管理方式を使い、選択した公開対象を保持する。CloudFormation管理外の手動変更を放置する実装にはしない。
- AWSの現在値を取得・照合できなければ停止する。mainやローカルの現在ブランチへフォールバックしない。
- 通常deployの`AMPLIFY_BRANCH`指定で公開切替できる抜け道を残さない。現行オプションの廃止・移行時は、無視せず明示的に案内・検証する。

**statusと事前表示**

- 対象stage・AWSアカウント／profile・stack・ローカルブランチ／HEAD・未コミット変更を表示する。
- 環境URLとその割当先ブランチ、自動ビルド有効なブランチ、対象ブランチのビルド状態・コミットをAWSから取得して表示する。
- 「設定された公開対象」と「最後にビルド成功したコミット」を分ける。最新ジョブが失敗・実行中でも、そのコミットが公開済みとは表示しない。
- push前に「今回のpushは自動公開更新／保存のみ／公開対象切替」のどれかを表示する。複数の自動ビルド対象など不整合があれば、保存のみと誤表示せず停止・案内する。

**内部設計で詰めること（操作方針は確定）**

- 公開設定の保持先とCloudFormationとの整合、初回移行・未作成環境での初期化方法。
- push・接続・ビルド・ドメイン切替の順序。ビルド失敗時は既存公開を維持し、切替途中の失敗を成功扱いせず、状態と再開・復旧手順を明示する。
- 自動ビルド通知と明示的なビルド起動の重複防止、対象コミットの照合、再実行時の冪等性・待機時間・同時実行の扱い。
- 作業ツリーから更新するLambdaと、コミット済みソースから作る画面の整合。公開切替だけで無関係なLambda・機能フラグ変更を紛れ込ませない。
- 方針どおりの実装が難しいと判明したら、別の挙動へ黙って変更せず再相談する。

以前の「公開対象への通常pushは停止して毎回`PUBLISH=true`を求める案」「通常deployで現在ブランチへ切り替える案」は不採用。

### P3（検討案）: stageごとの値の扱い

- **C1** `ENABLE_*`等の機能フラグはstage定義側（`config.ts`またはstage別の設定ファイル）へ移し、引数での上書きは例外扱いにする案。採否は未決定。
- **C1'（確定）** 公開対象はmainに固定せず、`PUBLISH=true`で切り替える。通常deployでは現在の公開設定を維持する（上記参照）。
- **C2** stage定義をGitブランチに依存させない方法の検討（例: 共有設定をmainのみで管理、または実行前に`origin/main`の定義と比較）。範囲が大きいため別段階でもよい。

### P4: devの自動ビルド復旧（手動作成済み・動作未検証）

- 11月17日14:59、ユーザーから「トリガーを作成した」と報告あり。以下のD1による手動復旧として記録する。
- 案内した設定は、devの`mimamori-dev-source`から既存SNSトピック`amplify_codecommit_topic`への通知、トリガー名`AmplifyTrigger-d10odkpfl8tyke`、カスタムデータ`d10odkpfl8tyke`、全イベント・全ブランチ。
- 作成後のAWS設定はアシスタント未照合。自動ビルドの起動・成功・公開確認も未実施であり、復旧完了とはしない。
- 次の公開してよい通常更新で、devのAmplify接続ブランチへのpush→ジョブ起動→対象コミットのビルド成功→公開画面を確認する。検証だけを目的とする強制pushや空コミットは不要。
- トリガーが正常なら自動ビルドのためのMakefile変更は不要。存在確認の追加やCDKによる管理は別の検討事項。

以下は初期比較案。D2・D3は採用・実装していない。

| 案 | 内容 | 長所 | 短所 |
| --- | --- | --- | --- |
| D1 | devのリポジトリへdev2と同形式のトリガー（`AmplifyTrigger-d10odkpfl8tyke`、`customData`=アプリID）を追加 | 最小の変更で他環境と同じ状態になる | CDK管理外のまま。`put-repository-triggers`は既存トリガーを全置換するため手順に注意 |
| D2 | CDKでトリガーを管理 | 再作成時も再現する | Amplify側の仕様（共有SNSトピック）に依存。dev2・dev-suzukiの既存トリガーと重複・置換の影響確認が必要 |
| D3 | `codecommit-push`の後に`aws amplify start-job`で明示的にビルド | トリガーの有無に依存しない | トリガーがある環境では二重ビルドになる。対策しないと手順が分岐する |

アシスタントによる追加のAWS書き込み・ビルド実行は行っていない。トリガーがある環境へD3を重ね、二重ビルドを起こす実装はしない。

### P5: 手順・ドキュメント

- DNS事故の復旧手順（「再デプロイでは戻らない」「CNAMEを手動復旧する」）を手順書に残す。
- [セットアップガイド](../../mimamori_prototype/docs/setup_guide.md)に、pushは`--force-with-lease`（19:10にユーザーが採用）であること、新規コミットがなければビルドを起動せず終了表示すること、公開対象への通常pushは自動更新されること、`PUBLISH=true`の意味、statusの使い方を記載する。
- [READNE](READNE.md)の注意事項を、実装後の挙動に合わせて更新する。

### 本件の範囲外（別途検討）

- Makefileに`AUTH_COOKIE_PASSWORD`の実値が既定値として記載され、リポジトリに含まれている。全stage共通で、変更すると全員のログインが切れる。秘密情報の扱いとして別イシューで扱うのがよい。
- dev-suzukiの`UPDATE_ROLLBACK_COMPLETE`（11/13、AI Lambdaのイメージ形式エラー）。
- remote名の共用・`credential.helper`の書換え等、ローカルGit設定の整理。

## 検証案（実装後）

| # | ケース | 期待結果 | 実施先 |
| --- | --- | --- | --- |
| V1 | 未定義stageで`make diff` | 合成時エラー、AWSへ変更なし | ローカル |
| V2 | `STAGE`なしで`make deploy`・`codecommit-push` | 実行前に停止 | ローカル |
| V3 | サブドメイン重複のある設定でCDKテスト | テスト失敗 | ローカル |
| V4 | `STAGE=dev-suzuki`で`make diff`・`make deploy` | 確認表示の内容が正しく、ドメイン差分なし | dev-suzuki |
| V5 | `STAGE=dev`／`dev2`／`dev-suzuki`で`make diff` | どのstageでも同じ形式の確認表示が出て、意図しないstack・ドメイン差分がない | ローカル（読み取りのみ） |
| V6 | devへの通常push | Amplifyジョブがコミット付きで自動起動 | dev（P4実施時・承認後） |
| V7 | 公開対象B・ローカルAの状態で通常diff・deploy | 公開対象Bと自動ビルド設定を維持。mainやAへ変更しない | ローカル検証、承認後dev-suzuki |
| V8 | featureブランチからCodeCommitへpush | 同名ブランチだけ更新し、mainを変更しない | ローカルのGit検証用リポジトリ |
| V9 | detached HEAD／非fast-forwardでpush | 明示エラーで停止し、強制更新しない | ローカルのGit検証用リポジトリ |
| V10 | 未接続ブランチ・変更なしのpush | ビルド未起動を失敗や公開成功と誤表示しない | ローカル検証、必要時dev-suzuki |
| V11 | A公開→B保存→Bを`PUBLISH=true`で公開→A/Bを通常push | A公開中のBは保存のみ。切替後はBだけ自動更新し、Aは保存のみ。mainは意図せず更新しない | ローカル検証、承認後dev-suzuki |
| V12 | 公開設定の取得失敗・不整合 | deploy・pushはAWS書き込み前に停止し、mainへフォールバックしない。statusは失敗・不整合を明示 | ローカル検証 |
| V13 | status・事前表示 | URL割当先・自動ビルド対象・最新ジョブ・成功コミットを区別し、保存／自動更新／切替を正しく表示 | ローカル検証、読み取りで各stage |
| V14 | 公開切替のビルド失敗・途中失敗・再実行 | 失敗を成功扱いしない。ビルド失敗時は既存公開を維持し、途中失敗は復旧可能。二重ビルド・対象コミット誤認を防ぐ | ローカル検証、承認後dev-suzuki |

## 実装状況（P1）

- [config.ts](../../mimamori_prototype/infra/cdk/config.ts): `resolveMimamoriStageConfig`で未定義stageを`Unknown stage`として合成時にエラー化（`Object.hasOwn`で`toString`等の継承名も拒否）。devへのフォールバックを廃止。
- [Makefile](../../mimamori_prototype/Makefile): `deploy`・`amplify-deploy`・`codecommit-connect`・`codecommit-push`は`STAGE`未指定・空でAWS操作前に停止。`diff`・`env`等の既定は従来どおり`dev`。
- 未定義stageでの`codecommit-push`は合成しないため事前チェックはなく、`mimamori-<stage>-source`のリポジトリ取得失敗で止まる（専用チェック用の追加スクリプトは置かない判断）。
- テストは既存[webmFinalizer.test.ts](../../mimamori_prototype/infra/cdk/test/webmFinalizer.test.ts)へ1件追加（既知3stageのstack名・prefix維持、未定義・継承名の拒否）。
- 検証: `tsc`成功、追加テストをホストで単体実行し成功、`make -n deploy`（STAGE無し）・`STAGE=`空で停止、`make -n diff`は従来どおり、`make diff STAGE=dev-suzukii`は`Unknown stage`で停止。CDKテスト全体（Docker）は未実行。
- README・setup_guide・CDK READMEを現行挙動（codecommit-pushは`HEAD`を`AMPLIFY_BRANCH`＝既定`main`へ送る）に合わせて更新。

## 実装状況（公開ブランチ運用・status、16時台）

内部設計の決定（16:1x、ユーザー回答）: 公開ブランチは従来どおりCDK（`CfnBranch`・`CfnDomain`）で管理し、切替もdeploy経由で行う。`PUBLISH=true`は追跡ファイルに未コミット変更があれば停止。切替中の数分の表示不可は許容。旧公開ブランチのAmplifyブランチ（固有URL・ビルド履歴）は削除されてよい（戻すときはそのブランチで`PUBLISH=true`）。通常deploy・diffでの`AMPLIFY_BRANCH`指定はエラー。

- [Makefile](../../mimamori_prototype/Makefile)のみ変更（新規ファイルなし）。
  - `diff`・`deploy`: stack出力`AmplifyBranchName`を読んで`amplifyBranchName`に渡す。stack未作成時のみ`main`。読み取り失敗（認証等）は停止。`AMPLIFY_BRANCH`・`CFN_BRANCH_OUTPUT`・`CDK_EXTRA_CONTEXT`内の`amplifyBranchName`はエラー（`AMPLIFY_BRANCH ?= main`は削除）。
  - `codecommit-push`: 現在のブランチを`HEAD:refs/heads/<同名>`へ通常push。detached HEADは停止。実行前にstage・stack・ブランチ・HEAD・未コミット有無・「公開更新／保存のみ／公開対象切替」を表示。
  - `PUBLISH=true`（`true`/`false`以外はエラー）: push → `amplify-deploy`（`PUBLISH_BRANCH`で新ブランチを指定）→ `aws amplify start-job --job-type RELEASE`。既に公開対象なら通常pushのみ。CFNは`CfnBranch`を置換し、ドメインを新ブランチへ移して旧ブランチを削除するため、旧ブランチの自動ビルドも止まる。
  - `make status STAGE=...`: アカウント、ローカルブランチ／HEAD、stackの公開ブランチ、Amplifyブランチと自動ビルド有無（公開対象と食い違えばWARNING）、ドメイン割当、最新3ジョブ、最終成功ジョブ。書き込みなし。
- 3環境のCodeCommitトリガーは全ブランチ対象（読み取り確認）。切替後の通常pushも自動ビルドされる前提。
- 検証: ガード（`AMPLIFY_BRANCH`・`CFN_BRANCH_OUTPUT`・`CDK_EXTRA_CONTEXT`・不正な`PUBLISH`・status時のSTAGE省略）が停止。`make status`をdev・dev2・dev-suzukiで実行し、いずれも公開`main`・ドメイン→main・自動ビルドmainのみ。ローカルbareリポジトリ宛てのpushで同名ブランチ作成と「保存のみ」表示、未コミット時の`PUBLISH=true`停止を確認。`make diff STAGE=dev-suzuki`で公開ブランチ`main`を読み取り、Amplify Branch・Domainに差分なし（差分はLambdaイメージのみ）。
- 未検証: AWS上での`PUBLISH=true`切替・戻し（V項目の公開切替系）。dev-suzukiで実施する。devの自動ビルド復旧も次回push時に確認。
- 注意: 従来`HEAD:main`で各ブランチの内容をCodeCommitの`main`へ送っていたため、ローカル`main`からの通常pushは非fast-forwardで拒否され得る。その場合はgitのエラーで止まり、強制pushはしない。

## 実装前の残確認・準備事項

15:42に上記の操作方針を確定。以下は追加範囲・内部設計・実施段取りの残確認であり、公開オプション方式の再選定ではない。上司確認・実装開始の指示まではコードを変更しない。

残り:

1. 読み取り系（`make diff`・`make env`）でも`STAGE`の明示を必須にするか。
2. 機能フラグをstage定義側へ移すか（P3のC1）、または今回は確認表示のみに留めるか。
3. 確定方針を満たす公開設定の保持・CloudFormation整合・失敗復旧・初回移行の内部設計（公開ブランチ運用節参照）。
4. 本件の作業ブランチ名と、mainへの統合の流れ。他メンバーへの手順変更（`STAGE`明示）の周知方法。
5. devの次の通常更新で自動ビルドを確認する担当・時期。復旧確認までは未検証として扱う。

## 調査の範囲

- AWSは`mimamori-dev`プロファイルで、CloudFormation・Amplify・CodeCommit・Route 53・CloudTrailを**読み取りのみ**。書き込み・デプロイ・push・ビルド実行はしていない。
- コードは未修正。ローカル`main`には未追跡の`docs/mimamori_flow.md`があるが本件とは無関係。

## 追記（11月17日 19:30）: deploy中のテスト停止

- 症状: `PUBLISH=true`等でdeployする際、`npm test`の途中（WebMテスト開始時）で応答が返らない。
- 原因: ホストにffmpegがないためCDKテストは全件Dockerの`--memory 512m --cpus 0.5`（録音Lambdaの512MBに合わせた制限）で実行される。先頭のCDK合成テスト（012で追加）がホストでも約550MBを使い、コンテナ内では約5分かかったうえ、同一プロセスの後続WebMテストがメモリ不足で15分以上終わらない。合成テストを除けば残り12件はDocker内25秒で成功。Gitや本件のpush変更とは無関係。
- 対応: `make deploy`の事前テストから合成テストのみ`--test-skip-pattern`で除外（ユーザー判断。ホスト実行案は不採用）。`npm test`では引き続き実行される。
- 併せて、新規コミットなしの`codecommit-push`は「No new commits ...; Amplify build was not started.」と表示して正常終了するよう変更。
