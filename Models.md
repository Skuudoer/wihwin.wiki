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