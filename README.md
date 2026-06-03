# SOCKS5检测系统

**分支说明：** 本目录包含SOCKS5代理服务的完整监控、检测和管理文档

---

## 📁 目录结构

```
socks5-check/
├── README.md                    # 本文件 - 总览
├── reports/                     # 检测报告（按日期命名）
│   ├── 2026-06-03_device_mapping.md
│   └── 2026-06-03_status.md
├── scripts/                     # 检测脚本
│   ├── quick_socks5_check.py
│   └── quick_ip.py
├── docs/                        # 文档
│   ├── server-access.md         # 服务器访问指南
│   └── monitoring-guide.md      # 监控系统指南
└── archive/                     # 历史报告归档
    ├── 2026-06-02_test_report.md
    └── SOCKS5_STATUS_2026-06-03.md
```

---

## 🎯 快速开始

### 1. 连接服务器

```bash
# SSH到中转服务器
ssh -i ~/.ssh/server_key root@203.3.113.133
```

**详细说明：** 见 [docs/server-access.md](docs/server-access.md)

### 2. 执行快速检测

```bash
# 一键检测所有17个端口
ssh -i ~/.ssh/server_key root@203.3.113.133 'for port in {21880..21896}; do \
    echo -n "端口 $port: "; \
    ip=$(timeout 5 curl -x socks5://ppp:ppp@codex.adusun.com:$port -s https://ip.sb 2>/dev/null); \
    [ -n "$ip" ] && echo "✅ $ip" || echo "❌ 不可用"; \
    sleep 0.5; \
done'
```

### 3. 查看最新报告

```bash
# 查看最新设备映射
cat reports/$(ls -t reports/ | grep device_mapping | head -1)

# 查看最新状态报告
cat reports/$(ls -t reports/ | grep status | head -1)
```

---

## 📊 SOCKS5服务信息

### 基本配置

- **服务器：** codex.adusun.com (154.92.2.59)
- **端口范围：** 21880-21896（共17个端口）
- **协议：** SOCKS5
- **认证：** `socks5://ppp:ppp@154.92.2.59:PORT`

### 设备映射

每个端口对应一台net终端设备（RV1103 + EC600M双卡）：

| 端口 | 设备序列号 | SIM卡号 | 地区 |
|------|-----------|---------|------|
| 21880 | GWOB2E8520D5D22 | 639304148539 | 菲律宾 |
| 21881 | GWUF6AE1E818E9E | 639090775532 | 菲律宾 |
| 21882 | GWU0EAAD409B83D | 639120518497 | 菲律宾 |
| 21883 | GWUC2D4C44638A3 | 639096134226 | 菲律宾 ⭐ |
| 21884 | GWU5ECB30A9C6E8 | 639303320813 | 菲律宾 |
| 21885 | GWU4696A45132E3 | 09931250903 | 其他 |
| 21886 | GWU3EB8ADCD4725 | 09931250901 | 其他 |
| 21887 | GWU2EBF4EC00C59 | 09931250896 | 其他 |
| 21888 | GWUA246A37EADA9 | 09931250899 | 其他 |
| 21889 | GWU7A51D87F978F | 09931250913 | 其他 |
| 21890 | GWUBE59FC5184DD | 09931250921 | 其他 |
| 21891 | GWU16BF81B94162 | 09931250897 | 其他 |
| 21892 | GWU8260650C871B | 09931250935 | 其他 |
| 21893 | GWUF609CB1992AB | 09931250929 | 其他 |
| 21894 | GWUE67A36A31612 | 09931250919 | 其他 |
| 21895 | GWU12F414722383 | 09931250902 | 其他 |
| 21896 | GWUB2AEF8E33CEE | 09931250900 | 其他 |

**完整映射详情：** [reports/2026-06-03_device_mapping.md](reports/2026-06-03_device_mapping.md)

---

## 📈 最新状态（2026-06-03）

### 在线设备（6台 / 35.3%）

| 端口 | 设备SN | 出口IP | 地区 |
|------|--------|--------|------|
| **21883** ⭐ | GWUC2D4C44638A3 | 175.176.28.108 | 广东联通 |
| 21882 | GWU0EAAD409B83D | 175.176.29.168 | 广东联通 |
| 21885 | GWU4696A45132E3 | 131.226.103.5 | 上海联通 |
| 21886 | GWU3EB8ADCD4725 | 131.226.102.142 | 上海联通 |
| 21891 | GWU16BF81B94162 | 131.226.102.126 | 上海联通 |
| 21892 | GWU8260650C871B | 131.226.103.190 | 上海联通 |

