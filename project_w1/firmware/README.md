# W1 firmware 说明

W1 WiFi 的“固件”分 **两层**，不要混在一起。

## 1. 芯片主固件 → `../common/fucode_em4.h`（本仓库不能重编）

| 项目 | 说明 |
|------|------|
| **内容** | `fwICCM[]`、`fwDCCM[]` 两个 C 数组（约 1MB） |
| **用途** | `vlsicomm` 编译时 `#include "fucode_em4.h"`，insmod 后由 `wifi_hal_platform.c` 写入芯片 SRAM 并启动 CPU |
| **如何生成** | Amlogic/VLSI **内部工具链**（将 `.bin` 转成头文件），**未**包含在本 git 仓库 |
| **本树现状** | 已自带生成好的 `fucode_em4.h`，**直接编 `vmac`/`vlsicomm` 即可** |

若需更新芯片固件版本，需向原厂索取：

- ICCM/DCCM 二进制或完整 SDK  
- 或更新后的 `fucode_em4.h` 直接替换 `project_w1/common/fucode_em4.h`

**无法**在本目录通过 `make` 从源码重编出 `fucode_em4.h`。

## 2. RF 校准配置 → `aml_wifi_rf*.txt`（可“安装”，非编译）

| 文件 | 说明 |
|------|------|
| `aml_wifi_rf.txt` | 默认 RF 参数表 |
| `aml_wifi_rf_0321.txt` 等 | 不同模组/供应商变体 |
| **运行时路径** | `/lib/firmware/aml/aml_wifi_rf.txt`（`wifi_hal_cmd.c` → `request_firmware`） |

这些文件是 **文本配置**，不是编译产物；`make firmware` 只负责检查存在并可 `make install` 拷到 rootfs。

```bash
cd /work/amlogic/code/linux-amlogic/w1-aml/project_w1/firmware
make              # 检查 fucode_em4.h + RF txt
make install INSTALL_DIR=/path/to/rootfs/lib/firmware/aml
```

## 3. 与 `project_w1/Makefile` 的关系

```text
make all     →  make firmware  +  make driver
make firmware → 本目录 Makefile（检查 + 可选 install）
make driver   →  vmac/ 编 vlsicomm.ko（需对 linux-amlogic 5.15.170 用 O= 外置模块方式）
```

历史 commit `f652670` 仅加入了 **RF txt + iwpriv 工具**，**没有**芯片固件编译 Makefile。

## 4. 推荐 OpenWrt 流程

1. 确认 `common/fucode_em4.h` 存在（已有则跳过 `make firmware` 重编需求）。  
2. `make -C firmware install INSTALL_DIR=$STAGING_DIR/lib/firmware/aml`  
3. 按 `../sdio_wifi.md`（linux-amlogic `common_drivers/sdio_wifi.md`）编并加载 `vlsicomm.ko`。  
4. 用户态：`wpa_supplicant` / `hostapd`。
