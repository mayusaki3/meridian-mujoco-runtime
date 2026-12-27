<!--
HLDocS:LLM-MANAGED
doc_id: doc-20261008-000002Z-RMPR
lang: ja-JP
document_type: research
canonical_title: robot-model 非破壊Import Export 詳細設計
canonical_document: true
-->

[目次](../目次.md) > 検討資料 > robot-model 非破壊Import Export 詳細設計

# robot-model 非破壊Import / Export 詳細設計

## 1. 目的と保証境界

[資料21](21_robot-model_実装前型・変換境界設計.md)の非破壊保持方針を、概念データ構造と処理順序に具体化する。URDFの未知要素・未知属性を検出・保持し、保存・再読込・既知項目編集後の同形式Exportで復元する。初期保証は**意味・構造上のround-trip**とし、UTF-8変換前のバイト列およびXML全体のbyte一致は保証しない。

本資料はSourceDocumentの保持、Source Mapping、Import/Exportの処理境界を扱う。個別意味検証規則・検証プロファイル・共通通信プロトコル・エンジン配布管理の正本となる設計は資料21第6章に従い、本資料では非破壊保持・処理順序への影響を明示する。

未対応情報を解釈したことにしない。復元不能・衝突時は成功を返さず、失われる情報を診断可能にする。

## 2. データ構造（Rust擬似定義）

```rust
struct RobotDefinition {
    id: RobotId,
    name: String,
    links: Vec<Link>,
    joints: Vec<Joint>,
    // 検証ステータス：概要表示用。具体的な型・配置は後続設計で確定
    // 形式固有情報は所有しない
}

struct SourceDocument {
    id: SourceDocumentId,
    format: SourceFormat,           // 初期: Urdf
    format_version: Option<String>,
    original_xml: String,          // エンジンが返したUTF-8原文を一つ保持
    xml_structure: CommonXmlDocument, // ライブラリ非依存の共通XML構造
    preserved: Vec<PreservedNode>,  // 原文・構造への参照（原文複製なし）
    mappings: Vec<SourceMapping>,  // 意味検証成功後にdomain IDと対応
    diagnostics: Vec<Diagnostic>,  // 現在の診断
    validation_history: Vec<ValidationRecord>, // 適用検証条件・過去の結果
}

// 管理層が保持する関連付けの概念型
struct SourceAssociation {
    source_document_id: SourceDocumentId,
    robot_id: RobotId,
}

struct SourceMapping {
    source_key: SourceNodeKey,
    owner: SourceOwner,             // Robot / Link(LinkId) / Joint(JointId) / ...
    placement: Placement,           // 親source keyと兄弟順序の情報
}

struct PreservedNode {
    source_key: SourceNodeKey,
    // 共通XML構造のノードとUTF-8原文範囲を参照する
    source_range: SourceRange,
    provenance: SourceProvenance,   // 入力documentと位置
}

// UTF-8原文を基準とする概念的な参照型
struct SourceRange {
    // 開始・終了バイトオフセット。境界の厳密な表現は未確定
    /* start, end */
}

struct CommonXmlDocument {
    // 要素、属性、text、名前空間、コメント、CDATA、処理命令
    // 原文範囲への参照と構造上の順序を持つ
    /* ノード型およびフィールドは未確定 */
}

struct ValidationRecord {
    // 診断・検証結果および適用した条件の履歴
    // エンジンID・バージョン、検証規則バージョン、配布物SHA-256
    // プロファイルID・リビジョン、実際の設定値
    // 通信プロトコル・形式固有モデルスキーマ・URDF仕様バージョン
    /* 保存スキーマは未確定 */
}

enum ExportOutcome {
    Complete { bytes: Vec<u8>, diagnostics: Vec<Diagnostic> },
    Conflict { diagnostics: Vec<Diagnostic> },
}
```

