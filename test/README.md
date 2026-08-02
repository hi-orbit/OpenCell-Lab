# Test

System-level validation that spans firmware, hardware, desktop software, and
communications.

Suggested organization:

- `firmware/`: firmware-level validation and fixtures.
- `hardware/`: electrical, thermal, calibration, and safety checks.
- `integration/`: end-to-end workflows across device and desktop software.
- `protocol/`: packet compatibility, CRC, and command behavior tests.
- `fixtures/`: shared sample data, captures, and expected outputs.
- `artifacts/`: local generated test output, ignored by Git.
