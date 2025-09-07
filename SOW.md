# ComfyUI LM Studio会話ログ維持カスタムノード - SOW（作業明細書）

## プロジェクト概要
ComfyUI環境内でLM Studioと会話を行い、同一キュー内で会話ログを維持しながら継続的な対話を可能にするカスタムノードを開発する。

## 機能要件

### 1. 会話ログ維持機能
- 同一キューIDまたはワークフロー実行中に会話履歴を保持
- 新しいメッセージが前の会話コンテキストを含んで送信される
- メモリ管理による適切な会話長制限

### 2. LM Studio接続機能
- LM Studio ローカルサーバー（通常 http://localhost:1234）への接続
- OpenAI互換API経由での通信
- 接続エラー時の適切なハンドリング

### 3. ComfyUIノード仕様
- **入力ポート**:
  - `prompt` (STRING): 新しい入力メッセージ
  - `lm_studio_url` (STRING): LM Studio サーバーURL（デフォルト: http://localhost:1234）
  - `model_name` (STRING): 使用モデル名（オプション）
  - `max_conversation_length` (INT): 最大会話ログ長（デフォルト: 10）
  - `reset_conversation` (BOOLEAN): 会話リセットフラグ

- **出力ポート**:
  - `response` (STRING): LM Studioからの返答
  - `conversation_log` (STRING): 会話全ログ（JSON形式）
  - `message_count` (INT): 現在の会話メッセージ数

### 4. 技術仕様
- Python 3.x対応
- ComfyUI Manager経由でのインストール対応
- requests ライブラリを使用したHTTP通信
- JSONベースの会話履歴管理

## ファイル構成
```
comfyui-lmstudio-conversation/
├── __init__.py              # ComfyUIノード登録
├── lmstudio_conversation.py # メイン機能実装
├── requirements.txt         # 依存関係
├── README.md               # 使用方法説明
└── SOW.md                  # この作業明細書
```

## 開発スケジュール
1. ✅ プロジェクト構造作成
2. ✅ SOW作成
3. 🔄 コア機能実装
4. ⏳ ComfyUI統合
5. ⏳ テスト・ドキュメント作成

## 成功基準
- ComfyUIでノードが正常に読み込まれる
- LM Studioとの安定した通信が可能
- 会話ログが適切に維持される
- エラーハンドリングが適切に動作する
- ユーザーが直感的に使用できるUI

## 制約条件
- LM Studioがローカルで起動している必要がある
- OpenAI互換APIが有効になっている必要がある
- ComfyUIの標準的なノード規約に準拠
- メモリ使用量を適切に管理する