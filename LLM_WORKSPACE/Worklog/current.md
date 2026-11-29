# Worklog

更新日: 2026-11-29 (JST)
対象ブランチ: develop

## 現在工程
URDF意味検証・非破壊Import/Exportの設計更新。資料20・21・22の確定済み方針反映完了。個別意味検証規則・実装前詳細設計の確定待ち。

## 決定事項
- 初版のため既存API・データ構造との互換性維持を制約としない。
- XML構文エラーは通常Import失敗とする。
- URDF意味検証エラー時はSource Documentと診断結果を保持し、RobotDefinitionを生成しない。シミュレーション不可とする。
- 警告のみの場合はRobotDefinitionを生成できる。
- Source Document修正後に構文・意味検証を再実行し、意味検証エラーが解消した場合にRobotDefinitionを生成する。
- URDF意味検証とSimulator固有検証を分離する。
- URDF編集方法は現段階では限定しない。

- SourceDocumentとRobotDefinitionは独立して保持し、管理層で関連付ける（A案、2026-11-25合意）。Source Mappingとdomain IDの対応は意味検証成功後のRobotDefinition生成時に確立する。

- URDFの独立した複数Linkツリー（SV-016）は意味検証エラーとする（A案、2026-11-26条件付き合意）。標準URDF 1.0〜1.2に動的な分離・合体を記述する標準機構はなく、単一ルートのツリーを前提とする。分離・合体型ロボットの上位管理方式は別途検討し、中立モデルへの制約としては確定しない。
- 根拠: https://github.com/ros/urdfdom および https://github.com/ros2/ros2_documentation/blob/rolling/source/Capabilities/Simulation/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.rst

- SV-016の追加決定（2026-11-26、A案）：通常Importでは複数ツリーを意味検証エラーとするが、利用者承認後の分割Importを初版で提供する。各独立ツリーを個別検証し、正常なもののみRobotDefinitionを生成する（部分成功許容）。拒否時はSourceDocumentのみ保持する。元XMLは変更しない。ツリー間Mimic参照は分割後の検証対象とし、所属不明の拡張情報は勝手に割り当てず保持・診断する。
- 一つのSourceDocumentから複数RobotDefinitionへの関連付けを許容する。分割後のExportでは対象Robotの参照Material・所属する未知情報を出力し、他Robotの情報を除外する。所属先不明の未知情報は元SourceDocumentに保持・診断し、自動割当・複製しない（利用者合意済み）。
- 通常URDF Exportは単一RobotDefinitionから単一ツリーのURDFを生成する。分割Import元の複数ツリーを通常Exportで再構築しない。複数ロボット定義のマージは別ツールとして扱い、初版の通常Exportの責務に含めない（2026-11-26利用者方針）。マージツールの詳細・提供時期は未確定。

- 物理パラメータ意味検証はA案（2026-11-27合意）。必須属性欠落、数値変換不能、非有限値、負の質量、負の慣性主値、慣性主値の三角不等式違反はエラー。質量ゼロ、慣性テンソルの特異性は警告。Inertial省略は許容。Simulator固有の最小質量制限はURDF意味検証対象外。数値許容誤差と詳細テストは未確定。資料20・21への反映待ち。

- Joint axis検証はA案（2026-11-27合意）。単位ベクトルは正常、非単位ベクトルは警告しcanonical変換時に正規化する。ゼロベクトル、非有限値、数値変換不能は意味検証エラー。axis省略時はURDF既定値を適用する。元XMLは変更しない。数値許容誤差・極小ベクトル判定閾値は未確定。資料20・21への反映待ち。

- Joint Limit境界値はA案（2026-11-27合意）。lower > upper、負のeffort・velocity、非有限値、URDF version・Joint typeに応じた必須属性欠落はエラー。lower = upper、velocityゼロは警告。effortゼロは許容し、Actuatorの有無とは区別する。lower < upperは正常。数値許容誤差は未確定。資料20・21への反映待ち。

- Geometry物理寸法はA案（2026-11-27合意）。Box辺長、Sphere半径、Cylinder半径・長さの負値はエラー、ゼロ値は警告。Mesh scaleの負値は鏡像表現として許容し、ゼロ値は警告。非有限値、数値変換不能、必須属性欠落はエラー。法線・頂点順序の処理は別途考慮し、Simulator固有の形状制限はSimulator検証で扱う。資料20・21への反映待ち。

