# accessibility_audit
To design, build, and present a prototype tool that uses AI to scan a web page for key accessibility issues and generate a user-friendly report.

# AI Accessibility Auditor for Online Content

## 1. Project Overview

The AI Accessibility Auditor is a web-based tool designed to help developers and content creators make the internet more inclusive. By leveraging artificial intelligence, this tool automatically scans a given website URL and identifies common accessibility issues, starting with missing image alt-text and insufficient color contrast. Our goal is to provide a simple, actionable report that empowers users to improve their website's usability for people with disabilities.

This project is being developed as part of an AI course, with a timeline from October 7th to November 17th.

## 2. Core Features (Minimum Viable Product)

The current version of the project focuses on delivering the following essential features:

* **URL Input Field:** A simple interface where a user can enter the full URL of a website they wish to scan.
* **Alt-Text Auditing:** An AI model that inspects all images on the provided page and flags any that are missing descriptive alt-text.
* **Color Contrast Analysis:** An algorithm that parses the site's CSS to find and check text/background color combinations against WCAG (Web Content Accessibility Guidelines) standards for readability.
* **Simple Results Page:** A clear and concise report that lists the identified issues, allowing the user to quickly understand what needs to be fixed.

## 3. Future Roadmap (Planned Enhancements)

We have a number of exciting features planned for future versions to make the auditor even more powerful:

* **Browser Extension:** Allow users to audit a page directly from within their browser for a more seamless workflow.
* **Automated Alt-Text Suggestions:** Integrate a Generative AI model to suggest relevant alt-text for images that are missing it.
* **Code-Level Fix Suggestions:** Provide specific CSS code snippets to help developers quickly correct color contrast problems.
* **Interactive Report Visualization:** Show the identified issues highlighted directly on a visual snapshot of the audited webpage.
* **Expanded Auditing Capabilities:** Broaden the scope of the audit to check for other critical issues like missing ARIA labels, improper heading structure, and inaccessible form labels.
* **PDF Report Export:** Allow users to download a formal, shareable PDF of the accessibility report.
* **Historical Scan Comparison:** Enable users to track a website's accessibility score over time to monitor progress.

## 4. Technology Stack

* **Backend:** Python (Flask/FastAPI)
* **Web Scraping:** BeautifulSoup
* **AI / Machine Learning:** A pre-trained Computer Vision model (e.g., ResNet, MobileNet) fine-tuned for alt-text analysis.
* **Frontend:** HTML, CSS, JavaScript

## 5. Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

* Python 3.x
* pip

### Installation

1. Clone the repo
   ```sh
   git clone [https://github.com/your_username/ai-accessibility-auditor.git](https://github.com/your_username/ai-accessibility-auditor.git)
