# Home Server

![Tailscale connects me to one Proxmox PC. Virtual machines provide NAS and sync services and encrypted off-site backups. Two LXC containers monitor the host and services. I use both VMs and containers for self-hosted apps and experiments.](/images/home-server/home-server-overview.svg)
[View the server overview at full size](/images/home-server/home-server-overview.svg)

I turned an old PC into a home server using Proxmox VE. I use it to host my NAS, run virtual machines and Linux containers, and experiment with self-hosting various services.

Set up remote access, automated my encrypted off-site backups and tested restoring them. I also configured monitoring and alerts using Prometheus, Grafana and Beszel.

Eventually, I’d like to move over to dedicated server hardware, expand my home lab into a cluster and host more of the services I currently pay for.

## My NAS and remote access

With Proxmox VE as my hypervisor, I can run virtual machines (VMs), Linux containers (LXCs) and Docker containers inside VMs without needing a pile of old PCs.

I run OpenMediaVault in a VM and use SMB to share files on my network. Syncthing keeps local copies of my important files and projects in sync across multiple devices so I can work offline.

Used Tailscale for private, encrypted access to Proxmox, my NAS, other services and the backup server.

## Backing up the backup server

![The backup server’s operating system and datastore travel off-site as separate encrypted copies. I restore both in an isolated VM.](/images/home-server/home-server-backup-flow.svg)
[View the backup and restore diagram at full size](/images/home-server/home-server-backup-flow.svg)

I run Proxmox Backup Server in a second VM to back up my NAS and containers. Two virtual machines still share one very physical PC, though. Some of my files even share a hard drive with their local backups.

For off-site backups, I use a systemd timer to run a script that shuts down the backup VM, takes a ZFS snapshot of its datastore and starts the VM back up. That way I don’t have to leave it offline while restic and rclone send an encrypted copy to Google Drive.

Set up pruning jobs to clear out old snapshots while keeping daily, weekly and monthly copies of my files. Proxmox Backup Server runs garbage collection daily to reclaim unused space.

## Testing the off-site backups

I restored the backup server’s operating system and its entire datastore separately from Google Drive. I booted the restored server in an isolated VM and used it to verify the snapshots of my NAS. I also tested restores for my other VMs and LXCs.

Checked the Proxmox host configuration archive against its saved checksum and opened files I’d restored from the separate file backups to make sure the contents were intact.

## Monitoring and alerts

![On the Proxmox host, systemd services check Grafana and Beszel. Beszel runs in the Node-Wide Monitoring LXC and also watches the Host Monitoring LXC running Prometheus and Grafana. Grafana has host alert rules, Beszel sends Discord and Gmail alerts, and backup notifications arrive by email.](/images/home-server/home-server-monitoring.svg)
[View the monitoring and alerts diagram at full size](/images/home-server/home-server-monitoring.svg)

If I can’t reach a service, I want to know whether it went down or the whole server did.

Prometheus and Grafana run together in one LXC. I picked them partly because they’re widely used and I expect them to be around for a while. Prometheus collects metrics from the host so I can use my Grafana dashboards to see how CPU, memory and storage usage changed leading up to an outage.

Meanwhile, Beszel runs in a separate LXC to monitor the host, VMs and containers, including the one running Prometheus and Grafana.

Set up Grafana alert rules for the host, email notifications for backups and Discord and Gmail alerts through Beszel. Beszel can even alert you when individual systemd services fail without a lot of hassle. Give it a try!

I also use systemd services on the host itself to check on Grafana and Beszel for a little extra redundancy given my current hardware limitations.

## Future Plans

I’d like to gradually move away from subscription-based services and start hosting more of them myself, within reason, of course.

Also, I want to move over to proper server hardware and a rackmount chassis once prices become a little more reasonable. I’d like to get a compact, adjustable server rack with lockable caster wheels and an uninterruptible power supply (UPS) for what’ll eventually be the most important node in my home lab cluster.

I’d also like to add a network KVM so I can see what’s on the server’s screen and use the keyboard and mouse remotely, even if Proxmox won’t boot.

[All projects →](/projects/)
