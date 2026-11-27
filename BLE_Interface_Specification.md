# AudioDelay BLE Interface Specification

**Step 1.1 draft · November 26, 2026 · Pending approval**

The physical iPhone is the CoreBluetooth central. The Apple Silicon Mac mini uses `CBPeripheralManager` to expose a simulated DSP delay controller. The Raspberry Pi 4 will expose the same service, characteristics, and command behavior using Python and BlueZ. The iPhone will use the same BLE flow with either peripheral.

## Proposed GATT interface

The peripheral advertises one custom AudioDelay service UUID. The iPhone scans for that UUID. The advertised device name is optional display information. All UUIDs are pending approval.

| Item | GATT properties | Purpose |
| --- | --- | --- |
| AudioDelay service | Primary service | Groups the delay characteristics. |
| Current Delay | Read | Returns the last confirmed applied delay and its confirmation source. If the peripheral cannot establish the applied delay, the read reports an error. |
| Set Delay | Write with response | Submits a request ID and requested delay. The ATT response acknowledges acceptance for processing. |
| Delay Result | Indicate | Reports the outcome for the request ID, including the applied delay on success and an error status on failure. Includes the confirmation source so the iPhone can identify simulation feedback. |

## Command behavior

1. Connect, discover the service and characteristics, subscribe to Delay Result indications, and read Current Delay.
2. Submit one Set Delay request at a time. The peripheral rejects malformed requests and requests received while another is pending using an ATT error. An accepted request receives a Delay Result indication while the connection and subscription remain active. A rejected request receives its error through the write response.
3. Match the result to the outstanding request ID. A successful result requires a success status and an applied delay equal to the requested value. A failure never changes the last confirmed state to the requested value. If a partial write or failed readback makes the applied state uncertain, Current Delay reports an error until the peripheral re-establishes it.
4. If the result times out or the connection drops, treat the outcome as unknown. Re-establish the subscription after reconnecting and read Current Delay to recover the applied state. A read recovers the setting even when the original request outcome remains unknown. Avoid automatically resending the write.

### Confirmation semantics

- **Simulated:** The Mac reports success after its simulated controller applies the setting. A result or current-delay value from that controller carries a simulated source.
- **Hardware:** The Pi reports hardware success only after verifying the applied setting through the DSP. The verification mechanism and supported delay range depend on the final hardware configuration. Until verification is available, the peripheral cannot report hardware-confirmed success.

## Approval items

- Agree on the service and three characteristics, their properties, and the confirmation semantics above.
- Approve one fixed custom 128-bit service UUID and three fixed custom 128-bit characteristic UUIDs.
- Approve the wire format. A candidate is a compact, fixed-layout binary format with integer milliseconds, little-endian multi-byte fields, a protocol version, and an echoed request ID. Field widths, byte offsets, status and source codes, and example payloads remain open.
- Approve the delay bounds and resolution, result timeout, and access policy. Confirm the hardware-supported bounds when the DSP setup can be verified.

## Step 1.1 acceptance check

Review the cases below against the approved contract before starting the macOS peripheral. Once the encoding is approved, record byte-level examples for use by both implementations.

| Case | Expected behavior |
| --- | --- |
| Initial read | Reports the applied delay and confirmation source, or a read error if the value is unknown. |
| Valid request | Write is acknowledged, the matching result reports the applied delay and source, and a subsequent read agrees. |
| Malformed request | ATT write error. |
| Out-of-range request | Matching failure result after acceptance, with the previously confirmed delay preserved. |
| Simulated controller failure | Matching failure result with simulated source. |
| Disconnect before result | Outcome remains unknown. After reconnecting, the current-delay read recovers the applied setting or reports that it is unavailable. |

Advertising and discovery require a separate live test after the macOS peripheral exists.

## macOS simulator test values

These values let a BLE scanner exercise the Swift peripheral while the production UUIDs and encoding are pending approval. The simulator uses whole milliseconds from 0 through 500 and starts at 0 ms on each launch. Its characteristics require no pairing for this local test.

