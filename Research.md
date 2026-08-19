## Methods for how a primitive can bypass a hook

Layer mismatch — evidence exists, in a source nobody queries for this technique. Blocked senders lands in EmailEvents, not mailbox audit.

Principal mismatch — the event is attributed to a system assistant rather than the compromised user, so user-centric correlation drops it.

Temporal decoupling — the effect fires asynchronously, outside any correlation window anchored on the anomalous sign-in.

Verb mismatch — operation name differs from what the content matches (New- vs Set- vs Update-).

Schema mismatch — same logical event, different payload shape, parser drops it (Parameters vs OperationProperties).

Causal opacity — the effect is logged, but the record doesn't name what caused it. No join key back to the config change.

Semantic camouflage — indistinguishable from sanctioned compliance or admin activity.
