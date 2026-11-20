# 迷雾档案 Misty Archive

《鸿蒙高级应用开发工程师认证》期末大作业 · **主题一：迷雾档案 —— 校园线索推理与多结局探索 App**

基于 HarmonyOS Stage 模型、ArkTS + ArkUI 开发的真实可运行应用：玩家在旧馆、实验楼、钟楼三处场景调查一桩档案失踪案，收集线索、重建时间线、通过推理校验，最终由条件触发两个不同结局。

---

## 一、功能一览

| 模块 | 说明 |
| --- | --- |
| 档案室（首页） | 新开调查 / 继续调查 / 查看已归档结局，展示本地存档摘要 |
| 调查主界面 | 阶段进度条、线索计数、三场景切换、当前事件节点、可执行/锁定选项 |
| 线索板 | 6 条线索的收集状态、正文细节、关键状态标记、下一步提示 |
| 推理校验 | 3 个问题，需「≥4 条线索 + 已重建时间线」才能提交，全部答对生成 `reason_verified` |
| 结局页 | 展示结局正文、触发条件、本局数据（线索/行动/探索节点） |
| 存档 | 每次操作自动写入 Preferences；退出进程后重新打开可完整恢复 |
| 重开 | 二次确认后清除存档并重置全部状态 |

### 内容规模（对应作业硬性要求）

| 要求 | 实现 |
| --- | --- |
| ≥3 个可探索场景 | 旧馆（二层书库）、实验楼（东侧档案区）、钟楼（天台） |
| ≥12 个有意义的事件节点 | `lib_desk / lib_shelf / lib_drawer / lib_reading / lab_door / lab_cabinet / lab_monitor / lab_stairs / tower_gate / tower_box / tower_recorder / tower_confront` |
| ≥6 条可查阅线索 | 借阅登记残页、黄铜钥匙、值班表涂改、监控定格、烧焦信封角、录音笔 |
| ≥2 个条件触发的结局 | 「真相归档」（推理通过 + ≥5 线索 + 公开真相）、「迷雾长存」（其余情况） |
| 线索/选择改变后续 | 选项带 `requireClue` / `requireFlag` 前置校验；未满足时选项可见但锁定并给出原因 |
| 阶段进度与关键状态提示 | 5 阶段进度条 + 线索计数 + 线索板中的「关键状态 / 下一步」 |
| 存档与重开 | Preferences 自动存档 + 手动存档 + 二次确认重开 |

---

## 二、目录结构

```
MistyArchive/
├── AppScope/
│   ├── app.json5                     # 应用级配置（bundleName / 图标 / 名称）
│   └── resources/base/{element,media}
├── entry/
│   ├── src/main/
│   │   ├── module.json5              # 模块与 EntryAbility 配置
│   │   ├── ets/
│   │   │   ├── entryability/EntryAbility.ets
│   │   │   ├── model/GameTypes.ets    # 数据模型（纯接口定义）
│   │   │   ├── data/GameData.ets      # 3 场景 / 12 节点 / 6 线索 / 2 结局
│   │   │   ├── logic/GameEngine.ets   # 规则引擎（纯函数，可测试）
│   │   │   ├── service/GameSaveCodec.ets   # 存档编解码 + 容错
│   │   │   ├── service/GameRepository.ets  # Preferences 持久化
│   │   │   └── pages/{Index,Game,Ending}.ets
│   │   └── resources/base/{element,media,profile}
│   └── src/test/                      # 本地单元测试
│       ├── List.test.ets
│       └── Engine.test.ets
├── docs/需求说明书.md
├── build-profile.json5
├── oh-package.json5
└── hvigorfile.ts
```

---

## 三、系统架构

