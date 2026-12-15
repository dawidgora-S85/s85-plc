# Workshop setup and checks

The production application uses hardware inputs and outputs for the Workshop, Entryway, Hall, Bathroom, LivingRoom and Kitchen.
The LOCAL application provides simulation and TcUnit tests.

## Project split

- PROD uses `S85.PROD/S85.PROD.tsproj` and `S85.PROD/S85/S85_PROD.plcproj`.
- Its PLC application and instance are `S85_PROD` and `S85_PROD Instance`.
- PROD `MAIN` always reads hardware inputs, calls `FB_Home` and writes hardware outputs.
- PROD has no simulation, tests, TcUnit or compiler defines.
- LOCAL uses `S85.LOCAL/S85.LOCAL.tsproj` and `S85.LOCAL/S85.LOCAL/S85_LOCAL.plcproj`.
- Its PLC application is `S85_LOCAL`, with instance `S85_LOCAL Instance`.
- LOCAL contains simulation adapters and TcUnit tests. Both systems use shared Core logic from `S85.Core`.

## Scoped builds and tests

Follow the [TwinCAT XAE workflow](twincat-xae.md) for scoped clean rebuilds, configurations and required evidence.

- Run simulation and TcUnit tests only in LOCAL, never on the production CX.
- Do not add PROD compiler defines to switch hardware or simulation behavior.

## LOCAL runtime and tests

### Start the existing runtime

Start the existing UmRT instance manually after the Windows VM starts.
The verified launcher is `C:\ProgramData\Beckhoff\TwinCAT\3.1\Runtimes\UmRT_Default\Start.bat`.
From Command Prompt, run:

```bat
set "TWINCAT3DIR=C:\Program Files (x86)\Beckhoff\TwinCAT\3.1\"
cd /d "C:\ProgramData\Beckhoff\TwinCAT\3.1\Runtimes\UmRT_Default"
Start.bat
```

The existing batch starts `TcSystemServiceUm.exe` with `/min`; this minimizes its window but does not hide it.
Do not add a Windows service, scheduled task, wrapper or autostart entry.
Starting UmRT alone does not confirm that `S85_LOCAL` is loaded or running.
Check the application identity and state before further actions.
Do not assume a Boot Project restores the application after an UmRT or VM restart.
Application restore after restart and automatic UmRT startup are not verified.

### Confirm LOCAL context before online work

Every LOCAL online operation needs separate, explicit user authorization.
This includes Login, Download, Start, Stop, Logout and online symbol reads.
Before an authorized operation, confirm the native system project is `S85.LOCAL`.
Confirm the System Manager PLC node is `TIPC^S85_LOCAL` and the active PLC project is `S85_LOCAL`.
Confirm the selected target is `UmRT_Default`.
Confirm the target AMS Net ID is `199.4.42.250.1.1` and the PLC port is `851`.
Confirm the LOCAL project's platform is `TwinCAT OS (x64)` in System Manager.
Do not rely only on DTE selection or the solution-wide platform selector.
Stop if any value differs. Do not switch targets to make them match.

Starting UmRT, starting a PLC application and downloading an application are separate actions.
Do not download or activate the configuration at every startup.
First confirm that the expected `S85_LOCAL` application is loaded and check its PLC state.
If it is loaded and stopped, an authorized Start can run it without a new download.
If it is absent or outdated, download only after separate authorization and target checks.
If Login prompts for a download, stop unless that download is separately authorized.

### Simulation and TcUnit results

LOCAL `MAIN` reads simulation inputs and writes simulation outputs. The list below includes the existing Workshop, Entryway, Hall and Bathroom signals:

- `GVL_WorkshopSimulation.bButton`
- `GVL_EntrywaySimulation.bLowerButton`
- `GVL_EntrywaySimulation.bUpperButton`
- `GVL_HallSimulation.bUpperButton`
- `GVL_HallSimulation.bLowerButton`
- `GVL_BathroomSimulation.bCabinetButton`
- `GVL_WorkshopSimulation.bLightRelay`
- `GVL_EntrywaySimulation.bLightRelay`
- `GVL_EntrywaySimulation.bTemporaryLightRelay`
- `GVL_HallSimulation.bOuterSpotsRelay`
- `GVL_HallSimulation.bMiddleSpotRelay`
- `GVL_BathroomSimulation.bMainRelay`
- `GVL_BathroomSimulation.bMirrorRelay`

Kitchen and LivingRoom simulation signals are also defined in [`GVL_KitchenSimulation`](../S85.LOCAL/S85.LOCAL/Infrastructure/IO/Simulation/GVLs/GVL_KitchenSimulation.TcGVL), [`GVL_LivingRoomSimulation`](../S85.LOCAL/S85.LOCAL/Infrastructure/IO/Simulation/GVLs/GVL_LivingRoomSimulation.TcGVL), and [`GVL_BathroomSimulation`](../S85.LOCAL/S85.LOCAL/Infrastructure/IO/Simulation/GVLs/GVL_BathroomSimulation.TcGVL). The GVL declarations are the complete signal inventory; the list above is not exhaustive.

