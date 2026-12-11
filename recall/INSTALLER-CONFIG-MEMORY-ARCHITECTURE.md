# Installer, Configuration, and Multi-Tier Memory Architecture

**Recorded:** 2026-12-11  
**Status:** Owner-approved architectural direction (installer & config architecture implemented in progress; full 5-layer context/knowledge engine staged next).

This record captures the owner's architectural specification for Romy's first-run installer experience, `/etc/romycore.conf` configuration hierarchy, portable systemd deployment, and multi-tier memory/context/knowledge design. It complements [KNOWLEDGE-LEARNING-THINK-ARCHITECTURE.md](KNOWLEDGE-LEARNING-THINK-ARCHITECTURE.md) and aligns with the in-tree specification in `romy/docs/installer-and-config-architecture.md`.

## Decisions

### 1. First-run application installer (`romy-manager` + `romy-provision`)
- Launching **Romy Manager** for the first time operates as a complete application installer, not merely a configuration form against a pre-installed service.
- Works offline before `romy.service` is installed or running, using an audited privileged helper (`romy-provision` via `pkexec`/`sudo`) only after explicit user authorization.
- Handles: filesystem layout selection, `romycore:romycore` system user/group creation and permissions, optional partition validation/mounting/persistence, volatile RAM working-memory tier setup, `/etc/romycore.conf` + `/etc/romycore.d/*.conf` generation, portable `romy.service` installation/startup, and full post-install verification before declaring completion.

### 2. Storage defaults & partition-only safety
- **System-wide single-SSD default:** `/var/lib/romycore` (works out-of-the-box on single-SSD machines).
- **User-scoped install default:** `/home/<USER>/.local/share/romycore`.
- **Supported topologies:**
  1. Single SSD
  2. Primary SSD + dedicated fast SSD (working data / models / warm context)
  3. Primary SSD + deep storage HDD (long-term retention / archive)
  4. Primary SSD + dedicated fast SSD + deep storage HDD
- **Partition-only rule:** Whenever dedicating an SSD or HDD, the installer **must require a specific partition** (e.g. `/dev/nvme0n1p1`, `/dev/sda3`) and **refuse whole-drive selection** (e.g. `/dev/nvme0n1`, `/dev/sda`) as well as OS/system partitions (`/`, `/boot`, `/boot/efi`, swap).
- Persistent mounts are managed via systemd `.mount` units under `/etc/systemd/system/` (by partition UUID) rather than directly rewriting `/etc/fstab`.

### 3. Linux `/etc` configuration hierarchy
- Uses standard human-readable Linux `.conf` syntax (`[section]` + `key = value`) so no JSON knowledge is required to read or edit host configuration.
- `/etc/romycore.conf` — universal default baseline configuration on every Romy installation.
- `/etc/romycore.d/*.conf` — modular configuration snippets loaded in strict lexical order (`00-*.conf` to `99-*.conf`) with explicit deterministic precedence.
- **Ownership:** Romy Manager creates, maintains, and validates configuration; Romy Core reads, merges, and applies it at runtime.

### 4. Portable `romy.service`
- No hardcoded machine-specific `/srv/*` paths and no requirement for per-machine systemd drop-ins.
- Uses `ProtectSystem=full` with `ReadWritePaths=/etc/romycore` and omits `ProtectHome=true`, so standard `romycore:romycore` Unix DAC permissions govern any user-selected storage root while OS system trees remain read-only.

### 5. Multi-tier memory, context engine & modality-preserving retention
- **Five layers:** Transient context → Volatile RAM Working Memory → Persistent Warm SSD Memory → Structured Knowledge Bases → Deep HDD Retention.
- **Volatile RAM working tier:** Hardware-aware, configurable size-capped `tmpfs` (e.g. ~4 GiB on high-RAM hosts), deliberately volatile to accelerate context retrieval/processing without SSD write amplification; durable source data always stays safely on SSD.
- **Coordinated dual model roles:** Active conversational context-enrichment role + background curation/normalization/relationship-extraction/promotion/pruning role operating coherently inside Romy's architecture.
- **Modality-aware retention:** Text is cleaned, normalized, and indexed for search/RAG; images/media preserve actual visual information (e.g. appropriately sized WebP representations for practical retrieval + retaining originals when needed) rather than discarding visual content in favor of text-only summaries.
