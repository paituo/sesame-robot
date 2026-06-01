# Sesame × xiaozhi-esp32 融合方案：基于 ESP32-S3N16R8 的 AI 机器人

> 分析日期：2026-06-01
> 目标芯片：ESP32-S3N16R8（16MB Flash + 8MB PSRAM）
> 基座项目：xiaozhi-esp32
> 功能来源：Sesame Robot

---

## 第一部分：YC Office Hours 产品分析

### 问题 1：痛点是什么？

Sesame 是一个精巧的四足机器人，但它是个"哑巴"——没有语音交互，没有 AI 理解能力。用户只能通过 Web 界面或手柄控制它做预设动作。机器人无法理解"跳个舞"或"过来"这样的自然语言指令。

具体痛点：
- **谁感受到**：Sesame 机器人用户、创客、STEM 教育者
- **频率**：每次使用都面对——机器人只能做遥控玩具的事
- **今天的变通**：用手机 Web 页面点按钮，或用 Python 脚本发 HTTP 请求
- **代价**：交互方式原始，无法实现"对话式控制"，机器人缺乏"灵魂"

### 问题 2：谁具体有这个痛？

- **创客/Maker**：技术能力强，想要 AI+硬件的完整体验
- **STEM 教育者**：需要能对话的机器人来教学
- **xiaozhi-esp32 社区用户**：有 AI 语音能力但没有物理身体
- **不是所有人**——这需要硬件动手能力

### 问题 3：最小的什么能让他们说"谢谢"？

一个能听懂"走两步"、"跳个舞"、"挥手"的 Sesame 机器人。用户说一句话，机器人就执行对应动作。这就是最小可交付物。

2 周内可交付：在 xiaozhi-esp32 中添加 sesame-robot 板型，注册 MCP 工具，让 LLM 能调用 Sesame 的动作。

### 问题 4：已经存在什么？

- **Sesame 原版**：有身体没大脑，Arduino 单体架构
- **xiaozhi-esp32 Otto Robot**：有大脑有身体，但 Otto 是双足机器人，舵机架构完全不同（4+2 舵机 vs Sesame 的 8 舵机四足）
- **差距**：没有任何产品同时具备 Sesame 的四足运动能力和 xiaozhi 的 AI 语音能力

### 问题 5：风险是什么？

| 风险类型 | 具体风险 | 等级 |
|---------|---------|------|
| 技术 | ESP32-S3N16R8 的 8 路舵机 PWM + I2S 音频 + I2C OLED 同时运行，GPIO 资源竞争 | 🟡 湖泊 |
| 技术 | 舵机运动期间音频播放的实时性保障 | 🟡 湖泊 |
| 技术 | 8 路舵机瞬时电流（峰值 8×500mA=4A）与音频功放的电源竞争 | 🟠 需验证 |
| 市场 | 四足 AI 机器人是否有人买单 | 🟢 小众但确定 |
| 时机 | ESP32-S3 生态成熟，PSRAM 充足，正是好时机 | 🟢 有利 |

### 问题 6：10 星版本是什么？

一个能看、能听、能说话、能走、能表达情绪的 AI 伙伴。LLM 理解用户意图后自主编排动作序列——不是简单的命令映射，而是 AI 即兴创作动作。用户说"给我表演一段"，AI 根据当前情绪和场景，自己设计一套动作组合+表情变化+语音旁白。这是从"遥控玩具"到"AI 伙伴"的质变。

---

## 产品简报

**问题：** 机器人有身体没大脑，AI 有大脑没身体
**用户：** 想要 AI 交互式机器人的创客和 STEM 教育者
**今天：** Sesame 用 Web 遥控，xiaozhi 只能说话不能动
**切入点：** 在 xiaozhi-esp32 上添加 Sesame 板型，让 LLM 通过 MCP 控制四足运动
**风险：** GPIO 资源分配和电源管理是核心技术挑战
**愿景：** AI 自主编排动作+表情+语音的自主机器人

## 建议

**通过** — xiaozhi-esp32 已有 Otto Robot 先例证明架构可行，Sesame 的 8 舵机四足是增量式扩展而非架构突破。GPIO 映射是可解的工程问题。

---

## 第二部分：ESP32-S3N16R8 硬件能力分析

### 芯片规格

| 参数 | ESP32-S3N16R8 | 备注 |
|------|--------------|------|
| CPU | Xtensa LX7 双核 240MHz | 足够运行 xiaozhi 全栈 |
| Flash | 16MB (Quad SPI) | OTA 分区 + 资源分区充足 |
| PSRAM | 8MB (Octal SPI) | 音频缓冲、LVGL 帧缓冲充裕 |
| GPIO | 45 个可用 GPIO | 需仔细分配 |
| ADC | 2 × 12-bit, 20 通道 | 电池检测 |
| I2C | 2 个 I2C 控制器 | OLED + 可能的传感器 |
| I2S | 2 个 I2S 控制器 | 麦克风 + 扬声器 |
| LEDC PWM | 8 通道 | 8 路舵机完美匹配 |
| SPI | 1 个 SPI (GPSPI) | LCD 显示 |
| USB OTG | 1 个 | 调试/供电 |
| Camera DVP | 支持 | 可选摄像头 |

