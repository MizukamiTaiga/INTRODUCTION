# 視覚障害者向けナビゲーションシステム ― 研究紹介

山梨大学大学院 修士課程1年の水上大河です。
RGB-Dカメラとマイクアレイを首に掛けて歩行し、視覚ランドマークと音響ランドマークから自分の位置を推定する、視覚障害者向け歩行支援システムの研究をしています。

このリポジトリは、研究のコアとなる処理（画像認識・自己位置推定・音響分類・音源方向推定）のうち、公開できる部分を動かせる形で抜粋したものです。

## 研究テーマの概要

視覚障害者の方が安全に歩行できるように、周囲のランドマーク（標識・信号機・横断歩道など）をカメラで検出し、信号機音や出庫警告音などの「音の目印」の方向をマイクアレイで推定します。
歩数と体の向きから位置を進める歩行者デッドレコニング（PDR）だけでは誤差がたまるため、検出したランドマークと地図を照合し、パーティクルフィルタで位置を補正するのがシステムの核です。

## 主な成果（実測値）

| 項目 | 結果 |
|---|---|
| 自己位置推定（直進 165 m） | IMU単体の誤差 22.65 m → 視覚ランドマーク補正で 5.40 m（中央値） |
| 自己位置推定（交差点 82 m） | 4.54 m → 1.91 m |
| 音響ランドマーク分類 | Log-Mel特徴量 + CNN で Accuracy 87.7%（録音単位の交差検証） |
| 音源方向推定（DOA） | 信頼度の高いフレーム（上位10%）では ±15° 以内に 72% |
| リアルタイム性 | 画像処理 + パーティクルフィルタ更新 約10 ms/フレーム、実機で約 30 Hz 動作 |

## 学会発表

- **ViEW2026**（精密工学会 画像応用技術専門委員会）ポスター発表
  「RGB-DカメラとIMUを用いた視覚障害者ナビゲーションのための自己位置推定と音響ランドマーク検出」（2026年12月、パシフィコ横浜）
- **IEEE SII 2027** Late Breaking Report 採択（ポスター発表予定、2027年1月、神戸）
  "Wearable Self-Localization for the Visually Impaired with Visual Landmarks and Pedestrian Dead Reckoning"

## このリポジトリの内容

- `examples/` ― デモの実行スクリプト（画像認識デモ／音響デモ）
- `src/image/` ― YOLO11 によるランドマーク検出のサンプル
- `src/audio/` ― スペクトログラム変換と GCC-PHAT による音源方向推定のサンプル
- `docs/` ― [システム全体の概要](docs/system_overview.md) と [技術的な詳細と工夫点](docs/technical_summary.md)

## 自分が実装した範囲

- YOLO11 を用いたランドマーク検出モデルの学習と推論パイプライン
- パーティクルフィルタによる自己位置推定（PDR と視覚観測の統合、500粒子）
- Log-Mel 特徴量と CNN による音響ランドマーク分類
- GCC-PHAT を用いた音源方向推定と、周波数重み付けなどの精度改善
- 上記を統合したリアルタイム処理システム（約 30 Hz で動作）

## 工夫した点

- **推論速度の最適化**：画像処理 9.85 ms/フレーム（GPU）まで詰め、パーティクルフィルタ更新と合わせて実時間動作を達成しました。
- **DOA の信頼度設計**：全フレームの平均精度ではなく「信頼度の高いフレームだけを使う」設計にし、案内に使える推定だけを残すようにしました。
- **発散の原因分析**：自己位置推定が発散する条件を50シードの再評価で定量化し、観測が途切れた区間で同種ランドマークを取り違えることが主因だと特定しました。

## 課題と今後

- 歩行中の音源方向推定の評価（現在は定点録音での評価まで）
- 車両走行音から道路の方向を推定し、線状のランドマークとして自己位置推定に組み込む統合を開発中
- 2027年度に実証試験の段階へ進める予定

## 使用技術

- Python 3.10 / PyTorch・Torchaudio
- YOLO11（物体検出）、OpenCV
- Intel RealSense D457（RGB-Dカメラ）、ReSpeaker Mic Array（マイクアレイ）

## 実行方法

リポジトリをクローンした後、以下の手順でデモを実行できます。

```bash
pip install -r requirements.txt
python examples/run_image_demo.py
python examples/run_audio_demo.py
```

## その他の公開リポジトリ・サイト

- [kobo-coverframe](https://github.com/MizukamiTaiga/kobo-coverframe) ― Kobo Libra Colour を本の表紙フォトフレームにする KOReader プラグインと、3Dプリント用スタンドの設計
- [line-calendar-bridge](https://github.com/MizukamiTaiga/line-calendar-bridge) ― LINE のメッセージを Google カレンダー登録につなげる受信パイプライン（Cloudflare Worker + Google Apps Script）
- [daytrade-simulator](https://github.com/MizukamiTaiga/daytrade-simulator) ― 実際の株価の推移に連動する、仮想資金の日本株デイトレシミュレーター
- [kagamin-typing-game](https://github.com/MizukamiTaiga/kagamin-typing-game) ― ブラウザで遊べるローマ字タイピング対決ゲーム
- ポートフォリオサイト： https://mizukamitaiga.github.io/

## 注意書き

※このリポジトリは就職活動用に研究内容の一部を抜粋して公開しているものです。実際の研究で使用した全データや本番用のモデルファイルは含まれていません。
