## Sauce Demo Automation Test Suite (Selenium + Java)

This repository contains an automated test suite for the [Sauce Labs Demo Website](https://www.saucedemo.com/) using **Selenium WebDriver with Java** and **TestNG**.

## Objective

Automate the customer flow of:
- Logging in
- Selecting **three random products**
- Adding them to cart
- Completing the **checkout process**

> ✅ Positive flow only (no negative or edge case tests)

---

## 🧰 Tech Stack

| Tool/Framework | Purpose |
|----------------|---------|
| Java 17        | Programming language |
| Selenium WebDriver | Browser automation |
| TestNG         | Test framework & runner |
| Maven          | Build & dependency management |
| ExtentReports  | HTML reporting |
| Page Object Model | Code organization pattern |

---

## 📁 Project Structure


## Run Test
```cmd
mvn test -Dsurefire.suiteXmlFiles=TestNg.xml
```