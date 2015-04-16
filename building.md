I've been building on debian sid, although the cmake build system
should enable easy portability to other distributions.

My notes indicate the following dependencies were needed to compile.
Please let me know if this list needs to be improved:

 -  qtscript5-dev
 -  qtquick1-5-dev
 -  qtdeclarative5-dev
 -  qt5-default
 -  protobuf-compiler
 -  libprotobuf-dev
 -  libwaffle-dev

Other dependecies.  At the moment grafips relies on the Intel-only teamforge repository, but that
should change soon:
 - fips: build my publisher branch of fips at:
   https://github.com/janesma/fips.  It will publish metrics data over
   a socket for grafips display
 - kernel: build Robert Bragg's kernel which provides the counter data
   for Haswell (only).  Use wip/rib/oa-hsw-stable branch for 3.19 at
   https://git-amr-2.devtools.intel.com/gerrit/gitweb?p=otc_gen_graphics-drm-private.git
 - libdrm:  build wip/rib/oa branch at:
   https://git-amr-1.devtools.intel.com/gerrit/gitweb?p=otc_gen_graphics-libdrm.git   
 - Mesa: build wip/rib/oa-hsw-stable at 
   https://git-amr-1.devtools.intel.com/gerrit/gitweb?p=otc_gen_graphics-mesa.git

Boot with Robert's kernel, and set LIBGL_DRIVERS_PATH and
LD_LIBRARY_PATH before launching fips.

When you launch an app with fips, provide -p to specify the port for
the gui to connect to.  Running fips as root will allow display and
control of cpu scheduling policy.

Start the grafips gui (<build_dir>/qqmlapp/grafips) and provide the
host of the target system.  At the moment, grafips will only connect
to systems that are on the local network.

Grafips will connect to the fips instance and list the available
metrics.  Drag metrics onto a graph to view them.  Experiments are
shown in the lower left corner of grafips.
