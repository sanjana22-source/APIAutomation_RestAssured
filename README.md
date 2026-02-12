# API Automation Framework – Rest Assured

A comprehensive API test automation framework built using **Java**, **Rest Assured**, and **TestNG** to validate RESTful web services with best practices and reusable design.

REST Assured is a powerful Java library that simplifies API testing with an intuitive **DSL**, enabling efficient validation of status codes, headers, payloads, and response behavior. :contentReference[oaicite:0]{index=0}

---

##  Table of Contents

1. ⭐ Project Overview  
2. 🧱 Features  
3. 📁 Framework Structure  
4. 🛠 Getting Started  
5. 🧪 How to Run Tests  
6. 🧠 Key Concepts  
7. 📈 Reporting & Results  
8. 📌 Best Practices  
9. 📝 Contribution & License

---

##  1. Project Overview

This framework is designed to automate REST API tests using Rest Assured and TestNG.

Instead of writing simple one-off tests, this project emphasizes:

✅ Modular design  
✅ Reusable components  
✅ Support for CRUD operations  
✅ Environment & configuration management  
✅ Scalability for additional endpoints  

---

##  2. Features

✔ Supports common HTTP methods – GET, POST, PUT, DELETE  
✔ Centralized request specification and validation logic  
✔ Response assertions and verifications using fluent API  
✔ Separate test, service, and utility layers  
✔ TestNG integration for structured execution  
✔ Configuration driven via properties or YAML  
✔ Standardized reporting (logs or reports) :contentReference[oaicite:1]{index=1}

---

## 3. Framework Structure

```text
APIAutomation_RestAssured/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── utilities/                # Config, logger helpers
│   ├── test/
│       └── java/
│           ├── tests/                    # Test classes
│           └── services/                 # API service layer
│
├── config/                                # Environment configs
├── reports/                               # Test execution reports
├── pom.xml                                # Maven dependencies
└── README.md
