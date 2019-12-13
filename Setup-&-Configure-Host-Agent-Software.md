<h1> Install <h1>

Make the working directory of your shell the head of the vsx-agent repo and run the following commands:
```
mkdir build && cd build
cmake .. && make
```
It should be noted that 2 other packages need to be cloned built and installed; [spdlog](https://github.com/gabime/spdlog) and [HighFive](https://github.com/BlueBrain/HighFive)

If there are any other issues with Dependencies, below is a complete list of dependencies iflexd has. Some important ones of note are boost, jsoncpp, and hdf5. 
```
linux-vdso.so.1 (0x00007fff2f5aa000)
libboost_program_options.so.1.65.1 => /usr/lib/x86_64-linux-gnu/libboost_program_options.so.1.65.1 (0x00007f3b81173000)
libboost_filesystem.so.1.65.1 => /usr/lib/x86_64-linux-gnu/libboost_filesystem.so.1.65.1 (0x00007f3b80f59000)
libboost_system.so.1.65.1 => /usr/lib/x86_64-linux-gnu/libboost_system.so.1.65.1 (0x00007f3b80d54000)
libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f3b80b35000)
libcrypto.so.1.1 => /usr/local/ssl/lib/libcrypto.so.1.1 (0x00007f3b80642000)
libhdf5_serial.so.100 => /usr/lib/x86_64-linux-gnu/libhdf5_serial.so.100 (0x00007f3b800ea000)
libjsoncpp.so.1 => /usr/lib/x86_64-linux-gnu/libjsoncpp.so.1 (0x00007f3b7feb8000)
libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f3b7fb2f000)
libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f3b7f791000)
libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f3b7f579000)
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f3b7f188000)
/lib64/ld-linux-x86-64.so.2 (0x00007f3b819d7000)
libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f3b7ef6b000)
libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f3b7ed67000)
libsz.so.2 => /usr/lib/x86_64-linux-gnu/libsz.so.2 (0x00007f3b7eb64000)
libaec.so.0 => /usr/lib/x86_64-linux-gnu/libaec.so.0 (0x00007f3b7e95c000)
```

<h1> Dataset <h1>

The platform was designed so that that the dataset was pulled from the Host instead of the client, in an effort to reduce latency during the startup of a new job. More information about why the system was built this way can be found in the [Software Architecture](TODO ADD LINK) section of this wiki.

Select a convenient place to place your database file formatted in [hdf5](https://support.hdfgroup.org/HDF5/whatishdf5.html). More information on the structure within the database file can be found here.

Keep in mind that the path of your database folder is a hard coded path in the Configuration file. If this is a multi-user environment consider setting it up as a FTP for easy upload access remotely.

<h1> Config file <h1>

Before we can run the daemon there are a few things we need to check are configured correctly for your system in the JSON config file. address, port, API key, dataset_path, device file paths, and the log level are primarily what we need to check.

<h2> address, port, and API key <h2>

It is likely you can leave all 3 of these unchanged as "0.0.0.0", 9857, and "v5*A2m4d" respectively. The address only needs to be changed if your running a multihost environment and the port and API key only need to be changed for security needs. 

Take note of the port and API key both will be needed for your python script to properly connect to the daemon host.

<h2> dataset_path <h2>

This is the path to the folder containing the database files uploaded to the VSX card during operation. 

There are 2 things that you must pay attention to. the name of the folder

```
"dataset_path": {
    "user": "/srv/ftp/nickr/",
    "nearist": "/srv/ftp/nearist/"
  },
```



<h2> device file paths <h2>

Make note of the quantity of boards you are running in the host. It is likely you wont need to change any of the nodes.

There should be 3 nodes per card for each of the 3 lanes of 7 DCE engines. ensure that you have the correct qty of nodes for the qty of cards you are running. For each node ensure that the correct read & write device files are linked to their respective node. More about nodes can be read in the [Software architecture](ADD LINK) section of the wiki

If you are running 1 card see [????? section] about changing the name of the device file. TODO this is a temporary fix until i can get the DCE progammer to support single and multi card configurations

<h2> log level <h2>

The Log level can effect performance, so it is recommended that you leave it at minimal levels for normal operation. 

There are 4 different log levels:

TODO table of log levels

<h1> (optional) Making iflexd a service <h1>

In this section we talk about configuring iflexd to be a service so that running and stopping the daemon is a little bit cleaner.

I primarily follow the guide from frdmn's [service-daemon repo](https://github.com/frdmn/service-daemons)