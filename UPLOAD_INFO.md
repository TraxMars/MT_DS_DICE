# 上传说明（2026-12-02）

这是 `Baseline/MT_DS_DICE` 的轻量导出：保留源码、README、CHANGES、requirements、测试代码和轻量测试记录，以及六组正式训练的配置、best/test指标。原始源码和结果JSON保持不变。

LA_8l / Pancreas_6l × seed42/500/1337 六组均已完成15000步、72次验证，导出前逐项核验。README/CHANGES中的早期“Not started”是历史开发记录；当前完成状态见 [六组结果汇总](summary/baseline_seeds.md) 与 [核验清单](summary/verified_runs.json)。tests/outputs 中的smoke/e2e记录仅为工程验证，不是新增正式训练。

权重、checkpoint、逐迭代CSV/JSONL、训练大日志及运行缓存保留在本地，未上传。`validation_last5.json`是最后五次验证的轻量提取，包含完整原始验证文件SHA256。跨seed方差与病例内方差分别解释，test.list复用于在线选模和报告的限制不变。

训练入口：`code/train.py`；环境依赖：`requirements.txt`。如需新训练，显式配置data_root及独立output_dir；原report.py的部分训练过程统计依赖已省略的大日志，当前可直接读取生成的汇总与best/test JSON。
