# taskcraft-session-space

MuseがGMを務めるソロTRPGセッション用スペース「TaskCraft セッション」を、ほかの人のMuseが自分の環境に再構築するためのスキルパッケージです。スペースそのものを移す公式手段がないため、作り方・GM指示・アクション仕様・初期データをスキルとして配り、各自のMuseに作らせます。

## 使い方

自分のMuseにこのフォルダ（またはzip／GitHubリポジトリ）を渡して、次のように頼んでください。

「このスキルパッケージを読んで、TaskCraftセッションのスペースを作って。SKILL.mdの手順どおりに、referencesの作り方指示文とアクション仕様で構築し、シナリオは最初は登録せず、空の状態で。最後に検証チェックリストで確認して」

シナリオの追加は、zipなどのアーカイブを会話で渡す形が主経路です。たとえばGoogle Driveにシナリオのzipを置いて、自分のMuseに「Driveにあるこのシナリオを登録して」と頼むと、取得・検査・展開・目録登録まで行います。本文と秘匿はGMの作業場所にだけ置き、スペースには目録だけが入ります。形式と手順は `references/scenario-import.md`、manifestの見本は `assets/manifest.example.json` です。

## 中身

- `skills/taskcraft_session_space/SKILL.md`：構築とGM運用の手順
- `skills/taskcraft_session_space/skill.yaml`：スキルのメタデータ
- `skills/taskcraft_session_space/references/build-instructions.md`：構成・機能・表示・運用の本体指示（失敗履歴つき）
- `skills/taskcraft_session_space/references/gm-instructions.md`：GMタスクに渡す指示文の全文
- `skills/taskcraft_session_space/references/action-spec.md`：スペースが公開するアクションの入出力
- `skills/taskcraft_session_space/references/scenario-import.md`：zip等のシナリオアーカイブを会話から登録する手順と形式
- `skills/taskcraft_session_space/references/voice-synthesis.md`：読み上げMP3の合成と自動再生の設計
- `skills/taskcraft_session_space/references/verification-checklist.md`：再構築後の確認項目
- `skills/taskcraft_session_space/references/distribution-notes.md`：共有・公開・独立Web化との比較メモ
- `skills/taskcraft_session_space/assets/seed-scenarios.json`：サンプルシナリオ2本の目録例（自動登録はしない。取込時のmanifest作成の参考）
- `skills/taskcraft_session_space/assets/manifest.example.json`：シナリオアーカイブのmanifest見本

## 前提と注意

- シナリオ本文と秘匿はこのパッケージに含まれません。スペースのDBにも入れず、GMが自分の作業場所で読む形にしてください。
- 音声はGM側でirodori-cpuを動かせることが前提です。実行ファイルの場所や声設定は環境ごとに違うためパッケージには含めず、`references/voice-synthesis.md` の環境確認手順で確定します。使えない環境では音声なしでも進行できます。
- 読み上げは、自動再生できる環境とできない環境があります。環境によっては自動再生されません。その場合は読み上げ開始ボタンを押してください。
- 共有リンクの公開コピーではMuseエージェントが動かないため、GM自動応答は働きません。試遊はプライベート共有（相手にMuseアカウントが必要）を使ってください。

## バージョン

