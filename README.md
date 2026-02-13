Methodology – Steps in Defining a Problem in ML/AI (Phishing Website Detection)

1. Understand the Problem Domain:
The first step in defining a machine learning problem is to clearly understand the domain in which the solution will operate. In this case, the domain is cybersecurity, which focuses on identifying, analyzing, and mitigating digital threats. Key application areas include spam filtering, intrusion detection, malware analysis, and phishing detection.
Phishing detection specifically involves identifying fraudulent websites that impersonate legitimate platforms to steal sensitive user information such as login credentials, credit card details, or personal data. Attackers continuously modify domain names, URL structures, and website content to evade traditional static detection mechanisms. Because phishing strategies evolve rapidly, static rule-based systems and blacklist-only approaches are often inadequate. Therefore, an adaptive machine learning-based approach is required to detect both known and previously unseen phishing websites.

2. Articulate the Problem Statement:
Problem Statement:
 Develop a machine learning model that classifies websites as phishing or legitimate with at least 90% accuracy, enabling early warning and automated mitigation to reduce user exposure and financial loss.
This statement clearly:
Defines the task as a binary classification problem
Specifies measurable performance criteria (≥ 90% accuracy)
Aligns the technical goal with business objectives such as security enhancement, automation, and cost reduction
A well-defined problem statement ensures clarity of scope and evaluation standards.

3. Identify Input Data Requirements:
The next step is to determine the data required to train and evaluate the model. Since phishing detection relies on identifying suspicious patterns in web behavior and URL characteristics, relevant data must be collected from multiple sources.
The required input data includes:
URL-based features: length of URL, presence of IP address instead of domain name, number of special characters, number of subdomains, use of HTTPS.
WHOIS metadata: domain registration age, registrar details, expiration date.
Domain reputation data: blacklist status, threat intelligence reports.
Website structural features: suspicious HTML tags, embedded scripts, hidden forms, redirection behavior.

The dataset format may be in CSV or JSON structure for ease of preprocessing and training. Public datasets such as PhishTank or OpenPhish can be used as data sources.
It is also important to consider dataset bias and privacy concerns. The dataset should include diverse examples across languages and regions to prevent overfitting. Additionally, any personally identifiable information must be handled in compliance with data protection regulations.

4. Define Output Requirements:
Clearly defining output expectations ensures alignment between technical implementation and practical usage.
The output of the system will be:
A binary classification result: “phishing” or “legitimate”
A probability score indicating confidence level

Evaluation metrics include:
Accuracy
Precision
Recall
F1-score

Since phishing detection systems may operate in real-time environments such as browser extensions or email scanners, inference time must be minimal (preferably less than one second per URL).
Interpretability is also important. Techniques such as feature importance ranking or SHAP analysis can be used to explain why a URL was classified as phishing, thereby increasing trust in the system.

5. Establish Constraints and Assumptions:
Every machine learning project operates under certain practical constraints and working assumptions.
Constraints include:
Requirement for real-time detection in automated systems
Limited availability of high-quality labeled phishing datasets
Compliance with cybersecurity and data privacy regulations

Assumptions include:
The dataset accurately represents real-world web traffic patterns
URL-based features alone are sufficient to detect phishing without requiring full website rendering
Historical phishing patterns will provide meaningful indicators for future attacks
Ethical considerations must also be addressed. False positives (misclassifying legitimate websites as phishing) should be minimized to avoid harming legitimate businesses or users.

6. Evaluate Feasibility and Impact:
Before implementation, feasibility analysis ensures that the proposed solution is technically and operationally viable.
From a feasibility perspective:
Lightweight machine learning models such as Logistic Regression or Decision Trees can run efficiently in constrained environments.

Advanced transformer-based models may improve detection accuracy but require higher computational resources.

From an impact perspective:
The system reduces manual investigation workload.
It enables early detection of phishing campaigns.
It can be integrated into web browsers, email filters, or enterprise firewalls.
It contributes to reduced financial fraud and improved user safety.

Thus, the approach demonstrates both technical viability and practical significance.

7. Document and Refine:
Proper documentation is essential throughout the project lifecycle. All datasets, preprocessing steps, model configurations, evaluation results, and assumptions should be documented systematically.
Version control tools such as GitHub repositories should be used to maintain structured documentation (e.g., README.md files). Model performance should be regularly evaluated and updated as new phishing patterns emerge. Continuous retraining and stakeholder feedback help refine the system and maintain long-term effectiveness.
