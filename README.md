# attendance-calculatocd $HOME\Documents
@"
<!DOCTYPE html>
<html>
<head>
    <title>Attendance Calculator - Standalone</title>
    <style>
        body { font-family: Arial; max-width: 500px; margin: 50px auto; padding: 20px; background: #f0f8ff; }
        .container { background: white; padding: 30px; border-radius: 15px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        h1 { color: #2c3e50; text-align: center; }
        .input-group { margin: 15px 0; }
        label { display: block; margin-bottom: 5px; font-weight: bold; color: #34495e; }
        input { width: 100%; padding: 10px; border: 2px solid #bdc3c7; border-radius: 5px; font-size: 16px; }
        button { width: 100%; background: #3498db; color: white; border: none; padding: 15px; font-size: 18px; border-radius: 5px; cursor: pointer; margin-top: 10px; }
        button:hover { background: #2980b9; }
        .result { margin-top: 20px; padding: 20px; background: #ecf0f1; border-radius: 10px; display: none; }
        .result.show { display: block; }
        .status { font-size: 20px; font-weight: bold; text-align: center; margin: 10px 0; padding: 10px; border-radius: 5px; }
        .safe { background: #d4efdf; color: #27ae60; }
        .risk { background: #fdebd0; color: #f39c12; }
        .critical { background: #fadbd8; color: #e74c3c; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎓 Attendance Calculator</h1>
        
        <div class="input-group">
            <label>Current Attendance (%):</label>
            <input type="number" id="current" placeholder="e.g., 65" min="0" max="100">
        </div>
        
        <div class="input-group">
            <label>Total Classes Held:</label>
            <input type="number" id="total" placeholder="e.g., 100">
        </div>
        
        <div class="input-group">
            <label>Months Remaining:</label>
            <input type="number" id="months" placeholder="e.g., 2">
        </div>
        
        <div class="input-group">
            <label>Classes per Week:</label>
            <select id="perWeek">
                <option value="1">1 class/week</option>
                <option value="2">2 classes/week</option>
                <option value="3" selected>3 classes/week</option>
                <option value="4">4 classes/week</option>
                <option value="5">5 classes/week</option>
            </select>
        </div>
        
        <button onclick="calculate()">Calculate</button>
        
        <div id="result" class="result">
            <div class="status" id="status">Status</div>
            <div id="details"></div>
        </div>
    </div>

    <script>
        function calculate() {
            const current = parseFloat(document.getElementById('current').value);
            const total = parseFloat(document.getElementById('total').value);
            const months = parseFloat(document.getElementById('months').value);
            const perWeek = parseInt(document.getElementById('perWeek').value);
            
            if (!current || !total || !months) {
                alert('Please fill all fields');
                return;
            }
            
            // Calculate classes attended so far
            const attended = (current / 100) * total;
            
            // Calculate remaining classes
            const weeksRemaining = months * 4;
            const remainingClasses = weeksRemaining * perWeek;
            const totalFutureClasses = total + remainingClasses;
            
            // Calculate required future attendance
            const target = 75; // 75% target
            const requiredFuture = ((target * totalFutureClasses) - (100 * attended)) / (100 - target);
            const classesToAttend = Math.ceil(requiredFuture - attended);
            
            // Calculate minimum attendance rate
            const minRate = ((classesToAttend / remainingClasses) * 100);
            
            // Determine status
            let status = '', statusClass = '', message = '';
            
            if (current >= 75) {
                status = 'Safe ✅';
                statusClass = 'safe';
                message = 'You are already above 75%. Maintain your attendance!';
            } else if (minRate > 100) {
                status = 'Impossible ❌';
                statusClass = 'critical';
                message = 'Cannot reach 75% with remaining classes. Attend all classes anyway!';
            } else if (minRate > 80) {
                status = 'Critical 🚨';
                statusClass = 'critical';
                message = 'You need to attend ' + classesToAttend + ' out of ' + remainingClasses + ' remaining classes (' + Math.round(minRate) + '%)';
            } else if (minRate > 60) {
                status = 'At Risk ⚠️';
                statusClass = 'risk';
                message = 'You need to attend ' + classesToAttend + ' out of ' + remainingClasses + ' remaining classes (' + Math.round(minRate) + '%)';
            } else {
                status = 'Achievable ✅';
                statusClass = 'safe';
                message = 'You need to attend ' + classesToAttend + ' out of ' + remainingClasses + ' remaining classes (' + Math.round(minRate) + '%)';
            }
            
            // Weekly breakdown
            const weeklyNeeded = Math.ceil(classesToAttend / weeksRemaining);
            const weeklyMessage = 'You need to attend ' + weeklyNeeded + ' classes per week.';
            
            // Display results
            document.getElementById('status').textContent = status;
            document.getElementById('status').className = 'status ' + statusClass;
            document.getElementById('details').innerHTML = 
                '<p>' + message + '</p>' +
                '<p><strong>' + weeklyMessage + '</strong></p>' +
                '<p>Total remaining classes: ' + remainingClasses + '</p>' +
                '<p>Weeks remaining: ' + weeksRemaining + '</p>';
            
            document.getElementById('result').classList.add('show');
        }
        
        // Enter key support
        document.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') calculate();
        });
    </script>
</body>
</html>
"@ | Out-File -FilePath "attendance-calculator.html" -Encoding utf8
