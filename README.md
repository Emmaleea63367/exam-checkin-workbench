# 跨校实验选拔的资格选择与到场核身

同一场实验考试可由两个招生渠道入场。流里的报名号只在其学校范围内唯一，中央登记提供人员对应。考点报的是工位与受理记录。 数据只在本地演练使用。

## 运行

使用 Python 3.11.2 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务只监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

已有下列运行镜像的机器可以在断网容器中直接运行测试。

```sh
docker run --rm --network none -v "$PWD:/project:ro" -w /project --entrypoint python3 sha256:497fe7fe41414ba3fe7d1b83c3c1d84ed99c5a14c99edc37f8c2877f3eb62df0 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `accessibility` | `accommodation` |
| `registry` | `candidate`、`link-confirmed`、`link-dispute` |
| `seats` | `checked-in`、`pending`、`station` |

成绩场次用 `exam` 代表，`site` 是考点，`kind` 指工位类型。席位状态来自各考点。确认 `checked-in` 指考点收下了该凭据，`pending` 只是仍在处理。回执引用 `attempt`、`reservation` 和 `site`。`proof_level` 是考点约定的身份核实级别，`basic` 和 `in-person` 分别为一般身份与现场本人核实。`accommodation` 事实只提供安排与生效时间。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `seats`。占位、替换、释放或到场报文包含预约号、场次、工位类型、考点和请求号。
