# アクション仕様

スペースが公開するアクションの一覧です。GM側・プレイヤー側の操作はすべてこのアクション経由で行います。アクション名は小文字で統一します（キャメル形は使いません）。公開するアクションは本書の37件ちょうどとし、増減する場合は本書と検証チェックリストを同時に改訂します。

## 共通規約

- 引数はすべてJSONオブジェクト1個で渡します。引数が無いアクションは空オブジェクト `{}` を渡します。
- 文字列の必須項目は、空白だけの値も不正として扱います。数値は有限の数だけを受け付け、整数項目に小数が来たらエラーにします。
- 成功時の戻り値は各アクションの「戻り値」に書いた形のオブジェクトです。`ok: true` を必ず含めます。
- 失敗は次の2経路で伝わります。呼び出し側は両経路を処理してください。どちらの経路でも、失敗時に状態は変更されません。
  1. **意味的エラー**（重複id、セッション未開始、対象なし、現在の状態と両立しない等）は、戻り値として次の形で返します。

```json
{ "ok": false, "error": { "code": "invalid_argument", "message": "理由を人が読める形で" } }
```

  2. **スキーマ段階のエラー**（未知の項目、型不正、必須項目の欠落など、引数の形そのものが不正な場合）は、プラットフォームが例外として伝える場合があります。その場合は例外メッセージの先頭に `invalid_argument` を付け、続けて理由を人が読める形で書きます（例：`invalid_argument: unknown field "detail"`）。例外として伝えられない環境では、上記1の形で `code: "invalid_argument"` を返してください。

- エラーコードは次を使います。`invalid_argument`（引数の形・範囲が不正）、`not_found`（対象のシナリオ／エントリーが無い）、`duplicate_id`（シナリオidの重複）、`no_session`（セッション未開始なのにセッション操作をした）、`conflict`（進行中セッションなど現在の状態と両立しない）。
- 未知の項目は無視せず `invalid_argument` にします。打ち間違いを黙って捨てると、GM側が「更新できた」と誤解するためです。
- 日時はISO 8601文字列（UTC）で返します。idは文字列です。
- 権限：アクションごとの追加の認可は実装せず、プラットフォームの共有権限（誰がスペースを開けるか・使えるか）に任せます。つまり、スペースを使える人はGM系アクションも呼べる前提です。秘匿をスペースのDBに入れない設計はこの前提への対策でもあるので、共有範囲は信頼できる相手に限ること、公開コピーではGM自動応答が動かないことを運用側で守ってください。

## 共通の型

```text
PcCandidate      = { name: string, note?: string, economy?: string }
ProcessTemplate  = { name: string, max: int>=1, qualityLabel?: string, qualityMax?: int>=0 }
ProcessState     = { name: string, progress: int>=0, max: int>=1,
                     quality?: int>=0, qualityLabel?: string, qualityMax?: int>=0 }
Scenario         = { id: string, title: string, maxPlayers: int>=1, meta?: string,
                     blurb?: string, pcs: PcCandidate[], processes: ProcessTemplate[],
                     hasCover: boolean, coverUrl?: string | null,
                     createdAt: string, updatedAt: string }
Participant      = { name: string, mode: "pc" | "npc" | "absent" | "gm",
                     origin?: "bundled" | "vault" | "created" | "converted",
                     characterId?: string, sheet?: CharacterSheetCopy }
CharacterSheetCopy = { name: string, note?: string, economy?: string,
                     skills?: string, traits?: string, memo?: string,
                     origin?: string, characterId?: string }
CharacterCandidate = { id: string, name: string, note?: string, economy?: string,
                     origin: "original" | "converted" | "sample" | "created",
                     source?: string, voiceProfile?: string,
                     sheet?: CharacterSheetCopy, createdAt: string, updatedAt: string }
RepositorySettings = { kind: "inspace" | "drive", location?: string,
                     lastSyncedAt: string | null,
                     counts: { scenarios: int, characters: int, sessions: int } }
RepositorySyncRequest = { requestedAt: string }
CharacterImportRequest = { sourceText: string, requestedAt: string }
SessionExportRequest = { requestedAt: string }
SessionExportState = { status: "none" | "pending" | "saved",
                     savedPath?: string, savedAt?: string }
Choice           = { label: string, note?: string }
CharacterSheet   = { pcName: string, economy?: string, condition?: string, mental?: string,
                     skills: { name: string, value: number }[],
                     traits: { name: string, polarity: "有利" | "不利", note?: string }[],
                     tags: string[], memo?: string, participants: Participant[] }
LogEntry         = { id: string, seq: int, kind: "gm" | "npc" | "player" | "system" | "dice",
                     speaker?: string, text: string, voiceProfile?: string,
                     hasAudio: boolean, audioUrl?: string | null,
                     images: { alt?: string, contentType: string, url?: string | null }[],
                     createdAt: string }
GmStage          = "queued" | "reading" | "organizing" | "composing"
                 | "synthesizing" | "imaging" | "finishing"
GmStatus         = { stage: GmStage, current: int | null, total: int | null,
                     startedAt: string, updatedAt: string }
```

