https://roadmap.sh/projects/nginx-log-analyser

#!/bin/bash

if [ $# -ne 1 ]; then
    echo "Usage: $0 <nginx-access-log-file>"
    exit 1
fi

LOG_FILE=$1

if [ ! -f "$LOG_FILE" ]; then
    echo "Error: File '$LOG_FILE' does not exist."
    exit 1
fi

echo "====================================="
echo "     Nginx Log Analyzer"
echo "====================================="

echo
echo "Top 5 IP Addresses:"
awk '{print $1}' "$LOG_FILE" \
| sort | uniq -c | sort -rn | head -5 \
| awk '{print $2 " - " $1 " requests"}'

echo
echo "Top 5 Requested Paths:"
awk -F'"' '{print $2}' "$LOG_FILE" \
| awk '{print $2}' \
| sort | uniq -c | sort -rn | head -5 \
| awk '{print $2 " - " $1 " requests"}'

echo
echo "Top 5 Response Status Codes:"
awk -F'"' '{print $3}' "$LOG_FILE" \
| awk '{print $1}' \
| sort | uniq -c | sort -rn | head -5 \
| awk '{print $2 " - " $1 " requests"}'

echo
echo "Top 5 User Agents:"
awk -F'"' '{print $6}' "$LOG_FILE" \
| sort | uniq -c | sort -rn | head -5
