# mimamori_prototype 引き継ぎ要点

新しい作業セッションで最初に読む共通事項。障害経緯・コミット・検証結果は個別文書へ置き、実装・公開状況は対象ブランチとAWSの現在値で確認する。秘密値、実データ、会話全文はここに保存しない。

## 目的と主な機能

工場の設備点検・気づきを、現場の入力負担を抑えて蓄積するプロトタイプ。日常点検の省力化、兆候を確認するきっかけづくり、将来のAI支援と人による保全作業へのノウハウ継承が目的。完全自動点検を直ちに実現する製品ではない。背景は[プロジェクトの前提](../../mimamori_prototype/docs/project_background_and_premises.md)を参照。

- `modules/registration`: Next.jsの投稿・録音・点検・管理画面とAPI。
- `modules/ai-service`: ExpressのAI処理。`AI_PROVIDER=bedrock`ならローカル起動でもモデルはAWS上で動く。
- `modules/auth-amplify`: Cognito確認用UI。`modules/shared`と`modules/platform`は共通処理。
- 投稿本文・写真添付情報・録音IDは投稿レコード。音声、Transcribeの原文、Bedrockによる一次整形は別の成果物。エリアの日次AI要約と投稿ごとのAIアラーム判定も別機能。

## 環境と保存先

- 東京リージョンのstackは`MimamoriBackend-<stage>`。ドメインは`dev=record`、`dev2=record2`、`dev-suzuki=record-suzuki`（いずれも`mimamori.transbots.jp`配下）。stackが別でもDNSは共有する。現在はdev2が最も本番用途で使われている一方、devは共同利用の位置づけながら実態は個別環境に近い。運用上の扱いの優先度はdev・dev-suzuki > dev2。dev2に影響するAWSへの書き込み・デプロイは実行前に明示承認を得る。
- WSLのnpm workspaces、またはDocker Composeで開発する。AWS認証はCLI profileを使用し、アクセスキーを`.env`へ書かない。registrationとai-serviceは別プロセスで、それぞれの環境設定を使う。
- ページの実行場所、データ保存先、AI処理先は別設定。registrationの`AI_SERVICE_FUNCTION_NAME`はHTTP接続先より優先され、空なら認証付き`AI_SERVICE_BASE_URL`を使う。ComposeはLambda名を空へ上書きする。AWSデータを共有する場合は投稿・マスタ・要約のDynamoDBと録音のS3を同じstageへ揃える。
- Lambdaと同じ要約ジョブのローカル入口はai-serviceの`POST /events`。通常のHTTP手動要約とは入力収集経路が異なる。設定名もregistrationの`DYNAMODB_AREA_MONITOR_TABLE`とai-serviceの`AREA_MONITOR_TABLE`で異なる。ローカル実行でもAWSへの書き込み・課金が発生し得る。
- `make env`は空欄補充ではなく、保存先・Cognito接続先等をまとめてAWSへ切り替える。公開や定時要約を止めても、録音完了・原文作成のS3通知による自動処理は止まらない。

## 改修と検証の原則

1. Gitブランチ・HEAD・未コミット／未追跡ファイル、stage、AWS profileを確認する。ブランチはソース、stageは反映先であり、自動連動しない。公開版はAmplifyのコミットと照合する。
2. 変更に近いテストから検証する。AIの生成文だけでなく実際の入力を確認し、AWS調査では本文・個人情報を出さない。実環境の書き込み・AI再実行・ファイル削除は許可範囲を確認する。
3. deploy前に対象ブランチのstage定義を確認する。deploy・CodeCommit操作は`STAGE`の明示が必須で、未定義stageはエラーになる（016で対応。`diff`等の既定stageは`dev`）。同じstage・機能フラグ・ドメイン指定で`make diff`を確認してからdeployする。
4. `make deploy`は作業ツリーからLambdaを更新し、`make codecommit-push`はコミット済みHEADを対象CodeCommitの追跡ブランチへ送る別操作。送信先・履歴書換オプションを確認し、ソースを揃え、Amplifyビルドと公開画面も確認する。