これは**概念的な型**であり、正確なRust API・serde schemaを確定したものではない。特に `SourceNodeKey` は原文位置と同一視せず、Import時に生成した安定識別子を保存する。domain IDとSourceNodeKeyは異なる。原文を編集した場合、旧解析結果と旧原文範囲を無効化する。再解析後のSourceNodeKey・Source Mappingの対応再確立方法は既存モデルの再Import規則とともに別途確定する。

検証エンジンは資料21第6.7節の処理結果別の共通応答型で、取得可能な変換済みUTF-8原文、完全な共通XML構造、診断・位置、適用検証条件、検証済み形式固有モデル（URDF）を返す。本体はこれを用いてSourceDocumentを生成・管理し、意味検証成功後に形式別アダプターでRobotDefinitionを生成する。検証済みURDFモデルは中立モデルとは異なる。通信型と永続化型を同一視せず、検証済み形式固有モデルの永続化要否・詳細は未確定とする。

SourceDocumentとRobotDefinitionは独立して保存する。管理層が関連付けを保持し、RobotDefinition未生成時は関連付けを作成しない。Source Mapping・未知情報の保持・関連付け等の問題が残るRobotDefinitionは、問題ありの検証ステータスで登録可能とする（4.3に従う）。不成立の対応付けを正常と扱わない。直接作成したRobotDefinitionはSourceDocumentを必須としない。SourceAssociationは責務を示す概念型であり、一つのSourceDocumentから複数RobotDefinitionへの関連付けを許容する。元ファイルの存在を再読込・復元の前提としない。検証履歴には実際の適用設定値・プロファイルIDとリビジョン・エンジンおよび規則の版・使用配布物のハッシュ等を保持し、元プロファイルの編集・削除やエンジンの追加・削除によって過去の記録を変更しない。具体的な永続化形式・crate配置および逆方向の多重度は未確定とする。

## 3. 所有関係・配置

- `SourceOwner` はdomain IDでLink / Jointを参照する。表示名では参照しない。意味検証成功後に対応を確立する。
- 意味検証エラー時はdomain IDへの対応を必須とせず、UTF-8原文・共通XML構造とsource keyに基づく情報および診断をSourceDocumentに保持する。
- `Placement` は既知要素を含む元の兄弟順序を復元できるよう、親要素のSourceNodeKey、兄弟アンカー、順序を保持する。
- 未知要素の**内部**は順序・属性・子要素・意味を持つtextを共通XML構造とUTF-8原文範囲で保持する。未知要素のXML断片をノード単位で複製保存しない。未知要素内の参照文字列を、意味が不明なまま自動変更しない。
- 既知要素に付いた未知属性も、対応する既知要素へ再付与する。既知属性と同じ展開名（namespace URI + local name）で衝突した場合はConflictとする。
- 削除したLink / Jointに属するPreservedNodeは、ユーザーが明示的に破棄しない限り、独立して保持するSourceDocumentの保存情報から削除しない。元XMLを変更する操作とは区別する。

## 4. Import処理

