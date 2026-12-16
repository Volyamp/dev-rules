# dev-rules

AI と一緒にプロダクトを作るときの、共通のルールと手順です。
現在の版：VERSION ファイルを見よ。

## 読む順番（AI が作業するとき）
1. 各プロダクトの CLAUDE.md：作業前の確認（版の確認）と、基本の決まりの要点。版が一致しても、次の2を読む。
2. 全作業：common-rules.md（枝の名前、別チャットの条件、止まるところ、安全）。
3. 作業に応じて：rules/ の各ファイル、dynamic-test.md、adr-template.md。どれを読むかは claude-md-block.md の「読む先の表」にある。

人間が使うもの：
- prompts.md：チャットに貼る依頼文（P0〜P13）と早見表
- setup.md：新しいプロダクトの準備と、GitHub の設定チェックリスト

## どのファイルが正本か
同じ内容を複数の場所に書かないために、正本を決めています。ほかの場所には「○○を見よ」とだけ書きます。

| 内容 | 正本 |
|---|---|
| 版（VERSION の1行） | VERSION |
| 作業前の確認、読む先の表、基本の決まりの要点（CLAUDE.md に写す） | claude-md-block.md |
| 枝の名前、別チャットの条件、止まるところ、安全 | common-rules.md |
| 要件定義・設計の確定・ADR | rules/design.md |
| 細部（SPEC）の書き方 | rules/design.md §5、spec-template.md |
| 実装・README | rules/impl.md |
| テスト作成・取り込み・失敗時の切り分け | rules/test.md |
| 静的レビュー | rules/review.md |
| 保守運用・新機能の追加 | rules/maintain.md |
| 文書の整理 | rules/docs-cleanup.md |
| 動的テストの手順 | dynamic-test.md |
| ADR の書き方 | adr-template.md |
| チャットに貼る依頼文（テスト作成の【前提】を含む） | prompts.md |
| 準備と設定（人間の作業） | setup.md |
| プロダクトの CLAUDE.md を版に合わせる | rules/sync-product.md |
| 用語と呼び方 | common-rules.md §0 |
| 人間（依頼者）の立場と、AI の話し方 | common-rules.md §9 |
| dev-rules 自身の要件（プロダクトの要件とは別） | docs/REQUIREMENTS.md |

