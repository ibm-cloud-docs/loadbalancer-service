---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords: pod, vlan, subnet, location, selection, point of delivery

subcollection: loadbalancer-service

---

{{site.data.keyword.attribute-definition-list}}

# Specifying IBM Cloud Point of Delivery locations with the CLI and API
{: #selecting-pod}

Learn how to specify Point of Delivery (PoD) based locations in {{site.data.keyword.cloud}} by using the CLI and API. Each physical data center location is divided into multiple, discrete networking LANs, otherwise known as PoDs. Each of these PoDs has its own separate network infrastructure, a limited number of VLANs, as well as public and private IP subnets. These VLANs and subnets are shared by all clients that have compute capacity that is provisioned within that PoD space.
{: shortdesc}

Currently, you can use the UI to select the deploying data center location at the specific zone, such as `tok02`. You can also select the deploying VLAN and subnet when you have the existing one. However, you cannot specify PoD-based locations except for a gateway appliance and VLAN in the console.

Because you can't specify PoD locations, and no VLAN or subnets exist, your provisioning can be distributed over multiple PoDs, which can be problematic.

To prevent this issue, you can order a "Premium VLAN" in advance, then specify it as your network VLAN; however, this option incurs an extra cost.

A better option is to use the CLI and API.

## Using the CLI and API to specify PoD
{: #pod-cli-api}

You can use the CLI and API to specify PoD by using the following option:

```sh
--extras '{"virtualGuests": [{"hostname": "test", "domain": "softlayer.com", "primaryBackendNetworkComponent": {"router": {"id": 1673467}}}]}'
```
{: codeblock}

The `primaryBackendNetworkComponentId` can be obtained through the following API call:

```sh
slcli call-api SoftLayer_Network_Pod getAllObjects
```
{: codeblock}
API call:

```sh
slcli call-api SoftLayer_Network_Pod getAllObjects
```
{: codeblock}