1. 本体が資料21第6.5節に従って検証プロファイルを決定し、第6.9節に従って検証エンジンを選択する。プロファイル取得、設定、エンジンの互換性・同一性確認に関するエラーは意味検証エラーと区別する。検証を中断すべきエラーがある場合は実行しない。
2. 本体は入力元のXMLを文字変換せずバイト列として取得し、Base64でUTF-8 JSON要求へ格納する。検証方式（通常・分割）および適用検証条件とともに独立した検証エンジンへstdinで渡す。本体のImport・Export等の操作目的を検証方式としない。検証エンジンは入力元ファイルに直接アクセスする必要がない。1要求・1プロセス・1応答とし、通信は資料21第6.8節に従う。
3. 検証エンジンが文字エンコーディング判定、UTF-8変換、XML構文解析、共通XML構造の取得、URDF固有解釈、数値変換、既定値適用、意味検証を行う。文字変換・XML構文エラー、DTD依存のため解釈不能な場合は通常Import失敗とし、診断を返す。意味検証では検出可能な複数の問題を診断する。
4. 本体はstdoutの応答およびManifestとの整合性を確認し、stderrの動作ログ・終了コードとモデル検証結果とを区別する。プロセス異常、プロトコル・応答不整合等を意味検証成功とは扱わない。異常処理の詳細は資料21の未確定事項に従う。
5. 返されたUTF-8原文と完全な共通XML構造・診断・原文位置を用いてSourceDocumentを生成・保持する。DTD依存拒否でも両方を完全に取得できた場合はSourceDocumentを保持し、原文修正・再検証を可能とする。文字変換・XML構文解析失敗等により完全な共通XML構造を取得できない場合はSourceDocumentを登録しない。未知要素・属性はPreserved Dataとして保持し、適用検証条件を結果・履歴に記録する。形式固有の既定値を原文・共通XML構造に挿入しない。
6. 意味検証エラーまたはDTD依存拒否の場合はRobotDefinitionを生成しない。SourceDocumentと診断の保持可否は手順5に従う。承認済み分割Importの例外は4.2に従う。
7. 意味検証に成功した形式固有モデルを本体のURDF変換アダプターで中立モデルへ変換し、canonical変換が成功した場合にRobotDefinitionを生成する。警告のみの場合は生成を妨げない。非単位Joint axis等のcanonical変換は資料21第6.4節に従い、元XMLを変更しない。
8. XML source keyとdomain IDを対応付け、管理層でSourceDocumentとRobotDefinitionを関連付ける。SourceDocument自体の保持が成功し、canonical変換済みの場合に新規RobotDefinitionを登録可能とする。対応付け不能または保持失敗時の登録・結果判定は4.3に従う。
9. Asset参照解決・Asset内容検証とSimulator固有の対応可否・変換検証は、URDF意味検証と分離して行う。必須filename欠落・空文字は意味検証エラー、参照先不存在・アクセス不能・package URI解決不能・未対応形式は参照解決段階の警告とする。Asset追加・再解決ではRobotDefinitionのIDを維持し、再Importを必須としない。

検証エンジン内で既知要素用parserが未知XMLを捨てる場合でも、共通XML解析層で必要な構造・原文範囲を取得し、診断とともに返す。本体でXMLの再解析・URDF固有の既定値決定・意味検証を重複実装しない。parserのdeserialize成功のみで非破壊Import成功とは判定しない。

### 4.1 SourceDocument修正後の再検証

意味検証エラーまたはDTD依存拒否によりRobotDefinitionが未生成の場合、保持できたSourceDocumentを修正可能とする。原文編集時は旧構文解析結果と原文位置を無効化する。修正後の入力を検証エンジンに渡して文字エンコーディング・XML構文・意味検証を再実行し、新しい解析結果と原文位置を取得する。

再検証時は現在の既定プロファイルをデフォルトとし、前回適用したプロファイルの情報を提示する。利用者は必要に応じて適用プロファイルを明示選択できる。現在の既定の参照先不存在時の処理は資料21第6.5節に従い、過去の適用設定値・検証結果は維持する。検証エンジンは通常最新を使用し、旧版が追加導入されている場合は利用者の明示選択を可能とする。

新しい診断結果を反映し、意味検証エラー等が解消してcanonical変換に成功した場合にRobotDefinitionを生成し、Source Mappingと関連付けを確立する。新規登録・完全成功の条件は4.3に従う。編集方法は限定しない。

既存RobotDefinitionがある場合の再Import時のID対応、旧Source Mappingの取扱い、更新規則は別途確定する。

### 4.2 複数ツリーの分割Import

通常Importでは独立した複数Linkツリーを意味検証エラーとして診断する。分割対象は同一SourceDocument内容に紐づくルートLinkのXMLノード参照で識別し、利用者にLink名を表示する。原文が変更された場合は分割対象を再検出し、再承認を取得する。利用者の承認後、元XMLに対する一括分割検証要求を1プロセスで実行し、エンジン内でツリー別に意味検証する。UTF-8原文・共通XML構造は共通とし、ツリー別の結果・診断、成功した各形式固有モデルを一括で受け取る。本体はXMLを分割・再解析せず、成功モデルをcanonical変換する。