- `Participant.mode` は、PC本人は `pc`、他の候補は `npc`（NPCで参加）／`absent`（登場しない）／`gm`（GMにおまかせ）のいずれかです。同梱キャラクターも `absent` にでき、その場合は登場させません。
- `Participant.sheet` は開始時点で固定した追加キャラクターのシート写しです。保管庫の後の編集は進行中セッションの写しに影響しません。候補一覧・開始準備に出すのは名前・一言・出自までで、シート本文とGM用節は画面に出しません。
- `CharacterCandidate.sheet` は保管庫側のシート本体です。`listcharacters` の戻り値に含めても構いませんが、画面の候補表示には出しません。
- `CharacterSheet.skills[].value` はレベル／補正の数値です。未登録のスキル・特徴は空配列とし、架空の値で埋めません。画面では空配列を「未登録」と表示します。
- 添付実体の受け渡し：表紙・音声・画像の実体（base64）は、どのアクションの戻り値にも含めません。代わりに、プラットフォームの添付配信URLを追加フィールドで返します。`Scenario.coverUrl`（表紙）、`LogEntry.audioUrl`（読み上げ音声）、`LogEntry.images[]` 各要素の `url`（場面画像）です。添付が無い場合は、そのフィールドを省略するか `null` にするか、どちらでも構いません。消費側（画面・GM）は省略と `null` の両方を「添付無し」として扱ってください。有無の判定用に `hasCover`／`hasAudio` も残します（URLの有無と一致させること）。
- `GmStatus` はGMの作業状態表示専用です。段階（enum）と件数（`current`／`total`）だけを持ち、自由文の項目は持ちません。シナリオ資料のファイル名、未登場NPC名、秘匿内容を入れる場所を仕様上作らないためです。画面表示文は段階から決まります（`queued`=「GMを起動しています」、 `reading`=「資料を確認しています」、 `organizing`=「状態を整理しています」、 `composing`=「場面を作成しています」、 `synthesizing`=「音声を合成しています」、 `imaging`=「画像を準備しています」、 `finishing`=「仕上げています」）。

## GMが使うもの

### `getsession`
- 引数：`{}`
- 戻り値：`{ ok: true, session: SessionState | null, entries: LogEntry[], gmPending: boolean, gmRunning: boolean, gmStatus: GmStatus | null, voiceSynthesisEnabled: boolean, handledUpTo: int, importRequest: ImportRequest | null }`
  - `SessionState = { scenarioId, scenarioTitle, pcName, allNpc?: boolean, participants: Participant[], sceneTitle?, timeLabel?, economy?, condition?, mental?, notes?, processes: ProcessState[], visibleProcesses: string[], choices: Choice[], characterSheet: CharacterSheet | null, startedAt }`
  - セッション未開始なら `session` は `null`、`entries` は空配列です。
  - `ImportRequest = { location: string, requestedAt: string }`。取込依頼が無ければ `null` です。
  - `SessionState.participants` には参加者と「登場しない」人の両方を含め、`mode` で区別します。追加キャラクターには開始時点で固定した `sheet` 写しが付きます。
  - `gmStatus` はGM対応待ちの間だけ非nullです。`startedAt` は対応待ちになったプレイヤー操作の時刻（経過時間表示の起点）、`updatedAt` は最後に段階が更新された時刻（「最終更新 ○分前」表示の起点）です。
  - `voiceSynthesisEnabled` はサーバー側の音声合成設定です（既定 `true`）。GMは合成前に必ずこれを確認します。端末ごとの再生ON/OFFとは別物で、そちらはサーバーに保存しません（後述「音声設定の分離」）。
- エラー：なし（未開始でもエラーにしない）。

### `appendline`
GM応答1回分を1件のエントリーとして追加します。描写とNPCセリフは本文に含め話者名で区切り、複数回に分けません。
- 引数：
  - `kind`（必須）：`"gm" | "npc" | "system"`
  - `text`（必須、1〜4000字）
  - `speaker`（任意、最大40字）
  - `voiceProfile`（任意）：`"gm" | "male" | "female" | "elder" | "none"`（既定 `"gm"`）
  - `audioBase64`（任意）：区間結合済みの読み上げMP3（base64）。合成するテキストは、表示用本文を `preparespeechtext` で変換した結果（台詞行の話者名ラベルを含まない）だけを使います。ブロック内に表示・再生されます。自動再生できるかどうかは環境によります（voice-synthesis.md参照）。`voiceSynthesisEnabled` が `false` のときは合成自体を行わず、`audioBase64` を省略して本文だけをすぐ送ります。
  - `images`（任意、最大4枚）：各要素は `{ base64: string（必須）, alt?: string, contentType: "image/png" | "image/jpeg" | "image/webp"（必須） }`
