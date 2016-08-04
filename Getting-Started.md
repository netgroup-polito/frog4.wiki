## Contents:
- [Message bus](#message-bus)
- [Template repository](#template-repository)
- [FROG4 components](#frog4-components)

### Message bus
The message bus used in the FROG4 architecture is the [DoubleDecker](https://github.com/Acreo/DoubleDecker) software.

Clone the code and checkout a specific revision because the python version has not been tested with most recent versions

    $ git clone https://github.com/Acreo/DoubleDecker.git
    $ cd DobuleDecker 
    $ git checkout 93ffede
    $ cd python

Follow the instruction provided in the README or if you have problems try to follow these instructions:

    $ sudo apt-get install build-essential python3-dev python3-setuptools python3-pip libffi-dev
    $ git clone https://github.com/pyca/pynacl
    $ cd pynacl
    $ sudo python3.4 setup.py install
    $ sudo apt-get install python3-zmq
    $ cd ..
    $ sudo python3.4 setup.py install

Now you have installed the python ddclient module which is imported in all FROG4 python components. As the broker module you should use the C version because the python version is no longer supported. For this please checkout the master branch:

    $ git checkout master

and follow the instructions.

Generate the keys with the ddkeys.py command giving an empty list of customers and the utility will create the keys used by the broker (broker-keys.json) and by all FROG4 components (frog4-orchestrator and all domain orchestrators). You can use the public-keys.json file for all of them.

### Template repository
The [VNF-Repository](https://github.com/netgroup-polito/VNF-repository) can be used by all FROG4 components in order to retrieve the templates of VNFs that you want to instantiate.

Follow the instructions provided in the repository to install this module. You can browse the [sample-templates](https://github.com/netgroup-polito/VNF-repository/tree/master/sample-templates) folder in order to see some examples.

### FROG4 components
Now you have installed all the additional modules needed to properly run the FROG4 architecture. It's time to install the frog4-orchestrator and at least a domain orchestrator. For this, please refer to the specific module README_INSTALL file skipping the DoubleDecker section if you have followed the [message bus section](#message-bus) in this page. 
- Global orchestrator: [README_INSTALL](https://github.com/netgroup-polito/frog4-orchestrator/blob/master/README_INSTALL.md)
- OpenFlow domain orchestrator: [README_INSTALL](https://github.com/netgroup-polito/frog4-openflow-do/blob/master/readme-install.md)
- OpenStack domain orchestrator: [README_INSTALL](https://github.com/netgroup-polito/frog4-openstack-do/blob/master/README_INSTALL.md)



