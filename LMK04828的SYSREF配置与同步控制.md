# LMK04828的SYSREF配置与同步控制

## 1. 基本概念

LMK04828的 `SYNC/SYSREF_REQ` 管脚可以承担两类不同功能：

1. 通过普通SYNC路径同步设备时钟分频器和SYSREF路径。
2. 通过SYSREF Request路径，在管脚有效期间打开连续SYSREF输出。

这两条路径相互独立。配置时必须区分“同步分频器”和“请求SYSREF输出”，否则可能出现DCLK被暂停、SYSREF周期异常等现象。

---

## 2. SYSREF频率

SYSREF分频值由寄存器 `0x13A` 和 `0x13B` 拼接得到：

$$
SYSREF\_DIV=\left(0x13A[4:0]\ll 8\right)+0x13B[7:0]
$$

SYSREF频率为：

$$
f_{\mathrm{SYSREF}}=\frac{f_{\mathrm{VCO}}}{SYSREF\_DIV}
$$

例如：

```text
0x13A = 0x0A
0x13B = 0x00
```

则：

$$
SYSREF\_DIV=0x0A00=2560
$$

如果VCO频率为2400 MHz：

$$
f_{\mathrm{SYSREF}}=\frac{2400\ \mathrm{MHz}}{2560}=0.9375\ \mathrm{MHz}
$$

如果VCO频率为2400 MHz、目标SYSREF为10 MHz，则：

$$
SYSREF\_DIV=\frac{2400}{10}=240=0x0F0
$$

对应配置为：

```text
0x13A = 0x00
0x13B = 0xF0
```

---

## 3. SYSREF来源：寄存器0x139

`SYSREF_MUX`位于 `0x139[1:0]`。

| SYSREF_MUX | 模式 |
|---:|---|
| 0 | 普通SYNC |
| 1 | Re-clocked SYSREF |
| 2 | SYSREF Pulser或SYSREF Request |
| 3 | 连续SYSREF |

当前使用：

```text
0x139 = 0x02
```

表示选择SYSREF Pulser路径。当 `SYSREF_REQ_EN=1` 时，该路径可以由外部 `SYNC/SYSREF_REQ` 管脚控制连续SYSREF的开启和关闭。

---

## 4. SYSREF电源控制：寄存器0x140

当前配置：

```text
0x140 = 0x80
```

| 位 | 字段 | 值 | 含义 |
|---:|---|---:|---|
| 7 | PLL1_PD | 1 | PLL1关闭 |
| 6 | VCO_LDO_PD | 0 | VCO LDO开启 |
| 5 | VCO_PD | 0 | VCO开启 |
| 4 | OSCin_PD | 0 | OSCin开启 |
| 3 | SYSREF_GBL_PD | 0 | SYSREF输出未全局关闭 |
| 2 | SYSREF_PD | 0 | SYSREF分频器开启 |
| 1 | SYSREF_DDLY_PD | 0 | SYSREF数字延迟开启 |
| 0 | SYSREF_PLSR_PD | 0 | SYSREF Pulser开启 |

因此 `0x140=0x80` 可以正常使用SYSREF功能。

---

## 5. SYSREF延迟

### 5.1 全局数字延迟

```text
0x13C = 0x00
0x13D = 0x08
```

因此：

$$
SYSREF\_DDLY=8
$$

这是有效的最小全局SYSREF数字延迟值。

### 5.2 输出本地延迟

各奇数编号输出的典型配置为：

```text
0x104/0x10C/0x114/0x11C/0x124/0x12C/0x134 = 0x22
```

其中：

- `SDCLKoutY_MUX=1`：选择SYSREF路径；
- `SDCLKoutY_DDLY=1`：本地数字延迟为2个VCO周期；
- `SDCLKoutY_HS=0`：不增加半周期偏移。

多路SYSREF来自同一个全局分频器，并且使用相同本地延迟时，在LMK04828内部保持同步。引脚处仍会存在输出缓冲器、PCB走线和接收端输入缓冲造成的固定偏差。

---

## 6. 固定数量SYSREF脉冲：寄存器0x13E

`SYSREF_PULSE_CNT`位于 `0x13E[1:0]`。

| SYSREF_PULSE_CNT | 输出脉冲数 |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |

例如：

```text
0x13E = 0x03
```

表示固定数量Pulser模式下，每次触发输出8个SYSREF脉冲。

需要注意：当 `SYSREF_REQ_EN=1` 时，输出数量由SYNC管脚的有效电平持续时间决定，不再由 `SYSREF_PULSE_CNT` 严格限定。

---

## 7. SYSREF Request：寄存器0x16A

`SYSREF_REQ_EN`位于 `0x16A[6]`。

当前配置：

```text
0x16A = 0x60
```

其中：

```text
SYSREF_REQ_EN = 1
```

开启后：

1. `SYNC/SYSREF_REQ` 拉高，内部同步开启连续SYSREF。
2. 管脚保持高电平，持续输出SYSREF。
3. 管脚拉低，完成最后一个完整SYSREF周期后停止。

同步开启和同步关闭可以避免产生残缺脉冲。因此，要实现“SYNC高电平期间连续输出SYSREF”，必须设置 `SYSREF_REQ_EN=1`。

---

## 8. 普通SYNC控制：寄存器0x143

原配置：

```text
0x143 = 0x19
```

