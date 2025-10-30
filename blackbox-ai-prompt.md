# Enterprise Cloud Provider Backend API System - Complete Implementation Prompt

## Project Overview
Generate a complete, production-ready enterprise-grade cloud provider backend API system similar to DigitalOcean, Hetzner, or AWS Lightsail. This is a critical, complex system requiring meticulous attention to detail, scalability, security, and maintainability.

## Critical Requirements
- **Tech Stack**: Node.js with Express.js, MySQL database
- **Architecture**: Microservices-based with event-driven patterns
- **Project Root**: All code must be contained within `api.serveratech.cloud/` directory
- **Code Quality**: Production-ready, fully commented, with error handling, validation, and logging
- **Security**: Enterprise-grade security with authentication, authorization, encryption, and audit trails
- **Scalability**: Design for horizontal scaling and high availability
- **Documentation**: Include inline comments, API documentation, and README files

---

## Complete Project Structure

```
api.serveratech.cloud/
│
├── package.json
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
├── ecosystem.config.js (PM2 configuration)
│
├── src/
│   ├── index.js                          # Main application entry point
│   ├── app.js                            # Express app configuration
│   │
│   ├── config/
│   │   ├── database.js                   # MySQL connection configuration
│   │   ├── redis.js                      # Redis connection for caching/sessions
│   │   ├── kafka.js                      # Kafka event bus configuration
│   │   ├── environment.js                # Environment variables management
│   │   ├── cors.js                       # CORS configuration
│   │   └── security.js                   # Security headers, rate limiting configs
│   │
│   ├── core/
│   │   ├── iam/                          # Identity & Access Management Module
│   │   │   ├── controllers/
│   │   │   │   ├── auth.controller.js    # Authentication endpoints
│   │   │   │   ├── user.controller.js    # User management
│   │   │   │   ├── role.controller.js    # Role management (RBAC)
│   │   │   │   ├── permission.controller.js
│   │   │   │   ├── oauth.controller.js   # OAuth2 flow handlers
│   │   │   │   ├── sso.controller.js     # Single Sign-On integration
│   │   │   │   └── apikey.controller.js  # API key management per project
│   │   │   ├── services/
│   │   │   │   ├── auth.service.js       # Authentication business logic
│   │   │   │   ├── jwt.service.js        # JWT token generation/validation
│   │   │   │   ├── oauth.service.js      # OAuth2 provider logic
│   │   │   │   ├── rbac.service.js       # Role-based access control logic
│   │   │   │   ├── session.service.js    # Session management
│   │   │   │   └── 2fa.service.js        # Two-factor authentication
│   │   │   ├── models/
│   │   │   │   ├── user.model.js
│   │   │   │   ├── role.model.js
│   │   │   │   ├── permission.model.js
│   │   │   │   ├── oauth-client.model.js
│   │   │   │   └── api-key.model.js
│   │   │   ├── middlewares/
│   │   │   │   ├── authenticate.js       # JWT verification middleware
│   │   │   │   ├── authorize.js          # Permission checking middleware
│   │   │   │   ├── rate-limit.js         # API rate limiting
│   │   │   │   └── tenant-isolation.js   # Multi-tenancy isolation
│   │   │   ├── validators/
│   │   │   │   ├── auth.validator.js
│   │   │   │   └── user.validator.js
│   │   │   └── routes.js
│   │   │
│   │   ├── billing/                      # Billing & Subscription Engine
│   │   │   ├── controllers/
│   │   │   │   ├── invoice.controller.js
│   │   │   │   ├── subscription.controller.js
│   │   │   │   ├── payment.controller.js
│   │   │   │   ├── pricing.controller.js
│   │   │   │   ├── balance.controller.js
│   │   │   │   └── tax.controller.js
│   │   │   ├── services/
│   │   │   │   ├── invoice.service.js    # Invoice generation & management
│   │   │   │   ├── subscription.service.js # Subscription lifecycle
│   │   │   │   ├── payment.service.js    # Payment processing
│   │   │   │   ├── pricing.service.js    # Tier pricing, volume discounts
│   │   │   │   ├── balance.service.js    # Global balance, auto top-up
│   │   │   │   ├── tax.service.js        # Tax calculation engine
│   │   │   │   ├── currency.service.js   # Multi-currency support
│   │   │   │   └── billing-cycle.service.js
│   │   │   ├── models/
│   │   │   │   ├── invoice.model.js
│   │   │   │   ├── subscription.model.js
│   │   │   │   ├── payment.model.js
│   │   │   │   ├── pricing-tier.model.js
│   │   │   │   ├── balance.model.js
│   │   │   │   └── transaction.model.js
│   │   │   ├── integrations/
│   │   │   │   ├── stripe.integration.js
│   │   │   │   ├── paypal.integration.js
│   │   │   │   └── bank-transfer.integration.js
│   │   │   └── routes.js
│   │   │
│   │   ├── compute/                      # Compute Orchestration Service
│   │   │   ├── controllers/
│   │   │   │   ├── instance.controller.js # VPS/VM instance management
│   │   │   │   ├── lifecycle.controller.js # Start/stop/reboot/suspend
│   │   │   │   ├── resize.controller.js   # Instance resizing
│   │   │   │   ├── migration.controller.js # Live migration between nodes
│   │   │   │   ├── snapshot.controller.js
│   │   │   │   ├── rebuild.controller.js
│   │   │   │   └── console.controller.js  # VNC/Console access
│   │   │   ├── services/
│   │   │   │   ├── orchestrator.service.js # Main orchestration logic
│   │   │   │   ├── scheduler.service.js   # VM placement scheduler
│   │   │   │   ├── provisioning.service.js # VM provisioning
│   │   │   │   ├── lifecycle.service.js   # Lifecycle management
│   │   │   │   ├── autoscaling.service.js # Horizontal/vertical autoscaling
│   │   │   │   ├── ha.service.js          # High availability management
│   │   │   │   └── resource-pool.service.js
│   │   │   ├── models/
│   │   │   │   ├── instance.model.js
│   │   │   │   ├── flavor.model.js        # Instance types/sizes
│   │   │   │   └── compute-resource.model.js
│   │   │   ├── hypervisor-adapters/
│   │   │   │   ├── proxmox.adapter.js     # Proxmox VE API integration
│   │   │   │   ├── kvm.adapter.js         # Libvirt/KVM integration
│   │   │   │   └── adapter.interface.js   # Common adapter interface
│   │   │   └── routes.js
│   │   │
│   │   ├── product-catalog/              # Product Catalog Service
│   │   │   ├── controllers/
│   │   │   │   ├── product.controller.js
│   │   │   │   └── category.controller.js
│   │   │   ├── services/
│   │   │   │   ├── catalog.service.js
│   │   │   │   └── availability.service.js
│   │   │   ├── models/
│   │   │   │   ├── product.model.js
│   │   │   │   ├── category.model.js
│   │   │   │   └── product-feature.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── organization/                 # Organization & Project Service
│   │   │   ├── controllers/
│   │   │   │   ├── organization.controller.js
│   │   │   │   ├── project.controller.js
│   │   │   │   ├── team.controller.js
│   │   │   │   └── quota.controller.js
│   │   │   ├── services/
│   │   │   │   ├── organization.service.js
│   │   │   │   ├── project.service.js
│   │   │   │   ├── team.service.js
│   │   │   │   └── quota.service.js       # Per-org quota management
│   │   │   ├── models/
│   │   │   │   ├── organization.model.js
│   │   │   │   ├── project.model.js
│   │   │   │   ├── team-member.model.js
│   │   │   │   └── quota.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── network/                      # Network Service
│   │   │   ├── controllers/
│   │   │   │   ├── vlan.controller.js
│   │   │   │   ├── floating-ip.controller.js
│   │   │   │   ├── firewall.controller.js
│   │   │   │   ├── reverse-dns.controller.js
│   │   │   │   ├── vpn.controller.js
│   │   │   │   └── load-balancer.controller.js
│   │   │   ├── services/
│   │   │   │   ├── vlan.service.js
│   │   │   │   ├── floating-ip.service.js
│   │   │   │   ├── firewall.service.js
│   │   │   │   ├── dns.service.js
│   │   │   │   ├── nat.service.js
│   │   │   │   └── vpn.service.js
│   │   │   ├── models/
│   │   │   │   ├── network.model.js
│   │   │   │   ├── floating-ip.model.js
│   │   │   │   ├── firewall-rule.model.js
│   │   │   │   └── vpn-gateway.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── storage/                      # Storage Service
│   │   │   ├── controllers/
│   │   │   │   ├── volume.controller.js   # Block storage
│   │   │   │   ├── object-storage.controller.js # S3-compatible
│   │   │   │   ├── snapshot.controller.js
│   │   │   │   └── backup.controller.js
│   │   │   ├── services/
│   │   │   │   ├── block-storage.service.js
│   │   │   │   ├── object-storage.service.js
│   │   │   │   ├── snapshot.service.js
│   │   │   │   ├── backup.service.js
│   │   │   │   └── replication.service.js
│   │   │   ├── models/
│   │   │   │   ├── volume.model.js
│   │   │   │   ├── bucket.model.js
│   │   │   │   ├── snapshot.model.js
│   │   │   │   └── backup.model.js
│   │   │   ├── adapters/
│   │   │   │   ├── ceph.adapter.js
│   │   │   │   ├── zfs.adapter.js
│   │   │   │   └── s3.adapter.js
│   │   │   └── routes.js
│   │   │
│   │   ├── monitoring/                   # Monitoring & Telemetry Service
│   │   │   ├── controllers/
│   │   │   │   ├── metrics.controller.js
│   │   │   │   ├── alerts.controller.js
│   │   │   │   └── uptime.controller.js
│   │   │   ├── services/
│   │   │   │   ├── metrics-collector.service.js
│   │   │   │   ├── alert.service.js
│   │   │   │   ├── notification.service.js
│   │   │   │   ├── uptime.service.js
│   │   │   │   └── sla.service.js         # SLA tracking
│   │   │   ├── models/
│   │   │   │   ├── metric.model.js
│   │   │   │   ├── alert-rule.model.js
│   │   │   │   └── uptime-record.model.js
│   │   │   ├── integrations/
│   │   │   │   ├── prometheus.integration.js
│   │   │   │   └── telegraf.integration.js
│   │   │   └── routes.js
│   │   │
│   │   ├── security/                     # Security & Compliance Service
│   │   │   ├── controllers/
│   │   │   │   ├── audit.controller.js
│   │   │   │   ├── compliance.controller.js
│   │   │   │   └── security-policy.controller.js
│   │   │   ├── services/
│   │   │   │   ├── audit-log.service.js
│   │   │   │   ├── compliance.service.js  # GDPR, ISO compliance
│   │   │   │   ├── password-policy.service.js
│   │   │   │   ├── session-control.service.js
│   │   │   │   └── encryption.service.js
│   │   │   ├── models/
│   │   │   │   ├── audit-log.model.js
│   │   │   │   └── security-event.model.js
│   │   │   └── routes.js
│   │   │
│   │   └── policy/                       # Policy Engine
│   │       ├── controllers/
│   │       │   └── policy.controller.js
│   │       ├── services/
│   │       │   ├── policy.service.js
│   │       │   ├── quota-policy.service.js
│   │       │   ├── usage-limit.service.js
│   │       │   └── pricing-policy.service.js
│   │       ├── models/
│   │       │   └── policy.model.js
│   │       ├── rules/
│   │       │   ├── quota.rules.js
│   │       │   ├── permission.rules.js
│   │       │   └── pricing.rules.js
│   │       └── routes.js
│   │
│   ├── infrastructure/                   # Infrastructure Control Plane
│   │   ├── node-management/
│   │   │   ├── controllers/
│   │   │   │   ├── node.controller.js
│   │   │   │   └── capacity.controller.js
│   │   │   ├── services/
│   │   │   │   ├── node-registration.service.js
│   │   │   │   ├── health-check.service.js
│   │   │   │   ├── capacity-metrics.service.js
│   │   │   │   └── auto-scheduler.service.js # VM placement scheduling
│   │   │   ├── models/
│   │   │   │   ├── node.model.js
│   │   │   │   └── node-capacity.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── region-management/
│   │   │   ├── controllers/
│   │   │   │   ├── region.controller.js
│   │   │   │   └── availability-zone.controller.js
│   │   │   ├── services/
│   │   │   │   ├── region.service.js
│   │   │   │   ├── latency-monitor.service.js
│   │   │   │   └── failover.service.js
│   │   │   ├── models/
│   │   │   │   ├── region.model.js
│   │   │   │   └── availability-zone.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── provisioning/
│   │   │   ├── controllers/
│   │   │   │   └── provisioning.controller.js
│   │   │   ├── services/
│   │   │   │   ├── provisioning-orchestrator.service.js
│   │   │   │   ├── state-machine.service.js
│   │   │   │   └── rollback.service.js    # Rollback on failure
│   │   │   ├── models/
│   │   │   │   ├── provisioning-request.model.js
│   │   │   │   └── provisioning-state.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── job-queue/
│   │   │   ├── workers/
│   │   │   │   ├── backup.worker.js
│   │   │   │   ├── reinstall.worker.js
│   │   │   │   ├── suspend.worker.js
│   │   │   │   ├── email.worker.js
│   │   │   │   └── webhook.worker.js
│   │   │   ├── services/
│   │   │   │   ├── job-queue.service.js
│   │   │   │   └── job-processor.service.js
│   │   │   └── models/
│   │   │       └── job.model.js
│   │   │
│   │   ├── template-management/
│   │   │   ├── controllers/
│   │   │   │   ├── template.controller.js
│   │   │   │   └── os-image.controller.js
│   │   │   ├── services/
│   │   │   │   ├── template.service.js
│   │   │   │   ├── cloud-init.service.js
│   │   │   │   └── image-builder.service.js
│   │   │   ├── models/
│   │   │   │   ├── template.model.js
│   │   │   │   └── os-image.model.js
│   │   │   └── routes.js
│   │   │
│   │   └── integration-hub/
│   │       ├── controllers/
│   │       │   └── integration.controller.js
│   │       ├── services/
│   │       │   └── plugin-manager.service.js
│   │       ├── plugins/
│   │       │   ├── dns-provider.plugin.js
│   │       │   ├── ssl-provider.plugin.js
│   │       │   ├── payment-gateway.plugin.js
│   │       │   ├── email-provider.plugin.js
│   │       │   ├── backup-provider.plugin.js
│   │       │   └── cdn-provider.plugin.js
│   │       └── routes.js
│   │
│   ├── observability/                    # Observability & Intelligence Layer
│   │   ├── telemetry/
│   │   │   ├── controllers/
│   │   │   │   └── telemetry.controller.js
│   │   │   ├── services/
│   │   │   │   ├── collector.service.js   # Collect CPU, RAM, I/O, Network
│   │   │   │   └── aggregator.service.js
│   │   │   ├── agents/
│   │   │   │   └── node-agent.js          # Agent script for nodes
│   │   │   └── routes.js
│   │   │
│   │   ├── autoscaling/
│   │   │   ├── controllers/
│   │   │   │   └── autoscaling.controller.js
│   │   │   ├── services/
│   │   │   │   ├── autoscaling-engine.service.js
│   │   │   │   └── load-monitor.service.js
│   │   │   └── routes.js
│   │   │
│   │   ├── cost-analysis/
│   │   │   ├── controllers/
│   │   │   │   ├── cost.controller.js
│   │   │   │   └── forecast.controller.js
│   │   │   ├── services/
│   │   │   │   ├── cost-calculator.service.js
│   │   │   │   ├── forecast.service.js
│   │   │   │   └── optimization.service.js
│   │   │   └── routes.js
│   │   │
│   │   ├── recommendation/
│   │   │   ├── controllers/
│   │   │   │   └── recommendation.controller.js
│   │   │   ├── services/
│   │   │   │   ├── recommendation-engine.service.js
│   │   │   │   └── usage-pattern-analyzer.service.js
│   │   │   └── routes.js
│   │   │
│   │   ├── anomaly-detection/
│   │   │   ├── controllers/
│   │   │   │   └── anomaly.controller.js
│   │   │   ├── services/
│   │   │   │   ├── anomaly-detector.service.js
│   │   │   │   ├── abuse-detector.service.js
│   │   │   │   └── ddos-detector.service.js
│   │   │   └── routes.js
│   │   │
│   │   └── notification/
│   │       ├── controllers/
│   │       │   └── notification.controller.js
│   │       ├── services/
│   │       │   ├── notification.service.js
│   │       │   ├── event-bus.service.js   # Kafka/NATS integration
│   │       │   └── template.service.js
│   │       ├── channels/
│   │       │   ├── email.channel.js
│   │       │   ├── telegram.channel.js
│   │       │   ├── discord.channel.js
│   │       │   └── webhook.channel.js
│   │       └── routes.js
│   │
│   ├── developer/                        # Developer & Ecosystem Layer
│   │   ├── api-gateway/
│   │   │   ├── gateway.js                 # Main API gateway entry
│   │   │   ├── rate-limiter.js
│   │   │   ├── request-validator.js
│   │   │   └── response-formatter.js
│   │   │
│   │   ├── graphql/
│   │   │   ├── schema.js                  # GraphQL schema definition
│   │   │   ├── resolvers/
│   │   │   │   ├── user.resolver.js
│   │   │   │   ├── instance.resolver.js
│   │   │   │   └── billing.resolver.js
│   │   │   └── index.js
│   │   │
│   │   ├── grpc/
│   │   │   ├── protos/                    # Protocol buffer definitions
│   │   │   │   ├── compute.proto
│   │   │   │   ├── storage.proto
│   │   │   │   └── network.proto
│   │   │   └── services/
│   │   │       ├── compute.grpc.js
│   │   │       ├── storage.grpc.js
│   │   │       └── network.grpc.js
│   │   │
│   │   ├── webhooks/
│   │   │   ├── controllers/
│   │   │   │   └── webhook.controller.js
│   │   │   ├── services/
│   │   │   │   ├── webhook.service.js
│   │   │   │   ├── event-subscription.service.js
│   │   │   │   └── webhook-dispatcher.service.js
│   │   │   ├── models/
│   │   │   │   └── webhook.model.js
│   │   │   └── routes.js
│   │   │
│   │   └── sdk-generator/
│   │       ├── templates/
│   │       │   ├── nodejs.template.js
│   │       │   ├── python.template.py
│   │       │   ├── go.template.go
│   │       │   └── php.template.php
│   │       └── generator.service.js
│   │
│   ├── automation/                       # Automation & Lifecycle Layer
│   │   ├── scheduler/
│   │   │   ├── controllers/
│   │   │   │   └── schedule.controller.js
│   │   │   ├── services/
│   │   │   │   ├── cron.service.js
│   │   │   │   └── scheduler.service.js
│   │   │   ├── jobs/
│   │   │   │   ├── suspend-overdue.job.js
│   │   │   │   ├── invoice-renewal.job.js
│   │   │   │   ├── snapshot-rotation.job.js
│   │   │   │   └── cleanup.job.js
│   │   │   └── routes.js
│   │   │
│   │   ├── backup/
│   │   │   ├── controllers/
│   │   │   │   └── backup.controller.js
│   │   │   ├── services/
│   │   │   │   ├── backup-manager.service.js
│   │   │   │   ├── incremental-backup.service.js
│   │   │   │   ├── retention.service.js
│   │   │   │   └── restore.service.js
│   │   │   ├── models/
│   │   │   │   └── backup-policy.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── garbage-collector/
│   │   │   ├── services/
│   │   │   │   ├── garbage-collector.service.js
│   │   │   │   └── orphaned-resource.service.js
│   │   │   └── jobs/
│   │   │       └── cleanup.job.js
│   │   │
│   │   └── reconciliation/
│   │       ├── services/
│   │       │   ├── reconciliation.service.js
│   │       │   └── consistency-checker.service.js
│   │       └── jobs/
│   │           └── reconcile.job.js
│   │
│   ├── governance/                       # Platform Governance & Meta Services
│   │   ├── audit/
│   │   │   ├── controllers/
│   │   │   │   └── audit.controller.js
│   │   │   ├── services/
│   │   │   │   ├── audit-log.service.js
│   │   │   │   └── activity-tracker.service.js
│   │   │   ├── models/
│   │   │   │   └── audit-entry.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── quota/
│   │   │   ├── controllers/
│   │   │   │   └── quota.controller.js
│   │   │   ├── services/
│   │   │   │   ├── quota-manager.service.js
│   │   │   │   └── limit-enforcer.service.js
│   │   │   ├── models/
│   │   │   │   └── quota-limit.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── license/
│   │   │   ├── controllers/
│   │   │   │   └── license.controller.js
│   │   │   ├── services/
│   │   │   │   ├── license-manager.service.js
│   │   │   │   └── compliance-checker.service.js
│   │   │   ├── models/
│   │   │   │   └── license.model.js
│   │   │   └── routes.js
│   │   │
│   │   ├── status/
│   │   │   ├── controllers/
│   │   │   │   ├── status.controller.js
│   │   │   │   └── incident.controller.js
│   │   │   ├── services/
│   │   │   │   ├── status-page.service.js
│   │   │   │   └── incident-manager.service.js
│   │   │   ├── models/
│   │   │   │   └── incident.model.js
│   │   │   └── routes.js
│   │   │
│   │   └── federation/
│   │       ├── services/
│   │       │   ├── federation.service.js
│   │       │   └── sync.service.js         # Multi-region sync
│   │       └── routes.js
│   │
│   ├── ai/                               # AI/Smart Layer
│   │   ├── aiops/
│   │   │   ├── controllers/
│   │   │   │   └── aiops.controller.js
│   │   │   ├── services/
│   │   │   │   ├── aiops-engine.service.js
│   │   │   │   ├── log-analyzer.service.js
│   │   │   │   └── error-predictor.service.js
│   │   │   └── routes.js
│   │   │
│   │   ├── predictive-autoscale/
│   │   │   ├── services/
│   │   │   │   ├── prediction.service.js
│   │   │   │   └── historical-analyzer.service.js
│   │   │   └── models/
│   │   │       └── prediction.model.js
│   │   │
│   │   ├── intelligent-routing/
│   │   │   ├── services/
│   │   │   │   ├── ticket-router.service.js
│   │   │   │   └── classification.service.js
│   │   │   └── routes.js
│   │   │
│   │   └── usage-forecast/
│   │       ├── services/
│   │       │   ├── forecast-engine.service.js
│   │       │   └── upsell-recommender.service.js
│   │       └── routes.js
│   │
│   ├── shared/                           # Shared utilities and common code
│   │   ├── utils/
│   │   │   ├── logger.js                  # Winston/Pino logger
│   │   │   ├── response.js                # Standardized API responses
│   │   │   ├── error-handler.js           # Centralized error handling
│   │   │   ├── validator.js               # Input validation helpers
│   │   │   ├── crypto.js                  # Encryption/hashing utilities
│   │   │   ├── date.js                    # Date formatting utilities
│   │   │   └── pagination.js              # Pagination helpers
│   │   │
│   │   ├── middlewares/
│   │   │   ├── error.middleware.js        # Global error handler
│   │   │   ├── request-logger.middleware.js
│   │   │   ├── cors.middleware.js
│   │   │   ├── helmet.middleware.js       # Security headers
│   │   │   ├── compression.middleware.js
│   │   │   └── timeout.middleware.js
│   │   │
│   │   ├── constants/
│   │   │   ├── http-status.js
│   │   │   ├── error-codes.js
│   │   │   ├── events.js                  # Event type constants
│   │   │   └── roles.js                   # Role definitions
│   │   │
│   │   └── database/
│   │       ├── migrations/                # Database migrations
│   │       │   ├── 001_create_users_table.js
│   │       │   ├── 002_create_organizations_table.js
│   │       │   ├── 003_create_instances_table.js
│   │       │   └── ...
│   │       ├── seeds/                     # Database seeders
│   │       │   ├── 001_admin_user.js
│   │       │   ├── 002_default_roles.js
│   │       │   └── 003_product_catalog.js
│   │       └── connection.js              # Database connection pool
│   │
│   └── routes/                           # Main route aggregator
│       └── index.js                       # Aggregate all module routes
│
├── docs/                                 # Documentation
│   ├── api/
│   │   ├── openapi.yaml                   # OpenAPI/Swagger specification
│   │   ├── postman-collection.json
│   │   └── api-reference.md
│   ├── architecture/
│   │   ├── system-design.md
│   │   ├── data-flow.md
│   │   ├── security-model.md
│   │   └── deployment.md
│   ├── guides/
│   │   ├── getting-started.md
│   │   ├── authentication.md
│   │   ├── rate-limiting.md
│   │   └── webhooks.md
│   └── diagrams/
│       ├── architecture.png
│       └── database-schema.png
│
├── tests/                                # Test suite
│   ├── unit/
│   │   ├── core/
│   │   │   ├── iam/
│   │   │   ├── billing/
│   │   │   └── compute/
│   │   └── shared/
│   ├── integration/
│   │   ├── api/
│   │   └── database/
│   ├── e2e/
│   │   └── scenarios/
│   └── fixtures/
│       └── test-data.js
│
├── scripts/                              # Utility scripts
│   ├── setup.js                           # Initial setup script
│   ├── migrate.js                         # Run migrations
│   ├── seed.js                            # Seed database
│   ├── generate-docs.js                   # Generate API documentation
│   └── deploy.js                          # Deployment script
│
└── infrastructure/                       # Infrastructure as Code
    ├── docker/
    │   ├── Dockerfile
    │   ├── Dockerfile.dev
    │   └── nginx.conf
    ├── kubernetes/
    │   ├── deployments/
    │   ├── services/
    │   └── configmaps/
    └── terraform/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

---

## Detailed Implementation Requirements

### 1. Core System Layer

#### 1.1 Identity & Access Management (IAM)
**Purpose**: Enterprise-grade authentication, authorization, and user management with multi-tenancy support.

**Key Features**:
- JWT-based authentication with refresh token rotation
- OAuth2 server implementation (authorization code, client credentials, implicit flows)
- Single Sign-On (SSO) integration with SAML 2.0 and OpenID Connect
- Role-Based Access Control (RBAC) with hierarchical permissions
- API key management per project with scopes and rate limits
- Multi-tenancy with complete data isolation
- Two-Factor Authentication (TOTP, SMS, Email)
- Session management with configurable timeout and concurrent session limits
- Password policies (complexity, expiration, history)
- Account lockout after failed login attempts

**Implementation Details**:
```javascript
// Example: auth.service.js structure
class AuthService {
  async register(userData) {
    // 1. Validate input
    // 2. Hash password with bcrypt (salt rounds: 12)
    // 3. Create user in database
    // 4. Generate email verification token
    // 5. Send verification email
    // 6. Return user object (without password)
  }
  