- 戻り値：`{ ok: true, entry: LogEntry }`
- エラー：`no_session`（未開始）、`invalid_argument`（kind不正、text空・長すぎ、画像5枚以上、contentType不正など）。

### `attachimages`
既存エントリーへの画像後付けです。すでに画像があるエントリーでは何もせず成功を返します（冪等）。
- 引数：`{ entryId: string（必須）, images: appendlineのimagesと同じ形（必須、1〜4枚） }`
- 戻り値：`{ ok: true, entry: LogEntry, attached: boolean }`（既存画像があり何もしなかった場合は `attached: false`）
- エラー：`not_found`（entryIdが無い）、`invalid_argument`。

### `setchoices`
選択肢ボタンを設定します。空配列で消します。
- 引数：`{ choices: (string | Choice)[]（必須、最大8件） }`。文字列は `{ label: その文字列 }` として扱います。`label` は1〜200字、`note` は進捗の目安でボタン内に小さく表示します（最大200字）。
- 戻り値：`{ ok: true, choices: Choice[] }`（正規化後の形）
- エラー：`no_session`、`invalid_argument`（9件以上、label空など）。

### `setstate`
状態の部分更新です。渡した項目だけが変わり、省略した項目は現状維持です。項目に `null` を渡すとその項目を未設定に戻します（`processes` と `visibleProcesses` は `null` 不可、空配列で空にします）。例外として `pcName: null` は未設定に戻さず現状維持とします（PC名は必須のため）。`pcName` に文字列を渡す場合は空白のみの値を不正とします。その他の任意文字列項目（`sceneTitle` 等）は `null` で未設定に戻ります。
- 引数（すべて任意、最低1項目）：
  - `sceneTitle`、`timeLabel`、`pcName`、`economy`、`condition`、`mental`、`notes`：文字列または `null`
  - `processes`：`ProcessState[]`
  - `visibleProcesses`：表示する工程名の文字列配列。現在の場面に関係するものだけを指定します（ネタバレ防止）。`processes` に無い名前が含まれていたら `invalid_argument` エラーにし、状態は変更しません。
- `processes` の差し替えと `visibleProcesses` の整合：`processes` を差し替えた結果、既存の `visibleProcesses` に新しい `processes` に存在しない工程名が残る場合は、`invalid_argument` エラーで状態不変とします。`processes` と `visibleProcesses` を同じ呼び出しで渡した場合は、更新後の組み合わせで検証します（両方を整合させて渡せば通ります）。
- 戻り値：`{ ok: true, session: SessionState }`（更新後の全体）
- エラー：`no_session`、`invalid_argument`（未知の項目、工程名の不一致など）。

### `rolldice`
2d6判定を振ってログに記録します。式は 2d6＋スキル＋サポート＋特徴＋状態＋状況 ≧ 難易度です。
- 引数：
  - `label`（必須、1〜200字）：判定の名前
  - `actor`（任意）：判定する人物名
  - `difficulty`（任意、既定8、1〜30の整数）：難易度の目安は易しい6／標準8／難しい10／極めて難しい12。範囲外・小数は `invalid_argument` エラーです。
  - `skill`、`support`、`trait`、`stateMod`、`situation`（任意、既定0、各-99〜99の整数）：各補正。負の値も可。範囲外・小数は `invalid_argument` エラーです。
  - `byPlayer`（任意、既定false）：プレイヤーの操作として記録するか。`true` の場合はプレイヤー操作としてログに記録するだけで、GM対応待ちは作らず、GMタスクも起動せず、現在の選択肢も消しません。
- 戻り値：`{ ok: true, entry: LogEntry, dice: [int, int], natural: int, modifier: int, total: int, difficulty: int, outcome: "大成功" | "成功" | "失敗" | "大失敗" }`
  - `natural` は出目の合計（補正前）、`modifier` は補正の合計、`total = natural + modifier` です。
- 判定の優先順位（出目優先）：補正前の出目が12なら、補正後が2以下でも大成功です。補正前の出目が2なら、補正後が12以上でも大失敗です。出目が2でも12でもない場合だけ、補正後12以上で大成功、補正後2以下で大失敗、それ以外は難易度との比較（`total >= difficulty` で成功）で決めます。難易度比較より大成功・大失敗が優先します。
- エラー：`no_session`、`invalid_argument`。

