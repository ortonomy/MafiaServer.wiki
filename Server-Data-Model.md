Rules for Mafia:

7 players
1 judge
Nights
Days
Dead
Alive
Roles
Alignment
Abilities 
Powers
Win states

Global abilities:
```
const abilities = new Set('canKill','canReveal','canHeal','canSpeak');
```
Global constraints:
```
const constraints = new Set('nightOnly','dayOnly','anytime');
```

Global alignment:
```
const alignment = new Set('mafia','village','neutral')
```

Global statuses:
```
const statuses = new Set('alive','dead','sleeping','awake');
```
Global cycle:
```
const cycle = ['day','night'];
```

Powers:
combination of global abilities + constraints + alignment

ex: 
```
killer = {
    abilities: ['canKill'],
    constraints: ['nightOnly'],
    alignment: ['mafia']
}
```

```
dayChat = {
    abilities: ['canChat'],
    constraints: ['dayOnly'],
    alignment: ['anyone']
}
```
```
nightChat = {
    abilities: ['canChat'],
    constraints: ['nightOnly'],
    alignment: ['mafia']
}
```
```
investigator = {
    abilities: ['canReveal'],
    constraints: ['nightOnly'],
    alignment: ['village']
}
```
```
protector = {
    abilities: ['canHeal'],
    constraints: ['nightOnly'],
    alignment: ['village']
}
```


Roles:
```
const roles = {
    village: {
        cop: {
            powers: ['investigator','dayChat']
        },
        doctor: {
            powers: ['protector','dayChat']
        },
        peasant: {
            powers: ['dayChat']
        }
    },
    mafia: {
        mafioso: {
            powers: ['nightChat','dayChat','killer']
        }
    }
}
```
Global rulesets:
```
const rulesets = {
    standard: {
        startNight: 'night';
        numPlayers: 7,
        specialRoles: ['mafioso','mafioso','cop','doctor'],
        winConditions:
            [
                {
                    label: 'mafiaWin',
                    mafia: 2,
                    village: 2
                },
                {
                    label: 'villageWin',
                    mafia: 0,
                    village: 1
                }
            ]
    }
}
```






