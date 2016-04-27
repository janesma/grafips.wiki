Before running fips, set up your paths to access the GL/fips that you installed at {exec_path}

```
export LD_LIBRARY_PATH={exec_path}/lib
export LIBGL_DRIVERS_PATH={exec_path}/lib/dri
```
Execute the target application with fips:
```
{exec_path}/bin/fips -p {port} glxgears
```

Run Grafips, providing the same port:
```
{grafips_src}/build/qqmlapp/grafips
```