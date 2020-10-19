## Board model

    const Board = () => {    
      return {    
        oid: undefined,    
        orderId: undefined,    
        title: undefined,
        description: undefined,    
        config: {},    
        cardId: 0,    
        panelId: 0,    
        labels: [],    
        members: [],    
        panels: [],    
      }
    };

## Card model        
    const Card = () => {    
      return {    
        /** A unique card identifier.    
         *  UUID v4 formated identifier, automatically assigned by Dexie when the document is created    
        */    
        oid: undefined,    
        /** Card pinned status.    
         *  When pinned is set to 'true', it prevents card from moving.     
         *  @default false     
        */    
        pinned: false,    
        /** Card expanded status.    
         *  It defines whether the card apears collapsed or expanded.    
         *  @default false     
        */
        expanded: false,    
        /** Card title.     
         *  The title that appears on the card toolbar.    
         *  @default undefined    
        */    
        title: undefined,    
        /** Card cover image.    
         *  The covers appears at the top of the card if enabled.     
         *  @default undefined    
        */    
        cover: undefined,    
        /** Card description.    
         *  If defined the description appears on the card     
         *  @default undefined    
        */    
        desciption: undefined,    
        /** Actions.    
         * An action or playbook can be attached to the card.    
         * The action will be executed when conditions are triggerred    
         * @default []    
        */    
        actions: [],    
        /** File attachments to the card     
         * @default []    
        */    
        attachments: [],    
        /** Checklists    
         * @default []    
         */    
        checklists: [],
        /** Comments     
         * @default []    
        */    
        comments: [],    
        /** Custom fields    
         * @default []    
        */    
        fields: [],    
        /** Labels     
         * @default []    
        */    
        labels: [],    
        /** Notes     
         * @default []    
        */    
        notes: []    
      }    
    };    


## Contact model

    const Contact = () => {    
      return {    
        oid: undefined,    
        firstName: undefined,    
        lastName: undefined,    
        email: undefined,    
        phone: undefined,    
        mobile: undefined    
      }    
    };    

## Icon model

    const Icon = () => {
      return {
        key: undefined,
        name: undefined,
        svgPath: undefined
      }
    };

## Label model

    const Label = () => {
      return {
        oid: undefined,
        text: undefined,
        color: undefined,
        action: {}
      }
    };

# Organization model

    const Organization = () => {
      return {
        oid: undefined,
        name: undefined,
        address: {},
        avatar: {
          background: 'primary',
          iconName: undefined,
          iconColor: undefined,
          image: undefined,
          textColor: 'white'
        },
        members: []
      }
    };

## Pattern model

    const Pattern = () => {
      return {
        oid: undefined,
        title: undefined,
        desc: undefined,
        category: undefined,
        logo: {
          backgroundColor: undefined,
          iconName: undefined,
          iconColor: undefined,
          image: undefined,
          text: undefined
        },
        cardId: 0,
        panelId: 0,
        panels: [],
        // labels is an array of simple objects [{ name: 'string', 'color': string }]
        labels: [],
        customProps: [],
        actions: [],
        mapLabelToProps: [{ labelId: '', propId: '' }],
        mapLabelToAction: [{ labelId: '', actionId: '' }],
        isTemplate: false
      }
    };

## Profile model

    const Profile = () => {
      return {
        nickName: undefined,
        firstName: undefined,
        lastName: undefined,
        avatar: {
          imageBlob: undefined,
          imageName: undefined,
          iconName: undefined,
          iconColor: undefined,
          backgroundColor: undefined
        }
      }
    };

## Project model

    const Project = () => {
      return {
        oid: undefined,
        title: undefined,
        desc: undefined,

        // Copy of the client's logo or custom icon/image
        logo: {
          backgroundColor: undefined,
          iconName: undefined,
          iconColor: undefined,
          image: undefined
        },

        // Time
        startDate: undefined,
        finishDate: undefined,

        // Copy of client object 
        client: {},

        // Data
        // Kanban boards store
        boards: {},

        // Tiles store
        tiles: {
          basic: {
            title: "Project Details",
            schema: [
              { type: 'resource', fields: ['logo'], component: 'avatar' },
              { type: 'static', fields: ['title'], component: 'text' },
              { type: 'static', fields: ['desc'], component: 'textarea' },
            ]
          },
          budget: {},
          findings: {
            schema: [
              { type: 'computed', fields: ['findingsHigh', 'findingsTotal'], component: 'circular-graph' },
              { type: 'computed', fields: ['findingsMedium', 'findingsTotal'], component: 'circular-graph' },
              { type: 'computed', fields: ['findingsLow', 'findingsTotal'], component: 'circular-graph' }
            ]
          },
          team: {},
          timeline: {},
          categories: {}
        },
        // Schemas store
        schemas: {},
        views: {},
        computed: {
          findingsTotal: { keyPath: 'labels', values: 'finding', method: 'count' },
          findingsHigh: { keyPath: 'labels', values: ['finding', 'high'], method: 'count' },
          findingsMedium: { keyPath: 'labels', values: ['finding', 'medium'], method: 'count' },
          findingsLow: { keyPath: 'labels', values: ['finding', 'low'], method: 'count' },
          cwe: { keyPath: 'labels', values: ['findings', 'cwe'], method: 'count' },
          owasp: { keyPath: 'labels', values: ['findings', 'owasp'], method: 'count' },
          members: { keyPath: 'members', values: ['name'], method: 'list' }
        },
        custom: {
          // boards.forEach => board.labels.filter('findings') => [array].length
          findings: { type: "computed", rule: '{ "var" : "test"}' }
        },
        labels: [
          { text: 'findings', color: "green", location: "keyPath, e.g. boards.oid.panels.0.card.oid" },
          { text: 'high', color: "yellow", location: "keyPath, e.g. boards.oid.panels.0.card.oid" },
          { text: 'medium', color: "blue", location: "keyPath, e.g. boards.oid.panels.0.card.oid" }
        ],
        // Timestamps
        created: undefined,
        createdBy: {},
        updated: undefined,
        updatedBy: {},
      }
    };


## File model

    const FileModel = () => {
      return {
        oid: undefined,
        name: undefined,
        type: undefined,
        parentDir: undefined,
        blob: undefined,
        md5hash: undefined,
      }
    };

## User model

    const User = () => {
      return {
        oid: undefined,
      }
    };

## Widget model

    const Widget = () => {
      return {
        oid: undefined,
      }
    };