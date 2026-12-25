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
- 音声はGM側でirodori-cpuを動かせることが前提です。使えない環境では音声なしでも進行できます。
- 読み上げは、自動再生できる環境とできない環境があります。環境によっては自動再生されません。その場合は読み上げ開始ボタンを押してください。
- 共有リンクの公開コピーではMuseエージェントが動かないため、GM自動応答は働きません。試遊はプライベート共有（相手にMuseアカウントが必要）を使ってください。

## バージョン

- 0.4.0（2026-12-25）：再構築テストの所見を反映。自動再生の記述を条件分岐に統一し、音声設定は端末別localStorageを正として音声設定用アクションを廃止。取込依頼アクション（`requestscenarioimport` / `cancelscenarioimport`）とキャラクターシート表示（`setcharactersheet`）を正式化し、アクション名を小文字形に統一。選択肢表示と再生要素の切り離し原則、ブロック内画像を切り抜かず全体表示する指定、検証チェックリストの不足項目を追加。
- 0.3.0（2026-12-25）：シナリオ一覧のタイル／リスト切替、削除、追加案内表示を追加。サンプル2本も組み込みにせず、依頼による取込で入れる形へ変更。
- 0.2.0（2026-12-25）：シナリオアーカイブ（zip等）の会話取込を追加。Drive等から取得し、本文・秘匿はGMの作業場所へ、目録だけをスペースへ登録する手順とmanifest見本を同梱。
- 0.1.0（2026-12-25）：仕様パッケージ2026-12-23をスキル形式へ組み替え、seedデータと配布メモの更新（共有の認証条件、公開コピーでGMが動かないこと、独立Web化とGitHub Pagesの可否）を反映。

このパッケージはMITライセンスです（LICENSE参照）。TaskCraftルール本体はCC BY 4.0です。
