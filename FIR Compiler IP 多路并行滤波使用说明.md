# FIR Compiler IP 多路并行滤波使用说明

本文基于当前 Vivado 工程整理，目标是使用 Xilinx FIR Compiler IP 实现 1GSPS IQ 数据流的多路并行 FIR 滤波。当前工程采用 250MHz 时钟，每拍输入 4 个连续 IQ 样点，等效采样率为 1000MSPS。

## 1. 当前工程配置

工程路径：

```text
D:/Codex/20260805_fpga_dsp
```

Vivado 工程：

```text
D:/Codex/20260805_fpga_dsp/vivado_project/fir_iq_4lane_proj.xpr
```

当前 FIR Compiler IP 关键参数：

```text
Clock_Frequency  = 250 MHz
Sample_Frequency = 1000 MHz
Number_Paths     = 1
Data_Width       = 16
Output_Width     = 32
Coefficient_Width = 16
```

当前结构：

```text
I 路 FIR Compiler × 1
Q 路 FIR Compiler × 1
```

每个 FIR Compiler IP 的端口宽度：

```text
s_axis_data_tdata = 64 bit  = 4 × 16-bit input samples
m_axis_data_tdata = 128 bit = 4 × 32-bit output samples
```

也就是说，一个 250MHz 时钟周期内输入 4 个连续样点：

```text
beat0: x[0],  x[1],  x[2],  x[3]
beat1: x[4],  x[5],  x[6],  x[7]
beat2: x[8],  x[9],  x[10], x[11]
...
```

这才对应连续 1000MSPS FIR 滤波。

## 2. FIR Compiler 关键参数解释

### 2.1 Clock_Frequency

`Clock_Frequency` 是 FIR Compiler IP 的工作时钟频率，单位 MHz。

当前工程：

```text
Clock_Frequency = 250
```

表示 IP 每秒处理 250M 个 AXI beat。

### 2.2 Sample_Frequency

`Sample_Frequency` 是目标输入采样率，单位 MHz。

当前工程：

```text
Sample_Frequency = 1000
```

表示滤波器处理的是 1000MSPS 的连续采样流。

### 2.3 每拍并行样点数

对于 SSR 并行 FIR，FIR Compiler 会根据：

```text
Sample_Frequency / Clock_Frequency
```

自动推导每拍需要处理多少个样点。

当前工程：

```text
1000 / 250 = 4 samples/clock
```

因此每个 FIR Compiler 的输入端口是：

```text
4 × 16 bit = 64 bit
```

输出端口是：

```text
4 × 32 bit = 128 bit
```

### 2.4 Number_Paths 的注意事项

这是最容易用错的参数。

在本工程这种“250MHz 时钟、1000MSPS 连续数据、每拍 4 个连续样点”的场景下：

```text
Number_Paths 必须设为 1
```

不要设为 4。

如果同时设置：

```text
Sample_Frequency = 1000
Clock_Frequency  = 250
Number_Paths     = 4
```

FIR Compiler 会把并行度叠乘，端口会变成：

```text
4 × 4 = 16 samples/clock
```

对应输入端口：

```text
16 × 16 bit = 256 bit
```

这不是当前 4-lane 输入格式，会导致 wrapper、testbench、MATLAB golden 全部语义错位。

## 3. 4-lane IQ 数据格式

当前 wrapper 文件：

```text
D:/Codex/20260805_fpga_dsp/rtl/fir_iq_4lane.sv
```

顶层输入：

```verilog
input logic [LANES*2*IN_W-1:0] s_axis_tdata
```

其中：

```text
LANES = 4
IN_W  = 16
```

所以总输入宽度为：

```text
4 lanes × I/Q × 16 bit = 128 bit
```

packed 顺序约定为：

```text
lane0_i = s_axis_tdata[15:0]
lane0_q = s_axis_tdata[31:16]
lane1_i = s_axis_tdata[47:32]
lane1_q = s_axis_tdata[63:48]
lane2_i = s_axis_tdata[79:64]
lane2_q = s_axis_tdata[95:80]
lane3_i = s_axis_tdata[111:96]
lane3_q = s_axis_tdata[127:112]
```

每拍 4 个 lane 是时间连续样点：

```text
lane0 = x[4k + 0]
lane1 = x[4k + 1]
lane2 = x[4k + 2]
lane3 = x[4k + 3]
```

不是 4 个独立降采样通道。

## 4. I/Q FIR 实例化方式

FIR Compiler 是实系数 FIR。对于复数 IQ 信号，当前工程使用两个相同系数的 FIR Compiler：

```text
fir_compiler_i: 滤 I
fir_compiler_q: 滤 Q
```

两路共用：

```text
aclk
aresetn
AXI valid/ready 控制
同一组 FIR 系数
```

这样等价于对复数信号：

```text
y[n] = FIR(real(x[n])) + j * FIR(imag(x[n]))
```

## 5. MATLAB 系数和测试向量生成

MATLAB 脚本：

```text
D:/Codex/20260805_fpga_dsp/matlab/generate_fir_assets.m
```

滤波器规格：

```text
Fs    = 1000 MHz
Fpass = 200 MHz
Fstop = 300 MHz
Apass = 0.1 dB
Astop = 60 dB
```

测试频点：

```text
±50 MHz
±100 MHz
±200 MHz
±250 MHz
±400 MHz
```

当前 FIR 设计结果：

```text
38 taps
16-bit signed coefficients
```

生成文件：

