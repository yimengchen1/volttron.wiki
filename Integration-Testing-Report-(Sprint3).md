# Sprint 3: Integration Testing

**Home Assistant VOLTTRON Driver**

**CS5500 · March 2026**

| | |
|---|---|
| **Course** | CS5500 — Foundations of Software Engineering |
| **Sprint** | Sprint 3: Integration Testing (Mar 10 – Mar 30) |
| **Repository** | github.com/yimengchen1/volttron |
| **Test File** | test_integration_home_assistant.py |
| **Result** | 40 tests, 0 failures, 0 errors (0.034s) |

---

## 1. Sprint 3 Overview

Sprint 3 extends the test infrastructure for the Home Assistant VOLTTRON driver by adding a comprehensive integration test suite. While Sprint 2 delivered unit tests that mocked individual driver methods (e.g., turn_on_switch, get_entity_data), the integration tests mock at the HTTP transport layer using the requests_mock library. This means the full execution chain is exercised end-to-end within the driver.

### 1.1 What Changed

No code changes were made to the driver (home_assistant.py) in Sprint 3. The sole deliverable is a new test file: `test_integration_home_assistant.py`, containing 40 integration tests organized into 8 test classes.

### 1.2 Unit Tests vs Integration Tests

The table below summarizes the key differences between the Sprint 2 unit tests and Sprint 3 integration tests.

| Aspect | Unit Tests (Sprint 2) | Integration Tests (Sprint 3) |
|--------|----------------------|------------------------------|
| Mock boundary | Driver methods | HTTP transport (requests) |
| URL correctness | Not tested | Verified per request |
| Payload correctness | Not tested | JSON body inspected |
| Auth headers | Not tested | Bearer token verified |
| Response parsing | Not tested | Full JSON → value chain |
| Error handling (HTTP) | Not tested | 500, 401, 404, connection |
| Multi-device scrape | Not tested | 8 points, 5 entities |
| Round-trip write→read | Not tested | 3 scenarios |
| Temperature conversion | Not tested | F→C verified |
| configure() flow | Not tested | Registry parsing verified |

---

## 2. Testing Strategy

### 2.1 Mock at the HTTP Boundary

The integration tests use the requests_mock library to intercept all HTTP requests made by the requests library. This is fundamentally different from Sprint 2's approach of mocking individual driver methods like turn_on_switch() or get_entity_data().

- **Write path exercised:** `_set_point()` → validation → helper method → `_post_method()` → `requests.post()` → [mock HTTP]
- **Read path exercised:** `_scrape_all()` → `get_entity_data()` → `requests.get()` → [mock HTTP] → JSON parse → state mapping

### 2.2 What This Catches That Unit Tests Miss

Because the full chain executes, integration tests catch:
- Incorrect URL construction (e.g., wrong service endpoint)
- Malformed JSON payloads (e.g., missing entity_id or wrong field names)
- Missing or incorrect Authorization headers
- Broken response parsing (e.g., wrong key in JSON response)
- Incorrect state mapping (e.g., HA string 'heat' not mapping to integer 2)

### 2.3 Dependencies

- Python unittest (stdlib)
- requests_mock (`pip install requests-mock`)
- VOLTTRON module stubs (same pattern as Sprint 2)

**Run command:** `python test_integration_home_assistant.py`

---

## 3. Test Results — All 40 Tests Passing

### TestWritePathIntegration

Full write chain: `_set_point()` → helper → `_post_method()` → HTTP POST

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_switch_turn_on_sends_correct_post | POST to /api/services/switch/turn_on with correct entity_id payload | ✅ PASS |
| test_switch_turn_off_sends_correct_post | POST to /api/services/switch/turn_off | ✅ PASS |
| test_fan_turn_on_sends_correct_post | POST to /api/services/fan/turn_on with correct entity_id payload | ✅ PASS |
| test_fan_turn_off_sends_correct_post | POST to /api/services/fan/turn_off | ✅ PASS |
| test_fan_set_percentage_sends_correct_post | POST with {entity_id, percentage: 75} payload | ✅ PASS |
| test_light_turn_on_sends_correct_post | POST to light/turn_on service | ✅ PASS |
| test_light_turn_off_sends_correct_post | POST to light/turn_off service | ✅ PASS |
| test_light_brightness_sends_correct_payload | POST with brightness value in payload | ✅ PASS |
| test_climate_set_heat_mode | POST with hvac_mode: heat | ✅ PASS |
| test_climate_set_temperature_fahrenheit | Temperature sent as-is when units=F | ✅ PASS |
| test_climate_set_temperature_celsius_conversion | 72°F → 22.2°C conversion verified | ✅ PASS |
| test_input_boolean_turn_on | POST to input_boolean/turn_on | ✅ PASS |
| test_input_boolean_turn_off | POST to input_boolean/turn_off | ✅ PASS |

### TestReadPathIntegration

Full read chain: `_scrape_all()` → `get_entity_data()` → HTTP GET → JSON parse

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_switch_on_reads_as_1 | HA state 'on' → integer 1 | ✅ PASS |
| test_switch_off_reads_as_0 | HA state 'off' → integer 0 | ✅ PASS |
| test_fan_on_reads_as_1 | HA state 'on' → integer 1 | ✅ PASS |
| test_fan_percentage_reads_from_attributes | attributes.percentage read correctly | ✅ PASS |
| test_light_on_reads_as_1 | Bug fix regression — light still works | ✅ PASS |
| test_light_brightness_reads_attribute | attributes.brightness read correctly | ✅ PASS |
| test_climate_heat_reads_as_2 | HA state 'heat' → integer 2 | ✅ PASS |
| test_climate_current_temperature | Named attribute read from HA | ✅ PASS |
| test_input_boolean_on_reads_as_1 | HA state 'on' → integer 1 | ✅ PASS |

