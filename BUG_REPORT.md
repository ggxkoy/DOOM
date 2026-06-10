# DOOM (linuxdoom-1.10) Bug 排查与修复报告

> 环境:Ubuntu 24.04 x86-64,gcc 13.3,Xvfb(320x200x8,PseudoColor)
> 验证 WAD:doom1.wad 共享版 1.9(md5 `f0cefca49926d00903cf57551d901abe`)
> 结论:**游戏已可完整编译、启动、进入关卡并正常渲染**(标题轮播 + E1M1 实机画面截图验证通过,进程长时间运行无崩溃,退出时正确写出 `~/.doomrc`)。

这份 1997 年发布的原版源码是为 32 位 Linux(libc5/X11R6)编写的,在现代 64 位系统上存在三类问题:**编译/链接错误**、**64 位(LP64)兼容 bug**、**代码本身的历史内存/逻辑 bug**。以下逐条说明根因、影响与修复方式。

---

## 一、编译/链接 bug(不修无法构建)

### 1. `m_misc.c` — 把字符串指针塞进 `int`(64 位下直接编译失败)
- 位置:`m_misc.c` 的 `default_t` 结构与 `defaults[]` 表(原 229、257、264-265、288-297 行)
- 根因:配置表用 `int defaultvalue` 同时存放整数和 `(int)"字符串"` 强转的指针。LP64 下指针 8 字节、int 4 字节,`(int)"str"` 不再是合法的静态初始化器,gcc 13 直接报错;即使能编译,读写时也会截断指针。
- 修复:`defaultvalue` 改为 `intptr_t`;字符串项强转改为 `(intptr_t)`;`M_LoadDefaults` 重置/赋值路径按数值范围判别(沿用 `M_SaveDefaults` 自带的 ±0xfff 启发式)分别按 `int` 或 `char**` 写入。
- 验证:退出游戏后 `~/.doomrc` 正确写出 `sndserver "sndserver"`、`mousedev "/dev/ttyS0"`、各 chatmacro 等字符串项。

### 2. `i_video.c:49` — `#include <errnos.h>` 头文件不存在
- 根因:`errnos.h` 是早期 libc 的私有头,现代 glibc 只有 `errno.h`。
- 修复:改为 `#include <errno.h>`;同时删除函数内的 `extern int errno;` 旧式声明(glibc 的 errno 是 TLS 宏,旧式声明可能链接到错误的符号)。`i_sound.c`、`sndserv/linux.c` 同样处理。

### 3. `Makefile` — 链接 `-lnsl` 失败、缺 `-fcommon`
- 根因:Ubuntu 24.04 没有 libnsl 开发符号链接(gethostbyname 早已并入 glibc);gcc ≥10 默认 `-fno-common`,这份代码依赖"暂定定义合并"的旧链接语义。
- 修复:LIBS 去掉 `-lnsl`,去掉无效的 `-L/usr/X11R6/lib`;CFLAGS 加 `-fcommon`。

### 4. `<malloc.h>` 与缺失头文件(`w_wad.c`、`sndserv/*`)
- 修复:`malloc.h` → `stdlib.h`(标准化);`sndserv/soundsrv.c` 补 `<string.h>`、`sndserv/linux.c` 补 `<sys/ioctl.h>`。sndserver 现可独立构建成功。

---

## 二、64 位(LP64)兼容 bug(编译能过,启动即崩)

### 5. `r_data.c` / `p_setup.c` — 指针数组按 4 字节/元素分配(**本次实测的崩溃元凶**)
- 位置:`r_data.c` 原 486-492 行(`textures`、`texturecolumnlump`、`texturecolumnofs`、`texturecomposite` 等 7 个数组)、`p_setup.c:536`(`linebuffer`)
- 根因:`Z_Malloc(numtextures*4, ...)` 写死了 32 位指针大小;64 位下每个指针 8 字节,数组写入时越界一倍,破坏 zone 分配器元数据。
- 影响:实测首次运行时在 `R_Init` 阶段报 `W_CacheLumpNum: -1 >= numlumps` 后段错误;`linebuffer` 则会在每次加载关卡时溢出。
- 修复:全部改为 `sizeof(*目标指针)` 形式(共 13 处,含本来恰好无害但同样写死 4 的 `fixed_t*`/`int*` 数组,统一杜绝隐患)。
- 验证:修复后 R_Init 正常完成,`-warp 1 1` 进入 E1M1 渲染正常。

