Welcome to the lane_cluster_common_issues wiki!

This is a collection of common issues and solutions/workarounds.

For documentation, see https://gitlab.com/mguler/lane_cluster.

# Using a local browser to access Jupyter notebook
## Procedure
1. Run Jupyter Notebook on a compute-node (`compute-x-xx`). For this example, we do `jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser`
2. Open a terminal (or equivalence) on your local computer and run `ssh -L 8889:compute-x-xx:8888 username@lanec1.compbio.cs.cmu.edu`
3. Access `localhost:8889` with a browser on your local computer.

## Details
- `jupyter notebook`
  - `--ip=0.0.0.0`: Disable a safety measure in Jupyter preventing you from access it from another IP.
  - `--port=8888`: The (remote) port to be used.
  - `--no-browser`: Prevent Jupyter from opening a browser window through X11, which is usually very slow.
- `ssh`
  - `-L`: local forwarding
  - `8889` (1st number): the port on your computer to be used
  - `compute-x-xx`: the compute node Jupyter runs on
  - `8888` (2nd number): the port to be forwarded (the port specified for Jupyter)
  - `username`: your username
  - `lanec1.compbio.cs.cmu.edu`: head node

# Update GCC/G++
## Procedure
`conda install gcc_linux-64 gxx_linux-64`

## Details
- Installing gxx clears the problem related to "cc1plus" if you encounter one.
- If something fails to use the installed gcc, try `ln x86_64-conda_cos7-linux-gnu-gcc gcc`. 