### 关键约束

1. **LEDC PWM 通道**：ESP32-S3 有 8 个 LEDC 通道，Sesame 恰好需要 8 路舵机。这意味着 LEDC 通道全部用于舵机，不能用于其他 PWM 用途（如 LCD 背光需要另寻方案）。

2. **GPIO 0-19 被 Flash/PSRAM 占用**：ESP32-S3N16R8 使用 Octal PSRAM，GPIO 33-37 被占用。实际可用 GPIO 约 38 个。

3. **I2S 与舵机不冲突**：I2S 使用独立的 GPIO，与 LEDC PWM 无资源竞争。

4. **电源**：8 路舵机峰值电流约 4A，音频功放约 1A，ESP32-S3 约 0.3A。总峰值 5.3A。需要 5V/3A 以上电源，建议 USB-C PD 或独立 2S 电池+降压。

---

## 第三部分：Sesame 固件代码深度分析

### 3.1 舵机系统

**8 路舵机命名与物理映射**：

```
ServoName 枚举：
  R1=0  右前上关节（髋关节）
  R2=1  右前下关节（膝关节）
  L1=2  左前上关节（髋关节）
  L2=3  左前下关节（膝关节）
  R4=4  右后上关节（髋关节）  ← 注意：R4 不是 R3
  R3=5  右后下关节（膝关节）  ← 注意：R3 不是 R4
  L3=6  左后上关节（髋关节）
  L4=7  左后下关节（膝关节）
```

**当前引脚映射（S2 Mini）**：
```
servoPins[8] = {1, 2, 4, 6, 8, 10, 13, 14}
即 R1=GPIO1, R2=GPIO2, L1=GPIO4, L2=GPIO6, R4=GPIO8, R3=GPIO10, L3=GPIO13, L4=GPIO14
```

**Distro Board V3 引脚映射**：
```
servoPins[8] = {4, 5, 6, 7, 10, 11, 12, 13}
即 R1=GPIO4, R2=GPIO5, L1=GPIO6, L2=GPIO7, R4=GPIO10, R3=GPIO11, L3=GPIO12, L4=GPIO13
```

**Subtrim 系统**：
- `int8_t servoSubtrim[8]`：每路舵机的角度偏移（-90 到 +90）
- 在 `setServoAngle()` 中应用：`constrain(angle + servoSubtrim[channel], 0, 180)`
- 通过串口 CLI 调整，但**不持久化**（重启丢失）
- xiaozhi-esp32 的 Otto 使用 NVS 持久化 trim 值，这是更好的设计

**PWM 参数**：
- 频率：50Hz（舵机标准）
- 脉宽范围：732-2929μs（对应 0-180°）
- 电机电流延迟：20ms（`motorCurrentDelay`），防止多路舵机同时动作时过流

### 3.2 运动序列系统

**15+ 预定义动作**，分为三类：

**A. 持续运动（需要 pressingCheck 中断）**：
| 动作 | 命令 | 帧数/周期 | 关键特征 |
|------|------|----------|---------|
| 前进 | forward | walkCycles×7帧 | 交替步态，pressingCheck 每帧检查 |
| 后退 | backward | walkCycles×7帧 | 前进的逆序 |
| 左转 | left | walkCycles×8帧 | 两组腿交替 |
| 右转 | right | walkCycles×8帧 | 左转的镜像 |

**B. 表演动作（固定帧数，自动结束）**：
| 动作 | 命令 | 帧数 | 特征 |
|------|------|------|------|
| 挥手 | wave | 1+4循环 | L3 舵机摆动 |
| 跳舞 | dance | 5循环 | R4/R3/L3/L4 交替 |
| 游泳 | swim | 4循环 | R1/R2/L1/L2 交替 |
| 指向 | point | 1帧+2s保持 | 静态造型 |
| 俯卧撑 | pushup | 4循环 | L3/R3 上下 |
| 鞠躬 | bow | 1帧+3s保持 | 全关节前倾 |
| 卖萌 | cute | 5循环 | R4/L4 交替 |
| 诡异 | freaky | 3循环 | R3 抖动 |
| 蠕虫 | worm | 5循环 | R3/L3/R4/L4 波浪 |
| 握手 | shake | 5循环 | R4/L4 交替 |
| 耸肩 | shrug | 1帧+1.5s | R3/R4/L3/L4 上提 |
| 装死 | dead | 1帧 | 腿部 90° 塌下 |
| 螃蟹 | crab | 5循环 | 侧向移动 |

**C. 静态姿势**：
| 姿势 | 角度 |
|------|------|
| rest | 全部 90° |
| stand | R1=135, R2=45, L1=45, L2=135, R4=0, R3=180, L3=0, L4=180 |

**关键设计细节**：
- `pressingCheck(cmd, ms)` 函数：在运动帧间检查 `currentCommand` 是否变化，实现"松手即停"
- `delayWithFace(ms)` 函数：在延迟期间继续更新表情动画和 Web 服务器，避免系统卡死
- `frameDelay`（默认 100ms）和 `walkCycles`（默认 10）是可调参数

