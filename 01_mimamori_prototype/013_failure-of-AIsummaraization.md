# 013: 一次整形欠損による日次AI要約停止と対応記録

更新日: 2026-10-28。初回調査は10月21～22日。観測事実、決定した仕様、実施済み作業と未確認事項を区別して引き継ぐ。

## 現在地

- **原因特定・フォールバック修正・AWS非接続の自動検証は完了。** 修正本体とアプリ内ドキュメントは`1eb1277`（10月28日16:11、作業ブランチ`#13_fix-1_AI要約機能修正`）。ブランチを替えると修正がない場合があるため、実装の存在はコミットとコードで確認する。
- **修正版を使った実環境の欠損・不正ファイル検証結果は、本書では未確認。** 実環境での要約実行・S3ファイルの退避／復元・デプロイ後の確認はユーザーが行う。デプロイ履歴の存在だけを修正版の動作確認とはみなさない。
- dev2への修正版適用、旧録音9件の再整形、実証データの検証環境への複製は、この対応で実施・確認していない。
- 作業中に起きた**dev用DNSの消失は、別件として原因を確認し、10月28日18:24に復旧済み**。未定義stageのフォールバックを拒否する再発防止策は未実装。

## 当初の障害と処理の境界

- 発端は東京リージョンの実証環境`MimamoriBackend-dev2`。AI Lambdaは`mimamori-dev2-ai-service`、主なロググループは`/aws/lambda/mimamori-dev2-ai-service`。初回調査時の公開Amplify追跡ブランチはCodeCommit `mimamori-dev2-source`の`v2_20261011ver`。
- 録音チャンクは録音完了時に音声となり、Amazon Transcribeが録音単位の`transcripts/<recording_id>/transcript.json`をS3へ出力。S3のObjectCreated通知を受けたAI LambdaがBedrockで発話単位の一次整形を行い、`cleaned.json`と`cleanup-status.json`を作る。
- dev2の定時要約は、設備エリアの投稿・文字起こし・管理職コメント等を入力としてBedrockを呼ぶ。`area-monitor`のスケジュール設定をEventBridgeが10分ごとに確認する。要約の入力に写真画像そのものは直接含まれない。
- 障害時の公開版は、整形が有効で原文はあるが`cleaned.json`がない録音に遭遇すると「一次文字起こし整形が完了していません。」を投げた。この例外はエリア単位で分離されず、ジョブ全体を失敗させる。失敗後は当日の実行claimが解放されるため、繰り返し実行・失敗する。
- 初回調査時の公開コミットは`af926667e9d74dfc9af26df226be803f033ccb12`。10月27日に比較したローカルHEAD `de35c6d`でも、要約ジョブ・生成処理・手動実行API・一次整形選択処理に欠損対策は入っていなかった。

## 確認できた時系列（JST）

| 日時 | 確認した事実・対応 |
| --- | --- |
| 2026-08-18 | 最初に要約を止めた録音2件の`transcript.json`が作成された。両件とも`cleaned.json`と`cleanup-status.json`は存在しない。 |
| 2026-09-25 14:28 | dev2のCloudFormationで、原文作成時にAI整形Lambdaを呼ぶS3通知が追加された。既存オブジェクトへの通知は遡及しない。 |
| 2026-10-18 22:53～22:54 | Amplifyビルド成功、dev2のAI Lambda更新完了。公開コードには「整形が有効なら未整形原文で要約を失敗させる」条件が含まれる。 |
| 2026-10-18 22:59:57、23:01:00 | 上記8月の録音2件で最初の整形待ちエラー。以降、翌日以降も再試行で発生。 |
| 2026-10-19 09:58:26 | 別の一次整形でAI応答をJSONとして解析できず`SyntaxError`が1件発生。10月18日からの継続停止より後のため、最初の発火点ではない。 |
| 2026-10-21 14:38 | dev2の整形設定`CONFIG#TRANSCRIPT_CLEANUP_PROMPT.enabled`が`false`に変更された。調査では変更していない。以降、整形待ちエラーは観測されず、有効6エリアの要約最新版が21日分へ更新された（全7エリア中1エリアは無効）。 |
| 2026-10-22～28 | 原文へのフォールバックを採用する方針へ変更。当初検討した要約末尾の注記は取りやめ、最終的に欠損・不正の理由を運用ログだけへ出す仕様に決定した。 |
| 2026-10-28 修正前 | ユーザーがdev-suzukiの整形結果を意図的に欠損させると、公開側は従来の例外で失敗。一方、AWSの同じ投稿・録音を参照するローカルHTTP手動要約は成功したが、該当録音の原文を入力しない経路だった。 |
| 2026-10-28 実装時 | AWSに接続しないテストで従来例外を再現してから修正。関連63テスト、registration・ai-serviceの型チェック、差分の空白チェックが成功した。 |
| 2026-10-28 16:11 | 修正本体とドキュメントを`1eb1277`へコミット。追加テスト3ファイルは引き継ぎ時点でも未追跡であり、別途追加コミットが必要。 |