### `gmdone`
GM応答の完了記録です。
- 引数：`{ handledUpTo: int（必須） }`。この連番までのプレイヤー操作を処理済みにし、実行中フラグを下ろし、`gmStatus` を `null` に戻します。処理済みカーソルは単調増加です。現在値より小さい `handledUpTo` を渡してもカーソルは巻き戻らず、戻り値の `handledUpTo` は実際の現在値を返します（エラーにはしません）。応答中に新しい操作が来ていれば、続けてGMタスクを起動し、`gmStatus` は新しい対応待ちとして `stage: "queued"` から始まります（`startedAt` はその新しい操作の時刻）。
- 戻り値：`{ ok: true, handledUpTo: int, gmPending: boolean, spawned: boolean }`（続けて起動したら `spawned: true`）
- エラー：`invalid_argument`（負の値、現在の最大連番より大きい値）。

### `gmtick`
GM対応待ちの操作があればGMタスクを起動します。毎分の定期実行と操作直後の即時起動の両方から呼ばれます。二重起動は実行中フラグの条件付き更新で原子的に防ぎます。
- 引数：`{}`
- 戻り値：`{ ok: true, spawned: boolean, gmPending: boolean, gmRunning: boolean }`（対応待ちが無い、または既に実行中なら `spawned: false` で成功）
- エラー：なし。

### `setgmstatus`
GMの作業状態（段階表示）を更新します。GMタスクが節目ごとに呼びます。プレイヤーに「止まっているのか進んでいるのか」を見せるためのもので、内容の予告には使いません。
- 引数：
  - `stage`（必須）：`GmStage` のいずれか。`queued` はサーバーが対応待ち記録時に自動で入れる段階で、GMが明示的に戻す必要はありません（渡してもエラーにはしません）。
  - `current`、`total`（任意、対で指定）：件数の進捗（例：音声合成の区間 2/4）。`synthesizing` と `imaging` で使います。どちらか片方だけ、または `current > total`、`total < 1`、`current < 1` はエラーです。省略時は両方 `null` になります（前の件数は引き継ぎません）。
- 戻り値：`{ ok: true, gmStatus: GmStatus }`（更新後の全体。`updatedAt` はサーバー時刻で更新されます。既に作業状態がある場合は `startedAt` を保持し、変えません）
- `startedAt` の決め方：作業状態がまだ無いときに呼ばれた場合（GM対応待ちでないときに呼ばれた場合を含む）は、対応待ち操作があればその最古の操作時刻を、無ければ現在時刻を `startedAt` として作業状態を作ります。
- エラー：`no_session`（未開始）、`invalid_argument`（段階不正、件数の形不正、未知の項目。自由文を渡す項目は存在しないため、`detail` や `message` のような項目は未知項目としてエラーになります）。
- 更新の目安：資料読み開始時に `reading`、状態・シート登録時に `organizing`、本文作成前に `composing`、音声合成は区間ごとに開始前に `synthesizing`（`current` はその区間の番号）、画像添付の準備時に `imaging`、`appendline`／`setchoices` の直前に `finishing`。合成OFF（`voiceSynthesisEnabled: false`）のときは `synthesizing` を経由しません。

### `setcharactersheet`
キャラクターシートを登録・更新します。GMがセッション開始時と変化時に呼びます。渡した項目だけが変わる部分更新で、配列項目（`skills`／`traits`／`tags`／`participants`）は渡した配列で全体を置き換えます。未登録の項目は架空の値で埋めず、画面では未登録と分かる表示にします。
- 引数（すべて任意、最低1項目。初回登録時は `pcName` 必須）：
  - `pcName`、`economy`、`condition`、`mental`、`memo`：文字列（`economy` 以下は `null` で未設定に戻せる）
  - `skills`：`{ name: string, value: number }[]`
  - `traits`：`{ name: string, polarity: "有利" | "不利", note?: string }[]`
  - `tags`：傷病／状態タグの文字列配列
  - `participants`：`Participant[]`
- 戻り値：`{ ok: true, characterSheet: CharacterSheet }`（更新後の全体）
- エラー：`no_session`、`invalid_argument`（初回に `pcName` が無い、`polarity` 不正など）。

## プレイヤー／画面が使うもの

### `listscenarios`
- 引数：`{}`
- 戻り値：`{ ok: true, scenarios: Scenario[] }`（取込・追加分のみ。組み込みは無く、0件なら空配列。表紙画像の実体（base64）は含めず、`hasCover` で有無を示し、表紙がある場合は `coverUrl` に配信URLを入れます。無い場合は `coverUrl` の省略または `null`）
- エラー：なし。

