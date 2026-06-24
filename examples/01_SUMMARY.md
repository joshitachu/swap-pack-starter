# Project Summary

## Summary

This integration moves customer orders from the storefront database into the
fulfillment platform. It exists to keep warehouse stock and order status in sync
without manual re-entry.

A scheduled job reads new and changed orders from the source system, normalizes
the line items, and pushes them to the fulfillment API. Acknowledgements are
written back so the storefront can show shipment status.

## Key Components

- `order_sync_job`: scheduled entry point; reads changed orders and drives the
  flow.
- `order_mapper`: normalizes storefront line items into the fulfillment schema.
- `fulfillment_client`: sends mapped orders to the fulfillment API and handles
  retries.
- `status_writer`: writes shipment acknowledgements back to the storefront.

## Evidence Notes

- Retry limits for `fulfillment_client` were not visible in the scanned config.
- The job schedule is referenced but the exact cron expression was not captured.
