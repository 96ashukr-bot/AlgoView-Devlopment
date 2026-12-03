# AlgoView pending order timeout rollout

The patch captures the changes deployed on 3 December 2026. It requires the deployed AlgoView baseline with the pending order timeout monitor, migration 0032, the Celery tasks, and the dedicated worker unit. GitHub main lacks that baseline.

Set PENDING_ORDER_TIMEOUT_ENABLED=true and PENDING_ORDER_TIMEOUT_START_AT to an ISO 8601 timestamp with a timezone. Enable the existing sparkbridge-pending-order-timeout service and restart Celery beat and the dashboard API. Verify discovery runs every five seconds.
