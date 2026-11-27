# 数据契约

所有日期公历，日历weekend为ISO星期号。支付日采用following营业日，观察期采用前移2营业日，不因支付日顺延而多计息。TERM期初重设；ON按观察期逐日利率累乘，对应周末沿用前营业日利率，利息到分四舍五入。本金变化在其effective日开始适用，终止quantity以原本金单位计，终止price为另行支付的价款。净额须同nettingSet/currency/payDate，缺省币种CNY。争议抵押不释放，但无争议金额可单独履约，抵押门槛threshold适用于对手方净敞口。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- rate_fixing：bps, date, index, published。
- amendment：effective, id, notional, swap。
- consent：amendment, party。
- valuation：amount, date, swap。
- termination：effective, price, quantity, swap。
- payment_report：amount, obligation, status。
- rate_correction：bps, date, index, published。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。

合约payLeg与receiveLeg均从本机构视角命名，notional与终止quantity的单位为分，currency为结算币种。TERM的resetDate是期初定价观察日；ON采用合约dayCount。published是利率首次对外可用时点，observedAt是本地实际收到时点，二者不可提前用于付款判断。
