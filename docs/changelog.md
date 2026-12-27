# Changelog

## v0.5.6-alpha

- mobject-core and mobject-graph are placeholders now, not fixed references. A project gets core v0.10.4 and graph v0.20.6 unless it chooses other versions. Core below v0.11.0 and graph below v0.21.0 work without rebuilding this library. `TcLibRequires` stops the build with C0032 when a project picks a version outside those ranges. No node changes
- available as a TcPkg package (`Mobject.TwinCAT.Lib.Graph.MathPack`)
- new constants `TcLibVersion` (MAJOR, MINOR, PATCH, NUMBER, TEXT) holding the library version
- libTest uses the newest installed mobject libraries, through placeholders, and has its first tests: 11, with at least one node from each part of the pack, run through the graph executor

## v0.5.5-alpha

- references mobject-core v0.10.3 (small collection values no longer need their own allocation, enum types share one name list) and mobject-graph v0.20.5 (links are read in place and dependencies built once, so building a graph from a request is about three times faster). No node changes.

## v0.5.4-alpha

- references mobject-core v0.10.2 (expired sessions are checked once a second, and collections no longer allocate change events no one listens to) and mobject-graph v0.20.4 (alarm, extension and node checks no longer allocate, so a status poll is much cheaper; GetStatus lists nodes in execution order). No node changes.

## v0.5.3-alpha

- references mobject-core v0.10.1 (chunked requests are stored under 'req:' + Request-Id, so a large request's follow-up no longer fails with RESPONSE_NOT_FOUND when its Request-Id equals a Response-Id) and mobject-graph v0.20.3. No node changes.

## v0.5.2-alpha

- references mobject-graph v0.20.2 (alarm severity). No node changes.

## v0.5.1-alpha

- references mobject-graph v0.20.1 (cycle times from the CPU counter). No node changes.

## v0.5.0-alpha

- added support for mobject-graph v0.20.0 (async nodes). No node changes.

## v0.4.0-alpha

- added support for mobject-graph v0.19.0 (graph function blocks)

## v0.3.0-alpha

- added support for mobject-graph v0.18.0
- updated to support mobject-core v0.10.0

## v0.2.0-alpha

- updated to TwinCAT 4026.22
- added support for mobject-graph v0.17.0
- updated to support mobject-core v0.9.0

## v0.1.0-alpha

- initial code