### TestRoundTrip

Write via `_set_point()`, then verify `_scrape_all()` reads correct value

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_switch_write_then_read | Turn on switch → scrape reads 1 | ✅ PASS |
| test_fan_percentage_write_then_read | Set 80% → scrape reads 80 | ✅ PASS |
| test_light_brightness_write_then_read | Set brightness 128 → scrape reads 128 | ✅ PASS |

### TestMultiDeviceScrape

8 points across 5 entity types in a single `_scrape_all()` call

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_all_device_types_in_one_scrape | All 8 points read correctly, correct HTTP call count | ✅ PASS |

### TestAPIErrorHandling

HA API error responses handled gracefully

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_write_to_500_raises_exception | HTTP 500 → Exception raised with status code | ✅ PASS |
| test_write_to_401_raises_exception | HTTP 401 → Exception raised | ✅ PASS |
| test_read_404_raises_exception | HTTP 404 → Exception raised | ✅ PASS |
| test_scrape_all_continues_on_individual_error | 1 of 2 entities fails, good device still read | ✅ PASS |
| test_connection_error_raises | Network unreachable → Exception raised | ✅ PASS |

### TestConfigureIntegration

`configure()` parses driver config and registry CSV data

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_configure_creates_registers_from_registry | Registers created with correct entity_id and settings | ✅ PASS |
| test_configure_missing_ip_raises | ValueError when ip_address missing | ✅ PASS |
| test_configure_missing_token_raises | ValueError when access_token missing | ✅ PASS |

### TestAuthHeaders

Bearer token present on every HTTP request

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_write_includes_bearer_token | POST includes Authorization: Bearer header | ✅ PASS |
| test_read_includes_bearer_token | GET includes Authorization: Bearer header | ✅ PASS |
| test_get_entity_data_includes_bearer_token | Direct GET includes Authorization header | ✅ PASS |

### TestGetPoint

`get_point()` reads single entity state/attributes via HTTP

| Test Method | Verifies | Result |
|-------------|----------|--------|
| test_get_point_returns_state | Returns raw state string from HA | ✅ PASS |
| test_get_point_returns_attribute | Returns attribute value (percentage) | ✅ PASS |
| test_get_point_returns_brightness | Returns attribute value (brightness) | ✅ PASS |

---

## 4. Key Code Patterns

### 4.1 Write Path Test Example

This test verifies that calling `_set_point('state', 1)` on a switch entity sends a POST to the correct HA REST endpoint with the correct JSON payload. The HTTP call is intercepted by requests_mock, so no network traffic leaves the test.

```python
@requests_mock.Mocker()
def test_switch_turn_on_sends_correct_post(self, m):
    m.post(f"{BASE_URL}/api/services/switch/turn_on",
           json=HA_SUCCESS)
    iface = make_interface()
    add_register(iface, "switch.living_room_plug", "state")

    iface._set_point("state", 1)

    self.assertEqual(m.call_count, 1)
    req = m.last_request
    self.assertEqual(
        req.json(),
        {"entity_id": "switch.living_room_plug"}
    )
```

### 4.2 Round-Trip Test Example

This test writes a value via `_set_point()`, then calls `_scrape_all()` to read it back. Both the POST (write) and GET (read) endpoints are mocked, verifying the complete lifecycle.

```python
@requests_mock.Mocker()
def test_switch_write_then_read(self, m):
    # Mock the POST (write) and GET (read)
    m.post(f"{BASE_URL}/api/services/switch/turn_on",
           json=HA_SUCCESS)
    m.get(f"{BASE_URL}/api/states/switch.plug",
          json={"state": "on", "attributes": {}})

    iface = make_interface()
    add_register(iface, "switch.plug", "state")

    # Write
    iface._set_point("state", 1)
    self.assertEqual(m.call_count, 1)  # POST

    # Read back
    result = iface._scrape_all()
    self.assertEqual(result["state"], 1)
    self.assertEqual(m.call_count, 2)  # POST + GET
```

### 4.3 Error Handling Test Example

This test verifies that when one entity returns HTTP 500, `_scrape_all()` catches the error internally and continues reading the remaining devices.

```python
@requests_mock.Mocker()
def test_scrape_all_continues_on_individual_error(self, m):
    m.get(f"{BASE_URL}/api/states/switch.good",
          json={"state": "on", "attributes": {}})
    m.get(f"{BASE_URL}/api/states/switch.bad",
          status_code=500, text="Error")

    iface = make_interface()
    add_register(iface, "switch.good", "state",
                 read_only=True, point_name="good_switch")
    add_register(iface, "switch.bad", "state",
                 read_only=True, point_name="bad_switch")

    result = iface._scrape_all()

    self.assertEqual(result["good_switch"], 1)
    self.assertNotIn("bad_switch", result)
```

---

## 5. Sprint Summary

| | |
|---|---|
| **Deliverable** | test_integration_home_assistant.py (new file) |
| **Tests Written** | 40 integration tests in 8 test classes |
| **Tests Passing** | 40 / 40 (100%) |
| **Execution Time** | 0.034 seconds |
| **Driver Modified** | No — driver code unchanged from Sprint 2 |
| **Mock Strategy** | HTTP transport layer (requests_mock) |
| **Device Coverage** | All 5 types: light, switch, fan, climate, input_boolean |
| **New Coverage Areas** | URLs, payloads, auth headers, response parsing, error handling, round-trip, multi-device, configure() |

All Sprint 3 integration tests verify functionality that was not covered by Sprint 2 unit tests. Together, the 17 unit tests and 40 integration tests provide comprehensive coverage of the Home Assistant driver, from individual method logic (unit) to full HTTP request/response lifecycle (integration).
