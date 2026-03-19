# Imperial HPC Skill Triggers

Auto-loaded rules for detecting when to use the Imperial HPC reference skill.

---

## Skill Location

Main skill file: `~/.claude/skills/imperial-hpc/SKILL.md`

---

## Auto-Detection Patterns

### Pattern 1: HPC / CX3 Mentions

**Trigger phrases:**
- "CX3" / "cx3"
- "Imperial HPC"
- "login-bi"
- "PBS job" / "qsub" / "qstat"
- "run on the cluster"
- "submit a job"
- "HPC queue"

**Behaviour:**
- Load SKILL.md for reference
- Apply PBS Pro patterns (not SLURM)

### Pattern 2: Nextflow on HPC

**Trigger phrases:**
- "run nextflow on imperial"
- "nf-core on CX3"
- "nextflow PBS"
- "pipeline on cluster"
- "pgsc_calc" / "pgscatalog"

**Behaviour:**
- Load SKILL.md Nextflow section
- Use pbspro executor config
- Set singularity cache to ephemeral

### Pattern 3: SSH to Imperial

**Trigger phrases:**
- "ssh imperial"
- "connect to CX3"
- "run command on imperial"
- "copy files to imperial"

**Behaviour:**
- Use ControlMaster SSH pattern from SKILL.md
- Always source Lmod init for non-interactive commands

### Pattern 4: Module Issues

**Trigger phrases:**
- "module not found"
- "module avail"
- "can't find SAMtools"
- "tools/bioinf"

**Behaviour:**
- Reference gotcha list in SKILL.md
- Suggest `tools/prod` instead of `tools/bioinf`
- Use exact module names

---

## When NOT to Trigger

- General HPC discussion not about Imperial
- SLURM-based clusters (this skill is PBS Pro only)
- Cloud computing (AWS, GCP, Azure)

---

*Auto-loaded rules for Imperial HPC skill*
