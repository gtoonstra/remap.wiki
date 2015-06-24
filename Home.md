#Welcome

Welcome to the **remap** wiki!  Here you'll be able to explore the design of remap, see some examples and find out how to install and get started quickly.

The design is located here: [Design](https://github.com/gtoonstra/mreasy/wiki/Design)

More design of a more [technical nature](https://github.com/gtoonstra/remap/wiki/Technical-design)

Here is a MapReduce algorithm in python, written without any distributed infrastructure, that demonstrates what remap is trying to achieve at a larger scale:

[https://github.com/gtoonstra/remap/blob/master/dev/basic_elements.py](https://github.com/gtoonstra/remap/blob/master/dev/basic_elements.py)

---

##Installation

There is a minimal of dependencies for **remap**. Most are available on Ubuntu 14.10 through apt.

* python3.4
* nanomsg
* python3-pybonjour

**Quick install guide**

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

---

I'm very interested in hearing results from people who ran remap on a couple of nodes, their experiences, the performance. If you seek to work together with me on a project, drop me a line to work out the details!