Welcome to the Ehternet_PHY_Mdio wiki!

This SW implements the SMI protocol used to manage Ethernet PHYs.

Signals MDIO and MDC are assigned to GPIO pins.  

Platform dependent code sections:

     void mdioInit()
     void mdioInput()
     void setMdioPin(uint value)
     void setMdcPin(uint value)

These function depends on the library that supports access to GPIO signals.