共通SourceDocument自体の保持失敗時は全ツリーについて新規登録せず、Import失敗とする。保持成功後はツリー別の意味検証・canonical変換・4.3の登録条件に従い、部分成功を許容する。未承認・拒否時はSourceDocumentのみ保持する。UTF-8原文を変更せず、登録対象についてSource Mappingと関連付けの確立を試みる。ツリー間Mimic参照は分割後の意味検証対象とする。所属先不明の拡張情報は自動割当せず保持・診断する。ノード参照の具体型・要求/応答スキーマ・個別検証条件の記録表現は後続設計で定義する。

### 4.3 RobotDefinitionの登録と非破壊Importの成立条件

| 到達状態（新規Import） | SourceDocument | RobotDefinitionの新規登録 |
| --- | --- | --- |
| 文字変換・XML構文解析失敗 | なし | なし |
| DTD依存拒否 | UTF-8原文と完全な共通XML構造を取得し保持できた場合のみ | なし |
| 意味検証失敗 | 保持可能な場合は保持 | なし |
| canonical変換失敗 | 保持可能な場合は保持 | なし |
| SourceDocument自体の保持失敗 | なし | なし（Import失敗） |
| canonical変換成功・SourceDocument保持成功だがSource Mapping・未知情報の保持・関連付け等に未解決問題 | 保持 | 問題ありの検証ステータスで登録 |
| 必要な保持・対応付けまで成功 | 保持 | 登録（警告のみの場合も可） |

SourceDocumentそのものの保持と、Source Mapping・未知情報保持・関連付けの完了は別に判定する。後者に問題が残る場合は完全な非破壊Import成功と報告しない。専用の修正用モデルを設けず、RobotDefinition自体の検証ステータスに問題の存在を記録する。詳細は診断情報で管理する。上記は新規Importの登録条件であり、既存モデルの削除・上書き規則ではない。外部形式を経由しない直接作成モデルはSourceDocumentを必須としない。

### 4.4 問題ありのRobotDefinitionと編集後の再検証

- 手動編集、プロジェクト保存、再検証は許容する。プロジェクトツリーで問題あり・再検証が必要な状態を識別可能とする。
- シミュレーションと非破壊Exportの可否は、概要表示用の検証ステータスだけで一律に制限せず、各操作に必要な検証結果で判定する。Source Mappingのみの問題など、シミュレーションに影響しない理由ではシミュレーションを禁止しない。非破壊Exportは第5章の必要条件を満たす場合のみ完全成功とする。
- 編集で影響を受ける既存検証結果を無効化する。利用者の明示指示時または検証を必要とする操作の実行前に必要な再検証を行う。編集のたびに詳細な自動再検証を繰り返さない。型・設定可能範囲等の基本入力チェックは別とする。
- 検証ステータスの具体型・表示連携、検証結果の無効化範囲と永続化、操作ごとの具体的な判定条件、既存RobotDefinitionの再Import時の扱いは後続設計で定義する。

## 5. Export処理

通常のモデルExportは対象操作に必要な条件を満たす単一RobotDefinitionを前提とする。意味検証エラー等によりRobotDefinitionが未生成の場合は通常のモデルExportを行わない。登録済みモデルの検証ステータスのみで可否を一律判定しない。SourceDocumentの保持・編集はモデルExportと区別する。

1. 本体の形式別Export処理でcanonical modelから最新の既知URDF要素・属性を構築する。
2. Source Mappingで所有domain IDを解決する。
3. 元の親・兄弟アンカーを利用し、SourceDocumentの共通XML構造・UTF-8原文範囲を参照して未知属性・要素を復元する。
4. 既知属性との衝突、所有要素削除、復元位置不明、未知情報内の明白な旧名参照等を診断する。
5. Conflictがあれば通常の完全Exportを拒否する。部分出力を完全Exportと表示しない。同形式でもlossy Exportは明示的な利用者判断を必要とする別操作とし、失われる内容を列挙する。具体的なlossy操作のAPI・提供工程は別途確定する。
6. UTF-8として生成したXMLを通常検証要求で検証エンジンへ渡し、XML構文解析・URDF意味検証を再実行する。本体は返却された共通XML構造と検証済みURDFモデルを使用し、既知データ・Preserved Dataの復元を確認してから完全Export成功とする。エンジン実行・通信異常や検証エラーを完全Export成功と報告しない。

