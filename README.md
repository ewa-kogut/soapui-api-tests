# SoapUI API Tests

API test project built in **SoapUI Open Source 5.10.0**.
Tested service: public SOAP Calculator (http://www.dneonline.com/calculator.asmx?WSDL)

## Test coverage

### CalculatorSuite

| TestCase | Type | Assertions |
|---|---|---|
| AddTest (2 + 3) | Positive | SOAP Response, Schema Compliance, Not SOAP Fault, Contains, XPath Match, Response SLA |
| DivideByZeroTest (10 / 0) | Negative | SOAP Fault, Contains, Valid HTTP Status Codes (500), Not Contains |

## Found issues

Dividing by zero returns a SOAP Fault, but:
- the response exposes a full stack trace with the internal server path (information disclosure)
- fault code is `soap:Server` although the error is caused by invalid client input (expected `soap:Client`)
- the exception type is `OverflowException` instead of a clear divide-by-zero message

## How to run

1. Install SoapUI Open Source.
2. File → Import Project → select `api-tests-soapui-project.xml`.
3. Right-click the project → Run (or run a single TestSuite / TestCase).

## Roadmap

- REST API tests (Restful-Booker): CRUD, token auth, Property Transfer
- Data-driven tests with Groovy and CSV
- Running tests headless with testrunner in GitHub Actions