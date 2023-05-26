# Welcome to the autoasset wiki!
> autoasset 自动更新双色球双球彩票的pthon脚本，并提供自动生成号码的实例。

## auto update
> cron 0 23 * * *
- 上海时间 每天早上 7 点更新
- 伦敦 -> Shanghai

## 生成号码的规则
1. 与以往产生号码关联度 < 0.34,最近30期
2. rego 规则 人为定制，排除不会出现的号码，通过 - 12 13 14 15 as R or - 8 7 9 as B or + 11 10 9 8

