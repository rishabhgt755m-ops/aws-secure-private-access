# Design decisions

## VPN before administrative SSH

A WireGuard tunnel made the bastion's administration path narrower than a directly exposed SSH service. The AWS ingress rule permitted the administrator's current public `/32`, while SSH from the bastion to the private target was restricted by security-group reference. This required maintaining the allowlist when the administrator's public IP changed; the failure and correction were tested.

## Bastion SSH versus AWS Systems Manager Session Manager

Both access methods were implemented for the private EC2 target, allowing a practical comparison of their access controls and operational dependencies.

| Consideration | WireGuard-protected bastion SSH | Session Manager interactive shell |
| --- | --- | --- |
| Entry path | Encrypted WireGuard tunnel to a public bastion, followed by SSH through the bastion | AWS Systems Manager service and SSM Agent on the managed instance |
| Operator authentication | WireGuard peer credentials and SSH key authentication | AWS IAM authorisation for a Session Manager session |
| Target inbound SSH | TCP/22 allowed from the bastion security group | Standard Session Manager shell needs no inbound TCP/22 |
| Network dependencies | WireGuard listener, bastion availability, routing and SSH | SSM Agent, instance role and outbound service reachability; the lab used the NAT for AWS API access |
| Recorded evidence | VPN connection, private SSH, SSH/VPN telemetry and NAT-outage SSH continuity | Successful interactive `ssm-user` shell, then a CloudWatch session transcript containing the command and output |
| Operational trade-off | More VPN, host and key administration; supports conventional SSH workflows | Avoids a dedicated public SSH hop for shell administration but depends on IAM, agent and SSM connectivity |

**Observed:** On 7 November 2026 an interactive Session Manager shell reached the private target as `ssm-user`. After correcting a session-logging permission issue, a CloudWatch Logs query returned two events containing the `PHASE5_SSM_LOGGING_RETEST` marker, the `whoami` command and `ssm-user` output. Separately, SSH to the private target through the WireGuard bastion was verified. During a later deliberate NAT outage, bastion SSH still worked.

**Not measured:** A simultaneous Session Manager-versus-SSH outage comparison, connection latency, throughput, administrative operating cost or production security effectiveness. Because the private target's SSM Agent used NAT for service access and no private SSM interface endpoints were installed, loss of that outbound path was an architectural risk—not a separately captured SSM outage result. Session transcripts are configurable and should not be assumed to include SSH-over-SSM or port-forwarding content.

The project is named for the VPN-gated bastion that was the primary network-administration exercise. Session Manager was the second, independently verified access method, not a replacement for the bastion in this lab.

## Bastion replacement versus full high availability

The Auto Scaling Group maintained one bastion instance. This enabled replacement after instance failure without paying for two permanently active bastions. A replacement still incurs bootstrapping and connectivity restoration time; a one-instance ASG is not active-active high availability.

## NAT instance versus NAT gateways

The lab used a NAT instance to learn the route, forwarding and failure behaviour at EC2 level while limiting cost. Source/destination checking was disabled and the private routes pointed to the NAT. This design has a clear single point of failure, demonstrated by the controlled outage. NAT gateways or redundant NAT instances could improve resilience at additional cost and complexity.

## Evidence-based monitoring

SSH authentication failures and WireGuard staleness were represented by CloudWatch log metric filters and alarms. Alarm transitions and SNS email delivery were tested separately from basic resource provisioning. CloudTrail and VPC Flow Logs were added for control-plane and network records, respectively. The collected samples describe activity in the test window, not continuous security coverage.

## Rebuildability and cost

Terraform defined the infrastructure and a saved destruction plan was verified against an explicit resource allowlist before apply. The test environment was dismantled at the end; keeping the remote-state backend was deliberate because that backend is shared with other work. Cost alerts were used, while an automatic cost watchdog was not implemented.
