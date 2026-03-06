# Code Change Summary

**Home Assistant Driver · `home_assistant.py`**  
Sprint 2: Design and Implementation · March 2026

---

## Overview

| **#** | **Method / Area** | **Change Type** | **Description** |
|-------|-------------------|-----------------|-----------------|
| 1 | `_set_point()` | New Feature | Added `elif` branches for `switch.*` and `fan.*` write control |
| 2 | `_scrape_all()` | Bug Fix + New Feature | Fixed incorrect or-condition; added switch and fan read handling |
| 3 | Helper methods (×5) | New Feature | `turn_on/off_switch`, `turn_on/off_fan`, `set_fan_percentage` |
| 4 | `test_home_assistant.py` | New Test File | 17 unit tests covering all Sprint 2 changes |

> **Colour key in code blocks:** unchanged / context · `[NEW]` added lines · `[FIX]` bug-fix lines · `#` comments

---

## 1. Background and Motivation

The Home Assistant (HA) driver in VOLTTRON supports two-way communication with a Home Assistant instance via its REST API. Prior to Sprint 2, the driver's write path (`_set_point`) handled only three device types: lights, input booleans, and climate (thermostats). Any other entity type was rejected with an "unsupported" error.

Sprint 2 extends write-access to two additional device types — switches and fans — following the if-elif branching approach recommended by the instructor. A pre-existing Python logic bug in the read path (`_scrape_all`) was also identified and fixed during this sprint.

The design document produced in Sprint 1 originally proposed a configuration-driven approach. Based on instructor feedback, the simpler if-elif pattern was adopted instead, as it is lower-risk, consistent with the existing code style, and sufficient for the current project scope.

### Driver Architecture (unchanged)

The overall write flow through the driver remains the same:

```
Client / Agent
      |
      v  set_point RPC
PlatformDriver
      |
      v  _set_point()
HomeAssistant Interface
      |
      v  HTTP POST
Home Assistant REST API  /api/services/<domain>/<service>
```

---

## 2. Change 1 — `_set_point()`: New `elif` Branches

### Purpose

`_set_point()` is called by the VOLTTRON PlatformDriver whenever an agent writes a value to a registered point. It validates the value, selects the correct HA REST service based on the entity type, and dispatches the HTTP call. Two new `elif` branches were appended to extend support to switches and fans. No existing branches were modified.

### Before (the `else` block that rejected all unsupported devices)

```python
else:
    error_msg = f"Unsupported entity_id: {register.entity_id}. " \
                f"Currently set_point is supported only for thermostats and lights"
    _log.error(error_msg)
    raise ValueError(error_msg)
```

### After — switch branch (inserted before `else`)

```python
# =================================================================
# [SPRINT 2 - NEW] Switch control
# Supports: state (0 = off, 1 = on)
# Calls turn_on_switch() or turn_off_switch() via the HA REST API.
# =================================================================
elif "switch." in register.entity_id:
    if entity_point == "state":
        if isinstance(register.value, int) and register.value in [0, 1]:
            if register.value == 1:
                self.turn_on_switch(register.entity_id)
            elif register.value == 0:
                self.turn_off_switch(register.entity_id)
        else:
            raise ValueError(f"State value should be 0 or 1")
    else:
        raise ValueError(f"Currently switch only supports state, got: {entity_point}")
```

### After — fan branch (inserted before `else`)

```python
# =================================================================
# [SPRINT 2 - NEW] Fan control
# Supports: state (0=off, 1=on) and percentage (0-100 fan speed)
# =================================================================
elif "fan." in register.entity_id:
    if entity_point == "state":
        if isinstance(register.value, int) and register.value in [0, 1]:
            if register.value == 1:
                self.turn_on_fan(register.entity_id)
            elif register.value == 0:
                self.turn_off_fan(register.entity_id)
        else:
            raise ValueError(f"State value should be 0 or 1")
    elif entity_point == "percentage":
        if isinstance(register.value, int) and 0 <= register.value <= 100:
            self.set_fan_percentage(register.entity_id, register.value)
        else:
            raise ValueError(f"Fan percentage must be 0-100")
    else:
        raise ValueError(f"Fan supports state or percentage, got: {entity_point}")
```

### Supported Points Summary

