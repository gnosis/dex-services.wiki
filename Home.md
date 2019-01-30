Welcome to the dex-services wiki!


See our Developer Environment [Setup](https://github.com/gnosis/dex-services/wiki/Developer-Environment-Configuration---PyCharm)

# Guide: Adding Event Listener

In `listener/config/settings.py` (at the bottom), there is a list of existing Events in a global constant ETH_EVENTS. For example, 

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

From here, one will want to include some kind of database interaction (usually adding and removing based on whether we are in real_save or rea_rollback respectively). This us usually done in event_pusher.py


