# public_holiday.php

PHPで祝日を管理するためのライブラリ。

令和対応を行ったものを公開しています。

## 使い方

$Year=2019;
$Month=5;
$Day = 1;
$rc = public_holiday(Year,Month,Day);

### $rc['rc']

|['rc']||
|0|Weekday            (平日)|
|1|Public holiday     (国民の祝日)|
|2|Substitute holiday (振替休日)|
|3|National holiday   (国民の休日)|

### $rc['name']
Public holiday name  (祝日名称)

### $rc['w']
0-6: day of the week
