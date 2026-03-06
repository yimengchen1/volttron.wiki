**Design Document: Generic Write-Access Extension**

HA Driver --- Sprint 2 Revised Design

*March 2026 \| Sprint 2: Design and Implementation*

# 1. Context

The Home Assistant (HA) driver in VOLTTRON currently supports read-only
data scraping and is limited to two specific hardcoded devices. This
prevents VOLTTRON from sending control commands (e.g., turning on a
switch, setting a temperature) back to Home Assistant.

Following instructor feedback, Sprint 2 adopts the if-elif branching
approach to extend write-access support to additional device types.

# 2. Scope

## In Scope

-   Implement and extend set_point functionality using if-elif branching
    in the HA Driver

-   Add support for new device types: switch, fan (in addition to
    existing light, input_boolean, climate)

-   Update registry_config.csv to map new writable points

-   Interface with the Home Assistant REST API to execute service calls

-   Write unit tests with mocked REST calls

## Out of Scope

-   Modifying the Home Assistant native UI

-   Implementing automatic device discovery

-   Overhauling the existing authentication token mechanism

-   Configuration-driven or class-inheritance architectures (deferred
    per instructor guidance)

# 3. Goals and Non-Goals

## Goals

-   Extend write-access to switch and fan device types via if-elif
    branching

-   Maintain backward compatibility with existing light, input_boolean,
    and climate support

-   Provide proper error logging when a write command fails

-   Keep implementation low-risk and consistent with existing code style

## Non-Goals

-   Supporting all possible HA device types (only priority types this
    sprint)

-   Complex automation logic within the driver itself

# 4. Architecture Overview

The write flow follows the existing driver architecture unchanged:

Client / Agent

\|

v

PlatformDriver (set_point RPC)

\|

v

HomeAssistant Interface (\_set_point)

\|

v

HomeAssistant REST API

# 5. Proposed Design

## if-elif Branching Approach

Per instructor recommendation, the \_set_point() method will be extended
by adding new elif branches for each newly supported device type. This
approach is consistent with the existing code structure and minimizes
refactoring risk.

**Updated \_set_point() structure:**

def \_set_point(self, point_name, value):

entity_id = register.entity_id

if \"light.\" in entity_id:

\# existing light control logic

elif \"input_boolean.\" in entity_id:

\# existing boolean control logic

elif \"climate.\" in entity_id:

\# existing thermostat control logic

elif \"switch.\" in entity_id: \# NEW

\# switch control: switch.turn_on / switch.turn_off

elif \"fan.\" in entity_id: \# NEW

\# fan control: fan.turn_on / fan.turn_off / fan.set_percentage

else:

raise ValueError(f\"Unsupported entity type: {entity_id}\")

## New Device Types

| **Device Type** | **HA Service (ON)** | **HA Service (OFF)** | **Notes** |
|-----------------|---------------------|----------------------|-----------|
| switch.\* | switch.turn_on | switch.turn_off | Boolean value (0/1 or True/False) |
| fan.\* | fan.turn_on | fan.turn_off | Supports fan.set_percentage for speed |

## Write Flow

1.  Resolve point name to register

2.  Verify the point is marked writable

3.  Validate and coerce value using declared type

4.  Match entity_id prefix via if-elif chain

5.  Issue REST call to /api/services/\<domain\>/\<service\>

6.  Return written value or raise descriptive error

# 6. Registry Config Updates

The registry_config.csv will be updated to include new writable points
for switch and fan entities. Example new rows:

switch.living_room_plug, state, True, boolean, None

fan.bedroom_fan, state, True, boolean, None

# 7. Error Handling

-   Writes to read-only points will be rejected with a clear error
    message

-   Type mismatches will raise ValueError before any HA call is made

-   Failed REST calls will log the HTTP status code and HA error message

-   Unsupported entity types will raise ValueError with entity_id in the
    message

# 8. Testing Plan

-   Unit tests for value validation (correct types, edge cases)

-   Mocked REST calls verifying correct service endpoint and payload per
    device type

-   Manual test with light and thermostat to confirm backward
    compatibility

-   Manual test with switch and fan entities in HA test environment

# 9. Backward Compatibility

All existing device support (light, input_boolean, climate) remains
unchanged. New elif branches are additive only. Existing read
functionality is not modified. Deployments without switch/fan entities
are unaffected.

# 10. Design Approach Rationale

Based on feedback, the configuration-driven approach from Sprint 1 has
been set aside in favor of the if-elif pattern. Below is an updated
comparison:

| **Aspect** | **if-elif (Selected)** | **Config-Driven (Sprint 1)** | **Class Inheritance** |
|------------|------------------------|------------------------------|-----------------------|
| Adding new devices | Add elif branch | Modify config file | Add new class |
| Refactoring risk | Low | Medium | High |
| Extensibility | Low–Medium | Good | Good |
| Implementation complexity | Low | Medium | High |
| Consistency with existing code | High | Medium | Low |

# 11. Sprint 2 Task Breakdown

| **Task** | **Description** | **Owner** | **Status** |
|----------|-----------------|-----------|------------|
| Update \_set_point() | Add elif for switch and fan | Dev Team | To Do |
| Update registry_config.csv | Add writable points for new devices | Dev Team | To Do |
| Unit tests  | Mock REST, verify service call | Dev Team | To Do |
| Update documentation | Reflect if-elif design decision | Dev Team | To Do |

# 12. Open Questions

1.  Fan speed: Should fan.set_percentage be triggered by a separate
    point, or handled within the same elif branch based on value range?

2.  Testing environment: Can we set up a local HA Docker instance for
    integration testing?

3.  Error retry: Should the driver retry failed REST calls, or fail
    immediately?
