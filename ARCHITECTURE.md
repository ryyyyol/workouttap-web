# 架构与交互流

## 入口

- `public/index.html` 进入 `public/account/workout/index.html`。应用壳挂载训练、肌群、历史导航和弹窗。
- `app-entry.js` 初始化手机视口后加载 `app.js`。在 `app.js` 查按钮的 `data-*` / ID 绑定，再追计算和存储；不要在 CSS 中改变业务状态。
- `account-storage.js` 是本机存储适配层，没有账号桥接。`app.js` 使用独立的 `workouttap-web-local-v1`，不读既有站点的数据。核心状态存在浏览器 localStorage；历史和统计是只读派生。

## 数据契约和模块

| 需求 | 文件 | 维护约定 |
|---|---|---|
| 训练快照 | `domain.js`, `app.js` | `fresh` 初始化，`migrate` 读已有版本。当前快照 version 2，含动作、场次、动作实例、组、偏好与输入草稿；不得因解析失败覆盖原快照。 |
| 动作和搜索 | `catalog.js`, `legacy-catalog.js`, `exercise-search*.js`, `exercise-aliases.js` | 动作定义有稳定 ID；每场里的动作是 occurrence，组用 workoutExerciseId。保留旧动作名、计数和肌群映射快照。 |
| 组与强度 | `domain.js`, `effort.js` | 重量内部是整数克，界面显示 kg；次数与秒数分开。完成还需要有效输入与 completedAt。力量组的主力/辅助计 1/0.5，判为轻松时乘 0.5；热身、无效、未完成及功能训练不计力量容量。 |
| 统计 | `history-model.js`, `exercise-history.js`, `muscle-breakdown.js`, `load-records.js`, `load-chart-core.js` | 日历以结束时刻在保存时区的日期归档，不覆盖原训练日期。同日多场保留，打卡日去重。肌群按 7/30/365 日滚动；无数据留空，不用 0 重量填补。 |
| 动作图与样式 | `display-art.js`, `exercise-media*.js`, `comic-hd-media.js`, `button-colorways.css`, `mobile.css` | 查映射再改图片。男女版、缩略图和大图分别验，保留两帧、器材和姿势。 |
| 奖励与结算 | `celebration-model.js`, `medal-model.js`, `settlement-model.js`, `workout-effects.js`, `rank-stage-release.js` | 由保存前后快照求差；记录是事实来源，不由动画维护。仅在实际操作时显示。 |
| 备份 | `backup.js`, `app.js` | 校验大小、结构、版本和 ID 关系。预览、确认、替换；保留导入前的恢复路径。拒绝损坏数据，不静默合并。 |

## 关键点击流转

1. **训练 → 开始 → 添加动作 → 记一组**。填重量及次数或秒数，先提交有效快照，再显示「已记一组」与音效。动作搜索支持名称、别名和分类；退出不保存不得动以前记录。
2. **保存并结束 → 新勋章（如有）→ 结算 → 完成**。确认时重查训练状态；无效输入要先修正，未完成组可作为待完成保留。成功写入后回训练页；`session-saved` 展示本次身份进度、肌群和奖励。若身份升级，「完成」进入仪式；无旧徽章就留空。刷新不重演。
3. **肌群 → 选择图或列表 → 贡献详情**。窗口变化只重新展示；支持按住后滑动选肌群。推荐动作可回到训练，选择本身不写历史。
4. **历史 → 打卡日历 → 单日 → 场次**。切月不动记录；删除有确认和可关闭提示，撤销恢复原项。历史清空与清空全部本地数据是两个动作。
5. **设置 → 导出/导入**。导出 JSON 是用户主动操作；确认导入前可取消。导入替换，不合并；旧状态有恢复入口。浏览器本地存储不可用时，不能显示已经保存。

## 版本边界

这是网页版 v60 的本地独立分支。去掉账号后台、云保存和部署配置；系统衬线字体代替未随包再分发的字体。不要从本仓库推断托管站、APK 或多设备同步已支持同样行为。