### 3.3 表情系统

**OLED 显示**：
- 芯片：SSD1306，128×64，I2C 地址 0x3C
- I2C 引脚（S2 Mini）：SDA=GPIO33, SCL=GPIO35
- I2C 引脚（Distro V3）：SDA=GPIO8, SCL=GPIO9

**表情动画模式**：
```
FACE_ANIM_LOOP      = 循环播放
FACE_ANIM_ONCE      = 播放一次后停止
FACE_ANIM_BOOMERANG = 来回播放
```

**表情列表**（通过 FACE_LIST 宏定义）：
- 运动表情：walk, rest, swim, dance, wave, point, stand, cute, pushup, freaky, bow, worm, shake, shrug, dead, crab
- 空闲表情：idle, idle_blink
- 对话表情：happy, talk_happy, sad, talk_sad, angry, talk_angry, surprised, talk_surprised, sleepy, talk_sleepy, love, talk_love, excited, talk_excited, confused, talk_confused, thinking, talk_thinking

**表情帧率**：
- 大部分运动表情：1 FPS
- idle_blink：7 FPS
- point：5 FPS
- dead：2 FPS

**空闲行为**：
- 3-7 秒随机间隔触发眨眼
- 30% 概率双眨眼
- 30 秒无操作显示 WiFi 信息滚动

### 3.4 WiFi/Web 系统

**WiFi 模式**：
- AP 模式：SSID "Sesame-Controller"，密码 "12345678"
- 可选 Station 模式：连接家庭 WiFi
- 支持 AP+STA 双模式

**Web 服务器路由**：
| 路由 | 方法 | 功能 |
|------|------|------|
| / | GET | 主控制页面（Captive Portal） |
| /cmd | GET | 命令控制（pose/go/stop/motor 参数） |
| /getSettings | GET | 获取设置 JSON |
| /setSettings | GET | 修改设置 |
| /api/status | GET | 获取机器人状态 |
| /api/command | POST | JSON 格式命令（支持 face+command） |

**Captive Portal**：DNS 劫持所有域名到 ESP32 IP，自动弹出控制页面

### 3.5 串口 CLI

支持命令：
- `0-7 <angle>` — 设置单路舵机角度
- `all <angle>` — 设置所有舵机角度
- `subtrim/st [motor] [value]` — 设置 subtrim
- `subtrim/st save` — 打印 subtrim 值（不持久化）
- `subtrim/st reset` — 重置所有 subtrim
- `rn wf/wb/tl/tr/rs/st/wv/dn/sw/pt/pu/bw/ct/fk/wm/sk/sg/dd/cb` — 快捷动作

---

## 第四部分：xiaozhi-esp32 Otto Robot 深度分析

### 4.1 Otto 架构（Sesame 融合的参考模板）

```
OttoRobot (继承 WifiBoard)
├── OttoController          ← 运动控制器（独立任务+队列）
│   ├── Otto                ← 舵机底层驱动（Oscillator 类）
│   ├── ActionTask          ← FreeRTOS 独立任务
│   ├── action_queue_       ← 动作队列（10 深度）
│   └── RegisterMcpTools()  ← MCP 工具注册
├── OttoEmojiDisplay        ← 表情显示（LVGL + LCD）
├── WebSocketControlServer  ← WebSocket 实时控制
├── PowerManager            ← 电池管理
├── Camera                  ← 可选摄像头
└── NoAudioCodec            ← I2S 音频
```

### 4.2 Otto 的舵机系统

**6 路舵机**（Otto 是双足机器人）：
```
LEFT_LEG, RIGHT_LEG    ← 腿部
LEFT_FOOT, RIGHT_FOOT  ← 脚部
LEFT_HAND, RIGHT_HAND  ← 手部（可选）
```

**Oscillator 类**（正弦波驱动）：
- 使用 ESP-IDF LEDC 驱动（不是 Arduino Servo 库）
- 支持正弦振荡运动：`amplitude * sin(phase + phase0) + offset`
- 可设置周期、相位差、振幅
- 支持速度限制（diff_limit_）防止舵机过快运动

**Otto 预定义动作**：
Walk, Turn, Jump, Swing, Moonwalker, Bend, ShakeLeg, UpDown, TiptoeSwing, Jitter, AscendingTurn, Crusaito, Flapping, WhirlwindLeg, Sit, Showcase, Home, HandsUp, HandsDown, HandWave, Windmill, Takeoff, Fitness, Greeting, Shy, RadioCalisthenics, MagicCircle

### 4.3 MCP 工具系统（关键集成点）

Otto 注册了以下 MCP 工具：

| 工具名 | 功能 | 参数 |
|--------|------|------|
| self.otto.action | 执行预定义动作 | action, steps, speed, direction, amount, arm_swing |
| self.otto.servo_sequences | AI 自定义动作编程 | sequence (JSON) |
| self.otto.stop | 停止所有动作 | 无 |
| self.otto.set_trim | 校准舵机 | servo_type, trim_value |
| self.otto.get_trims | 获取校准值 | 无 |
| self.otto.get_status | 获取运动状态 | 无 |
| self.battery.get_level | 获取电池电量 | 无 |
| self.otto.get_ip | 获取 WiFi IP | 无 |

