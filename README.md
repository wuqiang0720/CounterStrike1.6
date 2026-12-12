下载[mp.dll](https://raw.githubusercontent.com/wuqiang0720/Counter-Strike-1.6-/refs/heads/main/mp.dll)到入学游戏目录,替换到旧的dll文件并备份.
SteamLibrary\steamapps\common\Half-Life\cstrike\dlls\
<img width="1059" height="311" alt="image" src="https://github.com/user-attachments/assets/1d436dcf-3cb8-4fca-bd0f-55eef7b40a11" />


适用范围

-   CS 1.6：游戏目录通常为 cstrike
-   Condition Zero：游戏目录通常为 czero
-   下文的 指对应游戏目录。

一、配置文件放置位置与用途

1.  /game.cfg 用途：ReGameDLL_CS 游戏规则配置。 适合放置：HUD
    行为、移动、复活、伤害、BOT quota 扩展及常规游戏玩法参数。

2.  /game_init.cfg 用途：GameDLL 初始化时就必须读取的设置。 例如：
    bot_enable hostage_ai_enable mp_hullbounds_sets

    重要：修改 game_init.cfg 后，必须完全重启服务器进程。
    仅切换地图通常不足以重新初始化内置 BOT 等功能。

3.  /server.cfg 用途：常规服务器设置。
    适合放置：服务器名称、密码、日志设置，以及标准 Counter-Strike CVar。

建议： - ReGameDLL_CS 专属玩法参数放在 game.cfg。 - 必须在 GameDLL
初始化阶段生效的参数放在 game_init.cfg。 -
服务器名称、密码和日志等常规设置放在 server.cfg。 - 不要把客户端的
commandmenu.txt 放进上述服务器配置文件；它是客户端命令菜单文件。

二、常用 ReGameDLL_CS 参数

以下是当前稳定版配置中列出的默认值。服务器配置可以覆盖这些值。

  参数                           默认值   作用
  ------------------------------ -------- ----------------------------------------------------
  mp_freeforall                  0        设为 1 开启自由混战（FFA）。
  mp_round_infinite              0        阻止指定场景条件结束回合；支持 a、e 或 ae 等标志。
  mp_round_restart_delay 5                回合结束后，下一回合开始前的等待秒数。
  mp_roundrespawn_time 2         0        回合开始后允许加入玩家复活的时间；-1 表示不限制。
  mp_forcerespawn                0        按指定延迟自动复活死亡玩家。
  mp_maxmoney                    16000    玩家金钱上限；ReGameDLL_CS 最高允许 999999。
  mp_buy_anywhere                0        任意地点购买：1=双方，2=T，3=CT。
  mp_infinite_ammo               0        1=弹匣弹药无限；2=备用弹药无限。
  mp_infinite_grenades           0        设为 1 开启无限手雷。
  mp_free_armor                  0        出生装备：1=防弹衣，2=防弹衣和头盔。
  mp_team_flash                  1        控制闪光弹是否影响队友及投掷者。
  sv_autobunnyhopping            0        按住跳跃键时自动连续跳跃。
  sv_enablebunnyhopping          0        允许移动速度超过正常奔跑速度上限。
  mp_scoreboard_showhealth       3        控制记分板向哪些玩家发送/显示生命值。
  mp_scoreboard_showmoney        3        控制记分板向哪些玩家发送/显示金钱。
  mp_allow_point_servercommand   0        允许地图执行服务器命令；不可信地图建议保持 0。

三、可直接使用的 game.cfg 示例

将下面内容保存为： /game.cfg

// ReGameDLL_CS 常用玩法设置 mp_freeforall 0 mp_round_infinite 0
mp_round_restart_delay 5 mp_roundrespawn_time 20 mp_forcerespawn 0
mp_maxmoney 16000 mp_buy_anywhere 0 mp_infinite_ammo 0
mp_infinite_grenades 0 mp_free_armor 0 mp_team_flash 1
sv_autobunnyhopping 0 sv_enablebunnyhopping 0 mp_scoreboard_showhealth 3
mp_scoreboard_showmoney 3 mp_allow_point_servercommand 0

说明： - 上面是按资料表整理的默认值示例，并非强制推荐值。 -
想开启无限手雷，可将 mp_infinite_grenades 改为 1。 -
想开启弹匣无限，可将 mp_infinite_ammo 改为 1。 -
想开启备用弹药无限，可将 mp_infinite_ammo 改为 2。 -
修改后按服务器实际加载配置的方式重新加载；若参数未生效，重启服务器并检查启动日志。

四、game_init.cfg 示例

将需要在 GameDLL 初始化时读取的参数放入： /game_init.cfg

// 示例：按需设置，具体取值请以当前版本官方配置为准 // bot_enable //
hostage_ai_enable // mp_hullbounds_sets

注意： - 这里仅列出参数名称示例，未提供未经核实的取值。 -
修改后必须完全停止并重新启动服务器进程，不能只换地图。

五、server.cfg 示例

将常规服务器设置放入： /server.cfg

// 常规服务器设置示例，请按需修改 hostname “My CS 1.6 Server” //
rcon_password “请设置强密码” // sv_password “留空表示不设置进入密码” //
log on

注意： - 删除注释符号 // 后，相关设置才会生效。 - 不要公开分享 RCON
密码。

六、服务器控制台命令

以下命令在服务器控制台执行；适用时也可通过有权限的 RCON 会话执行。

  命令               作用
  ------------------ -------------------------------------------------
  game version       显示已加载 GameDLL 的构建版本、日期和项目网址。
  endround           以平局结束当前回合。
  endround T         以恐怖分子（T）获胜结束当前回合。
  endround CT        以反恐精英（CT）获胜结束当前回合。
  swapteams          交换双方队伍，默认延迟 1 秒后重启回合。
  swapteams 0        交换双方队伍，但不重启回合。
  swapteams          交换双方队伍，并在指定秒数后重启回合。
  give weapon_ak47   获得 AK-47；需要 sv_cheats 1。
  impulse 255        获得所有武器；需要 sv_cheats 1。
  impulse 200        开启带空中加速的 noclip；需要 sv_cheats 1。

提醒： - sv_cheats 1
会启用作弊相关功能，只应在自己的测试服务器中按需使用。 - give、impulse
等命令是否可用，取决于服务器版本、权限和当前状态。

七、官方参考

ReGameDLL_CS 官方 game.cfg（可查阅所有可用设置、取值及安全说明）：
https://github.com/rehlds/ReGameDLL_CS/blob/master/dist/game.cfg

建议以当前安装版本对应的上游配置文件为最终依据。
