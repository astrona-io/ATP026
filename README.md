<p align="center">
  <a href="https://astrona.io/courses/docker-fundamentals">
    <img src="https://astrona.io/courses/docker-fundamentals/banner.svg" alt="Docker Fundamentals: course domains on Astrona" width="100%">
  </a>
</p>

# ATP026 — Docker Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. Docker Fundamentals is a beginner course
from Astrona, not preparation for a certification exam, so the domains and
weights are Astrona's own and `examPreparation` is off.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Container Basics | 10 % | [ATS136](https://github.com/astrona-io/ATS136) | Alpha, every environment passes `astrona test` |
| STG002 | Images and Registries | 15 % | [ATS137](https://github.com/astrona-io/ATS137) | Alpha, `astrona test` CI run in progress on PR #1 |
| STG003 | Running Containers | 20 % | [ATS138](https://github.com/astrona-io/ATS138) | Alpha, every environment passes `astrona test` |
| STG004 | Keeping Data | 10 % | [ATS139](https://github.com/astrona-io/ATS139) | Alpha, every environment passes `astrona test` |
| STG005 | Building Images | 25 % | [ATS140](https://github.com/astrona-io/ATS140) | Alpha, `astrona test` CI run in progress on PR #1 |
| STG006 | Multi-Container Apps | 20 % | [ATS141](https://github.com/astrona-io/ATS141) | Alpha, `astrona test` CI run in progress on PR #1 |

Versions: Docker Engine 29.10.1 (docker-ce from the Docker apt repository),
containerd.io 2.4.2, Buildx 0.39.1 and Compose 5.8.1 on Ubuntu 24.04, with
the Distribution registry 3.1.2 as the local registry. The source for every
fact is the Docker documentation, <https://docs.docker.com/>.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course — one section per stage, one module per `modules:` entry
of the stage repository's `astrona.yaml`, with the readings, playgrounds and
labs each module lists. The course file is not added yet.