### 6. `r_data.c:642` / `r_draw.c:464` — 指针经 `(int)` 截断做 256 字节对齐
- 根因:`colormaps = (byte*)(((int)colormaps+255)&~0xff)` 把 64 位堆指针截成 32 位,得到的"对齐指针"指向非法地址。
- 影响:`R_InitColormaps` / `R_InitTranslationTables`(均在启动路径上)段错误。
- 修复:改经 `(uintptr_t)` 运算。

### 7. `r_data.c:90` — `maptexture_t` 结构体直接覆盖在 WAD 磁盘数据上,内含指针字段
- 根因:`void **columndirectory`(已废弃字段)在 32 位下恰好 4 字节,结构体布局与 TEXTURE1 lump 的磁盘格式一致;64 位下该字段变 8 字节并抬高对齐,`patchcount`/`patches` 整体错位 4 字节。
- 影响:纹理表解析出垃圾数据,`R_InitTextures` 崩溃或报错。
- 修复:字段类型改为 `int`(仅占位,从未被使用),恢复磁盘布局。

### 8. `z_zone.c` — 分配粒度 4 字节对齐、指针按 `(unsigned)` 截断比较
- 修复:`Z_Malloc` 对齐粒度 4 → 8 字节(块头 `memblock_t` 含指针,需 8 字节对齐);`Z_ChangeTag` 中 `(unsigned)block->user < 0x100` 改 `(uintptr_t)`,避免把真实用户指针截断后误判为"小值哨兵"。

### 9. `d_main.c` / `d_net.c` — `eventhead = (++eventhead) & (MAXEVENTS-1)` 未定义行为
- 根因:同一表达式内对同一变量自增并赋值,是 C 标准明确的 UB(gcc 13 报 `-Wsequence-point`),不同优化级别下行为可能不同。
- 修复:改为 `eventhead = (eventhead+1) & (MAXEVENTS-1)`(3 处:d_main.c:153、170,d_net.c:464)。

---

## 三、历史内存/逻辑 bug(原版代码自带,与平台无关)

### 10. `g_game.c:1284` — 存档缓冲区借用屏幕缓冲,必然溢出
- 根因:`save_p = savebuffer = screens[1]+0x4000;`,即把存档写进第 2 块 320x200 屏幕缓冲偏移 0x4000 处,可用空间仅 0xba00(约 47KB),而代码自检上限 `SAVEGAMESIZE` 为 0x2c000(176KB)。稍大的关卡存档就会写穿 screens[1] 之后的内存——这正是原版著名的"存档损坏/savegame buffer overrun"问题;且自检发生在写完之后,为时已晚。
- 修复:改为 `malloc(SAVEGAMESIZE)` 专用缓冲,写盘后 `free`。

### 11. `p_map.c:242` — `spechit[8]` 越界(原版著名的 "spechit overrun")
- 根因:一次移动跨越超过 8 条特殊线时,`PIT_CheckLine` 无界写入 `spechit` 数组,踩坏相邻全局变量。
- 修复:写入前检查 `numspechit < MAXSPECIALCROSS`,超出部分丢弃(与各移植版做法一致)。

### 12. `p_maputl.c:603 / :668` — `intercepts[128]` 越界(原版著名的 "all-ghosts/intercepts overrun")
- 根因:`P_PathTraverse` 的两个回调对 `intercept_p++` 无任何上限检查,复杂场景(大量怪物/弹道穿越)会写穿数组。
- 修复:两处写入前检查 `intercept_p - intercepts >= MAXINTERCEPTS` 则跳过存储继续遍历。

