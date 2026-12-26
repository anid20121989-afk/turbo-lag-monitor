# Turbo 27.1.1 compatibility

One Java 21 plugin jar for Paper. The table covers published Paper releases
in the requested range, excluding previews and release candidates. Paper's
[version list](https://fill.papermc.io/v3/projects/paper) skips 1.21.2 and
starts the 26.1 series with 26.1.1. See [Java requirements](https://docs.papermc.io/paper/getting-started/)
and the [26.4 configuration changes](https://papermc.io/news/26-4/).

| Paper | API artifact checked | Java for server | API references |
| --- | --- | --- | --- |
| 1.21 | 1.21-R0.1-20240810.100446-132 | 21 | Pass |
| 1.21.1 | 1.21.1-R0.1-20250328.161643-128 | 21 | Pass |
| 1.21.3 | 1.21.3-R0.1-20250328.155925-87 | 21 | Pass |
| 1.21.4 | 1.21.4-R0.1-20250925.065901-231 | 21 | Pass |
| 1.21.5 | 1.21.5-R0.1-20250925.065803-26 | 21 | Pass |
| 1.21.6 | 1.21.6-R0.1-20250630.094942-50 | 21 | Pass |
| 1.21.7 | 1.21.7-R0.1-20250716.201120-28 | 21 | Pass |
| 1.21.8 | 1.21.8-R0.1-20250906.215025-55 | 21 | Pass |
| 1.21.9 | 1.21.9-R0.1-20251007.115206-20 | 21 | Pass |
| 1.21.10 | 1.21.10-R0.1-20260104.211118-51 | 21 | Pass |
| 1.21.11 | 1.21.11-R0.1-20261212.192922-92 | 21 | Pass |
| 26.1.1 | 26.1.1.build.29-alpha | 25 | Pass |
| 26.1.2 | 26.1.2.build.74-stable | 25 | Pass |
| 26.2 | 26.2.build.135-stable | 25 | Pass |
| 26.3 | 26.3.build.278-stable | 25 | Pass |
| 26.4 | 26.4.build.71-alpha | 25 | Pass |
| 26.4.1 | 26.4.1.build.90-beta | 25 | Pass |

## What was checked

- The release jar was compiled with JDK 21 against the Paper 1.21 API.
- A static check resolved 144 direct Paper and Adventure member references
  across all 17 API sets, including inherited methods. It also checked
  the referenced class and interface types.
- The 21 automated tests passed on both Java 21 and Java 25. The packaged
  plugin lifecycle was simulated with MockBukkit and the 1.21.8 test API.
- These checks do not cover live server gameplay, actual host restarts,
  or third-party plugin behavior on every version. The 26.4 builds checked
  were alpha and beta. Use a separate test server before moving a live world.
- The version range refers to Paper servers. Turbo does not provide Minecraft
  client protocol translation or Folia scheduling.
