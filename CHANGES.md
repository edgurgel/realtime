# Fix: Tenant Updates Now Picked Up by WorkerSupervisor

## Problem
The `Extensions.PostgresCdcRls.WorkerSupervisor` module expected to receive all tenant information upfront and pass it through to child processes. When tenant information changed in the cache, these changes were not picked up by running processes.

## Solution
Modified all child processes in the WorkerSupervisor supervision tree to fetch tenant information from `Realtime.Tenants.Cache` when they need to connect to the database, instead of using static configuration passed at startup.

## Changes Made

### 1. ReplicationPoller (`lib/extensions/postgres_cdc_rls/replication_poller.ex`)
- Modified `handle_continue({:connect, _args}, state)` to fetch tenant from cache
- Changed from `Database.from_settings(args, "realtime_rls")` to `Database.from_tenant(tenant, "realtime_rls")`
- This ensures fresh tenant data is used when establishing database connections

### 2. SubscriptionManager (`lib/extensions/postgres_cdc_rls/subscription_manager.ex`)
- Modified `handle_continue({:connect, args}, _)` to fetch tenant from cache
- Changed from `Database.from_settings(args, "realtime_subscription_manager")` to `Database.from_tenant(tenant, "realtime_subscription_manager")`
- Changed from `Database.from_settings(args, "realtime_subscription_manager_pub")` to `Database.from_tenant(tenant, "realtime_subscription_manager_pub")`
- Ensures both database connections use current tenant configuration

### 3. SubscriptionsChecker (`lib/extensions/postgres_cdc_rls/subscriptions_checker.ex`)
- Modified `handle_continue({:connect, args}, _)` to fetch tenant from cache
- Changed from `Database.from_settings(args, "realtime_subscription_checker")` to `Database.from_tenant(tenant, "realtime_subscription_checker")`
- Ensures subscription checker uses current tenant configuration

## Impact
- **Existing Tests**: All existing tests should continue to pass as they use `Containers.checkout_tenant()` which populates the tenant cache
- **Runtime Behavior**: Processes now fetch fresh tenant configuration from the cache when connecting, picking up any tenant updates
- **Backward Compatibility**: No breaking changes to the public API

## Testing
The following test files cover the modified modules:
- `test/realtime/extensions/cdc_rls/replication_poller_test.exs`
- `test/realtime/extensions/cdc_rls/subscription_manager_test.exs`
- `test/realtime/extensions/cdc_rls/subscriptions_checker_test.exs`
- `test/realtime/extensions/cdc_rls/cdc_rls_test.exs`
- `test/integration/rt_channel_test.exs`

All tests should pass with these changes as they rely on the tenant being in the cache via `Containers.checkout_tenant()`.
