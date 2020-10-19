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