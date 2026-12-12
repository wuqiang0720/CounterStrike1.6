下载[mp.dll](https://raw.githubusercontent.com/wuqiang0720/CounterStrike1.6/refs/heads/main/mp.dll)到入学游戏目录,替换到旧的dll文件并备份.
SteamLibrary\steamapps\common\Half-Life\cstrike\dlls\
<img width="911" height="273" alt="image" src="https://github.com/user-attachments/assets/c2991a6b-a85b-4247-a280-4a7e6d0890e9" />

<img width="1178" height="367" alt="image" src="https://github.com/user-attachments/assets/37eb20b6-cc85-4797-b634-a20bb0f4f8e8" />


## 适用范围

* **CS 1.6**：游戏目录通常为 `cstrike`
* **Condition Zero**：游戏目录通常为 `czero`
* 下文的 `<gamedir>` 指对应游戏目录。


---

## 二、常用参数

以下是当前稳定版配置中列出的默认值。服务器配置可以覆盖这些值。

| 参数 | 默认值 | 作用 |
| :--- | :--- | :--- |
| `mp_freeforall` | `0` | 设为 `1` 开启自由混战（FFA）。 |
| `mp_round_infinite` | `0` | 阻止指定场景条件结束回合；支持 `a`、`e` 或 `ae` 等标志。 |
| `mp_round_restart_delay` | `5` | 回合结束后，下一回合开始前的等待秒数。 |
| `mp_roundrespawn_time` | `20` | 回合开始后允许加入玩家复活的时间；`-1` 表示不限制。 |
| `mp_forcerespawn` | `0` | 按指定延迟自动复活死亡玩家。 |
| `mp_maxmoney` | `16000` | 玩家金钱上限；ReGameDLL_CS 最高允许 `999999`。 |
| `mp_buy_anywhere` | `0` | 任意地点购买：`1`=双方，`2`=T，`3`=CT。 |
| `mp_infinite_ammo` | `0` | `1`=弹匣弹药无限；`2`=备用弹药无限。 |
| `mp_infinite_grenades` | `0` | 设为 `1` 开启无限手雷。 |
| `mp_free_armor` | `0` | 出生装备：`1`=防弹衣，`2`=防弹衣和头盔。 |
| `mp_team_flash` | `1` | 控制闪光弹是否影响队友及投掷者。 |
| `sv_autobunnyhopping` | `0` | 按住跳跃键时自动连续跳跃。 |
| `sv_enablebunnyhopping` | `0` | 允许移动速度超过正常奔跑速度上限。 |
| `mp_scoreboard_showhealth` | `3` | 控制记分板向哪些玩家发送/显示生命值。 |
| `mp_scoreboard_showmoney` | `3` | 控制记分板向哪些玩家发送/显示金钱。 |
| `mp_allow_point_servercommand` | `0` | 允许地图执行服务器命令；不可信地图建议保持 `0`。 |

---

## 三、可直接使用的 `game.cfg` 示例

将下面内容保存为：`<gamedir>/game.cfg`

```cfg
// ReGameDLL_CS 常用玩法设置
mp_freeforall 0
mp_round_infinite 0
mp_round_restart_delay 5
mp_roundrespawn_time 20
mp_forcerespawn 0
mp_maxmoney 16000
mp_buy_anywhere 0
mp_infinite_ammo 0
mp_infinite_grenades 0
mp_free_armor 0
mp_team_flash 1
sv_autobunnyhopping 0
sv_enablebunnyhopping 0
mp_scoreboard_showhealth 3
mp_scoreboard_showmoney 3
mp_allow_point_servercommand 0
```

**说明：**
* 上面是按资料表整理的默认值示例，并非强制推荐值。
* 想开启无限手雷，可将 `mp_infinite_grenades` 改为 `1`。
* 想开启弹匣无限，可将 `mp_infinite_ammo` 改为 `1`。
* 想开启备用弹药无限，可将 `mp_infinite_ammo` 改为 `2`。
* 修改后按服务器实际加载配置的方式重新加载；若参数未生效，重启服务器并检查启动日志。

---




## 四、官方参考
---
Reference <https://rehlds.dev/docs/regamedll-cs/bots/>

MAP下载 <https://maps.cs-bg.info/maps/cs/>

