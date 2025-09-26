# Development Log

This page tracks the day-to-day progress of the **SecureEdgePlatform / SensorSimulator** project.  
Each entry documents what was done and what was learned.  

---

## 2025-09-26

### ✅ Achievements
- Refactored CMake project structure:
  - Introduced `sensor_impl` library to share code between executables and tests.
  - Moved `main()` out of `EdgeShell.cpp` into a new `src/main_shell.cpp` file.
- Fixed critical ownership issue:
  - Sensors are now stored once in `sensors_` (as `std::unique_ptr<ISensor>`).
  - Scheduler receives only a raw pointer (`ISensor*`) to avoid double ownership.
  - Resolved segmentation fault during real-time simulation (`run` command).
- Added template helper `getScheduledSensorAs<T>` in `SensorScheduler` for safe downcasting.
- Implemented case-insensitive handling for sensor IDs (`TEMP`, `PRES`, etc.).
- Wrote new Catch2 unit tests (`tests/test_cli.cpp`):
  - Adding TEMP sensor
  - Adding PRES sensor
  - Rejecting unsupported sensor types
  - Case-insensitive ID handling  
  → All tests are now passing ✅

### 🔍 Lessons Learned
- Importance of single ownership with `unique_ptr` and raw pointer handover.
- How splitting logic into libraries (`sensor_impl`) prevents duplicate `main()` issues in tests.
- Practical usage of `dynamic_cast` and templates for polymorphic access.

---

*(End of entry — new logs will be appended below with dates.)*