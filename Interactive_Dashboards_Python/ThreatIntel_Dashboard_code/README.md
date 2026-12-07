*Threat Intelligence Dashboard* - https://threat-intelligence-dashboard-attacks.streamlit.app
-----------------------------------------------------------------------------

This project, which includes eda_threat_intel.ipynb and optimized_dashboard.py, is a cyber threat intelligence dashboard. It processes data from NVD CVE and MITRE ATT&CK datasets, cleans it, and presents it in an interactive Streamlit application. The dashboard visualizes key threat intelligence metrics, including CVEs, CVSS scores, and mapped MITRE techniques.

The analysis and dashboard focus on:

- CVEs, their CVSS scores, and severity ratings.

- The percentage of CVEs mapped to MITRE techniques.

- The mapping of CVEs to specific MITRE techniques and tactics.

- The distribution of vulnerabilities by severity and year.

*Conclusion*

The exploratory data analysis (EDA) in eda_threat_intel.ipynb provides an initial insight that only a small percentage (around 14.82%) of CVEs have a mapped MITRE technique. The optimized_dashboard.py script further visualizes this data, allowing users to draw conclusions about the most prevalent vulnerabilities and attack techniques based on filters for year and severity.

*Technologies Used*

The main technologies used are Python and the following libraries:

- pandas for data cleaning and preparation.

- streamlit for creating and hosting the interactive web dashboard.

- plotly.express for building the visualizations within the dashboard.
