# Auto-Pilot DSE 設計・運用資料 (Digital Systems Engineer / AI副官)

業務自動化・グルーコード統治基盤 **Auto-Pilot** とペアで機能する、診断・設計・検証・監査ワークスペース **Auto-Pilot DSE v4.0（Digital Systems Engineer / AI副官）** の設計資料および運用標準を公開するリポジトリです。

## 収録資料（PDF）

* **Auto-Pilot DSE v4.0 設計・運用概要（PDF）**
  * ファイル：`Auto-Pilot DSE v4.0 設計思想・アーキテクチャ・運用標準.pdf`
  * 内容：全体ライフサイクル、Zero-Inference（Gate 1 推論遮断）、4-Stage Sieve、3大プロファイル適応、Net Diff による既存負債の切り分け、`EDDPValidator` 多層防壁・L1不可侵13関数保護、GCD 強制、SQLite 5テーブル構成、運用標準 v1.1（初回起動専用ビルダー）

## 関連リポジトリ・解説記事

* **ランタイム本体（AGPL）**：[maosa-gontin/auto-pilot-rpa](https://github.com/maosa-gontin/auto-pilot-rpa)
* **ランタイム・全体構造 設計資料**：[maosa-gontin/auto-pilot-doc](https://github.com/maosa-gontin/auto-pilot-doc)
* **解説記事（Qiita）**：
  * ランタイム・全体構造編：（https://qiita.com/maosagontin/items/52c5b9dfa5142037cd3d）
  * DSE 設計記録編：`（公開したらここにURLを追記）`

## 公開の目的

本リポジトリは、Auto-Pilot DSE の設計思想・構成要件・運用標準の先行記録（防衛公開）および設計共有を目的として公開しています。
