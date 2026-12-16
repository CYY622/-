# -
基于GNRI、CONUT、PNI、TCBI、PLR、SII、age 共 7 个特征，XGboost构建老年非小细胞肺癌患者预后预测模型
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>老年非小细胞肺癌患者预后风险评估工具 V1.0</title>
    <style>
        :root {
            --primary: #1e3a5f;
            --primary-soft: #eef4fa;
            --blue-accent: #2877b8;
            --blue-tint: rgba(40, 119, 184, 0.08);
            --red-tint: rgba(220, 38, 38, 0.06);
            --red-border: #fca5a5;
            --red-text: #b91c1c;
            --red-badge-bg: #fee2e2;
            --blue-badge-bg: #dbeafe;
            --blue-badge-text: #1d4ed8;
            --amber-bg: #fffbeb;
            --amber-border: #fcd34d;
            --amber-text: #92400e;
            --green-bg: #f0fdf4;
            --green-border: #86efac;
            --green-text: #15803d;
            --bg-page: #f4f6f9;
            --card-bg: #ffffff;
            --border: #dde3ea;
            --text-main: #1f2937;
            --text-sub: #4b5563;
            --text-muted: #6b7280;
        }

        * {
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", Arial, sans-serif;
            background: var(--bg-page);
            color: var(--text-main);
            margin: 0;
            padding: 24px 16px;
            line-height: 1.55;
        }

        .page-shell {
            max-width: 1000px;
            margin: 0 auto;
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 16px;
            box-shadow: 0 6px 24px rgba(15, 23, 42, 0.06);
            padding: 24px;
        }

        .hero-box {
            text-align: center;
            padding-bottom: 16px;
        }

        .hero-box h1 {
            margin: 0;
            font-size: 1.45rem;
            font-weight: 700;
            color: var(--primary);
        }

        .hero-sub {
            margin: 8px auto 10px;
            max-width: 760px;
            font-size: 0.9rem;
            color: var(--text-sub);
        }

        .badge {
            display: inline-block;
            padding: 3px 10px;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 600;
        }

        .badge-info {
            background: var(--primary-soft);
            color: var(--primary);
        }

        .badge-danger {
            background: var(--red-badge-bg);
            color: var(--red-text);
        }

        .badge-warn {
            background: #fef3c7;
            color: var(--amber-text);
        }

        .badge-ok {
            background: var(--green-bg);
            color: var(--green-text);
            border: 1px solid var(--green-border);
        }

        .divider {
            height: 1px;
            background: #e5e7eb;
            margin: 20px 0;
        }

        .mod-title {
            margin: 0 0 12px;
            font-size: 1.05rem;
            font-weight: 700;
            color: var(--primary);
        }

        .input-panel {
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 18px;
            background: #fcfcfd;
        }

        .input-grid {
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            gap: 14px;
        }

        @media (max-width: 820px) {
            .input-grid {
                grid-template-columns: repeat(2, minmax(0, 1fr));
            }
        }

        @media (max-width: 540px) {
            .input-grid {
                grid-template-columns: 1fr;
            }
        }

        .field {
            display: flex;
            flex-direction: column;
            min-width: 0;
        }

        .field label {
            font-size: 0.88rem;
            font-weight: 600;
            margin-bottom: 6px;
            color: var(--text-main);
        }

        .req-mark {
            color: var(--red-text);
            margin-left: 2px;
        }

        .unit-tag {
            color: var(--primary);
            font-weight: 600;
            font-size: 0.8rem;
            margin-left: 4px;
        }

        .field input {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 0.94rem;
            background: #ffffff;
        }

        .field input:focus {
            outline: none;
            border-color: var(--blue-accent);
            box-shadow: 0 0 0 3px rgba(40, 119, 184, 0.14);
        }

        .field.invalid input {
            border-color: var(--red-text);
            background: #fef2f2;
        }

        .field-err {
            display: none;
            color: var(--red-text);
            font-size: 0.78rem;
            margin-top: 4px;
        }

        .field-extreme {
            display: none;
            color: var(--amber-text);
            background: var(--amber-bg);
            border: 1px solid var(--amber-border);
            border-radius: 6px;
            padding: 4px 8px;
            font-size: 0.78rem;
            margin-top: 5px;
        }

        .input-foot-note {
            margin-top: 14px;
            padding: 10px 12px;
            border-radius: 8px;
            background: #f8fafc;
            border: 1px dashed #cbd5e1;
            font-size: 0.82rem;
            color: var(--text-sub);
        }

        .action-row {
            display: flex;
            justify-content: flex-end;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 14px;
        }

        .btn {
            padding: 10px 18px;
            border-radius: 8px;
            font-size: 0.9rem;
            font-weight: 600;
            cursor: pointer;
            border: 1px solid transparent;
        }

        .btn-ghost {
            background: #ffffff;
            color: var(--text-sub);
            border-color: #cbd5e1;
        }

        .btn-ghost:hover {
            background: #f8fafc;
        }

        .btn-main {
            background: var(--primary);
            color: #ffffff;
        }

        .btn-main:hover {
            background: #152a46;
        }

        #result-section {
            display: none;
        }

        .core-two-col {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 16px;
            align-items: stretch;
        }

        .score-card {
            background: var(--blue-tint);
            border: 1px solid #bfdbfe;
            border-radius: 12px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .score-top-label {
            font-size: 0.92rem;
            font-weight: 700;
            color: var(--primary);
        }

        .score-num {
            font-size: 2.45rem;
            font-weight: 800;
            color: var(--blue-accent);
            line-height: 1.15;
            margin: 10px 0 12px;
        }

        .score-layers {
            font-size: 0.85rem;
            color: var(--text-main);
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .risk-card {
            border-radius: 12px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: background-color 0.2s ease, border-color 0.2s ease;
        }

        .risk-card.tier-low {
            background: var(--green-bg);
            border: 1px solid var(--green-border);
        }

        .risk-card.tier-mid {
            background: var(--amber-bg);
            border: 1px solid var(--amber-border);
        }

        .risk-card.tier-high {
            background: var(--red-tint);
            border: 1px solid var(--red-border);
        }

        .risk-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            margin-bottom: 10px;
            flex-wrap: wrap;
        }

        .risk-name {
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--primary);
        }

        .risk-details {
            font-size: 0.84rem;
            color: var(--text-sub);
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .dist-box {
            background: rgba(255, 255, 255, 0.9);
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            padding: 9px 11px;
            font-size: 0.82rem;
            color: var(--text-main);
        }

        /* 三分位位置条 */
        .gauge-wrap {
            margin: 6px 0 4px;
            background: rgba(255, 255, 255, 0.9);
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            padding: 12px 12px 10px;
        }

        .gauge-bar {
            position: relative;
            height: 12px;
            border-radius: 999px;
            overflow: visible;
            display: flex;
            margin: 8px 0 10px;
        }

        .gauge-seg {
            height: 100%;
            flex: 1;
        }

        .gauge-seg-low {
            background: #86efac;
            border-radius: 999px 0 0 999px;
        }

        .gauge-seg-mid {
            background: #fcd34d;
        }

        .gauge-seg-high {
            background: #fca5a5;
            border-radius: 0 999px 999px 0;
        }

        .gauge-pin {
            position: absolute;
            top: -5px;
            width: 4px;
            height: 22px;
            background: var(--primary);
            border-radius: 2px;
            transform: translateX(-50%);
            box-shadow: 0 0 0 2px #ffffff;
        }

        .gauge-labels {
            display: flex;
            justify-content: space-between;
            font-size: 0.74rem;
            color: var(--text-muted);
        }

        .caption-note {
            margin: 8px 0 0;
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        .chart-card {
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 16px 18px;
            background: #fcfcfd;
        }

        .svg-wrap {
            width: 100%;
            overflow-x: auto;
        }

        .table-wrap {
            overflow-x: auto;
            border: 1px solid var(--border);
            border-radius: 10px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.86rem;
        }

        th, td {
            padding: 10px 12px;
            border-bottom: 1px solid #e5e7eb;
            text-align: left;
            vertical-align: top;
        }

        th {
            background: #f8fafc;
            color: var(--text-sub);
            font-weight: 600;
        }

        tr:last-child td {
            border-bottom: none;
        }

        .tip-stack {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .tip-high {
            display: inline-block;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.78rem;
            font-weight: 600;
            background: var(--red-badge-bg);
            color: var(--red-text);
            border: 1px solid #fca5a5;
            width: fit-content;
        }

        .tip-low {
            display: inline-block;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.78rem;
            font-weight: 600;
            background: var(--blue-badge-bg);
            color: var(--blue-badge-text);
            border: 1px solid #93c5fd;
            width: fit-content;
        }

        .tip-range {
            display: inline-block;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.78rem;
            font-weight: 600;
            background: var(--amber-bg);
            border: 1px solid var(--amber-border);
            color: var(--amber-text);
            width: fit-content;
        }

        .bottom-collapses {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 20px;
        }

        details.collapse-card {
            border: 1px solid var(--border);
            border-radius: 10px;
            background: #f8fafc;
            padding: 12px 16px;
        }

        details.collapse-card summary {
            cursor: pointer;
            font-weight: 700;
            color: var(--primary);
            font-size: 0.94rem;
        }

        .collapse-body {
            margin-top: 12px;
            font-size: 0.85rem;
            color: var(--text-sub);
        }

        .collapse-body h4 {
            margin: 12px 0 6px;
            font-size: 0.9rem;
            color: var(--text-main);
        }

        .collapse-body ul {
            margin: 4px 0 8px;
            padding-left: 20px;
        }

        .collapse-body li {
            margin-bottom: 4px;
        }

        pre.mono-block {
            margin: 6px 0 0;
            padding: 10px 12px;
            background: #ffffff;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
            font-size: 0.78rem;
            overflow-x: auto;
            color: #0f172a;
        }

        .trace-content {
            margin-top: 12px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
    </style>
</head>
<body>
<div class="page-shell">
    <div class="hero-box">
        <h1 id="page-title">老年非小细胞肺癌患者预后风险评估工具 V1.0</h1>
        <div class="hero-sub">基于 GNRI、CONUT、PNI、TCBI、PLR、SII 与年龄七项特征的预后风险评分与三分位风险分层研究工具</div>
        <span class="badge badge-info">临床科研工具 · 非临床诊断系统</span>
    </div>

    <div class="divider"></div>

    <div class="input-panel">
        <div class="mod-title">七项模型特征输入</div>
        <div class="input-grid">
            <div class="field" id="field-gnri">
                <label for="in-gnri">GNRI<span class="req-mark">*</span><span class="unit-tag">(老年营养风险指数)</span></label>
                <input type="number" id="in-gnri" placeholder="例如：98.5（必填）" step="0.01" required>
                <div class="field-err" id="err-gnri">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-gnri">数值提醒：GNRI 通常位于 50–130 区间，请核对录入值。</div>
            </div>

            <div class="field" id="field-conut">
                <label for="in-conut">CONUT<span class="req-mark">*</span><span class="unit-tag">(控制营养状态评分，0–12分)</span></label>
                <input type="number" id="in-conut" placeholder="例如：3（必填）" step="1" required>
                <div class="field-err" id="err-conut">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-conut">数值提醒：CONUT 常规评分为 0–12 分，请核对录入值。</div>
            </div>

            <div class="field" id="field-pni">
                <label for="in-pni">PNI<span class="req-mark">*</span><span class="unit-tag">(预后营养指数)</span></label>
                <input type="number" id="in-pni" placeholder="例如：46.2（必填）" step="0.01" required>
                <div class="field-err" id="err-pni">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-pni">数值提醒：PNI 通常位于 20–70 区间，请核对录入值。</div>
            </div>

            <div class="field" id="field-tcbi">
                <label for="in-tcbi">TCBI<span class="req-mark">*</span><span class="unit-tag">(按建模口径输入)</span></label>
                <input type="number" id="in-tcbi" placeholder="请按建模口径填写（必填）" step="0.0001" required>
                <div class="field-err" id="err-tcbi">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-tcbi">数值提醒：当前 TCBI 绝对值较大，请确认与模型训练时的转换口径一致。</div>
            </div>

            <div class="field" id="field-plr">
                <label for="in-plr">PLR<span class="req-mark">*</span><span class="unit-tag">(血小板/淋巴细胞比值)</span></label>
                <input type="number" id="in-plr" placeholder="例如：150.0（必填）" step="0.1" required>
                <div class="field-err" id="err-plr">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-plr">数值提醒：PLR 常规大于 0 且多低于 1000，请核对录入值。</div>
            </div>

            <div class="field" id="field-sii">
                <label for="in-sii">SII<span class="req-mark">*</span><span class="unit-tag">(全身免疫炎症指数)</span></label>
                <input type="number" id="in-sii" placeholder="例如：600.0（必填）" step="0.1" required>
                <div class="field-err" id="err-sii">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-sii">数值提醒：SII 大于 5000 或小于 0，请核对单位及计算口径。</div>
            </div>

            <div class="field" id="field-age">
                <label for="in-age">年龄 (age)<span class="req-mark">*</span><span class="unit-tag">(岁)</span></label>
                <input type="number" id="in-age" placeholder="例如：70（必填）" step="1" required>
                <div class="field-err" id="err-age">必填项：请输入有效数值</div>
                <div class="field-extreme" id="ext-age">数值提醒：本模型面向老年人群，请核对年龄输入是否准确。</div>
            </div>
        </div>

        <div class="input-foot-note">
            请确保各项指标采用与模型训练阶段完全一致的计算公式、单位及转换口径（如是否经过标准化或对数转换）。极端数值仅触发核对提醒，不阻断计算。
        </div>

        <div class="action-row">
            <button type="button" class="btn btn-ghost" onclick="fillExample()">填入示例数据</button>
            <button type="button" class="btn btn-ghost" onclick="clearAll()">清空重置</button>
            <button type="button" class="btn btn-main" onclick="runEvaluation()">执行评估</button>
        </div>
    </div>

    <div id="result-section">
        <div class="divider"></div>

        <div class="core-two-col">
            <div class="score-card">
                <div>
                    <div class="score-top-label">综合预后风险评分（Risk Score）</div>
                    <div class="score-num" id="out-score">0.0000</div>
                </div>
                <div class="score-layers">
                    <div><strong>1. 最终风险得分：</strong><span id="out-score-line">0.0000</span></div>
                    <div><strong>2. 分层界值：</strong>三分位数界值 T<sub>1</sub> = -0.3319（33.3%），T<sub>2</sub> = 0.3512（66.7%）</div>
                    <div><strong>3. 解释：</strong>得分越高代表模型估计的不良预后相对风险越高，仅作科研参考。</div>
                </div>
            </div>

            <div class="risk-card tier-mid" id="risk-card-box">
                <div>
                    <div class="risk-head">
                        <span class="risk-name" id="out-risk-title">当前分层：中危组</span>
                        <span class="badge badge-warn" id="out-risk-badge">33.4%–66.6% 分位</span>
                    </div>

                    <div class="gauge-wrap">
                        <div style="font-size: 0.78rem; font-weight: 600; color: var(--text-sub);">当前得分在三分位风险区间中的相对位置</div>
                        <div class="gauge-bar">
                            <div class="gauge-seg gauge-seg-low"></div>
                            <div class="gauge-seg gauge-seg-mid"></div>
                            <div class="gauge-seg gauge-seg-high"></div>
                            <div class="gauge-pin" id="out-gauge-pin" style="left: 50%;"></div>
                        </div>
                        <div class="gauge-labels">
                            <span>低危区</span>
                            <span>T<sub>1</sub> = -0.3319</span>
                            <span>T<sub>2</sub> = 0.3512</span>
                            <span>高危区</span>
                        </div>
                    </div>

                    <div class="risk-details">
                        <div class="dist-box" id="out-risk-compare"></div>
                        <div id="out-risk-rule">
                            <strong>三分位分层规则：</strong>Risk Score &lt; -0.3319 为低危组（0–33.3%）；-0.3319 ≤ Risk Score &lt; 0.3512 为中危组（33.4%–66.6%）；Risk Score ≥ 0.3512 为高危组（66.7%–100%）。
                        </div>
                    </div>
                </div>
                <p class="caption-note" style="color: var(--text-sub); margin-top: 10px;">
                    风险分层基于训练集风险评分的三分位数划定，不等同于临床分期或独立治疗决策依据。
                </p>
            </div>
        </div>

        <div class="divider"></div>

        <div class="chart-card">
            <div class="mod-title">七项特征对风险总分的单项贡献分布（β<sub>i</sub> × X<sub>i</sub>）</div>
            <div class="svg-wrap" id="out-contrib-chart"></div>
            <p class="caption-note">
                统计量说明：红色柱体（正值）表示该特征拉高风险总分，蓝色柱体（负值）表示该特征拉低风险总分；各项贡献与补偿常数之和等于最终 Risk Score。
            </p>
        </div>

        <div class="divider"></div>

        <div class="mod-title">输入特征明细与单项贡献核对</div>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>特征指标</th>
                        <th>输入值 (X<sub>i</sub>)</th>
                        <th>模型系数 (β<sub>i</sub>)</th>
                        <th>单项贡献 (β<sub>i</sub> × X<sub>i</sub>)</th>
                        <th>作用方向与核对提示</th>
                    </tr>
                </thead>
                <tbody id="out-input-rows"></tbody>
            </table>
        </div>
        <p class="caption-note">
            注：方向标签反映该系数在公式中的正负号，常规范围提醒不改变模型最终计算值。
        </p>

        <div class="bottom-collapses">
            <details class="collapse-card" id="collapse-params">
                <summary>模型参数与算法口径说明</summary>
                <div class="collapse-body">
                    <h4>一、风险评分计算公式</h4>
                    <ul>
                        <li><strong>七项模型特征</strong>：GNRI、CONUT、PNI、TCBI、PLR、SII、age。</li>
                        <li><strong>线性风险评分公式</strong>：<br>
                            Risk Score = -0.03616 × GNRI + 0.05444 × CONUT - 0.01768 × PNI - 1.34260 × TCBI + 0.00241 × PLR + 0.00032 × SII + 0.03763 × age（若配置中心化/截距补偿项，将自动叠加）。
                        </li>
                    </ul>

                    <h4>二、三分位数风险分层标准</h4>
                    <ul>
                        <li><strong>低危组（0–33.3%）</strong>：Risk Score &lt; -0.3319</li>
                        <li><strong>中危组（33.4%–66.6%）</strong>：-0.3319 ≤ Risk Score &lt; 0.3512</li>
                        <li><strong>高危组（66.7%–100%）</strong>：Risk Score ≥ 0.3512</li>
                    </ul>
                    <pre class="mono-block" id="out-model-params"></pre>
                </div>
            </details>

            <details class="collapse-card" id="collapse-info">
                <summary>模型信息与使用限制</summary>
                <div class="collapse-body">
                    <ul>
                        <li><strong>适用人群</strong>：老年非小细胞肺癌（NSCLC）患者预后风险研究队列。</li>
                        <li><strong>参数核对说明</strong>：本工具严格按配置的模型系数与三分位界值执行运算。若后续对 PNI 符号、TCBI 预处理口径或线性得分中心化常数有调整，可直接修改脚本顶部 <code>CONFIG</code> 参数块。</li>
                        <li><strong>使用限制</strong>：本网页仅用于临床科研展示与学术交流，不能替代临床医师的诊疗判断、病理分期评估或个体化治疗决策。</li>
                    </ul>
                </div>
            </details>

            <details class="collapse-card" id="collapse-trace">
                <summary>查看计算详情（模型计算结果可追溯）</summary>
                <div class="trace-content" id="out-trace-content"></div>
            </details>
        </div>
    </div>
</div>

<script>
    // =========================================================================
    // 核心参数配置区（后续如需修改标题、医院署名、系数符号、截距/中心化常数或界值，直接改这里）
    // =========================================================================
    const CONFIG = {
        pageTitle: "老年非小细胞肺癌患者预后风险评估工具 V1.0",
        // 若后续核对发现公式有截距项或中心化均值偏移（如减去 LP_mean），直接填入此处
        offset: 0,
        // 三分位数风险分层界值
        cutoffs: {
            t1: -0.3319, // 33.3% 分位数（低/中危界值）
            t2:  0.3512  // 66.7% 分位数（中/高危界值）
        },
        // 七项特征系数（注：若后续核对 PNI 为正号，仅需将下方 pni 改为 0.01768）
        coef: {
            gnri:  -0.03616,
            conut:  0.05444,
            pni:   -0.01768,
            tcbi:  -1.34260,
            plr:    0.00241,
            sii:    0.00032,
            age:    0.03763
        }
    };

    const VARS = ["gnri", "conut", "pni", "tcbi", "plr", "sii", "age"];

    const META = [
        { key: "gnri",  label: "GNRI",  cnName: "老年营养风险指数",   isExt: (v) => v < 50 || v > 130,   extMsg: "超出常规范围 (50–130)" },
        { key: "conut", label: "CONUT", cnName: "控制营养状态评分",   isExt: (v) => v < 0 || v > 12,     extMsg: "超出常规评分 (0–12)" },
        { key: "pni",   label: "PNI",   cnName: "预后营养指数",       isExt: (v) => v < 20 || v > 70,    extMsg: "超出常规范围 (20–70)" },
        { key: "tcbi",  label: "TCBI",  cnName: "甘油三酯-胆固醇-体重指数", isExt: (v) => Math.abs(v) > 20, extMsg: "绝对值较大，请核对建模量纲" },
        { key: "plr",   label: "PLR",   cnName: "血小板/淋巴细胞比值", isExt: (v) => v <= 0 || v > 1000,  extMsg: "超出常规范围 (0–1000)" },
        { key: "sii",   label: "SII",   cnName: "全身免疫炎症指数",   isExt: (v) => v <= 0 || v > 5000,  extMsg: "超出常规范围 (0–5000)" },
        { key: "age",   label: "age",   cnName: "年龄（岁）",         isExt: (v) => v < 60 || v > 105,   extMsg: "超出常见老年范围 (60–105)" }
    ];

    function initPage() {
        document.title = CONFIG.pageTitle;
        document.getElementById("page-title").textContent = CONFIG.pageTitle;
        document.getElementById("out-model-params").textContent = JSON.stringify({
            模型名称: "老年非小细胞肺癌七特征预后风险评分模型",
            模型系数: CONFIG.coef,
            常数补偿项_offset: CONFIG.offset,
            三分位分层界值: {
                "低危组 (0-33.3%)": `< ${CONFIG.cutoffs.t1}`,
                "中危组 (33.4%-66.6%)": `[${CONFIG.cutoffs.t1}, ${CONFIG.cutoffs.t2})`,
                "高危组 (66.7%-100%)": `>= ${CONFIG.cutoffs.t2}`
            }
        }, null, 2);
    }

    function fillExample() {
        const sample = {
            gnri: 95.0,
            conut: 3,
            pni: 45.0,
            tcbi: 0.20,
            plr: 180.0,
            sii: 750.0,
            age: 72
        };
        VARS.forEach((k) => {
            document.getElementById("in-" + k).value = sample[k];
            document.getElementById("field-" + k).classList.remove("invalid");
            document.getElementById("err-" + k).style.display = "none";
            document.getElementById("ext-" + k).style.display = "none";
        });
    }

    function clearAll() {
        VARS.forEach((k) => {
            document.getElementById("in-" + k).value = "";
            document.getElementById("field-" + k).classList.remove("invalid");
            document.getElementById("err-" + k).style.display = "none";
            document.getElementById("ext-" + k).style.display = "none";
        });
        document.getElementById("result-section").style.display = "none";
        document.getElementById("out-trace-content").innerHTML = "";
    }

    function computeModel(rawData) {
        const contributions = {};
        let linearSum = CONFIG.offset;

        VARS.forEach((k) => {
            const c = CONFIG.coef[k] * rawData[k];
            contributions[k] = c;
            linearSum += c;
        });

        const { t1, t2 } = CONFIG.cutoffs;
        let tierKey, tierName, tierBadge, badgeCls, cardCls, reasonText;

        if (linearSum < t1) {
            tierKey = "low";
            tierName = "低危组";
            tierBadge = "低风险分层（0–33.3% 分位）";
            badgeCls = "badge-ok";
            cardCls = "tier-low";
            reasonText = `当前 Risk Score（${linearSum.toFixed(4)}）低于低/中危界值 T1（${t1}），差值为 ${(linearSum - t1).toFixed(4)}，归入低危组。`;
        } else if (linearSum < t2) {
            tierKey = "mid";
            tierName = "中危组";
            tierBadge = "中风险分层（33.4%–66.6% 分位）";
            badgeCls = "badge-warn";
            cardCls = "tier-mid";
            reasonText = `当前 Risk Score（${linearSum.toFixed(4)}）介于 T1（${t1}）与 T2（${t2}）之间，归入中危组。`;
        } else {
            tierKey = "high";
            tierName = "高危组";
            tierBadge = "高风险分层（66.7%–100% 分位）";
            badgeCls = "badge-danger";
            cardCls = "tier-high";
            reasonText = `当前 Risk Score（${linearSum.toFixed(4)}）大于等于中/高危界值 T2（${t2}），超出界值 +${(linearSum - t2).toFixed(4)}，归入高危组。`;
        }

        // 将分数映射到三分位视觉条 [0%, 100%]，使 T1 精准位于 33.3%，T2 精准位于 66.7%
        const span = Math.max(t2 - t1, 0.2);
        const minAxis = t1 - span;
        const rawPct = ((linearSum - minAxis) / (3 * span)) * 100;
        const gaugePct = Math.max(2, Math.min(98, rawPct));

        return {
            rawData,
            contributions,
            riskScore: linearSum,
            tierKey,
            tierName,
            tierBadge,
            badgeCls,
            cardCls,
            reasonText,
            gaugePct
        };
    }

    function renderContribChart(contributions) {
        const width = 700;
        const height = 230;
        const padLeft = 60;
        const padRight = 24;
        const padTop = 26;
        const padBottom = 38;
        const plotW = width - padLeft - padRight;
        const plotH = height - padTop - padBottom;

        const vals = VARS.map((k) => contributions[k]);
        const maxAbs = Math.max(0.5, ...vals.map((v) => Math.abs(v)));
        const bound = Math.ceil(maxAbs * 10) / 10;

        const zeroY = padTop + plotH / 2;
        const colW = plotW / VARS.length;
        const barW = Math.min(42, colW * 0.46);

        let barsSvg = "";
        META.forEach((m, idx) => {
            const val = contributions[m.key];
            const cx = padLeft + idx * colW + colW / 2;
            const scaledH = (Math.abs(val) / bound) * (plotH / 2);
            const y = val >= 0 ? zeroY - scaledH : zeroY;
            const fill = val >= 0 ? "#dc2626" : "#2877b8";
            const signPrefix = val > 0 ? "+" : "";

            barsSvg += `<rect x="${(cx - barW / 2).toFixed(1)}" y="${y.toFixed(1)}" width="${barW.toFixed(1)}" height="${Math.max(2, scaledH).toFixed(1)}" rx="4" fill="${fill}" fill-opacity="0.85" />`;
            const valLabelY = val >= 0
                ? Math.max(15, y - 6)
                : Math.min(height - padBottom - 4, y + scaledH + 13);
            barsSvg += `<text x="${cx.toFixed(1)}" y="${valLabelY.toFixed(1)}" text-anchor="middle" font-size="11" fill="#1f2937" font-weight="600">${signPrefix}${val.toFixed(3)}</text>`;
            barsSvg += `<text x="${cx.toFixed(1)}" y="${(height - 12).toFixed(1)}" text-anchor="middle" font-size="11" fill="#374151" font-weight="700">${m.label}</text>`;
        });

        document.getElementById("out-contrib-chart").innerHTML = `
            <svg viewBox="0 0 ${width} ${height}" width="100%" height="${height}" role="img" aria-label="七项特征单项贡献柱状图">
                <line x1="${padLeft}" y1="${padTop}" x2="${padLeft}" y2="${padTop + plotH}" stroke="#cbd5e1" stroke-width="1" />
                <line x1="${padLeft}" y1="${zeroY.toFixed(1)}" x2="${width - padRight}" y2="${zeroY.toFixed(1)}" stroke="#64748b" stroke-width="1.2" stroke-dasharray="4,3" />
                <text x="${padLeft - 8}" y="${padTop + 6}" text-anchor="end" font-size="11" fill="#6b7280">+${bound.toFixed(1)}</text>
                <text x="${padLeft - 8}" y="${zeroY + 4}" text-anchor="end" font-size="11" fill="#6b7280">0.0</text>
                <text x="${padLeft - 8}" y="${padTop + plotH}" text-anchor="end" font-size="11" fill="#6b7280">-${bound.toFixed(1)}</text>
                ${barsSvg}
            </svg>
        `;
    }

    function runEvaluation() {
        let invalid = false;
        const rawData = {};

        VARS.forEach((k) => {
            document.getElementById("ext-" + k).style.display = "none";
            const rawStr = document.getElementById("in-" + k).value.trim();
            const numVal = Number(rawStr);
            if (rawStr === "" || !Number.isFinite(numVal)) {
                document.getElementById("field-" + k).classList.add("invalid");
                document.getElementById("err-" + k).style.display = "block";
                invalid = true;
            } else {
                document.getElementById("field-" + k).classList.remove("invalid");
                document.getElementById("err-" + k).style.display = "none";
                rawData[k] = numVal;
                const m = META.find((item) => item.key === k);
                if (m && m.isExt(numVal)) {
                    document.getElementById("ext-" + k).style.display = "block";
                }
            }
        });

        if (invalid) return;

        const res = computeModel(rawData);
        const scoreStr = res.riskScore.toFixed(4);

        document.getElementById("result-section").style.display = "block";
        document.getElementById("out-score").textContent = scoreStr;
        document.getElementById("out-score-line").textContent = scoreStr;

        const riskCard = document.getElementById("risk-card-box");
        riskCard.className = "risk-card " + res.cardCls;

        document.getElementById("out-risk-title").textContent = "当前分层：" + res.tierName;
        const badgeEl = document.getElementById("out-risk-badge");
        badgeEl.textContent = res.tierBadge;
        badgeEl.className = "badge " + res.badgeCls;

        document.getElementById("out-gauge-pin").style.left = res.gaugePct.toFixed(1) + "%";
        document.getElementById("out-risk-compare").innerHTML =
            `<strong>判定依据：</strong>${res.reasonText}`;

        renderContribChart(res.contributions);

        const tbody = document.getElementById("out-input-rows");
        tbody.innerHTML = "";
        META.forEach((m) => {
            const val = rawData[m.key];
            const beta = CONFIG.coef[m.key];
            const contrib = res.contributions[m.key];
            const dirBadge = beta >= 0
                ? `<span class="tip-high">正向危险因素（系数为正）</span>`
                : `<span class="tip-low">负向保护因素（系数为负）</span>`;
            const extBadge = m.isExt(val)
                ? `<span class="tip-range">核对提醒：${m.extMsg}</span>`
                : "";

            const tr = document.createElement("tr");
            tr.innerHTML =
                `<td><strong>${m.label}</strong><br><span style="color:var(--text-muted);font-size:0.78rem;">${m.cnName}</span></td>` +
                `<td>${val}</td>` +
                `<td>${beta >= 0 ? "+" : ""}${beta.toFixed(5)}</td>` +
                `<td><strong>${contrib >= 0 ? "+" : ""}${contrib.toFixed(5)}</strong></td>` +
                `<td><div class="tip-stack">${dirBadge}${extBadge}</div></td>`;
            tbody.appendChild(tr);
        });

        const rawDump = {};
        const contribDump = {};
        META.forEach((m) => {
            rawDump[m.label] = rawData[m.key];
            contribDump[`${m.label} (${CONFIG.coef[m.key]} × ${rawData[m.key]})`] = Number(res.contributions[m.key].toFixed(6));
        });

        document.getElementById("out-trace-content").innerHTML =
            `<div><strong>1. 七项特征原始输入值</strong><pre class="mono-block">${JSON.stringify(rawDump, null, 2)}</pre></div>` +
            `<div><strong>2. 各特征加权乘积（βᵢ × Xᵢ）</strong><pre class="mono-block">${JSON.stringify(contribDump, null, 2)}</pre></div>` +
            `<div><strong>3. 最终 Risk Score 与三分位分层结果</strong><pre class="mono-block">常数补偿项 (offset) = ${CONFIG.offset.toFixed(6)}\n最终 Risk Score     = ${res.riskScore.toFixed(6)}\n三分位界值          = T1 (${CONFIG.cutoffs.t1}) / T2 (${CONFIG.cutoffs.t2})\n最终风险分层        = ${res.tierName}</pre></div>`;
    }

    initPage();
</script>
</body>
</html>
