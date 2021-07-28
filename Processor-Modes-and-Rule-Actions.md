## Current situation

Sf-processor provides two options to control rule-driven filtering, record tagging and alert generation. The first parameter is the policy engine `mode` that is set in the processor pipeline specification. The second parameter is the rule `action` that can be set individually for each each rule.

The policy file of the policy engine can contain two different types of rules:
-- Action rules allow augmenting records with additional attributes (tagging). The enrichment takes places if the current event matches condition part of the rule. Action rules can also be used for generating alerts.
-- Filter rules specify conditions for suppressing events. This means that only records will be pushed upstream that __do not match__ any filter rule. If the policy file contains both types of rules, filter rules will be evaluated first.
  
The policy engine mode currently allows there possible values:

- `bypass` means not to apply any policy
- `filter` means to only apply filter rules
- `alert` means to also apply action rules for alert generation or tagging

The rule action parameters currently allows three different values `alert`, `tag`, or `hash` or combinations thereof. I serves only as a placeholder for future implementations since the current implementations ignores the action parameter.

## Proposal

The current implementation must be improved in two aspects:
- Distinguish tagging behavior (enrichment of all events) from alert generation (passing on only events that match action rules). 
- Use action parameters to overrule the policy engine mode for a particular rule.
- Enable hash computation of the process executable for particular events.

### Policy engine modes

`Bypass` mode will by dropped and replaced by a new plugin that directly connects the sysflowreader with an exporter. In this case is is not necessary anymore to specify a policy  engine. The following modes will be offered

| Mode | Description |
|------|-------------|
| `tag` (default) |  Apply filter and action rules. Enrich (tag) events that match the condition of an action rule with tags, policy name and description. Pass one all other events unchanged |
| `alert` | Apply filter and action rules. Enrich (tag) events that match the condition of an action rule with tags, policy name and description, and severity. Suppress all other events. |
| `filter` | Apply only filter rules and ignore action rules. |
 
### Run action values

Action values specified for a particular action rule will take precedence over the general policy engine mode. There will be only two possible values `tag` and `alert` which are mutually exclusive.

| Action value | Description |
|------|-------------|
| `tag` (default) |  Enrich (tag) matching events with tags, policy name and description |
| `alert` | Enrich (tag) matching events tags, policy name and description, and severity. Suppress all other events. |

## Hashes

Sysflow can compute hash values of the process executable of the current event. This functionality is orthogonal to the action value and can be requested by specifying an additional rule parameter `hash` in an action rule. Hashes will only be computed for matching events. The value must be a list of the requested hash algorithms. 

| Hash value | Description |
|------|-------------|
| `md5` | Compute the md5 hash of the process executable and add the value as an md5 hash attribute |
| `sha1` | Compute the sha-1 hash of the process executable and add the value as an sha1 hash attribute |