  async login(email, password) {
    // 1. Find user by email
    // 2. Check account status (active, suspended, locked)
    // 3. Verify password
    // 4. Check 2FA requirement
    // 5. Generate JWT access token (15min) and refresh token (7d)
    // 6. Log login event
    // 7. Return tokens and user info
  }
  
  async validateToken(token) {
    // 1. Verify JWT signature
    // 2. Check expiration
    // 3. Check token blacklist (for logout)
    // 4. Load user permissions
    // 5. Return decoded payload with permissions
  }
  
  async refreshToken(refreshToken) {
    // 1. Verify refresh token
    // 2. Generate new access token
    // 3. Rotate refresh token
    // 4. Return new tokens
  }
}
```

**Database Tables**:
- `users` (id, email, password_hash, first_name, last_name, status, email_verified_at, created_at, updated_at)
- `roles` (id, name, description, is_system, created_at)
- `permissions` (id, name, resource, action, description)
- `role_permissions` (role_id, permission_id)
- `user_roles` (user_id, role_id, organization_id)
- `oauth_clients` (id, client_id, client_secret, redirect_uris, grant_types, scope)
- `oauth_access_tokens` (id, client_id, user_id, token, scopes, expires_at)
- `api_keys` (id, project_id, key_hash, name, scopes, rate_limit, last_used_at, expires_at)
- `sessions` (id, user_id, token, ip_address, user_agent, last_activity, expires_at)
- `two_factor_auth` (id, user_id, secret, backup_codes, enabled_at)

---

#### 1.2 Billing & Subscription Engine
**Purpose**: Comprehensive billing system with multiple pricing models, payment processing, and financial reporting.

**Key Features**:
- Flexible pricing models: hourly, monthly, usage-based, tiered, volume discounts
- Global balance system with auto top-up
- Multi-currency support with real-time exchange rates
- Automated invoice generation with PDF export
- Tax calculation engine (VAT, GST, sales tax by region)
- Payment method management (credit card, PayPal, bank transfer, crypto)
- Billing cycles: hourly, daily, monthly, annual
- Proration for mid-cycle changes
- Credit notes and refunds
- Payment retry logic with exponential backoff
- Subscription lifecycle management (trial, active, past_due, cancelled)
- Dunning management for failed payments

**Implementation Details**:
```javascript
// Example: billing.service.js structure
class BillingService {
  async createInvoice(organizationId, billingPeriod) {
    // 1. Fetch all billable resources for period
    // 2. Calculate usage charges
    // 3. Apply pricing tiers and discounts
    // 4. Calculate taxes based on organization location
    // 5. Create invoice record
    // 6. Generate PDF invoice
    // 7. Send invoice email
    // 8. Update organization balance
    // 9. Process auto-payment if enabled
  }
  
