# Imperial HPC (CX3) Reference

Reference skill for running jobs on Imperial College London's CX3 cluster.
Useful for anyone with CX3 access running bioinformatics pipelines.

---

## Connection

**SSH config** (`~/.ssh/config`):
```
Host imperial
  User <your-username>
  HostName login.cx3.hpc.imperial.ac.uk
  CheckHostIP no
  ForwardX11Trusted yes
  ForwardX11 yes
  ControlMaster auto
  ControlPath ~/.ssh/sockets/%r@%h-%p
  ControlPersist 8h
```

**Requirements:**
- Imperial VPN (Zscaler) must be connected for DNS resolution
- First connection opens a ControlMaster socket that persists for 8 hours
- Subsequent SSH/SCP commands reuse the socket (no re-auth)

**Ensure socket directory exists:**
```bash
mkdir -p ~/.ssh/sockets
```

---

## Scheduler: PBS Pro (NOT SLURM)

CX3 uses **PBS Pro 2024.1.1**. SLURM commands (`sbatch`, `srun`, `squeue`) do not exist.

### Key Commands

| Task | PBS Pro Command |
|------|----------------|
| Submit job | `qsub script.sh` |
| Check jobs | `qstat -u $USER` |
| Delete job | `qdel <job_id>` |
| Job details | `qstat -f <job_id>` |
| Server info | `qstat -B` |
| Queue info | `qstat -Q` |

### Resource Request Syntax

```bash
#PBS -N job_name
#PBS -l walltime=HH:MM:SS
#PBS -l select=1:ncpus=4:mem=16gb
#PBS -o /path/to/stdout
#PBS -e /path/to/stderr
```