```text
D:/Codex/20260805_fpga_dsp/data/fir_coeff_q15.coe
D:/Codex/20260805_fpga_dsp/data/fir_coeff_q15.hex
D:/Codex/20260805_fpga_dsp/data/iq_input_4lane.mem
D:/Codex/20260805_fpga_dsp/data/iq_golden_4lane.mem
D:/Codex/20260805_fpga_dsp/data/iq_input_complex.csv
D:/Codex/20260805_fpga_dsp/data/iq_golden_complex.csv
```

golden 必须按连续 1GSPS FIR 生成：

```matlab
yi = filter(bq, 1, xi);
yq = filter(bq, 1, xq);
```

不要按每个 lane 独立滤波生成：

```matlab
% 错误用途，除非 IP 被配置成独立 path 模型
idx = lane:num_lanes:num_samples;
yi(idx) = filter(bq, 1, xi(idx));
```

当前工程要验证的是连续采样流 FIR，不是 4 个子序列各自滤波。

## 6. 仿真流程

重新生成 MATLAB 数据：

```powershell
matlab -batch "cd('D:\Codex\20260805_fpga_dsp'); addpath('matlab'); generate_fir_assets"
```

运行 Vivado xsim：

```powershell
C:\Xilinx\Vivado\2022.1\bin\vivado.bat -mode batch -source scripts\run_sim.tcl
```

通过标志：

```text
PASS: 1024 beats checked, max_abs_err=0
```

仿真 testbench：

```text
D:/Codex/20260805_fpga_dsp/tb/tb_fir_iq_4lane.sv
```

仿真输出捕获：

```text
D:/Codex/20260805_fpga_dsp/data/iq_output_4lane.mem
```

## 7. 频谱绘图

MATLAB 绘图脚本：

```text
D:/Codex/20260805_fpga_dsp/matlab/plot_iq_spectra.m
```

运行：

```powershell
matlab -batch "cd('D:\Codex\20260805_fpga_dsp'); addpath('matlab'); plot_iq_spectra"
```

输出文件：

```text
D:/Codex/20260805_fpga_dsp/assets/fir_compiler_multilane_spectrum.svg
D:/Codex/20260805_fpga_dsp/data/iq_output_complex.csv
```

当前工程最后一次正确配置下生成的输入/输出频谱如下：

![Input and output IQ spectrum](assets/fir_compiler_multilane_spectrum.svg)

期望频谱表现：

```text
±50 MHz   保留
±100 MHz  保留
±200 MHz  通带边缘附近保留
±250 MHz  过渡带，被部分压制
±400 MHz  阻带，被明显滤除
```

## 8. 常见错误和排查

### 8.1 仿真 PASS 但频谱不对

这种情况通常说明 golden 模型和错误 IP 行为一致，但不符合系统目标。

检查：

```text
Sample_Frequency
Clock_Frequency
Number_Paths
端口宽度
golden 是否连续卷积
```

### 8.2 端口宽度突然变成 256/512 bit

说明并行度被叠乘了。

例如：

```text
Sample_Frequency = 1000
Clock_Frequency  = 250
Number_Paths     = 4
```

会得到：

```text
16 samples/clock
I 路输入 256 bit
I 路输出 512 bit
```

对于当前 4-lane 设计，这是错误配置。

### 8.3 Sample_Frequency 设不进 1000 MHz

可能是器件资源或 DSP column 限制。

之前在 `xc7z020clg400-1` 上，38-tap、16-bit、1GSPS SSR FIR 会报资源限制。换到更大的器件后可以通过。

当前工程使用：

```text
xcvu9p-flga2104-2-i
```

### 8.4 lane 顺序错误

如果低位/高位 lane 顺序弄反，仿真会出现大量 mismatch。

当前约定：

```text
bus 低位 = 时间最早样点
lane0 = x[4k+0]
lane1 = x[4k+1]
lane2 = x[4k+2]
lane3 = x[4k+3]
```

MATLAB 写 `.mem` 时，因为 `$readmemh` 会把文本最左侧放到 packed bus 高位，所以文本文件里需要按高位到低位写：

```text
lane3_q lane3_i lane2_q lane2_i lane1_q lane1_i lane0_q lane0_i
```

这对应读入后：

```text
低位仍是 lane0_i
```

### 8.5 I/Q 顺序错误

当前 packed bus 低位字段是 I，再往高位是 Q：

```text
laneN_i
laneN_q
```

但 `.mem` 文本为了配合 `$readmemh`，每个 lane 写出时是：

```text
Q, I
```

这样读进 packed bus 后，低位才会是 I。

## 9. 推荐配置模板

对于“250MHz 时钟、4 样点/拍、1GSPS 连续 FIR”：

```text
Filter_Type       = Single_Rate
Clock_Frequency   = 250
Sample_Frequency  = 1000
Number_Paths      = 1
Data_Width        = 16
Data_Sign         = Signed
Coefficient_Width = 16
Coefficient_Sign  = Signed
Output_Rounding_Mode = Full_Precision
Output_Width      = 32
Has_ARESETn       = true
M_DATA_Has_TREADY = true
```

端口宽度应检查为：

```text
s_axis_data_tdata = 64 bit
m_axis_data_tdata = 128 bit
```

如果不是这个宽度，说明 IP 配置和 4-lane 系统接口不一致。

## 10. 最终结论

使用 FIR Compiler 做多路并行滤波时，最重要的是区分：

```text
Sample_Frequency / Clock_Frequency 推导出的 SSR 并行度
```

和：

```text
Number_Paths
```

对于当前目标，4 路并行不是通过 `Number_Paths=4` 实现，而是通过：

```text
Sample_Frequency = 1000
Clock_Frequency  = 250
Number_Paths     = 1
```

让 FIR Compiler 自动生成 4 samples/clock 的 SSR 接口。

`Number_Paths=4` 会额外增加 path 并行度，导致端口宽度和数据语义都不再匹配当前工程。
