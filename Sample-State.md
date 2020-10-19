{\n
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;session: {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    userId: 1,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    username: 'Owen'
  },
  entities: {
    users: {},
    adventures: {
      '1': {
        description: 'THE BLACK SPOT AGAIN',
        id: 1,
        ownerId: 1,
        published: true,
        title: 'Treasure Island CHAPTER XXIX'
      }
    },
    pages: {
      '1': {
        adventureId: 1,
        content: 'content-string',
        id: 1,
        ownerId: 1,
        title: 'THE BLACK SPOT AGAIN - 1'
      },
      '2': {
        adventureId: 1,
        content: 'content-string',
        id: 2,
        ownerId: 1,
        title: 'THE BLACK SPOT AGAIN - 2'
      },
      '3': {
        adventureId: 1,
        content: 'content-string',
        id: 3,
        ownerId: 1,
        title: 'THE BLACK SPOT AGAIN - 3'
      },
      '4': {
        adventureId: 1,
        content: 'content-string',
        id: 4,
        ownerId: 1,
        title: 'THE BLACK SPOT AGAIN - 4'
      },
      '5': {
        adventureId: 1,
        content: 'But really, how?',
        id: 5,
        ownerId: 1,
        title: 'How did you fail a DC 1???'
      }
    },
    links: {
      '1': {
        fromId: 1,
        id: 1,
        ownerId: 1,
        text: 'PERSUASION (CHARISMA) DC 1 PASS',
        toId: 2
      },
      '2': {
        fromId: 1,
        id: 2,
        ownerId: 1,
        text: 'PERSUASION (CHARISMA) DC 1 FAIL',
        toId: 5
      },
      '3': {
        fromId: 2,
        id: 3,
        ownerId: 1,
        text: 'PERSUASION (CHARISMA) DC 1 PASS',
        toId: 3
      },
      '4': {
        fromId: 2,
        id: 4,
        ownerId: 1,
        text: 'PERSUASION (CHARISMA) DC 1 FAIL',
        toId: 5
      },
      '5': {
        fromId: 3,
        id: 5,
        ownerId: 1,
        text: 'PERSUASION (CHARISMA) DC 1 PASS',
        toId: 4
      },
      '6': {
        fromId: 3,
        id: 6,
        ownerId: 1,
        text: 'PERSUASION (CHARISMA) DC 1 FAIL',
        toId: 5
      }
    }
  },
  ui: {
    selectedAdventureId: 1,
    selectedPageId: 5
  }
}