**servo_sequences 的 JSON 格式**：
```json
{
  "a": [                           // 动作数组
    {
      "s": {"ll":90, "rl":90},     // 舵机位置
      "v": 1000                     // 移动速度(ms)
    },
    {
      "osc": {                      // 振荡器模式
        "a": {"ll":30, "rl":30},    // 振幅
        "o": {"ll":90, "rl":90},    // 中心角度
        "ph": {"rl":180},           // 相位差
        "p": 500,                   // 周期(ms)
        "c": 5.0                    // 周期数
      }
    }
  ],
  "d": 500                          // 序列间延迟(ms)
}
```

### 4.4 动作队列与任务系统

```cpp
// OttoController 使用 FreeRTOS 任务 + 队列
xTaskCreate(ActionTask, "otto_action", 1024*3, this, configMAX_PRIORITIES-1, &action_task_handle_);
action_queue_ = xQueueCreate(10, sizeof(OttoActionParams));

// 动作在独立任务中执行，不阻塞主循环
while (true) {
    if (xQueueReceive(action_queue_, &params, pdMS_TO_TICKS(1000)) == pdTRUE) {
        // 执行动作...
    }
}
```

**对比 Sesame 的阻塞式设计**：
- Sesame：动作在 `loop()` 中同步执行，`delayWithFace()` 勉强维持响应
- Otto：动作在独立任务中异步执行，主循环完全不受影响

### 4.5 Trim 持久化

```cpp
// Otto 使用 NVS (Non-Volatile Storage) 持久化 trim 值
Settings settings("otto_trims", true);
settings.SetInt("left_leg", left_leg);
// 重启后自动加载
int left_leg = settings.GetInt("left_leg", 0);
```

**对比 Sesame**：Sesame 的 subtrim 不持久化，每次重启需重新设置。Otto 的方案更优。

---

## 第五部分：Sesame → xiaozhi-esp32 融合方案

### 5.1 架构设计

```
xiaozhi-esp32/main/
├── boards/
│   └── sesame-robot/              ← 新增板型目录
│       ├── sesame_robot.cc        ← 板级初始化（继承 WifiBoard）
│       ├── sesame_robot.h
│       ├── sesame_controller.cc   ← 运动控制器（参考 OttoController）
│       ├── sesame_controller.h
│       ├── sesame_movements.cc     ← 8 舵机运动序列（从 Sesame 迁移）
│       ├── sesame_movements.h
│       ├── sesame_oscillator.cc   ← 8 路舵机驱动（扩展 Oscillator）
│       ├── sesame_oscillator.h
│       ├── sesame_face_display.cc ← OLED 表情显示
│       ├── sesame_face_display.h
│       ├── config.h               ← ESP32-S3N16R8 引脚配置
│       └── config.json            ← 板型元数据
├── device_state.h                 ← 扩展状态
│   + kDeviceStateMoving           ← 新增运动状态
├── mcp_server.cc                  ← 无需修改（工具在 Controller 中注册）
└── application.cc                 ← 扩展事件处理
    + MAIN_EVENT_MOVEMENT_COMMAND  ← 新增运动事件
```

### 5.2 ESP32-S3N16R8 引脚分配方案

#### 资源需求清单

| 功能 | 引脚数 | 接口 | 备注 |
|------|--------|------|------|
| 8× 舵机 PWM | 8 | LEDC | 全部 8 通道 |
| I2S 麦克风 | 3 | I2S0 | BCLK, WS, DIN |
| I2S 扬声器 | 3 | I2S0 | BCLK, WS, DOUT |
| I2C OLED | 2 | I2C0 | SDA, SCL |
| 按钮 | 1 | GPIO | BOOT 按钮 |
| 电池 ADC | 1 | ADC1 | 电压检测 |
| 充电检测 | 1 | GPIO | 数字输入 |
| LCD 背光 | 1 | GPIO/RMT | LEDC 通道已用完 |

**总计**：约 20 个 GPIO，ESP32-S3 有 38+ 可用 GPIO，资源充足。

#### 推荐引脚分配

```cpp
constexpr HardwareConfig SESAME_S3_CONFIG = {
    // 电源管理
    .power_charge_detect_pin = GPIO_NUM_21,
    .power_adc_unit = ADC_UNIT_2,
    .power_adc_channel = ADC_CHANNEL_3,

    // 8 路舵机（使用 LEDC PWM）
    // Sesame 命名：R1, R2, L1, L2, R4, R3, L3, L4
    .servo_pins = {
        GPIO_NUM_4,   // R1 - 右前上
        GPIO_NUM_5,   // R2 - 右前下
        GPIO_NUM_6,   // L1 - 左前上
        GPIO_NUM_7,   // L2 - 左前下
        GPIO_NUM_15,  // R4 - 右后上
        GPIO_NUM_16,  // R3 - 右后下
        GPIO_NUM_17,  // L3 - 左后上
        GPIO_NUM_18,  // L4 - 左后下
    },

    // I2S 音频（全双工，共用 I2S0）
    .audio_input_sample_rate = 16000,
    .audio_output_sample_rate = 24000,
    .audio_use_simplex = false,
    .audio_i2s_gpio_ws   = GPIO_NUM_40,
    .audio_i2s_gpio_bclk = GPIO_NUM_42,
    .audio_i2s_gpio_din  = GPIO_NUM_41,   // 麦克风数据
    .audio_i2s_gpio_dout = GPIO_NUM_39,   // 扬声器数据

    // I2C OLED（SSD1306 128×64）
    .i2c_sda_pin = GPIO_NUM_8,
    .i2c_scl_pin = GPIO_NUM_9,

    // LCD 背光（使用 RMT 外设代替 LEDC，因为 LEDC 通道已满）
    .display_backlight_pin = GPIO_NUM_38,

    // 按钮
    .boot_button_pin = GPIO_NUM_0,
};
```

