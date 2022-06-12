TODO: Make this page pretty

It is possible to allow Spy HP/MP on group and disallow for target (and vice versa).\
It requires a modification in your server codebase if you are on an OpenNos based server (that includes Vanosilla and NosCore).

## `pst` packet modification
Be careful, there is two `pst` packet. The one that requires a modification is sent by the server and received by the client.\
I will take as an example the code of Vanosilla since it is the emulator used on Flowx3 server (thanks again for letting me access to your test environment btw).\
The current code is:
```cs
        public static List<string> GeneratePartyUiPackets(this IClientSession session)
        {
            var str = new List<string>();

            IReadOnlyList<IPlayerEntity> groupMembers = session.PlayerEntity.GetGroup().Members;

            // entwell mixing pets slots & group slots :/
            int groupSlotPetOffset = 3;

            for (int i = 0; i < groupMembers.Count; i++)
            {
                IPlayerEntity member = groupMembers[i];

                if (member.Id == session.PlayerEntity.Id)
                {
                    continue;
                }

                byte groupSlot = (byte)(i + groupSlotPetOffset);
                str.Add(
                    $"pst 1 {member.Id} {groupSlot.ToString()} {member.GetHpPercentage()} {member.GetMpPercentage()} {member.Hp} {member.Mp} {(byte)member.Class} {(byte)member.Gender} {(member.UseSp ? member.Morph : 0)}{member.BuffComponent.GetAllBuffs().Aggregate(string.Empty, (current, buff) => current + $" {buff.CardId}.{buff.CasterLevel}")}");
            }

            return str;
        }
```
(This is nearly a copy/paste for OpenNos, quite different for NosCore though, but same idea)

The problem is, if you have a group of 2 characters, you can't actually know in which group slot the other character is.\
Scenario 1 with only two characters:\
You invite Character1. Character1 will have for groupSlot, 4.\
Scenario 2 with only two characters:\
Character1 invite you. Character1 will have for groupSlot, 3.

You can start to understand the issue.\
Now, imagine with 3 characters, you can have groupSlot 3, 4, 5 so you'll never know which gauge should be filled with hp/mp.

It requires two modifications:
1) `groupSlot` should start to 2 instead of 3 for players (keep it 0 for partner, 1 for mate)
2) Entirely ignore your character.

Here is the code fixed:

```cs
        public static List<string> GeneratePartyUiPackets(this IClientSession session)
        {
            var str = new List<string>();

            IReadOnlyList<IPlayerEntity> groupMembers = session.PlayerEntity.GetGroup().Members;

            // entwell mixing pets slots & group slots :/
            int currentGroupSlot = 2; // <- HERE, change 3 to 2 and change the name to a more explicit one

            for (int i = 0; i < groupMembers.Count; i++)
            {
                IPlayerEntity member = groupMembers[i];

                if (member.Id == session.PlayerEntity.Id)
                {
                    continue;
                }

                //byte groupSlot = (byte)(i + groupSlotPetOffset); // <- HERE, comment the line
                str.Add(              // v HERE, change to currentGroupSlot
                    $"pst 1 {member.Id} {currentGroupSlot.ToString()} {member.GetHpPercentage()} {member.GetMpPercentage()} {member.Hp} {member.Mp} {(byte)member.Class} {(byte)member.Gender} {(member.UseSp ? member.Morph : 0)}{member.BuffComponent.GetAllBuffs().Aggregate(string.Empty, (current, buff) => current + $" {buff.CardId}.{buff.CasterLevel}")}");
                currentGroupSlot++; // <- HERE, increment currentGroupSlot by 1
            }

            return str;
        }
```
This way, we will always have the right groupOrder: 2 for the first character, 3 for the second.

# Add the "REAL" mode
In order to be able to use the REAL mode, you will have to implement two new packets:
- `aa_st`: copy paste `st`, change the header for `aa_st`, and the arguments should be: `aa_st {currentHp} {maxHp} {currentMp} {maxMp}`
- `aa_pst`: copy paste `pst`, change the header for `aa_pst`, and the arguments should be: `aa_pst {groupSlot} {currentHp} {maxHp} {currentMp} {maxMp}`