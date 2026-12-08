Flnc 2 works with Python 3.12+ – It has only been tested on Ubuntu 22.04.6 LTS. 

Flnc2 is available on [Conda](https://anaconda.org/channels/bioconda/packages/flnc2/overview) – You may wish to create a virtual environment. Replace `mamba` with `conda` below if you prefer using that.

```shell
mamba create -n flnc2 -c bioconda flnc2
mamba activate flnc2
```

Check it was successfully installed
```shell
flnc2 --soundcheck
```
you will probably get a "gtf file not found" error, and this is fine.

Uninstall Flnc2 with
```shell
flnc2 --clean_cache
mamba uninstall flnc2
```

If you did not run `--clean_cache` prior to uninstallation, manually delete the folder `~/.cache/flnc2`. We cache GTF, genome, and external dependency files here to speed up subsequent runs.

# Interpreting the Output