Export時の検証プロファイル・エンジン選択の詳細、既定値適用済みのモデルとの比較方法、表記復元・診断・結果の永続化規則は詳細設計で確定する。

異形式（URDF→MJCF等）へのExportでは、元形式のPreservedNodeを無条件に出力しない。情報が表現できない場合は明示的なlossy操作とdiagnosticを要求する。

### 5.1 分割Import後の単独URDF Export

対象RobotDefinitionから単一ツリーのURDFを生成する。元の複数ツリーを再構築しない。複数ロボットのマージは別ツールの責務とし、初版の通常Exportには含めない。

| 情報 | 扱い |
|---|---|
| 対象RobotのLink・Joint | 出力する |
| 対象Robotが参照する共通Material | 出力する |
| 対象Robotに属する未知要素・属性 | 復元する |
| 他のRobotに属する情報 | 出力しない |
| 所属先不明の未知情報 | 元SourceDocumentに保持し、診断する。自動複製・割当しない |
| 元の複数ツリー構造 | 復元しない |

完全Exportの判定は対象RobotDefinitionの復元範囲に対して行う。所属先不明の情報を復元済みとは報告しない。既存のConflict・lossy判定規則を維持する。

## 6. 編集操作別の扱い

| 編集操作 | Known Data | Preserved Data |
|---|---|---|
| mass / limit等の変更 | 新値で出力 | 所有要素へ再付与 |
| Link / Joint名変更 | 新名で出力 | domain IDで追従。未知断片内部の文字列は原則変更せず診断 |
| Link / Joint追加 | 新規要素として出力 | 元の未知情報は変更しない |
| 所有Link / Joint削除 | 対象を出力しない | 孤立データを保持し、完全ExportをConflictにする |
| 既知要素の並べ替え | 新しいcanonical順序を優先 | anchorが解決できない場合はConflict |
| 既知属性と未知属性の衝突 | 勝手に上書きしない | Conflictとして両値を報告 |

## 7. XML保持保証

### 7.1 入力エンコーディング

- XMLのエンコーディング判定・変換は検証エンジンが行う。本体は入力バイト列を変換しない。
- UTF-8、UTF-16LE、UTF-16BEは必須対応とする。追加の形式は厳密な不正バイト列・変換エラー検出が可能な採用ライブラリの対応範囲とする。
- BOM、先頭バイトパターン、XML宣言に基づく標準判定を使用し、統計的推定は行わない。判定不能、宣言不整合、変換不能はImportエラーとし、明示指定による再Importを可能とする。推測による自動復旧および代替文字への置換を行わない。
- 入力はUTF-8へ統一し、XML宣言のencoding属性を整合させる。SourceDocumentの原文はエンジンが返した変換済みUTF-8のXMLとし、変換前のバイト列は保持しない。通常ExportはUTF-8で行う。

### 7.2 共通XML構造と原文参照

共通XML構造は要素・属性・テキスト・名前空間・コメント・CDATA・処理命令を構造化し、意味を持つテキスト空白を保持する。未知要素・属性の名前空間、属性値、子要素階層、テキスト、相対順序、所有要素への対応を保持する。

各ノードの開始・終了位置は変換済みUTF-8原文を基準とするバイトオフセットで参照する。インデント・改行・属性引用符等の表記情報も原文範囲により扱い、ノードごとに原文を複製しない。原文編集時は旧解析結果と範囲を無効化し、再解析で取得する。

URDFの既定値を適用する場合も、原文と共通XML構造は変更しない。既定値を反映した形式固有モデルと既定値情報は検証エンジンから受け取り、RobotDefinition生成に用いる。

