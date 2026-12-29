# 桌桥 Zhuoqiao

**AI 改稿，你来定稿。**

原文写着「12,000 元，30 天内支付」，改稿里却成了「18,000 元，15 天内支付」。桌桥把金额和期限放在原句上方，让你逐处决定哪些改动可以留下。

[体验重点核对](https://zhuoqiao.deed.page/?demo=check#try)　 [试试 Word 表格审改](https://zhuoqiao.deed.page/?demo=word#try)　 [导入自己的稿件](https://zhuoqiao.deed.page/?new=1#try)　 [English guide](https://zhuoqiao.deed.page/tour.html?lang=en)

![桌桥高亮服务费、交付日期和承诺用语的变化，右侧呈现定稿](review.jpg)

## 先试一次

1. 打开 [交付确认单](https://zhuoqiao.deed.page/?demo=check#try)。五处改动中有四处被标为重点。
2. 点击「重点保留原文」。金额、期限、发布条件和负责人沿用原稿，普通措辞的润色仍保留。
3. 点击「撤回选择」，再试着只改交付日期。点击「关注词」可输入人名、项目名和专业术语，多个词用逗号分隔。

## 离线使用

下载 [Zhuoqiao.html](Zhuoqiao.html) 并在浏览器中打开。如果 GitHub 显示文件内容，点击 **Download raw file** 保存到电脑。也可以下载 [离线压缩包](Zhuoqiao-Web-0.4.5-beta.6.zip)，完整解压后打开 Zhuoqiao 文件夹中的 index.html。

离线版无需账号、联网或 API 密钥。比较、重点提示和文档导出均在本机完成。关闭或刷新前请导出定稿。校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。

## 支持范围

| 输入 | 处理方式 |
|---|---|
| TXT 和 Markdown | 导入或粘贴两版文字，逐行取舍。UTF-8 文本上限 256 KiB。导入文件后可保留原文 BOM 和统一换行。 |
| Word DOCX | 支持普通正文和表格内的文字，导出副本沿用原稿格式。文件上限 8 MiB，正文上限 256 KiB，最多 160 个改动段落。两版需保持段落顺序、数量和表格结构一致。 |

重点提示按本地规则检查数字、单位、日期、比较符、否定和承诺等变化，可能漏标或误标，仍需核对全文。批量选择影响匹配的整行或整段。导出的 Word 可能保留原稿图片、页眉页脚和元数据，分享前请自行检查。请先处理批注、修订与复杂域，受保护文件请使用组织授权的应用处理。

## Review revised drafts locally

Compare two versions of a document and keep the edits you want. The [interactive sample](https://zhuoqiao.deed.page/?demo=check#try) highlights changes to a fee, a deadline, a publication restriction and a contact. Use the filter to check those edits first. You can undo a batch in one step.

The interface is in Chinese. See the [English walkthrough](https://zhuoqiao.deed.page/tour.html?lang=en) for the Word example. Save **Zhuoqiao.html** to run it offline. Drafts stay in the browser and are not saved after a refresh. Review flags are rule-based and can miss changes. For DOCX, keep the original paragraph order and table structure.

This repository distributes the browser edition, screenshots and usage notes. See [third-party notices](THIRD-PARTY-NOTICES.txt) for bundled library licenses.
