---
name: "fishery-stock-enhancement-tender-radar"
version: "1.0.0"
display_name: "渔业增殖放流招投标商机雷达"
display_name_en: "Fishery Stock Enhancement Tender Radar"
description_zh: "查询渔业增殖放流、渔业资源增殖、苗种采购、人工放流及配套监测评估相关招中标线索。默认全国近30天第1页，按需核验放流品种、规格、数量、苗种来源、检验检疫、运输暂养、放流区域、放流时间、现场组织、效果评估、监测跟踪、宣传公示、验收和金额口径。区分海洋牧场、河湖水库、渔业资源修复、珍稀水生生物保护和增殖放流服务项目。不把普通水产养殖、饲料采购、渔业执法装备或无明确增殖放流任务的苗种采购默认归入。分析默认近6个月并披露样本边界，不补造放流数量、苗种参数、价格、效果或中标结论。"
description_en: "Find tender and award leads for fishery stock enhancement, restocking, fry procurement, artificial release, and supporting monitoring and evaluation. Default to page one nationwide for the past 30 days. Verify species, specifications, quantities, fry source, inspection and quarantine, transport and temporary holding, release area and timing, field organization, effectiveness evaluation, monitoring, publicity, acceptance, and price basis. Separate marine ranching, rivers and reservoirs, fishery-resource restoration, aquatic wildlife protection, and enhancement services. Exclude ordinary aquaculture, feed, enforcement equipment, and fry procurement notices without an explicit stock-enhancement task. Six-month analysis discloses sample limits and never invents quantities, parameters, prices, effects, or award findings."
description: "查询渔业增殖放流、渔业资源增殖、苗种采购、人工放流及配套监测评估相关招中标线索。默认全国近30天第1页，按需核验放流品种、规格、数量、苗种来源、检验检疫、运输暂养、放流区域、放流时间、现场组织、效果评估、监测跟踪、宣传公示、验收和金额口径。区分海洋牧场、河湖水库、渔业资源修复、珍稀水生生物保护和增殖放流服务项目。不把普通水产养殖、饲料采购、渔业执法装备或无明确增殖放流任务的苗种采购默认归入。分析默认近6个月并披露样本边界，不补造放流数量、苗种参数、价格、效果或中标结论。"
examples_zh:
- "查询广东近30天渔业增殖放流招投标商机，先展示第1页，并按苗种采购、河湖水库放流、海洋牧场和效果评估项目分类。"
- "核验我提供的渔业增殖放流公告，整理放流品种、规格、数量、苗种来源、检验检疫、运输暂养、放流区域、放流时间、监测评估和价格口径。"
- "分析渔业增殖放流招中标情况，未指定时间时默认近6个月，区分海洋牧场、河湖水库、资源修复、珍稀水生生物保护和放流服务项目，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find fishery stock-enhancement tenders in Guangdong from the past 30 days, starting with page one and grouping fry procurement, river and reservoir releases, marine ranching, and evaluation projects."
- "Check my fishery stock-enhancement notice for species, specifications, quantities, fry source, inspection, transport, release area and timing, monitoring, evaluation, and price basis."
- "Analyze fishery stock-enhancement tenders and awards, defaulting to the past six calendar months when unspecified, separating marine ranching, rivers and reservoirs, resource restoration, aquatic wildlife protection, and release services while disclosing coverage and price comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 渔业增殖放流招投标商机雷达

## 定位与能力范围

面向渔业主管部门、渔政执法机构、海洋综合执法队伍、渔港监管单位及执法装备采购主体的渔业执法装备采购、系统集成、施工安装及运维公告、中标结果、采购意向与有边界市场样本。优先处理用户提供的文件或链接；不代替产品选型、工程设计、动物防疫、环保审查、质量验收、仓储运输和供应商资格审查或投标资格审查。

