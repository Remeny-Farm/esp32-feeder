# esp32-feeder

An open-source reward-treat feeder for backyard and small-farm chickens.

The design calls for a feeder that plays a short sound cue at random times, then scatters a small
amount of feed. The hens learn the cue and get something to look forward to:
movement and activity, not just a meal. The planned companion app lets patrons see each scatter and watch live. Remote
scatter commands use the MQTT protocol described below.

- ESP32-C3 controller, three hoppers with their own augers, one spinner.
- Outbound-only MQTT over mutual TLS; no open ports on the device.
- Welfare limits enforced in the firmware, for random and remote scatters alike.

> **Status:** prototype source. The [ESP32 firmware](firmware/README.md) includes
> the scheduler and safety gate. Its motor stub logs commands and reports the requested dose as dispensed in simulated scatter events. The
> [Einsy controller sketch](einsy/README.md), [auger CAD](hardware/README.md),
> [MQTT protocol](protocol/README.md) and [development broker](server/README.md)
> are in this repository. Hardware operation remains unverified. The companion
> app and backend API are planned. The [welfare limits](docs/welfare.md) still
> need approval before use with hens.
> Concept: [docs/idea.md](docs/idea.md). Architecture: [docs/architecture.md](docs/architecture.md).

## Goals

- Give the flock enrichment: a learned cue, anticipation and foraging.
- Run on its own. Nobody has to trigger each scatter by hand.
- Make each scatter visible to people who are not on the farm.
- Let authorized people trigger a scatter remotely, within safe limits.

## Non-goals

- The feeder is not the main feed source. The flock's normal feeding never
  depends on it.

## Origin

The idea comes from the Remény Farm hen-patronage project (Hungary), where
patrons adopt a real hen and follow her through an app.

## License

- Software (`firmware/`, `server/`, `protocol/`, scripts): [MIT](LICENSE).
- Hardware (`hardware/`: schematics, CAD, STL, BOM): [CERN-OHL-P-2.0](LICENSE-HARDWARE).
- Documentation (`docs/`): MIT.
