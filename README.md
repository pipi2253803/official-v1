# Android 电话自动拨打测试工具

## 功能特性

- 📞 **自动拨打电话** - 支持设置通话时长、次数、间隔
- 💬 **自动发送短信** - 支持自定义短信内容
- 📊 **双卡支持** - 自动检测并支持双卡设备
- 🗺️ **位置记录** - 通话时自动记录 GPS 位置并在地图显示
- 📡 **信号监测** - 实时显示信号强度和运营商信息
- 🏓 **Ping 测试** - 支持并发 Ping 测试网络质量
- 📜 **AP Log 监控** - 实时查看设备日志
- 📋 **策略管理** - 支持保存/加载测试策略

## 快速开始

### 环境要求

- Python 3.8+
- ADB (Android Debug Bridge)
- USB 连接的 Android 设备（开启开发者选项和 USB 调试）

### 安装依赖

```bash
pip install -r requirements.txt
```

### 运行程序

```bash
python phone_call_tester.py
```

## 使用说明

1. **连接设备**
   - 通过 USB 连接 Android 手机
   - 开启开发者选项 → USB 调试
   - 在手机上允许 ADB 调试授权

2. **配置测试**
   - 在"测试策略"Tab 中选择测试类型（电话/短信）
   - 输入目标手机号码
   - 设置通话时长或短信内容
   - 可选：启用 Ping 测试
   - 点击"添加策略"

3. **开始测试**
   - 点击"开始测试"按钮
   - 查看实时日志和结果

## 打包说明

### 方法 1: 使用 GitHub Actions (推荐)

1. 将代码推送到 GitHub 仓库
2. 创建 Tag 触发自动构建：
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. 在 GitHub Actions 页面下载构建好的 EXE

### 方法 2: 本地打包

```bash
# 运行打包脚本
python build_exe.py
```

或者手动打包：

```bash
# Windows
pip install pyinstaller
pyinstaller --onefile --windowed --name "PhoneCallTester" phone_call_tester.py

# macOS
pip install pyinstaller
pyinstaller --onefile --windowed --name "PhoneCallTester" phone_call_tester.py
```

## 项目结构

```
.
├── phone_call_tester.py    # 主程序
├── requirements.txt         # 依赖清单
├── build_exe.py            # 本地打包脚本
├── VERSION.md              # 版本说明
├── README.md               # 项目说明
├── .github/
│   └── workflows/
│       └── build.yml       # GitHub Actions 配置
└── dist/                   # 打包输出目录
    └── PhoneCallTester.exe # Windows 可执行文件
```

## 常见问题

### Q: 设备无法连接？
A: 检查 USB 调试是否开启，尝试重新插拔 USB，或手动指定 ADB 路径。

### Q: 电话无法拨出？
A: 检查 SIM 卡状态是否正常，是否有拨打电话权限。

### Q: 短信发送失败？
A: 非 root 设备需要手动点击发送按钮，程序会自动打开短信应用。

### Q: 地图不显示？
A: 检查网络连接，地图使用高德瓦片需要联网加载。

## 许可证

MIT License