```mermaid
flowchart TD
    subgraph 表现层
        A[Index 档案室页面]
        B[Game 调查主界面]
        C[Ending 结局页]
    end

    subgraph 状态层
        S[页面 @State GameState<br/>单一可变状态源]
    end

    subgraph 领域层
        E[GameEngine<br/>apply / verify / resolve / 进度]
        D[GameData<br/>静态剧情与查找函数]
        M[GameTypes<br/>数据模型接口]
    end

    subgraph 数据层
        R[GameRepository<br/>init/save/load/clear]
        K[GameSaveCodec<br/>encode/decode 容错]
        P[(Preferences<br/>misty_archive_store)]
    end

    subgraph 测试
        T[src/test 单元测试]
    end

    A --> S
    B --> S
    C --> S
    S -->|执行选项| E
    E --> D
    E --> M
    S -->|自动存档| R
    R --> K
    R --> P
    T --> E
    T --> K
```

**关键约定**：`GameEngine` 不接触 UI 与存储，输入旧 `GameState`、输出新 `GameState`，因此所有业务规则都能被单元测试覆盖；页面只负责渲染状态与调用引擎；`GameRepository` 只负责把 `GameState` 序列化后写入本地。

---

## 四、核心数据模型

```ts
GameState {
  currentNode: string      // 当前事件节点
  sceneId: string          // 当前场景
  clues: string[]          // 已收集线索 id
  flags: string[]          // 状态标记：timeline / trust_lin / reason_verified ...
  visitedNodes: string[]   // 已探索节点
  usedChoices: string[]    // 已执行选项（一次性选项据此隐藏）
  ending: string           // 结局 id，空串表示未结束
  moves: number            // 行动次数
  startedAt / updatedAt
}
```

关键接口：

| 接口 | 作用 |
| --- | --- |
| `GameEngine.createState()` | 新开一局的初始状态 |
| `GameEngine.visibleChoices(state)` | 当前节点仍显示的选项 |
| `GameEngine.choiceEnabled(state, choice)` / `lockReason` | 前置条件校验与锁定原因 |
| `GameEngine.apply(state, choiceId)` | 执行选项，返回 `ApplyResult`（ok/message/gainedClue/新状态） |
| `GameEngine.enterScene(state, sceneId)` | 场景切换与解锁校验 |
| `GameEngine.verify(state, answer)` | 推理校验，通过后写入 `reason_verified` |
| `GameEngine.resolve(state, decision)` | 结局结算 |
| `GameRepository.save/load/clear` | Preferences 持久化 |
| `GameSaveCodec.encode/decode` | JSON 存档编解码，损坏数据返回 null |

---

## 五、运行方法

1. **环境**：DevEco Studio 5.0 及以上，HarmonyOS SDK（API 12 / 5.0.0）。
   - 若本机安装的是更高版本 SDK（如 5.0.5 / 6.0），把根目录 `build-profile.json5` 中的
     `"compatibleSdkVersion": "5.0.0(12)"` 改成对应版本（如 `"5.0.5(17)"`）即可，代码无需改动。
2. **打开工程**：DevEco Studio → File → Open → 选择 `MistyArchive` 目录，等待 Sync 完成。
3. **签名**：File → Project Structure → Signing Configs → 勾选 `Automatically generate signature`（需登录华为账号）。
4. **运行**：选择 `entry` 模块与模拟器/真机，点击 Run。
5. **验证持久化**：在调查过程中按返回键退出应用（或在任务列表划掉进程），重新打开 → 首页显示「未完成的调查」→ 点击「继续调查」恢复到原节点与线索。

> 说明：首次运行若提示 `hvigor` 版本或 `modelVersion` 不匹配，按 IDE 提示执行 Sync / 升级工程结构即可，属于工具链版本提示，不影响代码逻辑。

---

## 六、自动化测试

测试位置：`entry/src/test/`，使用 `@ohos/hypium`。

运行方式：在 DevEco Studio 中右键 `src/test/List.test.ets` → **Run 'List.test.ets'**（或使用 Local Unit Test 运行配置）。

