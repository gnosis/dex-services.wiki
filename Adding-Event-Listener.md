## Python Event Listener (django-eth-events)

In `event_listener/config/settings.py` (at the bottom), there is a list of existing Events in a global constant ETH_EVENTS. For example, 

```python
{
    'ADDRESSES': [os.environ['SNAPP_CONTRACT_ADDRESS']],
    'EVENT_ABI': load_json_file(abi_file_path('SnappBase.json')),
    'EVENT_DATA_RECEIVER': 'event_listener.dfusion_db.event_receivers.SnappInitializationReceiver',
    'NAME': 'snappBaseInit',
    'PUBLISH': True,
}
```

- In `EVENT_DATA_RECEIVER` Include the name of the class which is expected to receive (and handle the event).
- `NAME` must be unique.

This will direct your listener to the correct handler.

Now, we must include a class called **SnappInitializationReceiver**  in `event_listener.dfusion_db.event_receivers` (as specified by the **EVENT_DATA_RECEIVER** declared above).

This class must be an instance of the abstract class `GenericEventReceiver` which necessarily implements _real_save_ and _real_rollback_.

Generally speaking, this is where we should verify the integrity of the incoming event dictionary.

For example;

```python
class SnappInitializationReceiver(GenericEventReceiver):
    name = 'SnappInitialization'

    def real_save(self, parsed_event: Dict[str, Any], block_info=None):

        # Verify integrity of post data
        assert parsed_event.keys() == {'stateHash', 'maxTokens', 'maxAccounts'}, "Unexpected Event Keys"
        state_hash = parsed_event['stateHash']
        assert isinstance(state_hash, str) and len(state_hash) == 64, "StateHash has unexpected values %s" % state_hash
        assert isinstance(parsed_event['maxTokens'], int), "maxTokens has unexpected values"
        assert isinstance(parsed_event['maxAccounts'], int), "maxAccounts has unexpected values"

        try:
            initialize_accounts(parsed_event)
        except AssertionError as exc:
            logging.critical("Failed to record SnappInitialization [{}] - {}".format(exc, parsed_event))

    def real_rollback(self, decoded_event, block_info=None):
        # TODO - remove event from db
        pass
``` 

From here, one will want to include some kind of database interaction (usually adding and removing based on whether we are in real_save or real_rollback respectively). This us usually done in event_pusher.py

## Rust Event Listener (The Graph)

In `listener/subgraph_definition/dfusion` add an entry with the event signature in the `eventHandlers` list.

E.g.:

```yaml
specVersion: 0.0.1
...
dataSources:
  - kind: ethereum/contract
      ...
      eventHandlers:
        - ...
        - event: MyEvent(uint256)
          handler: rust
```

**Note that parameters of type uint have to be spelled out as uint256!**

The `handler` value should be `rust` to signal that native rust code is handling this event. This is assuming that the event is emitted from the same contract address as the other events in the list. If this is not the case, create a new `DataSource` entry below the existing one with the appropriate contract address (copying the values of other fields except `eventHandlers`).

Then, create an implementation of the `EventHandler` trait in `listener/src/event_handler/my_event_handler.rs`. The trait consists of a single function which given the event, block and tx data should return a list of EntityOperations (operations to the underlying database). 

Ideally this function should be as light-weight as possible and use most of the logic that is defined in the dfusion_core library which can be shared between the driver and the listener.

An example implementation for handling deposits is:

```rust
impl EventHandler for DepositHandler {
    fn process_event(&self, logger: Logger, _block: Arc<EthereumBlock>, _transaction: Arc<Transaction>, log: Arc<Log>) -> Result<Vec<EntityOperation>, Error> {
        let entity_id = util::entity_id_from_log(&log);
        let flux = PendingFlux::from(log);
        
        info!(logger, "Processing Deposit {:?}", &flux);
        
        let mut entity: Entity = flux.into();
        // We do not care about the ID inside the flux data model,
        // so we have to set them later.
        entity.set("id", &entity_id);
        
        Ok(vec![
            EntityOperation::Set {
                key: util::entity_key("Deposit", &entity_id),
                data: entity
            }
        ])
    }
}
```

Finally register your EventHandler inside the `RustHostRuntime` component. Inside the `new()` function, add the following line:
```rust
impl RustRuntimeHost {
    fn new() -> Self {
        let mut handlers = HashMap::new();
        ...
        register_event(
            &mut handlers,
            "MyEvent(uint256)",
            Box::new(MyEventHandler {})
        );
        ...
    }
}
```

An example PR that is introducing a new handler is https://github.com/gnosis/dex-services/pull/190