# 栄養素 マクロ 食事 プランナー

## 機能
- Harris-Benedict式によるBMR・TDEE計算
- 目標選択：維持 / 減量(-500kcal) / 増量(+300kcal)
- PFCバランス調整スライダー（タンパク質・脂質・炭水化物比率）
- 日本食材20種のデータベース（100g当たりの栄養素）
- 食材をクリックで食事プランに追加、グラム数調整
- 目標対比のプログレスバー表示
- LocalStorageで食事プランを保存

## 使い方
1. Step 1で体重・身長・年齢・性別・活動レベルを入力
2. Step 2で目標（維持/減量/増量）を選択
3. Step 3でPFCバランスをスライダーで調整
4. 食材データベースの「+」ボタンで食事プランに追加

## 技術スタック
- Tailwind CSS CDN
- Vanilla JavaScript
- Harris-Benedict公式でBMR算出、TDEE = BMR × 活動係数
- LocalStorage（食事プランの保存）
