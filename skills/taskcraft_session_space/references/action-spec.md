# アクション仕様

スペースが公開するアクションの一覧です。GM側・プレイヤー側の操作はすべてこのアクション経由で行います。

## GMが使うもの
- `getsession`：現在のセッション状態（シナリオ・PC・参加希望・場面・コマ・工程・選択肢）とログ全件を返す。
- `appendline`：GM応答1回分を1件のエントリーとして追加する。
  - `kind`（必須）：gm / npc / system
  - `text`（必須、最大4000字）：描写とNPCセリフ。本文に含め話者名で区切る。複数回に分けない。
  - `speaker`（最大40字）、`voiceProfile`：gm / male / female / elder / none（既定gm）
  - `audioBase64`：区間結合済みの読み上げMP3（base64）。ブロック内に表示・自動再生される。
  - `images`：場面イラスト（最大4枚）。各要素は `base64`（必須）、`alt`、`contentType`（image/png・jpeg・webp）。
- `attachimages`：既存エントリーへの画像後付け。すでに画像があれば何もしない。
- `setchoices`：選択肢ボタンを設定する（空配列で消す、最大8件）。各選択肢は文字列か `{label, note}`。noteは進捗の目安でボタン内に小さく表示される。
- `setstate`：状態の部分更新。渡した項目だけが変わる。
  - `sceneTitle`、`timeLabel`、`pcName`、`economy`、`condition`、`mental`、`notes`
  - `processes`：工程の配列。各要素は `name`・`progress`・`max`（必須）、`quality`・`qualityLabel`・`qualityMax`。
  - `visibleProcesses`：表示する工程名の配列。現在の場面に関係するものだけ（ネタバレ防止）。
- `rolldice`：2d6判定を振ってログに記録する。式は 2d6＋スキル＋サポート＋特徴＋状態＋状況 ≧ 難易度。大成功は補正後12以上か補正前12、大失敗は補正前2か補正後2以下で難易度比較より優先。
  - `label`（必須）、`actor`、`difficulty`（既定8）、`skill`、`support`、`trait`、`stateMod`、`situation`、`byPlayer`
- `gmdone`：GM応答の完了記録。`handledUpTo` までのプレイヤー操作を処理済みにし、実行中フラグを下ろす。応答中に新しい操作が来ていれば続けてGMタスクを起動する。
- `gmtick`：GM対応待ちの操作があればGMタスクを起動する。毎分の定期実行と操作直後の即時起動の両方から呼ばれる。二重起動は実行中フラグの条件付き更新で原子的に防ぐ。

## プレイヤー／画面が使うもの
- `listscenarios`：シナリオ一覧（取込・追加分。組み込みは無い）をPC候補・工程テンプレートつきで返す。
- `startsession`：シナリオとPCを選んで開始。`participants` に他の候補の参加希望（npc／absent／gm）を含められる。ログを空にし工程テンプレートと初期状態をセットする。
- `resetsession`：初期化。ログと状態を消してシナリオ選択に戻す（追加シナリオは消えない）。
- `chooseoption`：選択肢を選ぶ。ログに記録し選択肢を消す。
- `playersay`：自由な宣言・セリフをログに追加する。
- `setparticipants`：参加希望の変更。変更はシステム行としてログにも残る。
- `setvoicepref`：音声ON/OFFと再生速度（0.8〜1.5倍）の希望を保存する。再読み込み後も復元される。
- `addscenario` / `updatescenario` / `deletescenario`：シナリオの追加・編集・削除（名前・人数上限・紹介文・PC候補・工程テンプレート）。登録時はmanifestのidを指定でき（省略時は自動採番、重複idはエラー）、表紙画像をcoverBase64で添付できる。登録済みはすべて削除できる。

## GM自動応答の仕組み
- プレイヤー操作（開始・選択肢・自由宣言・参加希望の変更）は「GM対応待ち」として記録され、その場でGMタスクが起動する。取りこぼし対策として毎分の定期チェックも併用する。
- GMタスクは `getsession` で状態とログを読み、シナリオ資料を読んで、`appendline`／`setstate`／`setchoices`／`rolldice` で応答し、最後に `gmdone` で処理済みを記録する。
- 二重応答防止：処理済みカーソルと実行中フラグ。GM応答中に来た操作は、完了後に次のGMタスクが拾う。タスクが落ちたら一定時間後に再起動し、すでに応答が入っていれば重ねて書かない。
- 対応待ちの間は画面に「GMが考え中です…」を表示し、選択肢を無効化する。
- 秘匿はスペースのDBに入れない。GMが見せてよい行だけを送る。
