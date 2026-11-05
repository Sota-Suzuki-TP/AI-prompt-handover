# 012: 録音の再生・シーク改善と個別操作の拡充

更新日: 2026-11-05。次セッションは「現在地」「第2段の残作業」「次セッションの進め方」を読み、完了済みの詳細は必要時だけ参照する。

## 現在地

- **第1段（WebM保存改善、P0〜P4）は実装・ローカル検証を完了し、ユーザーが公開先でも再生時間表示・シーク成功を確認した（11月4日17:01報告）。** 実AWSの障害復旧・60分録音の資源評価まで完了した意味ではない。
- **第2段の取得障害は`dev-suzuki`で復旧を確認（11月5日、ユーザー報告）。** 録音一覧のWebMで再生・シークバー・±10秒・音量表示が動作し、録音ページから投稿したMP3も録音一覧で同じ操作が動作した。端末／ブラウザの種類、MP3読み戻しのバイト数・SHA-256一致、録音ページ内の再生、センサー比較などはこの報告だけでは確認済みにしない。
- 原因は音声APIの302転送先S3に`Access-Control-Allow-Origin`がなく、録音一覧のfetchがCORSで拒否されたこと。fetch→Blobと直接再生用302を維持し、カスタムドメインのあるstageの録音S3バケットに、そのstageのオリジンからのGET/HEADとRangeヘッダーだけを許可した。`dev-suzuki`にはユーザーが手動デプロイ済み。他stageへの反映は未確認。APIの認証・本人／管理者判定と非公開S3は変更していない。
- CDK変更はコミット`c23bbdd`（`ENABLE_RECORDING_FINALIZATION`のMakefile既定値もユーザーが意図して`true`へ変更）。既存infraテスト1件とCDK型チェック成功。Amplify公開版のコミット照合は未実施。未追跡`docs/mimamori_flow.md`は無関係なので触らない。
- **保留症状**: トップページで、おそらく再生準備前に再生を押すと、その後も再生できなくなるとの報告。状態・原因・復帰手順は未確定。ユーザー判断で今回は保留とし、第2段の一覧では同様に操作不能にならないことを検証する。
- 音声再生はシステム管理者向けとのユーザー説明あり。今回権限は変更せず、将来の閲覧権限定義は第3段で確認する。

## 第2段の残作業

- **現行のfetch→Blob→Object URLを維持**する。直接再生化・API中継・WebM生成パイプラインの変更は今回不要。カスタムドメインのないstageや別オリジンのローカル接続は今回のS3 CORSの対象外。他stageへ展開する場合はstage・機能フラグ・ドメインを合わせたdiffを確認し、クラウド変更はユーザーが実施する。
- [録音一覧プレイヤー](../../mimamori_prototype/modules/registration/components/RecordingGroupPlayer.tsx)は単一区間の再生・シーク・±10秒・音量表示が公開先で動作。残りは区間境界／録音なし区間、準備中・failed区間の理由表示と次の再生可能区間へのスキップ、取得・解析失敗後の再操作、polling・生成job更新時のキャッシュ／Object URL解放を確認する。次がなければ理由を表示して停止し、完了後に勝手に戻らない。
- 録音画面の[CurrentSessionRecordings](../../mimamori_prototype/modules/registration/components/CurrentSessionRecordings.tsx)、[センサー比較](../../mimamori_prototype/modules/registration/components/SensorRecordingTimeline.tsx)、[MP3読み戻し](../../mimamori_prototype/modules/registration/lib/recordingUploadClient.ts)は個別に確認する。MP3の一覧再生成功だけでアップロード後のバイト数・SHA-256一致を確認済みとは扱わない。
- 保存実時間`duration_ms`と音声のメディアDurationは別物。[recordingPlayback](../../mimamori_prototype/modules/registration/lib/recordingPlayback.ts)の実時間軸を維持し、シークは有限の実メディア範囲で`currentTime`・`seeked`・再生進行を確認する。希望位置の表示だけで成功扱いにしない。旧WebMの未再生位置へのシークは新規WebMと同等と仮定しない。
- 必須確認端末はWindows Chrome／Android Chrome／iPhone Safari。端末不明の今回のユーザー確認とは区別する。新規WebM・旧WebM・MP3、本人／管理者、S3／local、再生・停止中の±10秒、連打・通信断・認証切れ・解析失敗など、未確認ケースは必要な範囲に分けて検証する。新規WebMのシーク位置は期待値±0.5秒と再生進行を基準とし、欠損区間は期待位置を別に定める。
- 対象外: 「文字起こし・時系列」ペインの改造、第3段の個別操作・権限定義、トップページの保留症状、既存音声の一括補修、波形UI自体の刷新。ペイン改造の要件は復旧後に相談する。

