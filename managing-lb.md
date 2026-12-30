---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords: l7, layer 7, monitor, manage, service

subcollection: loadbalancer-service

---

{{site.data.keyword.attribute-definition-list}}

# Managing and monitoring your IBM Cloud Load Balancer service
{: #monitoring-and-managing-your-service}

Learn how to manage and monitor your {{site.data.keyword.loadbalancer_full}} service, including editing your configuration and viewing performance, by clicking the load balancer name in the load balancer summary page.
{: shortdesc}

The **fully qualified domain name (FQDN) address** of your load balancer instance can be seen by clicking **Details**. Your users are able to connect to your application by using this FQDN address.

The public and private IP addresses of the load balancer service aren't exposed to the outside world, whereas the FQDN address is exposed.
{: note}

The **Details** list also displays the type, location, and logging enablement of the load balancer.

The **Overview** tab on the left of the page provides high-level information about your service. It displays the current health of your application servers and their ports, and also provides a quick summary of system performance - throughput, connection rate, and concurrent connections.

If you already set up your IBM Cloud Monitoring instance, you can select the **Launch monitoring** button in the **Monitoring** section to view real-time charts of your system performance. You can view these graphs per individual application port and for various time durations. To work with the IBM Cloud Monitoring dashboard, follow these [instructions](/docs/loadbalancer-service?topic=loadbalancer-service-monitoring-metrics#working-with-sysdig-dashboard).

If you haven't already set up your IBM Cloud Monitoring instance, you can select the **Configure monitoring** button in the **Monitoring** section. Follow these [instructions](/docs/loadbalancer-service?topic=loadbalancer-service-monitoring-metrics#enable-metrics-monitoring) to enable metric monitoring.

You can edit your existing configuration by using the **Protocols**, **Server Instances**, and **Health Checks** tabs. For example, the **Protocols** tab can be used to define extra application ports or to customize the SSL cipher lists when an existing HTTPS protocol exists.

After every configuration change, the load balancer goes into an UPDATE PENDING state. In this state, datapath traffic is not affected, but no further updates can be made to that load balancer. Click the refresh button next to the load balancer's state to check the latest status.

You can also use the **Layer 7** tab to configure [Layer 7 load balancing](/docs/loadbalancer-service?topic=loadbalancer-service-layer-7-load-balancing).