### `startsession`
シナリオとPCを選んで開始します。ログを空にし、工程テンプレートと初期状態をセットし、GM対応待ちとしてGMタスクを即時起動します。進行中セッションがある場合の開始確認は画面側の責務で、別シナリオの開始でも、同じシナリオの再開始でも、確認ダイアログを出します。このアクション自体は確認なしに常に上書き開始します。開始ログのシステム行とGM指示では、参加者と「登場しない」人を分けて記録します。人数がシナリオの最大人数を超えても開始は止めません（警告は画面側の責務で、実際に参加する人数で数えます）。
- 引数：
  - `scenarioId`（必須）：登録済みシナリオのid
  - `pcName`（条件付き必須）：PCの名前。同梱PC候補の名前か、追加キャラクターの名前（その場合は `pcSheet` か、participants側の `characterId`／`sheet` でシート写しを渡すこと）を受け付けます。どちらにも当てはまらない名前はエラーにします。
    `allNpc: true` の場合は不要です。`pcName` も `allNpc` も無い開始はエラーにします。
  - `pcSheet`（任意）：追加キャラクターをPCにする場合のシート写し（`CharacterSheetCopy`）。`characterId` があれば保管庫から写し、明示された項目で上書きします。
  - `allNpc`（任意、既定false）：全員NPC（観客として見守る）で開始するか。trueの場合も participants で各メンバーの参加希望を指定でき、指定が無ければ同梱候補は全員NPC参加として記録します。開始時のシステム行に「全員NPC（プレイヤーは観客兼演出）」と明記します。
  - `participants`（任意）：同梱候補と追加キャラクターの参加希望。`{ name: string, mode: "npc" | "absent" | "gm", origin?: string, characterId?: string, sheet?: CharacterSheetCopy }[]`。同梱キャラクターを `absent` にして外すこと、同梱を全員外して追加キャラクターだけで開始することができ、全員NPC開始でも同じ指定ができます。`characterId` があれば保管庫からシートを写して固定し、`sheet` があればそれを写しとして固定します（両方ある場合は `sheet` を正とします）。省略した同梱候補は、人数上限2以上なら `"gm"`（GMにおまかせ）、1人用シナリオでは `"absent"` として記録します。PC本人の分は含めず、戻り値では `mode: "pc"` として先頭に含めます。名前だけの既存呼び出し（追加キャラクター無し）はそのまま通ります。
- 戻り値：`{ ok: true, session: SessionState, spawned: boolean }`（`session.participants` に参加者と登場しない人の区別と、固定したシート写しを含みます）
- エラー：`not_found`（scenarioId、または `characterId` の保管庫キャラクターが無い）、`invalid_argument`（pcNameが候補にも追加キャラクターにも無い、participantsに重複がある、全員が `absent` で参加者がいないなど）。

### `resetsession`
初期化します。ログと状態を消してシナリオ選択に戻します（追加シナリオと取込依頼は消えません）。
- 引数：`{}`
- 戻り値：`{ ok: true }`
- エラー：なし（未開始でも成功）。

### `chooseoption`
選択肢を選ぶ操作です。ログにプレイヤー行として記録し、選択肢を消し、GM対応待ちとしてGMタスクを即時起動します。
- 引数：`{ label: string（必須） }`。現在の選択肢に無いlabelでも、自由宣言として同じ扱いで記録します（画面の表示遅延で古い選択肢を押した場合に操作を失わないため）。
- 戻り値：`{ ok: true, entry: LogEntry, spawned: boolean }`
- エラー：`no_session`、`invalid_argument`（label空）。

### `playersay`
自由な宣言・セリフをログに追加します。選択肢は消えます（自由宣言も「その手番の行動」として扱い、古い選択肢を残しません）。GM対応待ちとしてGMタスクを即時起動します。
- 引数：`{ text: string（必須、1〜2000字） }`
- 戻り値：`{ ok: true, entry: LogEntry, spawned: boolean }`
- エラー：`no_session`、`invalid_argument`。

### `setparticipants`
参加希望の変更です。変更はシステム行としてログにも残り、GM対応待ちとしてGMタスクを即時起動します。
- 引数：`{ participants: { name: string, mode: "npc" | "absent" | "gm", characterId?: string, sheet?: CharacterSheetCopy }[]（必須、1件以上） }`。渡した候補だけが変わり、PC本人は変更できません。追加キャラクターを新たに加える場合は `characterId` か `sheet` でシート写しを渡し、その時点で固定します。
- 戻り値：`{ ok: true, participants: Participant[], spawned: boolean }`（変更後の全員分）
- エラー：`no_session`、`invalid_argument`（候補外の名前、PC本人の変更など）。

### 音声設定の分離（再生は端末別、合成はサーバー側）
音声まわりの設定は2つに分けます。混同すると「再生OFFなのに合成に待たされる」状態になります（2026-12-25実機所見）。
- **この端末で再生するか**：再生ON/OFF（初回訪問時の既定はON）と再生速度（0.8〜1.5倍、既定1.10倍）は端末ごとのローカル設定（localStorage）で保持し、サーバー共有設定にはしません（複数端末で同時に表示すると両方が自動再生するため、片方を表示専用にできる必要がある）。この設定用のアクションは置きません。再生OFFへ切り替えたら、その端末では再生を止め、既存の未表示・未再生ブロックをすべて表示済み（聞き終わり扱い）にして全文と選択肢を即座に表示します（詳細は voice-synthesis.md）。
- **音声合成自体を行うか**：サーバー側設定 `voiceSynthesisEnabled`（既定 `true`）で持ち、GMが `getsession` で参照します。変更は次の `setvoicesynthesis` で行います。セッションのリセットでは変わらず、スペース単位で保持します。

