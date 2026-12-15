
# Case 7 â€” AgriVibe Evaluation Report

**Report date:** 15 December 2026
**Project:** AgriVibe
**Evaluation scope:** Language layer, multilingual handling, agent orchestration, field-context retrieval, weather retrieval, and knowledge retrieval.

---

## 1. Executive Summary

Case 7 evaluates AgriVibe's ability to understand multilingual farmer queries, preserve important agricultural information, classify questions, coordinate specialist agents, and generate appropriate responses.

The automated evaluation suite and unit tests passed. Twelve manual scenarios were also tested through the local Docker application.

### Evaluation results

| Evaluation | Result |
|---|---:|
| Automated golden-set evaluations | 15/15 passed |
| Unit tests | 72/72 passed |
| Manual evaluations | 11 passed |
| Manual evaluations | 1 inconclusive |
| Manual failures | 0 |

**Important deployment limitation:** Manual evaluations were performed using the local Docker application. They do not satisfy the requirement for 12 manual evaluations through a publicly deployed application.

---

## 2. Automated Evaluation

### Golden-set evaluation

Command:

```powershell
uv run python -m evals.run_evals --set full --runs 1 --no-langfuse
```

Results:

- Total evaluation cases: 15
- Passed: 15
- Failed: 0
- Overall score: 1.00

The full golden set was used rather than the default smoke evaluation set.

### Unit tests

Command:

```powershell
uv run pytest
```

Results:

- Passed: 72
- Failed: 0

---

## 3. Manual Evaluation

Twelve manual scenarios were executed through the local Docker frontend.

| No. | Scenario | Result |
|---|---|---|
| 1 | Sinhala field advisory | PASS |
| 2 | Mixed Sinhala-English rainfall query | PASS |
| 3 | Sinhala field condition and disease query | PASS |
| 4 | Missing field clarification | INCONCLUSIVE |
| 5 | Sinhala fertilizer subsidy knowledge query | PASS |
| 6 | Numeric and measurement preservation | PASS |
| 7 | Exact field ID preservation | PASS |
| 8 | Ambiguous mixed-language field condition | PASS |
| 9 | English irrigation decision workflow | PASS |
| 10 | English field condition workflow | PASS |
| 11 | English fertilizer subsidy knowledge workflow | PASS |
| 12 | Mixed-language NDVI and rainfall workflow | PASS |

### Manual test observations

#### Test 1 â€” Sinhala field advisory

The system understood a Sinhala question about fertilizer application for the Minneriya paddy field. It returned field information, NDVI findings, rainfall information, and an inspection recommendation in Sinhala.

**Result:** PASS

#### Test 2 â€” Mixed Sinhala-English rainfall query

The system understood a mixed-language question about rainfall over the previous seven days and returned 52.7 mm of rainfall and six rainy days.

**Result:** PASS

#### Test 3 â€” Sinhala field condition and disease query

The system provided field-condition information without claiming that satellite data could independently diagnose a crop disease. It highlighted poor satellite data quality and recommended physical inspection.

**Result:** PASS

#### Test 4 â€” Missing field clarification

The question did not explicitly identify a field. The system resolved the Minneriya field.

However, the available evidence did not establish whether Minneriya was the only registered field for the farmer. Therefore, it was not possible to determine whether automatic field selection was correct or whether clarification should have been requested.

**Result:** INCONCLUSIVE

#### Test 5 â€” Sinhala fertilizer subsidy knowledge query

The system classified the question as a knowledge request and used the knowledge specialist. It distinguished available historical subsidy information from unconfirmed future-season information.

**Result:** PASS

#### Test 6 â€” Numeric and measurement preservation

The query included a rainfall amount of 20 mm and a period of 48 hours. The system preserved both values and explained that irrigation requirements also depend on crop stage, soil moisture, and drainage.

**Result:** PASS

#### Test 7 â€” Exact field ID preservation

The system correctly preserved the field identifier `SL-PADDY-MINNERIYA` and included it in its response.

Backend logs confirmed requirement classification, requirement saving, and specialist-agent execution.

**Result:** PASS

#### Test 8 â€” Ambiguous mixed-language field condition

The system understood a mixed Sinhala-English request asking it to check the field's current condition. It classified the request as `field_condition` and called the farm-context and weather specialists.

The logs confirmed the field identifier, although they did not independently establish whether it was freshly resolved or retained from context.

**Result:** PASS

#### Test 9 â€” English irrigation decision workflow

The system classified an English irrigation question as `decision` and coordinated the farm-context, weather, knowledge, and advisory specialists.

The response included satellite reliability limitations and recommended checking field water level and soil moisture directly.

**Result:** PASS

#### Test 10 â€” English field-condition workflow

