# ISO 媒体信息提取

MediaInfoKeeper 支持 ISO 媒体信息提取，入库提取、计划任务提取、快捷菜单提取等 MediaInfo 提取入口都会自动走同一套流程。无需为 ISO 单独设置 ffprobe，也不需要额外配置 `bluray:` 路径；插件会在 Emby 调用 ffprobe 前自动改写探测输入。

## 工作方式

ISO 文件不会直接交给 ffprobe 探测。插件会先识别媒体源实际指向的 `.iso`，然后读取 ISO 内部的蓝光目录结构，选择主播放列表，并按播放列表中的 clip 顺序生成一个临时 `.m2ts` 探测输入。ffprobe 只负责识别这个临时输入中的真实音视频流。

这个流程同时适用于本地 ISO，以及 `.strm` 指向的 HTTP ISO。HTTP ISO 会使用 Range 按需读取，不需要先完整下载整份 ISO。

## 技术细节

1. 放开 Emby 对 `.iso` 的原生支持判断，让 ISO 条目继续进入 MediaInfo 探测流程。
2. 在 `GetMediaInfo` 前接管探测输入，不直接把原始 ISO 传给 ffprobe，也不使用 `bluray:` 挂载式输入。
3. 本地 ISO 使用文件流读取；HTTP ISO 使用 Range 流按需读取。
4. 使用 UDF 读取 `BDMV/PLAYLIST/*.mpls`，选择主 playlist。
5. 按主 playlist 中的 clip 顺序定位 `BDMV/STREAM/*.m2ts`。
6. 从各个 clip 抽取前缀数据，拼成临时 `.m2ts` 文件，交给 ffprobe 探测真实音视频流。
7. ffprobe 返回后，插件会用原始 ISO 补回文件大小，用主 playlist 补回时长，并根据 MPLS 补齐音轨、字幕语言和章节。
8. 音频 codec、声道、采样率、位深等技术参数保留 ffprobe 结果；TrueHD 内嵌 AC3 会从展示流列表中过滤。
9. 对双层 HEVC ISO 会做杜比视界兜底判断，用于补足 ffprobe 前缀探测可能缺失的 Profile 7 标记。

## 注意事项

- ISO 提取仍然依赖 ffprocess 放行；通过插件的 MediaInfo 提取入口执行时会自动放行。
- 如果只做普通 Emby 元数据刷新，默认不会放行 ffprocess，也就不会触发新的 ISO 媒体信息提取。
- ISO 内部需要有可识别的蓝光 `BDMV` 结构；没有主 playlist 或无法定位主 clip 时，插件无法生成有效的临时探测输入。