時刻のある行はJST。デプロイ作業に伴うDNS変更は後述する。

## 原因の整理

最初にエラーへ出た録音は`6276b8c2-39f7-43d3-b646-cf8c95bfaac0`（原文のS3更新時刻 2026-08-18 06:02:05 UTC）と`3a6ef86e-ef3b-4544-9f00-4480beb0bceb`（同日 05:42:07 UTC）。いずれもIDでの照合であり、音声や本文は開いていない。

最初の2件は特異な投稿というより、**整形処理が導入される前に作られた原文**。ログで要約の整形待ちエラーに登場した録音は計9件で、いずれも8～9月作成。9件すべてで原文は存在するが、`cleaned.json`と`cleanup-status.json`がない。新規録音については10月18～21日にも整形完了ログがあるため、一次整形システム全体が停止したわけではない。

直接の障害は「旧データを未整形として検出」したこと**だけ**ではなく、**未整形1件の例外でエリア要約全体が止まる仕様**と組み合わさったこと。dev2公開版の`primaryTranscriptRecords`が整形有効時に例外を投げる。最初のエラーが更新完了の約5分後に発生しており、デプロイと旧録音の組み合わせが発火点という説明が観測事実に合う。ただし、当日の各デプロイ操作の意図や、その時点の管理者設定変更履歴は未確認。

10月19日の`SyntaxError`は`parseCleanedSegments`でAI応答のJSON解析時に起きた別の失敗。モデルの実際の応答本文は確認・保存していないため、なぜ不正なJSONになったかは未確定。この1件を修正しても、古い9件の欠損は解消しない。

## ローカルで再現しなかった理由と入力範囲

保存先が同じでも、通常のHTTP手動要約とLambda用ジョブでは入力収集の入口が異なった。

| 修正前の経路 | 原文あり・整形有効・整形結果欠損の扱い |
| --- | --- |
| Lambda用`runAreaDailySummaryJob` | 例外を投げて停止 |
| ローカル画面 → registration → `/v1/area-daily-summary` | `getPrimaryRecordingTranscript`が`null`を返し、該当録音を「文字起こし待ち」として要約を続行 |

ローカル側の成功は原文フォールバックの成功ではなかった。生成文に異常事象が出ないことだけではAIによる省略と区別できないため、修正検証では**モデルへ渡す入力に原文が含まれること**を確認した。

要約はエリアに紐づく投稿・録音から収集する。S3内の全録音を列挙するのではない。Lambda用ジョブは最新最大200投稿から本文・発話・CSV更新通知を作り、最新200レコードに絞った後、管理職コメント最大100件を追加する。所属設備名・管理者の要約方針も入力に含める。日付による当日限定ではないが、全履歴を無制限に渡すわけではない。音声・写真画像・CSV測定値・過去の要約本文を直接入力する処理ではない。

## 決定した修正仕様と実装

録音ごとに次を判定する。整形処理中・失敗後・導入前の録音という理由では区別しない。

| 状態 | 要約での扱い |
| --- | --- |
| 整形有効、正常な整形結果が現在の原文ETagに対応 | 整形結果を使用 |
| `cleaned.json`が存在しない | 原文を使用し、WARNログ |
| JSON破損、空の内容、形式不正、対応情報なし／不一致 | 原文を使用し、ERRORログ |
| 正常な整形結果で全発話が空 | 空の結果を尊重し、原文を復活させない |
| 整形無効 | 従来どおり原文を使用し、切替警告は出さない |
| S3の権限・通信エラー、原文の解析失敗 | 要約失敗。切替成功として隠さない |
| 原文が未生成 | 従来の文字起こし未取得扱い |

原文への切替は、原文を正常に取得・解析できることが前提。**要約本文への注記、画面への警告、通知用の保存項目は追加していない。**

