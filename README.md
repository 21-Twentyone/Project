# NVD Vulnerability Report Generator

A Python-based cybersecurity automation tool that retrieves vulnerability data from the National Vulnerability Database (NVD) API and generates structured DOCX reports for security analysis and documentation workflows.

## Features

- Retrieve CVE details directly from the NVD API
- Generate professional DOCX vulnerability reports
- Extract CVSS scores and severity data
- Parse vulnerability descriptions and metadata
- Export clean documentation for analysts and auditors
- Simple command-line workflow

## Tech Stack

- Python
- Requests
- python-docx
- NVD API

## Example Output
<img width="447" height="41" alt="image" src="https://github.com/user-attachments/assets/f2500079-1b97-4c4f-ad73-3e75cc605c54" />
<img width="240" height="39" alt="image" src="https://github.com/user-attachments/assets/9a720ef2-a2b6-4870-9ddd-e0d3877cc495" />
<img width="1567" height="785" alt="Image" src="https://github.com/user-attachments/assets/b2a40617-cd43-41fb-9712-6311a78c1804" />

## Installation

```bash
git clone https://github.com/21-Twentyone/NVD-Vulnerability-Report-Generator.git
cd NVD-Docx-Generator
pip install -r requirements.txt
```

## Usage

```bash
python automation.py
```

## Project Structure
```bash
NVD-Vulnerability-Report-Generator/
│
├── automation.py
├── README.md
├── requirements.txt
├── LICENSE
│
└── generated_reports/
```
## Future Improvements
-Incorporating a professional template
-Extraction of both the CVSS v4 score and CVSS v3 score

## Why I Built This

This project was created to automate vulnerability reporting workflows and improve familiarity with cybersecurity tooling, API integration, and document automation.

## License

MIT License