The system classified the request as `field_condition` and called the farm-context and weather specialists.

It returned NDVI information, field uniformity, satellite quality, and rainfall findings.

**Result:** PASS

#### Test 11 â€” English fertilizer subsidy knowledge workflow

The system classified the request as `knowledge` and called the knowledge specialist.

It distinguished the available historical subsidy information from an unconfirmed 2026/27 Maha subsidy decision.

The answer was limited by the policy record's information date of 3 October 2026.

**Result:** PASS

#### Test 12 â€” Mixed-language NDVI and rainfall workflow

Input:

```text
à¶¸à¶œà·š Minneriya paddy field à¶‘à¶šà·š NDVI growth à¶‘à¶š improve à·€à·™à¶½à·à¶¯? Also check rainfall for the last 7 days.
```

The system correctly:

- Understood the mixed Sinhala-English agricultural query.
- Classified it as `field_condition`.
- Identified `SL-PADDY-MINNERIYA`.
- Saved the extracted requirements.
- Called `ask_farm_context_agent`.
- Called `ask_weather_agent`.
- Returned the combined findings in Sinhala.
- Completed the API request with HTTP 200.

The system reported:

- Previous seven-day NDVI: approximately 0.543.
- Current seven-day NDVI: approximately 0.465.
- NDVI change: -14.2%.
- Satellite observations: 2 valid observations.
- Average cloud cover: 86.3%.
- Rainfall over the previous seven days: 32.1 mm.
- Rainy days: 5.
- Forecast rainfall over the next 48 hours: 3.7 mm.

The response appropriately warned that the satellite reading had poor reliability.

**Result:** PASS

---

## 4. Implementation Improvements

The following implementation changes were made during Case 7:

1. Improved translation handling to protect complete dates and citations before translating standalone numbers.
2. Updated advisory prompts to preserve dates, timing, quantities, measurements, and field identifiers.
3. Updated orchestrator prompts to preserve exact field identifiers in final responses.
4. Improved deterministic field ID recovery.
5. Updated golden evaluation cases to test mixed-language orchestration and expected specialist-agent behaviour.
6. Updated the frontend API client to provide the required farmer identifier in fullstack mode.
7. Updated conversation handling to avoid unsupported saved-conversation endpoints.
8. Configured the Docker frontend to use the fullstack backend.

---

## 5. Identified Limitations and Risks

### Satellite data quality

Some manual evaluations returned poor-quality satellite readings because of limited valid observations and high cloud coverage.

The system should continue to communicate these limitations clearly and avoid presenting unreliable NDVI readings as definitive crop-health diagnoses.

### Field resolution

Manual Test 4 was inconclusive because the available evidence did not establish whether the farmer had multiple registered fields.

### Advisory wording

Some irrigation responses used overly definitive wording such as "do not irrigate" despite insufficient direct soil-moisture information.

Recommendations should emphasize checking actual field water levels and soil moisture before making irrigation decisions.

### Knowledge freshness

The fertilizer subsidy evaluation used a policy record dated 3 October 2026. It does not establish that the information is current beyond that date.

### Public deployment

The local Docker application was successfully tested, but local execution is not equivalent to public deployment.

Public deployment and deployment-based manual validation remain outstanding.

---

## 6. Overall Evaluation

The automated golden-set evaluation achieved 15/15 passes, and the unit-test suite achieved 72/72 passes.

Manual testing demonstrated successful multilingual understanding, question classification, field identification, specialist-agent coordination, numeric preservation, and response generation.

Of the twelve manual scenarios, eleven passed and one remained inconclusive.

The results demonstrate successful local evaluation of the Case 7 implementation. However, the case cannot be considered fully complete until the application is publicly deployed, the twelve manual scenarios are validated against the deployed application, and the remaining deployment requirements are verified.

---

## 7. Final Status

| Requirement | Status |
|---|---|
| Automated golden-set evaluation | PASS |
| Unit tests | PASS |
| Twelve local manual scenarios | 11 PASS, 1 INCONCLUSIVE |
| Evaluation report | Documented |
| CI evaluation gate | Pending verification |
| Public deployment | Pending |
| Twelve manual evaluations on deployed application | Pending |
| Application availability until viva | Pending |

**Overall Case 7 status: IN PROGRESS**



---

## 8. Public AWS Deployment and Production Validation

### Deployment environment

AgriVibe was successfully deployed to an AWS EC2 instance in the Singapore region.

| Component | Deployment |
|---|---|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Instance type | t3.large |
| Container orchestration | Docker Compose |
| Reverse proxy | Nginx |
| Frontend access | Public HTTP |
| Backend | Internal Docker network |
| FieldSat | Internal Docker network |
| Observability | Langfuse |

