# WAVE GEAR

スクーミーボードから送られてきたデータを汎用的に波形・数値・CSVで扱うビューワー

## 公開 URL

https://shiojima-test.github.io/wave-gear/wave_gear.html

## 用途

- 情報I/II 探究活動 物理 体育 など
- ブルーボードのスケッチを書き換えるだけで、温度・光・距離・加速度などなんでも対応

## 必要環境

- ブルーボード(BLE 対応のスケッチを書き込み済み)
- Chrome (PC/Android) または Bluefy アプリ (iPad)

## データ形式

- BLE 経由でカンマ区切り N 個の数値、改行終端
- 例: `25.3` (1値) / `25.3,60.5` (2値) / `0.1,0.2,0.3,1.5,2.0,0.8,25.3,1.0` (8値)

## 関連

- GUTS GEAR (スポーツ専用): https://shiojima-test.github.io/guts-gear/
- WAVE LAB (加速度比較専用): https://shiojima-test.github.io/wave-lab/

(c) SchooMy, Inc.
