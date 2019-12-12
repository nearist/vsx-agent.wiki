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

There are 4 primary things we must check in this file.
1. address, port, and API key
2. dataset_path
3. device file paths
4. log level

<h1> (optional) Making iflexd a service <h1>

In this section we talk about configuring iflexd to be a service so that running and stopping the daemon is a little bit cleaner.