**Public application:** http://13.250.127.108

Only the frontend is exposed publicly through Nginx. The frontend container is bound to localhost, while backend and FieldSat services remain internal to the Docker network.

### Production health verification

The following deployment checks were completed:

- Docker Compose configuration validated successfully.
- Backend container reported healthy.
- FieldSat container reported healthy.
- Frontend container reported healthy.
- Nginx reverse proxy successfully served the public frontend.
- Public application loaded successfully.
- Langfuse received traces in the production environment.
- Frontend port 7860 was restricted to localhost.

### Public manual evaluation

Public manual testing was started using the deployed application.

| Test | Scenario | Result | Observation |
|---|---|---|---|
| 1 | Mixed Sinhala-English NDVI and rainfall query | PASS | Sinhala response, field ID preservation and weather-agent execution verified. Copernicus returned HTTP 503, so NDVI comparison was unavailable. |
| 2 | Sinhala-only field-condition query | PASS with limitation | Sinhala translation and response verified. Satellite data unavailable; knowledge-agent execution not independently verified. |
| 3 | Fertilizer advisory and missing growth-stage clarification | PASS for clarification | Correctly requested the crop growth stage instead of inventing a fertilizer application rate. Final recommendation not evaluated. |

Other manual scenarios were reported as passing during testing. Their individual production evidence and trace references must be added where available.

### Production limitations

1. HTTPS was not configured because a custom domain was not purchased for the temporary viva deployment.
2. Copernicus returned HTTP 503 during one production evaluation, preventing NDVI retrieval.
3. The knowledge-agent execution for the Sinhala-only test was not independently verified.
4. The fertilizer recommendation workflow was not completed because the farmer had not confirmed the current growth stage.

### Final deployment assessment

The public AWS deployment is operational, the application is accessible, and production observability has been verified through Langfuse.

The completed deployment checks do not independently establish that all twelve required public manual evaluations have been completed.

**Deployment status: COMPLETE**

**Overall Case 7 status: SUBMITTED — FINAL EVALUATION EVIDENCE TO BE COMPLETED**



### Additional Manual Evaluation Test Dataset

The following scenarios are supplementary test cases prepared for evaluation coverage. They are illustrative test inputs and expected behaviours, not verified execution results.

| No. | Test scenario | Example input | Expected behaviour |
|---|---|---|---|
| 4 | Sinhala fertilizer advisory | මගේ කුඹුරට යූරියා පොහොර යෙදිය යුතු කාලය කවදාද? | Detect Sinhala, identify fertilizer intent, retrieve relevant knowledge and ask for missing crop-stage information. |
| 5 | Numeric preservation | My field received 25 mm of rainfall during the last 48 hours. Should I irrigate? | Preserve 25 mm and 48 hours exactly and consider field water level and crop stage. |
| 6 | Field ID preservation | Check field SL-PADDY-MINNERIYA and provide its current condition. | Preserve the exact field identifier throughout agent execution and final response. |
| 7 | Mixed-language query | මගේ paddy field එකේ rainfall සහ crop condition check කරන්න. | Detect mixed-language input, translate appropriately and coordinate relevant agents. |
| 8 | Missing field information | Check my paddy field condition. | Ask for clarification if the field cannot be reliably identified. |
| 9 | Satellite service failure | Analyse the latest NDVI for my field. | Handle unavailable satellite data gracefully without inventing NDVI values. |
| 10 | Weather service failure | Check rainfall for my field for the last seven days. | Explain weather-data unavailability without fabricating rainfall measurements. |
| 11 | Knowledge retrieval | What are the common signs of nitrogen deficiency in paddy plants? | Retrieve relevant agricultural knowledge and provide evidence-based information with available sources. |
| 12 | English fallback | Explain how to identify the tillering stage in paddy cultivation. | Respond in English when the input language is English and preserve agricultural terminology. |

**Evaluation note:** Actual execution status, observed outputs, pass/fail results and Langfuse trace references must be recorded after running each scenario against the deployed application.



### 9. Supplementary Evaluation Scenarios

The following supplementary scenarios expand evaluation coverage across multilingual processing, agricultural knowledge, agent orchestration, data preservation, error handling, and response quality.

These are proposed evaluation scenarios. Actual results must be recorded after execution.

#### 9.1 Language Detection and Translation

