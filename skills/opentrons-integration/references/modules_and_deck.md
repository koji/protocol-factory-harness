# Modules and Deck Guide

Module compatibility is both an API question and a physical hardware question.
Confirm the robot model, module generation, caddy or adapter, firmware, deck
location, and labware before authoring commands.

## Robot Compatibility

| Hardware | Flex | OT-2 | Protocol API load name |
| --- | --- | --- | --- |
| Absorbance Plate Reader | Yes | No | `absorbanceReaderV1` |
| Flex Stacker | Yes | No | `flexStackerModuleV1` |
| Heater-Shaker GEN1 | Yes | Yes | `heaterShakerModuleV1` |
| Magnetic Block GEN1 | Yes | No | `magneticBlockV1` |
| Magnetic Module GEN1/GEN2 | No | Yes | `magnetic module` / `magnetic module gen2` |
| Temperature Module GEN2 | Yes | Yes | `temperature module gen2` |
| Thermocycler GEN2 | Yes | Yes | `thermocyclerModuleV2` |
| Vacuum Module GEN1 | Yes | No | `vacuumModuleV1` |

Notes:

- Flex uses the passive Magnetic Block. The powered OT-2 Magnetic Module is not
  supported on Flex.
- Flex requires Thermocycler GEN2 for gripper-compatible operation.
- Older module generations may be supported only on OT-2. Match the load name
  to the exact hardware label.
- The HEPA/UV accessory is part of Flex operations but is not loaded and
  controlled as a Protocol API module.

