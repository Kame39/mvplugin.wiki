# データ構造

## セルフスイッチ

`$gameSelfSwitches.value(key)` でアクセス。
書き換えは `$gameSelfSwitches.setValue(key, value)`

key は `[mapId, eventId, スイッチ]`

スイッチは文字列で "A" ～ "D" が入る。

例：
`$gameSelfSwitches.setValue([1, 7, 'A'], true);`

## マップデータ

`$dataMapInfos`

### イベント

`$dataMap.events`

## イベントリスト

### 文字列表示

文字列表示開始はコマンド 101
101 の parameters には顔グラ、背景、表示位置などの設定が入っている。
本文はコマンド 401 の parameters[0]

### コメント

コメント開始はコマンド 108
2 行目以降はコマンド 408

command.parameters[0] に本文が入っている。

### ラベル

コマンド 118
parameters[0] がラベル名


# コアスクリプトの仕様

## ウィンドウの重ね合わせ

ウィンドウは Scene 等に追加 (addChild) した順に描画される。
つまり、後から追加したものほど手前に表示される。

複数のウィンドウが重なった場合、最前面のウィンドウに隠れる部分は描画されなくなる。
裏側のウィンドウも描画したい場合は、重ね合わせたいウィンドウをそれぞれ別の WindowLayer に格納する必要がある。


# バグっぽい挙動

## MV 1.2 系以前

何らかのオブジェクトに対して mask を設定すると、ウィンドウの描画全般がおかしくなる。
MV 1.3 系では問題なし。

