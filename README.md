# Power-angle-curve-of-synchronous-generator
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Synchronous Generator Analysis</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }
        
        h1 {
            color: #11998e;
            text-align: center;
            margin-bottom: 10px;
            font-size: 28px;
        }
        
        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 14px;
        }
        
        .setup-section {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        
        .section-title {
            color: #11998e;
            margin-bottom: 15px;
            font-size: 18px;
            font-weight: 600;
        }
        
        .param-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .param-item {
            display: flex;
            flex-direction: column;
        }
        
        .param-item label {
            font-weight: 600;
            color: #333;
            margin-bottom: 5px;
            font-size: 14px;
        }
        
        .param-item input {
            padding: 10px;
            border: 2px solid #11998e;
            border-radius: 5px;
            font-size: 16px;
        }
        
        .scale-section {
            background: #fff3cd;
            padding: 15px;
            border-radius: 8px;
            margin-top: 15px;
            border-left: 4px solid #ffc107;
        }
        
        .row-setup {
            text-align: center;
            margin-top: 20px;
        }
        
        .row-setup input {
            padding: 10px 15px;
            border: 2px solid #11998e;
            border-radius: 5px;
            font-size: 16px;
            width: 100px;
            text-align: center;
            margin: 0 10px;
        }
        
        .btn {
            background: #11998e;
            color: white;
            border: none;
            padding: 12px 40px;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
            margin: 10px 5px;
            transition: background 0.3s;
        }
        
        .btn:hover {
            background: #0d7a6f;
        }
        
        .btn-secondary {
            background: #6c757d;
        }
        
        .btn-secondary:hover {
            background: #5a6268;
        }
        
        .data-section {
            display: none;
            margin-bottom: 30px;
        }
        
        .table-container {
            overflow-x: auto;
            margin-bottom: 20px;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        
        th {
            background: #11998e;
            color: white;
            padding: 12px;
            text-align: center;
            font-weight: 600;
            font-size: 13px;
        }
        
        td {
            padding: 10px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }
        
        input[type="number"] {
            width: 100%;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            text-align: center;
            font-size: 14px;
        }
        
        input[type="number"]:focus {
            outline: none;
            border-color: #11998e;
        }
        
        .calculated {
            background: #e8f8f5;
            font-weight: 600;
            color: #0d7a6f;
        }
        
        .action-buttons {
            text-align: center;
            margin: 20px 0;
        }
        
        .results-section {
            display: none;
            margin-top: 30px;
        }
        
        .calculations-box {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        
        .calculations-box h3 {
            color: #11998e;
            margin-bottom: 15px;
        }
        
        .calc-step {
            background: white;
            padding: 20px;
            margin: 15px 0;
            border-radius: 8px;
            border-left: 4px solid #11998e;
        }
        
        .calc-label {
            font-weight: bold;
            color: #11998e;
            margin-bottom: 15px;
            font-size: 16px;
        }
        
        .formula-line {
            margin: 15px 0;
            padding: 10px;
            background: #f8f9fa;
            border-radius: 5px;
        }
        
        .formula-name {
            font-weight: 600;
            color: #333;
            margin-bottom: 8px;
        }
        
        .fraction {
            display: inline-block;
            text-align: center;
            vertical-align: middle;
        }
        
        .fraction-numerator {
            display: block;
            border-bottom: 2px solid #333;
            padding-bottom: 3px;
            margin-bottom: 3px;
        }
        
        .fraction-denominator {
            display: block;
            padding-top: 3px;
        }
        
        .formula-step {
            font-size: 16px;
            color: #444;
            margin: 8px 0;
            line-height: 2;
        }
        
        .result-value {
            color: #d63031;
            font-weight: bold;
            font-size: 18px;
            margin-top: 10px;
            padding: 10px;
            background: #ffe5e5;
            border-radius: 5px;
            display: inline-block;
        }
        
        canvas {
            max-height: 500px;
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            h1 {
                font-size: 22px;
            }
            
            table {
                font-size: 11px;
            }
            
            th, td {
                padding: 6px 3px;
            }
            
            .formula-step {
                font-size: 14px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>⚡ Synchronous Generator Analysis Tool</h1>
        <p class="subtitle">Power Angle Curve - Electrical & Electronics Laboratory</p>
        
        <!-- Setup Section -->
        <div class="setup-section" id="setupSection">
            <h3 class="section-title">Configuration Parameters</h3>
            
            <div class="param-grid">
                <div class="param-item">
                    <label>Wattmeter Factor (K):</label>
                    <input type="number" id="factorK" step="any" placeholder="e.g., 2">
                </div>
                <div class="param-item">
                    <label>Power Factor (n):</label>
                    <input type="number" id="powerFactorN" step="any" placeholder="e.g., 0.85">
                </div>
                <div class="param-item">
                    <label>No-Load Voltage (V₀) in Volts:</label>
                    <input type="number" id="noLoadVo" step="any" placeholder="e.g., 400">
                </div>
            </div>
            
            <div class="scale-section">
                <h4 style="color: #856404; margin-bottom: 10px;">📊 Graph Scale Settings</h4>
                <div class="param-grid">
                    <div class="param-item">
                        <label>X-axis: 1 unit = ___ % Efficiency</label>
                        <input type="number" id="xAxisScale" step="any" value="5" placeholder="e.g., 5">
                    </div>
                    <div class="param-item">
                        <label>Y-axis: 1 unit = ___ Load</label>
                        <input type="number" id="yAxisScale" step="any" value="20" placeholder="e.g., 20">
                    </div>
                </div>
            </div>
            
            <div class="row-setup">
                <label style="font-weight: 600; color: #333;">Number of Data Rows:</label>
                <input type="number" id="rowCount" min="2" max="20" value="4">
                <button class="btn" onclick="generateTable()">Create Table</button>
            </div>
        </div>
        
        <!-- Data Entry Section -->
        <div class="data-section" id="dataSection">
            <div class="table-container">
                <table id="dataTable">
                    <thead>
                        <tr>
                            <th>Sl. No</th>
                            <th>Iₐ<br>(Amps)</th>
                            <th>Vₐ<br>(Volts)</th>
                            <th>w₁<br>(Watts)</th>
                            <th>If<br>(Amps)</th>
                            <th>w₂<br>(Watts)</th>
                            <th>IL<br>(Amps)</th>
                            <th>VL<br>(Volts)</th>
                            <th>W₁<br>(Calculated)</th>
                            <th>W₂<br>(Calculated)</th>
                            <th>% Efficiency<br>(Calculated)</th>
                            <th>% Regulation<br>(Calculated)</th>
                        </tr>
                    </thead>
                    <tbody id="dataBody">
                    </tbody>
                </table>
            </div>
            
            <div class="action-buttons">
                <button class="btn" onclick="calculateResults()">Calculate & Generate Graph</button>
                <button class="btn btn-secondary" onclick="resetTool()">Reset</button>
            </div>
        </div>
        
        <!-- Results Section -->
        <div class="results-section" id="resultsSection">
            <div class="calculations-box">
                <h3>📐 Detailed Calculations</h3>
                <div id="calculationsDisplay"></div>
            </div>
            
            <canvas id="efficiencyChart"></canvas>
        </div>
    </div>
    
    <script>
        let chartInstance = null;
        
        function generateTable() {
            const K = parseFloat(document.getElementById('factorK').value);
            const n = parseFloat(document.getElementById('powerFactorN').value);
            const Vo = parseFloat(document.getElementById('noLoadVo').value);
            
            if (isNaN(K) || isNaN(n) || isNaN(Vo)) {
                alert('Please fill in all configuration parameters (K, n, V₀) before creating the table');
                return;
            }
            
            const rowCount = parseInt(document.getElementById('rowCount').value);
            if (rowCount < 2 || rowCount > 20) {
                alert('Please enter a number between 2 and 20');
                return;
            }
            
            const tbody = document.getElementById('dataBody');
            tbody.innerHTML = '';
            
            for (let i = 1; i <= rowCount; i++) {
                const row = tbody.insertRow();
                row.innerHTML = `
                    <td>${i}</td>
                    <td><input type="number" step="any" id="ia${i}" oninput="calculateRow(${i})"></td>
                    <td><input type="number" step="any" id="va${i}" oninput="calculateRow(${i})"></td>
                    <td><input type="number" step="any" id="w1${i}" oninput="calculateRow(${i})"></td>
                    <td><input type="number" step="any" id="if${i}"></td>
                    <td><input type="number" step="any" id="w2${i}" oninput="calculateRow(${i})"></td>
                    <td><input type="number" step="any" id="il${i}"></td>
                    <td><input type="number" step="any" id="vl${i}" oninput="calculateRow(${i})"></td>
                    <td class="calculated" id="W1_${i}">-</td>
                    <td class="calculated" id="W2_${i}">-</td>
                    <td class="calculated" id="eff${i}">-</td>
                    <td class="calculated" id="reg${i}">-</td>
                `;
            }
            
            document.getElementById('dataSection').style.display = 'block';
            document.getElementById('resultsSection').style.display = 'none';
        }
        
        function calculateRow(rowNum) {
            const K = parseFloat(document.getElementById('factorK').value);
            const n = parseFloat(document.getElementById('powerFactorN').value);
            const Vo = parseFloat(document.getElementById('noLoadVo').value);
            
            const ia = parseFloat(document.getElementById(`ia${rowNum}`).value);
            const va = parseFloat(document.getElementById(`va${rowNum}`).value);
            const w1 = parseFloat(document.getElementById(`w1${rowNum}`).value);
            const w2 = parseFloat(document.getElementById(`w2${rowNum}`).value);
            const vl = parseFloat(document.getElementById(`vl${rowNum}`).value);
            
            if (!isNaN(w1) && !isNaN(K)) {
                const W1 = w1 * K;
                document.getElementById(`W1_${rowNum}`).textContent = W1.toFixed(2);
            } else {
                document.getElementById(`W1_${rowNum}`).textContent = '-';
            }
            
            if (!isNaN(w2) && !isNaN(K)) {
                const W2 = w2 * K;
                document.getElementById(`W2_${rowNum}`).textContent = W2.toFixed(2);
            } else {
                document.getElementById(`W2_${rowNum}`).textContent = '-';
            }
            
            if (!isNaN(w1) && !isNaN(w2) && !isNaN(K) && !isNaN(ia) && !isNaN(va) && !isNaN(n) && ia !== 0 && va !== 0 && n !== 0) {
                const W1 = w1 * K;
                const W2 = w2 * K;
                const efficiency = ((W1 + W2) / (va * ia * n)) * 100;
                document.getElementById(`eff${rowNum}`).textContent = efficiency.toFixed(2) + '%';
            } else {
                document.getElementById(`eff${rowNum}`).textContent = '-';
            }
            
            if (!isNaN(vl) && !isNaN(Vo) && vl !== 0) {
                const regulation = ((Vo - vl) / vl) * 100;
                document.getElementById(`reg${rowNum}`).textContent = regulation.toFixed(2) + '%';
            } else {
                document.getElementById(`reg${rowNum}`).textContent = '-';
            }
        }
        
        function calculateResults() {
            const K = parseFloat(document.getElementById('factorK').value);
            const n = parseFloat(document.getElementById('powerFactorN').value);
            const Vo = parseFloat(document.getElementById('noLoadVo').value);
            const rowCount = parseInt(document.getElementById('rowCount').value);
            
            const data = [];
            let calculationsHTML = '';
            let resultsTableHTML = '';
            
            for (let i = 1; i <= rowCount; i++) {
                const ia = parseFloat(document.getElementById(`ia${i}`).value);
                const va = parseFloat(document.getElementById(`va${i}`).value);
                const w1 = parseFloat(document.getElementById(`w1${i}`).value);
                const w2 = parseFloat(document.getElementById(`w2${i}`).value);
                const iField = parseFloat(document.getElementById(`if${i}`).value);
                const il = parseFloat(document.getElementById(`il${i}`).value);
                const vl = parseFloat(document.getElementById(`vl${i}`).value);
                
                if (isNaN(ia) || isNaN(va) || isNaN(w1) || isNaN(w2) || isNaN(vl)) {
                    alert(`Please fill in all required fields for row ${i}`);
                    return;
                }
                
                const W1 = w1 * K;
                const W2 = w2 * K;
                const efficiency = ((W1 + W2) / (va * ia * n)) * 100;
                const regulation = ((Vo - vl) / vl) * 100;
                
                data.push({ row: i, ia, va, W1, W2, iField, il, vl, efficiency, regulation });
                
                calculationsHTML += `
                    <div class="calc-step">
                        <div class="calc-label">Row ${i} Calculations:</div>
                        
                        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px;">
                            <div>
                                <div class="formula-line">
                                    <div class="formula-step">
                                        W₁ = w₁ × K = ${w1} × ${K} = <strong>${W1.toFixed(2)} Watts</strong>
                                    </div>
                                </div>
                                
                                <div class="formula-line">
                                    <div class="formula-step">
                                        W₂ = w₂ × K = ${w2} × ${K} = <strong>${W2.toFixed(2)} Watts</strong>
                                    </div>
                                </div>
                            </div>
                            
                            <div>
                                <div class="formula-line">
                                    <div class="formula-name">% Efficiency (η) =</div>
                                    <div class="formula-step">
                                        η = <span class="fraction">
                                            <span class="fraction-numerator">W₁ + W₂</span>
                                            <span class="fraction-denominator">Vₐ × Iₐ × n</span>
                                        </span> × 100
                                    </div>
                                    <div class="formula-step">
                                        η = <span class="fraction">
                                            <span class="fraction-numerator">${W1.toFixed(2)} + ${W2.toFixed(2)}</span>
                                            <span class="fraction-denominator">${va} × ${ia} × ${n}</span>
                                        </span> × 100
                                    </div>
                                    <div class="formula-step">
                                        η = <span class="fraction">
                                            <span class="fraction-numerator">${(W1 + W2).toFixed(2)}</span>
                                            <span class="fraction-denominator">${(va * ia * n).toFixed(2)}</span>
                                        </span> × 100
                                    </div>
                                    <div class="result-value">η = ${efficiency.toFixed(2)}%</div>
                                </div>
                                
                                <div class="formula-line">
                                    <div class="formula-name">% Regulation =</div>
                                    <div class="formula-step">
                                        % Regulation = <span class="fraction">
                                            <span class="fraction-numerator">V₀ - VL</span>
                                            <span class="fraction-denominator">VL</span>
                                        </span> × 100
                                    </div>
                                    <div class="formula-step">
                                        % Regulation = <span class="fraction">
                                            <span class="fraction-numerator">${Vo} - ${vl}</span>
                                            <span class="fraction-denominator">${vl}</span>
                                        </span> × 100
                                    </div>
                                    <div class="formula-step">
                                        % Regulation = <span class="fraction">
                                            <span class="fraction-numerator">${(Vo - vl).toFixed(2)}</span>
                                            <span class="fraction-denominator">${vl}</span>
                                        </span> × 100
                                    </div>
                                    <div class="result-value">% Regulation = ${regulation.toFixed(2)}%</div>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            }
            
            // Generate results table
            resultsTableHTML = `
                <div class="calculations-box" style="margin-top: 30px;">
                    <h3>📋 Final Results Table</h3>
                    <div class="table-container">
                        <table>
                            <thead>
                                <tr>
                                    <th>Sl. No</th>
                                    <th>Iₐ<br>(Amps)</th>
                                    <th>Vₐ<br>(Volts)</th>
                                    <th>W₁<br>(Watts)</th>
                                    <th>If<br>(Amps)</th>
                                    <th>W₂<br>(Watts)</th>
                                    <th>IL<br>(Amps)</th>
                                    <th>VL<br>(Volts)</th>
                                    <th>% Efficiency</th>
                                    <th>% Regulation</th>
                                </tr>
                            </thead>
                            <tbody>
            `;
            
            data.forEach((row, index) => {
                resultsTableHTML += `
                    <tr>
                        <td>${index + 1}</td>
                        <td>${row.ia}</td>
                        <td>${row.va}</td>
                        <td class="calculated">${row.W1.toFixed(2)}</td>
                        <td>${isNaN(row.iField) ? '-' : row.iField}</td>
                        <td class="calculated">${row.W2.toFixed(2)}</td>
                        <td>${isNaN(row.il) ? '-' : row.il}</td>
                        <td>${row.vl}</td>
                        <td class="calculated">${row.efficiency.toFixed(2)}%</td>
                        <td class="calculated">${row.regulation.toFixed(2)}%</td>
                    </tr>
                `;
            });
            
            resultsTableHTML += `
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
            
            document.getElementById('calculationsDisplay').innerHTML = calculationsHTML + resultsTableHTML;
            plotEfficiencyGraph(data);
            document.getElementById('resultsSection').style.display = 'block';
        }
        
        function plotEfficiencyGraph(data) {
            const ctx = document.getElementById('efficiencyChart').getContext('2d');
            
            if (chartInstance) {
                chartInstance.destroy();
            }
            
            const xScale = parseFloat(document.getElementById('xAxisScale').value) || 5;
            const yScale = parseFloat(document.getElementById('yAxisScale').value) || 20;
            
            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: data.map(d => `Row ${d.row}`),
                    datasets: [{
                        label: '% Efficiency',
                        data: data.map(d => d.efficiency),
                        backgroundColor: 'rgba(17, 153, 142, 0.2)',
                        borderColor: '#11998e',
                        borderWidth: 3,
                        pointRadius: 6,
                        pointHoverRadius: 8,
                        pointBackgroundColor: '#11998e',
                        tension: 0.4,
                        fill: true
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: true,
                    plugins: {
                        title: {
                            display: true,
                            text: `Efficiency vs Load Variations (Scale: X-axis 1 unit = ${xScale}%, Y-axis 1 unit = ${yScale} Load)`,
                            font: { size: 16 }
                        },
                        legend: {
                            display: true,
                            position: 'top'
                        }
                    },
                    scales: {
                        x: {
                            title: {
                                display: true,
                                text: 'Load Points',
                                font: { size: 14, weight: 'bold' }
                            },
                            grid: { color: '#e0e0e0' }
                        },
                        y: {
                            title: {
                                display: true,
                                text: 'Efficiency (%)',
                                font: { size: 14, weight: 'bold' }
                            },
                            grid: { color: '#e0e0e0' },
                            beginAtZero: true,
                            ticks: {
                                stepSize: xScale
                            }
                        }
                    }
                }
            });
        }
        
        function resetTool() {
            if (confirm('Are you sure you want to reset? All data will be lost.')) {
                document.getElementById('dataSection').style.display = 'none';
                document.getElementById('resultsSection').style.display = 'none';
                document.getElementById('rowCount').value = 4;
                document.getElementById('factorK').value = '';
                document.getElementById('powerFactorN').value = '';
                document.getElementById('noLoadVo').value = '';
                document.getElementById('xAxisScale').value = 5;
                document.getElementById('yAxisScale').value = 20;
                if (chartInstance) {
                    chartInstance.destroy();
                    chartInstance = null;
                }
            }
        }
    </script>
</body>
</html>
