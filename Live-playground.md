# Overview

This page provides the information required to use a live playground that has been set up @POLITO and that allows to play with the FROG orchestrator without having to install all the modules.

# Playground physical setup
The physical setup of the playground is the following.

![](https://raw.githubusercontent.com/netgroup-polito/frog4/master/images/physical_setup.png)

This scenario consists of the global orchestrator and a single domain orchestrator (OpenStack) which interacts with an OpenStack controller. In this case the global and the domain orchestrators are hosted in the same machine along with the other components (VNF-Repository and the message bus). This is only an expediency choice since the FROG architecture is very scalable and components can be potentially distributed on multiple hosts.

They are hosted in the machine with IP address 130.192.225.107 while the OpenStack controller can be reached at IP address 130.192.225.121; the compute node used is at 130.192.225.122. You can play with the OpenStack dashboard using demo/demo as credentials [here](http://130.192.225.121:9090/horizon/). If the navigation on the dashboard is slow, we recommend the use of Mozilla Firefox.

The setup requires both global and domain orchestrators to contact the VNF-Repository in order to get the templates of requested VNFs. To achieve this, they have been configured to use the VNF Repository at URL http://130.192.225.107:8080 in their respective configuration files. Then, templates have been loaded to the VNF-Repository using this command:

    curl -H "Content-Type: application/json" -X PUT -d @dhcp.json http://130.192.225.107:8080/v1/VNF/dhcp/

where *dhcp.json* is the template file and *dhcp* at the end of the URL is the ID of the template we are loading. This operation has been done, adapting the previous command, for the [dhcp](https://raw.githubusercontent.com/netgroup-polito/VNF-repository/master/sample-templates/dhcp.json), [cirros_nodhcp](https://raw.githubusercontent.com/netgroup-polito/VNF-repository/master/sample-templates/cirros_nodhcp.json) and [cirros](https://raw.githubusercontent.com/netgroup-polito/VNF-repository/master/sample-templates/cirros.json) templates that are used in this demo.

# Example 1
Now we are really ready to start playing with the FROGv4 architecture. As a first step we want to deploy a simple graph composed of just two VNFs, connected to each other. 

![](https://raw.githubusercontent.com/netgroup-polito/frog4/master/images/ex_1.PNG)

```json
{
  "forwarding-graph": {
    "id": "101",
    "name": "Demo Graph 1",
    "VNFs": [
      {
        "id": "00000001",
        "name": "vnf1",
        "vnf_template": "cirros_nodhcp",
        "ports": [
          {
            "id": "inout:0"
          }
        ]
      },
      {
        "id": "00000002",
        "name": "vnf2",
        "vnf_template": "cirros_nodhcp",
        "ports": [
          {
            "id": "inout:0"
          }
        ]
      }
    ],
    "big-switch": {
      "flow-rules": [
        {
          "match": {
            "port_in": "vnf:00000001:inout:0"
          },
          "actions": [
            {
              "output_to_port": "vnf:00000002:inout:0"
            }
          ],
          "priority": 10,
          "id": "1"
        },
        {
          "match": {
            "port_in": "vnf:00000002:inout:0"
          },
          "actions": [
            {
              "output_to_port": "vnf:00000001:inout:0"
            }
          ],
          "priority": 10,
          "id": "2"
        }
      ]
    }
  }
}
```
This NF-FG presents the two VNFs with a single port (`inout:0`) and there are two flowrules that send the traffic coming from the port of the VNF `00000001` to the port of the VNF `00000002` and vice versa. The VNFs deployed are `cirros_nodhcp`. CirrOS is a minimal Linux distribution designed for use as a test image on clouds such as OpenStack Compute.

To see this graph deployed you can login to the OpenStack dashboard with the above-mentioned credentials, and go to the Compute -> Instances page. The instances names are `{VNF_ID}-{VNF_name}`, so they are `00000001-vnf1` and `00000002-vnf2`. In a CirrOS image, the login account is `cirros` and the password is `cubswin:)`. Please note that both instances do not have the DHCP enabled, so a manual IP address has been configured in both of them. We assigned `10.1.1.1` to `00000001-vnf1` and `10.1.1.2` to `00000002-vnf2` and you can verify the connectivity from the dashboard.

# Example 2
In this example we introduce the endpoints that were not present in the previous graph. The endpoints, in this case, are used to cascade multiple graphs. The service we want to instantiate is a DHCP server and two users that get an IP address from it. This is done with 3 graphs, the first graph will deploy the DHCP server and an internal endpoint to which the two users will be then connected. The second graph will deploy the first user connected to the DHCP, and the third one does the same with the second user. At the end, the users have a valid IP address and they can ping each other because the internal endpoint is modelled as a virtual switch.

![](https://raw.githubusercontent.com/netgroup-polito/frog4/master/images/ex_2.png)

## Step 1: DHCP server

```json
{
  "forwarding-graph": {
    "id": "102_1",
    "name": "Demo Graph 2_1",
    "VNFs": [
      {
        "id": "00000003",
        "name": "dhcp",
        "vnf_template": "dhcp",
        "ports": [
          {
            "id": "inout:0"
          }
        ]
      }
    ],
    "end-points": [
      {
        "type": "internal",
        "internal": {
          "internal-group": "1",
          "node-id": "130.192.225.122"
        },
        "id": "00000001"
      }
    ],
    "big-switch": {
      "flow-rules": [
        {
          "match": {
            "port_in": "endpoint:00000001"
          },
          "actions": [
            {
              "output_to_port": "vnf:00000003:inout:0"
            }
          ],
          "priority": 10,
          "id": "1"
        },
        {
          "match": {
            "port_in": "vnf:00000003:inout:0"
          },
          "actions": [
            {
              "output_to_port": "endpoint:00000001"
            }
          ],
          "priority": 10,
          "id": "2"
        }
      ]
    }
  }
}
```
There is the DHCP VNF, the internal endpoint and two flowrules that deliver the traffic from the DHCP port and the endpoint and vice versa. It is worth pointing out the internal endpoint parameter `internal-group`: that value will be the same also in the following graphs because the graphs connection mechanism relies on it. The DHCP server is called `00000003-dhcp` in the OpenStack dashboard. Its credentials are frog/frog. From the console you can see that the IP address of the `eth0` interface is `192.168.12.1`. The DHCP server assigns IP addresses in the range 192.168.12.100-192.168.12.200.

This graph can be represented by the following picture:

![](https://raw.githubusercontent.com/netgroup-polito/frog4/master/images/ex_2_1.png)


## Step 2: User1

```json
{
  "forwarding-graph": {
    "id": "102_2",
    "name": "Demo Graph 2_2",
    "VNFs": [
      {
        "id": "00000003",
        "name": "user1",
        "vnf_template": "cirros",
        "ports": [
          {
            "id": "inout:0"
          }
        ]
      }
    ],
    "end-points": [
      {
        "type": "internal",
        "internal": {
          "internal-group": "1",
          "node-id": "130.192.225.122"
        },
        "id": "00000001"
      }
    ],
    "big-switch": {
      "flow-rules": [
        {
          "match": {
            "port_in": "endpoint:00000001"
          },
          "actions": [
            {
              "output_to_port": "vnf:00000003:inout:0"
            }
          ],
          "priority": 10,
          "id": "1"
        },
        {
          "match": {
            "port_in": "vnf:00000003:inout:0"
          },
          "actions": [
            {
              "output_to_port": "endpoint:00000001"
            }
          ],
          "priority": 10,
          "id": "2"
        }
      ]
    }
  }
}
```

There is the user1 VNF, the internal endpoint and two flowrules that deliver the traffic from the VNF port and the endpoint and vice versa. The user1 VNF is called `00000003-user1` in the OpenStack dashboard. It is a `cirros` image and, unlike the `cirros_nodhcp` image of the previous example, it has the DHCP enabled. From the console you can see that the IP address of the `eth0` interface is `192.168.12.100`, the first available IP address given by the DHCP server.

At this stage, the graph currently deployed is the following: 

![](https://raw.githubusercontent.com/netgroup-polito/frog4/master/images/ex_2_2.png)

## Step 3: User2

```json
{
  "forwarding-graph": {
    "id": "102_3",
    "name": "Demo Graph 2_3",
    "VNFs": [
      {
        "id": "00000003",
        "name": "user2",
        "vnf_template": "cirros",
        "ports": [
          {
            "id": "inout:0"
          }
        ]
      }
    ],
    "end-points": [
      {
        "type": "internal",
        "internal": {
          "internal-group": "1",
          "node-id": "130.192.225.122"
        },
        "id": "00000001"
      }
    ],
    "big-switch": {
      "flow-rules": [
        {
          "match": {
            "port_in": "endpoint:00000001"
          },
          "actions": [
            {
              "output_to_port": "vnf:00000003:inout:0"
            }
          ],
          "priority": 10,
          "id": "1"
        },
        {
          "match": {
            "port_in": "vnf:00000003:inout:0"
          },
          "actions": [
            {
              "output_to_port": "endpoint:00000001"
            }
          ],
          "priority": 10,
          "id": "2"
        }
      ]
    }
  }
}
```

There is the user2 VNF, the internal endpoint and two flowrules that deliver the traffic from the VNF port and the endpoint and vice versa. The user2 VNF is called `00000003-user2` in the OpenStack dashboard. From the console you can see that the IP address of the `eth0` interface is `192.168.12.101`, the second available IP address given by the DHCP server.

With this graph we have reached the final structure of the example:

![](https://raw.githubusercontent.com/netgroup-polito/frog4/master/images/ex_2_3.png)


Now you can verify the connectivity between the 3 VNFs deployed in the previous steps. Here are shown the IP addresses as a recap:
- DHCP server: 192.168.12.1
- user1: 192.168.12.100
- user2: 192.168.12.101

As you can see, the structure of the 3 graphs is the same. In fact, each graph deploys a VNF and connects it to an internal endpoint that is shared among the 3 graphs because the internal group is the same `(internal group = 1)`. As a result the 3 VNFs are connected to a virtual switch and, so, they can reach each other.




