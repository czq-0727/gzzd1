# gzzd1 项目实现教学（从 0 到 1）

当前仓库几乎是空的（只有 `.gitkeep`），所以最好的方式是：

1. 先定义你要做的“项目类型”；
2. 用一个最小可运行版本（MVP）落地；
3. 再迭代功能、测试与部署。

---

## 1. 先做需求澄清（30 分钟）

请先写下 4 件事（建议放到 `docs/spec.md`）：

- **目标用户是谁**（谁会用）
- **核心问题是什么**（为什么要做）
- **第一版必须有的功能**（最多 3 个）
- **验收标准**（做到什么算完成）

示例（你可以直接替换）：

- 用户：学生
- 问题：想快速记录学习任务并统计完成率
- MVP 功能：创建任务、完成任务、查看完成率
- 验收：可在本地运行，能保存 50 条任务数据

---

## 2. 搭建推荐目录结构

```text
.
├── README.md
├── docs/
│   ├── spec.md
│   └── roadmap.md
├── src/
│   ├── main.py
│   ├── domain/
│   ├── services/
│   └── storage/
├── tests/
│   ├── test_main.py
│   └── test_services.py
├── requirements.txt
└── .gitignore
```

> 说明：我这里用 Python 举例，是因为从 0 到 1 开发成本最低。

---

## 3. 第一周实施计划（可直接照做）

### Day 1：初始化

- 创建项目骨架
- 配置虚拟环境
- 添加最小入口 `src/main.py`
- 写一个 `hello` 级别测试，确保测试链路可用

### Day 2：领域模型

- 定义核心实体（例如 `Task`）
- 给实体写校验逻辑
- 给核心方法写单元测试

### Day 3：服务层

- 写 `TaskService`（增删改查）
- 在服务层处理业务规则
- 用 mock 或内存存储先跑通

### Day 4：持久化

- 增加 `JSON/SQLite` 存储实现
- 确保重启后数据可恢复
- 补齐持久化相关测试

### Day 5：交互层

- CLI / Web 接口（二选一）
- 串联 service + storage
- 完成 MVP 演示流程

### Day 6-7：质量与交付

- 增加日志与错误处理
- 补充 README 使用说明
- 完成版本标记（`v0.1.0`）

---

## 4. 开发时的“完成定义”（Definition of Done）

每个功能都满足：

- 有需求描述（输入/输出/边界）
- 有单元测试
- 本地可运行
- README 有使用示例
- 不破坏已有测试

---

## 5. 你现在就可以执行的命令（Python 版本）

```bash
mkdir -p docs src/{domain,services,storage} tests
python3 -m venv .venv
source .venv/bin/activate
pip install pytest
printf "pytest\n" > requirements.txt
```

最小可运行入口（`src/main.py`）：

```python
def main():
    print("Project is running")


if __name__ == "__main__":
    main()
```

最小测试（`tests/test_main.py`）：

```python
def test_sanity():
    assert 1 + 1 == 2
```

运行：

```bash
pytest -q
python src/main.py
```

---

## 6. 如果你愿意，我可以下一步直接带你实操

你回复一句话即可开始：

- “按 **CLI 任务管理器** 实现”
- “按 **Flask Web 应用** 实现”
- “按 **FastAPI 后端** 实现”

我会基于这个仓库直接给你分步代码（每步都附命令和解释）。
