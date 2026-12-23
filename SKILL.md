# 个人云盘：建 Space 并用内置存储发 24 小时公开下载链接

按下面顺序一次做完：先建 Space，再放文件验上传，最后用 Muse 内置存储发公开链接。Space 自带的分享不是可靠的公开链接来源，见“不要走的路”。

## 建 Space

- 用 `artifact.create_web_fullstack` 建一个全栈 Space。

- 名字填 `个人云盘`，图标描述填一句话：个人云盘，用于存放、预览和分享文件，分享链接带有效期。

- `capabilities` 填公开网页读取为假，连接器为空列表，不声明用不到的连接器。

- `verbatim_request` 原样抄用户那段要求，一个字不改，包含文件管理、分享链接、权限和界面四部分。

- 文件管理要包含上传、建文件夹、改名、搜索、网格和列表切换、按名称大小时间排序、已用空间和文件数量、回收站恢复和彻底删除和清空、图片 PDF 视频音频在线预览。

- 分享要包含每个文件可生成公开 https 下载链接、有效期 1 小时 12 小时 24 小时 48 小时可选、弹窗明确警告已发出的链接无法撤销、回收站文件禁止分享且服务端拒绝、生成时显示生成中状态。

- 权限要包含只有本人能查看上传删除、链接持有者只能下载对应那一个文件、不要把整个 Space 分享给他人编辑。

- 界面要包含简洁网盘风格，手机和电脑都能用，不溢出。

- 建完先承认已开始，不承诺几分钟完成，不轮询，等构建完成的回执再汇报。

- 回执到了就把返回的卡片标记原样放在回复里单独一行，再用一句话说清已有的功能。

## 放一个文件验上传

- 用 `artifact.list_actions` 列出 Space 的动作，再用带 `action_name` 的同一工具逐个读 `beginupload`、`uploadchunk`、`finalizeupload`、`listnodes` 的请求结构，不凭记忆猜字段。

- 先在本地写一个测试文件，例如 `~/workspace/test-share.txt`，记下它的字节数和类型。

- 调 `beginupload`，参数为父文件夹为空、文件名、字节数和类型，单文件上限 200MB，返回 `uploadId`、分片大小和分片数。

- 用 `muse.exec` 跑 `base64 -w0` 读出文件内容，再调 `uploadchunk`，按分片序号逐片传，每片原始字节不超过 2MiB。

- 调 `finalizeupload` 合并分片，拿到返回的文件节点 id，记下它。

- 调 `listnodes` 再看一遍文件是否在列表里，已用空间和数量是否对得上。

- 验回收站恢复时不要只看一次返回成功就报完成，恢复后再重新列一次列表，确认文件回到原位置且回收站数量归零才算通过。

## 发 24 小时公开下载链接

- 用 Muse 内置存储发链接，不要用 Space 自带的分享动作当主路。

- 跑 `/opt/hatch/bin/remote-storage upload-file --path <文件绝对路径> --ttl-hours 24`，它返回一个 `https://muse.ai/files/...` 地址和 `expires_at`。

- 这个链接任何人拿到都能在浏览器打开下载，不用登录，最长 48 小时，24 小时是用户定好的默认值。

- 需要更短或更长时把 `--ttl-hours` 改成 1 到 48 之间的整数，不要超过 48。

- 一次发多个文件时用一次 `/opt/hatch/bin/remote-storage upload-files`，每个文件加一个 `--path`，最多 32 个，不要一个一个分开传。

- 提前作废用 `/opt/hatch/bin/remote-storage delete-file --url <链接>`。

- 回复里用带说明文字的链接给出地址，再写明到期时间，不要只贴裸地址。

- 内置存储单文件上限按文件托管规则走，超过上限的文件不要硬传，先告诉用户换别的存储。

## 不要走的路

- 不要把 Space 自带的 `beginshareupload` 和 `finalizeshareupload` 当作能直接发给用户的公开链接。

- 它只返回相对路径，例如 `./blobs/...`，完整地址不存进分享表，事后查不到，也推不出域名和签名格式。

- 不要用浏览器去 Space 里点分享复制链接，浏览器打不开 Muse 产品站，设备浏览器会被扩展屏蔽，云端浏览器会被组织策略拦截，两条路在 2026 年 12 月 23 日都已实测失败。

- 不要凭空拼一个 `https://<slug>.muse.ai/...` 之类的地址发给用户，拼出来的地址打不开。

- 不要把整个 Space 分享给他人编辑，分享对象保持为空，公开链接保持关闭，除非用户明确要求改。

## 验收

- 用户能打开 Space，看到测试文件，能上传、改名、搜索、切换视图、排序和预览。

- 用户点开你给的内置存储链接，不用登录就能下载到同一个文件。

- 链接到期时间是你报的那一个，误差只来自时区换算，写明时区。

- 回收站恢复、彻底删除和清空三步都按列表复核过，不是只看单次返回。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- 用户只要发一个文件给别人时，跳过建 Space，直接走内置存储上传并给链接。

- 用户要长期保存或多人协作时，先问清要不要换 Google Drive、Dropbox 或 Box，不要默认把临时链接当长期存储。

- 大文件先在本地确认大小和类型，超过 Space 200MB 上限或内置存储上限时先报数再定去向。
