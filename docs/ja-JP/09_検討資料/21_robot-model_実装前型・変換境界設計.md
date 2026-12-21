<!--
HLDocS:LLM-MANAGED
doc_id: doc-20261008-000001Z-RMAP
lang: ja-JP
document_type: research
canonical_title: robot-model 実装前型・変換境界設計
canonical_document: true
-->

[目次](../目次.md) > 検討資料 > robot-model 実装前型・変換境界設計

# robot-model 実装前型・変換境界設計

## 1. 対象

テスト仕様20に定義する初期検証を実施するための初期Rust型・責務境界を定義する。現段階は設計のみとし、既存Meridian Runtime / workflow-ide-frameworkの実装を変更しない。

## 2. Crate境界

- `robot-model`: 中立なRobotDefinition、domain ID、frame、数値型、構造Validation。
- 検証エンジン（独立実行可能コンポーネント）: 入力XMLの文字エンコーディング判定・UTF-8変換、XML構文解析、形式固有の解釈・数値変換・既定値適用、意味検証、共通XML構造・検証済み形式固有モデル・診断の返却。
- `robot-model-import`: アプリケーション側のImport統括、検証エンジンとの通信、SourceDocument生成、形式別アダプターによるcanonical変換、domain IDとSource Mappingの確立、診断の管理。XML構文解析・URDF固有の既定値決定・意味検証を重複実装しない。
- `robot-model-persistence`（分離は保留）: canonical JSONの保存・読込。初期はrobot-modelのfeature/moduleとしてもよいが、schemaとdomain型を同一視しない。
- `robot-coordinate-adapter`（分離は保留）: ROS系とSansaXR系の座標変換。初期は純粋関数で検証し、VR runtime依存を入れない。

SourceDocumentとRobotDefinitionは独立して保持し、管理層が関連付けと永続化を担当する。一つのSourceDocumentから複数RobotDefinitionへの関連付けを許容する。管理層の具体的なcrate配置は未確定とする。

依存は `robot-model-import -> robot-model` とし、robot-modelはImporter、検証エンジン、MuJoCo、Meridian、workflow-ide-frameworkへ依存しない。本体と検証エンジンはバージョン管理された通信プロトコルで結合し、エンジンの追加・更新に本体の再ビルドを要求しない（対応プロトコル・モデルスキーマの範囲内）。共通通信型、管理層、形式別アダプターの具体的なcrate配置は詳細設計で確定する。初版で既存API・データ構造との互換性維持を制約としない。

## 3. Domain ID

`RobotId`、`LinkId`、`JointId`、`ComponentId`、`ConnectionId` を型で区別する。表示名は変更可能で、IDは変更しない。

初期内部表現はUUIDを候補とするが、URDF Importで毎回ランダムIDを振ると同一sourceの再Import差分比較が困難になる。初回Import時のID生成と、既存Definitionへの再Importでの対応付けは別責務として扱う。Project所属のFramework `resource_id` とdomain IDは共有しない。

## 4. 数値・座標

- 内部数値は原則 `f64`。
- 位置・長さm、角度rad、質量kg、時間s。慣性tensorはkg·m²、角速度rad/s、トルクN·m。
- canonical body frameは右手系、+X前、+Y左、+Z上。
- `Vector3`、`Rotation3`、`Transform3`、`Inertia3`等の型を用途別に区別する。
- Transformは「どのframeからどのframeへの変換か」をAPI・命名で明示する。単なる3要素配列を位置・回転軸・角速度で混用しない。
- 角度やJoint axisは対応frameに属する値であり、すべてworld frameに固定しない。
- 姿勢表現は単位Quaternionを第一候補とし、matrix / RPYとの変換を境界で扱う。正規化、非有限値、特異点・丸め誤差の検証を行う。

## 5. canonical JSON

初期形式はJSONを候補とするが、Rust structの自動serialization出力をそのまま長期schema契約にしない。保存するのはdomain ID、metadata、Link / Joint / Component / Connection、frame・物理量、Asset参照であり、Framework resource_idやfilesystem絶対pathは正本として埋め込まない。

Schema migrationはRuntime Application data_versionとの責務関係を確認してから確定する。保存・再読込でdomain構造が一致することをRM-009で検証する。

## 6. URDF解析・意味検証

