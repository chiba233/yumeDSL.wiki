# 安全策略

[Home](Home) | [贡献指南](zh-CN-贡献指南)

---

## 受支持的版本

| 版本  | 是否支持    |
|-----|---------|
| 1.x | 是       |
| 0.x | 否（开发阶段） |

> 更详细的安全注意事项与安全 UGC 教程请参考：[Security Wiki](https://github.com/chiba233/yumeDSL/wiki/en-Security)
> 与 [Safe UGC Chat 教程](https://github.com/chiba233/yumeDSL/wiki/en-Tutorial-Safe-UGC)。

---

## 报告漏洞

**请不要为安全漏洞创建公开 Issue。**

请通过私密渠道上报：

- **GitHub 私密漏洞报告**：访问 [Security](https://github.com/chiba233/yumeDSL/security/advisories/new) 页面并点击“Report
  a vulnerability”。
- **邮件**：向仓库维护者发送详细信息（见 GitHub 主页联系方式）。

---

## 报告内容

报告安全问题时，请提供：

1. 漏洞描述
2. 复现步骤
3. 受影响版本
4. 影响评估（如已知）

---

## 预期流程

- 收到报告后 **48 小时内确认**
- **7 天内**给出状态更新
- 对已确认漏洞提供修复或缓解计划

---

## 范围

本策略覆盖 `yume-dsl-rich-text`。以下情况**不在覆盖范围**：

- 你在解析器之上构建的渲染层漏洞（属于你的应用代码）
- 超大输入导致的拒绝服务风险（请在应用层设置 `depthLimit` 和输入大小限制）

---

## 已知安全注意事项

### URL 净化

解析器不会验证 URL。如果你将 `link` 标签渲染为 `<a>`，必须在渲染层净化 `url` 字段。

### Raw 标签内容

`raw` 标签内容会原样透传。如果你把它渲染为 HTML，必须在渲染层做转义。

### 深度限制

为避免深层嵌套输入造成资源问题，请在应用层设置合理的 `depthLimit` 与输入大小上限。

---

## 许可证

本项目基于 [MIT 许可证](https://opensource.org/licenses/MIT) 发布。安全修复以尽力而为方式提供。