### `setvoicesynthesis`
音声合成自体のON/OFF（サーバー側設定）を変更します。画面の「音声合成」スイッチから呼ばれます。端末ごとの再生ON/OFFとは独立です。
- 引数：`{ enabled: boolean（必須） }`
- 戻り値：`{ ok: true, voiceSynthesisEnabled: boolean }`（変更後の値）
- エラー：`invalid_argument`（booleanでない、未知の項目）。
- 効き方：GMは応答作成のたび、合成に入る直前に `getsession.voiceSynthesisEnabled` を確認します。`false` なら合成を省き、`audioBase64` 無しで本文だけをすぐ `appendline` します。応答作成の途中で切り替えられた場合は、合成開始前の確認結果に従います（合成を始めた後にOFFになっても、その1ブロック分は最後まで作って添付して構いません）。
- 後付け合成はしません。合成OFFの間に作られたブロックは音声なしのままで、後からONに戻しても過去ブロックへ音声は付きません（画面では音声なしとして扱い、再生ボタンも出しません）。ONに戻した後の新しいブロックから合成が再開します。

### `requestscenarioimport`
シナリオ取込依頼を保存してMuse（ミューズ）を自動起動します。起動メッセージのテンプレートは scenario-import.md にあります。
- 引数：`{ location?: string }`。保存場所（Driveのフォルダ名・zip名・URL）。空欄・省略可で、その場合はミューズが会話で聞きます。
- 二重依頼の扱い：依頼中に再度呼ばれたら、新しい依頼で上書きします（最新の依頼だけが残り、`requestedAt` が更新されます）。タスクは再度起動しますが、取込側は依頼内容が前回と同じなら二重登録しないよう、registryと `listscenarios` を確認してから進めます。
- 戻り値：`{ ok: true, importRequest: ImportRequest, spawned: boolean }`
- エラー：`invalid_argument`（locationが文字列でない、長すぎる場合）。

### `cancelscenarioimport`
シナリオ取込依頼を取り消します。取込完了時にもミューズが呼んで依頼表示を消します。
- 引数：`{}`
- 戻り値：`{ ok: true, cancelled: boolean }`（依頼が無ければ `cancelled: false` で成功）
- エラー：なし。

### `addscenario` / `updatescenario` / `deletescenario`
シナリオ目録の追加・編集・削除です。登録済みはすべて編集・削除できます。本文・秘匿はここに入れません。
- `addscenario` 引数：
  - `id`（任意）：manifestのidをそのまま指定できます。1〜64文字で、空白・スラッシュ・バックスラッシュ・制御文字を含まず、`"."` や `".."` でないことが必要です（満たさない場合は `invalid_argument`）。省略時は自動採番します。自動採番の形式自体は保証しませんが、採番されたidは同じ文字規則を満たし、既存idと衝突しません。呼び出し側は戻り値の `scenario.id` を正として使ってください。既存idと重複したら `duplicate_id` エラーです（上書きは `updatescenario`、併存は別id）。
  - `title`（必須）、`maxPlayers`（必須、1以上の整数）、`meta`（任意）、`blurb`（任意）
  - `pcs`（必須、1件以上）：`PcCandidate[]`
  - `processes`（必須）：`ProcessTemplate[]`（空配列可）
  - `coverBase64` と `coverContentType`（任意、対で指定）：表紙画像。`coverBase64` を渡す場合は `coverContentType`（`"image/png" | "image/jpeg" | "image/webp"`）も必須で、片方だけではエラーにします。どちらも省略すれば表紙なしです。`coverBase64: null` 単独は対指定違反として `invalid_argument` エラーにします（表紙取り外しの `null` は `updatescenario` 専用です）。
  - 戻り値：`{ ok: true, scenario: Scenario }`
- `updatescenario` 引数：`{ id: string（必須）, title?, maxPlayers?, meta?, blurb?, pcs?, processes?, coverBase64?, coverContentType? }`。渡した項目だけが変わります。表紙は、`coverBase64` と `coverContentType` の対で渡せば差し替え、両方省略すれば現状維持、`coverBase64: null`（このとき `coverContentType` は省略）で表紙を外します。
  - 戻り値：`{ ok: true, scenario: Scenario }`
  - エラー：`not_found`、`invalid_argument`。
- `deletescenario` 引数：`{ id: string（必須） }`。削除前の確認ダイアログは画面側の責務です。進行中セッションがそのシナリオでも、セッション自体には影響しません（セッションは開始時点の写しで続行します）。
  - 戻り値：`{ ok: true, deletedId: string }`
  - エラー：`not_found`。