既存Rust URDF parser crateおよびXML解析・文字変換ライブラリを検証エンジンの内部実装候補として調査・評価する。自作XML parserは初期既定としない。license、対応範囲、未知情報の検出・原文位置参照、既定値処理、保守状況、依存関係を確認する。Parser固有型を通信プロトコルやrobot-model Public APIへ露出しない。

### 6.1 処理境界

1. 本体は入力XMLをバイト列として取得し、選択された検証エンジンに検証条件とともに渡す。
2. エンジンは文字エンコーディング判定・UTF-8変換、XML構文解析を行う。変換不能・構文エラー等は通常Import失敗とし、診断を返す。
3. エンジンは形式固有の解釈・数値変換・URDF仕様バージョンに応じた既定値適用・意味検証を行い、構文解析結果と区別して結果を返す。
4. 本体は構文解析成功時、UTF-8原文と共通XML構造等をSourceDocumentとして保持する。意味検証エラーがある場合はSourceDocumentと診断を保持し、RobotDefinitionを生成しない。シミュレーション対象としない。承認済み分割Importの例外は6.3に従う。
5. 意味検証に成功した形式固有モデルを形式別アダプターで中立モデルに変換し、canonical変換に成功した場合にRobotDefinitionを生成する。警告のみの場合は生成を妨げない。本体で形式固有解釈を再実施しない。
6. Source Mappingとdomain IDの対応を確立し、管理層でSourceDocumentとRobotDefinitionを関連付ける。
7. Asset参照解決・Asset内容検証およびSimulator固有の対応可否・変換検証はURDF意味検証と分離する。

SourceDocument修正後は旧構文解析結果・原文位置参照を無効化し、構文解析・意味検証を再実行する。意味検証エラーが解消しcanonical変換に成功した場合にRobotDefinitionを生成する。編集方法は限定しない。既存RobotDefinitionの再Import更新規則は別途確定する。

### 6.2 診断

ImportResultはSourceDocument、0件以上のRobotDefinition、診断結果を区別して扱える構造とする。文字変換・XML構文解析失敗は別途errorで返す。意味検証では検出可能な複数の問題を収集する。

既存の診断分類候補 `Warning`、`Unsupported`、`MissingAsset`、`Approximated` を維持し、文字変換・XML構文エラー、URDF意味検証エラー、プロファイル取得・設定のエラー/警告、検証エンジンの実行・通信・互換性異常、Asset参照解決・内容検証、Simulator未対応・変換エラーを区別する。具体的な型・コード体系は別途確定する。

Simulator固有の未対応機能を理由に、URDF自体の意味検証エラーと判定しない。個別の意味検証規則と期待結果はテスト仕様20と整合させる。

### 6.3 複数ツリーの分割Import（SV-016）

通常Importでは独立した複数Linkツリーを意味検証エラーとする。利用者の承認後に限り分割Importを実施する。各ツリーを独立して意味検証エンジンで検証し、意味検証およびcanonical変換に成功したもののみRobotDefinitionを生成する。部分成功を許容する。未承認・拒否時はRobotDefinitionを生成しない。元XMLと診断はSourceDocumentに保持する。ツリー間Mimic参照は分割後の意味検証対象とする。共有情報・所属不明情報の扱いは資料22の保持・関連付け規則に従う。分割Import時の要求・結果の具体的スキーマは詳細設計で確定する。

### 6.4 個別意味検証規則

Link / Jointの基本トポロジーとMimic参照は、資料20のRM-033〜037に従って次のように検証する。

- 存在しないparent / child Linkへの参照、Link / Joint参照関係の循環は意味検証エラーとする。
- 存在するJointを参照する非循環のMimic連鎖は、連鎖自体を意味検証エラーとしない。
- 存在しないJointへのMimic参照、自己参照、複数Joint間のMimic循環は意味検証エラーとする。
- 独立した複数Linkツリーの扱いは6.3に従う。Simulator固有の対応可否はこれらの意味検証とは区別する。
- canonicalモデル自体の構造Validation（RM-006・007等）はURDF入力に対する意味検証とは別の責務とする。

