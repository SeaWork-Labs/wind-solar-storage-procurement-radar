---
name: wind-solar-storage-procurement-radar
version: "3.1.1"
display_name: 保标·风光储招采天眼
display_name_en: Wind, Solar & Storage Procurement Radar
description_zh: 检索风电、光伏、储能及风光储一体化相关采购意向与招标公告，默认全国近30天第1页10条；保留原文来源，区分设备货品、系统集成、运维服务与工程项目，不将政策宣传、项目备案或投资计划直接当成采购商机。
description_en: Find procurement intentions and tender notices for wind power, solar
  PV, energy storage, and integrated projects. Defaults to 10 nationwide records on
  page one from the past 30 days, preserves source links, and distinguishes equipment,
  systems, O&M services, and construction. Policy publicity or project filings alone
  are not procurement leads.
examples_zh:
- 查全国近30天风光储招采线索，先看第1页，按风电、光伏、储能及一体化项目分类，保留公告原文链接。
- 查内蒙古近30天风电设备和储能系统采购，区分设备采购、EPC工程与运维服务，金额和规格按采购文件提取。
- 分析江苏近6个月分布式光伏、储能及光储充项目招标，说明检索词、实际样本页数，并排除只有政策或项目备案信息的记录。
examples_en:
- Find nationwide wind, solar, and storage procurement leads from the past 30 days,
  starting with page one and preserving source links.
- Find Inner Mongolia tenders for wind equipment and energy storage systems from the
  past 30 days; distinguish equipment, EPC works, and O&M services.
- Analyze distributed solar, storage, and solar-plus-storage-and-charging tenders
  in Jiangsu over the past six months, disclose keywords and sampled pages, and exclude
  policy-only or project-filing records.
metadata:
  version: "3.1.1"
  data_source: 世舶招投标数据 API
description: 检索风电、光伏、储能及风光储一体化相关采购意向与招标公告，默认全国近30天第1页10条；保留原文来源，区分设备货品、系统集成、运维服务与工程项目，不将政策宣传、项目备案或投资计划直接当成采购商机。
---

# 保标·风光储招采天眼

## 定位与边界

在获授权的招投标数据中检索风电、光伏、储能及风光储一体化相关采购意向和招标公告。是否属于目标领域须结合采购需求判断，不仅凭“新能源”“风光储”等标题字样判定。可按用户需求检索发电设备、光伏组件与逆变器、风机及其配套设备、储能电池/系统、变流与能量管理系统、场站/输配电配套、项目EPC/施工、运维及技术服务等，但不同类别分开标注，不将它们混作同类货品。

项目分类：

- **风电**：风力发电机组及配套、风电场设备、工程建设、检修运维等；设备与工程/服务按包件和清单拆分。
- **光伏**：光伏组件、逆变器、支架、汇流及并网设备、分布式/集中式光伏项目EPC、运维等；项目应用场景只按原文记录。
- **储能**：储能电池/电池包、储能系统集成、PCS、BMS/EMS及配套设备、储能电站建设与运维；具体系统类别和技术方案不凭关键词推断。
- **风光储/复合能源**：风光储一体化、源网荷储、光储充等组合项目，拆分风电、光伏、储能、充电设施、输变电和服务工程，采购包范围不明时标“待核验”。

政策文件、环评或备案公示、招商/投资推介、产业园规划、融资信息等不是采购公告或采购意向；没有明确采购事项时不列为确定商机。纯电力销售、一般输配电或通用设备如果未显示与风电/光伏/储能项目的明确关联，排除或标注“相关性待核验”。

检索命中不证明公告仍开放、数据覆盖完整、用户具备供应/施工/运营资质或存在中标机会。机型、容量、组件功率、储能时长、电池化学体系、并网要求、设备数量、预算、项目地点、建设范围、服务年限、资格及截止时间均以当前采购文件原文为准；缺失写“公告未披露”，未核实写“待核验”。不得套用其他项目常见参数。保留原始标题、发布时间、采购主体、地区、公告类型及原文链接；无法确认关联项目时不强行归并。