The service UUID is `093E1000-7AF3-49E4-AE82-D5BB3E6F1240`. Current Delay, Set Delay, and Delay Result use the same suffix with prefixes `093E1001`, `093E1002`, and `093E1003` respectively.

| Characteristic | Test payload in byte order |
| --- | --- |
| Current Delay | Version, source, applied delay low byte, applied delay high byte |
| Set Delay | Version, request ID, requested delay low byte, requested delay high byte |
| Delay Result | Version, request ID, status, source, current applied delay low byte, current applied delay high byte |

Version and simulated source are both `01`. Status codes are `00` for success, `01` for out of range, and `02` for simulated controller failure. On failure, the delay bytes report the preserved simulator state.

For the first live check, launch the simulator and confirm that it reports successful advertising. On the iPhone, use a BLE scanner to discover the peripheral and verify the service UUID. After discovery passes, subscribe to Delay Result and use these test vectors.

| Case | Hex input | Expected hex output |
| --- | --- | --- |
| Read after startup | Read Current Delay | `01 01 00 00` |
| Set 120 ms | Write `01 2A 78 00` | Result `01 2A 00 01 78 00`, then read `01 01 78 00` |
| Request 501 ms after setting 120 ms | Write `01 2B F5 01` | Result `01 2B 01 01 78 00` |
| Inject simulator failure after restart | Start with `--fail-writes`, then write `01 2A 78 00` | Result `01 2A 02 01 00 00` |

From the repository root, build and launch in a desktop Terminal session. If macOS prompts for Bluetooth access, allow access for the simulator.

```sh
app="/tmp/AudioDelayBLEPeripheral.app"
./MacBLEPeripheral/build.sh "$app"
open -n --stdout /tmp/audiodelay-ble.log --stderr /tmp/audiodelay-ble.err "$app"
```

For failure injection, stop the running simulator before launching again. Append `--args --fail-writes` to the `open` command.

### Live discovery result

On November 26, 2026, the AudioDelay BLE Test passed on the physical iPhone XS. The app scanned for the simulator service UUID, connected to the Mac mini, and discovered that GATT service. The next live check is to read Current Delay and verify the simulated source and initial delay after a fresh simulator launch.

### Live Current Delay result

On November 26, 2026, the iPhone XS read 0 ms from the Mac mini and displayed the simulated confirmation source. The Current Delay read passed. The next live check is a Set Delay write followed by a matching simulated result and a readback.

### Live Set Delay result

On November 26, 2026, the 120 ms test passed on the iPhone XS. The Mac mini acknowledged the BLE write, returned a matching request ID with a successful simulated confirmation for 120 ms, and reported 120 ms on the subsequent Current Delay read. The next live checks cover disconnection, reconnection, and error handling.

### Live rejection and reconnection result

On November 26, 2026, the iPhone XS sent a 501 ms request and validated the simulator's matching out-of-range result. It read the original 120 ms value, disconnected, rediscovered the same simulator, reconnected, and read 120 ms again. A disconnect before a pending result and a simulated controller failure still need separate live checks.

### Live simulated controller failure result

On November 26, 2026, the iPhone XS sent a valid 120 ms request while the Mac simulator was running with `--fail-writes`. The iPhone validated the matching simulated controller failure result and read back the unchanged 0 ms baseline.

### Live disconnect before result

On November 26, 2026, the iPhone XS sent a 120 ms request while the Mac simulator was running with `--delay-results`. The iPhone received the BLE write acknowledgment, disconnected before the result, rediscovered the same simulator, and read 120 ms with the simulated source after reconnecting. The iPhone recovered the applied setting without resending the write.

To repeat the test, launch the Mac simulator with `--args --delay-results` and tap **Test Disconnect Before Result** on the iPhone. The simulator defers delivery of the result for five seconds.
