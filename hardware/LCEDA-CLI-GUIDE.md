# 嘉立创 EDA 专业版官方 CLI（`lceda-pro`）实战避坑手册

> 适用于通过 `lceda-pro`（桌面端 V4.1.70+，国内版 `lceda-pro` / 国际版 `easyeda-pro`）自动化驱动原理图与 PCB 绘制、几何精修、DRC 验收与生产文件导出的所有 AI Agent 与脚本。

---

## 1. 环境核验与连通性自检

官方 CLI 直接内置在嘉立创 EDA 专业版桌面端安装包内，**无需通过 `npm` 单独安装**。

```powershell
# Windows PowerShell 必须加 | Out-String 才能捕获 stdout！
lceda-pro doctor | Out-String
lceda-pro mode query | Out-String
lceda-pro session list | Out-String
```

> **踩坑 #1（Windows PowerShell stdout 丢失）**：
> `lceda-pro.exe` 为 GUI 子系统程序，在 PowerShell 中直接执行 `$x = & lceda-pro --help` 或 `& lceda-pro ... > out.txt` 会得到空输出。
> **正确做法**：PowerShell 中一律加 `| Out-String` 或 `Start-Process -Wait -RedirectStandardOutput`；Python 中使用 `subprocess.run(["lceda-pro", ...], stdout=subprocess.PIPE, text=True)`（`shell=False`）。

---

## 2. 查官方 API 与执行脚本

```powershell
# 动态查询扩展 API 文档（无需猜方法签名）
lceda-pro doc api --search rebuildAllCopperRegions | Out-String
lceda-pro doc api --class-name PCB_Drc --method-name checkDetailed | Out-String

# 在活动会话中执行 JS 脚本
lceda-pro invoke --session <sessionId> --code-file script.js --timeout 180000 | Out-String
```

> **踩坑 #2（`--code-file` 传参）**：
> 不要依赖运行时自动注入全局 `args` 变量；推荐由 Python 驱动脚本在生成临时 `.js` 时直接把参数内嵌在文件首行：
> ```javascript
> const args = {"ops": [...]};
> ```

---

## 3. 原理图自动化高频避坑

1. **换料必核符号真实引脚极性**：
   - 不同厂商的 0603 LED / 二极管 / TVS 在库中 `Pin 1` 可能是 `A` 也可能是 `K`（例如部分 `KT-0603R` 为 `Pin1=A, Pin2=K`，而 `KT-0603G/B` 与常规件为 `Pin1=K, Pin2=A`）。替换器件后**必须回读 `pins.csv` 核对真实 `Pin Name` 与网络匹配**。
2. **核查立创在产状态**：
   - 自动选型或按编号放件前，确认器件未标注「停产 / EOL / 缺货」，优先立创基础库件。
3. **电源/地网络旗标防全局串网**：
   - 批量生成原理图后，必须检查 `+3V3`、`GND` 等网络未被误合并，并执行原生严格 DRC：`await eda.sch_Drc.check(true, false, true)` 返回 `[]`（0 错误 / 0 警告）。

---

## 4. PCB 自动化与几何精修高频避坑

1. **修改走线/过孔后，必须先重铺铜再跑 DRC**：
   ```javascript
   await eda.pcb_PrimitivePour.rebuildAllCopperRegions();
   const detail = await eda.pcb_Drc.checkDetailed({ includeGroups: true });
   const nativeTree = await eda.pcb_Drc.check(true, false, true);
   ```
   放行硬门槛：`detail.state === 'passed' && detail.totalCount === 0 && Array.isArray(nativeTree) && nativeTree.length === 0`。
2. **`modify()` 会刷新 `primitiveId`**：
   - 调用 `await eda.pcb_PrimitiveLine.modify(id, {...})` 后，返回/重新读取的图元 `primitiveId` 可能已更新。
   - **正确做法**：批量做 45° 倒角或局部缩颈加宽后的按 DRC 选择性回滚，**禁止仅靠旧 `primitiveId` 查找原参数**，必须以几何键 `(layer, net, min(p1,p2), max(p1,p2))` 或中点最近邻匹配追踪。
3. **生产文件一键导出常用 API**：
   ```javascript
   await eda.pcb_Document.save();
   const gerber = await eda.pcb_ManufactureData.getGerberFile('Gerber_Project');
   const bom    = await eda.pcb_ManufactureData.getBomFile('BOM', 'csv');
   const cpl    = await eda.pcb_ManufactureData.getPickAndPlaceFile('PickAndPlace', 'csv', 'mm');
   await eda.sys_FileSystem.saveFileToFileSystem(DIR + '\\Gerber_Project.zip', gerber);
   ```
4. **持久化闭环验证**：
   - 任何交付里程碑前，必须执行 **保存 → 关闭会话 → 重新打开工程回读**，确保网表、封装、铜皮与 DRC 在磁盘/云端持久化后 0 差异。
