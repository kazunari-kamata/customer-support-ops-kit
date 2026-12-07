# customer-support-ops-kit

電話、チャット、メールによる顧客サポートを、一貫したケース管理・品質管理・エスカレーション・ナレッジ運用で支えるための Markdown テンプレート集です。

このリポジトリの内容はすべて架空のサンプルです。実在する顧客情報、会話、連絡先、録音、認証情報、契約情報は記載しません。テンプレートを利用する際は、組織の法務、個人情報保護、録音・保存、セキュリティ、返金・補償、緊急連絡の規程に合わせて見直してください。

## 収録内容

| パス | 用途 |
| --- | --- |
| [docs/operations-model.md](docs/operations-model.md) | 電話・チャット・メールを共通ケースで運用する基本モデル |
| [docs/quality-and-privacy.md](docs/quality-and-privacy.md) | 応対品質、個人情報・記録、品質レビューの考え方 |
| [docs/knowledge-management.md](docs/knowledge-management.md) | ナレッジ記事の作成、承認、更新、廃止の運用 |
| [templates/support-case.md](templates/support-case.md) | 問い合わせ・障害・要望を記録するケース票 |
| [templates/contact-log.md](templates/contact-log.md) | 電話・チャット・メールの接点を記録するログ |
| [templates/service-level-policy.md](templates/service-level-policy.md) | 受付・初回応答・更新・解決目標を定義するテンプレート |
| [templates/escalation-runbook.md](templates/escalation-runbook.md) | 緊急度に応じた社内・顧客連絡と引き継ぎの手順 |
| [templates/quality-review.md](templates/quality-review.md) | 応対品質と記録品質のレビュー票 |
| [templates/knowledge-article.md](templates/knowledge-article.md) | 顧客向け・社内向けナレッジ記事のテンプレート |
| [templates/shift-handover.md](templates/shift-handover.md) | シフト間・担当間の未解決案件の引き継ぎ票 |
| [examples/sample-support-case.md](examples/sample-support-case.md) | 架空のチャット起点ケースの記入例 |
| [examples/weekly-support-report.md](examples/weekly-support-report.md) | 週次の傾向・品質・改善報告の記入例 |

## 使い方

1. [運用モデル](docs/operations-model.md)を基に、ケースの所有者、優先度、連絡手段、エスカレーション先を決めます。
2. [サービスレベル方針](templates/service-level-policy.md)で、受付、初回応答、顧客への更新、解決、停止時間の扱いを明文化します。
3. 問い合わせごとに[ケース票](templates/support-case.md)を作り、すべての電話・チャット・メール接点を[接点ログ](templates/contact-log.md)へ時系列で残します。
4. 優先度・権限・影響範囲が担当者の裁量を超える場合は、[エスカレーション手順](templates/escalation-runbook.md)に従います。
5. 解決後は、必要に応じてナレッジを更新し、品質レビューと週次報告に傾向・再発防止を反映します。

## 最小運用フロー

```text
受信
  → 本人・連絡手段・同意の確認
  → ケース作成・優先度決定
  → 初回応答と次回更新時刻の合意
  → 調査・対応・必要時のエスカレーション
  → 解決確認または合意済みの保留
  → ケース完了・ナレッジ/改善への反映
```

電話、チャット、メールで入口が違っても、ケース ID、優先度、担当、次回更新時刻、事実の記録、解決条件は共通にします。チャネル固有の言い回しやツール操作を、優先度や責任分界の違いにしないことがポイントです。

## 運用上の原則

- **ケースを起点にする。** 会話スレッドや個人の受信箱に対応状況を閉じ込めません。
- **顧客の申告と確認済みの事実を分ける。** 推測を確定事項として伝えず、未確認事項と次回連絡時刻を明示します。
- **解決よりも先に安全を守る。** 認証情報や不要な個人情報を求めず、権限外の操作、返金、契約上の約束は承認経路に回します。
- **SLA の時計を見える化する。** 初回応答、顧客待ち、社内調査、ベンダー待ち、解決確認を区別し、停止・再開のルールを残します。
- **繰り返す問い合わせを改善へつなげる。** 解決件数だけでなく、再問い合わせ、転記、エスカレーション、ナレッジ不足をレビューします。

## このキットが扱わないこと

- 個別顧客への回答や契約・法務判断
- 具体的な CRM、電話、チャット、メール製品の設定手順
- 録音・通信記録の保存期間や同意に関する法的判断
- 返金、補償、アカウント変更、緊急通報の承認判断

これらは、組織の規程、契約、利用地域、対象サービス、権限に応じて別途定めてください。
