---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords: create, use, elastic

subcollection: loadbalancer-service

---

{{site.data.keyword.attribute-definition-list}}

# Creating an IBM Cloud Load Balancer for scalability and availability
{: #creating-and-using-an-ibm-cloud-load-balancer-for-elastic-server-load-balancing}

Improve the scalability and availability of your business-critical applications with {{site.data.keyword.loadbalancer_full}}. The service monitors the health of your application servers, uses smart load-balancing methods to distribute traffic among multiple servers, and dynamically adjusts its system capacity to handle varying traffic load.
{: shortdesc}

In this step-by-step guide, learn how to create and configure a new load balancer service.

|Task|Description|
|-------------|-------------|
|[Selecting the service and configuring basic options](/docs/loadbalancer-service?topic=loadbalancer-service-configuring-ibm-cloud-load-balancer-basic-parameters)|Configure basic options, such as the name, description, and type of your load balancer.|
|[Configuring load-balancing options and placing your order](/docs/loadbalancer-service?topic=loadbalancer-service-configure-load-balancing-parameters-and-place-order)|Configure protocols, health checks, and back-end servers.|
|[Monitoring and managing your service](/docs/loadbalancer-service?topic=loadbalancer-service-monitoring-and-managing-your-service)|Edit your configuration and monitor your load balancer performance.|
{: caption="Configure a load balancer" caption-side="top"}

Mandatory management port `56501` must be allowlisted in order for load balancer provisioning (as well as customer and service-triggered operations) to succeed. For more information, refer to this [FAQ](/docs/loadbalancer-service?topic=loadbalancer-service-faqs-for-ibm-cloud-load-balancer#public).
{: important}
