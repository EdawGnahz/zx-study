# 第一阶段审计：静态检查初报

日期：2026-11-27
基线：50d9fc646da4289d3a92342d6d8c561d24e1761d
状态：进行中；未运行应用、依赖安装或数据库查询。

## 已核验
- package.json：v0.1.2，MIT 声明；Electron/Vue/TypeScript/better-sqlite3。dev/build 调用 ensure-bank、ensure-asr；postinstall 执行 electron-rebuild；dist 指定 Windows。test 只执行 check-bank 健康检查。
- 仓库树：build/bank.db 为 37,392,384 字节；实际题量未核验。
- electron/db/schema.ts：题库包含 subject、knowledge_point、question、paper、paper_question、ref_*；用户库包含 user、practice_record、exam_record、answer_record、wrong_book 等。question 有 grade、subject_id、knowledge_id、type、difficulty、stem、answer、solution、source、fingerprint，fingerprint 唯一索引。
- electron/db/connection.ts：用户目录中两库通过 ATTACH 关联，无跨库外键。题库版本不同则 copyFileSync 覆盖；升级前迁移部分 practice_paper 及 question_id 关系，但没有在该迁移函数中复制完整题干和答案。迁移失败捕获后继续；旧库迁移包含 DROP TABLE。需测试自定义题、历史记录及失败恢复。
- electron/main.ts：contextIsolation=true、nodeIntegration=false；sandbox=false；媒体权限全局允许；新窗口 URL 交给 shell.openExternal，未见协议白名单。应核查导航、来源、媒体权限与 IPC sender。
- electron/preload.ts：IPC_CHANNELS 白名单；electron/ipc.ts 存在 Zod 校验，同时多个 handler 直接使用 Number(payload.userId)，需验证授权和数据隔离，不能单凭输入校验认定安全。
- electron/db/repositories/user.repo.ts：PIN 为 SHA-256(study: + pin)，固定前缀、无随机盐；需核查限速、角色授权、PIN 变更和删除流程。建议慢哈希与随机盐。
- electron/tts.ts：英文优先本地音频，否则调用 MsEdgeTTS，将 text 传给外部合成服务；应提供离线开关和数据流提示。
- scripts/ensure-asr.cjs：从 hf-mirror.com 下载 main 分支模型与 tokens，检查非空及可用时 Content-Length，未见固定 SHA-256；需固定版本、校验摘要。
- scripts/check-bank.cjs：只读，检查关键表、题量阈值、学科数、空题干、拼音覆盖和有限词表。未全面验证正确答案、来源、教材映射或重复题。
- scripts/build-bank.ts：importReferenceData、importAll、generateAll 混合构建；来源缺失可标记“未知来源”。代码 MIT 不代表题库授权明确。

## 后续验证与门禁
1. 只读打开实际 bank.db，导出 schema、完整性、分布、孤立记录、重复候选、JSON 答案格式及按学科分层抽样。
2. 人工核验二年级每科至少50题，核对教材版本、答案和题源许可；抽样结果不得提交儿童真实数据。
3. 使用临时用户目录和合成数据，验证题库升级、迁移失败、旧库迁移、用户自定义题保留、历史题目稳定性、权限和外部流量。
4. 审计依赖锁文件、安装脚本和公告，再执行隔离的 Windows 回归测试；所有未运行项不得写为通过。

## 初步决策
GO：继续第一阶段只读审计。
HOLD：个人学习画像、AI 功能和生产使用，直到关键数据持久性与儿童数据安全问题得到验证。
本报告为静态初报，非完整审计结论。GitHub 接口无法读取该大体积 SQLite 二进制并执行 SQL；本轮无题量、错误率或样本正确率实测。