| 字段 | 值 | 含义 |
|---|---:|---|
| SYSREF_CLR | 0 | 正常运行 |
| SYNC_1SHOT_EN | 0 | 电平敏感SYNC |
| SYNC_POL | 0 | 正常极性 |
| SYNC_EN | 1 | 开启普通SYNC功能 |
| SYNC_PLL2_DLD | 1 | PLL2数字锁定检测参与SYNC |
| SYNC_PLL1_DLD | 0 | PLL1锁定检测不参与 |
| SYNC_MODE | 1 | 普通SYNC模式 |

在这个配置下，SYNC管脚既通过 `SYSREF_REQ_EN` 控制SYSREF，又可能通过普通SYNC路径同步或暂停DCLK和SYSREF，容易造成控制重叠。

对于“SYNC高电平期间连续输出SYSREF，且不影响DCLK”的需求，推荐：

```text
0x143 = 0x10
```

对应：

```text
SYNC_EN       = 1
SYNC_MODE     = 0
SYNC_PLL2_DLD = 0
SYNC_PLL1_DLD = 0
```

这样普通SYNC事件被禁止，只保留独立的SYSREF Request路径。

---

## 9. SYNC屏蔽：寄存器0x144

`0x144`决定哪些时钟路径响应普通SYNC事件，所有位均为反向逻辑：

- `SYNC_DISX=0`：该路参与SYNC，可能被暂停、复位或重新定相。
- `SYNC_DISX=1`：该路不参与SYNC，继续自由运行。

### 9.1 配置0x00

```text
0x144 = 0x00
```

- SYSREF响应普通SYNC；
- 所有DCLK响应普通SYNC。

在 `SYSREF_REQ_EN=1`、`SYNC_MODE=1` 的组合下，SYSREF Request路径和普通SYNC路径会相互干扰，可能表现为SYSREF频率或周期异常。

### 9.2 配置0x80

```text
0x144 = 0x80
```

- SYSREF不响应普通SYNC；
- 所有DCLK仍然响应普通SYNC。

此时SYSREF频率可以恢复正常，但SYNC拉高仍可能暂停或重新定相DCLK。

### 9.3 配置0xFF

```text
0x144 = 0xFF
```

- SYSREF不响应普通SYNC；
- 所有DCLK不响应普通SYNC；
- `SYSREF_REQ_EN`独立路径仍然有效。

如果要求SYNC管脚只控制SYSREF输出窗口、不能影响DCLK，应使用 `0x144=0xFF`。

---

## 10. 推荐配置

### 10.1 SYNC高电平期间连续输出SYSREF

目标：

- SYNC拉高期间连续输出SYSREF；
- SYNC拉低后停止SYSREF；
- DCLK始终连续运行。

推荐配置：

```text
0x139 = 0x02  // SYSREF_MUX=Pulser/Request
0x140 = 0x80  // SYSREF相关电路开启
0x143 = 0x10  // 禁止普通SYNC事件
0x144 = 0xFF  // SYSREF和DCLK均不响应普通SYNC
0x16A = 0x60  // SYSREF_REQ_EN=1
```

完整写入值：

```text
R313  0x013902
R320  0x014080
R323  0x014310
R324  0x0144FF
R362  0x016A60
```

工作过程：

```text
SYNC=0：SYSREF停止，DCLK正常运行
SYNC=1：连续输出SYSREF，DCLK正常运行
SYNC=0：完成最后一个SYSREF周期后停止，DCLK正常运行
```

### 10.2 SYNC边沿触发固定8个脉冲

如果要求每次SYNC有效跳变后严格输出8个脉冲，而不是由高电平宽度决定脉冲数量，可以使用：

```text
0x139 = 0x02  // SYSREF Pulser
0x140 = 0x80  // SYSREF相关电路开启
0x143 = 0x12  // SYNC_MODE=2，管脚事件触发Pulser
0x144 = 0x7F  // SYSREF参与触发，DCLK不受SYSREF事件影响
0x16A = 0x20  // SYSREF_REQ_EN=0
0x13E = 0x03  // 每次输出8个脉冲
```

两种模式不能混淆：

| 需求 | SYSREF_REQ_EN | SYSREF_MUX | SYNC_MODE | 0x144 |
|---|---:|---:|---:|---:|
| SYNC高电平期间连续输出 | 1 | 2 | 0 | FF |
| SYNC边沿触发固定8个脉冲 | 0 | 2 | 2 | 7F |
| SPI写0x13E触发固定8个脉冲 | 0 | 2 | 3 | 7F |
| 调试连续SYSREF | 0 | 3 | 0 | FF |

---

## 11. 调试注意事项

1. ILA采样时钟与SYSREF异步时，高电平宽度可能在相邻整数采样周期之间变化。这不一定表示LMK04828输出异常。
2. 精确检查SYSREF频率、占空比和通道间偏差时，应使用示波器直接测量差分输出。
3. 确认各路输出格式与硬件端接匹配，例如LVDS和LVPECL不能混用相同端接方式。
4. 多路SYSREF在芯片内部同步，不代表板级到达时间完全相同；PCB走线、输出格式和接收端缓冲器都会引入偏差。
5. 连续SYSREF适合调试，但长期连续输出可能增加对设备时钟的串扰。正常JESD204B系统通常只在初始化阶段发送需要的SYSREF。

---

## 12. 总结

LMK04828的SYNC管脚可能同时进入普通SYNC路径和SYSREF Request路径。工程配置的关键是避免两条路径互相干扰。

对于当前需求，推荐组合为：

```text
0x139 = 0x02
0x140 = 0x80
0x143 = 0x10
0x144 = 0xFF
0x16A = 0x60
```

该组合实现：

- SYNC高电平期间连续输出SYSREF；
- SYNC拉低后完整停止；
- SYSREF频率不受普通SYNC路径干扰；
- 所有DCLK保持连续运行。