## 次セッションの進め方

1. [共通要点](READNE.md)と本書の現在地・第2段の残作業を読み、ブランチ・HEAD・未コミット／未追跡ファイルを確認。第1段の成功ログを再読しない。
2. 公開先で確認済みの一覧・MP3基本操作は繰り返さず、録音画面・センサー比較・MP3読み戻しの一致判定と、区間切替・障害復帰を一回の作業単位に分けて検証する。残った不具合だけアプリコードを修正する。取得方式や権限は変更しない。
3. 修正時は近接する既存テストとregistration型チェックを優先し、実メディア・3端末の確認済み／未確認を区別する。アプリ側だけならinfra／FFmpeg／Docker／CDKを理由なく再実行しない。コミット・push・AWS操作は無断で行わず、クラウド変更はユーザーが行う。

## 原因調査・完了済み第1段の要点

### 元の2問題と採用方式

- 初回症状は、投稿側では再生できるが事前に`0:00 / 0:00`、録音一覧では`Failed to fetch`で再生不能というものだった。前者はWebMのDuration／Cues／SeekHead欠落と旧`preload="none"`、後者はS3へのfetch時のCORS拒否。後者は11月5日に公開先の録音1件でブラウザのCORSエラーを確認し、第2段の限定CORSで復旧した。
- `003807d`（9月28日）が音声APIの署名URL・302導入。10月のTranscribe Streamingは別経路で、リアルタイムPCM送信と保存用WebMを混同しない。再生に文字起こし・AI処理は不要。
- 10月30日にC案（専用Lambdaで連結・索引付きWebM生成）を採用。Next.js同期処理／Next.js連結＋Lambda補正は投稿待ち・長時間制約が残るため不採用。補正はコンテナ再多重化で、音声の再エンコード・内容変更ではない。
- 実サンプルは[71a90d38-febd-4510-80a3-e0080c42b7df](../../../data/mimamori/recordings/71a90d38-febd-4510-80a3-e0080c42b7df/)。録音IDであり投稿IDではない。元1,520,952 bytes・壁時計94.679秒、完成1,521,536 bytes・メディア94.499秒。19 Cuesと1,575パケットの内容・PTS・長さ一致を確認。最後のBlobEvent.timecodeを総時間の代用にしない。

### P0〜P4の到達点

| 段階 | 実装・検証の要点 |
| --- | --- |
| P0 | [共通コア](../../mimamori_prototype/infra/cdk/lambda/recording-finalizer/webm.ts)・CLIを作成。FFmpeg `-copyts -c:a copy -cues_to_front 1`。サンプル差替えで投稿側の時間・シークをユーザー確認 |
| P1 | `completed`は原データ保存済み。任意の`audio_preparation`でqueued／processing／ready／failedを区別し、未準備の取得・文字起こし開始を抑止。旧metadataは従来経路 |
| P2 | S3の入力version・サイズ・SHA-256を固定→metadata条件更新→世代別依頼保存→SQS受付。Lambdaは`audio.<job_id>.webm`→ready metadata→`completed.json`の順に確定。リース・CASで重複／旧世代／削除競合を保護 |
| P3 | 投稿・録音画面・一覧・drawerの状態表示／polling／本人再試行。文字起こしOFFでも生成状態を表示。旧録音で発生したReact重複keyは接頭辞分離で修正し、ユーザーが警告消失・Streaming復旧を確認（遅延との因果は未確定） |
| P4 | 依頼保存・SQS受付失敗からの再受付、新世代復旧、原チャンク保持、2録音並行、重複・旧世代・通知失敗・削除競合・期限切れ／DLQをローカル検証。infra 11件・録音関連47件・型チェック成功 |