| # | 用例 | 覆盖类型 |
| --- | --- | --- |
| 1 | `initial_state_should_start_at_library_desk` | 正常（初始状态、阶段、进度） |
| 2 | `pick_clue_choice_should_add_clue_and_move_node` | 正常（移动 + 获得线索） |
| 3 | `once_choice_should_disappear_and_be_rejected_repeatedly` | 边界（一次性选项、重复执行） |
| 4 | `clue_gated_choice_should_lock_until_clue_collected` | 条件分支（线索门控） |
| 5 | `scene_unlock_should_use_clue_threshold_boundary` | 边界（3 条 vs 4 条线索解锁钟楼） |
| 6 | `invalid_choice_id_should_fail_without_changing_state` | 异常（非法选项 id） |
| 7 | `progress_should_be_100_when_ending_and_never_overflow` | 边界（进度上限） |
| 8 | `reasoning_should_require_timeline_then_check_answers` | 异常 + 正常（前置缺失、错误答案、正确答案） |
| 9 | `ending_should_split_by_condition` | 条件分支（两种结局的判定边界） |
| 10 | `final_choice_should_write_ending_into_state` | 正常（最终判断写入结局） |
| 11 | `save_codec_should_roundtrip_and_fail_safe_on_bad_json` | 异常（空串、非 JSON、版本不符、缺字段） |

共 **11 条**用例，超出「至少 6 条」的要求，覆盖正常 / 边界 / 异常三类。

---

## 七、关键实现说明

### 1. 为什么把规则放进纯函数引擎

`GameEngine.apply` 内部流程：**校验前置条件 → 深拷贝状态 → 结算线索/标记 → 处理节点跳转 → 结算结局**。页面只做 `this.game = result.state`，因此：

- 逻辑与 UI 解耦，可以被单元测试直接调用，无需启动模拟器；
- 状态永远是不可变替换，避免页面直接改字段导致的刷新遗漏；
- 新增剧情时只改 `GameData`，不改引擎与页面。

### 2. 持久化设计

- 存储：`preferences.getPreferences(context, { name: 'misty_archive_store' })`，key 为 `save_game_state`；
- 格式：`{ version, savedAt, state }`，`version` 用于结构升级；
- 容错：`GameSaveCodec.decode` 对空串、非法 JSON、版本不符、缺 `currentNode` 一律返回 `null`，页面回退到新开局，不会崩溃；
- 时机：每次选项执行、场景切换、重开、结局后都会写入并 `flush()`。

### 3. 线索与选择的真实影响

- 「撬开抽屉」需要线索 `c1`；
- 「打开东-3号柜」需要线索 `c2`（黄铜钥匙）；
- 「播放录音」需要状态 `trust_lin`（楼梯间选择直接询问林知远）；
- 钟楼需要 ≥4 条线索才解锁；
- 推理校验需要 ≥4 条线索 + `timeline`（阅览室抄录时间线）；
- 结局由 `reason_verified` + 线索数量 + 最终选择三者共同决定。

### 4. UI 要点

- 深色「雾」主题：`#0B1020` 背景 + `#121A2E` 卡面 + `#5EEAD4` 主色；
- 顶部 5 阶段进度条（`Progress` 线性样式）；
- 节点卡片与选项列表在状态更新后通过 `animateTo` 做缩放/透明度回弹；
- 线索板 / 推理校验 / 重开确认均为 `Stack` 之上的模态层，点击遮罩关闭；
- 选项锁定态可见但置灰，并显示具体锁定原因，避免玩家「卡死不知道为什么」。

---

## 八、可扩展方向

- 线索板增加「线索关系图」（Canvas 绘制节点连线）；
- 存档多槽位（`save_slot_1..3`）与存档列表预览；
- 把 `GameData` 抽成 JSON 资源文件，支持剧本热更新；
- 引入 RDB 记录每局行动日志，用于结局回放；
- 增加旁白音效与钟楼环境音（AudioKit）。

---

## 九、提交信息

- 选题：主题一（迷雾档案 —— 校园线索推理与多结局探索）
- 交付物：本工程源码 + 运行录屏 + 个人报告
- 建议在 GitHub 仓库根目录提交本工程，并在报告中附上对应的 Commit 记录截图