- 0.5.9（2026-12-26）：実プレイで見つかった画面まわりの不具合2件と全員NPC開始を仕様化。初期表示の画面はローカルな初期値（シナリオ選択）ではなく進行中セッションの有無から決めること（明示的にシナリオ選択へ行った場合はその画面に留まる）、ログは初回表示・再読み込み時に末尾へ移動し過去ログ閲覧中はポーリングで位置を動かさず末尾近くでは新着に追従すること（スクロール対象はウィンドウではなくシェルのルート要素の場合がある）を明記。あわせて、PCを選ばず全員NPC（観客として見守る）で開始できる形（`startsession` の `allNpc`）を仕様化。build-instructions.md・action-spec.md・gm-instructions.md・検証チェックリストに反映。
- 0.5.8（2026-12-25）：irodori-cpuは更新が速く将来オプション等が変わり得ること、動かなくなった場合の対処（ヘルプと公式README・リリースノート確認→新しい指定方法で試合成からやり直し→合わせられなければ音声なしで続行）を明記。
- 0.5.7（2026-12-25）：記事原稿を読ませる再構築テスト6の所見反映。captionはirodori-cpuの `--instructions` に対応することを明記。manifestは余分な項目（format・version・author・license・rules・coverパス・files、processesのprogress/quality等）を含み得るため、addscenarioへは目録項目だけを選んで渡し、表紙はパスからbase64対へ変換することを明記。
- 0.5.6（2026-12-25）：irodori-cpuの有無確認で、PATHだけでなく `~/.local/bin`・`~/.local/share/irodori-cpu/`・`~/workspace/tools/` なども探すことを明記（PATHに入っていない導入先を見落として再インストール確認に進むのを防ぐ）。
- 0.5.5（2026-12-25）：ツールをインストールする前に、不足しているツール・容量と時間の目安をユーザーへ伝えて確認を取ることを仕様化。了承が得られない場合は音声なしで遊べることを伝えて続行する。
- 0.5.4（2026-12-25）：導入時のツール確認とインストールを仕様化。読み上げに必要なirodori-cpu（モデル取得含め約2GBの空きと数分）とffmpeg、リポジトリ取得とシナリオzip展開に使うgitとunzip相当（python3可）を確認し、無ければ公式手順でインストールして試合成まで行う。失敗時は音声なしで遊べることを伝えて続行する。voice-synthesis.md を正とし、SKILL.md・検証チェックリストにも反映。
- 0.5.3（2026-12-25）：実行中セッションを終わらせる画面操作を仕様化。セッション画面の常時表示バーに確認つき「セッションを終了」ボタンを置き、確認後に `resetsession` で初期化してシナリオ選択へ戻る（登録シナリオ・取込依頼・音声合成設定は消えない）。それまでは `resetsession` アクションだけがあり、画面から終わらせる方法がなかった。build-instructions.md と検証チェックリストに反映。
- 0.5.2（2026-12-25）：音声合成の生成単位を仕様化。長い話者区間を一度に合成すると音声が崩れることがあるため、生成単位は文の切れ目で80字程度以下に分割し、各単位を個別に合成して短い無音（0.3秒程度）を挟んで連結する（同じ区間を分けた単位ではcaption・seed・decoderを変えない）。根拠は2026-12-25実測（GM長文240字、irodori-cpu 0.2.1・v5-mf・Fast Decoder、seed違い各10試行で一括合成は崩れ4/10・CER中央値14.59%、80字分割＋0.3秒無音連結は崩れ0/10・CER中央値9.33%）。voice-synthesis.md を正とし、gm-instructions.md・build-instructions.md・SKILL.md・検証チェックリストにも反映。
- 0.5.1（2026-12-25）：再構築テスト3で見つかった曖昧点15件を明確化（テスト3実装の判断を正として文書化）。添付実体の受け渡し（`coverUrl`／`audioUrl`／`images[].url`、base64は戻り値に含めない、省略と `null` はどちらも「無し」）、エラーの2経路（意味的エラーは `{ok:false, error:{...}}`、スキーマ段階は例外メッセージ先頭に `invalid_argument`）、`setstate` の `pcName: null` は現状維持と `processes`／`visibleProcesses` の整合検証、`gmdone` のカーソル単調増加、`rolldice` の `byPlayer` は記録のみ・難易度1〜30・補正-99〜99、開始確認は同じシナリオの再開始でも出す、`addscenario` の `coverBase64: null` 単独はエラー・idの文字規則と自動採番の扱い、`setgmstatus` の `startedAt` の決め方、ブロック表示開示の細部（現在ブロックは全文、次のブロックと選択肢は聞き終わり／続ける／全部表示／再生OFFで開示）、実行中フラグは10分で再取得可能、タスク起動時の完了条件（GMは `gmdone`、取込は `cancelscenarioimport`）、tick名の明示指定の扱い、irodori-cpu環境確認の時期（構築時に可能なら構築時、不可なら「未確認・初回合成前に実施」と明記して先送り可）、サンドボックスでもGMタスクが動く場合がある前提への修正と検証後の本番初期状態の読み戻し確認。
- 0.5.0（2026-12-25）：再構築テスト2の実プレイ所見3件を仕様化。GM作業状態の可視化（段階enum・経過時間・最終更新、`setgmstatus` 追加。自由文は持たせず秘匿漏れを防ぐ）、読み上げ（再生）OFFへ切り替えたら未表示ブロックをすべて表示済みにして選択肢を即座に出す遷移、音声設定の分離（「この端末で再生」は端末別localStorage、「音声合成自体」はサーバー側設定でGMが参照する `setvoicesynthesis` 追加。合成OFF時は本文だけをすぐ送り、後付け合成はしない）。公開アクションは22件。あわせて、ブロック内画像を切り抜かず全体表示する指定が再構築テスト2の実機で有効だったことを検証チェックリストに記録。

