# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **GitHub Wiki** for an ESEO engineering school project ("Fondements SI"). It contains ~40 Markdown pages that serve as guided lab instructions for students learning systems infrastructure: VirtualBox VMs, networking (subnets, DHCP, firewall, IPAM), Docker Swarm with Traefik reverse proxy, SSH bastions, and HTTPS configuration.

The repository is **content only** — there is no source code, build system, or tests. All files are Markdown (`.md`) at the root level.

## Structure

- `Home.md` — project overview and grading instructions
- `_Sidebar.md` — navigation menu with all pages grouped by topic (HTML with `<details>` sections)
- `_Footer.md` — interactive Mermaid flowchart showing task dependencies and difficulty levels
- All other `.md` files — individual task/instruction pages, named with French titles using URL-encoded characters

## Key Conventions

- **Language**: All content is written in French.
- **File naming**: Kebab-case with French accented characters (e.g., `Créer-une-machine-virtuelle-pare‐feu.md`). Some names contain Unicode non-breaking hyphens (‐ U+2010) rather than regular hyphens.
- **Mermaid diagrams**: The footer contains a complex Mermaid flowchart with difficulty color coding (green=Facile, orange=Moyen, red=Difficile) and clickable nodes linking to wiki pages.
- **Sidebar navigation**: Uses raw HTML (`<details>/<summary>`) for collapsible sections, not standard Markdown.
- **Links**: Wiki-internal links use GitHub wiki URL encoding (e.g., `./Cr%C3%A9er-une-machine-virtuelle-sous-Debian-accessible-en-SSH`).

## Topic Groups (from sidebar)

1. **Sous-réseau** — subnet definition and assignment
2. **Docker Swarm et Traefik** — custom images, healthchecks, resource limits, HTTPS, reverse proxy, multi-node cluster
3. **Sous-réseau de management** — management network, SSH restrictions, Swarm network isolation
4. **IPAM** — IP address management tool, static IPs, DHCP disable
5. **Firewall** — firewall VM creation and traffic routing
6. **DHCP réseau de service** — DHCP server setup and configuration
7. **Bastion SSH** — SSH bastion definition, installation, management network integration

## Editing Guidelines

- When adding or modifying pages, ensure the `_Sidebar.md` navigation and `_Footer.md` Mermaid diagram stay in sync.
- Maintain the existing difficulty classification (Facile/Moyen/Difficile) and Mermaid CSS classes when adding nodes to the flowchart.
- New pages must use the same kebab-case French naming convention and be properly linked with URL-encoded paths.