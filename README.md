# Website Security Assessment & Vulnerability Analysis

### Future Interns | Cyber Security Internship | Task 01

![Cyber Security](https://img.shields.io/badge/Domain-Cyber%20Security-blue)
![Assessment](https://img.shields.io/badge/Project-Website%20Security%20Assessment-green)
![Tools](https://img.shields.io/badge/Tools-Nmap%20%7C%20OWASP%20ZAP%20%7C%20Chrome%20DevTools-orange)
![Status](https://img.shields.io/badge/Testing-Documented-success)

## 1. Project Overview

This project was completed as part of the **Future Interns Cyber Security Internship – Task 01**.

The objective of this project was to perform a controlled website security assessment on a locally hosted OWASP Juice Shop application to understand network exposure, inspect HTTP responses, identify potential security misconfigurations, and document security-related observations.

The assessment involved network scanning, passive web application analysis, and browser-based security inspection using industry-standard tools.

## 2. Objective

The main objectives were:

- Identify accessible network ports and services using Nmap.
- Perform passive web security analysis using OWASP ZAP.
- Inspect HTTP requests and response headers using Chrome DevTools.
- Review security-related browser and application behaviour.
- Document findings and their potential security implications.
- Recommend appropriate security improvements.

## 3. Target Website & Environment

| Parameter | Details |
|---|---|
| Target Application | OWASP Juice Shop |
| Target URL | http://localhost:3000 |
| Application Type | Web Application |
| Hosting Environment | Local Docker Container |
| Operating System | Windows |
| Container Platform | Docker Desktop |
| Assessment Type | Controlled Security Assessment |
| Authorization | Self-hosted practice environment |

**Scope:** Testing was restricted to the locally hosted OWASP Juice Shop application. External websites, production systems, and third-party infrastructure were excluded.

## 4. Tools & Technologies Used

### 4.1 Nmap

Used for network discovery and port/service analysis.

Purpose:
- Identify accessible ports.
- Observe network service exposure.
- Review the network attack surface within the authorized lab.

### 4.2 OWASP ZAP

Used for passive web application security analysis.

Purpose:
- Inspect HTTP requests and responses.
- Review passive security alerts.
- Identify potential security-related configuration issues.
- Examine alert details for further investigation.

### 4.3 Google Chrome Developer Tools

Used for browser-side security inspection.

Purpose:
- Inspect HTTP requests.
- Review response status codes.
- Examine HTTP response headers.
- Investigate browser network activity.
- Review cookie security attributes.

### 4.4 Docker Desktop

Used to run the OWASP Juice Shop application locally in a controlled environment.

## 5. Testing Methodology

The assessment followed these stages:

**Stage 1 – Target Setup**

Configured the OWASP Juice Shop practice application using Docker Desktop and accessed it through localhost.

**Stage 2 – Network Analysis**

Used Nmap to examine the accessible network port and service information within the defined testing scope.

**Stage 3 – Passive Web Security Analysis**

Used OWASP ZAP to inspect the application and review passive security alerts without performing active exploitation.

**Stage 4 – Browser Inspection**

Used Chrome DevTools to examine HTTP requests, response status codes, response headers, and cookie-related security settings.

**Stage 5 – Findings Documentation**

Recorded the available observations, reviewed their security relevance, and identified areas requiring additional verification.

**Stage 6 – Security Recommendations**

Prepared defensive recommendations based on the observations and assessment limitations.

## 6. Security Findings & Observations

### 6.1 HTTP Network Request

The main document request was inspected using Chrome DevTools.

| Parameter | Observed Result |
|---|---|
| Request URL | http://localhost:3000/ |
| Request Method | GET |
| Status Code | 304 Not Modified |

**Observation:** HTTP 304 indicates that the requested resource has not changed and the browser may reuse its cached copy.

### 6.2 HTTP Security Response Headers

The following response headers were visible in the supplied browser evidence:

| Security Header | Observed Value | Result |
|---|---|---|
| Permissions-Policy | payment=(self) | Present |
| X-Content-Type-Options | nosniff | Present |
| X-Frame-Options | SAMEORIGIN | Present |
| Content-Security-Policy | Not confirmed | Requires verification |
| Referrer-Policy | Not confirmed | Requires verification |

**Security observations:**

- `X-Content-Type-Options: nosniff` helps prevent MIME-type sniffing.
- `X-Frame-Options: SAMEORIGIN` restricts framing by other origins.
- `Permissions-Policy: payment=(self)` restricts the payment feature to the same origin.

The presence of these headers is a positive security configuration observation.

### 6.3 Cookie Security Inspection

The following cookie attributes require verification in Chrome DevTools:

- Secure
- HttpOnly
- SameSite

Their presence or absence has not been established by the available evidence.

### 6.4 Nmap Network Analysis

Nmap was used to conduct network and service discovery.

The exact open ports, service versions, and scan output must be taken from the original Nmap evidence before being reported as confirmed findings.

### 6.5 OWASP ZAP Analysis

OWASP ZAP was used for passive security analysis.

The exact alert names, affected URLs, and risk levels must be verified against the original ZAP screenshots or exported results.

**Note:** No unverified ZAP alerts or Nmap vulnerabilities are presented as confirmed findings.

## 7. Security Recommendations

Based on the assessment observations, the following defensive improvements are recommended:

1. Review and configure Content-Security-Policy where appropriate.
2. Configure an appropriate Referrer-Policy response header.
3. Use Secure, HttpOnly, and suitable SameSite cookie attributes for sensitive cookies.
4. Retain appropriate MIME-sniffing protection.
5. Maintain suitable clickjacking protection.
6. Restrict unnecessary network services and exposed ports.
7. Review and remediate verified OWASP ZAP alerts.
8. Use HTTPS with a valid certificate in production deployments.

These are general hardening recommendations and are not all confirmed vulnerabilities in this local assessment.

## 8. Evidence & Project Structure

The repository contains the assessment documentation, supporting screenshots, scan results, and final report.

```text
FUTURE_CS_01/
│
├── README.md
│
├── Evidence/
│   ├── Nmap/
│   ├── ZAP/
│   └── Chrome_DevTools/
│
├── Nmap_Results/
│
├── ZAP_Results/
│
├── Report/
│   └── Vulnerability_Assessment_Report.pdf
│
└── Vulnerability_Findings.xlsx
```

Evidence includes website screenshots, Nmap scan records, OWASP ZAP screenshots, browser Network inspection, and HTTP response-header observations.

## 9. Assessment Limitations

- Testing was performed against a locally hosted practice application.
- The assessment does not represent a public production website audit.
- Exact Nmap results and ZAP alert details require verification from original evidence.
- Cookie attributes and certain HTTP security headers require additional inspection.
- No exploitation, denial-of-service testing, credential attacks, or unauthorized access attempts were performed.

## 10. Conclusion

This project provided practical experience in website security assessment, network discovery, passive vulnerability analysis, and browser-based security inspection.

By using Nmap, OWASP ZAP, and Chrome Developer Tools, the assessment demonstrated how security professionals examine network exposure, HTTP communication, and web security configurations.

The documented observations highlight the importance of security headers, appropriate cookie protection, network exposure management, and evidence-based vulnerability assessment.

The project also reinforced the importance of ethical testing, authorization, accurate reporting, and responsible security practices.

## 11. Ethical Statement

This assessment was performed strictly for educational purposes as part of the Future Interns Cyber Security Internship.

Testing was restricted to a self-hosted OWASP Juice Shop practice environment under my control.

No unauthorized systems, external websites, or third-party infrastructure were targeted.

All testing activities were conducted within the defined scope, following responsible cybersecurity and ethical testing principles.

## 12. References

- [Nmap Official Documentation](https://nmap.org/docs.html)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)
- [OWASP Official Website](https://owasp.org/)
- [Chrome DevTools Documentation](https://developer.chrome.com/docs/devtools/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)

---

**Prepared by:** Chaitanya Macherla

**Programme:** B.Tech – Computer Science and Engineering

**Internship:** Future Interns – Cyber Security

**Task:** 01 – Website Security Assessment
