本文档定义向 Haier Smart Home 集成提交 Pull Request 的**准入标准**，供贡献者自查、维护者评审共同使用。目标是让 PR 的评定**客观、可操作、可复现**：凡是能被工具自动判定的，一律以工具结论为准；需要人工判断的，按本文的检查清单逐条核对。

> 面向贡献者：提交前请逐条对照「一、提交前自查清单」。
> 面向维护者：合并前请逐条对照「五、维护者评审 Checklist」。
>
> 环境搭建与命令细节见 [`DEVELOPER.md`](https://github.com/haier-ha/ha_haier_home/blob/main/DEVELOPER.md)，协作约定见 [`https://github.com/haier-ha/ha_haier_home/blob/main/CONTRIBUTING.md`](CONTRIBUTING.md)。本文与二者不冲突，是对「PR 准入」这一环节的收敛与量化。

---

## 一、提交前自查清单（贡献者）

在推送分支、创建 PR 之前，请在本地依次执行并全部通过：

```bash
# 1. 代码风格与静态检查（不允许有 error）
python -m ruff check custom_components/ tests/
python -m ruff format --check custom_components/ tests/

# 2. 类型检查
python -m mypy custom_components/

# 3. 单元测试 + 覆盖率（覆盖率不得低于 80%）
python -m pytest tests/ --cov=custom_components/haier_home --cov-report=term-missing

# 或一次性运行全部 pre-commit 钩子（等价于上面加拼写/YAML 检查）
pre-commit run --all-files
```

只有上述命令**全部通过**，PR 才具备被评审的基本条件。任何一项失败的 PR 会被要求先修复再评审。

---

## 二、代码风格要求

风格标准以仓库配置为唯一事实来源（`pyproject.toml`、`.pre-commit-config.yaml`），不接受"个人习惯"覆盖。

| 项目 | 要求 | 判定方式 |
|------|------|----------|
| 格式化 | 使用 ruff format（双引号、4 空格缩进、保留 magic trailing comma） | `ruff format --check` 无差异 |
| Lint | 通过 ruff 规则集 `E,F,W,I,B,C4,UP,PL,SIM,RET,BLE,SLF,TRY`，忽略项以 `pyproject.toml` 为准 | `ruff check` 无 error |
| 行长 | 逻辑上尽量控制在 100 列（`E501` 已豁免，但不鼓励超长行） | 人工评审 |
| 类型注解 | 新增/修改的公共函数、方法需带类型注解；通过 mypy | `mypy` 无新增 error |
| 命名 | 遵循 PEP 8：模块/函数/变量 `snake_case`，类 `PascalCase`，常量 `UPPER_SNAKE`；集成常量集中在 `const.py` | 人工评审 |
| 拼写 | 代码、注释、文档无拼写错误（豁免词见 pre-commit 配置） | `codespell` 通过 |
| YAML | `.yaml/.yml` 文件通过 yamllint | `yamllint` 通过 |

**约定（源自 `CONTRIBUTING.md`，评审时会核对）：**

- **注释与 docstring 只描述当前实现**：说明当前行为与设计意图，不写历史变更过程、不写"原来是…现在改成…"。
- **不引入未使用的依赖或死代码**；新增第三方依赖需在 PR 描述中说明理由，并同步更新 `manifest.json` / `requirements`。
- **不硬编码敏感信息**：内部/验收环境地址、测试端点、账号、企业内网路径等一律禁止提交（详见「四、安全红线」）。

---

## 三、测试与覆盖率要求

本项目采用 **先写测试、再写实现** 的约定，测试是 PR 准入的硬指标。

### 3.1 覆盖率门槛

- **总体行覆盖率 ≥ 80%**（由 `.coveragerc` 的 `fail_under = 80` 强制，测量范围为 `custom_components/haier_home`）。
- PR **不得降低**当前主分支的总体覆盖率。若因删除代码导致分母变化，请在 PR 描述中说明。
- 覆盖率是**底线而非目标**：达到 80% 不代表测试充分，仍需覆盖关键分支（见 3.3）。

### 3.2 何时必须新增/修改测试

| 变更类型 | 测试要求 |
|----------|----------|
| 新增功能（新平台、新实体、新设备类型 PID 扩展等） | 必须新增对应测试文件/用例，覆盖正常路径与关键异常路径 |
| 修复缺陷（`fix:`） | 必须新增一个能**复现该缺陷**的回归测试（先失败、修复后通过） |
| 重构（`refactor:`） | 行为不变，现有测试须全部通过；若调整了公共接口，需同步更新测试 |
| 纯文档（`docs:`）、CI/构建杂项（`chore:`） | 可不新增测试，但不得破坏现有测试 |

### 3.3 测试质量要求（人工评审）

- 测试放在 `tests/` 下，文件名遵循 `test_*.py`，与被测模块对应（参考现有 `test_climate.py`、`test_coordinator.py` 等）。
- 断言要有意义，避免只断言"不抛异常"。异步逻辑使用项目已配置的 `asyncio_mode=auto`。
- 优先复用 `tests/conftest.py`、`tests/mock_data.py` 中的夹具与模拟数据，避免真实网络请求；涉及云 API / WebSocket 的逻辑必须 mock。
- 覆盖关键分支：温度/单位换算边界、模式/风速映射、令牌刷新与重连、命令去抖、离线/异常路径等。

---

## 四、安全红线（一票否决）

以下任一情形将直接导致 PR 被拒绝，直到问题被彻底移除（含 git 历史）：

- 提交任何密钥、令牌、账号密码、`client_secret`、真实 OAuth 凭据。
- 提交内部/验收环境地址、测试端点、企业内网路径、非公开 API 域名。
- 将内部文档提交到仓库（内部文档应放入已被 `.gitignore` 忽略的 `docs/internal/`）。
- 引入来路不明、疑似仿冒（typosquatting）或已知存在漏洞的依赖。
- 未经许可对接第三方端点、外传用户数据或设备数据。

如不慎提交了敏感信息，请在 PR 中主动说明，并配合维护者进行历史清理与凭据轮换。

---

## 五、PR 描述与流程要求

### 5.1 分支与提交

- 从最新的 `master` 创建功能分支，命名建议 `feat/xxx`、`fix/xxx`、`docs/xxx`。
- 提交信息遵循 [Conventional Commits](https://www.conventionalcommits.org/)，**用中文描述**，与仓库历史一致：
  `feat:` `fix:` `docs:` `refactor:` `perf:` `test:` `chore:`
  示例：`fix(climate): 修正非原生单位下温度边界`
- 一个 PR **只聚焦单一改动**，便于评审与回滚。大改动请拆分为多个 PR。

### 5.2 PR 描述必须包含

- **变更内容**：做了什么、为什么这么做。
- **影响范围**：涉及哪些平台/模块/设备类型；是否为破坏性变更（Breaking Change 需显著标注）。
- **测试说明**：新增/修改了哪些测试，本地 `pytest` 与覆盖率结果。
- **关联 Issue**（如有）：`Closes #123`。
- **用户可见变更**：若影响最终用户，请同步更新 `CHANGELOG.md` 与相关文档/翻译（`translations/`、`i18n/`）。

仓库提供了 PR 模板 `.github/PULL_REQUEST_TEMPLATE.md`，创建 PR 时会自动填充，请如实勾选与填写。

---

## 六、维护者评审 Checklist

维护者在合并前逐条核对，全部满足方可合并（`✅ 通过 / ❌ 拒绝 / 💬 需修改`）：

**自动门禁（工具判定，硬性）**
- [ ] `ruff check` 无 error
- [ ] `ruff format --check` 无差异
- [ ] `mypy` 无新增 error
- [ ] `pytest` 全部通过
- [ ] 覆盖率 ≥ 80% 且未低于合并前水平
- [ ] `codespell` / `yamllint` 通过
- [ ] hassfest 与 HACS 校验（CI）通过

**人工评审（判断，硬性）**
- [ ] 变更聚焦单一目标，PR 描述完整清晰
- [ ] 提交信息符合 Conventional Commits（中文）
- [ ] 新功能/缺陷修复带有对应测试；缺陷修复含回归测试
- [ ] 测试断言有意义，云 API / WebSocket 已 mock，无真实网络请求
- [ ] 注释/docstring 只描述当前实现
- [ ] 无安全红线问题（密钥、内部地址、内部文档、可疑依赖）
- [ ] 用户可见变更已更新 `CHANGELOG.md` 与翻译/文档
- [ ] 未引入不必要的依赖或死代码

**判定规则**：任一「硬性」项不满足 → 请求修改或拒绝；建议性问题以 `💬` 提出，不阻塞合并。
