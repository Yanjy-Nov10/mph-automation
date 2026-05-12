# mph-automation

一个用于从 Python 自动化 COMSOL Multiphysics 模型的 AI Coding Skill，基于 [MPh](https://github.com/MPh-py/MPh) 包。

## 功能

帮助 AI 编程助手通过 MPh 完成以下任务：

- 加载、检查、修改 `.mph` 模型
- 运行参数扫描和批量仿真
- 提取仿真结果（场分布、电容、力等）
- 导出和保存模型
- 通过 `model.java` 调用 COMSOL Java API 完成高级操作

## 目录结构

```
mph-automation/
├── SKILL.md                          # 入口：触发条件、核心流程、硬限制
├── README.md                         # 本文件
├── LICENSE                           # MIT 许可证
└── references/
    ├── api-map.md                    # API 方法、源码地图、实现细节
    ├── patterns.md                   # 可运行脚本和工作流模板
    └── debugging-and-limits.md       # 排错、限制、常见失败模式
```

## 安装

将此 skill 目录复制到你的 AI 编程助手的 skill 目录：

- **OpenCode**: `~/.config/opencode/skills/mph-automation/`
- **Claude Code**: `~/.claude/skills/mph-automation/`

## 依赖

- Python 3.9+
- `pip install mph`
- 已安装并授权的 COMSOL Multiphysics

## 使用示例

加载模型并提取电容：

```python
import mph

client = mph.start(cores=1)
model = client.load('capacitor.mph')

print(model.parameters())
print(model.studies())

model.solve('static')
C = model.evaluate('2*es.intWe/U^2', 'pF')
print(f'电容: {float(C):.2f} pF')
```

更多示例见 `references/patterns.md`。

## 免责声明

本 skill 是独立的参考指南，与 COMSOL AB 或 MPh 项目无关联或背书关系。

COMSOL 和 COMSOL Multiphysics 是 COMSOL AB 的商标或注册商标。

MPh 是基于 MIT 许可证发布的开源项目。

## 许可证

MIT