#### 引脚冲突分析

| GPIO | 用途 | 冲突检查 |
|------|------|---------|
| 0 | BOOT 按钮 | ✅ 标准用法 |
| 4-7 | 舵机 R1/R2/L1/L2 | ✅ 纯 GPIO，无冲突 |
| 8-9 | I2C SDA/SCL | ✅ I2C 外设，不与舵机冲突 |
| 15-18 | 舵机 R4/R3/L3/L4 | ✅ 纯 GPIO，无冲突 |
| 21 | 充电检测 | ✅ 纯 GPIO 输入 |
| 38 | LCD 背光 | ✅ 使用 RMT 驱动 PWM |
| 39 | I2S DOUT | ✅ I2S 外设 |
| 40 | I2S WS | ✅ I2S 外设 |
| 41 | I2S DIN | ✅ I2S 外设 |
| 42 | I2S BCLK | ✅ I2S 外设 |
| 26-32 | 可用扩展 | ✅ 预留（摄像头等） |

**结论：无冲突。** ESP32-S3N16R8 的 GPIO 资源完全满足 Sesame 8 舵机 + I2S 音频 + I2C OLED 的需求。

### 5.3 SesameController 设计

参考 OttoController，但适配 8 舵机四足架构：

```cpp
class SesameController {
private:
    // 8 路舵机振荡器
    Oscillator servos_[8];
    TaskHandle_t action_task_handle_ = nullptr;
    QueueHandle_t action_queue_;
    bool is_action_in_progress_ = false;

    // Sesame 特有的舵机命名
    enum ServoIndex {
        R1 = 0, R2 = 1, L1 = 2, L2 = 3,
        R4 = 4, R3 = 5, L3 = 6, L4 = 7
    };

    struct SesameActionParams {
        int action_type;
        int steps;
        int speed;
        int direction;
        char servo_sequence_json[768];  // 8 舵机需要更大缓冲
    };

    enum ActionType {
        ACTION_WALK = 1,
        ACTION_WALK_BACKWARD = 2,
        ACTION_TURN_LEFT = 3,
        ACTION_TURN_RIGHT = 4,
        ACTION_WAVE = 10,
        ACTION_DANCE = 11,
        ACTION_SWIM = 12,
        ACTION_POINT = 13,
        ACTION_PUSHUP = 14,
        ACTION_BOW = 15,
        ACTION_CUTE = 16,
        ACTION_FREAKY = 17,
        ACTION_WORM = 18,
        ACTION_SHAKE = 19,
        ACTION_SHRUG = 20,
        ACTION_DEAD = 21,
        ACTION_CRAB = 22,
        ACTION_REST = 30,
        ACTION_STAND = 31,
        ACTION_HOME = 32,
        ACTION_SERVO_SEQUENCE = 100,
    };

    // 从 Sesame 迁移的运动序列
    void RunWalkForward();
    void RunWalkBackward();
    void RunTurnLeft();
    void RunTurnRight();
    void RunWave();
    void RunDance();
    // ... 其他动作

    // 从 NVS 加载 trim
    void LoadTrimsFromNVS();

public:
    SesameController(const gpio_num_t servo_pins[8]);
    void RegisterMcpTools();
};
```

### 5.4 MCP 工具设计

Sesame 专用 MCP 工具（在 SesameController::RegisterMcpTools 中注册）：

