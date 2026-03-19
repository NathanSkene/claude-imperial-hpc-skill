# Claude Imperial HPC Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) reference skill for running jobs on Imperial College London's CX3 high-performance computing cluster.

Built for the [OpenClaw Hackathon](https://github.com/anthropics/claude-code) — contributions welcome!

## What it does

Provides Claude Code with comprehensive knowledge of CX3's PBS Pro scheduler, module system, storage layout, and container runtime. Instead of you remembering the 19 gotchas that trip up every new CX3 user, Claude knows them all.

**Covers:**
- PBS Pro job submission (NOT SLURM — CX3's most common mistake)
- Lmod module system (including the non-interactive shell trap)
- Nextflow on PBS Pro with Singularity/Apptainer
- RDS storage layout and quota management
- SSH ControlMaster configuration
- 19 documented gotchas from real-world usage

## Quick Start

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/NathanSkene/claude-imperial-hpc-skill.git ~/.claude/skills/imperial-hpc

# Optionally copy trigger rules for auto-detection
cp ~/.claude/skills/imperial-hpc/imperial-hpc-triggers.md ~/.claude/rules/
```

Then ask Claude Code anything about CX3:

```
"How do I submit a job on CX3?"
"Run this Nextflow pipeline on Imperial HPC"
"Why is my PBS job failing with exit code 137?"
```

## Who is this for?

Anyone with access to Imperial College London's CX3 cluster who uses Claude Code. Particularly useful for:

- Running bioinformatics pipelines (nf-core, Nextflow)
- Managing PBS Pro jobs
- Debugging container and module issues
- SSH remote command execution patterns

## File Structure

```
claude-imperial-hpc-skill/
├── README.md                    # This file
├── SKILL.md                     # Claude Code skill definition (the knowledge base)
└── imperial-hpc-triggers.md     # Auto-detection rules (copy to ~/.claude/rules/)
```

## Key Gotchas Covered

The skill documents 19 gotchas that regularly catch CX3 users:

1. **PBS $TMPDIR race condition** — Piped commands produce truncated output
2. **login-bi has no modules** — Non-interactive SSH needs manual Lmod init
3. **PBS Pro, not SLURM** — No `sbatch`, `srun`, `squeue`
4. **qsub not in PATH** — Must export `/opt/pbs/bin`
5. **Module names must be exact** — `SAMtools/1.21-GCC-13.3.0` not `SAMtools/1.21`
6. **tools/bioinf is broken** — Use `tools/prod` instead
7. **Compute nodes have no internet** — Downloads must run on login node
8. ... and 12 more

## Related

- [claude-genome-skill](https://github.com/NathanSkene/claude-genome-skill) — Query your personal genome from Claude Code (companion skill)

## License

MIT