**Key differences from SLURM:**
- `select=N:ncpus=X:mem=Ygb` instead of `--nodes`, `--cpus-per-task`, `--mem`
- `walltime` instead of `--time`
- `-N` is job name (not node count)
- Default queue is `v1_smal*` (auto-assigned, don't need to specify)

### Interactive Jobs

```bash
qsub -I -l walltime=01:00:00,select=1:ncpus=4:mem=16gb
```

---

## Module System: Lmod

**Version:** Lmod 8.7.55 at `/usr/share/lmod/lmod/`

### Critical: Non-Interactive Shell Init

The login-bi node does NOT have modules available by default in non-interactive shells. You MUST source Lmod manually:

```bash
source /usr/share/lmod/lmod/init/bash
export MODULEPATH=/rds/general/apps/modules/modulegroups:/rds/easybuild/noarch/apps/modules/all:/etc/modulefiles:/usr/share/modulefiles
```

### SSH Command Pattern

When running commands remotely via `ssh imperial 'command'`, always wrap with Lmod init:

```bash
ssh imperial 'source /usr/share/lmod/lmod/init/bash && module purge 2>/dev/null && module load tools/prod && export PATH="/opt/pbs/bin:$PATH" && YOUR_COMMAND_HERE'
```

### Module Groups

Load `tools/prod` first to make bioinformatics software visible:

```bash
module load tools/prod      # General tools — ALWAYS use this
# NOTE: tools/bioinf is BROKEN — do NOT use it. Load specific modules by name instead.
```

---

## Available Software (Verified)

| Module | Version | Notes |
|--------|---------|-------|
| Java | 17 | Required for Nextflow |
| Nextflow | 25.10.2 | Workflow manager |
| SAMtools | 1.21 | BAM/CRAM manipulation |
| BCFtools | 1.21 | VCF manipulation |
| BEDTools | 2.31 | Interval operations |

Apptainer/Singularity is system-installed (not a module).

---

## Storage

### RDS Structure

| Path | Type | Quota | Purpose |
|------|------|-------|---------|
| `/rds/general/user/<username>/home/` | Home | 1 TB | Permanent results, scripts |
| `/rds/general/user/<username>/ephemeral/` | Ephemeral | 11 TB personal (1 PB shared) | Work dirs, caches, temp data |
| `/rds/general/project/` | Project | Varies | Shared project data |

### Check Quota

```bash
quota -s    # Home quota
df -h /rds/general/user/$USER/ephemeral/   # Ephemeral space
```

### Recommended Layout

```
/rds/general/user/<username>/
  home/
    GenomeAnalysis/
      results/           # Pipeline output (permanent)
      pipeline_info/     # Nextflow reports
  ephemeral/
    singularity_cache/   # Container images
    nf-work/             # Nextflow work directory
    fastq/               # Raw sequencing data
    references/          # Reference genomes, annotations
```

---

## Container Runtime: Apptainer

**Version:** Apptainer 1.4.5-3.el8
**Binary:** `/usr/bin/singularity` (symlink, singularity CLI compatible)
**System-installed:** Available without loading any module.

### Environment Variables

```bash
export SINGULARITY_CACHEDIR=/rds/general/user/$USER/ephemeral/singularity_cache
export NXF_SINGULARITY_CACHEDIR=/rds/general/user/$USER/ephemeral/singularity_cache
export APPTAINER_CACHEDIR=/rds/general/user/$USER/ephemeral/singularity_cache
```

### RDS Bind Mount

RDS is not auto-mounted inside containers. Use:
```bash
singularity exec --bind /rds image.sif command
```

Nextflow config handles this with `runOptions = '--bind /rds'`.

---

## Nextflow on CX3

### Executor

Use `pbspro` (native Nextflow executor, no plugins needed):

```groovy
process {
    executor = 'pbspro'
}
```

### Config Pattern

```groovy
profiles {
    imperial {
        process {
            executor = 'pbspro'
            // ALWAYS use task.attempt scaling so retries get more resources
            cpus   = 4
            memory = { check_max( 16.GB * task.attempt, 'memory' ) }
            time   = { check_max( 12.h * task.attempt, 'time' ) }

            // 137=OOM kill, 140=SIGTERM, 247=PBS killed
            errorStrategy = { task.exitStatus in [104, 134, 137, 139, 140, 143, 247] ? 'retry' : 'finish' }
            maxRetries    = 2
        }

        singularity {
            enabled    = true
            autoMounts = true
            cacheDir   = "/rds/general/user/${System.getenv('USER')}/ephemeral/singularity_cache"
            runOptions = '--bind /rds'
        }

        docker { enabled = false }

        workDir = "/rds/general/user/${System.getenv('USER')}/ephemeral/nf-work"

        params {
            outdir = "/rds/general/user/${System.getenv('USER')}/home/GenomeAnalysis/results"
        }
    }
}
```

### Running a Pipeline

```bash
# Load modules first
module load Java/17 Nextflow/25.10.2

# Run with imperial profile
nextflow run nf-core/raredisease -r 2.6.0 \
    -profile singularity \
    -c nextflow.config \
    -profile imperial \
    -resume
```

### Work Directory

Always use ephemeral storage for the Nextflow work directory:
```bash
export NXF_WORK=/rds/general/user/$USER/ephemeral/nf-work
```

This avoids filling up the 1 TB home quota with intermediate files (work dirs can grow to 200-500 GB).

---

## SSH Command Patterns

### One-liner with modules

```bash
ssh imperial 'source /usr/share/lmod/lmod/init/bash && module purge 2>/dev/null && module load tools/prod SAMtools/1.21-GCC-13.3.0 && samtools --version'
```

### Pipe a script

```bash
ssh imperial 'bash -s' < script.sh
```

### Check job status

```bash
ssh imperial 'qstat -u $USER'
```

### File transfer

```bash
# Uses ControlMaster socket — no re-auth needed
scp local_file.txt imperial:/rds/general/user/$USER/home/path/
scp -r imperial:/rds/general/user/$USER/home/results/ ./local_results/
```

---

## Common Gotchas (PBS Job Scripts)

### NEVER use PBS $TMPDIR for temp files in piped commands

PBS sets `$TMPDIR` to `/var/tmp/pbs.JOBID.pbs-7` which gets cleaned up when the job ends. If your job uses pipes (e.g., `samtools collate | samtools fastq`), the cleanup races with pipe flush, producing truncated output. **Always use ephemeral storage for temp files:**

```bash
# BAD — output will be truncated
SCRATCH="${TMPDIR}"
samtools collate -u -O file.bam "${SCRATCH}/tmp" | samtools fastq ...

# GOOD — persistent storage survives job cleanup
SCRATCH="/rds/general/user/$USER/ephemeral/my_tmp"
mkdir -p "${SCRATCH}"
samtools collate -u -O file.bam "${SCRATCH}/tmp" | samtools fastq ...
```

### Always verify output integrity before downstream steps

After BAM→FASTQ extraction, genome downloads, or any large file operation, verify before launching pipelines:

```bash
# Verify FASTQ gzip integrity
gzip -t file.fastq.gz

# Check FASTQ line count is divisible by 4
zcat file.fastq.gz | wc -l

# Check for samtools errors in stderr
grep -i "error" job.err
```

### Concurrent Nextflow pipelines need separate working directories

Nextflow creates `.nextflow/cache` in CWD. Running multiple pipelines from the same directory causes lock contention.

---

## Common Gotchas (General)

1. **login-bi is lightweight** — Does NOT have the module system or PBS commands available by default in non-interactive SSH. Always source Lmod init explicitly.
2. **PBS Pro, not SLURM** — No `sbatch`, `srun`, `squeue`, `scancel`. Use `qsub`, `qstat`, `qdel`.
3. **qsub is NOT in PATH on login-bi** — Must `export PATH="/opt/pbs/bin:$PATH"` before running `qsub`, `qstat`, or any Nextflow pipeline.
4. **Module names must be EXACT** — Use `SAMtools/1.21-GCC-13.3.0` not `SAMtools/1.21`. Run `module -t avail <name>` to find exact strings.
5. **Always `module purge` first** — `.bashrc` loads old modules that conflict.
6. **`tools/bioinf` is BROKEN** — Use `tools/prod` + explicit module names instead.
7. **Compute nodes have NO internet** — All downloads must run on the login node.
8. **PBS buffers stdout/stderr** — Output files only appear after the job completes.
9. **Apptainer not Singularity** — Binary is Apptainer 1.4.5 but responds to `singularity` CLI.
10. **RDS not auto-mounted in containers** — Must use `--bind /rds`.
11. **Ephemeral is not backed up** — Data can be purged after ~30 days inactivity.
12. **VPN required** — SSH fails without Imperial VPN (Zscaler).
13. **MODULEPATH must be set** — Even after sourcing Lmod init.
14. **nohup doesn't preserve module environment** — Use wrapper scripts that source Lmod init.
15. **`cp -a` to project allocations preserves wrong group** — Fix with `chgrp -R <project-group>`.
16. **Nextflow `.nextflow/history.lock` after crash** — Fix: `rm -f .nextflow/history.lock`.
17. **BioContainer tags need hash suffixes** — e.g. `vcfanno:0.3.7--he881be0_0`.
18. **bgzip/tabix are in HTSlib, NOT SAMtools** — Must load `HTSlib/1.21-GCC-13.3.0` separately.
19. **pgsc_calc FORMAT_SCOREFILES memory scales non-linearly** — Use 250 PGS IDs/batch max.
