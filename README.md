# Home Assistant Blueprints

A collection of Home Assistant automation blueprints developed to simplify and share reusable home automation functionality.

The repository currently contains a blueprint for the **Zooz ZEN32 Scene Controller**. The intention is to provide a home for additional blueprints as they are developed, tested, and documented.

GitHub is the authoritative location for the current versions of these blueprints.

## Available Blueprints

| Blueprint | Description |
|---|---|
| [Zooz ZEN32 Scene Button and LED Control](zooz_scene_button_led_automation.yaml) | Uses a ZEN32 scene button to control a selected light entity and synchronizes the button's LED with the light's state. |

---

## Zooz ZEN32 Scene Button and LED Control

### Overview

This blueprint is designed for the [Zooz ZEN32 Scene Controller](https://www.getzooz.com/zooz-zen32-scene-controller/).

It combines two functions in a single automation:

1. Pressing a selected ZEN32 scene button toggles a designated Home Assistant light entity.
2. The corresponding ZEN32 button LED reflects the current state of that light.

The LED synchronization works regardless of how the light is controlled:

- From the ZEN32 scene button.
- From the physical switch controlling the light.
- From another Home Assistant automation, script, or dashboard.

The LED is also synchronized with the light's current state when Home Assistant starts.

### LED Behavior

The blueprint uses the following LED indication:

| Controlled light | Button LED |
|---|---|
| ON | OFF |
| OFF | ON |

**Why inverted?**

The illuminated LEDs serve as locator lights, making the scene buttons easier to find in a dark room.

When the controlled light is ON, the room is illuminated and the button LED is turned OFF. When the light is OFF, the button LED illuminates, making the controller buttons easier to locate.

This behavior is intentional and is central to the design of the blueprint.

The blueprint uses the ZEN32 LED configuration parameters to control the indicator:

| Scene button | Central Scene identifier | LED configuration parameter |
|---|---|---|
| Button 1 | 001 | 2 |
| Button 2 | 002 | 3 |
| Button 3 | 003 | 4 |
| Button 4 | 004 | 5 |

The LED configuration values used are:

- `2` — Always OFF
- `3` — Always ON

### How It Works

The automation uses three triggers:

**1. Scene button press**

A Z-Wave JS Central Scene notification identifies the selected button. Home Assistant then toggles the designated light entity.

**2. Light state change**

The LED is updated when Home Assistant receives a state change from the controlled light entity.

This is important because the physical light switch may take time to process a command and report its new state. LED synchronization is therefore driven by the reported light state, not by an immediate state check following the toggle command.

**3. Home Assistant startup**

When Home Assistant starts, the automation reads the current light state and synchronizes the corresponding LED.

The scene-button operation and LED synchronization are handled as separate trigger paths. This avoids relying on arbitrary delays and ensures that LED updates follow the actual reported state of the controlled light.

### Installation

Import the blueprint into Home Assistant using the following GitHub URL:

[Import Zooz ZEN32 Scene Button and LED Control](https://github.com/tuxhobo/HA_blueprints/blob/main/zooz_scene_button_led_automation.yaml)

Alternatively, use Home Assistant:

1. Navigate to **Settings → Automations & Scenes → Blueprints**.
2. Select **Import Blueprint**.
3. Enter the GitHub URL above.
4. Complete the import.

### Configuration

Create an automation using the imported blueprint.

Configure the following inputs:

| Input | Description |
|---|---|
| Light Switch | The Home Assistant light entity to control and monitor. |
| Scene Controller | The Zooz ZEN32 device registered through Z-Wave JS. |
| Scene Button | Select the scene button identifier (001–004). |
| Trigger ID | A unique identifier for the scene-button trigger. |
| LED Configuration Parameter | The LED parameter corresponding to the selected button (2–5). |

Each scene button can have its own automation controlling a different light entity.

### Device Configuration

The blueprint controls the LED indication through Z-Wave configuration parameters. It does not automatically modify other ZEN32 device settings.

The ZEN32 has additional LED flash settings that control visual feedback when buttons are pressed or configuration settings are changed. These are device-level preferences and can be configured independently of this blueprint.

For additional information, see the [Zooz ZEN32 Advanced Settings documentation](https://www.support.getzooz.com/kb/article/608-zen32-scene-controller-advanced-settings/).

### Testing

The blueprint has been tested with:

- Home Assistant OS 18.3
- Home Assistant Core 2026.11.3
- Zooz ZEN32 firmware 10.50.2
- Z-Wave JS integration

---

## Development and Contributions

Blueprints in this repository are intended to be reusable and documented independently.

The development approach is:

- Keep blueprint configuration generic and independent of a particular home installation.
- Document required devices, integrations, inputs, and configuration.
- Test changes in a working Home Assistant installation before publishing them.
- Preserve existing blueprint input identifiers when making compatible updates.
- Maintain GitHub as the authoritative published version.

Additional blueprints may be added as home automation projects develop.

The repository is currently maintained for personal use, but the documentation and organization are intended to make the blueprints useful to other Home Assistant users as well.

## Related Resources

- [Original Home Assistant Community discussion](https://community.home-assistant.io/t/zen32-lighting-controller-managing-scene-button-led-state/646158)
- [Zooz ZEN32 product information](https://www.getzooz.com/zooz-zen32-scene-controller/)
- [Zooz ZEN32 Advanced Settings](https://www.support.getzooz.com/kb/article/608-zen32-scene-controller-advanced-settings/)
- [Home Assistant Blueprint documentation](https://www.home-assistant.io/docs/automation/using_blueprints/)
