---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords: cipher, suite, https

subcollection: loadbalancer-service

---

{{site.data.keyword.attribute-definition-list}}

# Configuring cipher suites for HTTPS in IBM Cloud Load Balancer
{: #choosing-a-preferred-cipher-suite-for-your-https-application}
{: help}
{: support}

Choose a preferred cipher suite for your HTTPS application to secure communication between {{site.data.keyword.loadbalancer_full}} and your clients. Cipher algorithms help the load balancer form secure connections with its HTTP clients, and IBM offers a suite of approved ciphers for you to choose from.
{: shortdesc}

To choose a preferred cipher suite for an existing load balancer:

1. Access the Cipher table from the **Protocols** tab.

	There must be at least one existing HTTPS protocol.
	{: note}

2. Click **Edit** to enable editing, and select (or clear) the required ciphers.

3. When you're done, click **Save** to save your changes.

	If you defined an HTTPS protocol when you create your load balancer, it has all ciphers in the suite enabled. The selection of a particular set of ciphers can be done only after the load balancer is provisioned.
	{: note}

	For a list of supported ciphers, refer to [SSL offload](/docs/loadbalancer-service?topic=loadbalancer-service-ssl-offload-with-ibm-cloud-load-balancer).
	{: note}
