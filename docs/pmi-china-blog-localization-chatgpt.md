# 在 ChatGPT 安装 PMI 博客中文本地化 Skill

用于将 PMI Global 英文博客译编成中文，并按需要补充中国实践。版本为 `0.2.0-draft.1`，供团队试用。第一次安装后可以在同一工作区的新对话里继续使用。

## 安装

1. 保存收到的 `pmi-china-blog-localization.zip`，或[直接下载安装包](https://github.com/cici-kiterunner/PMI-marketing-skills/raw/refs/heads/main/packages/pmi-china-blog-localization.zip)。保留 ZIP 格式。
2. 在自己的 ChatGPT 工作区打开侧栏 **Plugins（插件）→ Skills → Add → Upload from your computer**，选择刚保存的 ZIP。
3. 等待扫描完成，在 Skills 中查看 `pmi-china-blog-localization`。若界面提示 **Install**，点击安装。打开一个新对话，输入 `@` 后从列表选中这个 Skill。

所在工作区需要开放 Skills 和上传权限。如果看不到上传入口，请工作区管理员确认权限；如果该 Skill 已通过 ChatGPT 向你共享，可以在 **Skills → Shared with me** 的对应菜单选择 **Install**。[ChatGPT 官方安装说明](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

安装过旧版时，用本页的新 ZIP 按工作区的更新或替换流程更新。GitHub 文件更新不会直接替换工作区中已有的安装。

## 第一次使用

选中 Skill 后，可以复制这段话：

> 请把下面这篇 PMI Global 博客本地化为给中国项目经理阅读的简体中文审阅稿。保留原文数据的适用范围，核对 PMI 中文术语。能找到可公开引用的中国实践时，请单列一节并附来源。文末列出原始出处和关键译编说明。
>
> https://www.pmi.org/blog/human-skills-ai-cant-replace

用这篇文章验收时，可以检查三处。文末应有原作者与英文来源；Power Skills 应有中文术语依据；19% 应保留为受访者担心被 AI 取代的比例。中国案例应能点回真实出处。[英文原文](https://www.pmi.org/blog/human-skills-ai-cant-replace) · [PMI 中国术语示例](https://www.pmichina.org/pminews/7067.jhtml)

如果 ChatGPT 读不到文章，请在同一对话附上完整英文稿。团队已有术语表、已批准案例或现行官网供稿模板时，也可以随稿提供有权使用的文件或链接。需要中英对照 Word 时，在请求末尾加上“请按英文原文、中文译编、译编说明的顺序交付一份 Word”。

本版 ZIP 的 SHA-256 为 `db0be5a7b8a166d8f3ca51675120f83200d1077c0c7028bafa6024bcf0dd52eb`。
