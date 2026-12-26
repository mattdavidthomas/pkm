Your TP-Link Omada ES205GP is a 5-port Gigabit Easy Managed PoE+ switch. It supports Omada Controller management, but you're currently managing it in standalone mode. [[tp-link.com]](https://www.tp-link.com/au/business-networking/omada-switch-l3-l2-managed/es205gp/v1/)

That explains why Home Assistant is struggling to connect.

#### Your options

|Method|ES205GP compatibility|Recommendation|
|---|---|---|
|Home Assistant TP-Link Omada integration|Requires a local Omada Controller|Best option|
|SNMP directly to switch|Not listed as supported in TP-Link's specifications|Not recommended|
|Standalone web interface|Works for managing the switch itself|No direct Home Assistant integration|

Home Assistant's official integration requires a local Omada Controller and can expose switch status and PoE port controls. [[home-assistant.io]](https://www.home-assistant.io/integrations/tplink_omada)

#### What I'd recommend for your homelab

Since you're already running Docker Compose and Dockge on Ubuntu:

1. Deploy the Omada Software Controller in Docker.
    
2. Open its web interface and complete the initial setup.
    
3. Adopt your ES205GP into the controller.
    
4. In Home Assistant, go to Settings → Devices & services → Add Integration → TP-Link Omada.
    
5. Enter the controller's address and local account credentials.
    

You can then monitor the switch and potentially control PoE ports from Home Assistant.

One caution: adopting the switch can replace its standalone configuration, so back up your current port, VLAN and port-mirroring settings first.

Would you like to deploy the Omada Controller using Docker Compose on your existing Ubuntu server? That's the route I'd recommend for your setup.