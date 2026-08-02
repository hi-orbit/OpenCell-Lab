# Firmware

Embedded firmware for OpenCell-Lab controllers.

Suggested organization:

- `include/`: public headers and shared interfaces.
- `src/`: application code organized around the architecture layers.
- `lib/`: reusable firmware modules or vendored embedded libraries.
- `test/`: firmware unit tests and host-side validation.

Keep application behavior out of low-level drivers. Hardware access should flow
through explicit interfaces so subsystems can be replaced independently.
