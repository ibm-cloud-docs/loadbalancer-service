---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords:

subcollection: loadbalancer-service

---

{{site.data.keyword.attribute-definition-list}}

# Configuring back-end encryption for IBM Cloud Load Balancer
{: #setting-backend-encryption}
{: help}
{: support}

Enable end-to-end data traffic encryption with back-end encryption for {{site.data.keyword.loadbalancer_full}}. Not only is the traffic between the load balancer and the client encrypted, but so is the traffic between the load balancer and the back-end server.
{: shortdesc}

To enable back-end encryption:

* If you add a new HTTPS protocol, set the front end and back end to **HTTPS**.
* For existing HTTPS protocols, set the back end to **HTTPS**.
