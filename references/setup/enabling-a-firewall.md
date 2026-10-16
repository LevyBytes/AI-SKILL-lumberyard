# Enabling a Firewall: Enabling a Firewall

<a id="source-enabling-a-firewall"></a> <a id="source-enabling-a-firewall-1"></a>

To harden your setup, turn on firewall rules on every machine that runs the Asset Processor or Lumberyard Editor, configuring them so that they:
+ Block inbound traffic from untrusted IP addresses on ports 4600, 9432, 9433, and 45643.
+ Reject connections originating from any address other than 127.0.0.1.
+ When several machines collaborate (for instance, a PC paired with a Mac), permit traffic on ports 4600, 9432, 9433, and 45643 only from those machines' IP addresses while denying everything else.

Consult your operating system's documentation for the steps to administer firewall settings.