| 対象 | エラー | 警告 | 許容・処理 |
| --- | --- | --- | --- |
| Inertial | 必須属性欠落、数値変換不能、非有限値、負の質量、負の慣性主値、慣性主値の三角不等式違反 | 質量ゼロ、慣性テンソルの特異性 | Inertial省略は許容。Simulator固有の最小質量制限は別検証 |
| Joint axis | ゼロベクトル、非有限値、数値変換不能 | 非単位ベクトル | 単位ベクトルは正常。省略時はURDF既定値。非単位ベクトルはcanonical変換時に正規化し、元XMLは変更しない |
| Joint Limit | lower > upper、負のeffort・velocity、非有限値、数値変換不能、URDF version・Joint typeに応じた必須属性欠落 | lower = upper、velocityゼロ | lower < upperは正常。effortゼロは許容しActuatorの有無とは区別 |
| Geometry | Box辺長・Sphere半径・Cylinder半径と長さの負値、非有限値、数値変換不能、必須属性欠落 | 上記寸法のゼロ値、Mesh scaleのゼロ値 | Mesh scaleの負値は鏡像表現として許容。法線・頂点順序の扱いは別途設計 |
| 外部Asset参照 | 必須filename欠落・空文字 | 参照解決段階での参照先不存在、アクセス不能、package URI解決不能、未対応ファイル形式 | Asset解決・内容検証・Simulator固有検証は別段階。Asset追加・再解決でRobotDefinitionのIDを維持し、再Importを必須としない |

入力値の符号・大小関係は厳密判定とする。浮動小数点演算に起因する誤差のみに物理量・演算別の許容誤差を適用し、全項目共通の固定epsilonは使用しない。具体的な値、極小axisの判定、ノルム・慣性主値等の算出方法は詳細設計で確定する。

### 6.5 検証プロファイル

- 変更不可の標準プロファイルを提供し、それを基に作成する利用者定義プロファイルを選択可能とする。標準・利用者定義ともバージョン管理し、利用者定義はアプリケーション共通またはプロジェクト固有で管理する。
- 利用者は演算の許容誤差と推奨範囲を設定できる。意味検証規則、エラー・警告の分類、システム定義の設定可能最小値・最大値・標準値は変更不可とする。
- 推奨下限・上限の初期値はシステムが定義し、利用者定義では設定可能範囲内で変更可能とする。
- 設定可能範囲外または非有限の設定値は拒否する。範囲内かつ推奨範囲外は警告して許容し、推奨範囲内は正常とする。プロファイル設定・変更時とURDF検証時の双方で警告し、設定警告とURDF意味検証警告は区別する。

Import時の選択順は次のとおりとし、設定値の階層間合成は行わない。

| 順位 | 選択元 | 指定・参照先が存在しない場合 |
| --- | --- | --- |
| 1 | Import時の明示指定 | 明示指定なしは次順位へ。指定先不存在はエラー・検証中断 |
| 2 | プロジェクト既定 | 未指定は次順位へ。参照先不存在は警告・次順位へ |
| 3 | アプリケーション既定 | 未指定は次順位へ。参照先不存在は警告・次順位へ |
| 4 | 標準プロファイル | 取得不能はエラー・検証中断 |

フォールバックによって既定設定を書き換えない。再検証では現在の既定をデフォルトとし、前回適用プロファイルの情報を利用者に提示する。必要に応じて明示選択で切り替えられる。

検証結果には実際の適用プロファイルID・リビジョン、設定値、エンジン・規則バージョン等の検証条件を保持する。元プロファイルの変更・削除や再検証で過去の記録を変化させない。具体的な設定値一覧・保存形式・版管理形式は詳細設計で確定する。

### 6.6 XML原文・共通XML構造

入力XMLの文字エンコーディングはエンジンがBOM・先頭バイトパターン・XML宣言に基づき標準的に判定する。UTF-8、UTF-16LE、UTF-16BEを必須対応とし、その他は不正バイト列・変換エラーを検出できる採用ライブラリの対応範囲とする。統計的推定、自動推測による復旧、代替文字置換は行わない。判定不能・宣言不整合・変換不能はImportエラーとし、利用者の明示指定による再Importを可能とする。

UTF-8へ統一し、XML宣言のencoding属性を整合させる。変換前バイト列は保持しない。原文位置の基準は変換後のUTF-8 XML原文である。

- XML解析ライブラリに依存しない共通XML構造を使用する。
- 要素、属性、テキスト、名前空間、コメント、CDATA、処理命令を構造化する。意味を持つテキスト空白は保持する。
- 原文は一つ保持し、各ノードの開始・終了位置をUTF-8のバイトオフセットで参照する。未知要素の原文、インデント、改行、属性引用符等は原文範囲で参照し、ノードごとに原文を複製しない。
- 原文編集時は旧解析結果・原文位置を無効化し、再解析で取得する。