| **Entity Prefix** | **entity_point** | **Accepted Value** | **HA Service Called** | **Status** |
|-------------------|------------------|--------------------|-----------------------|------------|
| `light.*` | state | 0 or 1 | `light.turn_off` / `turn_on` | Existing |
| `light.*` | brightness | 0 – 255 | `light.turn_on` (with brightness) | Existing |
| `input_boolean.*` | state | 0 or 1 | `input_boolean.turn_off` / `turn_on` | Existing |
| `climate.*` | state | 0, 2, 3, 4 | `climate.set_hvac_mode` | Existing |
| `climate.*` | temperature | numeric | `climate.set_temperature` | Existing |
| `switch.*` | state | 0 or 1 | `switch.turn_off` / `turn_on` | **NEW ✓** |
| `fan.*` | state | 0 or 1 | `fan.turn_off` / `turn_on` | **NEW ✓** |
| `fan.*` | percentage | 0 – 100 | `fan.set_percentage` | **NEW ✓** |

---

## 3. Change 2 — `_scrape_all()`: Bug Fix + New Read Handling

### Bug Fix — Incorrect Python or-condition

A Python logic error was present in the original code. The condition used to match light and input_boolean entities was:

```python
elif "light." or "input_boolean." in entity_id:  # original — incorrect
```

In Python, `"light."` is a non-empty string literal and therefore always evaluates to `True`, causing every non-thermostat entity to be processed by this branch. The corrected condition:

```python
# [SPRINT 2 - BUG FIX]
elif "light." in entity_id or "input_boolean." in entity_id:  # corrected
```

### New Read Handling — switch and fan

**Switch read branch (new)**

```python
elif "switch." in entity_id:
    if entity_point == "state":
        state = entity_data.get("state", None)
        register.value = 1 if state == "on" else 0
        result[register.point_name] = register.value
```

**Fan read branch (new)**

```python
elif "fan." in entity_id:
    if entity_point == "state":
        state = entity_data.get("state", None)
        register.value = 1 if state == "on" else 0
        result[register.point_name] = register.value
    elif entity_point == "percentage":
        attribute = entity_data.get("attributes", {}).get("percentage", 0)
        register.value = attribute
        result[register.point_name] = attribute
```

---

## 4. Change 3 — New Helper Methods (×5)

Five new methods were added at the bottom of the Interface class following the same structure as the existing light and input_boolean helpers. All five delegate to `_post_method()` for the actual HTTP call.

| **Method** | **HA REST Endpoint** | **Key Payload Fields** |
|------------|----------------------|------------------------|
| `turn_on_switch(entity_id)` | `/api/services/switch/turn_on` | `{"entity_id": "..."}` |
| `turn_off_switch(entity_id)` | `/api/services/switch/turn_off` | `{"entity_id": "..."}` |
| `turn_on_fan(entity_id)` | `/api/services/fan/turn_on` | `{"entity_id": "..."}` |
| `turn_off_fan(entity_id)` | `/api/services/fan/turn_off` | `{"entity_id": "..."}` |
| `set_fan_percentage(entity_id, pct)` | `/api/services/fan/set_percentage` | `{"entity_id": "...", "percentage": N}` |

---

## 5. Unit Tests — `test_home_assistant.py`

### Overview

A standalone test file was written using Python's built-in `unittest` framework. It does not require a running VOLTTRON instance or a real Home Assistant device — all external dependencies are stubbed out at the top of the file using `sys.modules`, and all HTTP calls are replaced with `unittest.mock.patch`.

**Run command:**

```bash
python test_home_assistant.py
```

**Result: 17 tests, 0 failures, 0 errors ✅** (0.004s)

### Test Structure

Tests are organised into four classes, each targeting a distinct area of the Sprint 2 changes.

#### Class 1 — `TestSwitchSetPoint` (4 tests)

Covers write control of `switch.*` entities via `_set_point()`.

| **Test Method** | **Input** | **Expected Outcome** |
|-----------------|-----------|----------------------|
| `test_turn_on_switch` | value = 1 | `turn_on_switch()` called with entity_id |
| `test_turn_off_switch` | value = 0 | `turn_off_switch()` called with entity_id |
| `test_invalid_switch_value_raises` | value = 5 | `ValueError` raised |
| `test_unsupported_switch_point_raises` | entity_point = `'brightness'` | `ValueError` raised |

