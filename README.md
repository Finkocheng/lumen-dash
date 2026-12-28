# 光核疾走 LUMEN DASH

一款完全面向**手柄操作手感**打造的纯网页端双轨节奏音游，玩法核心还原《喵斯快跑（Muse Dash）》官方手柄模式，视觉采用无人物的赛博流光几何美学（纯光核能量球 + 弹簧跃迁轨迹）。

开箱即玩：直接用现代浏览器（Chrome / Edge）打开 `index.html` 即可运行，零外部依赖、零构建门槛。

---

## 核心特性

1. **手柄优先输入状态机（250Hz 独立轮询）**
   - 渲染走 `requestAnimationFrame`，手柄输入独立运行在 `4ms`（250Hz）轮询循环，在 60Hz 显示器上也能保持 ±2ms 级输入时间戳精度。
   - **单键独立边沿检测**：每个物理按键独立维护 `prevBtnState`，严禁轨级互锁，支持左手按住未松时右手无缝高频交替连打。
   - **线性扳机软件微动化**：对 `LT (index 6)` / `RT (index 7)` 采用施密特滞回阈值（按压 `>= 0.12` 触发、回弹 `<= 0.05` 重置），切掉多余行程且防抖动误连发。
   - **双预设键位 + 图标自适应**：内置 **预设 A（左右分区新手档）** 与 **预设 B（左右对称高难双打档）**，支持 Xbox / Switch / PlayStation / 键盘 键位直出显示在判定环旁。
2. **双马达分层触觉反馈**
   - 调用标准 `vibrationActuator.playEffect("dual-rumble")`：上轨右马达高频清脆轻震、下轨左马达低频实感、双押共振、连打左右交替脉冲、长按微震与尾震、受击重低频闷震，支持 0%~100% 强度滑块与静默降级。
3. **Web Audio 绝对主时钟 + 内置实时合成曲库**
   - 实战曲目严格以 `AudioContext.currentTime` 为唯一基准时钟，搭配 140ms Lookahead 节拍调度器，杜绝帧率波动导致的音画漂移。
   - 暂停时直接 `AudioContext.suspend()` 冻结硬件时钟，恢复无漂移。
   - 内置 **Lv.5 霓虹疾走（128 BPM）** 与 **Lv.9 超频脉动（152 BPM）** 两首完整双轨谱面（含普通棱镜、双押激光、长按光带、上下齿轮闪避、Boss 狂按连打核、加血爱心与 Fever 狂热）。
4. **6 步交互式「智能定格」新手教学**
   - 无人物、零门槛上手：上轨空击 → 下轨地击 → 上下双押 → 长按光带 → 齿轮闪避 → 连打光核，目标进圈自动定格并弹出操作提示，按对即解冻继续。
5. **外设延迟校准与遥测结算**
   - 内置 8 拍节拍器视听延迟校准向导（取中位数抗噪，持久化至 `localStorage`）。
   - 局内可选实时 Early / Late 偏差条；结算页提供平均延迟偏差、稳定度（标准差）、峰值连打频率（次/秒）及 Early / Late 散点分布图。

---

## Antigravity Review 重点清单

欢迎重点审查以下模块的实现细节与边界情况：

1. **音频时钟与暂停恢复（`SynthAudioEngine`）**
   - `songTimeMs = (ctx.currentTime - songStartCtxTime) * 1000 - settings.offsetMs`
   - 检查 `ctx.suspend()` / `ctx.resume()` 在不同 Chromium / Safari 版本下对已调度 Lookahead 节点及 `nextStepIndex` 的一致性影响。
2. **250Hz 轮询与事件队列（`InputManager._pollGamepad`）**
   - 确认 `setInterval(..., 4)` 在后台标签页节流或掉帧时，队列时间戳与 `requestAnimationFrame` 消费顺序是否会出现偶发错位。
   - 确认线性扳机滞回阈值（`0.12 / 0.05`）在不同品牌霍尔扳机 / 电位器扳机上的零点漂移容错是否充足。
3. **双押配对状态机（`LumenGameEngine._processHitEvent` & `_updateNotesLifecycle`）**
   - 当前采用 `pendingDouble` + `DOUBLE_PAIR_MS = 48ms` 跨轮询配对；重点评估高密度双押紧接单押时是否可能发生目标抢占或误判。
4. **教学关智能定格（`LumenGameEngine._checkTutorialSmartFreeze`）**
   - 教学关走独立虚拟时钟 `tutorialTimeMs`，评估第 4 步（长按解冻后玩家提前松手）与第 5 步（地上齿轮 `tutNeed === 'dodge_ground'` 解冻后的滞空时长）是否足够友好、有无卡死分支。
5. **Hit-Stop 顿帧隔离（`shatteredNotes`）**
   - 确认受击 36ms 顿帧仅作用于击飞残影，绝对不阻塞主音频时钟与后续音符推进。

---

## 后续可扩展方向

- [ ] 隐身幽灵怪（Ghost）与 Boss 远程弹幕反击阶段
- [ ] 本地 MP3 / OGG 拖拽导歌 + 手柄直录打谱器（1/8、1/16 拍自动吸附导出 JSON）
- [ ] 局外光核被动模块（如容错护盾、Fever 延长时间等）