### 13. `d_main.c:587` — `doomuwad` 路径 malloc 少 1 字节(堆溢出)
- 根因:`"doomu.wad"` 是 9 个字符,代码按 8 个字符算(`strlen(dir)+1+8+1`),sprintf 时结尾 NUL 越界 1 字节。讽刺的是 600 行上方注释 "Bug, dear Shawn. Insufficient malloc" 修的是 plutonia 的同款 bug,却漏了这处。
- 修复:改为 `+1+9+1`。

### 14. `d_main.c:614` — `sprintf(basedefault, "%s/.doomrc", home)` 无长度限制
- 根因:`basedefault` 是 1024 字节定长数组,超长 `$HOME` 环境变量可溢出(启动参数可控的栈外全局溢出)。
- 修复:改用 `snprintf(basedefault, sizeof(basedefault), ...)`。

### 15. `m_misc.c:370` — `while(!feof(f))` 经典误用
- 根因:`feof` 只有在读失败**之后**才为真,fscanf 匹配失败(返回 0/1 而非 EOF)时循环体不消费输入,会死循环空转;最后一条记录也可能被处理两次。
- 修复:循环条件改为 `fscanf(...) == 2`;同时把无界的 `%[^\n]` 改为 `%99[^\n]`,杜绝 `strparm[100]` 栈溢出(配置文件中一行超长字符串即可触发,属可利用的栈溢出)。

---

## 四、核查后判定为"不是 bug / 不修"的项

| 项 | 结论 |
|---|---|
| `p_floor.c:230/241` switch 缺 `break` | 落入的是空的 `default: break;`,无任何副作用,行为正确(保持原样) |
| `m_misc.c:380` `malloc(len)` 疑似差 1 字节 | 实际 `len` 含两个引号字符,拷贝内容为 `len-2` 字符 + NUL = `len-1` 字节,**分配足够**,误报 |
| `g_game.c:1589` demo 版本检查 | 共享版 1.9 的 demo(版本字节 109)与引擎 VERSION=110 不符,仅打印警告跳过,标题轮播不受影响,属预期行为 |
| `d_net.c:92/110` `(int)&((doomdata_t*)0)->retransmitfrom` | offsetof 习语,结果是小偏移量,64 位下仅产生警告,行为正确 |
| `p_saveg.c` 把 mobj 指针按 32 位存入存档 | 仅影响"存档→读档"链路的跨平台/跨会话兼容,本次运行验证范围(demo/实机渲染)不涉及;完整修复需改存档格式,超出本次范围 |
| 大量编译警告(废弃的 `XKeycodeToKeysym`、printf 格式等) | 行为无害,为保持对原始代码的最小侵入不做美化性修改 |
| `ipx/`、`sersrc/` 目录 | DOS/Watcom 专用网络驱动,不参与 Linux 构建 |

---

## 五、运行验证记录

1. **构建**:`linuxdoom-1.10` 与 `sndserv` 均零错误构建(仅历史遗留警告)。
2. **启动**:Xvfb(:1,320x200x8 PseudoColor)下加载 doom1.wad,完整走过 V_Init → Z_Init → W_Init → R_Init → P_Init → 网络/声音初始化 → MIT-SHM 图形输出,日志无任何 `Error:`。
3. **稳定性**:标题轮播(TITLEPIC/HELP2/CREDIT)持续运行 20 秒以上无崩溃;声音服务器缺省时优雅降级("Could not start sound server")。
4. **实机游戏**:`-warp 1 1 -skill 3` 直接进入 E1M1,3D 视图、状态栏、武器精灵渲染正确(验证了关卡加载与渲染管线上的全部修复)。
5. **配置闭环**:`SIGINT` 退出后 `~/.doomrc` 写出全部 30+ 配置项,整数与字符串项均正确(验证 defaults 表 64 位修复)。
6. **截图**:TITLEPIC、CREDIT、HELP2、E1M1 四张窗口截图均色彩正确(经游戏私有 colormap 抓取)。

### 复现运行方式

```sh
cd linuxdoom-1.10 && mkdir -p linux && make
Xvfb :1 -screen 0 320x200x8 &
DISPLAY=:1 DOOMWADDIR=/path/to/wad目录 ./linux/linuxxdoom < /dev/null
```