See the current
[Flex module list](https://docs.opentrons.com/flex/modules/) and
[OT-2 module list](https://docs.opentrons.com/ot-2/modules/) before relying on
this snapshot.

## Deck Models

### Flex

- Working deck: A1–D3.
- Staging area: A4–D4; pipettes cannot reach it, but the Gripper can.
- Trash bins are loaded explicitly in supported column-1 or column-3 slots.
- The waste chute is loaded with `protocol.load_waste_chute()` and occupies D3.
- Powered module caddies and staging slots can conflict in the same row.
- Column-4 hardware can reserve or move through the corresponding column-3
  position.

```python
trash = protocol.load_trash_bin("A3")
chute = protocol.load_waste_chute()  # D3 only; do not load both into D3
```

Load only the fixtures physically installed for the run.

### OT-2

- User deck slots: 1–11.
- Fixed trash: slot 12.
- Do not call `load_trash_bin()` for the fixed trash.
- No Gripper or staging area.
- Labware moves are manual operator actions.

## Module Loading

```python
heater_shaker = protocol.load_module(
    module_name="heaterShakerModuleV1",
    location="D1",
)
```

Loading a powered module makes it a run requirement. The App will prevent the
run from starting unless the expected connected module is available.

Load labware through the module:

```python
hs_adapter = heater_shaker.load_adapter("opentrons_96_flat_bottom_adapter")
plate = hs_adapter.load_labware(
    "nest_96_wellplate_200ul_flat",
    label="Mixing Plate",
)
```

For a separate adapter:

```python
temperature_module = protocol.load_module(
    "temperature module gen2",
    "D3",
)
adapter = temperature_module.load_adapter(
    "opentrons_96_well_aluminum_block"
)
plate = adapter.load_labware(
    "opentrons_96_wellplate_200ul_pcr_full_skirt"
)
```

The API generally cannot prove that every unusual module, adapter, and labware
combination is physically valid. Check the official compatibility list.

## Temperature Module

```python
temperature_module.set_temperature(celsius=4)
# Pipetting or incubation commands...
temperature_module.deactivate()
```

`set_temperature()` blocks until the target is reached. In API 2.27+,
`start_set_temperature()` can run concurrently and returns a task. Wait for the
task before relying on the target temperature.

Operational checks:

- Use the correct aluminum block or adapter.
- Include condensation and cold-surface effects in the wet-lab method.
- Deactivate when the method no longer requires control.
- Do not assume the liquid itself instantly reaches the module temperature.

## Heater-Shaker

Typical sequence:

```python
heater_shaker.close_labware_latch()
heater_shaker.set_and_wait_for_temperature(37)
heater_shaker.set_and_wait_for_shake_speed(1000)
protocol.delay(minutes=5)
heater_shaker.deactivate_shaker()
heater_shaker.deactivate_heater()
```

Current context methods include `set_target_temperature()`,
`set_and_wait_for_temperature()`, `wait_for_temperature()`,
`set_and_wait_for_shake_speed()`, `deactivate_shaker()`, and
`deactivate_heater()`.

Always:

- Close the latch before shaking.
- Stop shaking before opening the latch or moving labware.
- Check maximum speed for the exact labware and fill volume.
- Account for clearance restrictions in neighboring slots.

API 2.27+ provides nonblocking shake and temperature operations for concurrent
work. Keep task handles and wait before a dependent step.

## Thermocycler

```python
thermocycler = protocol.load_module("thermocyclerModuleV2")
plate = thermocycler.load_labware(
    "opentrons_96_wellplate_200ul_pcr_full_skirt"
)

thermocycler.open_lid()
# Pipette into plate.
thermocycler.close_lid()
thermocycler.set_lid_temperature(temperature=105)
thermocycler.set_block_temperature(
    temperature=95,
    hold_time_seconds=180,
    block_max_volume=25,
)
thermocycler.execute_profile(
    steps=[
        {"temperature": 95, "hold_time_seconds": 15},
        {"temperature": 60, "hold_time_seconds": 30},
        {"temperature": 72, "hold_time_seconds": 30},
    ],
    repetitions=35,
    block_max_volume=25,
)
thermocycler.set_block_temperature(
    temperature=4,
    block_max_volume=25,
)
thermocycler.deactivate_lid()
```

API 2.28 adds an optional `ramp_rate` to block-temperature commands.

Checks:

- Correct plate and seal for the thermocycler.
- Before cycling, pause to confirm the compatible sealing setup. A reusable
  GEN2 automation seal attaches to the module lid, while a disposable Tough
  auto-sealing lid covers a compatible PCR plate. Never combine those two;
  follow the [lid-seal instructions](https://docs.opentrons.com/thermocycler/lid-seals/).
  Closing the heated lid does not itself establish correct seal installation.
- Lid closed before heating and cycling.
- `block_max_volume` matches the actual per-well reaction volume.
- Final hold behavior is intentional.
- Lid and block are deactivated or left active according to the method.
- No deck item conflicts with the thermocycler footprint.

## Magnetic Block, Flex

The Magnetic Block is passive. It has no engage or disengage methods.
Separation happens by moving compatible labware onto and off the block:

```python
magnetic_block = protocol.load_module("magneticBlockV1", "D1")

protocol.move_labware(
    labware=plate,
    new_location=magnetic_block,
    use_gripper=True,
)
protocol.delay(minutes=5)
protocol.move_labware(
    labware=plate,
    new_location="C1",
    use_gripper=True,
)
```

Confirm gripper compatibility and plate orientation. Avoid aspirating beads by
validating settle time, aspiration side, bottom clearance, and flow rate.

## Magnetic Module, OT-2

The powered Magnetic Module is OT-2-only:

```python
magnetic_module = protocol.load_module(
    "magnetic module gen2",
    "1",
)
plate = magnetic_module.load_labware(
    "nest_96_wellplate_2ml_deep"
)

magnetic_module.engage(height_from_base=6.5)
protocol.delay(minutes=5)
magnetic_module.disengage()
```

Engage height is labware- and assay-specific. Do not copy an arbitrary height
from another plate. The Magnetic Module is discontinued but remains supported
for existing OT-2 hardware.

## Absorbance Plate Reader, Flex API 2.21+

The reader is Flex-only and loads in A3–D3. Its caddy also uses the
corresponding column-4 location for lid travel.

Required workflow:

1. Load the module.
2. Close the lid with no plate inside.
3. Initialize the reader.
4. Open the lid.
5. Move a compatible plate onto the module with the Gripper.
6. Close the lid.
7. Read.

```python
reader = protocol.load_module(
    module_name="absorbanceReaderV1",
    location="D3",
)
plate = protocol.load_labware(
    "corning_96_wellplate_360ul_flat",
    "C2",
)

reader.close_lid()
reader.initialize(
    mode="multi",
    wavelengths=[450, 562, 600],
)
reader.open_lid()
protocol.move_labware(
    labware=plate,
    new_location=reader,
    use_gripper=True,
)
reader.close_lid()
data = reader.read(export_filename="plate_data")
```

Default hardware wavelengths are 450, 562, 600, and 650 nm.

`read()` returns:

```python
dict[int, dict[str, float]]
```

The first key is wavelength; the second is well name. In simulation every
measurement is zero, and no output file is written. Guard calculations that
would divide by a reading:

```python
if not protocol.is_simulating():
    normalized = data[450]["A1"] / data[450]["H12"]
```

Do not move the plate-reader lid manually.

## Flex Stacker, API 2.25+

Up to four Stackers attach to the right side of Flex. Each shuttle is addressed
as a column-4 location:

```python
stacker = protocol.load_module(
    module_name="flexStackerModuleV1",
    location="A4",
)
```

Configure one labware type per Stacker:

```python
stacker.set_stored_labware(
    load_name="opentrons_flex_96_tiprack_200ul",
    count=5,
    lid="opentrons_flex_tiprack_lid",
)
```

Retrieve and move:

```python
tip_rack = stacker.retrieve()
protocol.move_labware(
    labware=tip_rack,
    new_location="B2",
    use_gripper=True,
)
```

Return the same configured type to storage (with its required lid restored):

```python
protocol.move_labware(
    labware=tip_rack,
    new_location=stacker,
    use_gripper=True,
)
stacker.store()
```

`fill()` and `empty()` pause for manual loading or unloading.

Constraints:

- Configure stored labware before `retrieve()` or `store()`.
- Only one labware type per Stacker at a time.
- Flex tip racks need compatible lids to stack.
- Remove the tip-rack lid with a validated lid move before pipetting; restore
  it before storage. A retrieved lidded rack is not yet ready for tip pickup.
- The Stacker does not identify what an operator physically loaded.
- Reserve the corresponding row's shuttle path and check column-3 conflicts.
- Use capacity helper methods for the exact labware height.

## Flex Vacuum Module, API 2.31+

The Vacuum Module is a Flex-only automated filtration system (protein and
peptide cleanup, solid-phase extraction, nucleic acid extraction) with an
enclosed waste collection path. It loads as `vacuumModuleV1` in slot A3 only
and requires the single aluminum deck adapter spanning slots A3–A4.

- Slot A3: recessed area holding the vacuum base and its attached 6 mm hose.
- Slot A4: the raised "dock" that stages collars when not on the vacuum base.
- You cannot store or place well plates directly on the dock.
- Filter plates must sit on a collar, the vacuum base, or inside a deeper well
  plate; placing a filter plate directly in an empty slot raises
  `LabwareIsNotAllowedInLocationError`.

```python
vacuum = protocol.load_module(
    module_name="vacuumModuleV1",
    location="A3",
)
```

### Collars and spacers

Collars support filter plates during extraction and are Gripper-compatible.
Stage a collar on the dock (A4) with `load_adapter_to_dock()`, then load the
filter plate onto it:

| Collar height | Load name |
| --- | --- |
| 45 mm | `opentrons_vacuum_manifold_collar_short` |
| 74 mm | `opentrons_vacuum_manifold_collar_tall` |

```python
collar = vacuum.load_adapter_to_dock(
    "opentrons_vacuum_manifold_collar_short"
)
filter_plate = collar.load_labware(
    name="millipore_96_wellplate_500ul_ultracel_filter",
    label="Sample Filter Plate",
)
```

Spacers sit inside the vacuum base (A3) to raise the collection plate closer to
the filter plate. They can be stacked. Spacers are **not** Gripper-compatible;
place and remove them manually via `load_adapter()` on the vacuum base:

| Spacer height | Load name |
| --- | --- |
| 3.2 mm | `opentrons_vacuum_manifold_spacer_3.2mm` |
| 5.2 mm | `opentrons_vacuum_manifold_spacer_5.2mm` |
| 7.25 mm | `opentrons_vacuum_manifold_spacer_7.25mm` |
| 12.8 mm | `opentrons_vacuum_manifold_spacer_12.8mm` |

```python
spacer1 = vacuum.load_adapter("opentrons_vacuum_manifold_spacer_3.2mm")
spacer2 = spacer1.load_adapter("opentrons_vacuum_manifold_spacer_12.8mm")
collection_plate = spacer2.load_labware(
    name="opentrons_96_wellplate_200ul_pcr_full_skirt",
    label="Collection Wellplate",
)
```

### Moving labware

Collars and filter plates are compatible with the Flex Gripper.

- `protocol.move_labware()` can move collars and plates between the dock (A4),
  the vacuum base (A3), and other deck locations or modules.
- Moving a collar also moves any filter or well plate placed on top of it.
- Use `vacuum.move_to_dock(collar, use_gripper=True)` to return a collar stack
  from the vacuum base to the dock.
- Set `new_location=vacuum` for the vacuum base (A3), or `new_location=collar`
  to place a well plate onto a collar staged on the dock (A4).
- Never move labware on or off the module while the pump is running or the
  system is under vacuum. Stop the pump, open the vent, and wait for pressure
  to return to 0 mbar before Gripper moves.

### Controlling vacuum operations

Pressure is gauge pressure in mbar, from `0` (atmospheric) to `-800` (deepest
vacuum); more negative values mean deeper vacuum. Methods prefixed with
`start_` are concurrent and return a `Task`; pass tasks to
`protocol.wait_for_tasks([task])` before moving labware or any dependent step.

Closed-loop pressure control (`start_set_vacuum_pressure()`) monitors internal
sensors to reach and hold a target from 0 to -800 mbar. It also stops the pump
and raises an error if the carboy reaches capacity and the mechanical float
valve closes (detection may take up to 30 seconds).

```python
vacuum_task = vacuum.start_set_vacuum_pressure(
    gauge_pressure_mbar=-300,
    duration_s=30,
    vent_after=True,
    equalize_timeout_s=5,
)
# Independent pipetting or module work can run here.
protocol.wait_for_tasks([vacuum_task])
```

Open-loop power control (`start_set_vacuum_power()`) runs the pump at a fixed
duty cycle from 1 to 100% with no sensor feedback or motor adjustment. It keeps
running even after the carboy fills and the float valve closes, so empty the
carboy before the run and prefer pressure control; use power control only for
utility tasks such as quick liquid removal or line purging.

```python
power_task = vacuum.start_set_vacuum_power(
    percent_power=60,
    duration_s=20,
    vent_after=True,
    equalize_timeout_s=5,
)
protocol.wait_for_tasks([power_task])
```

Multi-step profiles use `start_execute_profile(steps=..., repetitions=...)`.
Each step requires `enable_pump` and either `gauge_pressure_mbar` or
`percent_power`; do not mix pressure and power in the same profile. Optional
step keys include `hold_time_seconds`, `hold_time_minutes`, `ramp_rate`, and
`timeout_seconds`.

```python
profile_task = vacuum.start_execute_profile(
    steps=[
        {"enable_pump": True, "gauge_pressure_mbar": -200, "hold_time_seconds": 15},
        {"enable_pump": True, "gauge_pressure_mbar": -500, "hold_time_seconds": 30},
    ],
    repetitions=1,
    vent_after=True,
    equalize_timeout_s=10,
)
protocol.wait_for_tasks([profile_task])
```

Utility controls:

- `stop_vacuum_pump()` stops the pump and cancels active pressure/power control.
  It does not release vacuum; call `open_vent()` separately.
- `open_vent(equalize_timeout_s=...)` opens the vent valve to return to
  atmospheric pressure. Passing a timeout waits for equalization; waiting is
  recommended before moving labware.
- `close_vent()` closes the vent so the system can hold vacuum.
- `min_gauge_pressure_mbar` (0) and `max_gauge_pressure_mbar` (-800) expose the
  supported pressure limits.

## Moving Labware and Lids

Flex automated move:

```python
protocol.move_labware(
    labware=plate,
    new_location="C2",
    use_gripper=True,
)
```

Manual move:

```python
protocol.move_labware(
    labware=plate,
    new_location="C2",
    use_gripper=False,
)
```

A manual move pauses for the operator. Make sure the message and run setup make
the source and destination unambiguous.

API 2.23+ supports lid stacks and `move_lid()`. Confirm lid and labware
compatibility, orientation, stack quantity, and disposal location.

## Concurrent Module Actions, API 2.27+

Concurrent methods can overlap long module actions with independent pipetting:

- Temperature: `start_set_temperature()`.
- Heater-Shaker: `set_target_temperature()` and `set_shake_speed()`.
- Thermocycler: `start_set_block_temperature()`,
  `start_set_lid_temperature()`, and `start_execute_profile()`.

Pattern:

1. Start the operation and keep the returned task.
2. Perform only physically independent commands.
3. Wait for the task before any step that assumes completion.

```python
heat_task = heater_shaker.set_target_temperature(celsius=37)
# Independent work can run here.
protocol.wait_for_tasks([heat_task])
incubation = protocol.create_timer(seconds=60)
protocol.wait_for_tasks([incubation])
heater_shaker.deactivate_heater()
```

Use `set_target_temperature()` for the Heater-Shaker; it does not have the
Temperature Module's `start_set_temperature()` method. Wait through the protocol
context with `wait_for_tasks([task])`, not an invented `task.wait()` method.

Do not create concurrency merely to shorten runtime. Check deck access,
vibration, thermal dependencies, and collision risk.

## Module State Checklist

- Correct robot and module generation.
- Correct load name and API level.
- Valid deck slot and no footprint conflict.
- Correct caddy, adapter, and labware.
- Latch or lid state is safe before motion.
- Temperature, speed, and timing are validated for the method.
- Every started concurrent task is awaited.
- Gripper moves use compatible labware and clear paths.
- Modules are deactivated or intentionally held at protocol end.
- App analysis and a physical dry run cover the exact configuration.
