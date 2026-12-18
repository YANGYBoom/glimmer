# 流光 · Glimmer

直播聚合客户端。跨平台 Flutter 实现，主目标平台 HarmonyOS NEXT。

## 状态

仓库初始化中。代码自 `docomola/pure_live_ohos` 迁移而来，后续在此仓库继续演进。

## 来源与许可

本项目源码迁移自 [pure_live_ohos](https://github.com/docomola/pure_live_ohos)，其上游为 [liuchuancong/pure_live](https://github.com/liuchuancong/pure_live)。

上游采用 **AGPL-3.0**。迁移后须沿用同一许可证，保留原始版权声明与 NOTICE，并公开完整对应源码。

## 迁移清单

- [ ] 迁移 Flutter 主体（`lib/`）与平台工程（`ohos/`、`android/` 等）
- [ ] 迁移第三方适配插件（`plugins/`、`vendor/`）并核对各自许可证
- [ ] 迁移构建脚本与 HAP 打包流程（`build_hap.cmd`、`BUILD_POLICY.md`）
- [ ] 保留 `LICENSE`、`NOTICE` 与上游版权头
- [ ] 重命名包名 / Bundle Name 并同步签名配置
- [ ] 清理本地环境文件（`.env.local` 等）与历史凭据
- [ ] 重建 CI，重写 README 与更新日志
