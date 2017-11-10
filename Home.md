Welcome to the Ethernet_PHY_Mdio wiki!

This SW implements the SMI protocol used to manage Ethernet PHYs.

Signals MDIO and MDC are assigned to GPIO pins.  

Platform dependent code sections:

     void mdioInit()
     void mdioInput()
     void setMdioPin(uint value)
     void setMdcPin(uint value)

These function depends on the library that supports access to GPIO signals.

Configuration #1 : Access to an external PHY not located on BeagleBone

MDIO and MDC signals are assigned to P8 header pins

Configuration #2 : For development tests only, MDIO and MDC signal are assigned to the BeagleBone PHY.

This needs modification of the device tree. In this configuration ETH0 will fail operation in Linux.
This modification is just to verify the implementation of the SMI protocol in mdio.c