  async processPayment(invoiceId, paymentMethodId) {
    // 1. Load invoice and validate status
    // 2. Load payment method
    // 3. Calculate total with taxes
    // 4. Process payment via provider (Stripe/PayPal)
    // 5. Handle payment webhooks
    // 6. Update invoice status
    // 7. Update balance
    // 8. Send payment confirmation
    // 9. Emit payment.success event
  }
  
  async calculateResourceCost(resourceType, usage, billingCycle) {
    // 1. Load pricing for resource type
    // 2. Apply volume discounts
    // 3. Calculate based on billing cycle
    // 4. Return itemized cost breakdown
  }
  
  async autoTopUp(organizationId) {
    // 1. Check if balance below threshold
    // 2. Load auto top-up settings
    // 3. Calculate top-up amount
    // 4. Process payment
    // 5. Add balance credit
    // 6. Send notification
  }
}
```

**Database Tables**:
- `organizations` (id, name, balance, currency, tax_id, billing_email, auto_topup_enabled, topup_threshold, topup_amount)
- `invoices` (id, organization_id, invoice_number, billing_period_start, billing_period_end, subtotal, tax_amount, total, status, due_date, paid_at)
- `invoice_items` (id, invoice_id, description, resource_type, resource_id, quantity, unit_price, amount)
- `payments` (id, invoice_id, organization_id, amount, currency, payment_method, transaction_id, status, processed_at)
- `payment_methods` (id, organization_id, type, provider, last4, expiry_month, expiry_year, is_default)
- `subscriptions` (id, organization_id, product_id, plan_id, status, trial_ends_at, current_period_start, current_period_end, cancelled_at)
- `pricing_tiers` (id, product_id, min_quantity, max_quantity, unit_price, billing_cycle)
- `balance_transactions` (id, organization_id, type, amount, balance_before, balance_after, description, reference_id, created_at)

---

#### 1.3 Compute Orchestration Service
**Purpose**: Central control system for managing virtual machines across multiple hypervisors and regions.

**Key Features**:
- Multi-hypervisor support (Proxmox VE, KVM/Libvirt, OpenStack)
- Intelligent VM placement based on resource availability
- Live migration between nodes with minimal downtime
- Automated failover and high availability
- Horizontal and vertical scaling
- Snapshot management with point-in-time recovery
- Instance resizing (CPU, RAM, disk)
- Console access (VNC, SPICE, serial)
- Custom metadata and cloud-init integration
- Instance groups and templates
- Resource quotas and limits enforcement

**Implementation Details**:
```javascript
// Example: orchestrator.service.js structure
class ComputeOrchestratorService {
  async createInstance(projectId, instanceConfig) {
    // 1. Validate quota and limits
    // 2. Select optimal node using scheduler
    // 3. Reserve resources on node
    // 4. Create provisioning request
    // 5. Queue provisioning job
    // 6. Return instance object with pending status
    // 7. Track provisioning progress
  }
  
