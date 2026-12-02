<div align="center">

# Alive21

**Workspace that groups every Alive21 repository**

![Repositories](https://img.shields.io/badge/repositories-2-blue)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)

</div>

---

## Overview

Alive21 is a health platform that guides patients through an online anamnesis and delivers a personalised 21-day protocol. This repository doesn't hold any code of its own: it pins each project as a Git submodule, so the whole platform can be cloned, browsed and kept in sync from a single place.

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [`b-alive21`](https://github.com/ggkooo/b-alive21) | Platform API: auth, anamnesis, protocol generation, payments and admin tooling | Laravel 13, PHP 8.3 |
| [`f-alive21`](https://github.com/ggkooo/f-alive21) | Landing page, patient area and admin panel | React 19, TypeScript, Vite, Tailwind CSS |

The prefix tells the role of each repository: `b-` backend, `f-` frontend.

## Project structure

```
alive21/
├── b-alive21/   # Platform API
└── f-alive21/   # Web application
```

## Getting started

Requires Git with SSH access to the repositories above.

```bash
git clone --recurse-submodules git@github.com:ggkooo/alive21.git
cd alive21
```

Already cloned without the submodules:

```bash
git submodule update --init
```

Each repository has its own README with its setup, environment variables and scripts.

## Updating the pinned versions

Each submodule is pinned to a specific commit. To move them all to the latest commit of their branch and record it here:

```bash
git submodule update --remote
git add b-alive21 f-alive21
git commit -m "chore: update the repositories"
```

## License

Private and proprietary.
