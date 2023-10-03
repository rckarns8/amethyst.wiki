
![amethyst_banner](https://github.com/rckarns8/amethyst/assets/42095420/5df153ef-6c1e-47c5-b4d1-a627c624e975)


# Amethyst Wiki

[Insert overview figure]

**To use Amethyst, set up of conda environments is required.**

This wiki describes in detail how to use Amethyst. Navigate using the sidebar on the right.

Amethyst is an metagenomic sequence processing workflow for Illumina sequence data. Amethyst manages commands, inputs, and outputs using the [Snakemake](https://snakemake.readthedocs.io/en/stable/) workflow management system.

## Why should I use Amethyst?

Amethyst has several features that enhance usability and interoperability:

**Portability**. Native support for Linux and macOS.

**Snakemake**. Managing the workflow with Snakemake provides several benefits:

**Configuration**. The config file contains all parameters in one file, so you can see what your workflow is doing and make changes for a subsequent run.
Directory structure is the same for every Amethyst run, so you always know where your outputs are.
On-demand commands mean that only the commands required for output files not yet generated are run, saving time and computation when re-running part of a workflow.

**Parameter optimization**. The configuration file and standard directory structure make it simple to test and compare different parameter sets to optimize your workflow. 


## How do I get started?
If this is your first time using Amethyst or Snakemake, you may want to browse through the [Wiki](https://github.com/aomlomics/amethyst/wiki) for a detailed walkthrough. Additional resources include a [Youtube tutorial](https://www.youtube.com/watch?v=eeJehUYVsHM) and accompanying [slide deck](https://docs.google.com/presentation/d/1M1K07FP3U3_xJcQlq6bcXXz0sisQwYII) If you want to get started right away, check out the [Quick Start Guide](https://github.com/rckarns8/amethyst/wiki/0.-Quick-Start-Guide) page.