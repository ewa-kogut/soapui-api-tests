# SoapUI API Tests

API test project built in **SoapUI Open Source 5.10.0**.
Project file: `api-tests-soapui-project.xml`

## Tested services

| Service | Type | WSDL |
|---|---|---|
| Calculator | SOAP 1.1 | http://www.dneonline.com/calculator.asmx?WSDL |
| CountryInfoService | SOAP 1.1 | http://webservices.oorsprong.org/websamples.countryinfo/CountryInfoService.wso?WSDL |

## Approach

- Each service has its own TestSuite.
- Test data (inputs and expected values) is stored in TestCase properties and used in requests and assertions via property expansion, e.g. `${#TestCase#expected}`.
- Results are verified with XPath Match on specific response elements, not only text search (Contains).
- Positive and negative scenarios are covered.

## Test coverage

### CalculatorSuite

| TestCase | Input | Expected | Type | Assertions |
|---|---|---|---|---|
| AddTest | 2 + 3 | 5 | Positive | SOAP Response, Schema Compliance, Not SOAP Fault, Contains, XPath Match, Response SLA |
| SubtractTest | 10 − 4 | 6 | Positive | SOAP Response, Schema Compliance, Not SOAP Fault, Contains, XPath Match, Response SLA |
| MultiplyTest | 6 × 7 | 42 | Positive | SOAP Response, Schema Compliance, Not SOAP Fault, Contains, XPath Match, Response SLA |
| DivideTest | 20 / 5 | 4 | Positive | SOAP Response, Schema Compliance, Not SOAP Fault, Contains, XPath Match, Response SLA |
| DivideByZeroTest | 10 / 0 | SOAP Fault | Negative | SOAP Fault, Contains, Valid HTTP Status Codes (500), Not Contains |

### CountryInfoSuite

| TestCase | Input | Expected | Type | Assertions |
|---|---|---|---|---|
| CapitalCityTest | PL | Warsaw | Positive | SOAP Response, Not SOAP Fault, XPath Match |
| CountryListTest | – | full country list, Poland included | Positive | Not SOAP Fault, Response SLA, XPath Match: `Country count` (`count()` on list elements), XPath Match: `Poland in country list` (filtered by ISO code) |

## Found issues

**Calculator – divide by zero** returns a SOAP Fault, but:
- the response exposes a full stack trace with the internal server path (information disclosure),
- the fault code is `soap:Server`, although the error is caused by invalid client input (expected `soap:Client`),
- the exception type is `OverflowException` instead of a clear divide-by-zero message.

## How to run

1. Install [SoapUI Open Source](https://www.soapui.org/downloads/soapui/).
2. File → Import Project → select `api-tests-soapui-project.xml`.
3. Right-click the project → Run, or run a single TestSuite / TestCase.

## Roadmap

- [x] CountryInfoService: nested elements and XPath on lists (count, filter by condition)
- [ ] CountryInfoService: Property Transfer between requests
- [ ] Boundary and invalid input tests (int overflow, non-numeric input, integer division)
- [ ] SOAP MockService
- [ ] REST API tests (Restful-Booker): CRUD, token auth, JsonPath assertions
- [ ] Data-driven test with Groovy
- [ ] Headless run with testrunner in GitHub Actions