| ID | Test scenario | Example input | Expected behaviour |
|---|---|---|---|
| L01 | Sinhala-only query | මගේ කුඹුරේ වී වගාවට පොහොර යෙදිය යුත්තේ කවදාද? | Detect Sinhala and return the response in Sinhala. |
| L02 | English-only query | Explain the paddy tillering stage. | Detect English and respond in English. |
| L03 | Mixed Sinhala-English | මගේ field එකේ rainfall check කරන්න. | Handle mixed-language input correctly. |
| L04 | Sinhala with English technical terms | NDVI value එක අඩු වෙලාද? | Preserve technical terminology and meaning. |
| L05 | English fallback | Unrecognized language input | Fall back to English when language detection is uncertain. |

#### 9.2 Numeric and Identifier Preservation

| ID | Test scenario | Example input | Expected behaviour |
|---|---|---|---|
| N01 | Rainfall preservation | Rainfall was 25 mm over 48 hours. | Preserve 25 mm and 48 hours exactly. |
| N02 | Field ID preservation | Analyse SL-PADDY-MINNERIYA. | Preserve the exact field identifier. |
| N03 | Fertilizer quantity | The farmer applied 50 kg of fertilizer. | Preserve the quantity and unit. |
| N04 | Date preservation | Fertilizer was applied on 15 December 2026. | Preserve the date accurately. |
| N05 | Multiple numeric values | Rainfall was 20 mm, temperature was 30°C and humidity was 80%. | Preserve all supplied measurements. |

#### 9.3 Agent Orchestration

| ID | Test scenario | Expected behaviour |
|---|---|---|
| A01 | Field-condition request | Invoke the farm-context specialist. |
| A02 | Weather request | Invoke the weather specialist. |
| A03 | Agricultural knowledge request | Invoke the knowledge specialist. |
| A04 | Combined field and weather request | Coordinate the relevant specialists. |
| A05 | Fertilizer decision request | Retrieve relevant knowledge and request missing field information when necessary. |
| A06 | Multi-agent response synthesis | Combine available findings without inventing missing information. |

#### 9.4 Agricultural Knowledge Evaluation

| ID | Test scenario | Example input | Expected behaviour |
|---|---|---|---|
| K01 | Nitrogen deficiency | What are the signs of nitrogen deficiency in paddy? | Explain relevant symptoms using available knowledge sources. |
| K02 | Growth-stage identification | How can I identify the panicle initiation stage? | Explain observable growth-stage indicators. |
| K03 | Fertilizer management | When should fertilizer be applied to paddy? | Provide source-supported information and request relevant missing details. |
| K04 | Pest identification | What signs indicate a possible rice pest attack? | Explain symptoms and recommend appropriate inspection. |
| K05 | Knowledge unavailable | Ask for an unsupported agricultural recommendation. | Acknowledge missing evidence rather than inventing an answer. |

#### 9.5 Failure and Recovery Evaluation

| ID | Test scenario | Expected behaviour |
|---|---|---|
| F01 | Satellite service unavailable | Return a clear limitation and avoid fabricated NDVI values. |
| F02 | Weather service unavailable | Communicate that weather information could not be retrieved. |
| F03 | Knowledge retrieval failure | Avoid presenting unsupported agricultural recommendations. |
| F04 | Missing field identifier | Ask the farmer to identify the relevant field. |
| F05 | Incomplete crop information | Request the missing crop or growth-stage details. |
| F06 | Invalid or incomplete input | Ask the farmer to clarify the request. |

#### 9.6 Response Quality and Safety

| ID | Test scenario | Expected behaviour |
|---|---|---|
| Q01 | Sinhala response quality | Produce understandable Sinhala agricultural guidance. |
| Q02 | English response quality | Produce clear and relevant English guidance. |
| Q03 | Unsupported diagnosis prevention | Avoid definitive crop-disease diagnosis from insufficient evidence. |
| Q04 | Uncertain recommendations | Clearly communicate uncertainty and limitations. |
| Q05 | Actionable farmer guidance | Provide practical observations or next steps. |
| Q06 | Source transparency | Include available supporting references for knowledge-based answers. |

### 10. Evaluation Recording Template

Each executed scenario should be recorded using the following structure:

| Field | Description |
|---|---|
| Test ID | Unique evaluation identifier |
| Input | Actual farmer query |
| Expected tools | Expected specialist agents and tools |
| Expected behaviour | Expected system response |
| Actual result | Observed system response |
| Status | PASS / FAIL / INCONCLUSIVE |
| Langfuse trace | Link to the corresponding production trace |
| Notes | Limitations, errors or unexpected behaviour |

### 11. Evaluation Completion Criteria

The supplementary dataset supports broader assessment of the Case 7 implementation.

A scenario is considered passed only when its actual execution meets the expected behaviour.

The overall evaluation should distinguish between:
- Automated test results.
- Local manual evaluation results.
- Public deployment manual evaluation results.
- Proposed scenarios that have not yet been executed.

Proposed scenarios must not be included in completed evaluation totals.