同一形式Exportの保証は意味・構造上のround-tripである。元の空白・引用符・属性順序・XML宣言および実体参照の字面や、元ファイル全体のbyte一致は保証しない。コメント・CDATA・処理命令等もImport時の構造化保持対象であり、Export時の具体的復元規則、表現が変わる場合の判定・診断の詳細は未確定とする。保証範囲の情報を黙って欠落させない。

### 7.3 DTDとXML実体参照

定義済みXML実体・数値文字参照は対応する。DOCTYPE宣言は保持し警告する。DTD内部・外部実体を展開せず、外部DTDを取得・読み込みしない。DTDに依存してモデルを正しく解釈できない場合は対応範囲外としてImportを拒否する。SourceDocument保持はUTF-8原文と完全な共通XML構造が得られた場合に限る（第4章）。

対象モデル形式の仕様・標準実装を基準として対応範囲を判断する。実動作比較・DTD依存の検出、DOCTYPEの具体的な保持表現、Export時の復元詳細は資料21第6.6節に従って詳細設計で確定する。

## 8. Fixtureとテスト対応

- `minimal.urdf`: 2 Link / 1 Joint、origin / axis / limit / inertial（RM-001〜RM-015）
- `unknown-extension.urdf`: Robot / Link / Jointの未知属性と未知子要素（RM-011, RM-025）
- `mixed-order.urdf`: 既知要素間に未知要素、namespace付き属性（RM-026, RM-027, RM-032）
- `renamed-owner.urdf`: 所有Link名変更と未知断片内の旧名参照（RM-028）
- `deleted-owner.urdf`: 所有Link削除後のConflict（RM-029）
- `conflicting-attribute.urdf`: 既知・未知属性衝突（RM-030）

fixtureは本リポジトリ独自作成とし、第三者Robotの再配布条件に依存させない。追加検証は資料20の次のケースを参照する。

- RM-070〜078: 検証プロファイル・検証履歴
- RM-079〜088: UTF-8/UTF-16・エンコーディング異常、共通XML構造・原文範囲、原文修正、DOCTYPE・実体参照、既定値、形式固有モデル
- RM-089〜104: 独立検証エンジンの実行・通信・互換性・配布管理
- RM-105・106: 完全な非破壊Importの成立条件、同形式の明示的lossy Export
- RM-107〜113: SourceDocument保持失敗、問題ありのRobotDefinitionの操作可否、編集後再検証、分割対象識別、処理結果別応答・共通診断型・検証方式別要求

各ケースの具体的fixtureは詳細設計確定後に定義する。

## 9. 実装開始前の確認点

- XML・文字変換ライブラリ選定、共通XMLノード型、UTF-8原文範囲の表現と検証、DTD依存判定、標準実装との比較
- URDF parserの既知要素判定・既定値情報と、共通XML構造のsource mappingの整合性
- SourceNodeKey / SourceDocumentIdの永続化表現、原文修正後の参照無効化と再対応付け
- ExportのConflict診断構造、表記復元規則、明示的lossy操作のAPI、再検証条件の選択・復元確認方法
- canonical JSONのversioned schema、Preserved Dataの参照保存方式、検証履歴・検証条件の保存形式
- SourceDocumentの独立永続化と管理層による関連付けの具体的なschema・crate配置、逆方向の多重度、既存RobotDefinitionの再Import規則
- 形式固有モデル・検証要求/応答の具体スキーマ、領域別診断コード一覧、分割対象のノード参照形式、エンジンの異常処理等（資料21の詳細設計項目）
- 検証ステータス・診断・検証履歴の関係、操作別判定条件、無効化範囲と永続化の具体設計
- 分割Importの部分成功・単独Export・共有情報保持のテスト（資料20 RM-045〜RM-051）および新規確定方針の追加テスト仕様

これらをfixtureとテストで確かめるまで、完全な非破壊Export対応を宣言しない。

---

[目次](../目次.md) > 検討資料 > robot-model 非破壊Import Export 詳細設計
