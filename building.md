I've been building on debian sid, although the cmake build system should enable easy portability to other distributions.

My notes indicate the following dependencies were needed to compile.  Please let me know if this list needs to be improved:

*  qtscript5-dev
*  qtquick1-5-dev
*  qtdeclarative5-dev
*  qt5-default
*  protobuf-compiler
*  libprotobuf-dev
*  libwaffle-dev

To build fips with the grafips publishers, use my branch: https://github.com/janesma/fips (publisher branch).  When you instrument an app with fips, it will listen on port 53136 for the gui to connect.  Running fips as root will allow display and control of cpu scheduling policy.

Start the grafips gui and provide the host of the target system.  It will connect and list the available metrics.  Drag metrics onto a graph to view them.  Click on the metric name in the graph legend to drop the metric.

To see any GPU hardware metrics, you need to run Robert Bragg's kernel and mesa branch.  These are broken right now. I'll update this text when they are working.