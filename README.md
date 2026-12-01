# 🛡️ PhishMail — Phishing Triage & Email Risk Assessment Tool

**PhishMail** is a client-side defensive security analysis utility built to assist SOC analysts and users with rapid phishing triage. It inspects raw email headers, validates sender domain alignment, detects social engineering urgency triggers, and flags suspicious URLs to produce a structured threat score and actionable triage guidance.

> 📄 **Full Case Study & Demonstration:** **[View the PhishMail Demonstration Portfolio (PDF)](./PhishMail-Demo-Portfolio.pdf)** — *Includes detection architecture, rule logic, and full sample phishing investigation walkthroughs.*

---

## 🔍 Practical Phishing Email Investigation

### 1. Demonstration Overview

This demonstration showcases PhishMail, a client-side phishing email analysis application developed to identify suspicious email characteristics, detect potential phishing indicators and assess associated security risks.

A simulated phishing email is used as the investigation subject to demonstrate how automated email analysis can support initial security triage and threat assessment.

#### Investigation Objectives

The demonstration aims to:

* Identify suspicious sender information, social engineering techniques and potentially malicious URLs.
* Evaluate email characteristics using PhishMail's layered detection engine.
* Generate a risk score and classify the potential threat severity.
* Perform advanced email header analysis using SPF, DKIM and DMARC authentication results.
* Interpret the findings and identify appropriate defensive actions.

#### Investigation Methodology

The investigation follows two stages:

* **Stage 1 – Basic Scan:** Analysis of sender details, subject, email content and embedded URLs.
* **Stage 2 – Advanced Forensic Scan:** Examination of raw email headers, authentication results and Reply-To discrepancies.

**Expected outcome:** Demonstrate how automated phishing analysis can assist users and SOC analysts in identifying and assessing suspicious emails.

---

### STEP 1: Investigation Scenario & Basic Threat Analysis

#### 2. Investigation Scenario

**Simulated Security Alert**

For this investigation, a fictional Microsoft 365 account-security notification was created to simulate a phishing attempt targeting organizational email users.

The email uses account-security concerns, urgency and a verification request to encourage the recipient to interact with a suspicious link.

<img src="images/Picture1.png" alt="Figure 1: Simulated email information" width="750" />

*Figure 1: Simulated email information.*

<img src="images/Picture2.png" alt="Figure 2: Suspicious email body" width="750" />

*Figure 2: Suspicious email body.*

**Initial Security Observations**

The simulated email contains several characteristics associated with phishing:

* Brand impersonation through a lookalike sender domain.
* Urgency and fear-based messaging.
* A request for account verification.
* An IP-based URL using an unencrypted HTTP connection.
* A Reply-To address that differs from the apparent sender domain.

These characteristics provide the initial indicators for the PhishMail investigation.

---

#### 3. PhishMail – Basic Threat Analysis

**Email Ingestion and Analysis**

The simulated email was submitted to PhishMail using the Basic Scan functionality.

The following information was provided:

* Sender email address.
* Sender display name.
* Email subject.
* Email body content.
* Embedded URL.

<img src="images/Picture3.png" alt="Figure 3: PhishMail basic analysis input fields" width="750" />

*Figure 3: PhishMail basic analysis input fields.*

Once the information was submitted, PhishMail processed the input through its modular detection engine.

The analysis evaluated sender authenticity indicators, suspicious language patterns, social engineering techniques and potentially unsafe URL characteristics.

**Analysis Report / Results**

<img src="images/Picture4.png" alt="Figure 4: Basic analysis results" width="750" />

*Figure 4: Basic analysis results.*

**URL Inspection**

The URL inspection component evaluated the embedded link for suspicious characteristics, including its use of HTTP rather than HTTPS and its IP-based address structure.

The findings were incorporated into the overall threat assessment.

**Analyst Observation**

The Basic Scan provides an initial assessment using information visible to an ordinary email recipient. This is particularly useful in situations where raw email headers are unavailable, such as when analyzing emails from a mobile device.

---

### STEP 2: Advanced Email Header Analysis & Response

#### 4. Advanced Email Header Analysis

**Forensic Examination**

Following the Basic Scan, the investigation proceeded to the Advanced Forensic Scan.

A simulated raw email header was provided to evaluate additional authentication and routing information.