## GM自動応答の仕組み
- プレイヤー操作（開始・選択肢・自由宣言・参加希望の変更）は「GM対応待ち」として記録され、その場でGMタスクが起動します。取りこぼし対策として毎分の定期チェック（`gmtick` を呼ぶcron）も併用します。cronの命名と名前衝突の扱いは build-instructions.md にあります。
- GMタスクは `getsession` で状態とログを読み、シナリオ資料を読んで、`appendline`／`setstate`／`setchoices`／`rolldice` で応答し、最後に `gmdone` で処理済みを記録します。作業の節目ごとに `setgmstatus` で段階を更新し、合成前には `voiceSynthesisEnabled` を確認します。GM指示文の保存先と渡し方は build-instructions.md、指示文の全文は gm-instructions.md にあります。
- 二重応答防止：処理済みカーソルと実行中フラグ。GM応答中に来た操作は、完了後に次のGMタスクが拾います。実行中フラグは10分で陳腐化し、再取得可能になります。タスクが落ちた場合は、10分後に毎分tickがGMタスクを再起動できます。すでに応答が入っていれば重ねて書かないでください。
- タスク起動時の完了条件：GMタスクを起動するときは `gmdone` を、取込タスクを起動するときは `cancelscenarioimport` を完了条件として付けます（プラットフォームの `expectsAction` 等、相当する仕組みを使います）。資料不足で進行を止める場合もGMは最後に `gmdone` を呼びます。取込が失敗・中止した場合も、理由を報告したうえで `cancelscenarioimport` を呼んで依頼表示を消します。
- 対応待ちの間は画面にGM作業状態を表示し、選択肢を無効化します。表示は段階文（例：「音声を合成しています（2/4区間）」）＋経過時間（`startedAt` から）で、段階の更新が止まっている場合は「最終更新 ○分前」（`updatedAt` から）も添えます。プレイヤー操作を記録した時点でサーバーが `gmStatus` を `stage: "queued"` で作るため、GMタスク起動前でも表示が始まります。
- 秘匿はスペースのDBに入れません。GMが見せてよい行だけを送ります。

## 管理場所・キャラクター保管庫・記録保存

役割分担と画面・形式の仕様は build-instructions.md の「セッション管理場所とキャラクター保管庫」節を正とします。本節はアクションの形だけを定めます。依頼系アクション（読み込み・コンバート・記録保存）は依頼を保存してミューズを自動起動し、起動メッセージにはGM指示文ではなく本節の要点を含む専用メッセージを使います。依頼中に再度呼ばれたら新しい依頼で上書きし、タスクを再度起動します（受け側は二重処理しないよう現在の状態を確認してから進めます）。

### `listcharacters` / `addcharacter` / `updatecharacter` / `deletecharacter`
キャラクター保管庫の一覧・登録・編集・削除です。候補表示は名前・一言・出自のみで、シート本文は画面に出しません。保管庫の編集・削除は進行中セッションの写しに影響しません。会話経由の登録も `addcharacter` に寄せます。
- `listcharacters` 引数：`{}`。戻り値：`{ ok: true, characters: CharacterCandidate[] }`（0件なら空配列）。
- `addcharacter` 引数：`{ id?: string, name: string（必須）, note?: string, economy?: string, origin?: "original" | "converted" | "sample" | "created", source?: string, voiceProfile?: string, sheet?: CharacterSheetCopy }`。`id` の文字規則はシナリオidと同じで、省略時は自動採番します。既存idと重複したら `duplicate_id` エラーです。
  - 戻り値：`{ ok: true, character: CharacterCandidate }`
- `updatecharacter` 引数：`{ id: string（必須）, name?, note?, economy?, origin?, source?, voiceProfile?, sheet? }`。渡した項目だけが変わります。
  - 戻り値：`{ ok: true, character: CharacterCandidate }`。エラー：`not_found`、`invalid_argument`。
- `deletecharacter` 引数：`{ id: string（必須） }`。削除前の確認は画面側の責務です。
  - 戻り値：`{ ok: true, deletedId: string }`。エラー：`not_found`。

### `getrepository` / `setrepository`
管理場所の指定と各種依頼・記録保存の状態の読み書きです。設定はスペース単位で保持し、セッションのリセットでは消えません。
- `getrepository` 引数：`{}`。戻り値：`{ ok: true, repository: RepositorySettings, syncRequest: RepositorySyncRequest | null, characterImportRequest: CharacterImportRequest | null, sessionExport: SessionExportState }`。
- `setrepository` 引数：`{ kind: "inspace" | "drive"（必須）, location?: string }`。`kind: "drive"` の場合は場所（パス・フォルダID・リンクのいずれか）が必須で、空白のみはエラーです。`kind: "inspace"` では `location` を省略して構いません。
  - 戻り値：`{ ok: true, repository: RepositorySettings }`（最終読み込み日時と件数は保持されます）。

