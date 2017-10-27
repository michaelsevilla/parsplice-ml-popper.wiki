## Install
```bash
rm -rf /users/sevilla/parsplice-install
cd parsplice-support/parsplice
vim CMakeFiles.txt
```

Add `leveldb` to the end of each link command.

```bash
cd tools
./install_trinitite.sh
```

## Running jobs
```bash
cd /lustre/ttscratch1/sevilla/parsplice-support/parsplice/sample-input/nanoparticle-growth/slurm
mkdir -p $output/nano

```