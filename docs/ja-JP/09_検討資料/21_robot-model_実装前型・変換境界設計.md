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
4. 本体はUTF-8原文と完全な共通XML構造が得られた場合にSourceDocumentを保持する。意味検証エラー時および完全な共通XML構造を取得できたDTD依存拒否時はSourceDocumentと診断を保持し、RobotDefinitionを生成しない。完全な共通XML構造を取得できない場合はSourceDocumentを登録しない。承認済み分割Importの例外は6.3に従う。
5. 意味検証に成功した形式固有モデルを形式別アダプターで中立モデルに変換し、canonical変換に成功した場合にRobotDefinitionを生成する。警告のみの場合は生成を妨げない。本体で形式固有解釈を再実施しない。
6. Source Mappingとdomain IDの対応を確立し、管理層でSourceDocumentとRobotDefinitionを関連付ける。非破壊ImportでSourceDocument自体の保持に失敗した場合は、canonical変換に成功していてもRobotDefinitionを新規登録しない。SourceDocumentを保持でき、canonical変換済みのRobotDefinitionがある場合は、Source Mapping・未知情報の保持・関連付け等に問題が残ってもRobotDefinitionを問題ありの検証ステータスで登録する。完全な非破壊Import成功とは区別する。
7. Asset参照解決・Asset内容検証およびSimulator固有の対応可否・変換検証はURDF意味検証と分離する。

SourceDocument修正後は旧構文解析結果・原文位置参照を無効化し、構文解析・意味検証を再実行する。意味検証エラーが解消しcanonical変換に成功した場合にRobotDefinitionを生成する。編集方法は限定しない。既存RobotDefinitionの再Import更新規則は別途確定する。

RobotDefinition自体の検証ステータスはプロジェクトツリー上の概要表示に用い、詳細は診断情報で管理する。問題ありでも手動編集・プロジェクト保存・再検証を許容し、シミュレーション・非破壊Exportの可否は各操作に必要な検証結果に基づいて判定する。Source Mappingの問題だけでシミュレーションを禁止しない。編集により影響を受ける検証結果を無効化し、再検証が必要な状態を識別可能とする。再検証は利用者指示時または必要な操作の実行前に行い、編集確定ごとに詳細検証を繰り返さない。基本的な入力チェックは別とする。具体的な状態表現、判定条件、無効化範囲および永続化は後続設計で定義する。

### 6.2 診断

ImportResultはSourceDocument、0件以上のRobotDefinition、診断結果を区別して扱える構造とする。文字変換・XML構文解析失敗は別途errorで返す。意味検証では検出可能な複数の問題を収集する。

既存の診断分類候補 `Warning`、`Unsupported`、`MissingAsset`、`Approximated` を維持し、文字変換・XML構文エラー、URDF意味検証エラー、プロファイル取得・設定のエラー/警告、検証エンジンの実行・通信・互換性異常、Asset参照解決・内容検証、Simulator未対応・変換エラーを区別する。診断情報の構造を共通化し、診断コードはXML、URDF、canonical、Asset、Simulator固有等の領域別に管理する。診断コードと重要度（エラー・警告等）を分離し、既存の診断分類候補と混同しない。共通診断型の論理項目は6.7に示す。具体的なコード一覧・フィールド型は別途確定する。

Simulator固有の未対応機能を理由に、URDF自体の意味検証エラーと判定しない。個別の意味検証規則と期待結果はテスト仕様20と整合させる。

### 6.3 複数ツリーの分割Import（SV-016）

通常Importでは独立した複数Linkツリーを意味検証エラーとする。利用者の承認後に限り、元XMLに対する分割検証を1要求・1プロセスで実施する。エンジン内で各独立ツリーを個別に意味検証し、ツリー別の結果を一括返却する。本体でXMLをツリーごとに分割・再解析しない。

各分割対象は同一SourceDocument内容に紐づくルートLinkのXMLノード参照で識別し、利用者にはルートLink名を表示する。名称重複自体は意味検証対象とし、識別に名称のみを使用しない。原文変更時は旧対象参照を無効化し、対象を再検出して再承認を取得する。

