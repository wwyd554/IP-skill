# 人物 IP：导入、验证与切换

## 运行目录

固定使用 `~/.agents/ip-article-illustrations`：

```text
<article-home>/
├── config.json
└── ips/
    └── <ip-id>/
        ├── manifest.json
        ├── assets/
        │   └── turnaround.png
        └── references/
            └── character-spec.md
```

本 Skill 不内置人物包。只有完整人物成功导入并验证后才创建或更新配置。

## config.json

```json
{
  "schemaVersion": 1,
  "activeIp": "alex-creator"
}
```

- `activeIp` 必须是非空、安全的 `ip-id`，且对应包已通过验证。
- 配置损坏、缺失或指向无效包时报告问题，不静默覆盖，也不虚构默认人物。
- 没有有效人物时不得生成含固定 IP 的插图。

## 从 Builder 导入

Builder 根目录固定为 `~/.agents/ip-character-builder`。

1. 只扫描 `<builder-home>/packs/*/manifest.json`。
2. 按“人物包验证”检查，不读取原始照片或无关文件。
3. 列出全部有效包的名称与 ID，用户确认后导入。
4. 只复制 manifest、三视图和角色规范到 `ips/<ip-id>/`。
5. 复制后重新验证，通过后才激活。

这是一次性导入，Builder 后续修改不会自动同步。

## 从外部包导入

优先接受一个符合标准目录的完整 IP 包。也可以接受以下三个文件并组装标准包：

- 同一角色正面、侧面、背面三视图。
- 包含固定章节的 `character-spec.md`。
- 合法的 `manifest.json`；若缺少 manifest，需要显示名称以生成安全 `ip-id`。

缺少三视图或文字规范时停止导入，引导用户使用 `ip-character-builder` 补齐。文件齐全时：

1. 验证文件存在、类型和角色规范章节。
2. 复制到标准相对路径；不复制原始照片、同目录其他文件或绝对来源路径。
3. 继承并校验明确的许可与署名；没有明确许可时用 `private`。
4. 验证目标后再激活。

## 冲突与切换

- 目标 ID 不存在时直接导入。
- 已存在且核心文件内容一致时复用。
- 已存在但内容不同则不覆盖，使用首个可用的 `-v2`、`-v3`。
- 查看或切换时只列出通过验证的包，并显示名称、ID 和当前标记。
- 选择未导入人物时先完成导入，不把人物切换描述成画风切换。

## 人物包验证

manifest 示例：

```json
{
  "schemaVersion": 1,
  "id": "alex-creator",
  "displayName": "Alex Creator",
  "style": "editorial-surrealism",
  "assets": {
    "turnaround": "assets/turnaround.png"
  },
  "characterSpec": "references/character-spec.md",
  "license": "private"
}
```

检查：

- 必需字段和类型正确，`schemaVersion` 为 `1`，目录名与 `id` 一致。
- `id` 不含斜杠、`..` 或控制字符。
- 资产与规范路径为相对路径；拒绝穿越路径和离开包目录的符号链接。
- 两个目标文件存在且可读；三视图确实包含同一角色的三个角度。
- 角色规范包含角色定位、固定身份、服装配件、允许变化、禁止漂移、提示词片段和检查清单。
- 不自动改变明确的来源许可与署名，也不虚构开放许可。

## 运行提示与隐私

每次只解析一个人物，加载其 manifest、三视图和角色规范。图像工具支持参考图时直接传入三视图。开始生图前输出：

```text
当前使用 IP：<displayName> (<ip-id>)
```

不保存外部原始照片，不记录来源绝对路径，不修改已导入人物包，不把一个人物的规则合并进另一个人物。
