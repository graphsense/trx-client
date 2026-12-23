# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [26.12.1] - 2026-12-23
### Changed
- rebuilt with the current Ubuntu security updates of the base image (glibc,
  shadow and others); same java-tron v4.8.3

## [26.12.0] - 2026-12-21
### Changed
- bump version v4.8.2.4 -> v4.8.3 (mandatory upgrade, block version 40)

## [26.10.2] - 2026-11-02
### Fixed
- log start and stop again: INFO on stdout from the lifecycle loggers (`app`,
  `service`, `TronApplicationContext`: node running, services up/down, clean
  close); everything else stays at WARN (all INFO was ~350 MB/day)

## [26.10.1] - 2026-10-22
### Changed
- bump version v4.8.2.3 -> v4.8.2.4 (mandatory upgrade)

## [26.10.0] - 2026-10-12
### Changed
- log only WARN and above to stdout (INFO was ~350 MB/day of docker logs)

## [26.09.1] - 2026-09-30
### Changed
- bump version v4.8.2.2 -> v4.8.2.3

## [26.09.0] - 2026-09-08
### Changed
- bump version v4.8.2.1 -> v4.8.2.2

## [26.08.0] - 2026-08-17
### Changed
- bump version v4.8.2 -> v4.8.2.1

## [26.07.0] - 2026-07-15
### Changed
- bump version v4.8.1.1 -> v4.8.2

## [26.06.0] - 2026-06-02
### Changed
- bump version v4.8.1 -> v4.8.1.1

## [26.02.0] - 2026-02-04
### Changed
- bump version v4.8.0.1 -> v4.8.1

## [26.01.1] - 2026-01-14
### Changed
- bump version v4.8.0 -> v4.8.0.1

## [26.01.0] - 2026-01-14
### Changed
- bump version v4.8.0 -> v4.8.0.1

## [25.04.0] - 2025-04-29
### Changed
- bump version v4.7.7 -> v4.8.0

## [25.01.0] - 2025-01-22
### Changed
- bump version v4.7.6 -> v4.7.7


## [24.11.0] - 2024-11-11
### Changed
- bump version v4.7.5 -> v4.7.6

## [24.06.0] - 2024-06-18
### Changed
- bump version v4.7.4 -> v4.7.5


## [24.01.4] - 2024-04-15
### Changed
- bump version v4.7.2 -> v4.7.3

## [24.01.3] - 2024-01-05
### Changed
- retired semantic versions, new versions are based on vYEAR.MONTH.VERSION
- fix ci bugs

## [24.01/1.3.0] - 2024-01-05
### Changed
- BREAKING: change mount paths to /home/dockeruser/output-directory -> /opt/graphsense/data, /home/dockeruser/main_net_config.conf -> /opt/graphsense/client.conf

## [23.09/1.2.2] - 2023-12-18
### Changed
- set vm.supportConstant = true in main_net_config.conf
- bump version v4.7.2 -> v4.7.3

## [23.09/1.2.1] - 2023-09-20
### Changed
- setup automatic docker file publish on github packages

## [23.09/1.2.0] - 2023-09-15
### Changed
- enable save internal tx option

## [23.06/1.1.0] - 2023-09-15
### Changed
- bump version 4.7.1.1 -> 4.7.2
- expose http api ports in docker compose (58090:8090, 58091:8091)

## [23.06/1.0.0] - 2023-06-12
### Changed
- first version