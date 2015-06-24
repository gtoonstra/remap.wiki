#Welcome

Welcome to the **remap** wiki!  Here you'll be able to explore the design of remap, see some examples and find out how to install and get started quickly.

The design is located here: [Design](https://github.com/gtoonstra/mreasy/wiki/Design)

More design of a more [technical nature](https://github.com/gtoonstra/remap/wiki/Technical-design)

Here is a MapReduce algorithm in python, written without any distributed infrastructure, that demonstrates what remap is trying to achieve at a larger scale:

[https://github.com/gtoonstra/remap/blob/master/dev/basic_elements.py](https://github.com/gtoonstra/remap/blob/master/dev/basic_elements.py)

---

##Install dependencies

There is a minimal of dependencies for **remap**. Most are available on Ubuntu 14.10 through apt.

* python3.4
* nanomsg
* python3-pybonjour

This is all pure python code, so you should be able to run on windows, mac osx or linux.
On linux and windows, you need to have avahi or bonjour-equivalent things installed, on osx this
just works.

The following works on Ubuntu 14.10:

    > sudo apt-get install libnanomsg0 python3.4

If nanomsg is not available (14.04?, windows?, osx?), try:

    > cd /tmp
    > git clone git@github.com:nanomsg/nanomsg.git
    > cd nanomsg
    > ./autogen.sh
    > ./configure
    > make
    > sudo make install

Then install the following python packages:

    > sudo apt-get install python3-pip
    > sudo python3.4 -m pip install nanomsg
    > cd /tmp
    > git clone git@github.com:depl0y/pybonjour-python3.git
    > cd pybonjour-python3
    > sudo python3.4 setup.py install

Now your machine is ready to run the remap code.

Find a directory where you want to create your remap directory in, then:

    > git clone https://github.com/gtoonstra/remap.git
    > cd remap
    > ls

Let's call this directory **remap_git_dir** as a reference.

##Quick test run

A quick test run can be done in 3 steps:

1. **remap** uses a specific directory layout (see design) where files are kept. There's a script available that sets up this environment to save you the trouble and time.

From within the "remap" directory you ended up in the previous step, the root git directory:

    > python3.4 prepare_env.py 

_This script is indeed only compatible with python3.4, other versions won't work_

The script asks you for another location where you can set up this sample directory tree. Of course, the root of that new directory must be writable by the user. Type a directory of your choice, hit enter, confirm with 'y' and the system will be set up for you.

Let's call this **remap_data_dir**

2. Start 2 daemons:

Start two shells and go into the remap git directory. Then in each shell, start a different daemon process.

First shell:

    > cd <remap_git_dir>
    > cd src
    > cd broker
    > python broker_daemon.py

Second shell:

    > cd <remap_git_dir>
    > cd src
    > cd node
    > python node_daemon.py

We're now ready to run the first test.

3. Start an app on remap:

From the environment you created in step 1, start a shell. Then go into the 'test' directory:

    > cd <remap_data_dir>
    > cd test

Keep the console with the "node_daemon" visible, it will show the log messages.

Run any of the test files in there. The node daemon shows how it receives the request to run an app, it creates a 'processing core' for each map or reduce action and processes the run.

4. Verification

    > cd <remap_data_dir>
    > cd data

The main data dir contains the files used for the processing runs. They're referred to by the test scripts as an input file.

The sub directories with the app name were created by the reducers. You can check the results within each sub directory.

---

I'm very interested in hearing results from people who ran remap on a couple of nodes, their experiences, the performance. If you seek to work together with me on a project, drop me a line to work out the details!