### 离线设备（10台 / 58.8%）

**高优先级（菲律宾卡）：**
- 21880, 21881, 21884

**中优先级（其他卡）：**
- 21887, 21888, 21889, 21890, 21893, 21894, 21895

**未检测：**
- 21896

**详细分析：** [reports/2026-06-03_status.md](reports/2026-06-03_status.md)

---

## 🛠️ 工具和脚本

### Python脚本

#### quick_socks5_check.py
并发检测所有SOCKS5端口状态

```bash
python3 scripts/quick_socks5_check.py
```

#### quick_ip.py
获取指定端口的出口IP

```bash
python3 scripts/quick_ip.py 21883
```

**脚本详情：** [docs/monitoring-guide.md](docs/monitoring-guide.md)

---

## 📝 报告规范

### 文件命名

**格式：** `YYYY-MM-DD_类型.md`

**示例：**
- `2026-06-03_device_mapping.md` - 设备映射报告
- `2026-06-03_status.md` - 端口状态报告
- `2026-06-03_analysis.md` - 分析报告

### 报告内容要求

1. **时间戳** - 明确的检测时间
2. **在线率** - 可用/总数，百分比
3. **设备映射** - 端口→设备SN→SIM卡
4. **出口IP** - 每个在线端口的当前IP
5. **离线设备** - 需要处理的离线设备列表
6. **趋势对比** - 与上次检测对比

### 归档规则

- 报告保留30天
- 超过30天的移到 `archive/`
- 归档时保持原文件名

---

## 🔧 常用操作

### 测试单个端口

```bash
curl -x socks5://ppp:ppp@154.92.2.59:21883 https://ip.sb
```

### 测试所有端口并输出汇总

```bash
ssh -i ~/.ssh/server_key root@203.3.113.133 'bash -s' << 'EOF'
online=0
offline=0
for port in {21880..21896}; do
    if timeout 5 curl -x socks5://ppp:ppp@codex.adusun.com:$port -s https://ip.sb >/dev/null 2>&1; then
        ((online++))
        echo "✅ $port"
    else
        ((offline++))
        echo "❌ $port"
    fi
    sleep 0.5
done
echo "---"
echo "在线: $online / $((online+offline)) ($(( online * 100 / (online+offline) ))%)"
EOF
```

### 查看frps状态

```bash
ssh -i ~/.ssh/server_key root@203.3.113.133 'ps aux | grep frps | grep -v grep'
```

---

## 📚 文档导航

| 文档 | 说明 |
|------|------|
| [server-access.md](docs/server-access.md) | 服务器访问指南（SSH、连接方式、故障排查） |
| [monitoring-guide.md](docs/monitoring-guide.md) | 监控系统指南（检测流程、脚本使用、最佳实践） |
| [reports/](reports/) | 检测报告目录（按日期排序） |
| [archive/](archive/) | 历史报告归档 |

---

## 🚨 故障排查

### 端口不可用

1. 确认网络连通：`ping codex.adusun.com`
2. 测试SOCKS5认证：`curl -x socks5://ppp:ppp@154.92.2.59:21883 https://ip.sb`
3. 检查设备状态：登录MQTT平台查看设备在线
4. 查看设备日志：SSH到设备检查网络模块
5. 重启恢复：通过MQTT发送重启命令

### SSH连接失败

1. 检查密钥权限：`chmod 600 ~/.ssh/server_key`
2. 验证服务器可达：`ping 203.3.113.133`
3. 检查密钥是否正确：`ssh-keygen -l -f ~/.ssh/server_key`

**详细排查：** [docs/server-access.md#故障排查](docs/server-access.md)

---

## 📊 监控建议

### 检测频率

- **开发调试：** 按需
- **系统测试：** 每小时
- **生产运行：** 每15分钟
- **故障排查：** 每5分钟

### 告警触发

- 在线率 < 50%
- 端口21883离线（最稳定端口）
- IP变化频繁（1小时内3次以上）
- 菲律宾卡全部离线

---

## 🔗 相关链接

- **主项目仓库：** https://github.com/evpeterliu/cell_proxy_ip
- **主分支：** [main](https://github.com/evpeterliu/cell_proxy_ip/tree/main)
- **本分支：** [socks5-check](https://github.com/evpeterliu/cell_proxy_ip/tree/socks5-check)

---

## 📞 联系方式

- **维护团队：** 运维团队
- **GitHub：** https://github.com/evpeterliu/cell_proxy_ip
- **问题反馈：** 提交Issue

---

**最后更新：** 2026-06-03  
**文档版本：** v1.0  
**分支状态：** Active
