# Weather Skill

Get current weather conditions and forecasts using wttr.in or Open-Meteo.

## 📋 项目概述

**技能名称**: `skill-weather`  
**分类**: 技能类 (skill-xxx)  
**可见性**: 公开 (Public)  
**功能**: 提供天气查询和预报功能，无需 API 密钥

## 🚀 核心功能

### ✅ 支持的查询类型
- **当前天气**: "What's the weather in London?"
- **温度查询**: "Temperature in New York"
- **降雨预报**: "Will it rain today/tomorrow?"
- **多日预报**: "Weather forecast for the week"
- **旅行规划**: "Weather check for travel planning"

### ❌ 不支持的查询
- 历史天气数据
- 气候分析或趋势
- 超本地微气候数据
- 严重天气警报
- 航空/海洋天气

## 🛠️ 使用方法

### 当前天气
```bash
# 一行摘要
curl "wttr.in/London?format=3"

# 详细当前条件
curl "wttr.in/London?0"

# 特定城市
curl "wttr.in/New+York?format=3"
```

### 天气预报
```bash
# 3天预报
curl "wttr.in/London"

# 周预报
curl "wttr.in/London?format=v2"

# 特定日期 (0=今天, 1=明天, 2=后天)
curl "wttr.in/London?1"
```

### 格式选项
```bash
# 自定义格式
curl "wttr.in/London?format=%l:+%c+%t+%w"

# JSON 输出
curl "wttr.in/London?format=j1"

# PNG 图像
curl "wttr.in/London.png"
```

## 🔧 安装配置

### 依赖要求
- `curl` (系统自带)

### 集成到 OpenClaw
1. 将此技能目录复制到 `~/.openclaw/workspace/skills/weather/`
2. 确保包含 `SKILL.md` 文件
3. 重启 OpenClaw Gateway

## 📊 性能特点

- **无 API 密钥**: 使用免费的 wttr.in 服务
- **全球覆盖**: 支持大多数全球城市
- **速率限制**: 避免频繁请求
- **机场代码支持**: `curl wttr.in/ORD`

## 📁 项目结构

```
skill-weather/
├── README.md           # 本说明文件
├── SKILL.md            # 技能定义文件
└── .gitignore          # Git 忽略文件
```

## 📝 注意事项

- 请勿频繁请求以避免被速率限制
- 城市名称中包含空格时使用 `+` 替代
- 支持机场代码查询（如 ORD、LAX）

---

**GitHub 仓库**: https://github.com/20721/skill-weather  
**最后更新**: 2026-03-03