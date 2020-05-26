## Configurations

## Configuration of `settings.yml`

settings.yml is a main config for editing value.

```text
settings:
  clans:
    max-level: 5
    # if you don't know what your doing. leave it.
    bank:
      min-deposit: 100
    banks:
    - 'economy'
    create:
      allowed-characters: ' aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQrRsStTuUvVwWxXyYzZ1234567890'
      min-letters: 3
      max-letters: 16
clans:
  perks:
    members:
      max-level: 4
      levels:
      - '0:4:economy:0'
      - '1:5:economy:10000'
      - '2:6:economy:20000'
      - '3:7:economy:30000'
      - '4:8:economy:40000'
    damage-increase:
      max-level: 3
      levels:
      - '0:0.00:economy:0'
      - '1:1.5:economy:100000'
      - '2:3.0:economy:350000'
      - '3:4.5:economy:400000'
  rankPermissions:
    Admin:
      identity: 1
      prefix: '&c&lADMIN'
      permissions:
      - 'invite'
      - 'alliance'
      - 'friendlyfire'
      - 'kick'
      - 'promote'
      - 'demote'
      - 'deposit'
      - 'withdraw'
      - 'perks'
    Moderator:
      prefix: '&3&lMOD'
      identity: 2
      permissions:
      - 'invite'
      - 'alliance'
      - 'friendlyfire'
      - 'kick'
      - 'deposit'
      - 'withdraw'
    Member:
      prefix: '&7&lMember'
      identity: 3
      permissions:
      - 'invite'
      - 'deposit'
    Recruit:
      prefix: '&8&lRecruit'
      identity: 4
      permissions:
      - 'deposit'
```