  async selectNode(instanceConfig) {
    // 1. Filter nodes by region and availability zone
    // 2. Check resource availability (CPU, RAM, storage)
    // 3. Calculate node scores based on:
    //    - Available resources
    //    - Current load
    //    - Network latency
    //    - Cost optimization
    // 4. Select highest scoring node
    // 5. Handle node failure scenario
  }
  
  async migrateInstance(instanceId, targetNodeId, liveMigration = true) {
    // 1. Validate instance and target node
    // 2. Check compatibility
    // 3. Reserve resources on target
    // 4. Initiate migration via hypervisor API
    // 5. Monitor migration progress
    // 6. Update instance metadata
    // 7. Release source node resources
    // 8. Send notification on completion
  }
  
  async resizeInstance(instanceId, newFlavorId) {
    // 1. Validate new flavor
    // 2. Check quota
    // 3. Stop instance (if hot-resize not supported)
    // 4. Update resource allocation
    // 5. Start instance
    // 6. Verify successful resize
    // 7. Update billing
  }
}
```

**Hypervisor Adapters**:
Each adapter implements a common interface:
```javascript
class HypervisorAdapter {
  async createVM(nodeId, vmConfig) {}
  async startVM(nodeId, vmId) {}
  async stopVM(nodeId, vmId) {}
  async rebootVM(nodeId, vmId) {}
  async deleteVM(nodeId, vmId) {}
  async getVMStatus(nodeId, vmId) {}
  async getVMMetrics(nodeId, vmId) {}
  async createSnapshot(nodeId, vmId, snapshotName) {}
  async restoreSnapshot(nodeId, vmId, snapshotId) {}
  async migrateVM(sourceNodeId, targetNodeId, vmId) {}
}
```

**Database Tables**:
- `instances` (id, project_id, name, flavor_id, image_id, node_id, status, ip_address, vcpu, ram_mb, disk_gb, hypervisor_id, region_id, created_at)
- `flavors` (id, name, vcpu, ram_mb, disk_gb, network_mbps, price_hourly, is_public)
- `images` (id, name, os_type, os_version, min_disk_gb, min_ram_mb, size_mb, cloud_init_enabled)
- `nodes` (id, region_id, hostname, hypervisor_type, ip_address, vcpu_total, vcpu_allocated, ram_mb_total, ram_mb_allocated, status)
- `instance_actions` (id, instance_id, action, status, started_at, completed_at, error_message)
- `snapshots` (id, instance_id, name, size_mb, status, created_at)

---

### 2. Infrastructure Control Plane

#### 2.1 Node Management Service
**Purpose**: Monitor and manage physical/virtual nodes that host VMs.

**Key Features**:
- Automated node registration and discovery
- Real-time health monitoring (CPU, RAM, disk, network)
- Capacity planning and utilization metrics
- Automatic node evacuation on failure
- Maintenance mode for planned downtime
- Node grouping and labeling
- Resource over-subscription management

**Implementation Details**:
```javascript
class NodeManagementService {
  async registerNode(nodeConfig) {
    // 1. Validate node credentials
    // 2. Probe hypervisor API
    // 3. Collect hardware specs
    // 4. Register in database
    // 5. Start health monitoring
    // 6. Enable for scheduling
  }
  