- [共通の選択・ログ処理](../../mimamori_prototype/modules/shared/src/transcriptCleanup.ts): 欠損と内容不正を区別し、原文との対応確認を共通化。
- [Lambda用ジョブ](../../mimamori_prototype/modules/ai-service/src/routes/areaDailySummaryJob.ts): 原文のETagを保持し、原文／整形結果を録音単位で選択。既存の時系列変換と保存を再利用。
- [registrationの文字起こし取得](../../mimamori_prototype/modules/registration/lib/recordingTranscript.ts)、[入力収集](../../mimamori_prototype/modules/registration/lib/areaMonitorData.ts)、[手動要約API](../../mimamori_prototype/modules/registration/app/api/admin/area-summaries/route.ts): 要約専用の取得を追加。表示用の既定動作は維持し、要約経路では取得障害を握りつぶさない。
- 両経路そのものは統合していない。写真コメント・CSV更新・スレッド返信等の既存の入力範囲差、件数上限、日別文字起こし表示、スケジュール、保存形式、プロンプトは変更していない。一次整形モデルのJSON生成失敗の根本修正や旧録音の後追い整形も対象外。

ログの目印は`[area-summary-transcript]`。録音ID・エリアID・実行経路・切替理由を記録し、本文は出さない。不正整形のERRORログがあっても、原文で完了すれば要約は成功である。

| reason | 意味 |
| --- | --- |
| `missing_cleaned` | 整形ファイルなし |
| `invalid_json` / `invalid_format` | JSON解析不可／形式不正 |
| `missing_source_etag` / `source_etag_mismatch` | 対応情報なし／現在の原文に不一致 |

