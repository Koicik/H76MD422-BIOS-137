# 刷写与回滚详细步骤（0x137 版）

> ⚠️ 本包**未实机验证**。刷前请确认你能接受这个风险；求稳请用 <https://github.com/Koicik/H76MD422-BIOS> 的 0x133 版（已实机刷成并开机验证）。

## 0. 准备

- 一支 **FAT32** U 盘（普通数据盘即可，不用做启动盘）
- 稳定市电，刷写中**绝对不能断电**：变砖后这块板无双 BIOS、无编程器救不回来
- 先记下当前 BIOS 的 VMD、安全启动、启动顺序状态

## 1. 关安全启动

BIOS → 安全启动 → Disabled。套件内 efi 均无数字签名（PE 证书表长度 = 0），开着会拒绝加载；板内无内置 EFI Shell 可退。

## 2. 拷 U 盘

把 `flash-kit/` **里面的内容**拷到 U 盘根目录：

```
U盘根\
  startup.nsh
  1.nsh
  2.nsh
  EFI\
    Fpt.efi
    fparts.txt
    H76MD422_137_bios.bin
    H76MD422_137_full.bin
    ROLLBACK_bios.bin
    BOOT\bootx64.efi, bootia32.efi
```

## 3. UEFI 启动并选择

选 U 盘的 **UEFI** 项（不是 Legacy）。菜单打印出来后**脚本不会自动执行**，手动输入：

| 操作 | 效果 |
| --- | --- |
| 输 `1.nsh` 回车 | 把 BIOS 区刷成 0x137 |
| 输 `2.nsh` 回车 | 写回改造前的原状态 |

Shell 不会自动补 `.nsh`，要输完整文件名。

## 4. 刷写四步

1. `FPT -bios -d bios_backup.bin` — 备份当前 BIOS 区
2. `FPT -bios -f H76MD422_137_bios.bin` — 写入 12,648,448 字节
3. `FPT -bios -d bios_after.bin` — 读回留档
4. 成功写 `FLASH_RESULT.TXT` 并 5 秒后重启；失败写 `FAILED` 并停在 Shell

判据：`FPT Operation Passed`，备份与读回都是 12,648,448 字节。尺寸不匹配时改用 `FPT -f H76MD422_137_full.bin`。

**第 4 步失败不要慌**：脚本在写入前先备份，写失败时不会留下半写状态。重试选项 1，或走整片 `-f`。

## 5. 刷完进 BIOS 改四项

`FPT -bios` 整区写会顺带覆盖 0x3F0000 起的 NVRAM 变量区，所有设置回出厂默认：

| 项目 | 值 | 不改的后果 |
| --- | --- | --- |
| 微码开关 | **Disabled** | 卡 POST，进不去 BIOS |
| VMD | **Enabled** | 进系统蓝屏 0x7B |
| 安全启动 | 按需 | — |
| 启动顺序 | 系统盘第一 | 从错误设备启动 |

## 6. 验证

```
reg query "HKLM\HARDWARE\DESCRIPTION\System\CentralProcessor\0" /v "Update Revision"
```

`37 01 00 00` = 0x137，闭环。`04 01 00 00` = 还在 0x104，说明没生效。

## 7. 回滚

- U 盘在手：开机输 `2.nsh`
- Shell：`FPT -bios -f bios_backup.bin`
- 回滚后微码开关改回 **Enabled**

## 常见现象

| 现象 | 大概原因 |
| --- | --- |
| 卡自检、黑屏进不去 BIOS | 微码开关被打开 → 改 Disabled |
| 蓝屏 0x7B | VMD 被复位 → 改 Enabled |
| U 盘启动直接进 Shell 无菜单 | `startup.nsh` 不在根目录，或走了 Legacy |
| 提示拒绝加载 efi | 安全启动没关 |
| 刷完仍显示 0x104 | 微码开关处于 Disabled 但加载的还是旧块，或写入未真正成功，回看 `FLASH_RESULT.TXT` |
