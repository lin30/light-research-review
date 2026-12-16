# light-research-review
LIGHT 科技产业研究系统的公开评估材料、案例与 Claude 独立评审提示词。

## Claude 联合评估入口

先解压 [LIGHT 重建包](./LIGHT_Claude_rebuild_20261213.zip)，阅读其中的 `rebuild/START.md`。再对照以下候选方案独立评估。

- [机器人与 LIGHT 产业瓶颈验证及接入方案](./LIGHT_robotics_bottlenecks_20261213.md)
- [配套交互测算页](./LIGHT_robotics_calculator_20261213.html)（下载后本地打开）

请区分已有能力和本次新增假设，复算关键临界值，检查原始披露能否支持结论。分别给出机器人和 LIGHT 值得保留、应删减、仍需验证的部分，说明如何用同一时点的数据做前向对照。四家公司是历史样例，不能计为前向命中。此方案尚未上线。

## 机器人系统重建（2026-12-15）

请 Claude 先在本地克隆仓库，运行下面的命令，再读 `robotics-rebuild/START.md`。按该文件交付可运行的离线版本、两份样报和验收结果。原生产系统保持独立，外部数据只读。历史回放和模拟案例单独标注。

- [重建包](./Robotics_Claude_rebuild_20261215.zip.b64) 含两条任务的脱敏指令、研究规则、字段、案例和离线恢复程序。只用这一份即可开始重建。
- [加密接续包](./Robotics_private_handoff_20261215.zip.gpg.b64) 用于有权限的历史研究接续。口令单独保管。未获授权时跳过解密。

### 还原文件

在仓库根目录用 Python 3.10+ 执行。下列命令将两份 Base64 文件还原到仓库外的新目录，并核对 SHA-256。若目录已存在，请先换用空目录名。

```sh
python3 - <<'PY'
import base64, hashlib, pathlib
out = pathlib.Path("../robotics-20261215")
out.mkdir(mode=0o700)
for name, expected in [
    ("Robotics_Claude_rebuild_20261215.zip", "1012a83cf2bd296c275486afe94a79136278c3648f6e7a37baa7e8ecb3df4df0"),
    ("Robotics_private_handoff_20261215.zip.gpg", "dbce766a57eed5e374b066479eb5337d673e1d2645597fff24bcef3a8c9d6d62"),
]:
    text = pathlib.Path(name + ".b64").read_bytes()
    data = base64.b64decode(b"".join(text.split()), validate=True)
    if hashlib.sha256(data).hexdigest() != expected:
        raise ValueError(name)
    (out / name).write_bytes(data)
    print("OK", name)
PY
cd ../robotics-20261215
python3 -m zipfile -e Robotics_Claude_rebuild_20261215.zip .
python3 robotics-rebuild/restore.py
```

### 可选的私有接续

在上一步的输出目录内用 GnuPG 解密。仅在本地口令提示框中输入口令，勿将口令、解密后的数据或生成的数据库提交到仓库。

```sh
gpg --output Robotics_private_handoff_20261215.zip --decrypt Robotics_private_handoff_20261215.zip.gpg
python3 -m zipfile -e Robotics_private_handoff_20261215.zip .
python3 robotics-rebuild/restore.py --private robotics-private --db robot.sqlite
```

两项原任务的研究规则和现有资料可复用。市场强弱三项的具体阈值和已批准的数值风险预算缺少完整依据，继续标记为未核。