  async healthCheck(nodeId) {
    // 1. Ping node
    // 2. Check hypervisor service status
    // 3. Collect resource metrics
    // 4. Update database
    // 5. Trigger alerts if unhealthy
    // 6. Auto-evacuate if critical
  }
  
  async calculateCapacity(nodeId) {
    // 1. Get total resources
    // 2. Get allocated resources
    // 3. Calculate available capacity
    // 4. Consider over-subscription ratios
    // 5. Return capacity report
  }
}
```

---

#### 2.2 Job Queue Service
**Purpose**: Asynchronous task processing for long-running operations.

**Key Features**:
- Multiple queue priorities
- Job retry with exponential backoff
- Dead letter queue for failed jobs
- Job scheduling and delayed execution
- Job progress tracking
- Concurrent job execution with worker pools

**Implementation Details**:
```javascript
// Workers for different job types
class BackupWorker {
  async process(job) {
    const { instanceId, backupType } = job.data;
    // 1. Create snapshot
    // 2. Export to storage
    // 3. Verify integrity
    // 4. Update metadata
    // 5. Send notification
  }
}

class ProvisioningWorker {
  async process(job) {
    const { instanceId, nodeId, config } = job.data;
    // 1. Call hypervisor API
    // 2. Configure networking
    // 3. Attach storage
    // 4. Run cloud-init
    // 5. Start instance
    // 6. Update status
  }
}
```

---

### 3. Observability & Intelligence Layer

#### 3.1 Telemetry Collector
**Purpose**: Collect real-time metrics from all resources.

**Implementation**:
```javascript
class TelemetryCollector {
  async collectInstanceMetrics(instanceId) {
    // 1. Query hypervisor for instance metrics
    // 2. Collect: CPU %, RAM usage, disk I/O, network I/O
    // 3. Store in time-series database
    // 4. Trigger alerts if thresholds exceeded
    // 5. Feed data to autoscaling engine
  }
}
```

---

#### 3.2 Anomaly Detection
**Purpose**: Detect unusual patterns and potential security threats.

**Key Features**:
- CPU/RAM spike detection
- DDoS attack detection
- Brute force login detection
- Unusual billing patterns
- Resource abuse detection

---

### 4. Developer & Ecosystem Layer

#### 4.1 Public API Gateway
**Purpose**: Unified API endpoint with authentication, rate limiting, and documentation.

**Features**:
- RESTful API with versioning
- API key authentication
- Rate limiting (per key, per IP, per user)
- Request/response logging
- OpenAPI/Swagger documentation
- API playground
- SDK auto-generation

---

### 5. Security Requirements

**Critical Security Features**:
1. **Encryption**:
   - TLS 1.3 for all API endpoints
   - Encrypt sensitive data at rest (AES-256)
   - Encrypt database backups

2. **Input Validation**:
   - Validate all user inputs
   - Sanitize to prevent SQL injection, XSS
   - Use parameterized queries

3. **Authentication**:
   - JWT with short expiration
   - Refresh token rotation
   - Secure password hashing (bcrypt, 12 rounds)

4. **Authorization**:
   - RBAC enforcement on all endpoints
   - Resource ownership validation
   - API scope validation

5. **Audit Logging**:
   - Log all API requests
   - Log all admin actions
   - Log all security events
   - Immutable audit log storage

---

## Coding Standards & Best Practices

### Code Quality Requirements

1. **Comments**:
   - Every function must have JSDoc comments
   - Complex logic must be explained
   - TODO comments for future improvements

2. **Error Handling**:
   - Try-catch blocks for all async operations
   - Meaningful error messages
   - Error logging with context
   - Never expose internal errors to users

3. **Logging**:
   - Use structured logging (JSON format)
   - Log levels: error, warn, info, debug
   - Include correlation IDs for request tracking

4. **Validation**:
   - Use Joi or similar for schema validation
   - Validate at API boundary
   - Return meaningful validation errors

5. **Database**:
   - Use connection pooling
   - Implement database transactions
   - Use migrations for schema changes
   - Index frequently queried columns

6. **Testing**:
   - Write unit tests for services
   - Write integration tests for APIs
   - Aim for 80%+ code coverage

---

## Environment Configuration

**Required Environment Variables**:
```env
# Application
NODE_ENV=development
PORT=3000
API_VERSION=v1

# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=serveratech_cloud
DB_USER=root
DB_PASSWORD=secret

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# Kafka
KAFKA_BROKERS=localhost:9092
KAFKA_CLIENT_ID=serveratech-api

# JWT
JWT_SECRET=your-secret-key
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# OAuth
OAUTH_AUTHORIZATION_URL=/oauth/authorize
OAUTH_TOKEN_URL=/oauth/token

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=
EMAIL_FROM=noreply@serveratech.cloud

# Payment
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

# Monitoring
PROMETHEUS_PORT=9090
```

---

## API Response Format

**Standard Success Response**:
```json
{
  "success": true,
  "data": { /* response data */ },
  "message": "Operation completed successfully",
  "timestamp": "2025-10-30T10:30:00Z",
  "requestId": "req-uuid-here"
}
```

**Standard Error Response**:
```json
{
  "success": false,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested instance was not found",
    "details": [],
    "timestamp": "2025-10-30T10:30:00Z",
    "requestId": "req-uuid-here"
  }
}
```

---

## Database Design Principles

1. Use UUID for primary keys (security, distribution)
2. Add `created_at`, `updated_at`, `deleted_at` (soft delete) to all tables
3. Index foreign keys
4. Use proper data types (DECIMAL for money, TIMESTAMP for dates)
5. Implement database-level constraints
6. Create database views for complex queries
7. Use stored procedures for complex operations

---

## Critical Implementation Notes

### Phase 1 - Foundation (Must Implement First):
1. Database connection and migrations
2. IAM module (authentication, authorization)
3. API Gateway with rate limiting
4. Logging and error handling
5. Basic CRUD for organizations and projects

### Phase 2 - Core Services:
1. Compute Orchestration Service
2. Billing & Subscription Engine
3. Node Management Service
4. Job Queue Service

### Phase 3 - Advanced Features:
1. Monitoring & Telemetry
2. Autoscaling
3. Cost Analysis
4. Anomaly Detection

### Phase 4 - Developer Tools:
1. GraphQL API
2. Webhooks
3. SDK Generation
4. API Documentation

### Phase 5 - AI/Intelligence:
1. AI Ops Engine
2. Predictive Autoscaling
3. Usage Forecasting
4. Recommendation System

---

## Testing Requirements

**Unit Tests**:
- Test all service methods
- Mock external dependencies
- Test edge cases and error scenarios

**Integration Tests**:
- Test API endpoints end-to-end
- Test database operations
- Test external integrations

**Load Tests**:
- Test API under high concurrency
- Test database query performance
- Identify bottlenecks

---

## Deployment Checklist

Before going to production:
- [ ] All environment variables configured
- [ ] Database migrations run
- [ ] SSL certificates installed
- [ ] Firewall rules configured
- [ ] Monitoring and alerts set up
- [ ] Backup system configured
- [ ] Load balancer configured
- [ ] CDN configured (if applicable)
- [ ] Rate limiting tested
- [ ] Security audit completed
- [ ] Performance testing completed
- [ ] Documentation complete

---

## Success Criteria

The implementation is successful when:
1. All API endpoints return proper responses
2. Authentication and authorization work correctly
3. Database queries are optimized (< 100ms average)
4. API can handle 1000 requests/second
5. Error rate is < 0.1%
6. All critical paths have test coverage > 80%
7. API documentation is complete
8. No security vulnerabilities found
9. System can scale horizontally
10. All background jobs process successfully

---

## Important Reminders

1. **Security First**: Never store passwords in plain text, always validate inputs, use HTTPS
2. **Performance**: Optimize database queries, use caching, implement pagination
3. **Reliability**: Implement retry logic, graceful degradation, circuit breakers
4. **Scalability**: Design for horizontal scaling, use queues for async operations
5. **Maintainability**: Write clean code, add comments, follow conventions
6. **Monitoring**: Log everything important, set up alerts, track metrics
7. **Documentation**: Document all APIs, keep README updated, add examples

---

## Final Instructions for Blackbox AI

Please generate the complete, production-ready code following this specification. The code should be:

1. **Complete**: Every file mentioned in the structure should be created with full implementation
2. **Production-Ready**: Include error handling, validation, logging, security
3. **Well-Commented**: Add JSDoc comments and inline explanations
4. **Tested**: Include example test files for critical modules
5. **Documented**: Create README files for each major module
6. **Consistent**: Follow the same coding style throughout
7. **Secure**: Implement all security best practices
8. **Scalable**: Design for high load and horizontal scaling

Start with Phase 1 (Foundation) and implement each module systematically. Ensure all modules integrate properly through the API Gateway and event bus.

**Critical**: Place all code inside the `api.serveratech.cloud/` directory as specified.
