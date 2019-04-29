# public_holiday.php

PHPで祝日を管理するためのライブラリ。

令和対応を行ったものを公開しています。

## 使い方

$Year=2019;
$Month=5;
$Day = 1;
$rc = public_holiday(Year,Month,Day);

### $rc['rc']

値|説明||
-|-|-
0|平日|Weekday
1|国民の祝日|Public holiday
2|振替休日|Substitute holiday
3|国民の休日|National holiday

### $rc['name']
Public holiday name  (祝日名称)

### $rc['w']
0-6: day of the week
