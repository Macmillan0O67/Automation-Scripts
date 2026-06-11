# Automation-Scripts

Script 1 — Log Parser
pythonimport re
import json
from datetime import datetime

def parse_logs(log_file, output_file=None):
    """
    Parse log file and extract ERROR events with timestamps.
    """
    errors = []
    pattern = r'(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}).*?(ERROR|CRITICAL).*?:(.*)'

    with open(log_file, 'r') as f:
        for line_num, line in enumerate(f, 1):
            match = re.search(pattern, line)
            if match:
                errors.append({
                    'line': line_num,
                    'timestamp': match.group(1),
                    'severity': match.group(2),
                    'message': match.group(3).strip()
                })

    print(f"Found {len(errors)} error events")

    if output_file:
        with open(output_file, 'w') as f:
            json.dump(errors, f, indent=2)
        print(f"Results saved to {output_file}")

    return errors

if __name__ == "__main__":
    results = parse_logs('app.log', 'errors.json')
    for r in results[:5]:
        print(f"[{r['timestamp']}] {r['severity']}: {r['message']}")
Script 2 — Alert Enrichment
pythonimport json
import boto3
from datetime import datetime

# Known asset inventory
ASSET_REGISTRY = {
    "10.0.1.5": {"name": "web-server-01", "team": "backend", "env": "production"},
    "10.0.1.6": {"name": "db-server-01", "team": "database", "env": "production"},
    "10.0.2.1": {"name": "staging-app", "team": "backend", "env": "staging"},
}

def enrich_alert(alert):
    """
    Add context to an incoming alert before escalation.
    Reduces manual triage time.
    """
    source_ip = alert.get('source_ip')
    asset_info = ASSET_REGISTRY.get(source_ip, {
        "name": "unknown",
        "team": "unknown",
        "env": "unknown"
    })

    enriched = {
        **alert,
        "asset_name": asset_info["name"],
        "responsible_team": asset_info["team"],
        "environment": asset_info["env"],
        "enriched_at": datetime.utcnow().isoformat(),
        "priority": "HIGH" if asset_info["env"] == "production" else "MEDIUM"
    }

    return enriched

def process_alerts(alerts_file):
    with open(alerts_file) as f:
        alerts = json.load(f)

    enriched_alerts = [enrich_alert(a) for a in alerts]

    high_priority = [a for a in enriched_alerts if a['priority'] == 'HIGH']
    print(f"Total alerts: {len(enriched_alerts)}")
    print(f"High priority: {len(high_priority)}")

    return enriched_alerts
Script 3 — Security Report Generator
pythonimport json
import csv
from datetime import datetime, timedelta
from collections import defaultdict

def generate_security_report(log_file, report_file):
    """
    Compile log data into a structured security report.
    """
    stats = {
        'total_events': 0,
        'errors': 0,
        'warnings': 0,
        'by_severity': defaultdict(int),
        'by_host': defaultdict(int),
        'top_errors': defaultdict(int)
    }

    with open(log_file) as f:
        for line in f:
            stats['total_events'] += 1
            if 'ERROR' in line:
                stats['errors'] += 1
                stats['by_severity']['ERROR'] += 1
                # Extract error type
                if ':' in line:
                    error_msg = line.split('ERROR')[-1].strip()[:50]
                    stats['top_errors'][error_msg] += 1
            elif 'WARNING' in line:
                stats['warnings'] += 1
                stats['by_severity']['WARNING'] += 1

    report = {
        'generated_at': datetime.utcnow().isoformat(),
        'period': '24 hours',
        'summary': {
            'total_events': stats['total_events'],
            'error_count': stats['errors'],
            'warning_count': stats['warnings'],
            'error_rate': f"{(stats['errors']/max(stats['total_events'],1)*100):.2f}%"
        },
        'top_errors': dict(
            sorted(stats['top_errors'].items(),
                   key=lambda x: x[1], reverse=True)[:10]
        )
    }

    with open(report_file, 'w') as f:
     return report










     Service Health Check:
bash#!/bin/bash
# Check health of multiple services and restart if down

SERVICES=("nginx" "docker" "prometheus")
LOG_FILE="/var/log/health_check.log"
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

log() {
    echo "[$TIMESTAMP] $1" | tee -a $LOG_FILE
}

for SERVICE in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$SERVICE"; then
        log "OK: $SERVICE is running"
    else
        log "ALERT: $SERVICE is DOWN — attempting restart"
        systemctl restart "$SERVICE"
        sleep 3
        if systemctl is-active --quiet "$SERVICE"; then
            log "RECOVERED: $SERVICE restarted successfully"
        else
            log "CRITICAL: $SERVICE failed to restart — manual intervention needed"
        fi
    fi
done
File Cleanup Script:
bash#!/bin/bash
# Remove log files older than 30 days to free up disk space

LOG_DIR="/var/log/app"
DAYS=30
THRESHOLD=80  # alert if disk still above 80% after cleanup

echo "Starting cleanup of logs older than $DAYS days in $LOG_DIR"

# Count files before
BEFORE=$(find $LOG_DIR -name "*.log" -mtime +$DAYS | wc -l)

# Delete old files
find $LOG_DIR -name "*.log" -mtime +$DAYS -delete

echo "Removed $BEFORE log files"

# Check disk usage after
USAGE=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
if [ $USAGE -gt $THRESHOLD ]; then
    echo "WARNING: Disk still at ${USAGE}% after cleanup"
else
    echo "Disk usage now at ${USAGE}% — within limits"
fi
Environment Setup Script:
bash#!/bin/bash
# Automated environment setup for new deployments

set -e  # exit immediately if any command fails

APP_DIR="/opt/myapp"
VENV_DIR="$APP_DIR/venv"
CONFIG_FILE="$APP_DIR/.env"

echo "Setting up environment..."

# Create directories
mkdir -p $APP_DIR
mkdir -p $APP_DIR/logs

# Create Python virtual environment
python3 -m venv $VENV_DIR
source $VENV_DIR/bin/activate

# Install dependencies
pip install -r $APP_DIR/requirements.txt --quiet

# Set environment variables
cat > $CONFIG_FILE << EOF
DB_HOST=${DB_HOST:-localhost}
DB_PORT=${DB_PORT:-5432}
APP_ENV=${APP_ENV:-production}
LOG_LEVEL=${LOG_LEVEL:-INFO}
EOF

echo "Environment setup complete"
echo "Config written to $CONFIG_FILE"
        json.dump(report, f, indent=2)

    print(f"Report saved to {report_file}")