共通SourceDocumentの保持が成功し、各ツリーの意味検証およびcanonical変換が成功した場合のみ当該RobotDefinitionを登録する。対応付け等に問題が残る場合は6.1に従う。部分成功を許容するが、共通SourceDocument自体の保持失敗時は全ツリーの新規登録を行わない。未承認・拒否時はRobotDefinitionを生成せず、元XMLと診断をSourceDocumentに保持する。ツリー間Mimic参照は分割後の意味検証対象とする。共有情報・所属不明情報の扱いは資料22の保持・関連付け規則に従う。ノード参照の論理形式は6.6に従い、要求/応答の通信スキーマはDD-04で定義する。

### 6.4 共通・個別意味検証規則（DD-02）

#### 6.4.1 共通規則

個別要素・属性の扱いは共通規則に従う。該当する共通規則が存在しない場合には、個別の判定を確定する前に共通規則を検討・確定する（DD-02-15-C01）。

- 必須要素・属性の欠落、明示された仕様上不正な値、確定した多重度・一意性・排他条件の違反は意味検証エラーとする。任意項目の省略は仕様上の既定値があれば適用し、なければ未指定として保持する。仕様上有効だが推奨条件を満たさない場合は警告とする。明示された不正値を既定値に置換しない（DD-02-15-C01）。
- 参照の解決がモデルの構造・意味の成立条件であれば不成立はエラー、未解決でもモデルが成立する参照は警告とする。外部Assetの解決不能は別段階の警告。任意参照の省略と必須参照情報の欠落を区別する。未解決参照は名前等の参照情報・原文参照・未解決状態を保持し、仮の参照先を生成しない（C02）。
- 正式仕様を優先し、不明確な場合は標準実装urdfdomの意図された検証規則を参照する。提案XSDは補助資料であり、標準実装の下位関数の失敗を上位処理が見落とす挙動等を無条件に再現しない。既決定のMeridian固有制約を維持し、意図的な差異と根拠を記録する（C03）。
- 数学的に同一の意味を表す有効値の正規化は許容し、推奨正規化条件に反する場合は警告とする。意味を定義できない値はエラーとし、別の有効値への自動置換を禁止する。元の明示入力値と正規化後の値は区別し、原文・共通XML構造を変更しない（C04）。値由来は6.7、具体的演算・許容誤差はDD-03に従う。
- 構造化対象外・独自拡張および対象版で解釈しない情報は原文・共通XML構造に残す。形式固有の意味検証、canonical変換、Asset解決、Simulator固有検証の結果を混同しない。生成・登録条件は6.1・6.3に従う。

#### 6.4.2 個別規則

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
| Joint Limit | lower > upper、負のeffort・velocity、1.2の負のacceleration・deceleration・jerk、明示非有限値、数値変換不能、版・Joint type別必須条件違反 | lower = upper、velocityゼロ | lower < upperは正常。effortゼロは許容しActuatorの有無とは区別。版別既定値は6.4.3に従う |
| Geometry | 対応形状の寸法が負、非有限値、数値変換不能、必須属性欠落、1.2のBox・Sphere・Cylinder・Capsule寸法ゼロ、1.0のCapsule | 1.0・1.1の対応形状の寸法ゼロ、Mesh scaleのゼロ値 | Mesh scaleの負値は鏡像表現として許容。法線・頂点順序の扱いは別途設計 |
| Quaternion姿勢 | 1.1以降の明示ゼロQuaternion、非有限値、数値変換不能、rpy・quat_xyzwの同時指定 | 1.0のquat_xyzwは警告して解釈しない。推奨正規化条件は6.4.1に従う | 有効なQuaternionは意味を維持した正規化を許容。元の値を保持 |
| Material | 必須情報欠落、明示された不正な定義（RGBAの成分数・範囲違反等） | Visualの名前参照不成立 | 未解決参照を保持。仮定義を生成しない。外部Texture解決の警告は別段階 |
| 外部Asset参照 | 必須filename欠落・空文字 | 参照解決段階での参照先不存在、アクセス不能、package URI解決不能、未対応ファイル形式 | Asset解決・内容検証・Simulator固有検証は別段階。Asset追加・再解決でRobotDefinitionのIDを維持し、再Importを必須としない |

入力値の符号・大小関係は厳密判定とする。浮動小数点演算に起因する誤差のみに物理量・演算別の許容誤差を適用し、全項目共通の固定epsilonは使用しない。具体的な値、極小axis・Quaternionの判定、ノルム・慣性主値等の算出方法はDD-03で確定する。

