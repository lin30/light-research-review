# light-research-review
LIGHT 科技产业研究系统的公开评估材料、案例与 Claude 独立评审提示词。

## Claude 联合评估入口

先解压 [LIGHT 重建包](./LIGHT_Claude_rebuild_20261213.zip)，阅读其中的 `rebuild/START.md`。再对照以下候选方案独立评估。

- [机器人与 LIGHT 产业瓶颈验证及接入方案](./LIGHT_robotics_bottlenecks_20261213.md)
- [配套交互测算页](./LIGHT_robotics_calculator_20261213.html)（下载后本地打开）

请区分已有能力和本次新增假设，复算关键临界值，检查原始披露能否支持结论。分别给出机器人和 LIGHT 值得保留、应删减、仍需验证的部分，说明如何用同一时点的数据做前向对照。四家公司是历史样例，不能计为前向命中。此方案尚未上线。

## 机器人系统重建（2026-12-15 共享快照）

[重建规则与工具](./Robotics_Claude_rebuild_20261215.zip.b64) 和 [脱敏研究数据](./Robotics_shared_data_20261215.zip.b64) 均公开，直接使用 Python 3.10+ 即可恢复，无需口令或 GnuPG。两个 .b64 文件仅使用 Base64 文本编码。

给 Claude 的任务建议：先按下方命令恢复快照，阅读 `robotics-rebuild/START.md` 和 `robotics-shared/README.md`。将重建包中提到的历史数据目录统一指向 `robotics-shared`。保留研究判断、原始证据时间及反证，独立审计后在隔离目录重建，禁止修改生产系统。

### 一次恢复规则与研究记录

在仓库根目录执行。程序会新建独立目录，校验两个压缩包后导入 2,005 条快照记录。重复运行时会生成新目录。

```sh
python3 - <<'PY'
import base64, hashlib, pathlib, subprocess, sys, tempfile, zipfile, io
out = pathlib.Path(tempfile.mkdtemp(prefix="robotics-20261215-"))
for name, expected in [
    ("Robotics_Claude_rebuild_20261215.zip", "1012a83cf2bd296c275486afe94a79136278c3648f6e7a37baa7e8ecb3df4df0"),
    ("Robotics_shared_data_20261215.zip", "2d106cba3b285ff32bab2388164421de4ca91a57490e9847777d7a7448cefc43"),
]:
    text = pathlib.Path(name + ".b64").read_bytes()
    data = base64.b64decode(b"".join(text.split()), validate=True)
    if hashlib.sha256(data).hexdigest() != expected:
        raise ValueError(name)
    with zipfile.ZipFile(io.BytesIO(data)) as z:
        z.extractall(out)
subprocess.run([sys.executable, "robotics-rebuild/restore.py", "--private",
                "robotics-shared", "--db", "robot.sqlite"], cwd=out, check=True)
print("Restored to", out)
PY
```

`--private` 是原导入工具指定外部数据目录的参数名。共享版已移除内部链接、本机路径和真实平台任务标识，保留公开披露来源、历史研究与状态记录。它是静态快照，没有连接实时业务表。12 月 14 日的两次运行未完成，不能计作成功决策。市场强弱三项的具体阈值和有效数值风险预算仍待核验。
