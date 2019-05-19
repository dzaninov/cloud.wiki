### You will need

- Ownership of a Domain name (NameCheap or some other registrar)
- 2 compute cloud instances (AWS EC2 t3.nano or better)

Cloud provider needs to be able to provide:
- Ubuntu 18.04 LTS instance with at least 512 MB RAM and 8 GB storage
- Static IP address
- Reverse DNS record for the static IP address pointing to your domain

### 3 year cost analysis

- 2x AWS EC2 t3.nano purchased as 3 Yr All Upfront Reserved - $102.00
- 2x AWS EBS 8 GB gp2 - $57.60
- .com NameCheap domain - $32.34

Total for 3 years is $191.94 or $5.33 per month

Data transfer from EC2 instance is additional 9c per GB.