- 外部Asset参照検証はA案（2026-11-28合意）。必須filename欠落・空文字は意味検証エラー。参照先不存在、アクセス不能、package URI解決不能、未対応ファイル形式は警告として扱う。URDF意味検証、Asset参照解決、Asset内容検証、Simulator固有検証を分離する。Asset追加・再解決時はRobotDefinitionのIDを維持し、Import再実行を必須としない。再解決API詳細は未確定。資料20・21への反映待ち。

- 数値検証の許容誤差はA案（2026-11-28合意）。入力値の符号・大小関係は厳密判定し、浮動小数点演算に起因する誤差にのみ物理量・演算別の許容誤差を適用する。全項目共通の固定epsilonは使用しない。具体的な許容誤差・極小axisの扱いは未確定。資料20・21への反映待ち。

- 許容誤差管理はD案（A+B、2026-11-29合意）。変更不可の標準プロファイルをデフォルトとし、標準を基に作成する利用者定義プロファイルを明示選択可能とする。両者をバージョン管理し、Import単位で選択可能とする。利用者変更範囲は演算の許容誤差のみとし、意味検証規則・エラー警告分類は変更不可。検証結果には検証規則バージョン、プロファイルID・リビジョン、実際の適用設定値を保持する。設定上下限、保存場所、再検証時の選択規則は未確定。資料20・21への反映待ち。

## 最新正本・更新対象
- [資料20](../../docs/ja-JP/09_検討資料/20_robot-model_初期Vertical_Slice_テスト仕様.md)
- [資料21](../../docs/ja-JP/09_検討資料/21_robot-model_実装前型・変換境界設計.md)
- [資料22](../../docs/ja-JP/09_検討資料/22_robot-model_非破壊Import_Export_詳細設計.md)

## 実施状況・保留事項
- 分割Import・部分成功・単独Export・共通情報の方針を資料21（77c16213185fe761f4cf87a5bc6b045370d73501）、資料22（f595a6561a571dfb0a8a29555a1d0dc549b308f0）、資料20（176dd0449c44f9166b83cf28a9fff18f6b8ffa04）へ反映。全件再取得一致PASS。RM-045〜051追加、全51番号重複なし。
- 上記方針は利用者合意済み。資料21への反映完了（commit 46d8b189b8eb54f4997904e5076d35f97e9bdfae、再取得一致確認PASS）。資料22への反映完了（commit 48c279b29dcd8dc897b18ab089c343e2839ed610、再取得一致確認PASS）。資料20への反映完了（commit d28f31c7b52e485467709453074f8f06bba5ed07、再取得一致確認PASS、RM-001〜044の44番号重複なし）。
- Robot Catalog・Project Panel連携の作業は保留。
- 今回の意味検証変更に関する実装・テスト実行は未実施。
- 過去の作業記録全体の復元は未実施。本ファイルは今回の合意事項を起点とする。

## 最新正本との照合結果
- 資料20 RM-012をXML構文エラーに限定し、RM-006・007はcanonical構造検証として維持。RM-033〜044を追加し、意味検証・複数診断・循環・mimic・Simulator分離・未知情報保持・再検証・独立永続化・警告・直接作成・Export再検証を定義。
- 資料21 第6章はXML構文解析と意味検証の分離、SourceDocument保持、Simulator検証分離へ更新済み。管理層の具体的crate配置、診断コード体系は未確定。
- 資料22 第2・3章はSourceDocumentの独立保持と管理層の関連付けに更新済み。一つのSourceDocumentから複数RobotDefinitionへの関連付けを許容する方針は確定、資料への反映完了、具体的schemaと逆方向の多重度は未確定。
- 資料22 第4章は意味検証をcanonical変換前に行い、未生成状態から再検証する手順に更新済み。既存RobotDefinitionの再Import更新規則は保留。
- 資料22 第5章は正常なRobotDefinitionを通常モデルExportの前提とし、出力の再解析・意味検証・復元確認後に完全Export成功とするよう更新済み。

## 次工程
- 個別URDF意味検証規則と診断の詳細を確定し、資料21および資料20の詳細ケースに反映する。
- 管理層の配置、永続化schema、関連付けの多重度、既存RobotDefinitionへの再Import規則など実装前未確定事項を整理する。
- 設計・テスト仕様の確定後にテスト作成、実装へ進む。
- 工程進捗、決定事項、検証結果に応じて本Worklogを更新する。
