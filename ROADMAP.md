# QUIC RFC × Go (`quic-go`) × 研究 ロードマップ

## 進捗ルール
- 1テーマごとに **RFC → `quic-go` 実コード / 観察 → ノート（手書き or スライド2〜3枚）** で回す
- 途中で湧いた別フェーズの疑問は末尾の「保留メモ」に置いて本筋に戻る

---

## Phase 1：実験場づくりと全体像
- [ ] **Step 1-1**：Goプロジェクト作成 ＆ `quic-go` で最小QUICエコー（サーバ／クライアント）を動かす
- [ ] **Step 1-2**：TLS鍵ログ（`KeyLogWriter`）と `qlog` 出力を足し、Wireshark復号 ＆ qvis可視化を通す
- [ ] **Step 1-3**：**RFC 8999**（不変仕様）＋ **RFC 9308**（適用性）を読み、「なぜQUICか」を1〜2枚にまとめる

## Phase 2：パケット構造・ストリーム（RFC 9000 基礎）
- [ ] **Step 2-1**：**RFC 9000 §1–5, §12–13, §17**（Stream / Flow Control / CID / Packet & Frame）を読む
- [ ] **Step 2-2**：Step 1-2のWiresharkパケットと `quic-go-src/internal/wire/` を見比べる
- [ ] **Step 2-3**：ノート化（Wire Format図・Stream状態遷移・TCPとの違い）

## Phase 3：暗号化とハンドシェイク（RFC 9001）
- [ ] **Step 3-1**：**RFC 9001**（4つの暗号化レベル、CRYPTOフレーム、Initial鍵導出、Header Protection、0-RTT制約）を読む
- [ ] **Step 3-2**：`quic-go-src/internal/handshake/` を確認 ＋ Wiresharkで1-RTT/0-RTTハンドシェイクを観察
- [ ] **Step 3-3**：ノート化（ハンドシェイクのシーケンス図：パケット種別 × Frame × 鍵）

## Phase 4：信頼性・ロス検知・輻輳制御・マイグレーション（RFC 9002 ＋ 9000残り）
- [ ] **Step 4-1**：**RFC 9002**（3つのPacket Number Space、ACK、ロス検知閾値、PTO、輻輳制御）を読む
- [ ] **Step 4-2**：`quic-go-src/internal/ackhandler/`・`internal/congestion/` 確認 ＋ 擬似パケロス/遅延をqvisで観察
- [ ] **Step 4-3**：**RFC 9000 §9–10, §18**（Connection Migration / Path Validation / 終了処理 / Transport Parameters）を回収
- [ ] **Step 4-4**：ノート化（Loss Detection整理 ＋ 実装裁量＆Open Problemsリスト化）

## Phase 5：主要拡張と最新RFC（差分カード化）
- [ ] **Step 5-1**：**RFC 9221**（Datagram）＆ **RFC 9114 / 9204**（HTTP/3・QPACK）を整理 ＋ `quic-go` で軽く動かす
- [ ] **Step 5-2**：**RFC 9287 / 9368 / 9369**（Greasing / Version Negotiation / QUIC v2）を差分カード化
- [ ] **Step 5-3**：**RFC 10069**（Multipath QUIC）を読み、コアとの差分と研究課題を整理

## Phase 6：研究テーマへの接続
- [ ] **Step 6-1**：溜まった疑問ログ・Open Problemsから興味の軸を1〜2個に絞る
- [ ] **Step 6-2**：関連IETFドラフト・`quicwg` GitHub Issues・論文をサーベイし、`quic-go`（必要なら `picoquic`）で小実験

---

## 疑問・保留メモ（横道に逸れそうになったらここに退避）
- （ここに追記）