```cpp
void SesameController::RegisterMcpTools() {
    auto& mcp = McpServer::GetInstance();

    // 1. 预定义动作工具
    mcp.AddTool("self.sesame.action",
        "执行 Sesame 四足机器人动作。"
        "action: 动作名称；"
        "steps: 步数(1-20)；speed: 速度(50-3000ms，越小越快)；"
        "direction: 方向(1=前进/左转，-1=后退/右转)；"
        "移动动作：walk(前进), backward(后退), left(左转), right(右转)；"
        "表演动作：wave(挥手), dance(跳舞), swim(游泳), point(指向), "
        "pushup(俯卧撑), bow(鞠躬), cute(卖萌), freaky(诡异), "
        "worm(蠕虫), shake(握手), shrug(耸肩), dead(装死), crab(螃蟹)；"
        "姿势：rest(休息), stand(站立), home(复位)",
        PropertyList({
            Property("action", kPropertyTypeString, "stand"),
            Property("steps", kPropertyTypeInteger, 5, 1, 20),
            Property("speed", kPropertyTypeInteger, 100, 50, 3000),
            Property("direction", kPropertyTypeInteger, 1, -1, 1),
        }),
        [this](const PropertyList& props) -> ReturnValue {
            // 执行动作...
        });

    // 2. 自定义舵机序列工具（8 舵机版本）
    mcp.AddTool("self.sesame.servo_sequences",
        "AI 自定义四足动作编程。8 路舵机："
        "r1(右前上), r2(右前下), l1(左前上), l2(左前下), "
        "r4(右后上), r3(右后下), l3(左后上), l4(左后下)；"
        "角度范围 0-180，90=中间位置",
        PropertyList({
            Property("sequence", kPropertyTypeString,
                "{\"a\":[{\"s\":{\"r1\":90,\"r2\":90,\"l1\":90,\"l2\":90,"
                "\"r4\":90,\"r3\":90,\"l3\":90,\"l4\":90},\"v\":1000}]}")
        }),
        [this](const PropertyList& props) -> ReturnValue {
            // 执行序列...
        });

    // 3. 停止工具
    mcp.AddTool("self.sesame.stop",
        "立即停止所有动作并复位",
        PropertyList(),
        [this](const PropertyList& props) -> ReturnValue {
            // 停止...
        });

    // 4. Trim 校准工具
    mcp.AddTool("self.sesame.set_trim",
        "校准舵机位置。servo: r1/r2/l1/l2/r4/r3/l3/l4; trim: -50到50度",
        PropertyList({
            Property("servo", kPropertyTypeString, "r1"),
            Property("trim", kPropertyTypeInteger, 0, -50, 50),
        }),
        [this](const PropertyList& props) -> ReturnValue {
            // 设置 trim...
        });

    // 5. 状态查询
    mcp.AddTool("self.sesame.get_status",
        "获取机器人状态",
        PropertyList(),
        [this](const PropertyList& props) -> ReturnValue {
            return is_action_in_progress_ ? "moving" : "idle";
        });

    // 6. 表情控制
    mcp.AddTool("self.sesame.set_face",
        "设置机器人表情。可用表情：happy, sad, angry, surprised, "
        "sleepy, love, excited, confused, thinking, idle, default",
        PropertyList({
            Property("face", kPropertyTypeString, "happy"),
        }),
        [this](const PropertyList& props) -> ReturnValue {
            // 设置表情...
        });
}
```

### 5.5 表情系统迁移

**Sesame 原版**：SSD1306 OLED + Adafruit_GFX + 位图数组
**xiaozhi-esp32 方案**：两种选择

**方案 A：保留 OLED（推荐用于低成本场景）**
- 实现 `SesameFaceDisplay` 继承 `Display` 基类
- 使用 ESP-IDF I2C 驱动替代 Adafruit_SSD1306
- 将 face-bitmaps.h 中的位图数据转换为 C 数组
- 表情与 LLM emotion 输出对接：LLM 返回 emotion → 自动切换表情

**方案 B：升级 LCD（推荐用于完整体验）**
- 参考 OttoEmojiDisplay，使用 SPI LCD + LVGL
- 支持彩色表情、GIF 动画
- 需要 SPI 引脚（MOSI, CLK, DC, RST, CS）
- 更好的视觉效果，但成本更高

**建议**：初期使用方案 A（OLED），与 Sesame 原版硬件兼容。后续可扩展方案 B。

### 5.6 状态机扩展

```cpp
// device_state.h 新增状态
enum DeviceState {
    kDeviceStateIdle,        // 空闲
    kDeviceStateListening,   // 听取语音
    kDeviceStateSpeaking,    // 说话中
    kDeviceStateMoving,      // ← 新增：运动中
    kDeviceStateAnimating,   // ← 新增：表演动作中
    // ...
};

// 合法状态转换
// kDeviceStateIdle → kDeviceStateMoving      (开始运动)
// kDeviceStateMoving → kDeviceStateIdle       (运动完成)
// kDeviceStateListening → kDeviceStateMoving  (语音触发运动)
// kDeviceStateSpeaking → kDeviceStateMoving   (说完话后运动)
// kDeviceStateMoving → kDeviceStateSpeaking   (运动中说话)
```

### 5.7 动作序列迁移映射

Sesame 动作 → xiaozhi-esp32 实现：

| Sesame 动作 | 迁移方式 | 实现位置 |
|------------|---------|---------|
| runRestPose() | 直接迁移 | SesameController::RunRest() |
| runStandPose() | 直接迁移 | SesameController::RunStand() |
| runWalkPose() | 重构为非阻塞 | SesameController::RunWalkForward() |
| runWalkBackward() | 重构为非阻塞 | SesameController::RunWalkBackward() |
| runTurnLeft() | 重构为非阻塞 | SesameController::RunTurnLeft() |
| runTurnRight() | 重构为非阻塞 | SesameController::RunTurnRight() |
| runWavePose() | 直接迁移 | SesameController::RunWave() |
| runDancePose() | 直接迁移 | SesameController::RunDance() |
| 其他表演动作 | 直接迁移 | SesameController::RunXxx() |