#### 6.4.3 URDF版別仕様・対応範囲

初版はURDF 1.0・1.1・1.2を対象とする。version省略は1.0。未対応・不正な仕様バージョンは形式固有解析失敗とする。対応外機能のために宣言版を自動変更しない。1.0のquat_xyzw、1.0・1.1のacceleration/deceleration/jerk属性は警告・意味解釈対象外とし原文に保持する。1.0のCapsuleは形状解析失敗とする。

| 対象 | 保持・必須条件 | 省略・適用規則 |
| --- | --- | --- |
| robot | name、1個以上のlink。material・jointも構造化対象 | version省略は1.0。単一ツリー、承認済み分割は6.3 |
| link | name、任意inertial、複数visual・collision | 要素の有無を保持 |
| inertial | 存在時mass・inertia、mass@value、inertia@ixx/ixy/ixz/iyy/iyz/izz | originは恒等。必須値をゼロ補完しない |
| origin | xyz・rpyは各3成分、1.1以降quat_xyzwは4成分でrpyと排他 | 位置ゼロ・姿勢恒等。明示値・既定値を区別 |
| visual / collision | geometryと一種類の形状、任意name・origin、visualの任意material | originは恒等 |
| box / sphere / cylinder | size（3成分）/ radius / radius・length | 寸法既定値なし。ゼロ値は版別規則 |
| capsule | 1.1以降radius・length（円柱部分の長さ） | 寸法既定値なし |
| mesh | filename | scale=(1,1,1) |
| material | name、Global Materialは有効なcolorまたはtextureを必要とする。明示colorはrgba（4成分、各0〜1）、明示textureはfilename | Visual内のnameのみは参照。提案XSDだけにあるRGBA既定値は採用しない |
| joint | name・type・parent@link・child@link。revolute/continuous/prismatic/fixed/floating/planar | originは恒等 |
| axis | 適用対象のxyzは3成分。fixed/floatingは適用外 | 要素・xyz属性省略は(1,0,0)。明示ゼロはエラー |
| limit | revolute/prismaticで要素必須、他は任意 | 属性規則は下表。要素省略と属性省略を区別 |
| dynamics | damping・friction任意 | 各0。両属性省略も正常。要素省略と空要素を区別 |
| safety_controller | 存在時k_velocity必須 | soft_lower_limit・soft_upper_limit・k_positionは各0 |
| calibration | rising・falling任意 | 未指定を保持 |
| mimic | joint必須 | multiplier=1、offset=0。参照整合は6.4.2 |

limit要素が存在するときの属性規則（DD-02-04・04-2、12〜15）:

| 属性 | 1.0・1.1 | 1.2 |
| --- | --- | --- |
| lower / upper | 省略時は各0 | revolute/prismaticは必須。他は下限なし・上限なし |
| effort / velocity | 必須 | 省略時は制限なし |
| acceleration / jerk | 記載時警告・解釈対象外 | 省略時は制限なし |
| deceleration | 記載時警告・解釈対象外 | 省略時は適用後accelerationの値（acceleration省略なら制限なし） |

URDF 1.2の制限なしは専用型で表す（6.7）。適用外属性、未指定、明示非有限値と区別する。構造化対象に含めるのは上記のRobot Model範囲とし、transmission、sensor、calibration@reference_positionは初版で構造化せずSourceDocumentで保持する。独自拡張も保持する。これらをURDF全体の非標準と断定しない。

#### 6.4.4 標準実装との比較・差異

| 項目 | Meridianの規則・根拠 |
| --- | --- |
| Geometryゼロ | 1.2ではエラー、1.0・1.1では警告。DD-02-12の版別制約 |
| axis@xyz省略 | axis要素のみ存在しても(1,0,0)。既決定の省略規則（DD-02-15-1） |
| 空dynamics | damping/frictionを各0として正常（DD-02-15-2） |
| Material参照不成立 | 警告、未解決状態保持（DD-02-15-3）。明示定義自体の不備はC01〜C03 |
| ゼロQuaternion | 恒等姿勢を生成せずエラー（C04） |
| 対応版外の機能・下位失敗 | 6.4.3に従い、下位解析失敗と標準実装の文書全体結果を区別（DD-02-13・C03） |

