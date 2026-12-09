# ThreatLens Demonstration

## 1. Installation and Configuration

Dependencies are installed using:

pip install -r requirements.txt

The Qwen server address and API key are configured
through environment variables. Credentials are not
hard-coded or published.

## 2. Command-Line Interface

python logtriage.py --help

![CLI options](screenshots/cli.png)

## 3. Live Execution

python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt --limit 25

Actual results:

- Model: qwen3-coder-next
- Entries analyzed: 25
- BENIGN: 16
- SUSPICIOUS: 8
- MALICIOUS: 1

Generated files: results.csv, results.json, rule.txt.

![Live execution](screenshots/execution.png)

## 4. Generated Output

![CSV results](screenshots/results.png)

![Sigma detection rule](screenshots/rule.png)

## 5. Unit Testing

All five offline unit tests passed.

![Unit tests](screenshots/pytest.png)

## 6. Static Analysis

Semgrep scanned the Python file using 290 rules
and reported zero findings.

![Semgrep scan](screenshots/semgrep.png)

## Reflection

ThreatLens automates security log classification
and generates detection rules to help security
analysts identify suspicious activity.

In the future, I would improve processing speed,
add support for additional log formats, and
validate AI-generated detection rules before deployment.
