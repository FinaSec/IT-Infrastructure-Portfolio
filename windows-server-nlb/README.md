# Windows Server network load balancing

I built a two-node Windows Server lab for the fictional law firm scenario. I installed IIS and Network Load Balancing on both servers and used separate network interfaces for management and cluster traffic.

## Troubleshooting and verification

I corrected a cluster-interface IP mismatch and checked the host status in NLB Manager. The screenshots capture the transition from one host pending to both hosts converged. This verifies cluster membership and convergence in the lab.

**One host pending during configuration**

The pending state appears on page 127 of the [original report](reports/windows-server-nlb.pdf).

**Both hosts converged**

![NLB Manager showing both hosts converged](evidence/cluster-converged.jpg)

[Open my original Windows Server NLB report](reports/windows-server-nlb.pdf).
