TODO: Make this page pretty

It is possible to allow Spy HP/MP on group and disallow for target (and vice versa).\

# Add the "REAL" mode
In order to be able to use the REAL mode, you will have to implement two new packets:
- `aa_st`: copy paste `st`, change the header for `aa_st`, and the arguments should be: `aa_st {currentHp} {maxHp} {currentMp} {maxMp}`
- `aa_pst`: copy paste `pst`, change the header for `aa_pst`, and the arguments should be: `aa_pst {groupSlot} {currentHp} {maxHp} {currentMp} {maxMp}`