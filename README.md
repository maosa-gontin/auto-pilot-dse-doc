# Auto-Pilot DSE 設計・運用資料 (Digital Systems Engineer / AI副官)

業務自動化・グルーコード統治基盤 **Auto-Pilot** とペアで機能する、診断・設計・検証・監査ワークスペース **Auto-Pilot DSE v4.0（Digital Systems Engineer / AI副官）** の設計資料および運用標準を公開するリポジトリです。

## 収録資料（PDF）

* **Auto-Pilot DSE v4.0 設計・運用概要（PDF）**
  * ファイル：`Auto-Pilot DSE v4.0 設計思想・アーキテクチャ・運用標準.pdf`
  * 内容：全体ライフサイクル、Zero-Inference（Gate 1 推論遮断）、4-Stage Sieve、3大プロファイル適応、Net Diff による既存負債の切り分け、`EDDPValidator` 多層防壁・L1不可侵13関数保護、GCD 強制、SQLite 5テーブル構成、運用標準 v1.1（初回起動専用ビルダー）

## プロジェクト構成・関連リンク

本プロジェクトは、実行環境（Runtime）とエンジニアリング基盤（DSE）のペアで構成されています。すべての公開リポジトリ・設計資料・解説記事の一覧は以下のとおりです。

| 区分 | リポジトリ / 記事 | 内容 |
| :--- | :--- | :--- |
| **ランタイム本体（AGPL）** | [auto-pilot-rpa](https://github.com/maosa-gontin/auto-pilot-rpa) | Auto-Pilot 実行環境ソースコード |
| **全体・ランタイム設計資料** | [auto-pilot-doc](https://github.com/maosa-gontin/auto-pilot-doc) | 設計思想・全体構造PDF、構想・分析資料PDF |
| **DSE 設計・運用資料** | [auto-pilot-dse-doc](https://github.com/maosa-gontin/auto-pilot-dse-doc) | DSE v4.0（Digital Systems Engineer / AI副官）設計・運用概要PDF |
| **解説記事（全体像編）** | [組織にはびこる「効率化」という名の呪いを解くために（Qiita）](https://qiita.com/maosagontin/items/4f19442c8f79a0b388a1) | 現場の課題から俯瞰する Runtime と DSE の繋がり |
| **解説記事（ランタイム編）** | [グルーコード統治と低エントロピー設計（Qiita）](https://qiita.com/maosagontin/items/52c5b9dfa5142037cd3d) | グルーコード統治と低エントロピー設計の解説 |
| **解説記事（DSE編）** | [Auto-Pilot DSE v4.0 の設計記録（Qiita）](https://qiita.com/maosagontin/private/fc41e8987fcb8a11f504) | LLMを安全に保守へ使うためのハーネス設計の解説 |

## 公開の目的

本リポジトリは、Auto-Pilot DSE の設計思想・構成要件・運用標準の先行記録（防衛公開）および設計共有を目的として公開しています。