`PlcTask` calls `MAIN` and `PRG_Tests`; `PRG_Tests` calls `TcUnit.RUN()`.
The test suites are `fbButtonTests`, `fbLightTests`, `fbWorkshopTests`, `fbHomeTests`, `fbLightCatalogTests`, `fbLocalIntegrationTests`, `fbLightCommandTests`, `fbMqttLightProtocolTests`, `fbMqttConfigParserTests`, `fbMqttIntegrationQueueTests` and `fbMqttDiscoveryTests`.
Run them only in the authorized LOCAL PLC session.
Inspect the current source and runtime test inventory before checking suite names or counts. Source inventory is not an execution result.
See [MQTT light integration](mqtt-light.md) for broker configuration, topics and commissioning checks.

A Watch List is not required to check the results.
After separate authorization for LOCAL online reads, use the XAE PLC Symbol Browser or an approved ADS symbol reader.
Expand `PRG_Tests`, then each suite instance and its `Tests` array.
Inspect the current source and runtime inventory to determine the expected suites and counts.
Zero or missing tests are not a pass.
Read `NumberOfTests` and inspect indices `1` through that count.
Each active test must have `TestIsFinished=TRUE`, `TestIsFailed=FALSE` and `TestIsSkipped=FALSE`.
Each `AssertionMessage` must be empty; total failed and skipped counts must both be zero.
Do not treat an old Error List summary as a new test run.

### Stop and disconnect

PLC Stop halts the LOCAL PLC application but leaves the UmRT process running.
Logout ends the XAE online session. It does not issue PLC Stop or stop UmRT; a running application can continue.
Stopping UmRT stops its runtime process and every PLC application hosted by that instance.
These actions are different and each online action needs separate authorization.
Do not terminate `TcSystemServiceUm.exe` from Task Manager or assume closing XAE stops it.
No verified UmRT stop batch is documented here; use only an approved native stop control.

## Hardware mappings

See the [button mapping configuration report](button-mapping.md) for physical button pairs, provisional channel defaults and commissioning steps.

The project uses ED1809 input terminals and ED2809 output terminals under Device 1 (EtherCAT), Term 1 (EK1200).
The `DI` and `DO` labels follow the user-approved screenshot order, separately for inputs and outputs.
The field wiring has not been inspected, so confirm each terminal against the installed hardware before commissioning.

| Alias | Terminal | Channel | PLC variable | Function | Wiring reference |
|---|---|---:|---|---|---|
| DI01 | Term 8 (ED1809) | 1 | `GVL_EntrywayIO.bUpperButton` | Entryway upper button | W.0007 ZUG W.0003 1-3 GN |
| DI01 | Term 8 (ED1809) | 2 | `GVL_EntrywayIO.bLowerButton` | Entryway lower button | W.0008 ZUG W.0003 2-1 BU |
| DI01 | Term 8 (ED1809) | 3 | `GVL_HallIO.bUpperButton` | Hall upper button | W.0022 ZUG W.0005 1-3 GN |
| DI01 | Term 8 (ED1809) | 4 | `GVL_HallIO.bLowerButton` | Hall lower button | W.0023 ZUG W.0005 2-1 BU |
| DI01 | Term 8 (ED1809) | 5 | `GVL_BathroomIO.bCabinetButton` | Bathroom cabinet button | Cabinet B, P-01b |
| DI06 | Term 13 (ED1809) | 1 | `GVL_WorkshopIO.bButton` | Workshop button | W.0006 ZUG W.0001 1-3 GN |
| DO01 | Term 4 (ED2809) | 1 | `GVL_EntrywayIO.bLightRelay` | Entryway light relay | W.0009 WAGO #1 |
| DO01 | Term 4 (ED2809) | 2 | `GVL_HallIO.bOuterSpotsRelay` | Hall outer spots relay | W.0010 WAGO #2 |
| DO01 | Term 4 (ED2809) | 3 | `GVL_HallIO.bMiddleSpotRelay` | Hall middle spot relay | W.0011 WAGO #3 |
| DO01 | Term 4 (ED2809) | 4 | `GVL_BathroomIO.bMainRelay` | Bathroom main ceiling light relay | WAGO #4 |
| DO01 | Term 4 (ED2809) | 5 | `GVL_BathroomIO.bMirrorRelay` | Bathroom mirror pendant relay | WAGO #5 |
| DO06 | Term 21 (ED2809) | 1 | `GVL_WorkshopIO.bLightRelay` | Workshop light relay | W.0024 WAGO #40 |
| DO06 | Term 21 (ED2809) | 2 | `GVL_EntrywayIO.bTemporaryLightRelay` | Entryway temporary light relay | W.0025 WAGO #41 |

The following PROD rows preserve configured channel and legacy raw-symbol names. They do not confirm button functions, physical wiring or left/right sides. The provisional functional defaults are in the [button mapping configuration report](button-mapping.md): DI2-4 island, DI2-5 spots, DI2-6 dining, DI2-7 salon, DI1-9 dining and DI1-10 salon.

