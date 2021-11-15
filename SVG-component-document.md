## Rail
車両はとりあえず青円で表示、後々表示用の車両コンポーネントを作るかも。
折れ線にアップデート予定。
| プロパティ名 | 型 | 備考 |
| --- | --- | --- |
| startPosition | Point |  |
| endPosition | Point |  |
| trains | number[] | 値は0.0-1.0の範囲 |

## Station
横向き白四角に駅名表示。
ストップレールが上がってる時はなんらかの表示。
| プロパティ名 | 型 | 備考 |
| --- | --- | --- |
| name | String |  |
| position | Point |  |
| isStop | boolean | 強制停車 |

## SwitchPoint
白円の中に入車角と出車角の線を表示。
| プロパティ名 | 型 | 備考 |
| --- | --- | --- |
| position | Point |  |
| fromAngle | number | 0.0-360.0 |
| leftOutAngle | number | 0.0-360.0 |
| rightOutAngle | number | 0.0-360.0 |
| isLeft | boolean | 切り替え |

## StopPoint
駅外のストップレール用。
線路に重ねるのを想定。
| プロパティ名 | 型 | 備考 |
| --- | --- | --- |
| position | Point |  |
| isStop | boolean |  |