- 默认`keyword`为`渔业执法装备|渔政执法装备|海洋综合执法装备|执法船艇|渔政船|巡逻艇|无人机|执法车辆|取证设备|通信定位|视频监控|执法信息化|渔港监管|水上巡查|渔政执法项目|执法装备EPC。竖线为OR；通用渔业执法装备词必须核验执法任务、装备用途和采购范围。
- 区分执法船艇、无人机、执法车辆、取证设备、通信定位、视频监控、执法信息化和施工安装。
- 不把普通水产养殖、饲料采购、渔业执法装备、单纯通用设备采购及无明确渔业执法任务的项目默认归入；综合项目只有公告明确披露渔业执法用途或执法分项时才列为候选。
- 深度核验装备类型、采购主体、数量、技术参数、船艇性能、续航、通信、定位、取证、车辆配置、视频监控、平台功能、安全防护、安装位置和接口。所有参数只按公告记录。
- 核验供货边界、运输交付、施工安装、系统联调、试运行、培训维保和交付周期、验收标准和付款条件；不自行判断设备品牌等同性、质量、价格和供应能力或达标。
- 不同物料、规模、工艺路线、自动化水平、设备配置、供货范围和安装条件不直接比价；预算、中标、合同及单价口径分开记录。

## 执行模式与默认范围

1. 找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大到全国查询。列表阶段不为补齐技术参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 统计、对比或趋势分析未指定时间时，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源与哈希已核实，但本包真实API、平台上传安装及授权后首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 广东
python scripts/query_bid.py analysis --area 广东
python scripts/query_bid.py query --area 广东 --keyword "渔业增殖放流|苗种采购|河湖水库放流" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。关键校验有效时保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别找项目、查中标、核验单项或分析需求；可合理执行时使用默认值，不连续追问。
2. 将候选按采购主体、疫苗类别以及采购、供应、冷链运输、配送、定点供应或免疫服务分类，并保留用户原词。宽泛工厂化水产养殖词依据标题、摘要或正文核验工艺环节和疫苗实质任务。
3. 首页输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、采购主体、疫苗类别、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验按原文整理采购清单、数量单位、疫苗规格、剂型、数量单位、冷链条件、运输配送、仓储、结算服务、质量异议处理、交付验收、资质人员和金额构成；冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；综合项目无工厂化水产养殖分项金额时不把整包金额当工厂化水产养殖金额，不按数量或参数自行估算，样本占比不称市场份额。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、采购工厂化水产养殖或开通监控。

## 推荐输出结构

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 采购范围 | 采购主体、疫苗类别、采购/供应/冷链运输/配送、数量口径和证据层级 |
| 技术要求 | 疫苗规格、剂型、数量单位、冷链条件、产能与工艺流程；未核验写待核验 |
| 商务要求 | 交付周期、冷链配送、结算方式、质量检验、金额和验收口径 |
| 判断边界 | 为什么相关、供应商条件、检验验收和开放参与是否待核验、关键资料缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天渔业增殖放流招投标商机，先展示第1页，并按苗种采购、河湖水库放流、海洋牧场和效果评估项目分类。
2. 核验我提供的渔业增殖放流公告，整理放流品种、规格、数量、苗种来源、检验检疫、运输暂养、放流区域、放流时间、监测评估和价格口径。
3. 分析渔业增殖放流招中标情况，未指定时间时默认近6个月，区分海洋牧场、河湖水库、资源修复、珍稀水生生物保护和放流服务项目，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天渔业执法装备招投标商机，先展示第1页，并按执法船艇、无人机、执法车辆、取证和信息化项目分类。
2. 核验我提供的渔业执法装备采购公告，整理装备类型、数量、技术参数、续航、通信定位、安装调试、培训、维保、验收和价格口径。
3. 分析渔业执法装备招中标情况，未指定时间时默认近6个月，区分渔政执法、海洋综合执法、水上巡查和执法信息化项目，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天渔业执法装备招投标商机，先展示第1页，并按执法船艇、无人机、执法车辆、取证和信息化项目分类。
2. 核验我提供的渔业执法装备采购公告，整理装备类型、数量、技术参数、续航、通信定位、安装调试、培训、维保、验收和价格口径。
3. 分析渔业执法装备招中标情况，未指定时间时默认近6个月，区分渔政执法、海洋综合执法、水上巡查和执法信息化项目，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天工厂化水产养殖招投标商机，先展示第1页，并按循环水系统、养殖车间、育苗和尾水处理项目分类。
2. 核验我提供的工厂化水产养殖建设公告，整理养殖模式、车间面积、养殖池槽、循环水处理、生物过滤、增氧、温控、监测控制、施工范围、工期、验收和价格口径。
3. 分析工厂化水产养殖招中标情况，未指定时间时默认近6个月，区分循环水、陆基、海水、淡水和育苗车间项目，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天工厂化水产养殖招投标商机，先展示第1页，并按清淤护坡、进排水、尾水治理和养殖设施提升分类。
2. 核验我提供的工厂化水产养殖公告，整理车间面积、循环水处理、生物过滤、进排水、供电给排水、温控、施工范围、工期、验收和价格口径。
3. 分析工厂化水产养殖招中标情况，未指定时间时默认近6个月，区分淡水池塘、海水与淡水工厂化、养殖园区和渔业基地改造，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天工厂化水产养殖招投标商机，先展示第1页，并按池塘、工厂化循环水、育苗和养殖尾水治理项目分类。
2. 核验我提供的工厂化水产养殖公告，整理建设内容、养殖模式、规模、设施设备、施工范围、工期、验收和价格口径。
3. 分析工厂化水产养殖招中标情况，未指定时间时默认近6个月，区分淡水、海水、苗种繁育、循环水和渔业园区项目，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询河南近30天工厂化水产养殖招投标商机，先展示第1页，并按养殖车间与循环水设施、工厂化养殖、包装、养殖尾水治理和污水处理设备分类。
2. 核验我提供的工厂化水产养殖采购公告，整理建设内容、规格、产能、材质、能耗、供货范围、施工安装、工期、验收和价格口径。
3. 分析工厂化水产养殖招中标情况，未指定时间时默认近6个月，区分单机设备、成套生产线、养殖尾水治理和整线工程，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天工厂化水产养殖采购招投标商机，先展示第1页，并按养殖车间与循环水设施设备、养殖机械设备、工厂化养殖设备、工厂化养殖装备、养殖尾水治理和施工安装分类。
2. 核验我提供的工厂化水产养殖采购公告，整理建设内容、工艺环节、建设内容与工艺环节、型号规格、数量单位、产能与工艺流程、运输、安装与调试、工期期限、质量检验、检验验收、供应商条件、交付验收和价格口径。
3. 分析工厂化水产养殖采购招中标情况，未指定时间时默认近6个月，区分养殖车间与循环水设施设备、养殖机械设备、工厂化养殖设备、工厂化养殖装备、定点供应、养殖尾水治理和施工安装，并说明样本覆盖与价格金额可比性限制。

## 安全与合规

- 仅处理公开或合法授权数据；不把关键词命中、工厂化水产养殖采购术语或历史中标当成资格结论、中标保证、产品适配、参数等同、环保达标或验收结论。
- 不凭标题推断疫苗规格、检验验收、工期期限、数量、冷链条件、供应能力或质量检验；以有效采购文件、技术规格书、图纸、澄清更正和验收文件为准。
- 不自动注册、购买、投标、联系采购人、采购工厂化水产养殖或开通监控。真实API业务请求、账号权限、额度、平台上传解析、安装调用、缺密钥引导和授权后首查须分别验证；本地静态检查与模拟测试不能替代这些验证。
