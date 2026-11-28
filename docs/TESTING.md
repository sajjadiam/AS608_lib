# Verification strategy

[CI workflow](../.github/workflows/c11-host-tests.yml) ·
[Test build](../tests/CMakeLists.txt) · [Remaining validation](../FEATURES.md#remaining-validation)

## Existing evidence

The stage-59 [host CI run](https://github.com/sajjadiam/AS608_lib/actions/runs/46120675380)
passed. 53 CTest executables per runtime configuration; nine compile-only
header targets per configuration. The README C example is additionally
syntax-checked by the workflow (not linked or executed).

| Scope | Coverage |
| --- | --- |
| Codec | Independent vectors, all 256 kinds, all 65536 lengths for each valid kind, all checksum trailers, streaming checksum |
| Transaction | Partial I/O, bounds, checksum, address, deadline, drain, invalid callback counts and metadata |
| Command | Dedicated tests for 46 APIs, wire expectations, state/result contracts |
| Integration | Multi-command, async and fault regressions |
| Header | Standalone C11/C++11 contracts and linkage of 46 public symbols |
| Static analyzer | GCC -fanalyzer on the three production translation units |

Wire fixtures calculate reference values independently of the production
codec. Shared mock UART and wire helpers are in tests/common; specialized
fault fixtures remain separate. Test file names in tests/unit and
tests/integration are checked against the registered CTest inventory.
The compile-only header fixtures are intentionally not CTest executables.

## Reproduce host validation

```sh
cmake -S . -B build/host -DAS608_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build/host --parallel 2
python3 tests/check_inventory.py build/host
ctest --test-dir build/host --parallel 2 --output-on-failure --no-tests=error
python3 tests/check_readme_example.py --compiler cc
```

Use a separate build directory per compiler/configuration. CI runs GCC
and Clang Debug/Release, Clang ASan+UBSan, and a separate GCC analyzer
build. Release tests keep assertions enabled; some fixtures perform calls
inside assertions. Sanitizers instrument core and tests, and link runtime
support into each executable. Two Release jobs also verify C-only archives.

See README for exact sanitizer/analyzer commands. JUnit and LastTest.log
artifacts aid diagnosis; failed jobs are not ignored. A passed host run
is evidence of the executed paths only, not proof of correctness for all
inputs, all targets or every firmware variant.

## Cortex-M3 cross build

The separate [ARM workflow](../.github/workflows/arm-cortex-m3.yml)
installs the ARM GNU C compiler, binutils and newlib on Ubuntu 24.04.
Its [reference toolchain](../cmake/toolchains/arm-cortex-m3-gcc.cmake)
targets Cortex-M3, Thumb, soft-float ABI and freestanding ISO C11.
MinSizeRel selects a size-oriented baseline; compile_commands.json
records the effective compiler flags. Compiler/package versions may
change with the runner; use the recorded toolchain version for comparisons.

Follow the README cross-build commands and run
`bash tools/check_arm_build.sh build/arm` from the repository root.
The check verifies all three archive members' ELF32 ARMv7-M/Thumb-2
attributes, independently syntax-checks five C header contracts for the
target ABI, and forces all archive objects into a link-check ELF using
only newlib and libgcc. Unresolved references in the final ELF fail the
check. The archive's undefined-symbol list may legitimately contain
inter-object and C-runtime references.

CI retains the archive, flags, toolchain version, ELF attributes,
symbol lists, linker map and link-check ELF. This ELF has no board
startup/vector table or board memory layout and must not be flashed.
No target execution, application-level memory fit, final firmware size
or hardware correctness is established. Flash, RAM and stack analysis
remain separate engineering tasks.

References: [GCC ARM options](https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html),
[CMake toolchains](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html),
[CMAKE_TRY_COMPILE_TARGET_TYPE](https://cmake.org/cmake/help/latest/variable/CMAKE_TRY_COMPILE_TARGET_TYPE.html).

## ARM memory reports

Run `python3 tools/report_arm_memory.py build/arm` after the reference
cross build. The separate compile-only probe uses Cortex-M3 reference ABI
flags and encodes sizeof, _Alignof and offsetof in symbol sizes; it is
never included in the production archive or link-check ELF.

The audit artifact includes memory-summary.json (per-member allocated
section totals and field layout/padding), raw objdump section headers,
nm symbol sizes, and size -A output. Flash section sum includes code,
read-only allocated data and initialized writable data; static RAM
section sum includes writable allocated data and zero-initialized data.
The reference build uses -Os, no LTO, and the standard compiler ABI.
Archive sums exclude C-runtime code, final link padding, dead-section
elimination, startup, port resources, application buffers and stack.
Function symbols report out-of-line compiled bodies, not inclusive
call-graph cost or cycle counts. Context costs are separate from global
static sections: one caller-owned context costs sizeof(as608_t), two
cost twice that size; configuration is embedded.

Use the measured JSON for the exact toolchain revision before proposing
layout or code optimizations. STM32F103C8 nominal capacity is 64 KiB
Flash and 20 KiB SRAM (ST product page); the final application link map
and measured stack are required to establish fit.

References: [GNU binutils](https://sourceware.org/binutils/docs/binutils.html),
[STM32F103C8](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html).

### Measured reference baseline

[ARM CI 46123757921](https://github.com/sajjadiam/AS608_lib/actions/runs/46123757921)
passed at commit b9fed6c using ARM GCC 13.2.1, Cortex-M3, Thumb, soft
float, freestanding C11, -Os and no LTO.

| Object | Code | Read-only data | Writable static RAM |
| --- | ---: | ---: | ---: |
| as608.c.obj | 5874 | 261 | 0 |
| as608_packet.c.obj | 214 | 0 | 0 |
| as608_transaction.c.obj | 892 | 0 | 0 |
| Total | 6980 | 261 | 0 |

Flash section sum: 7241 bytes. Context 712 bytes (alignment 4);
transaction 608 (alignment 4), config 28, port 20, result 2.
One/two contexts cost 712/1424 bytes respectively, excluding port,
application and stack. Direct padding is 7 bytes in the command
context and 8 in the embedded transaction. The reference ARM enum
ABI reports size 1 for state, status and packet kind; do not assume
these sizes for other toolchains or alter enum ABI independently.
as608_process has a 2780-byte compiled symbol, including any inlined
code. These results do not justify a layout or dispatcher rewrite
without further evidence.

## Stack usage and direct call graph

The reference GCC toolchain now emits -fstack-usage and
-fcallgraph-info=su sidecar files for each core object. Run:

```sh
python3 tools/report_arm_stack.py build/arm
```

The report preserves the original .su and .ci files, captures compiled
frame sizes and qualifiers, detects recursive known direct-call paths,
and sums frames along each public API's largest known direct path.
Tail calls are conservatively counted as normal calls. Unbounded
dynamic stack records fail the audit. Unknown callees, including
indirect port/stream callbacks and C-runtime functions, are reported
as boundaries, not assumed to cost zero in the total application
budget. The generated stack-summary.json retains all frames, edges,
public paths and unresolved callees.

The largest known path is not a proven maximum stack bound: GCC's
graph may omit backend-generated calls or other edges. The final
budget must include application caller frames, runtime functions,
callbacks, exception stacking, interrupt nesting and measured
target high-water usage. Optimization, compiler version and ABI
can change these numbers. No stack limit is imposed without an
application requirement. See [GCC developer options](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)
and [GCC instrumentation/options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html).

### Measured stack baseline

[ARM CI 46124254928](https://github.com/sajjadiam/AS608_lib/actions/runs/46124254928)
passed at commit 905bd9e. GCC 13.2.1, -Os, reported a static frame of
80 bytes for as608_process, 296 for poll_download_source and 32 for
as608_transaction_send. The largest known public direct path is
408 bytes through these three functions. The largest reported start
path is 136 bytes. Unresolved process-path callees include indirect
callbacks, memcpy and memset. This is not a complete worst-case bound.
The memory baseline remained unchanged in that build.

## C11 safety review

Stage 64 reviewed the three production translation units against C11
(N1570 §§6.2.4, 6.2.6.2, 6.3.2.3, 6.5.6, 6.5.7, 6.7.9 and 7.24).
The reviewed invariants are:

| Area | Reasoning / evidence |
| --- | --- |
| Packet lengths | L >= 2 before subtraction; codec max N=65533; transaction N<=256 before adding overhead or copying. |
| Big-endian shifts | uint32_t casts precede 24/16/8-bit shifts; 16-bit shift input is at most 255; packet-size code <=3 before shift. |
| Checksum | Unsigned accumulation/truncation preserves modulo 65536, including accumulator wrap. |
| Transport counts | Validate signed callback return and full-width count before converting to size_t; bound counters before subtraction and pointer arithmetic. |
| Stream arithmetic | Require offset < capacity and length <= capacity-offset before addition; source uses nonzero validated chunk size. |
| Search ranges | Widen uint16_t endpoints to uint32_t; exclusive upper bound 65536 is representable. |
| Index table | Limit capacity to 1024, page to aligned in-range base, bitmap offset to 0..255, bit shift to 0..7. |
| Time | Unsigned uint32_t subtraction handles natural wrap; scheduler must observe deadline before a full wrap. |
| ACK | Verify kind and nonempty permitted length before reading confirmation; full success shape before typed loads. |
| Pointer lifetime | Copy command payloads and descriptors as contracted; immutable/nonoverlapping caller storage and synchronous borrowed callback buffers required. |

Portability correction: initialize every command-layer borrowed object
and function pointer with semantic NULL assignments after bytewise
context clearing, and reuse the same helper at job admission. C11 does
not require all-bits-zero to represent null pointers. Transport
initialization overwrites its entire pointer-bearing configuration with
a saved valid descriptor before use. Fresh application objects should
use C initialization, not assume raw byte-zero is portable. This does
not establish secure erasure.

Added init/recovery pointer checks and synthetic near-SIZE_MAX final
image upload/download fragment regressions. These exercise arithmetic
at the host size_t boundary without allocating a huge image; they are
not actual multi-gigabyte sensor transfers.

The measured ARM ABI uses one-byte enums. Caller-side conversions can
truncate invalid wider integers before API entry; validate external
integers before conversion and compile all consumers with compatible ABI
options. Do not change enum width as a memory optimization. No C API
can establish actual validity, lifetime or extent of arbitrary non-null
caller pointers. Data races, incorrect callbacks and hardware ownership
violations remain outside core guarantees.

Reference: [WG14 N1570 C11 draft](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf).
This is a targeted review and regression extension, not a formal proof,
MISRA certification or exhaustive validation on all C implementations.

## Engineering audit still required

| Check | Acceptance evidence |
| --- | --- |
| Cortex-M3 cross build | Recorded compiler version, flags, ELF/archive and diagnostics |
| RAM | sizeof context/config plus actual queues and application buffers, linker map |
| Stack | Compiler stack-usage reports and call-chain analysis plus target high-water measurement; include interrupt nesting |
| Timing | Measured callback and process latency under representative worst-case load |
| UB and concurrency | Review integer ranges, alignment, lifetimes and ISR/DMA ownership; no unresolved high-risk defect |
| Fault containment | Inject invalid/late replies and hardware errors; quarantine until a verified fresh link |

A cross-compiled archive alone is not hardware validation. Static stack
reports alone are not worst-case stack guarantees. No numeric acceptance
budget has been supplied for RAM or latency; set it from the actual
application's memory map, scheduling and interrupt requirements.

## Hardware validation sequence

1. Identify board/firmware, supply/interface ratings, UART setup, toolchain
   and actual port implementation. Record baseline and recovery method.
2. Verify adapter queue ownership, partial I/O, fault latch and physical TC.
3. VfyPwd, ReadSysPara and non-destructive capture/search; compare sanitized
   decoded values with independently verified target observations.
4. On isolated test database, enroll, identify and verify index ordering,
   capacity and template lengths. Observe download post-END_DATA behavior
   before enabling any composite write. Verify template compatibility
   before authorized cross-device transfer.
5. Test simultaneous independent USART sessions under load, queue
   overflow, timeout, abort, late data and recovery.
6. Verify authorized configuration/notepad writes by readback and
   persistence tests. Leave experimental/variant-specific functions
   disabled until separately verified against matching vendor procedures.

Use a dedicated test database, not production biometric records.
Destructive maintenance is not required to establish ordinary driver
correctness. Do not claim BurnCode hardware support based on mocks.

## Hardware validation record — 2026-11-28 (stage 67)

Manual bench validation of the current cooperative core is paused by
the maintainer after stage 67.12. This record is based on operator-reported
Keil debugger observations, not an independently captured trace or an
automated hardware test. No biometric payload is retained.

### Test configuration

- Repository baseline at time of reporting:
  [0ccbdc6](https://github.com/sajjadiam/AS608_lib/commit/0ccbdc6810ebeb76fc19cb3ffcda27f7f932013a).
  Exact locally flashed source hash and application harness are not archived.
- STM32F103C8T6 Blue Pill, Keil µVision, local C application, -O1
  reported during bring-up; one AS608 module. Exact module firmware
  revision not recorded.
- USART1 PA9/PA10, 57600 baud, 8N2, APB2 72 MHz; USART2 configured
  but not exercised. LL/CMSIS interrupt-driven reference port with
  HAL initialization/timebase, RX/TX rings 512/128 bytes (511/127 usable).
- Whole-job timeout 2000 ms; application capture polling 50 ms.
  Sensor-reported capacity 300, security level 3, packet-size code 2
  (128-byte payload), baud multiplier 6.
- Initial database contained one template. A new test template was
  stored at PageID 0; final reported count 2. Existing record retained.
  No raw template, image, password or complete memory dump is recorded.

### Executed tests

PASS means the observed path met its acceptance condition in this
bench session; it does not establish exhaustive behavior. PARTIAL means
only some acceptance conditions were observed. A dash in the score
column is not an error. Scores are raw sensor values, not probabilities.

| Stage | Operation | Result | Evidence / scope |
| --- | --- | --- | --- |
| 67.1 | Init, process, get_result; VfyPwd, ReadSysPara, TemplateNum | PASS | Successful ACKs; count 1, capacity 300, packet-size code 2; port errors 0. |
| 67.2–3 | GetImage, GenChar (buffer 1) | PASS | 98 capture attempts including 97 NO_FINGER responses; eventual capture and feature extraction succeeded. |
| 67.4 | Search, negative path | PASS | ACK 0x09; match PageID/score sentinel unchanged; no port error. |
| 67.5 | Composite Find Free Slot | PASS | found=true, PageID 0 for observed database; no reservation. Full database and other capacities not target-tested. |
| 67.6 | ReadIndexTable, pages 0 and 1 | PASS | Page 0 byte 0 = 0x02, remaining bytes zero; page 1 all zero reported. Raw payload length 0x21; wire length 0x23; checksum 0x002C verified. |
| 67.7 | Finger removal, second capture, GenChar (buffer 2), Match | PASS | Removal ACK 0x02; second capture/GenChar ACK 0x00; Match score 0x0053 (83), ACK 0x00. |
| 67.8 | RegModel; recount | PASS | ACK 0x00; count before/after model creation 1. |
| 67.9 | StoreChar and metadata verification | PASS | Test harness reached TEST_COMPLETED after count increment and expected bitmap checks; byte 0 changed 0x02 to 0x03. PageID 0 maps to bit 0 on this module; other mappings not exhaustively verified. |
| 67.10 | Positive Search with a new acquisition | PASS | PageID 0, score 0x0105 (261), count 2, failed=0, port errors=0. |
| 67.10 | Persistence across actual sensor power removal | PARTIAL | Stored template found in a later run; complete sensor power removal/reapplication was requested but not explicitly confirmed by operator. |
| 67.11 | LoadChar (PageID 0, buffer 2), UpChar | PASS | TEST_COMPLETED, result_valid=1, capacity and committed length both 0x300 (768 bytes), port errors 0. Actual number of DATA packets was not measured. |
| 67.12 | DownChar (768 bytes, buffer 1), physical TX drain | PARTIAL | Host OK and readiness ACK 0x00; RX head=tail=0x01B8, TX head=tail=0x001F; port errors 0. No unread trailing bytes at observation. Exact post-completion dwell and byte-exact acceptance not confirmed. |

The observed 768-byte template length confirms this module's current
UpChar profile. The 512-byte template profile, alternative packet sizes
and cross-firmware transfer remain unverified on target. Standalone
DownChar evidence supports the implemented no-final-ACK profile for
this run only; it does not prove acceptance, absence of a later ACK,
or safety of composite writes on other firmware.

### Bring-up findings

- USART1 initially stalled because IRQ dispatch was incorrect. Routing
  the selected USART IRQ exclusively to the reference port handler,
  rather than also calling HAL UART dispatch, resolved the observed issue.
- A test-harness memset in the common job-admission branch overwrote
  the valid index bitmap with 0xA5 at every subsequent job. A data
  watchpoint located the write. Moving initialization into the relevant
  per-command branch fixed the issue. Store guard prevented writing
  when the evidence was inconsistent. No core correction was needed.
- An earlier apparent Load/UpChar success had zero output capacity and
  length. Independent Load/UpChar testing from known PageID 0, with a
  mandatory length check, subsequently passed. Zero-initialized status
  values alone are not proof that a command executed.

### Deferred hardware tests

These are deferred, not failed; host coverage remains separate. Resume
only when required by the application or release acceptance criteria.

| Priority / proposed stage | Remaining test | Acceptance evidence |
| --- | --- | --- |
| 67.13 | Byte-exact DownChar round-trip | Use a different known initial destination or establish fresh sensor state; re-upload buffer 1 and compare all 768 bytes with original, verify length, ACKs and RX/TX state. |
| 67.14 | Composite two-scan enrollment and range identification | Exercise as608_enroll_two_scan_start and as608_identify_range_start themselves; verify explicit free destination, count/bitmap, fresh identification and deadline behavior. |
| 67.15 | Delete test template | Authorized test slot only; verify ACK, count decrement, bitmap clear and negative search; preserve existing records. |
| 67.16 | Timeout, disconnect, abort and recovery | Observe failure/quarantine, reject new work until physical recovery, then confirm reset, authenticate and complete a known command. Include late ACK, UART errors and overflow as needed. |
| As needed | Explicit sensor power-cycle persistence | Remove sensor power, restore, authenticate and identify the known slot with fresh capture. |
| As needed | Composite read/write template | Test actual APIs independently; confirm download acceptance and trailing-ACK profile before any authorized flash write. |
| As needed | Alternative sizes and capacity cases | 512-byte templates, packet-size variants, full/empty database, other bitmap positions and pages. |
| As needed | Remaining command profiles | Sensor-managed Enroll/Identify, HighSpeedSearch, feature and image transfers, binary image, information/device descriptors, random code, configuration, password/address, notepad, port control and GPIO. |
| As needed | System-level verification | Independent simultaneous USART sessions, timing/latency, target stack high-water, sustained load, fault injection and production-port integration. |
| Restricted | Empty database and BurnCode | Only on an authorized isolated disposable database or module, with matching vendor procedure and recovery plan. BurnCode remains experimental and disabled unless explicitly authorized. |

### Public API hardware coverage (46 APIs)

All names below use the as608_ prefix. Host tests cover all 46 APIs
independently of the following bench status.

| Status | Count | API suffixes |
| --- | ---: | --- |
| PASS (observed path) | 16 | init, process, get_result, verify_password_start, read_parameters_start, get_template_count_start, read_index_table_start, capture_image_start, generate_character_start, match_buffers_start, create_model_start, search_start, store_template_start, load_template_start, upload_template_start, find_free_slot_start |
| PARTIAL | 1 | download_template_start |
| DEFERRED | 29 | abort, confirm_reset, read_information_page_start, read_template_start, write_template_start, delete_templates_start, empty_database_start, enroll_start, identify_start, high_speed_search_start, upload_feature_start, download_feature_start, upload_image_start, download_image_start, generate_binary_image_start, set_baud_rate_start, set_security_level_start, set_packet_size_start, control_other_port_start, read_device_info_start, set_password_start, get_random_code_start, set_device_address_start, write_notepad_start, read_notepad_start, write_user_gpio_start, burn_code_start, enroll_two_scan_start, identify_range_start |

Manual sequencing of primitive commands is not a test of the corresponding
composite API. Normal-path validation does not certify hardware fault
recovery, production timing, biometric accuracy or universal compatibility.
The current checkpoint is sufficient to pause bench work, not a
qualification of all 46 APIs.

## Evidence record template

For each target test record: source commit, module/firmware identification,
compiler and flags, board/UART configuration, port revision, test case,
preconditions, expected and observed result, timing/memory measurement
method, pass/fail, and sanitized trace or measurement reference. Record
unverified profiles as such. Do not store credentials or biometric payloads.