**关键重构**：将 `pressingCheck()` + `delayWithFace()` 的阻塞式设计改为 FreeRTOS 队列 + 任务设计：
- `pressingCheck()` → 检查 `action_queue_` 是否有新动作或停止命令
- `delayWithFace()` → `vTaskDelay(pdMS_TO_TICKS(ms))`，表情更新由独立任务处理

### 5.8 SesameRobot 板级类

```cpp
class SesameRobot : public WifiBoard {
private:
    SesameFaceDisplay* display_;       // OLED 表情显示
    PowerManager* power_manager_;
    Button boot_button_;
    AudioCodec* audio_codec_;
    HardwareConfig hw_config_;

public:
    SesameRobot()
        : boot_button_(GPIO_NUM_0),
          audio_codec_(nullptr) {

        hw_config_ = SESAME_S3_CONFIG;

        // 1. 初始化 I2C（OLED）
        InitializeI2C();

        // 2. 初始化 OLED 显示
        InitializeOledDisplay();

        // 3. 初始化 I2S 音频编解码器
        InitializeAudioCodec();

        // 4. 初始化电源管理
        InitializePowerManager();

        // 5. 初始化按钮
        InitializeButtons();

        // 6. 初始化 Sesame 运动控制器
        InitializeSesameController();
    }

    virtual AudioCodec* GetAudioCodec() override { return audio_codec_; }
    virtual Display* GetDisplay() override { return display_; }

    virtual bool GetBatteryLevel(int& level, bool& charging, bool& discharging) override {
        charging = power_manager_->IsCharging();
        discharging = !charging;
        level = power_manager_->GetBatteryLevel();
        return true;
    }

private:
    void InitializeI2C() {
        i2c_master_bus_config_t i2c_bus_cfg = {
            .i2c_port = I2C_NUM_0,
            .sda_io_num = hw_config_.i2c_sda_pin,
            .scl_io_num = hw_config_.i2c_scl_pin,
            // ...
        };
        i2c_new_master_bus(&i2c_bus_cfg, &i2c_bus_);
    }

    void InitializeOledDisplay() {
        display_ = new SesameFaceDisplay(i2c_bus_, 128, 64, 0x3C);
    }

    void InitializeAudioCodec() {
        audio_codec_ = new NoAudioCodecDuplex(
            hw_config_.audio_input_sample_rate,
            hw_config_.audio_output_sample_rate,
            hw_config_.audio_i2s_gpio_bclk,
            hw_config_.audio_i2s_gpio_ws,
            hw_config_.audio_i2s_gpio_dout,
            hw_config_.audio_i2s_gpio_din);
    }

    void InitializeButtons() {
        boot_button_.OnClick([this]() {
            auto& app = Application::GetInstance();
            if (app.GetDeviceState() == kDeviceStateStarting) {
                EnterWifiConfigMode();
                return;
            }
            app.ToggleChatState();
        });
    }

    void InitializeSesameController() {
        InitializeSesameController(hw_config_);
    }
};

DECLARE_BOARD(SesameRobot);
```

---

## 第六部分：关键技术细节与风险验证

### 6.1 LEDC 通道分配

ESP32-S3 LEDC 控制器规格：
- 8 个通道（0-7）
- 4 个定时器（0-3）
- 通道可绑定任意定时器

**分配方案**：
```
定时器 0: 50Hz（舵机标准频率）
  通道 0 → R1 (GPIO4)
  通道 1 → R2 (GPIO5)
  通道 2 → L1 (GPIO6)
  通道 3 → L2 (GPIO7)
  通道 4 → R4 (GPIO15)
  通道 5 → R3 (GPIO16)
  通道 6 → L3 (GPIO17)
  通道 7 → L4 (GPIO18)

定时器 1: 未使用（留给未来扩展）
```

**LCD 背光替代方案**：
- 方案 1：使用 GPIO 直接控制（开/关）
- 方案 2：使用 RMT 外设生成 PWM
- 方案 3：使用 MCPWM 外设（ESP32-S3 有 2 个 MCPWM）

### 6.2 I2S 与舵机并发

**问题**：I2S 音频流是持续的 DMA 传输，舵机 PWM 也是持续的。两者是否冲突？

**验证**：
- I2S 使用 DMA 通道，不占用 CPU
- LEDC 使用硬件 PWM 生成器，不占用 CPU
- 两者完全独立，无冲突
- 唯一风险：PSRAM 带宽竞争（I2S DMA 从 PSRAM 读取音频数据时可能影响舵机角度更新）
- 缓解：舵机角度存储在 DRAM 中，不使用 PSRAM

### 6.3 电源预算

| 组件 | 典型电流 | 峰值电流 |
|------|---------|---------|
| ESP32-S3 | 200mA | 500mA |
| 8× SG90 舵机（空载） | 80mA×8=640mA | - |
| 8× SG90 舵机（运动） | 200mA×8=1.6A | 500mA×8=4A |
| I2S 扬声器 | 100mA | 500mA |
| OLED | 20mA | 40mA |
| **总计（典型）** | **2.56A** | - |
| **总计（峰值）** | - | **5.04A** |