#### Class 2 — `TestFanSetPoint` (5 tests)

Covers write control of `fan.*` entities via `_set_point()`.

| **Test Method** | **Input** | **Expected Outcome** |
|-----------------|-----------|----------------------|
| `test_turn_on_fan` | value = 1 | `turn_on_fan()` called with entity_id |
| `test_turn_off_fan` | value = 0 | `turn_off_fan()` called with entity_id |
| `test_set_fan_percentage` | percentage = 60 | `set_fan_percentage()` called with entity_id and 60 |
| `test_invalid_percentage_raises` | percentage = 150 | `ValueError` raised |
| `test_invalid_fan_state_raises` | value = 99 | `ValueError` raised |

#### Class 3 — `TestScrapeAll` (6 tests)

Covers reading state from switch and fan entities via `_scrape_all()`. `get_entity_data()` is mocked to return a controlled HA API response.

| **Test Method** | **Mocked HA State** | **Expected Result** |
|-----------------|---------------------|---------------------|
| `test_switch_on_reads_as_1` | state = `"on"` | `result['state'] == 1` |
| `test_switch_off_reads_as_0` | state = `"off"` | `result['state'] == 0` |
| `test_fan_on_reads_as_1` | state = `"on"` | `result['state'] == 1` |
| `test_fan_off_reads_as_0` | state = `"off"` | `result['state'] == 0` |
| `test_fan_percentage_reads_correctly` | attributes.percentage = 75 | `result['percentage'] == 75` |
| `test_light_still_reads_correctly` | state = `"on"` (regression) | `result['state'] == 1` (bug fix verified) |

#### Class 4 — `TestReadOnlyRejection` (2 tests)

Confirms that `_set_point()` raises `IOError` before attempting any write when the register is marked read-only. Applies to both new device types.

| **Test Method** | **Register** | **Expected Outcome** |
|-----------------|--------------|----------------------|
| `test_read_only_switch_raises` | `switch.plug` (read_only=True) | `IOError` raised |
| `test_read_only_fan_raises` | `fan.bedroom_fan` (read_only=True) | `IOError` raised |

### How Mocking Works

Because the driver makes live HTTP calls and depends on VOLTTRON internals, two isolation techniques are used:

- **Module stubs:** VOLTTRON and `platform_driver` are inserted into `sys.modules` as empty module objects before import, so the driver file loads without any VOLTTRON installation.
- **Method mocks:** `unittest.mock.patch` replaces individual methods (`turn_on_switch`, `get_entity_data`, etc.) with `MagicMock` objects, allowing tests to assert which method was called and with what arguments, without making any real network requests.

**Example — asserting that the correct helper was called:**

```python
def test_turn_on_switch(self):
    iface, _ = make_interface("switch.living_room_plug", "state")
    with patch.object(iface, "turn_on_switch") as mock_on:
        iface._set_point("state", 1)
        mock_on.assert_called_once_with("switch.living_room_plug")
```

---

## 6. Registry Config Update (`registry_config.csv`)

New rows must be added to `registry_config.csv` to expose switch and fan points to VOLTTRON agents. No code changes are required — `parse_config()` reads these at startup.

| **Volttron Point Name** | **Entity ID** | **Entity Point** | **Writable** | **Type** | **Units** |
|-------------------------|---------------|------------------|--------------|----------|-----------|
| `LivingRoomSwitch_State` | `switch.living_room_plug` | state | True | boolean | None |
| `BedroomFan_State` | `fan.bedroom_fan` | state | True | boolean | None |
| `BedroomFan_Speed` | `fan.bedroom_fan` | percentage | True | int | None |

---

## 7. Backward Compatibility

All changes are purely additive. Existing device support is fully preserved:

- `light.*` — turn on/off and brightness: existing branch and helpers unchanged
- `input_boolean.*` — on/off: existing branch and `set_input_boolean()` unchanged
- `climate.*` — HVAC mode and temperature: existing branch and helpers unchanged
- `_scrape_all()` reads all existing device types correctly after the bug fix
- `parse_config()` and `get_point()` are unchanged

Deployments without switch or fan entries in `registry_config.csv` are completely unaffected.

---