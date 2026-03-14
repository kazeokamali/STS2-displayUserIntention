# 尖塔2 联机出牌意图显示



在联机玩家栏常驻显示“已配置卡牌命中的增减益效果图标”。

## 功能

- 玩家栏常驻图标显示
- 检测手牌中是否有配置卡牌，并映射为效果标签
- 每个玩家定时上报自己的命中效果标签
- 其他玩家接收并显示该玩家对应图标
- 不显示卡面，只显示紧凑效果图标
- 首次加载自动生成可编辑配置：`user://display_user_intention_cards.json`
- 支持中英文文本

## 卡牌配置

- 内置默认列表：`res://displayUserIntention/config/special_cards.default.json`
- 用户可编辑文件（自动生成）：`user://display_user_intention_cards.json`



## 安装

将编译后的 `displayUserIntention.pck` 和 `displayUserIntention.dll` 放入游戏 `mods` 目录。