**建议**：
- USB-C PD 5V/3A 供电：可支持典型负载，运动时需限流
- 2S 14500 电池 + 5V/3A 降压模块：可支持峰值负载
- 软件限流：`motorCurrentDelay` 参数控制舵机切换间隔，避免 8 路同时启动

### 6.4 内存预算

| 组件 | RAM 占用 | PSRAM 占用 |
|------|---------|-----------|
| FreeRTOS 内核 | ~8KB | - |
| WiFi/TLS 栈 | ~40KB | - |
| 音频缓冲 | ~20KB | ~200KB |
| LVGL（如果使用） | - | ~300KB |
| Opus 编解码 | ~30KB | - |
| 舵机控制 | ~2KB | - |
| 表情位图 | ~8KB | - |
| **总计** | **~108KB** | **~500KB** |

ESP32-S3N16R8：内部 SRAM 512KB + PSRAM 8MB。内存充裕。

### 6.5 Flash 分区建议

```
# 16MB Flash 分区表
# Name     Type    SubType  Offset     Size
nvs        data    nvs      0x9000     0x6000
phy_init   data    phy      0xf000     0x1000
factory    app     factory  0x10000    3MB
ota_0      app     ota_0    0x310000   3MB
ota_1      app     ota_1    0x610000   3MB
otadata    data    ota      0x910000   0x2000
assets     data    spiffs   0x912000   6.7MB    ← 表情资源、多语言文件
```

---

## 第七部分：实施路线图

### Phase 1：最小可交付物（2 周）

1. 创建 `boards/sesame-robot/` 目录结构
2. 实现 `config.h`（ESP32-S3N16R8 引脚配置）
3. 实现 `SesameRobot` 板级类（继承 WifiBoard）
4. 实现 `SesameController`（8 舵机驱动 + 动作队列）
5. 迁移核心动作：stand, rest, walk, backward, left, right
6. 注册 MCP 工具：self.sesame.action, self.sesame.stop
7. 基础 OLED 显示（显示状态文字）
8. 编译测试 + 实机验证

### Phase 2：完整体验（4 周）

1. 迁移全部 15+ 表演动作
2. 实现 self.sesame.servo_sequences（AI 自定义动作）
3. 实现 OLED 表情系统（迁移 face-bitmaps.h）
4. 实现 self.sesame.set_face（表情控制）
5. LLM emotion → 表情联动
6. Trim 持久化（NVS）
7. 电源管理（电池检测 + 低电量保护）

### Phase 3：高级功能（6 周）

1. WebSocket 实时控制（参考 Otto 的 WebSocketControlServer）
2. 摄像头支持（可选，ESP32-S3 支持 DVP 接口）
3. LCD 显示升级（可选，替代 OLED）
4. 动作录制/回放
5. 多机器人协同
6. OTA 固件升级

---

## 第八部分：与 Otto Robot 的差异对比

| 维度 | Otto Robot | Sesame Robot（方案） |
|------|-----------|---------------------|
| 腿数 | 2（双足） | 4（四足） |
| 舵机数 | 4-6 | 8 |
| 步态 | 双足交替 | 四足对角步态 |
| 舵机驱动 | Oscillator（正弦波） | Oscillator + 直接角度控制 |
| 显示 | SPI LCD + LVGL | I2C OLED（初期） |
| 摄像头 | 支持 | 预留 |
| 动作数 | 25+ | 15+（可扩展） |
| MCP 工具 | 7 个 | 6+ 个 |
| 音频 | NoAudioCodec | NoAudioCodec（同） |

**关键差异**：Sesame 是四足机器人，步态逻辑与 Otto 完全不同。不能复用 Otto 的 Walk/Turn 实现，需要从 Sesame 原版迁移步态算法。但 Otto 的架构模式（Controller + ActionTask + Queue + MCP Tools）可以直接复用。

---

## 第九部分：结论

### 为什么以 xiaozhi-esp32 为基座

1. **架构成熟**：Otto Robot 已证明机器人板型的集成模式可行
2. **AI 能力**：完整的语音交互链路（唤醒词→语音识别→LLM→语音合成→播放）
3. **MCP 协议**：LLM 可直接调用机器人动作，实现"对话式控制"
4. **OTA 升级**：远程固件更新能力
5. **多语言**：30+ 语言支持
6. **社区**：100+ 板型，活跃的开发社区

### Sesame 的独特价值

1. **四足步态**：与 Otto 双足完全不同的运动学
2. **8 舵机精细控制**：比 Otto 的 4-6 舵机更丰富的动作空间
3. **OLED 表情系统**：16+ 表情 + 动画模式
4. **硬件设计**：完整的 PCB + 3D 打印方案
5. **Web 控制**：Captive Portal + 游戏手柄支持

### 融合后的产品价值

**一句话**：一个能听懂人话、能自主行动、能表达情绪的四足 AI 机器人。

这不是两个项目的简单拼接，而是"大脑"与"身体"的结合——xiaozhi-esp32 提供认知能力，Sesame 提供运动能力，MCP 协议是连接两者的神经系统。

---

*报告生成于 2026-06-01，基于 Sesame v1.17 和 xiaozhi-esp32 最新代码分析*
