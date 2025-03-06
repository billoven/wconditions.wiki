<html><head></head><body><h1>User Guide: alerts.json Configuration File</h1>
<h2>Introduction</h2>
<p>The <code inline="">alerts.json</code> configuration file defines weather alerts based on real-time data collected from weather stations. This guide explains the structure, available parameters, and best practices for configuring alerts effectively.</p>
<h2>Alert Configuration Structure</h2>
<p>Each alert is defined as a JSON object within the <code inline="">alerts</code> array. Below is an example structure:</p>
<pre><code class="language-json">"alerts": [
    {
        "name": "Data update",
        "weather_field": "WC_temp",
        "weather_unit": "mn",
        "alert_type": "no_update",
        "threshold": 10,
        "time_ago": "0m",
        "enabled": true,
        "message": "This is extremely important regarding the connection between weather station and Database!",
        "cooldown": 120,
        "stations": ["db1", "db2"],
        "recipients": ["user@example.com", "alert@example.com"]
    }
]
</code></pre>
<h2>Field Descriptions</h2>

Field | Type | Description
-- | -- | --
name | String | The name of the alert.
weather_field | String | The database field being monitored (e.g., temperature, precipitation).
weather_unit | String | The unit of measurement (e.g., °C, mm, mn).
alert_type | String | The type of alert (increase, decrease, or no_update).
threshold | Number | The threshold value that triggers the alert.
time_ago | String | The time period for comparison (e.g., 1h for 1 hour ago).
enabled | Boolean | Whether the alert is active (true) or disabled (false).
message | String | Custom message displayed in the alert email. Supports placeholders like {threshold} and {time_ago}.
cooldown | Number | The minimum time (in minutes) before the same alert can be triggered again.
stations | Array | List of weather station database IDs to monitor.
recipients | Array | List of email addresses that will receive the alert notification.


<h2>Alert Types</h2>
<ul>
<li><strong><code inline="">increase</code></strong>: Triggers when the value rises above the threshold within the specified <code inline="">time_ago</code>.</li>
<li><strong><code inline="">decrease</code></strong>: Triggers when the value drops below the threshold within the specified <code inline="">time_ago</code>.</li>
<li><strong><code inline="">no_update</code></strong> <em>(New)</em>: Triggers when no data update has been received for more than <code inline="">threshold</code> minutes.</li>
</ul>
<h2>Example Alert Scenarios</h2>
<ol>
<li>
<p><strong>Detect missing data updates</strong></p>
<pre><code class="language-json">{
    "name": "No Data Update",
    "weather_field": "WC_temp",
    "weather_unit": "mn",
    "alert_type": "no_update",
    "threshold": 15,
    "time_ago": "0m",
    "enabled": true,
    "message": "No new data received in the last 15 minutes!",
    "cooldown": 120,
    "stations": ["db1"],
    "recipients": ["admin@example.com"]
}
</code></pre>
</li>
<li>
<p><strong>Rapid temperature increase alert</strong></p>
<pre><code class="language-json">{
    "name": "Rapid Temperature Rise",
    "weather_field": "WC_temp",
    "weather_unit": "°C",
    "alert_type": "increase",
    "threshold": 5,
    "time_ago": "1h",
    "enabled": true,
    "message": "Temperature increased by more than {threshold}°C in the last {time_ago}!",
    "cooldown": 60,
    "stations": ["db1", "db2"],
    "recipients": ["alerts@example.com"]
}
</code></pre>
</li>
<li>
<p><strong>Heavy Rainfall Warning</strong></p>
<pre><code class="language-json">{
    "name": "Very Heavy Rainfall",
    "weather_field": "WC_precipRate",
    "weather_unit": "mm",
    "alert_type": "increase",
    "threshold": 30,
    "time_ago": "0m",
    "enabled": true,
    "message": "Rainfall intensity exceeded {threshold}mm!",
    "cooldown": 60,
    "stations": ["db1"],
    "recipients": ["weatherteam@example.com"]
}
</code></pre>
</li>
</ol>
<h2>Tips &amp; Tricks</h2>
<h3>1️⃣ Use <code inline="">no_update</code> Alerts for Data Integrity</h3>
<ul>
<li>Ensure your weather station is always sending data by setting a <code inline="">no_update</code> alert.</li>
<li>Example: If no data arrives for <strong>10 minutes</strong>, an alert is sent.</li>
</ul>
<h3>2️⃣ Utilize <code inline="">message</code> Placeholders</h3>
<ul>
<li>Dynamic placeholders like <code inline="">{threshold}</code> and <code inline="">{time_ago}</code> personalize alert messages.</li>
<li>Example: <code inline="">"Temperature dropped by more than {threshold}°C in the last {time_ago}!"</code></li>
</ul>
<h3>3️⃣ Exclude Specific Time Ranges</h3>
<ul>
<li>Use <code inline="">exclude_hours</code> to ignore fluctuations in specific time frames (e.g., sunrise or evening cooling periods).</li>
</ul>
<h3>4️⃣ Adjust <code inline="">cooldown</code> to Prevent Spam</h3>
<ul>
<li>Prevent multiple alerts in short periods by setting a reasonable <code inline="">cooldown</code>.</li>
</ul>
<h3>5️⃣ Monitor Multiple Weather Stations</h3>
<ul>
<li>Assign alerts to multiple <code inline="">stations</code> to track various locations simultaneously.</li>
</ul>
<h2>Conclusion</h2>
<p>The <code inline="">alerts.json</code> file is a powerful tool to monitor weather conditions and ensure timely notifications. Proper configuration allows for efficient alerting, reducing unnecessary notifications while maintaining data reliability.</p>
<hr>
<p>🚀 <strong>Stay ahead of weather changes and keep your monitoring system efficient!</strong></p></body></html>