| Configured channel | Legacy raw PLC variable | Historical label, not confirmed |
|---|---|---|
| DI1-6 | `GVL_KitchenIO.bHallKitchenButton` | Spot group |
| DI2-4 | `GVL_KitchenIO.bUpperKitchenButton` | Kitchen group |
| DI2-6 | `GVL_KitchenIO.bLowerKitchenButton` | Kitchen group |
| DI1-9 | `GVL_LivingRoomIO.bMainButton` | LivingRoom main |
| DI1-10 | `GVL_LivingRoomIO.bDiningButton` | LivingRoom dining |
| DI2-1 | `GVL_LivingRoomIO.bTerraceChannel1` | Legacy raw channel |
| DI2-2 | `GVL_LivingRoomIO.bTerraceChannel2` | Legacy raw channel |
| DI1-11 | `GVL_BathroomIO.bMainButton` | Bathroom main |
| DI1-7 | `GVL_KitchenIO.bHallIslandButton` | Kitchen group |
| DI1-8 | `GVL_HallIO.bStairsButton` | Hall stairs |
| DI2-5 | `GVL_KitchenIO.bUpperIslandButton` | Kitchen group |
| DI2-7 | `GVL_KitchenIO.bLowerIslandButton` | Kitchen group |
| DI2-8 | `GVL_KitchenIO.bAdditionalKitchenButton` | Kitchen group |
| DO1-6 | `GVL_LivingRoomIO.bMainRelay` | LivingRoom main light relay |
| DO1-7 | `GVL_LivingRoomIO.bDiningLeftRelay` | LivingRoom dining left relay |
| DO1-8 | `GVL_LivingRoomIO.bDiningRightRelay` | LivingRoom dining right relay |
| DO1-9 | `GVL_KitchenIO.bIslandLeftRelay` | Kitchen island left relay |
| DO1-10 | `GVL_KitchenIO.bIslandRightRelay` | Kitchen island right relay |
| DO1-11 | `GVL_KitchenIO.bMiddleSpotRelay` | Kitchen middle spot relay |
| DO1-12 | `GVL_KitchenIO.bOuterSpotsRelay` | Kitchen outer spots relay |

These links use logical module channels only. Legacy raw symbol names preserve source compatibility; they do not confirm functions or physical sides. Physical wiring remains unverified; do not infer terminal pins or wiring from these source links. Blinds, grinder and keys are excluded from this mapping and no links are added for them. DI2-3 remains deferred. DI1-12 through DI1-16 and DI2-9 remain unassigned because their roles are unknown. Current source configuration includes 19 DI and 14 DO links, 33 links total.

GN and BU identify pair conductors at ZUG. They do not confirm installed wire colors.
Each output commands its WAGO relay, not a luminaire directly.
Output color references are informational: W.0026 #1 Entryway BN, W.0027 #2 outer spots BK, W.0028 #3 middle spot BN, and W.0029 #40 Workshop BN. W.0030 #41 temporary light has no recorded color.
The channel numbers identify module channels, not addresses.
Hardware links are stored in `S85.PROD/S85.PROD.tsproj`. Shared button-pair mapping is provided by Core.

## Before activation

- Confirm these channel assignments against the actual wiring.
- Confirm the intended XAR target before connecting or activating the configuration.
- Do not treat the target saved in the project as proof of controller identity.
- Verify button and relay polarities and the safe output state against the wiring and hardware documentation.
- The application expects a normally-low button that reads TRUE when pressed and an active-high relay command.
- If input polarity differs, invert the mapped input before passing it to the application.

## Button behavior

At startup, all relay commands are OFF.
The application ignores each button already reading TRUE until that button is released and pressed again.
The Entryway lower button and Hall lower button toggle the Entryway main light relay; simultaneous new presses cause one toggle.
Core passes the Hall lower input to `FB_Location_Entryway.bHallLowerButton`; the hardware and simulation GVL names remain unchanged.
The Entryway upper button toggles the temporary light relay.
The Hall upper button turns both spot relays OFF if either is ON. Otherwise, it turns both ON.
The Bathroom cabinet button toggles only the mirror light. The separate main button toggles only the main light. Neither button uses double-click behavior. Each ignores a held input at startup until it is released and pressed again.
Hall and Kitchen spot outputs have independent states. Each location's `main` represents its spot group, with state ON when either member is ON. LivingRoom `dining` represents both dining lights, with state ON when either member is ON. Kitchen `island` represents both island lights on the same basis.
See [MQTT light integration](mqtt-light.md) for group and individual commands.
The Workshop button toggles its own light relay.
Holding or releasing a button does not toggle a relay.

## Verification

Use the [TwinCAT XAE workflow](twincat-xae.md) for solution paths, scoped rebuilds and toolchain limits.
The behavior above describes source implementation, not a current build, test or deployment result.

Build PROD and LOCAL separately when a change affects both systems.
Run TcUnit only through the LOCAL test project and its isolated test runtime.
Do not treat unexecuted tests as a pass.
Record task-specific results in the PR, not in project documentation.

Check manually before deployment:

- Start with input FALSE and confirm output OFF.
- Set input TRUE and confirm output ON.
- Hold TRUE for several PLC cycles and confirm output stays ON.
- Release, then press again, and confirm output OFF.
- Restart with input TRUE and confirm output stays OFF until release and a new press.