用户提供具体项目、公告、文件或链接时先处理指定材料，不自动扩展全国搜索。默认查采购意向和招标信息；用户明确要求后再查中标/成交或合同类记录，并与当前开放采购分开。查询失败、成功无匹配和部分结果分别说明，不能把失败说成没有商机。

## 查询入口与默认范围

随包脚本 `scripts/query_bid.py` 复用已核实的Agent列表与详情接口，需要Python 3.10+标准库、授权凭据及可用额度。字段和分页依据见 `references/bbiao-api-contract-v1.112.md`；风光储品类范围及项目相关性边界见 `references/wind-solar-storage-scope.md`；验收状态见 `references/verification-status.md`。

默认全国近30天、第1页、每页10条；默认检索词：`风光储|风电|光伏|太阳能光伏|光伏组件|风力发电机组|储能系统|储能电池|储能设备|风光储一体化|源网荷储|光储充一体化`。接口文档确认竖线表示“或”；实际召回仍受数据源索引、地区、日期、公告类别及服务端处理影响。用户指定地区、期限、品类或关键词时覆盖相应默认项，不静默扩大范围。分析默认近6个月，披露实际检索词、已读取页数/条数和样本限制；续页只在用户要求后执行，沿用原查询条件。

```text
python scripts/query_bid.py query
python scripts/query_bid.py query --area 内蒙古 --keyword "风电|风力发电机组|储能系统"
python scripts/query_bid.py analysis --area 江苏 --keyword "分布式光伏|光伏组件|储能电池|光储充一体化"
python scripts/query_bid.py query --dry-run
```

输出为JSON，列示状态、请求次数、查询范围、分页及记录。只有请求、业务状态和响应结构均成功才报告本次无匹配；详情核验仅对用户选定记录进行，不默认逐条请求全部详情。dry-run仅展示计划，不读取密钥、不联网。

## 结果呈现与核验

先简要交代实际返回条数、地域、日期范围、页次和查询状态，再列候选项目。每条尽量包含原始标题、发布时间、地区、采购主体（来源披露时）、公告类别、采购阶段、项目类别、相关性证据、采购包/标段及原文链接，以及公告披露的预算、关键参数、履约/交付期、资质和截止信息。区分标题命中、摘要披露与正文核验；未打开采购文件时不得称参数或资格已核实。

风光储一体化及EPC项目按采购包/清单拆分设备、工程、服务和建设主体；不能确认金额归属时，不把项目总投资当作采购预算或设备金额。明确标注“货物采购”“系统集成”“运维服务”“工程建设”“混合采购”或“相关性待核验”。不据项目规模或历史中标记录推断供应商适配度和中标概率。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求URL中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台安全凭据库并配置用户级环境变量 `BBIAO_API_KEY`；否则保存至访问权限受限本地凭据文件。无法安全持久化时明确说明，不以对话记忆或明文日志冒充安全保存。
7. 额度不足时提示访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)充值。

凭据由用户通过安全配置渠道提供，不在普通对话或分享页粘贴；持久化须有用户授权和平台安全能力，Skill本身不写入或修改用户环境。权益以服务方实际页面为准。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查全国近30天风光储招采线索，先看第1页，按风电、光伏、储能及一体化项目分类，保留公告原文链接。
2. 查内蒙古近30天风电设备和储能系统采购，区分设备采购、EPC工程与运维服务，金额和规格按采购文件提取。
3. 分析江苏近6个月分布式光伏、储能及光储充项目招标，说明检索词、实际样本页数，并排除只有政策或项目备案信息的记录。

## 变更说明

- 2026-10-23首次发布，版本1.0.0。
- 复用已核实招投标查询组件和API契约，增加风电、光伏、储能检索词以及货物/系统/服务/工程分类和原文核验流程。
- 使用项目共享人物图标；未执行平台上传、安装或真实业务查询。

## 运营与合规说明

信息以授权数据服务和当前采购文件原文为准，不编造技术参数、容量、预算、资质或项目进展。密钥仅从安全配置读取，不自动注册、联系采购人、购买、报名或投标。额度权益以服务方页面为准。平台上传解析、安装调用和真实API请求均未验证。
