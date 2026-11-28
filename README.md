# return-scenarios-lab

借款回报模拟器：在同一组合回报下，对比常规和限时优惠三档的出借人回报与借款人净收益。不收集个人信息，不处理真实交易。

- [打开在线模拟器](https://litvoid.github.io/return-scenarios-lab/)
- **当前线上基线：v25**（稳健型常规年息 4.2%，优惠年息 4.7%）。`v25` 是本次发布的版本简称，并非 Git 标签。
- [产品规则与验收清单](docs/PRD.md) · [提交历史](https://github.com/LitVoid/return-scenarios-lab/commits/main/)
- **待办：** 暂无已确认的功能改动。

## 开发与发布

`index.html` 是自包含的静态页面，无需安装依赖。保存到本地，用浏览器打开即可。GitHub Pages 从 `main` 根目录发布；改动先在分支验证，再通过 PR 合入。上线后打开公开地址核验实际结果。

## 迭代约定

先在讨论中确认目标和验收点，再更新产品规则；用 PR 记录改动和验证结果。小修看 Git 提交历史；需要向使用者明确交付或标记重要里程碑时，再用 Git tag 和 GitHub Release。不要把聊天记录、联系人、私人数据或凭据放进这个公开仓库。
