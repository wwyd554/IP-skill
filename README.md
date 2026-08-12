# IP-skill

两个不含内置人物资产的通用 Agent Skills：从用户自己的参考图创建可携带 IP 角色包，并用该角色为文章生成身份一致的概念插图。

## 包含内容

| Skill | 用途 |
| --- | --- |
| `ip-character-builder` | 从照片、插画参考或已有三视图创建角色三视图和标准 IP 包 |
| `ip-article-illustrations` | 导入任意标准 IP 包，读取完整文章并生成角色一致的文章插图 |

两个 Skill 可以独立安装。文章插图 Skill 不含默认人物，首次生图前必须导入自己的完整 IP 包。

## 安装

将以下提示发送给能访问终端和文件系统的 AI Agent：

```text
请安装此仓库中的两个 Agent Skills：
https://github.com/wwyd554/IP-skill

请根据当前客户端确定正确的 Skills 安装目录，只安装 ip-character-builder 和 ip-article-illustrations，并在完成后验证。
```

## 快速使用

先创建人物包：

```text
使用 ip-character-builder。根据我提供的人物与风格参考，总结固定特征，迭代设计，并生成同一角色的正面、侧面和背面三视图。
```

再为文章配图：

```text
使用 ip-article-illustrations。导入刚创建的 IP 包，完整读取这篇文章，直接生成配图并告诉我每张图适合插在哪里：
<文章正文或链接>
```

## 隐私与资产

- 仓库不包含任何默认人物图片、真人照片或私人 IP 包。
- Builder 仅把真人照片用于当前生成过程，不将原照写入 IP 包。
- 私人 IP 包默认保存在用户目录，不写入 Skill 仓库。
- 照片仍可能发送给用户当前采用的 AI 客户端或图像生成服务；数据处理遵循该服务的政策。

## 来源与许可

通用工作流改编自 [jinchenma-ip-skills](https://github.com/jinchenma94/jinchenma-ip-skills)，原始代码与文档采用 MIT License。本仓库不包含上游人物资产或此前私人版本的人物资产。

本仓库代码和文档采用 [MIT License](LICENSE)。用户创建或导入的人物素材仍遵循其各自来源与许可。
