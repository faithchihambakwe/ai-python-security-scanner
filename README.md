# AI-Powered Python Security Scanner

An AI-powered Python security scanner that uses Google's Gemini API to analyse Python source code for potential security vulnerabilities and recommend improvements.

## Overview

As AI-generated code becomes increasingly common, identifying potential security weaknesses in software is becoming more important.

This project explores how artificial intelligence can assist developers in identifying vulnerabilities in Python applications.

The scanner reads Python source files, submits their contents to Gemini for analysis and displays a report highlighting potential security issues.

## Features

- Analyses Python source code for potential vulnerabilities.
- Uses Google's Gemini API for AI-powered code analysis.
- Identifies issues such as SQL injection, hardcoded credentials and weak cryptography.
- Classifies vulnerabilities by severity.
- Provides descriptions, potential impacts and suggested fixes.
- Uses colour-coded output to make reports easier to read.
- Accepts Python file paths through the command line.

## Technologies Used

- Python
- Google Gemini API
- Google GenAI SDK
- Colorama
- python-dotenv

## Installation

1. Clone this repository.
2. Create a Python virtual environment.
3. Install the required packages:

   `pip install -r requirements.txt`

4. Create a `.env` file in the project directory.
5. Add your Gemini API key:

   `GOOGLE_API_KEY=your_api_key_here`

## Usage

Run the scanner from your terminal:

`python scanner.py path/to/your_file.py`

The scanner will analyse the supplied Python file and display its findings.

## Limitations

This project is an educational prototype. AI-generated security assessments may contain false positives or overlook vulnerabilities.

It should not replace professional security testing, code reviews or dedicated security-analysis tools.

## Acknowledgements

Developed as part of a technology and cybersecurity learning project from Maya Menon's NextWork course.

## Project Demonstration

### Vulnerability Analysis
![Security Report](screenshots/vulnerability-report.png)