### `requestrepositorysync` / `cancelrepositorysync` / `completerepositorysync`
管理場所からの読み込み依頼です。読み込みは追加・更新のみで自動削除なし、本文・秘匿・シート本文は目録・候補へ写しません（build-instructions.md参照）。
- `requestrepositorysync` 引数：`{}`（対象はシナリオ目録とキャラクター候補の両方）。依頼を保存してミューズを自動起動します。管理場所がスペース内のみの場合は `invalid_argument` エラーにします。
  - 戻り値：`{ ok: true, syncRequest: RepositorySyncRequest, spawned: boolean }`
- `cancelrepositorysync` 引数：`{}`。読み込みの中止・失敗時にもミューズが呼んで依頼表示を消します。
  - 戻り値：`{ ok: true, cancelled: boolean }`（依頼が無ければ `cancelled: false` で成功）
- `completerepositorysync` 引数：`{ counts: { scenarios: int, characters: int, sessions: int }（必須） }`。最終読み込み日時をサーバー時刻で更新し、件数を記録して依頼表示を消します。
  - 戻り値：`{ ok: true, repository: RepositorySettings }`
- タスク起動時の完了条件は `completerepositorysync` とし、失敗・中止時は理由を報告したうえで `cancelrepositorysync` を呼びます。

### `requestcharacterimport` / `cancelcharacterimport`
コンバート依頼です。元のキャラクターシートの貼り付けを受けてミューズを自動起動し、ミューズがベーシックルール用への変換案を提示します。登録はユーザーの確認・修正を経てから `addcharacter` で行い（管理場所があれば `characters/` へも置く）、確認前に登録しません。
- `requestcharacterimport` 引数：`{ sourceText: string（必須、1〜20000字） }`。依頼を保存してミューズを自動起動します。
  - 戻り値：`{ ok: true, characterImportRequest: CharacterImportRequest, spawned: boolean }`
- `cancelcharacterimport` 引数：`{}`。登録完了・中止・失敗時にも呼んで依頼表示を消します。
  - 戻り値：`{ ok: true, cancelled: boolean }`

### `requestsessionexport` / `cancelsessionexport` / `completesessionexport`
セッション記録の管理場所保存です。セッション画面・終了確認・ログ保存ダイアログの「管理場所へ保存する」から呼ばれます。ミューズが記録.md／session.json／持ち越し.mdを作り、管理場所の `sessions/` へ新しい記録フォルダとして保存します（上書きしません）。
- `requestsessionexport` 引数：`{}`。依頼を保存してミューズを自動起動し、保存状態を `pending` にします。セッション未開始・ログ0件の場合は `no_session` エラー、管理場所がスペース内のみの場合は `invalid_argument` エラーにします。
  - 戻り値：`{ ok: true, sessionExport: SessionExportState, spawned: boolean }`
- `cancelsessionexport` 引数：`{}`。中止・失敗時にも呼んで依頼表示を消し、保存状態を `none` に戻します（保存済みの記録自体は消しません）。
  - 戻り値：`{ ok: true, cancelled: boolean, sessionExport: SessionExportState }`
- `completesessionexport` 引数：`{ savedPath: string（必須） }`。保存先を記録し、保存状態を `saved` にして依頼表示を消します。
  - 戻り値：`{ ok: true, sessionExport: SessionExportState }`
- タスク起動時の完了条件は `completesessionexport` とし、失敗・中止時は理由を報告したうえで `cancelsessionexport` を呼びます。

### `preparespeechtext`
表示用本文を音声合成用テキストへ変換します。読み取り専用で、セッション状態・ログへの書き込みはありません。GMは合成前に必ずこれを使い、返ってきた区間だけを合成します。
- 引数：`{ text: string（必須、1〜4000字）, speakers?: string[] }`。`speakers` は登場人物名の一覧（任意）で、台詞行の話者名判定を助けます。指定が無くても行頭の「名前「…」」形は話者名として扱います。
- 変換規則：
  - 「名前「セリフ」」「名前：「セリフ」」「名前『セリフ』」「名前：セリフ（鉤括弧なし）」の行から、話者名ラベルと区切り・外側の鉤括弧を取り除き、セリフ本体だけを残します。入れ子の『…』を含む台詞、複数行にわたる台詞、台詞の後の地の文も正しく分離します。
  - 地の文、見出し（例：【第1コマ：…】）、「彼は言った「行くぞ」。」のような文中の台詞、「GM：「…」」は従来どおりそのまま返します。
- 戻り値：`{ ok: true, speechText: string, segments: { speaker: string | null, text: string }[] }`。`segments[].speaker` は声割り当て用で、読み上げません。`speechText` は区間を連結した合成用テキストです。
- エラー：`invalid_argument`（text空・長すぎ、未知の項目）。