節番号について：common-rules.md は §1 から連番にした。rules/*.md の § 番号は、依頼文や他の文書から参照されているため変えず、ファイルごとに欠番がある（例：review.md は §7 から）。

## 版の運用
- 版の正本は VERSION（1行）。ルールを直したら、下の変更履歴に1行書く。VERSION を上げるのは、claude-md-block.md を変えて各プロダクトの CLAUDE.md を直す必要があるときだけ。版が上がると、その時点で版が古いプロダクトは作業を始めず人間に知らせるため、写しを変えないルールの変更で上げてはいけない。各文書に「版：」の行は置かない（重複させると直し忘れるため）。ただし claude-md-block.md の「v15」は、各 CLAUDE.md と照合するための例外で、版を上げるときに同じ変更で書き換える。
- 同じ変更で、claude-md-block.md と product-template の CLAUDE.md（その写し）をそろえる。片方だけ直さない。
- この repo（dev-rules）自身には CLAUDE.md がない。dev-rules 自身を対象にする作業では、作業前の確認の代わりに VERSION を読み、読んだ文字列を報告に書く。
- 各プロダクトの CLAUDE.md の「準拠する dev-rules の版」は、VERSION と同じ値にする。違うとき、AI は作業を始めず人間に知らせる（勝手に合わせない）。古い版のプロダクトは、人間が雛形の CLAUDE.md に差し替える。
- 依頼文（prompts.md）は、どのプロダクトでも「CLAUDE.md の作業前の確認に従う」の一文で始める。

## 変更履歴
- v15 追記（2026-12-16）：Issue #39 に対応。人間の立場（依頼者であり、エンジニアとは限らない）と、AI の話し方を common-rules §9 に追加し、P1a・P1b に一文を入れた。Issue #37 に対応。dev-rules 自身の要件を docs/REQUIREMENTS.md に（提案・要確認）で書いた。claude-md-block.md と CLAUDE.md の写しは変えていないため、版は上げていない。
- v15 追記（2026-12-16）：新しいプロダクトの始め方を、相談と要件定義に分けた。P1 を P1a（相談。記録しない。製品のリポジトリはまだ作らない）と P1b（要件定義。構想が固まったあと）にした（prompts.md）。製品のリポジトリは、P1a のあとに作る（setup.md §1）。claude-md-block.md と CLAUDE.md の写しは変えていないため、版は上げていない。
- v15（2026-11-19）：VERSION を上げる基準を、claude-md-block.md（各プロダクトの CLAUDE.md の写し）を変えるときだけに改めた（README「版の運用」、impl.md §5、claude-md-block.md の基本の決まり。写しを変えないのに上げると、版の不一致で作業が止まるだけになるため）。この基準で、claude-md-block.md の基本の決まりを1行直したため、v15 とした。L-2〜L-9 も、版を上げずに対応した（ADR の状態の表記、README の正本表、動的テストの新規テストの扱い、「版」の語、伏せ方の参照、setup の守りの説明、P7 修正版のコミットメッセージ、dev-rules 自身の CLAUDE.md の扱い）。
- v15 追記（2026-11-19）：静的レビュー（2回目、20261119-all-static-2.md）の N-1 に対応。P7 の依頼文3つに、dev-rules 自身を対象にするときは VERSION を読む旨を足した（prompts.md）。claude-md-block.md の写しは変えていないため、版は上げていない。
- v14（2026-11-19）：静的レビュー（20261119-all-static.md）の M-1・M-2 に対応。sync-product の手順に、組み直す前の見出しの確認と、製品固有の節の比較を追加（M-1）。版が一致したとき common-rules.md を毎回読むと統一した（claude-md-block.md「作業前の確認」2、README の読む順番。M-2）。README の例外の版の表記（「v12」）を直した（L-1）。プロダクトの CLAUDE.md は、版の不一致を人間が sync-product で合わせる。M-3 として、動的テストの報告の保存先を対象の枝に統一した（common-rules §3 に合わせ、dynamic-test.md と prompts P8・P9）。M-4 として、P7 修正版に、規則を直したときの VERSION の確認を追加した。M-3・M-4 は CLAUDE.md の写しを変えないため、版は上げていない。
- v13（2026-11-13）：push 後のフック判定（Stop フック）で誤警告が出ることへの対応。push した枝の追跡参照を作ってから確かめる手順を追加（common-rules.md §3、claude-md-block.md）。単一ブランチの clone では、この参照がないと push 済みのコミットが未 push と判定される。プロダクトの CLAUDE.md を版に合わせる手順を rules/sync-product.md に追加（人間が更新を指示したときだけ従う）。正本の版の表記の誤り（「v12」が残っていたこと）を直した。
- v12（2026-10-28）：#30 に対応。版の確認で VERSION を WebFetch で読んでいたため、要約で「v11」を「v10」と読み違えることがあった。作業前の確認を、要約を通さない読み方（cat / curl）に変え、読んだ文字列をそのまま比べると決めた（claude-md-block.md「作業前の確認」）。
- v11（2026-10-27）：#27・#28 に対応。仕様を、要件（依頼者の指示）、骨格（承認制）、大きな決定（ADR）、細部（docs/SPEC.md、案）に分けた。ARCHITECTURE は 1（要件）・3（骨格）・4（進捗）だけにし、細部は SPEC.md に移す。骨格を変えるときは承認を取り、ADR に残す。テストの根拠に SPEC.md を加え、SPEC を変えたらテストも同じコミットで直す。README の「ARCHITECTUREとの差分」は「要件・骨格との差分」に改めた。spec-template.md を追加。
- v10（2026-10-24）：静的レビュー（全体）の指摘を反映（docs/reviews/20261024-all-static.md）。破壊的操作の一覧を common-rules §8 に一本化し、§1 と claude-md-block はそこを指す（指示があれば、確認して実行できる）。秘密情報がすでに push された場合の手順を追加。P0 の参照先（未解決の問題、次にやること）、P4 の枝（impl/）、P6 の ci.yml の許可範囲を直した。レビューの形式に対象の SHA と対応状況を追加。同じ日・同じ対象の報告書は上書きしない。「テストあり」の定義は claude-md-block に一本化。個人情報の範囲を個人名・ユーザー名まで含めて揃えた。v6 の表の場所は rules/docs-cleanup.md（task-guide ではない）。重複していた task-guide.md を削除し、common-rules の節番号を連番にした（変更履歴の旧い番号は当時のまま）。PR を出す前のため、VERSION は v10 のままにした（規則の「VERSION を上げる」からの外れ。人間の指示による）。2回目の静的レビュー（20261024-all-static-2.md）の指摘（N-01〜N-06）も反映した。
- v9：#24 に対応。版の記法を「v8-test3」のような試作の形から、数字だけの「v9」に改めた（読み違いを避けるため。CLAUDE.md の命令は増やさない）。
- v8-test3（2026-10-22）：#20 に対応。静的レビュー・テスト作成・動的テストを別の新しいチャットで行うことは推奨とし、決めるのは人間にした。AI が「このチャットが作成に関わったか」を自分から確認すること（git log の確認）と、確認を取れないときに止まることをなくした（common-rules.md「別の新しいチャットで行う作業」・§1・§9、claude-md-block.md、prompts.md P0・P5・P7・P11、dynamic-test.md、setup.md）。テスト作成（P5）の「GitHub をつながない」は条件のまま。product-template の CLAUDE.md も同じ内容に差し替える。
- v8-test2（2026-10-22）：#19 に対応。書き込み権限がない環境で git bundle を出す指示が、実装のときにしか読まれなかったため、全作業で最初に読む claude-md-block.md の「基本の決まり」に要点を追記した（詳細は rules/impl.md §5 のまま）。product-template の CLAUDE.md も同じ内容に差し替える。
- v8（2026-10-21）：手順の保存の方式を決めた（#17 の論点。claude-md-block.md）。作業手順を作業ごとのファイル（rules/）に分け、作業に必要な文書だけを読む形にした（common-rules.md は核だけにする）。各プロダクトの CLAUDE.md に、作業前の確認（VERSION の1行だけを見る）・読む先の表・基本の決まりの要点を写す。版が一致すれば dev-rules の本文を毎回読まない。版の正本を VERSION に置き、各文書の「版：」の行を外す。依頼文の冒頭を「CLAUDE.md の作業前の確認に従う」に統一。P0 の参照（4.3 → 4.「未解決の問題」）、テストの枝の名前（test/《内容》）を直す。
- v7（2026-10-21）：Issue #14 #15 #16 に対応。枝の名前を「用途/内容」に変更（feature/ をやめる。common-rules §1-2）。チャットでの「確定」を有効にする（rules/design.md §3・§4、rules/design.md「設計の確定」）。進捗メモは区切りごとに push し、セッション終了前と切り替え前に必ず更新する（common-rules §1-2）。prompts・task-guide の枝の名前を新しい決まりに合わせた。#17 は未対応（保存の方式を決めてから）。
- v6（2026-10-18）：文書の整理を追加（rules/docs-cleanup.md「文書の整理」、rules/impl.md §5、依頼文 P13）。事実をどの文書に置くかの表を task-guide に置く。整理は人間の依頼でいつでも行い、AI が自発的に行うのは PR の前だけ。書き込み権限がない環境では git bundle で渡す（rules/impl.md §5、#7）。dev-rules を更新したら product-template も更新する（版の運用、#9）。
- v5（2026-10-15）：PR は原則作らない（依頼者が依頼したときだけ AI が作る）。PR を作る前に、全ドキュメントを整理する（rules/impl.md §5）。PR の状態はドキュメントに書かず、PR を作った時点で「PR #n（マージ待ち）」と書き、次の PR の整理の時点で前回分を更新する（マージ後の push はしない）。task-guide・prompts の PR 前提の記述を、依頼があったときだけに直す。
- v4（2026-10-14）：PR は作らない方針に変更（作業は枝にコミットして push。取り込みは人間が行う）。人間の指示の優先（common-rules §0-2）を追加。task-guide・prompts・setup・dynamic-test の PR 前提の記述を、枝へのコミットに置き換え。規則変更時の整合性チェックと、範囲を狭めるときの確認を追加（rules/impl.md §5）。
- v3（2026-10-14）：人間の指示を規則より優先する節（common-rules §0-2）を追加。PR を工程ごとの3本から、区切りごとの1本に変更（同時ではなく順番に AI を使う前提）。※task-guide・prompts・setup は、まだ v2 の PR 分割を前提とする記述が残っている（次版で直す）。
- v2（2026-10-14）：PR を工程ごとに 3 本（設計・実装・テスト）にまとめ、報告書は対象の PR のブランチに入れる方式に変更。README と確定項目が食い違うときは確定を正とする規則を追加。adapter の変更範囲を限定。静的レビューの観点5・6を拡張。setup に確認項目を追加。
- v1（2026-10-14）：レビューの指摘を反映。作業の流れ・止まるところ・安全の節、prompts.md、setup.md を追加。静的レビューを7観点に統合。テストの取り込み、テスト失敗の切り分け、adapter 方式を追加。