定義済みXML実体・数値文字参照に対応する。DOCTYPE宣言は保持・警告し、DTD内部・外部実体の展開や外部DTD読み込みは行わない。DTDに依存して正しくモデルを解釈できない場合は対応範囲外としてImportを拒否する。XML一般の全機能ではなく対象モデル形式の仕様・標準実装を基準に対応範囲を判断する。参照先: [urdfdom](https://github.com/ros/urdfdom)、[TinyXML2](https://github.com/leethomason/tinyxml2)。実動作比較・DTD依存の検出詳細、具体的なノード型・範囲表現は未確定。

### 6.7 検証エンジンとアプリケーションのデータ境界

共通化するのは検証要求、検証結果、共通XML構造、構造化診断・原文位置、適用検証条件、バージョン情報である。検証済みモデルは形式固有の型とし、中立モデルへの変換は本体側の形式別アダプターが担当する。

URDFの仕様バージョンに応じた既定値の決定・適用は検証エンジンの責務とする。XML原文・共通XML構造には既定値を挿入せず、数値変換・既定値適用済みの検証済みURDFモデルと既定値情報を返却する。形式固有モデルと原文の対応情報を本体でSource Mappingに使用できるようにする。本体でXMLの再解析・URDF固有の既定値計算・意味検証を重複実装しない。

今回の実装対象はURDFのみとする。将来MJCF等の形式を追加できる境界とするが、MJCF固有モデル型・変換アダプターの先行実装は行わない。具体的な型、既定値一覧・差異、形式固有モデルスキーマの互換性は詳細設計で確定する。

### 6.8 検証エンジンの実行・通信

- 独立した実行可能プロセスを1要求につき1回起動し、応答後に終了する。要求間の内部状態、セッション、常駐サーバー管理、通信ポートは設けない。並列検証は独立プロセスの複数起動で対応可能とする。常駐方式は起動コストが実測上の問題となった場合に再検討する。
- stdinに検証要求、stdoutに検証応答・構造化診断、stderrに動作ログを用いる。プロセス終了コードは実行成否を表し、XML構文エラー・意味検証エラー等のモデル検証結果とは区別する。
- UTF-8 JSONの1要求・1応答とし、EOFをメッセージ境界とする。入出力バッファによるデッドロックを防止する。バイナリ形式は性能上の問題が実測された場合に再検討する。
- 本体は入力XMLを文字変換せず、バイト列をBase64でJSON要求に格納する。エンジンが復元して文字エンコーディングを判定・変換し、UTF-8変換済みXML原文をJSON文字列として返す。入力元ファイルへのエンジンからの直接アクセスを必要としない。
- エンジンの異常終了が本体の異常終了に直結しない構成とする。ただし独立プロセス化のみでセキュリティ隔離を保証しない。

共通通信プロトコルはMajorを非互換変更、Minorを後方互換変更とし、双方の対応範囲内のバージョンを使用する。範囲外は拒否し動的交渉は設けない。通信プロトコル、エンジン、検証規則、形式固有モデルスキーマ、URDF仕様の各バージョンは独立管理する。具体的なJSONスキーマ・互換性判定詳細、タイムアウト、サイズ・メモリ・並列数の制限、性能測定は詳細設計で扱う。

### 6.9 検証エンジンの配布・選択・同一性確認

通常は最新の検証エンジンを使用し、旧エンジンが必要な場合は追加導入のうえ利用者が明示選択する。旧検証アルゴリズムを本体に保存しない。初版は最新エンジンのみ提供し、将来複数バージョンを共存できる構造とする。

- 配布単位にManifestを含め、エンジン一覧表示・選択・互換性事前判定に利用する。通常の検証応答の情報と照合し、情報取得専用の起動・通信は設けない。
- 標準管理領域からの自動検出と、外部配置の利用者による明示登録を許容する。選択・互換性判定・実行処理は共通化する。外部登録解除では実ファイルを削除しない。
- エンジンIDとバージョンの組合せで識別する。同一ID・同一バージョンの追加登録は拒否し、自動検出で重複した該当エンジンはすべて使用不可とする。同一実ファイルの再登録は登録済みとして扱い、自動上書き・優先順位による自動選択は行わない。
- 実行ファイルおよび検証結果に影響する配布ファイルをSHA-256で同一性確認する。登録・検出時のハッシュを記録し、実行前に再計算・照合する。不一致なら実行拒否し、自動再登録しない。標準配置・外部登録の双方に適用する。検証履歴に実際に使用した配布物のハッシュを保持する。
- Manifestと応答の照合は情報整合性の確認、ハッシュ照合は登録・検出時と実行前の同一性確認であり、配布元の真正性・安全性を保証しない。初版でデジタル署名を必須としない。
- 初版は手動取得・展開・配置・削除とし、新バージョンは追加配置する。本体は再検出操作を提供する。専用パッケージ管理、オンライン取得、自動更新は初版対象外とする。

Manifestの具体スキーマ、配置先・配置規則、対応範囲の照合詳細、不整合時の処理、ハッシュ対象ファイルの定義・集約方法、開発用更新手順、照合から実行までの変更対策は詳細設計で確定する。

## 7. Frame変換とVR

ROS系からSansaXR系への基底変換は `(x,y,z) -> (-y,z,x)`、行列 `C` のdeterminantは-1。

- 極性ベクトル: `p_vr = C p_ros`
- 回転行列: `R_vr = C R_ros C^-1`
- 軸性ベクトル: `a_vr = det(C) C a_ros`
- 慣性tensor: `I_vr = C I_ros C^T`
- Mesh三角形: windingと法線の整合を検証

この変換は同じ物理方向を示すframe同士の基底変換であり、Robot配置やWorld原点の差は別のTransformとして合成する。

## 8. 初期実装順序と完了条件

1. 資料20・22と本資料の整合を確認し、設計・テスト仕様を確定する。
2. 対象テストを先に作成し、その後に対象実装を変更する。
3. canonical round-tripとImport diagnosticsを確認する。
4. RM-016〜RM-024のframe / unit / VR adapter数学テストを実装する。
5. 全対象テストの成功、追加実装のunit test coverage 100%を検証する。
6. Microban等の第三者Robotを使った統合検証はlicense確認後に別途行う。

## 9. 未決事項

- UUID生成・再Import時のID対応規則
- 数学crateの採否
- URDF parser crateの選定
- canonical JSON schemaの正式field名
- persistenceを独立crateとするか
- Asset参照解決のApplication integration契約・再解決API
- 管理層のcrate配置、永続化schema、SourceDocumentとRobotDefinitionの逆方向の多重度、再Import更新規則
- 個別URDF意味検証の具体的な許容誤差・判定方式、診断コード体系、検証プロファイル設定値・保存形式
- XML解析・文字変換ライブラリ選定、エンコーディング判定詳細、DTD依存の検出および標準実装との比較、共通XMLノード型と原文範囲
- URDF既定値一覧・バージョン差異、検証要求/応答および形式固有モデルスキーマ・互換性
- エンジンManifest・配置・ハッシュ集約・実行前照合後の変更対策、プロセス実行・異常処理・資源制限の詳細と性能検証

これらは実装前に必要な範囲で決める。Meridian Console / URDF Kitchenの内部実装へ直接依存する設計にはしない。

## 10. 初期技術選定（実装候補）

- URDF Parser: `urdf-rs` 0.10系を第一候補とする。Link / Joint中心のparserであるため、未知要素・拡張属性の検出が十分かをfixtureで確認する。parserが未知要素を読み捨てる場合、検証エンジン内で共通XML構造を取得する解析層を併用する。silent discardは認めない。
- 数学: `nalgebra` を第一候補とする。Vector3、UnitQuaternion、Isometry3、Matrix3等を内部計算に使用する。ただしdomain Public APIとcanonical JSONへライブラリ固有serialization形式を無条件に露出させない。
- Domain ID: `uuid` 1系のUUID v4を新規entity生成の第一候補とする。再Importで既存entityとの対応を必要とする場合は名前だけの自動上書きではなく、source identityと既存domain IDの照合手順を別途定義する。
- Persistence: `serde` / `serde_json` を初期候補とし、versioned DTOをdomainと分離する。初期JSON field名とmigration責務はschema確定時に決定する。
- Crate分離: 初期は `robot-model` と `robot-model-import` を独立crate候補とし、persistenceとcoordinate adapterの別crate化は実装規模を見て判断する。検証エンジンは独立実行可能コンポーネントとし、その内部crate・本体との通信型の配置は詳細設計で決定する。

`nalgebra` 0.35.0の公表MSRVはRust 1.89.0。実装環境のtoolchainが満たすか確認する。依存versionはCargo.lock等で検証時に固定する。

この選定は6章の責務境界・共通XML構造・文字変換/解析要件および更新後の資料20のテストケースを満たすことを条件とする。特にRM-011のunsupported diagnosticsとRM-024のURDF frame意味の保持をparser選定のgateとする。ライセンス、依存関係、Rust toolchain適合は実装時に最終確認する。


## 11. 未対応データの非破壊保持とExport復元

SansaVRMと同様に、Import時に未対応情報を捨てず、canonical保存・再読込・既知項目の編集後も保持し、同一形式へのExportで復元できることを基本要件とする。診断だけ出して破棄する方式は不可。

### 11.1 モデルと形式固有情報の分離

- Known Data: robot-modelが解釈するLink、Joint、Frame、Inertial等。
- Preserved Data: 形式固有の解釈で未対応の要素・属性・拡張情報。source formatとformat version（判別可能な場合）、SourceDocumentのUTF-8原文範囲および共通XML構造の参照、順序・配置情報を保持し、ノードごとの原文複製は行わない。
- Source Mapping: source要素の安定した参照先とdomain IDの対応を保持する。Link / Jointの表示名変更だけで紐付けを失わない。
- SourceDocumentはRobotDefinitionから独立して保持する。意味検証エラー時もUTF-8原文・共通XML構造と診断結果を保持し、domain IDとの対応が未確定でも保存できる。検証条件・適用バージョン・配布物ハッシュ等の検証履歴を保持する。
- 永続化ではRobotDefinition、SourceDocument、Preserved Data、Source Mapping、関連付け、検証結果・検証条件を保持する。元ファイル、元プロファイルの現在の設定値や存在を復元の前提としない。

形式固有のXML構造をrobot-modelの物理domain属性へ無理に変換しない。URDF、将来のMJCF等の保持・復元規則は各format adapterが担当する。

### 11.2 Export規則

通常のモデルExportは正常な単一RobotDefinitionを前提とする。URDF Exportは単一ツリーのURDFを生成し、分割元の複数ツリーを再構築しない。共有情報と所属不明情報は資料22の規則に従う。複数ロボットのマージは別ツールの責務とし、初版の通常Export対象外とする。SourceDocumentのみの保持・編集とは区別する。

1. 既知項目は現在のcanonical modelから出力する。
2. 未対応項目はSource Mappingに従って元の位置・順序・所有要素へ復元する。
3. Link / Jointの名称変更後もdomain IDに紐付いた未対応項目を復元する。未対応断片内部の文字列参照を自動的に書き換えられるとは限らないため、参照の曖昧さは診断する。
4. 削除された所有要素、構造変更による配置先不明、名前衝突等はConflict / Unresolvedとして扱い、黙って破棄・別要素へ移動しない。
5. 完全復元できない場合、通常の完全Export成功とは報告せず、Conflictの場合は完全Exportを拒否する。lossy Exportは明示的な利用者判断を必要とする別操作として扱い、失われる内容を列挙する。

通常ExportはUTF-8とする。保証するのは未対応情報の意味と構造の保持であり、変換前バイト列や既知項目編集後のXML全体のbyte一致ではない。コメント、CDATA、名前空間等の構造と原文範囲は6.6に従って保持する。Export時の具体的な表記復元規則は資料22および詳細設計で定める。

### 11.3 Parser選定への影響

`urdf-rs` は既知URDF構造の解釈候補として維持するが、それだけでlossless preservationを保証しない。エンジン内で原文XMLの構造・未対応要素・属性を把握できるXMLイベント/ツリー解析層（例: `quick-xml`）を併用する案を候補とする。解析結果の要素対応、共通XML構造への変換、変更箇所への復元を検証する。

エンジンは未対応情報の診断と共通XML構造・原文位置を返し、本体側ImporterはPreserved Dataとして保持する。形式固有の未対応情報を単なるWarningに置き換えない。

### 11.4 追加検証

テスト仕様20のRM-011およびRM-025〜032で検出・保持・再Export、canonical round-trip、既知属性編集、名称変更、要素削除、参照衝突、異形式Export時の扱いを検証する。完全な非破壊Importの成立条件と同形式の明示的lossy ExportはRM-105・106で検証する。異形式Exporterの導入時期は初版の対象外とする。

---

[目次](../目次.md) > 検討資料 > robot-model 実装前型・変換境界設計
