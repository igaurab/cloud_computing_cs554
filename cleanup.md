# CS554 Project 1 Cleanup Resources

## 1. Instance Management Options

**Option A: Instance Suspension (Data preservation, compute billing cessation)**

```bash
aws ec2 stop-instances --instance-ids i-015ed8f234736b308
```

**Option B: Instance Termination (Full resource elimination)**

Termination results in permanent instance destruction and complete data loss.

```bash
aws ec2 terminate-instances --instance-ids i-015ed8f234736b308
```

## 2. EBS Volume Management
EBS storage volumes may remain active and generate ongoing costs:

```bash
aws ec2 delete-volume --volume-id vol-0e80b754aebe1d8ac
```

## 3. SSH Key Management
Eliminated SSH authentication keys when project concludes:

```bash
aws ec2 delete-key-pair --key-name MyKeyPair
```

## 4. Security Group Cleanup
Eliminated project-specific security group configurations:

```bash
aws ec2 delete-security-group --group-id sg-01c854bee479212cf
```

## 5. Elastic IP Management
Removed reserved Elastic IP addresses:

```bash
aws ec2 release-address --allocation-id eipalloc-00a88f94bcd66323d
```

## 6. DNS Service Cleanup
Handle external DNS service configurations:

- **DuckDNS Service**: Navigated to https://www.duckdns.org and deleted domain entries
- **Route 53 Service**: Removed hosted zones or DNS entries associated with the project

## 7. Certificate Management
Handle SSL/TLS certificate cleanup:

```bash
sudo certbot delete --cert-name igaurab.duckdns.org
```