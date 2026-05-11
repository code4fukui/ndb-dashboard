# ndb-dashboard

レセプト情報・特定健診等情報データベース（NDB）を可視化するインタラクティブなダッシュボードです。このツールは、[カラム地図（TabularMap）](https://github.com/tabularmaps/hq)のレイアウトを使用して、糖尿病や高血糖に関する都道府県別のデータを表示します。

- **[都道府県別NDBオープンデータダッシュボード](https://code4fukui.github.io/ndb-dashboard/)**: 都道府県別に、診療行為ごとの患者数を可視化します。
- **[都道府県別NDBオープンデータダッシュボード（高血糖編）](https://code4fukui.github.io/ndb-dashboard/glucose.html)**: 血糖を下げる薬の使用に関する特定健診の質問項目に対する、都道府県別の回答率を可視化します。

![A screenshot of the dashboard showing a grid-based map of Japan with prefectures color-coded. Below the map are two tables ranking the prefectures from highest to lowest based on the selected health metric. A dropdown menu at the top allows for selecting different datasets.](https://user-images.githubusercontent.com/124952/283030311-660c3866-512c-473d-82d2-89b1c7849133.png)

## 機能

- **インタラクティブな都道府県マップ**: わかりやすいグリッドベースのカラム地図（TabularMap）を使用して、全国47都道府県の健康データを可視化します。
- **動的なデータフィルタリング**: ドロップダウンメニューを使用して、診療行為（例: 「糖尿病合併症管理料」）や属性グループ（例: 「合計」、「男中計」）を即座に切り替えることができます。
- **色分けされたヒートマップ**: 都道府県は動的なスケールで色分けされ、地域間の比較や傾向の把握が一目で可能です。
- **ランキングデータテーブル**: 地図の下には、選択した指標に基づく全都道府県の詳細なランキングが表示され、上位および下位の都道府県が実数と人口あたりの割合とともに示されます。

## 使い方

ブラウザでデモリンクを開くだけで、ダッシュボードを利用できます。

To