The header analysis focused on three email authentication mechanisms:

* **SPF (Sender Policy Framework):** Evaluates whether the sending server is authorised to send email on behalf of the sender domain.
* **DKIM (DomainKeys Identified Mail):** Uses cryptographic signatures to help verify email integrity and domain association.
* **DMARC (Domain-based Message Authentication, Reporting and Conformance):** Applies domain authentication and alignment policies using SPF and DKIM results.

**Additional Findings**

The simulated header contained the following results:

| Forensic indicator | Expected test result |
| :--- | :--- |
| **SPF** | FAIL |
| **DKIM** | FAIL |
| **DMARC** | FAIL |

**Analyst Observation**

The authentication failures provide additional indicators that support further investigation of the sender's authenticity.

The Advanced Scan extends the initial assessment by examining technical email information that is not normally visible in the standard email interface.

**Analysis Report / Results**

The advanced forensic add-on feature was used to analyze raw headers.

<img src="images/Picture5.png" alt="Figure 5: Adding the raw header information from the simulated email for advanced scanning" width="750" />

*Figure 5: Adding the raw header information from the simulated email for advanced scanning.*

This report shows elevated risk score to 100/100 after the addition of the failed raw headers present on the email.

<img src="images/Picture6.png" alt="Figure 6: Results indicated elevated risk score after an advanced forensic add-on feature was used" width="750" />

*Figure 6: Results indicated elevated risk score after an advanced forensic add-on feature was used.*

---

#### 5. Investigation Findings and Recommended Response

**Consolidated Investigation Findings**

The simulated email demonstrated multiple characteristics associated with phishing and sender impersonation.

The Basic Scan identified suspicious characteristics within the visible email information, while the Advanced Forensic Scan provided additional authentication and sender-routing indicators.

The combined findings support classifying the email as suspicious and warranting further security investigation.

**Recommended Defensive Actions**

Based on the investigation, the following actions are recommended:

1. **Do not interact with the suspicious link:** Avoid opening the embedded URL or providing credentials.
2. **Report the email:** Escalate the suspicious message to the organisation's IT security team or Computer Incident Response Team (CIRT).
3. **Investigate the sender:** Review the sender domain, Reply-To address and authentication findings.
4. **Block confirmed malicious indicators:** Where appropriate, security administrators should block verified malicious domains, URLs or sender infrastructure.
5. **Assess potential exposure:** If a recipient interacted with the email, initiate the organisation's incident response procedures.
6. **Promote security awareness:** Inform users about the identified impersonation and social engineering techniques.

<img src="images/Picture7.png" alt="Figure 7: Recommended defensive actions generated by PhishMail" width="750" />

*Figure 7: Recommended defensive actions generated by PhishMail.*

**Investigation Outcome**

The simulated email demonstrated how phishing indicators can be identified through both human-visible characteristics and technical email header analysis.

PhishMail provides a structured approach to initial phishing triage and generates a defensive playbook to support appropriate security responses.

---

#### 6. Project Conclusion

**Conclusion**

This practical demonstration showcased the use of PhishMail to analyse a simulated phishing email through a layered detection approach.

The investigation demonstrated how sender information, email content, suspicious URLs and technical email authentication results can contribute to identifying potential phishing threats.

The application successfully illustrates how automated rule-based analysis can support initial phishing triage, risk assessment and security awareness.

**Technical Overview**

PhishMail was developed using client-side JavaScript and Bootstrap 5.

Its modular architecture separates the detection process into independent analyzers, with a central scoring engine responsible for aggregating findings and assigning a threat classification.

The application also incorporates an interactive Live Guard educational panel and a dynamically generated defensive playbook.

**Project Limitations**

PhishMail uses rule-based client-side analysis and should be treated as a preliminary assessment tool rather than a complete email security or forensic platform. Its findings do not independently establish sender authenticity or verify indicators against live threat intelligence sources.

**Final Outcome**

The project demonstrates practical application of phishing detection concepts, social engineering analysis, email authentication, threat scoring and defensive security recommendations within a functional web application.

---

### 🧰 Tech Stack

![JavaScript](https://img.shields.io/badge/JavaScript_(ES6+)-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

---

### 🚀 Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/KIMonama/PhishMail.git](https://github.com/KIMonama/PhishMail.git)