## 作業量・コンテキスト・テストの方針

- この共通要点と個別イシューの二層構造を維持する。個別イシューは現在地・今回の対象・関連節を先に読み、毎回全文や解決済みの経緯を読み直さない。参照先のコードも必要な範囲へ絞る。
- 012のP0〜P4は既存イシュー内で継続し、現時点では別の報告書・経緯書を増やさない。記録は決定・結果・未解決点を短く追記し、会話全文や成功ログを転記しない。
- 一回の作業の変更範囲・完了条件を短く示す。大きな追加設計、長時間の試行錯誤、広範な検証が必要になったら、実行前に範囲を分割してユーザーへ相談する。無関係な探索や不要なサブエージェントを増やさない。
- 回帰テストは保持し、既存の機能別テストへ統合する。変更に近いテスト・型チェックを優先し、全体検証は影響範囲や統合時の必要性に応じて実施する。同じコード・実行条件で成功済みの検証を理由なく繰り返さない。
- 成功時は件数と結果だけを扱い、失敗時は該当エラーと必要な周辺だけ読む。検証環境・終了コードを確認し、実際に利用するコマンドで動くことを確かめる。テスト省略や失敗の隠蔽で作業量を減らさない。
- セッション切替時は現在地・決定・残作業・次に必要なファイルを短く引き継ぐ。クレジットや所要時間の厳密な上限を保証せず、作業範囲と不要な読み込み・再実行を抑える。

## 調査先・詳細

- デプロイ履歴はCloudFormationとAmplify、実行ログは処理元のターミナルまたはCloudWatch Logs。Route 53の操作履歴はCloudTrailの`us-east-1`で確認する。
- 接続設定・要約経路・ログの見方は[セットアップガイド](../../mimamori_prototype/docs/setup_guide.md)、現行フローは[シーケンス図](../../mimamori_prototype/docs/current_sequence_diagrams.md)を参照。

## 現在の調査入口

- 録音012: 現在地・次の検証は[計画書](012_RecordListPage-PlayFailure-TextReFormat.md)、発生した問題・解決方針・実装と公開先の確認結果は[イシューレポート](012_issue-report-1.md)を参照。第1〜3段の基本操作は`dev-suzuki`でユーザー確認済み、未確認事項は計画書に集約。ローカル／AWSの接続先とdeployの区別は[セットアップガイド](../../mimamori_prototype/docs/setup_guide.md#ローカル実行時の接続先を選ぶ)へ。
- 一次整形欠損・不正時の原文フォールバック、関連DNS事故と復旧: [013_failure-of-AIsummaraization.md](013_failure-of-AIsummaraization.md)。
- makeによるデプロイ・公開コマンドの安全化（未定義stageのdevフォールバック、`STAGE`省略、devの自動ビルド不発）: [016_Deployment-Command.md](016_Deployment-Command.md)。STAGE必須・未定義stageエラー、同名ブランチpush・`PUBLISH=true`切替・deploy時の公開ブランチ維持・`make status`を実装済み（未コミット、AWS上の切替は未検証）。
- 録音投稿の業務内容の説明: [017_Recording-Details.md](017_Recording-Details.md)はユーザー判断でクローズ。報告は[017_issue-report-1.md](017_issue-report-1.md)。見出し＋開閉式の業務発言抜粋（案C）はdev-suzukiで表示確認済み。長い録音の生成失敗修正と管理者向け個別再作成はコミット済みだが、デプロイ・実環境での確認は未確認。一次整形全文が一般ユーザー向けAPIに含まれる問題とTranscribeカスタム語彙は別途扱う。
- 無音・発話なし録音の状態を要約に渡す修正: [021_Transcription-Failure-for-Silent-data.md](021_Transcription-Failure-for-Silent-data.md)。既存状態を要約入力・プロンプトに反映し、main統合・ユーザー検証完了により11月16日にクローズ。アラーム・深掘り等の処理変更は対象外。
