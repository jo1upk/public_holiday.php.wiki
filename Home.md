# public_holiday.php

PHPで祝日を管理するためのライブラリ。

## 使い方

$Year=2019;
$Month=5;
$Day = 1;
$rc = public_holiday($Year,$Month,$Day);

### $rc['rc']

値|説明||
-|-|-
0|平日|Weekday
1|国民の祝日|Public holiday
2|振替休日|Substitute holiday
3|国民の休日|National holiday

### $rc['name']
値|説明|
-|-
祝日名称|Public holiday name

### $rc['w']
値|説明||
-|-|-
0|日|Sun
1|月|Mon
2|火|Tue
3|水|Wed
4|木|Thu
5|金|Fri
6|土|Sat

# 更新履歴
-令和対応