参照: [urdfdom README](https://github.com/ros/urdfdom/blob/rolling/README.md)、[パーサー](https://github.com/ros/urdfdom/tree/rolling/urdf_parser/src)、[提案XSD](https://github.com/ros/urdfdom/blob/rolling/xsd/urdf.xsd)、[pose.hpp](https://github.com/ros/urdfdom_headers/blob/rolling/include/urdf_model/pose.hpp)、[ROS Wiki linkミラー](https://mirrors.osuosl.org/pub/ros/ros_wiki_mirror/urdf%282f%29XML%282f%29link.html)、[jointミラー](https://rsync.osuosl.org/pub/ros/ros_wiki_mirror/urdf%282f%29XML%282f%29joint.html)。参照blobおよび静的照合の詳細はWorklog DD-02-12〜15・C01〜C04に記録済み。Wiki本体最新revisionとの一致、参照版の正式固定および標準実装との実動作比較は未確認とする。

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

UTF-8へ統一し、XML宣言のencoding属性を整合させる。変換前バイト列は保持しない。原文位置の基準は変換後のUTF-8 XML原文である。文字変換とXML解析は分離する。encoding_rsを直接使用する方式を第一候補とし、宣言された文字コードとWHATWGのラベル解釈が一致しない場合に暗黙置換を行わない。ラベル対応表・判定手順・追加形式および正式採用は後続設計・検証で確定する（DD-02-05-2）。

#### 6.6.1 共通XML構造の論理型（DD-02-01〜03・08）

以下はライブラリ非依存の論理データ構造であり、正式なRust型・JSON field名、整数幅・通信表現を指定するものではない。

| 論理型 | 保持情報・制約 |
| --- | --- |
| CommonXmlDocument | 文書内番号で独立管理するノード集合、論理ルートDocument、参照順序。UTF-8原文は一つ |
| XmlNodeRef | SourceDocument識別子、原文リビジョン、文書内ノード番号の組合せ |
| SourceRange | 変換済みUTF-8原文上の開始を含み終了を含まないバイトオフセット範囲 |
| XmlName | local name、元のprefix、名前空間解決状態 |
| XmlValue | Resolved（解決済み文字列）またはUnresolved（解決済み文字列と未解決実体参照の順序付き断片列） |
| NamespaceState | None（名前空間なし）、Resolved（URI）、Unresolved（DTD依存で未解決） |

ノードは文書内番号・ノード全体のSourceRange・種類別情報を持ち、親子・所有関係および順序をノード参照で表現する。

| ノード種類 | 種類別の論理情報 |
| --- | --- |
| Document | 論理ルート、文書直下の順序付きノード参照 |
| Declaration | XML宣言の情報 |
| DocumentType | DOCTYPE宣言の情報（展開・外部取得は行わない） |
| Element | XmlName、属性・名前空間宣言の参照、順序付き内容参照 |
| Attribute | XmlName、XmlValue、所有要素との対応 |
| NamespaceDeclaration | 元の宣言prefix、URIの値・解決状態、所有要素との対応 |
| Text | XmlValue（意味を持つ空白を含む） |
| CDATA | 内容文字列 |
| Comment | 内容文字列 |
| ProcessingInstruction | target・内容 |

- Documentを0とし、要素の開始位置、属性・名前空間宣言を含めて全種類共通の原文出現順連番を決定的に付与する。解析ライブラリによるイベント分割に採番を依存させない。論理上連続する同種のTextをイベント数で別ノード扱いしない。CDATA・コメント等の種類の境界は保持する。細かな文字データの境界条件はfixtureで確認する。
- 属性・名前空間宣言を要素と独立したノードとして参照し、原文範囲とノード番号を混同しない。部分範囲の常時保持は要求せず、詳細な診断位置は別途指定可能とする。元XMLの未知要素・空白・引用符等は原文参照で保持し、原文スライスをノード単位で重複保存しない。
- 文書内参照が同じ文書・原文リビジョンに属し、番号が一意で参照先が存在し、論理ツリーと所有関係・順序が整合することを確認する。範囲は原文上に収まるものとする。原文変更時は旧参照・構造・範囲を無効化し、再解析する。既存RobotDefinitionとの再対応付けはDD-05で扱う。
- 分割対象・診断・Source Mappingは共通ノード参照を利用する。同一原文・同一採番規則で分割検証の独立プロセス間照合を成立させる。SourceDocument登録前の要求・応答との識別子の対応、採番規則の互換性照合、通信フィールドの具体型はDD-04・DD-05で定義する。

#### 6.6.2 名前空間・DTD依存（DD-02-02・06〜07）

名前空間はXML解析時に解決し、後続処理で反復解決しない。名前比較は解決済みURIとlocal nameを用い、元のprefix・宣言を保持する。名前空間なしとURI未解決を区別する。未宣言prefixによる名前空間エラーをDTD依存の未解決状態と混同しない。

- DOCTYPE宣言のみでImportを拒否せず、保持・警告して検証を継続する。DTD内部・外部実体の展開・外部DTD取得は行わない。
- 定義済み実体・数値文字参照は解決する。XML本文全体のText・Attribute値（未知拡張を含む）にDTD依存の未解決実体参照が存在すればImportを拒否する。CDATA・Comment中の実体参照形式の文字列は通常の内容文字列として保持する。
- 名前空間宣言がDTD依存で未解決であれば、影響を受ける名前空間をUnresolvedとして表し、解決可能な情報は維持する。未解決の値は通常の解決済み値と混同しない。
- 原文上の完全なXML構造取得と実体展開後の意味的完全性を分離する。DTD依存拒否時でもUTF-8原文と未解決参照を含む完全な原文上の構造を取得できた場合はSourceDocumentとして保持し原文修正・再検証可能とする。RobotDefinitionは生成しない。構文エラー等で原文上の構造を完全に取得できなければSourceDocumentは保持しない。
- 外部DTDを取得しないため、DTD由来の属性既定値等への暗黙依存を完全に検出できるとは保証しない。URDF本文・URDF仕様を基準に検証する。

XML解析ライブラリの第一候補はquick-xmlとし、イベント・名前空間解決・バイト位置・DOCTYPE/実体参照の識別を利用して共通XML構造へ変換する。指定範囲保持・名前空間解決・未解決実体・構文エラー検出・決定的採番との適合は正式採用前に検証する。参照: [XML](https://www.w3.org/TR/xml/#proc-types)、[XML Namespaces](https://www.w3.org/TR/REC-xml-names/)、[quick-xml Event](https://docs.rs/quick-xml/latest/quick_xml/events/enum.Event.html)、[NsReader](https://docs.rs/quick-xml/latest/quick_xml/reader/struct.NsReader.html)、[encoding_rs](https://docs.rs/encoding_rs/latest/encoding_rs/struct.Encoding.html)、[WHATWG Encoding](https://encoding.spec.whatwg.org/)、[urdfdom](https://github.com/ros/urdfdom)。採用ライブラリ・参照版の固定、具体的な実装・正式スキーマ、実動作比較は未完了。

### 6.7 検証エンジンとアプリケーションのデータ境界

共通化するのは検証要求、検証結果、共通XML構造、構造化診断・原文位置、適用検証条件、バージョン情報である。検証済みモデルは形式固有の型とし、中立モデルへの変換は本体側の形式別アダプターが担当する。

#### 共通インターフェースの論理型（DD-01）

型名・項目名は概念表現であり、Rust API・JSON schemaの正式名称ではない。

| 論理型 | 主な保持情報 |
| --- | --- |
| `ValidationRequest` | 対象形式、入力データ（XMLバイト列）、検証方式、検証条件、分割検証時の対象参照 |
| `ValidationResponse` | 処理結果別のデータ、実際の検証条件、診断、対応するバージョン情報 |
| `Diagnostic` | 領域別診断コード、重要度、メッセージ、対象・原文位置（特定可能な場合） |

要求はImport・再検証・Exportという本体の操作目的ではなく通常検証または分割検証を指定する。原文修正後の再検証も同じ検証方式を使用し、Export出力のURDF検証は通常検証とする。エンジンは登録・保存・操作可否を判定しない。

応答は単一の任意項目集合ではなく、取得可能なデータを処理結果別の型として表現する。

| 処理結果 | UTF-8原文 | 完全な共通XML構造 | 検証済み形式固有モデル |
| --- | --- | --- | --- |
| 文字変換失敗 | なし | なし | なし |
| XML構文解析失敗 | あり | なし | なし |
| DTD依存拒否 | 変換成功時あり | 完全に取得できた場合のみあり | なし |
| 意味検証失敗 | あり | あり | なし |
| 意味検証成功（警告のみを含む） | あり | あり | あり |
| 分割検証（全成功・部分成功・全失敗） | 共通で保持 | 共通で保持 | 成功ツリーのみ |

XML構文解析成功後の未対応・不正URDF仕様版等の形式固有解析失敗でも、検証済み形式固有モデルを返さない。完全な共通XML構造が取得できた場合のSourceDocument保持条件は資料22第4章に従う。形式固有解析失敗の具体的な応答分類・型はDD-04で定義する。

診断は各結果に含め、分割検証では共通診断とツリー別診断・結果を区別する。通常検証で複数ツリーを検出した場合の分割対象識別は6.3に従う。DTD依存拒否は不完全な共通XML構造を正常な解析結果として返さない。原文上の完全な構造であっても未解決値・名前空間を含み得る（6.6）。応答に原文を含むこととSourceDocument登録可否は別である。エンジン実行異常は上記モデル検証結果と区別する。原文位置・ノードの論理型は6.6、JSONスキーマ・互換性判定詳細・異常処理はDD-04で扱う。

#### 6.7.1 検証済み形式固有モデルの論理型（DD-02-04・09〜15）

URDFの仕様バージョンに応じた既定値の決定・適用は検証エンジンの責務とする。XML原文・共通XML構造には既定値を挿入せず、数値変換・既定値適用済みの検証済みURDFモデルと既定値情報を返却する。形式固有モデルと原文の対応情報を本体でSource Mappingに使用できるようにする。本体でXMLの再解析・URDF固有の既定値計算・意味検証を重複実装しない。

URDF 形式固有モデルはcanonicalへの変換可否にかかわらず6.4.3の対応対象情報を構造化する。論理上の構成を以下とする（名前は概念名）。

| 論理型 | 主な情報 |
| --- | --- |
| UrdfModel | robot名、適用URDF版とその由来、Material定義、Link、Joint、原文との対応 |
| UrdfLink | 名前、任意Inertial、順序付きVisual・Collision |
| UrdfInertial | Origin、Mass、6慣性成分 |
| UrdfVisual / UrdfCollision | 任意名、Origin、Geometry、VisualのMaterial情報 |
| UrdfGeometry | Box / Sphere / Cylinder / Capsule / Meshの区別、形状別属性 |
| UrdfMaterial | name、color / textureの明示定義または名前参照、参照解決状態 |
| UrdfJoint | 名前、種類、parent / child参照、Origin、axis、limit、dynamics、safety_controller、calibration、mimic |
| UrdfOrigin | 位置3成分、姿勢の由来（RPY / Quaternion / 既定値）、適用後の姿勢 |

値を単一の数値に潰さず、値とその由来を対応付ける。

| 状態 | 論理情報 |
| --- | --- |
| 明示指定 | 解析済み入力値と原文ノード参照 |
| 仕様既定値 | 適用値と既定値適用情報（適用版・項目・規則、他項目から導出する場合はその関係） |
| 未指定 | 既定値のない任意情報が存在しないこと |
| 適用外 | 版・Joint type等により適用しないこと。明示された原文は保持 |
| 正規化 | 正規化前の有効入力値、適用後の値、正規化との対応。明示・既定値由来や原文参照を失わない |

例えば有限制限値と制限なし（概念型LimitValue::Finite / Unbounded）を明示的に区別する。JSONに浮動小数点無限大を直接格納しない。明示的非有限入力はエラーであり、未指定、制限なし、適用外と混同しない。decelerationの既定値がacceleration由来である場合も由来情報を保持する。元XMLが空要素、属性省略、要素省略のいずれであるかは共通XML構造と参照で区別する。

有効なaxisの正規化は既決定どおりcanonical変換時に行い、Quaternionも元の入力値と意味を維持した適用後の姿勢を区別する。検証エンジンは形式固有の入力検証・数値変換・既定値適用を担当し、本体のadapterは検証済み値から中立表現（単位Quaternion等）への変換を担当する。数学的同値変換のための適用後の値を返す場合も入力値を失わない。具体的な正規化演算、許容誤差と安定性はDD-03、型・通信フィールドはDD-04、再Importと永続化はDD-05、Export比較はDD-06で具体化する。

形式固有モデルスキーマはMajor（非互換）・Minor（後方互換）で管理し、本体の対応バージョン範囲外は拒否する。値の意味・変換結果を変える非互換変更を互換な項目追加とみなさない。6.8の通信プロトコルとは独立に管理する。具体的な対応範囲取得・互換性判定はDD-04とする。

今回の実装対象はURDFのみ。将来MJCF等を追加する境界は維持するが、MJCF固有モデル型・変換アダプターの先行実装は行わない。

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
- 管理層のcrate配置、永続化schema、SourceDocumentとRobotDefinitionの逆方向の多重度、再Import更新規則、検証ステータス表現、操作別判定条件・検証結果の無効化範囲
- 個別URDF意味検証の具体的な許容誤差・判定方式、領域別診断コードの具体一覧・フィールド型、検証プロファイル設定値・保存形式
- XML解析・文字変換ライブラリの正式採用・版固定、エンコーディング判定とラベル対応詳細、DTD依存・共通XML構造・決定的採番の実動作検証、標準実装との比較・参照版固定。ノード型・原文範囲・未解決値の論理規則は6.6に定義済み
- 6.4・6.7の版別規則・形式固有論理型を基にした詳細フィールド・通信スキーマ・互換性判定（DD-04）、登録前文書識別子と分割対象参照の通信表現、永続化・再対応付け（DD-05）、Export比較（DD-06）。数値判定と正規化演算の具体化はDD-03
- エンジンManifest・配置・ハッシュ集約・実行前照合後の変更対策、プロセス実行・異常処理・資源制限の詳細と性能検証

これらは実装前に必要な範囲で決める。Meridian Console / URDF Kitchenの内部実装へ直接依存する設計にはしない。

## 10. 初期技術選定（実装候補）

- XML解析: `quick-xml` を第一候補とする。文字変換: `encoding_rs` を直接利用する方式を第一候補とする。6.6の共通XML構造・DTD依存判定・原文参照との適合を検証して正式採用する。
- URDF Parser: `urdf-rs` 0.10系を第一候補とする。Link / Joint中心のparserであるため、未知要素・拡張属性の検出が十分かをfixtureで確認する。parserが未知要素を読み捨てる場合、検証エンジン内で共通XML構造を取得する解析層を併用する。silent discardは認めない。
- 数学: `nalgebra` を第一候補とする。Vector3、UnitQuaternion、Isometry3、Matrix3等を内部計算に使用する。ただしdomain Public APIとcanonical JSONへライブラリ固有serialization形式を無条件に露出させない。
- Domain ID: `uuid` 1系のUUID v4を新規entity生成の第一候補とする。再Importで既存entityとの対応を必要とする場合は名前だけの自動上書きではなく、source identityと既存domain IDの照合手順を別途定義する。
- Persistence: `serde` / `serde_json` を初期候補とし、versioned DTOをdomainと分離する。初期JSON field名とmigration責務はschema確定時に決定する。
- Crate分離: 初期は `robot-model` と `robot-model-import` を独立crate候補とし、persistenceとcoordinate adapterの別crate化は実装規模を見て判断する。検証エンジンは独立実行可能コンポーネントとし、その内部crate・本体との通信型の配置は詳細設計で決定する。

`nalgebra` 0.35.0の公表MSRVはRust 1.89.0。実装環境のtoolchainが満たすか確認する。依存versionはCargo.lock等で検証時に固定する。

この選定は6章の責務境界・共通XML構造・文字変換/解析要件および更新後の資料20のテストケースを満たすことを条件とする。特にRM-011のunsupported diagnosticsとRM-024のURDF frame意味の保持、RM-120の文字変換・共通XML構造、RM-121〜130の版別規則・値由来・対応範囲、RM-132の標準実装比較を選定・適合確認のgateとする。ライセンス、依存関係、Rust toolchain適合は実装時に最終確認する。


## 11. 未対応データの非破壊保持とExport復元

SansaVRMと同様に、Import時に未対応情報を捨てず、canonical保存・再読込・既知項目の編集後も保持し、同一形式へのExportで復元できることを基本要件とする。診断だけ出して破棄する方式は不可。

### 11.1 モデルと形式固有情報の分離

- Known Data: robot-modelが解釈するLink、Joint、Frame、Inertial等。
- Preserved Data: 形式固有解釈で未対応の要素・属性・拡張情報、および形式固有モデルでは解釈済みだがcanonicalに変換されない情報。source formatとformat version（判別可能な場合）、SourceDocumentのUTF-8原文範囲および共通XML構造の参照、順序・配置情報を保持し、ノードごとの原文複製は行わない。
- Source Mapping: source要素の安定した参照先とdomain IDの対応を保持する。Link / Jointの表示名変更だけで紐付けを失わない。
- SourceDocumentはRobotDefinitionから独立して保持する。意味検証エラー時もUTF-8原文・共通XML構造と診断結果を保持し、domain IDとの対応が未確定でも保存できる。検証条件・適用バージョン・配布物ハッシュ等の検証履歴を保持する。
- 永続化ではRobotDefinition、SourceDocument、Preserved Data、Source Mapping、関連付け、検証結果・検証条件を保持する。元ファイル、元プロファイルの現在の設定値や存在を復元の前提としない。

形式固有のXML構造をrobot-modelの物理domain属性へ無理に変換しない。URDF、将来のMJCF等の保持・復元規則は各format adapterが担当する。

### 11.2 Export規則

通常のモデルExportは対象操作に必要な検証条件を満たす単一RobotDefinitionを前提とする。表示用の検証ステータスのみで可否を判定せず、非破壊Exportに必要な情報の完全性・復元可否および再検証結果を確認する。URDF Exportは単一ツリーのURDFを生成し、分割元の複数ツリーを再構築しない。共有情報と所属不明情報は資料22の規則に従う。複数ロボットのマージは別ツールの責務とし、初版の通常Export対象外とする。SourceDocumentのみの保持・編集とは区別する。

1. 既知項目は現在のcanonical modelから出力する。
2. 未対応項目はSource Mappingに従って元の位置・順序・所有要素へ復元する。
3. Link / Jointの名称変更後もdomain IDに紐付いた未対応項目を復元する。未対応断片内部の文字列参照を自動的に書き換えられるとは限らないため、参照の曖昧さは診断する。
4. 削除された所有要素、構造変更による配置先不明、名前衝突等はConflict / Unresolvedとして扱い、黙って破棄・別要素へ移動しない。
5. 完全復元できない場合、通常の完全Export成功とは報告せず、Conflictの場合は完全Exportを拒否する。lossy Exportは明示的な利用者判断を必要とする別操作として扱い、失われる内容を列挙する。

通常ExportはUTF-8とする。保証するのは未対応情報の意味と構造の保持であり、変換前バイト列や既知項目編集後のXML全体のbyte一致ではない。コメント、CDATA、名前空間等の構造と原文範囲は6.6に従って保持する。Export時の具体的な表記復元規則は資料22および詳細設計で定める。

### 11.3 Parser選定への影響

`urdf-rs` は既知URDF構造の解釈候補として維持するが、それだけでlossless preservationを保証しない。エンジン内で原文XMLの構造・未対応要素・属性を把握できるXMLイベント解析層（第一候補: `quick-xml`）を利用する。解析結果の要素対応、共通XML構造への変換、変更箇所への復元を検証する。

エンジンは未対応情報の診断と共通XML構造・原文位置を返し、本体側ImporterはPreserved Dataとして保持する。形式固有の未対応情報を単なるWarningに置き換えない。

### 11.4 追加検証

テスト仕様20のRM-011およびRM-025〜032で検出・保持・再Export、canonical round-trip、既知属性編集、名称変更、要素削除、参照衝突、異形式Export時の扱いを検証する。完全な非破壊Importの成立条件と同形式の明示的lossy ExportはRM-105・106で検証する。DD-01の追加条件・共通型はRM-107〜RM-113および関連既存ケースで検証する。DD-02の共通XML型・参照整合・DTD依存・版別規則・形式固有モデルと非破壊保持はRM-114〜133および関連既存ケースで検証する（資料22第8章も参照）。異形式Exporterの導入時期は初版の対象外とする。

---

[目次](../目次.md) > 検討資料 > robot-model 実装前型・変換境界設計