- 0.4.2（2026-12-25）：エージェント名の誤表記を修正。取込・自動起動まわりの手順書で誤ったエージェント名を書いていた箇所を、実際に起動されるMuse（ミューズ）に統一し、画面文言では「ミューズ」と表記する旨（例：「ミューズに依頼します」）を build-instructions.md に明記。
- 0.4.1（2026-12-25）：再構築テスト2で見つかった曖昧点11件を明確化。全20アクションの引数・戻り値・エラー形を action-spec.md に定義し、表紙画像の引数を `coverBase64`＋`coverContentType` の対に統一。音声節の破損・重複を直し、最小再生エンジンを voice-synthesis.md の現行仕様として一意化（解錠・開始済み抑止・未再生キュー表示は旧方式として明記）。irodori-cpuの見つけ方・環境確認・caption／seedの記録場所を追加。GM指示文の保存先（サーバーコードの定数）と渡し方、取込タスク起動メッセージのテンプレート、シナリオ展開先の衝突確認とテスト用id命名、毎分tickのcron名前衝突の扱い、編集フォームの形、視覚仕様（色・配置・余白・文字サイズ感）を明記。音声既定ON、自由宣言で選択肢消去、資料が見つからない場合のGMの止まり方、出目優先の判定、取込依頼の二重依頼は上書き、アクション権限はプラットフォーム任せ、を仕様化。検証チェックリストにサンドボックス確認と実機確認の切り分けを追加。
- 0.4.0（2026-12-25）：再構築テストの所見を反映。自動再生の記述を条件分岐に統一し、音声設定は端末別localStorageを正として音声設定用アクションを廃止。取込依頼アクション（`requestscenarioimport` / `cancelscenarioimport`）とキャラクターシート表示（`setcharactersheet`）を正式化し、アクション名を小文字形に統一。選択肢表示と再生要素の切り離し原則、ブロック内画像を切り抜かず全体表示する指定、検証チェックリストの不足項目を追加。
- 0.3.0（2026-12-25）：シナリオ一覧のタイル／リスト切替、削除、追加案内表示を追加。サンプル2本も組み込みにせず、依頼による取込で入れる形へ変更。
- 0.2.0（2026-12-25）：シナリオアーカイブ（zip等）の会話取込を追加。Drive等から取得し、本文・秘匿はGMの作業場所へ、目録だけをスペースへ登録する手順とmanifest見本を同梱。
- 0.1.0（2026-12-25）：仕様パッケージ2026-12-23をスキル形式へ組み替え、seedデータと配布メモの更新（共有の認証条件、公開コピーでGMが動かないこと、独立Web化とGitHub Pagesの可否）を反映。

このパッケージはMITライセンスです（LICENSE参照）。TaskCraftルール本体はCC BY 4.0です。
