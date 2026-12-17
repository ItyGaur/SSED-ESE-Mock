# Localhost frontend and lab screenshots

**17 December 2026** · [Lab guide](../../LAB_GUIDE.md) · [Server checks](#server-checks) · [Lab results](#lab-results)

## CampusHub frontend

The current frontend at `http://localhost:8080/` is CampusHub from the separate MSE-2 project. The six ESE verification runs below used TaskFlow.

![CampusHub on localhost port 8080 showing Hack Night, Career Fair and Robotics Demo Day](campushub-frontend.jpg)

## TaskFlow ESE deployment

The [original TaskFlow frontend capture](localhost-frontend.jpg), backend response and VM screenshot were taken while the ESE deployment was running.

### Backend health

Nginx forwarded `http://localhost/health` to the TaskFlow API on the internal Docker network. The API reported `ok` for the service, PostgreSQL and Redis. Port 3000 stayed private.

![API health response with all three status fields set to ok](localhost-health.jpg)

### Ubuntu VM

The second deployment served TaskFlow at `http://192.168.56.187/` on the private VirtualBox network.

![TaskFlow login page served by the Ubuntu VM](vm-frontend.jpg)

## Server checks

This screenshot shows a formatted capture of the Docker, Nginx and HTTP checks collected alongside the TaskFlow browser screenshots. Both health requests returned HTTP 200.

![Compose status, Nginx configuration test, API startup and HTTP responses](server.png)

## Lab results

The following screenshots show the saved output of the original `verify.sh` runs in a log viewer. The six successful checkpoints total **38 checks and 100/100 points**. Each image includes the run ID and the individual checks.

### Lab 1 · Docker Compose and Nginx

![Nine checks passed, 18 of 18 points](lab1.png)

### Lab 2 · Registry and VM deployment

![Five checks passed, 12 of 12 points](lab2.png)

### Lab 3 · Terraform

This run checked the live configuration before teardown.

![Six checks passed, 15 of 15 points](lab3.png)

### Lab 4 · Kubernetes

The controller restored three ready frontend replicas 18 seconds after a pod was deleted.

![Seven checks passed including pod replacement, 20 of 20 points](lab4.png)

### Lab 5 · Helm

The standalone deployment completed its upgrade and rollback. The verifier's separate full-stack installation exceeded its 60-second deadline. This successful retry used one frontend replica and the existing Lab 4 backend.

![Six Helm checks passed, 18 of 18 points](lab5.png)

### Lab 6 · Monitoring

During the incident drill, the backend was stopped and Prometheus still scraped cAdvisor and node-exporter. The incident run used `REQUIRE_FIRING_ALERT=true`.

![Incident check with two healthy scrape targets](incident.png)

After the backend restarted, the alert cleared and all three targets were up. Only the recovery run counts toward the total.

![Five monitoring checks passed after recovery, 17 of 17 points](lab6.png)
