# yaskawa-hardware-device-driver

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Documentation](https://img.shields.io/badge/Intrinsic%20developer%20community-Join%20us-blue.svg)](https://developer.intrinsic.ai)

`yaskawa-hardware-device-driver` provides an open-source Hardware Module (HWM)
driver for Yaskawa robots built for Intrinsic Core's Real-Time Control Framework
(**ICON**).

> **Status**: Initial repository setup. Driver implementation, build
> configuration, and usage documentation are under active development.

---

> [!NOTE]
> Developed and maintained by Intrinsic. Not an official product of Yaskawa.

## Overview

This repository hosts a standalone ICON hardware device driver that connects
Yaskawa robot controllers to ICON's real-time Hardware Abstraction Layer (HAL)
using Intrinsic Core's open-source shared-memory IPC and real-time primitives.

The driver runs locally in a standard Linux / ROS 2 environment alongside
open-source Intrinsic Core components and uses only open-source dependencies. It
does not require any cloud account, authentication, or external telemetry.

---

## Documentation and related repositories

* [**Intrinsic Developer Community**](https://developer.intrinsic.ai): Guides,
  tutorials, and API references.
* [**intrinsic-core**](https://github.com/intrinsic-ai/intrinsic-core): Open,
  local runtime, SDK, and real-time control framework for robotics.
* [**icon-shared-memory**](https://github.com/intrinsic-ai/icon-shared-memory):
  Shared-memory IPC layer and real-time utilities for ICON Hardware Modules.
* [**icon-hwm-controller**](https://github.com/intrinsic-ai/icon-hwm-controller):
  ICON Hardware Module controller bridge for `ros2_control`.
* [**malloc-guard**](https://github.com/intrinsic-ai/malloc-guard): Real-time
  C++ library for detecting dynamic heap allocations in real-time threads.

---

## Contributing and community

Contributions are welcome! Please review:

* [CONTRIBUTING.md](CONTRIBUTING.md): Details on signing off commits with the
  Developer Certificate of Origin (DCO), license headers, third-party dependency
  rules, and pull request workflows.
* [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Community standards and reporting
  guidelines.
* [SECURITY.md](SECURITY.md): Instructions for reporting security
  vulnerabilities privately.

---

## Security

To report a security vulnerability, please follow the instructions in
[SECURITY.md](SECURITY.md).

Eligibility for the
[Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security)
is determined by the
[Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules).

---

## License

This project is licensed under the [Apache 2.0 License](LICENSE).

---

> **Disclaimer**: This is not an officially supported Google product.

---

### Trademark notice

"Intrinsic" and "Intrinsic Core" are trademarks of Intrinsic Innovation LLC. See
[TRADEMARK.md](TRADEMARK.md) for usage guidelines.
