<!--
Copyright 2026 Intrinsic Innovation LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->
# How to contribute

We'd love to accept your patches and contributions to this project.

## Before you begin

### Developer Certificate of Origin (DCO)

Any contribution that you make to this repository will be under the Apache 2.0
License, as dictated by that [license](LICENSE):

> **5. Submission of Contributions.** Unless You explicitly state otherwise, any
> Contribution intentionally submitted for inclusion in the Work by You to the
> Licensor shall be under the terms and conditions of this License, without any
> additional terms or conditions. Notwithstanding the above, nothing herein
> shall supersede or modify the terms of any separate license agreement you may
> have executed with Licensor regarding such Contributions.

Contributors must sign-off each commit by adding a `Signed-off-by: ...` line
to commit messages to certify that they have the right to submit the code they
are contributing to the project according to the
[Developer Certificate of Origin (DCO)](https://developercertificate.org/).

#### Signing off your work

* We require that all contributors "sign-off" on their commits. This certifies
  that the contribution is your original work, or you have rights to submit it
  under the same license, or a compatible license.
  * Any contribution which contains commits that are not signed off will not be
    accepted.
* To sign off on a commit, pass the `--signoff` (or `-s`) option when
  committing your changes:

  ```bash
  git commit -s -m "Add cool feature."
  ```

  This appends a trailer to your commit message:

  ```text
  Signed-off-by: Your Name <your@email.com>
  ```

* Full text of the DCO (<https://developercertificate.org/>):

  ```text
  Developer Certificate of Origin
  Version 1.1

  Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

  Everyone is permitted to copy and distribute verbatim copies of this
  license document, but changing it is not allowed.


  Developer's Certificate of Origin 1.1

  By making a contribution to this project, I certify that:

  (a) The contribution was created in whole or in part by me and I
      have the right to submit it under the open source license
      indicated in the file; or

  (b) The contribution is based upon previous work that, to the best
      of my knowledge, is covered under an appropriate open source
      license and I have the right under that license to submit that
      work with modifications, whether created in whole or in part
      by me, under the same open source license (unless I am
      permitted to submit under a different license), as indicated
      in the file; or

  (c) The contribution was provided directly to me by some other
      person who certified (a), (b) or (c) and I have not modified
      it.

  (d) I understand and agree that this project and the contribution
      are public and that a record of the contribution (including all
      personal information I submit with it, including my sign-off) is
      maintained indefinitely and may be redistributed consistent with
      this project or the open source license(s) involved.
  ```

### Review our community guidelines

This project follows
[Google's Open Source Community Guidelines](https://opensource.google/conduct/)
and the [Intrinsic Core Community Code of Conduct](CODE_OF_CONDUCT.md).

## Contribution process

### Code reviews

All submissions, including submissions by project members, require review. We
use GitHub pull requests for this purpose. Consult
[GitHub Help](https://help.github.com/articles/about-pull-requests/) for more
information on using pull requests.

### Development guidelines

#### License headers

All newly authored source, build, script, and configuration files that support
comments must include the Apache 2.0 license header at the top of the file:

```cpp
// Copyright 2026 Intrinsic Innovation LLC
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
```

For `#`-comment files (Bazel, CMake, Python, YAML, shell scripts), keep the
header block contiguous with no blank lines inside the comment block:

```python
# Copyright 2026 Intrinsic Innovation LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
```

#### Third-party dependencies

* Declare external open-source dependencies via the build system or package
  manager (for example, Bazel `MODULE.bazel` / Bazel Central Registry, CMake, or
  `rosdep`) rather than checking third-party source code into this repository.
* Prefer permissive open-source licenses (Apache 2.0, MIT, or BSD 2-/3-clause).
  Do not introduce AGPL, GPL, or other copyleft or proprietary dependencies
  without prior written approval from the maintainers.
* If third-party source code must be vendored in this repository, place it under
  a top-level `third_party/<package>/` directory alongside its unmodified
  `LICENSE` file and provenance metadata.

#### AI-assisted contributions

* Do not list AI tools as commit authors or `Co-authored-by:` trailers.
* Transparent disclosures such as `Assisted-by:` or `Generated-by:` are
  permitted.

#### Repository hygiene

* Do not commit credentials, secrets, proprietary files, or internal-only URLs
  or hostnames.
* Follow inclusive language conventions in code, comments, and documentation.