- P4ブラウザは実部品＋模擬APIで、準備中→完成、失敗→受付エラー→再試行→完成、受付中操作抑止、他人の操作非表示、旧録音表示を確認。音声通信は遮断しており、実音声検証ではない。再受付の保存処理と生成処理も別テストで契約を確認している。
- ユーザーはローカル新規録音→AWS生成→時間表示、さらに公開先の再生・シーク成功を確認済み。P4で本体コードの追加修正は不要だった。main取り込み時の接点検証・型チェック阻害は解消済みで、過去の一時エラーを現状の問題として引き継がない。
- 合成60分・128kbps・720分割は元約58.9MB、Docker 512MiB／0.5CPUでコア約4.87秒・CLI約6.39秒・コンテナピーク約189MiB。ネットワークを含まないローカル計測で、AWS性能保証ではない。60分は運用目安で自動停止は未実装。

### 運用契約・第1段の未確認事項

- stageは`dev-suzuki`、profileは`mimamori-dev`。finalizerは`ENABLE_RECORDING_FINALIZATION=true`を維持。通常キューURLを`RECORDING_FINALIZER_QUEUE_URL`へ設定し、DLQ URL・ARNは入れない。`make env`／`env:local`で他の保存先・AI接続を一括変更しない。
- キュー未設定時は従来保存。非同期化は新規・非空WebMのみで、MP3等と旧録音は勝手に変換しない。ローカルアプリでもS3保存ならAWS SQS／Lambdaを利用し、純粋なlocal backend用ワーカーは未実装。
- 本人用`POST /api/recordings/<id>/finalization`はfailed→新世代、queued→同じ依頼の再送、期限切れprocessing→再受付。有効リース・ready・旧録音の再実行は拒否。原チャンクは保持する。
- Lambdaは512MiBメモリ・512MiB一時領域・5分・同時実行2、入力128MiB／出力130MiB。SQS／DLQ保持14日、visibility timeout30分、最大受信3回。監視アラームの通知先は未設定。
- **残る実環境検証**: 実SQS再配信／DLQ到達・強制タイムアウト・ブラウザからの失敗再試行、実端末の中断＋通信断復旧、60分の転送／資源／処理時間。metadata確定後・依頼保存前の端末離脱は再受付で修復できるが、全queuedの自動走査はない。
- 実行イメージはNode 22／Debian／FFmpeg 5.1.9／RIC 3.3.0。RIC 4.0.2はローカル呼出しでクラッシュし3.3.0へ固定。FFmpegの配布条件・依存監査・更新は運用課題。ホストにFFmpegがない場合、infraの既存テストランナーはDockerへ自動切替し、失敗を省略しない。
- 詳細契約・環境設定・テストコマンドは[録音保存ガイド](../../mimamori_prototype/docs/recording_storage.md)、生成CLIと検証Dockerは[録音検証ツール](../../mimamori_prototype/tools/recording-validation/README.md)を参照。テスト保持・必要範囲だけの実行などの共通方針は[共通要点](READNE.md)へ集約する。

## 第3段: 個別操作の要望（未定義・今回対象外）

- 自由なプロンプトで一次整形を再実行し、既存の整形を上書きする。
- 再整形に使ったプロンプトをデフォルトへ適用する。
- 非adminは一次整形テキストだけ、adminのみ文字起こし原文と音声を閲覧・再生するという要望。システム管理者等のロール、現状の右ペイン・再整形・本人削除・一覧公開範囲と合わせて要件確認する。