HTTP手動要約の切替ログはregistrationのターミナル、ローカル`/events`はai-serviceのターミナル、クラウド実行はAI LambdaのCloudWatch Logsで見る。[セットアップガイド](../../mimamori_prototype/docs/setup_guide.md#ai要約の実行経路とログ)に詳細とコマンドを記載した。

## 検証結果と残る実環境確認

自動検証ではS3・DynamoDB・Bedrockとの通信をテスト用応答へ置き換えた。原文の事象・時刻・設備名がモデル入力へ入り、注記なしの要約を保存すること、整形済みとの混在、空の正常結果、障害伝播、通常表示の維持を確認した。AWSのAI呼び出しや実データの削除は行っていない。

追加テストは以下の3ファイル。既存のタイムライン・文字起こし・接続先選択・整形pollingテストと合わせて63件成功。**引き継ぎ時点ではこの3ファイルがGit未追跡のため、`1eb1277`だけのpushには含まれない。**

- [Lambda用ジョブのテスト](../../mimamori_prototype/modules/ai-service/test/areaDailySummaryJob.test.ts)
- [HTTP側入力収集のテスト](../../mimamori_prototype/modules/registration/test/areaSummaryTranscript.test.ts)
- [共通選択ルールのテスト](../../mimamori_prototype/modules/registration/test/summaryTranscriptSelection.test.ts)

今後の確認は次の順で行う。

1. 実行ブランチ・HEAD・公開コミットを確認し、テストも追跡する。ローカルの修正だけではデプロイ済みLambdaは変わらない。
2. 検証専用録音で原文・metadataが存在することを確認し、`cleaned.json`だけを退避して欠損状態を作る。`transcript.json`、`metadata.json`、**`completed.json`は削除しない**。`cleanup-status.json`の削除は不要。
3. 整形設定は有効のまま、処理・再試行の完了を確認してから試験する。自動再整形でファイルが再生成されないことに注意する。
4. ローカル画面のHTTP手動要約に加え、ai-serviceの認証付き`POST /events`へ`{"schema_version":1,"operation":"area_daily_summary","force":true}`を送り、Lambdaと同じジョブも検証する。後者はAWSを読み書きし、全有効エリアを更新し得る。
5. デプロイ後のクラウドでも同条件を確認する。受付のHTTP 202だけでなく、ログと要約生成日時を確認し、試験用ファイルを復元する。実データの複製・dev2変更は別途許可が必要。

10月22日時点ではdev-suzukiの定時要約EventBridgeルールはユーザー操作により`DISABLED`だったが、現在値は再確認する。定時実行や公開を止めても、録音完了・原文作成のS3通知による自動処理までは停止しない。

## 関連事故: dev用DNSの消失と復旧

### 確認した事実

要約のフォールバック処理とは別に、デプロイ設定による共有DNSへの影響が起きた。10月28日にRoute 53のCloudTrail、東京リージョンのAmplify・CloudFormationの履歴を読み取り照合した。

| 日時（JST、2026-10-28） | 確認した操作 |
| --- | --- |
| 16:20:47 | `MimamoriBackend-dev-suzuki`の更新開始 |
| 16:21:33～36 | `record-suzuki`のCNAMEを削除。dev-suzukiのAmplifyドメイン設定を`record`へ変更し、`record.mimamori.transbots.jp`をdev-suzukiの配信先`d3m2nf6l30n6ou.cloudfront.net`へUPSERT |
| 17:03:21 | dev-suzukiを再度更新 |
| 17:03:51～53 | Amplifyの設定を`record-suzuki`へ戻す操作に伴い、`record`のCNAMEを削除し、`record-suzuki`を再設定 |
| 17:48 | devスタックの更新は完了したが、その後の確認でも`record`のDNSレコードは欠損していた |
| **18:24:28** | ユーザーの復旧許可後、devのAmplify指定先を確認し、欠損した`record`のCNAMEだけを`CREATE`で復旧。TTL 500秒、接続先`dnaei10sol1hz.cloudfront.net` |

削除元はCDKのCloudFormation実行ロールで、Route 53の手動削除ではなかった。削除イベントIDは`bb13de9f-fa3b-4582-8568-cff1bbe16799`、Route 53変更履歴の確認リージョンは**`us-east-1`**。Amplify・CloudFormationの照合先は`ap-northeast-1`。

devスタック丸ごとの上書きではない。未定義stageでも対象スタック名は`MimamoriBackend-<指定stage>`のままだが、テンプレートだけdevへ戻るため、dev用サブドメイン`record`が別環境へ混入し得る。今回の操作はこの説明と一致するが、当時の実行ブランチ・コマンド引数そのものまではCloudTrailで確定していない。

### 復旧結果と未対応

復旧変更IDは`/change/C02628273600JV756CJ4X`。Route 53の`INSYNC`、公開URL `https://record.mimamori.transbots.jp/`のHTTP 200・TLS証明書検証成功を確認した。dev-suzuki・dev2のDNS値は変更していない。ホストゾーン全体の削除ではなく、dev用CNAMEの消失だった。

**未定義stageの拒否・stage別ドメイン設定の固定は未実装。** 再デプロイ前には対象ブランチのstage定義とドメインを確認する。dev-suzukiでは`record-suzuki.mimamori.transbots.jp`を明示し、同じstage・機能フラグ・ドメイン指定で`make diff`を確認してからdeployする。単なる再デプロイをDNS復旧手順の代わりにしない。

## 調査・変更範囲

初回dev2調査はCloudFormation・Amplify履歴、CloudWatch、設定、生成日時、S3の有無・更新日時の読み取りのみで、本文・音声は表示していない。その後の実装はローカルソース・テスト・ドキュメント。ユーザーによる再現操作と、アシスタントによる検証を混同しない。今回アシスタントが行ったAWS書き込みは、明示許可後のdev用CNAME復旧であり、AIジョブ実行・S3削除・デプロイではない。

## 初回調査の対象録音

| 録音ID | 投稿ID | エリアID | 投稿日時(JST) | 投稿者ID |
| --- | --- | --- | --- | --- |
| 3a6ef86e-ef3b-4544-9f00-4480beb0bceb | 2a146ade-7d81-4b3b-9a00-3812c6c68c77 | area_01 | 2026/8/18 14:41:58 | toppan-user1 |
| d0f42c87-afbd-468d-9322-70f362d9cb51 | 7cb2fbf8-afa4-4f0a-a82f-c77c01725f24 | area_01 | 2026/9/7 9:50:41 | toppan-user2 |
| d08a00b8-d668-403a-abfc-73acc71dd205 | 08f4f7e0-918c-4fb3-8c73-2d2bd4a8abb7 | area_01 | 2026/9/6 20:50:59 | toppan-user2 |
| 6276b8c2-39f7-43d3-b646-cf8c95bfaac0 | 8c6d0df5-df22-4b15-b2aa-3d7672e1f0b0 | area_01 | 2026/8/18 15:01:25 | toppan-admin |
| e36fe988-5ff0-4315-afcf-71365f893caf | 8c3f014f-6749-4218-8036-d7d1b14d37d6 | area_01 | 2026/9/24 9:43:25 | toppan-user1 |
| aa8eed7c-08be-4259-a9d0-9173e7d742fa | 02bf4243-adec-469f-ac52-13f49ae49eee | area_01 | 2026/9/6 19:19:53 | toppan-user2 |
| 8e6707ba-91ff-4316-97db-66c8be90b62f | b033d37c-44b6-40a5-b63b-720515fba216 | area_01 | 2026/9/24 9:43:53 | toppan-user1 |
| e2f232f4-358b-46b7-909d-5b1cc1d709bd | 79f3c4af-99ee-4ce6-a273-71e333fd3079 | area_01 | 2026/9/6 20:56:10 | toppan-user2 |
| ecd257aa-7d99-4667-b163-46788fcc8447 | 39a5c357-8039-49a3-a8d4-3baacba09d6d | area_01 | 2026/9/7 9:29:07 | toppan-user2 |

対象録音: 9件、対応投稿: 9件
