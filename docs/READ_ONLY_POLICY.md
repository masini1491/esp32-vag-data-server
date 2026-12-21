# Read-only Diagnostic Policy

本專案從 architecture 層級維持 read-only。未來僅可在確認必要性後使用讀取服務，例如 `0x10 DiagnosticSessionControl`（只限讀取所需 session transition）、`0x19 ReadDTCInformation`、`0x22 ReadDataByIdentifier`、`0x3E TesterPresent`。

明確排除：ECU Reset、Clear DTC、Security Access、WriteDataByIdentifier、InputOutputControl、RoutineControl / Basic Settings、Coding、Adaptation、Output Tests、Flashing / Download、actuator control。

## Enforcement requirements

- Future backend 必須有真正的 `ReadOnlyGuard`，不能只隱藏 UI。
- Web、BLE、API 不得提供 arbitrary raw UDS TX bypass。
- 任何 diagnostic TX path 必須在送出前經 guard，並以 allowlist 驗證 service 與 operation。
- Phase 3A 初始 `ReadOnlyGuard` outbound enforcement 只接受 semantic OBD Mode `0x01` 或 `0x09` single-PID request，並由 guard 內部建立兩位元組 payload；在 Phase 3A scope 中，其他 mode、multi-PID 或 malformed request 都 fail-closed，且不呼叫下層 transport TX。後續 Phase 3C 的專用 Mode `0x03` operation 見下。
- Phase 3A safety gate 本身不代表 OBD-II response parser、UDS、DTC service semantics、VAG routing 或 application-facing diagnostic TX 已實作；各後續 phase 的新增能力僅限其明列 contract。
- Phase 3B Generic OBD-II host service 只可經 `ReadOnlyGuard` 發出 Mode `0x01` single-PID request、supported-PID block request，或固定的 Mode `0x09` PID `0x02` VIN request。Phase 3B 本身不提供 DTC mode、arbitrary raw payload、UDS 或 application-facing diagnostic TX。此排除僅適用於 Phase 3B；Phase 3C 已另行實作專用的 Mode `0x03` 唯讀查詢。
- Phase 3C Generic OBD-II stored-DTC host slice 只可經專用 semantic `ReadOnlyGuard` operation 發出 Mode `0x03` request；service 只接受 matching `0x43` response，保留最多 16 筆 raw two-byte DTC records，並忽略 `0x0000` padding。它不解碼 DTC、不建立 vehicle semantics，也不開放其他 DTC modes、arbitrary raw TX 或 application-facing diagnostic TX。
- Phase 4A `ReadOnlyGuard` safety extension 只允許 semantic UDS `ReadDataByIdentifier (0x22)` single-DID request，並由 guard 內部建立 `22 DID_hi DID_lo`。此 extension 不包含 UDS response parser、NRC、session lifecycle、DTC、TesterPresent、VAG DID 或 scaling semantics。
- Phase 4B Generic UDS host service 只可經上述 guard 執行 one-request-at-a-time 的 `0x22` single-DID read，並處理 `0x62 DID <raw data>`、terminal `7F 22 NRC` 與 bounded `7F 22 78` response-pending。它不新增其他 UDS service、session／DTC／TesterPresent、VAG DID/scaling 或 application-facing diagnostic TX。
- Phase 4C 新增專用 semantic `0x19 reportDTCByStatusMask (0x02)` API；caller 只能提供一個 status mask byte，由 guard 建立 exactly `19 02 <mask>`。Service 只接受 matching `59 02` bounded raw DTC/status records 與 `7F 19 NRC`（含 bounded `0x78`）。其他 `0x19` subfunctions、`0x14`、session/security/write/control、品牌解碼與 application-facing diagnostic TX 仍未實作或不允許。
