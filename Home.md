What servers are my server talking to?
---
Run this sql query on your db:

    SELECT * FROM destinations;

What servers are currently participating in this room?
---
Run this sql query on your db:

    SELECT DISTINCT split_part(state_key, ':', 2)
        FROM current_state_events AS c
        INNER JOIN room_memberships AS m USING (room_id, event_id)
        WHERE room_id = '!cURbafjkfsMDVwdRDQ:matrix.org' AND membership = 'join';

Manually resetting passwords:
---
See https://github.com/matrix-org/synapse/blob/master/README.rst#password-reset
