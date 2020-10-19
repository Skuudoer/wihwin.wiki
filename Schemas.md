

## General
### File object   
    const file = new schema.Entity('file')    

### Widget object     
    const widget = new schema.Entity('widget')    

### Avatar object    
    const avatar = new schema.Entity('avatar')    

### Icon object    
    const icon = new schema.Entity('icon', {}, { idAttribute: 'key' })    

### Address object 
    const address = new schema.Entity('address')    

### User object
    const user = new schema.Entity('user', { avatar: avatar, adress: address }, { idAttribute: 'oid' })    

### Organization object    
    const organization = new schema.Entity('organization', { avatar: avatar, address: address, members: [user] }, { idAttribute: 'oid' })    

### Config object    
    const config = new schema.Entity('config')    

### Action object
    const action = new schema.Entity('action', {}, { idAttribute: 'oid' })    

### Label object    
    const label = new schema.Entity('label', { action: action }, { idAttribute: 'oid' })    

### Activity object - user actions    
    const activity = new schema.Entity('activity', { user: user }, { idAttribute: 'oid' })    

###  Note object - text     
    const note = new schema.Entity('note', { author: user }, { idAttribute: 'oid' })    

### Comment object    
    const comment = new schema.Entity('comment', { author: user }, { idAttribute: 'oid' })    

### Event object    
    const event = new schema.Entity('event', { labels: [label] }, { idAttribute: 'oid' })    

### Task object    
    const task = new schema.Entity('task', { actions: [action], assignedTo: user, labels: [label] }, { idAttribute: 'oid' })    

### Attachment object    
    const attachment = new schema.Entity('attachment', {}, { idAttribute: 'oid' })    

### Automation     
    const stencil = new schema.Entity('stencil', {}, { idAttribute: 'oid' })    
    const connector = new schema.Entity('connector')    
    const playbook = new schema.Entity('playbook', { stencils: [stencil], connectors: [connector], activities: [activity] }, { idAttribute: 'oid' })    

### Kanban
    const field = new schema.Entity('field', {}, { idAttribute: 'oid' })    
    const checklist = new schema.Entity('checklist', { tasks: [task], labels: [label] }, { idAttribute: 'oid' })    
    const card = new schema.Entity('card', { actions: [action], attachments: [attachment], checklists: [checklist], comments: [comment], fields: [field], labels: [label], notes: [note] }, { idAttribute: 'oid' })    
    const list = new schema.Entity('list', { cards: [card], labels: [label] }, { idAttribute: 'oid' })    
    const board = new schema.Entity('board', { lists: [list], members: [user], labels: [label], activities: [activity], config: config }, { idAttribute: 'oid' })    


## Project
### Tile - is an element of project view  
    const tile = new schema.Entity('tile', {}, { idAttribute: 'oid' })    
    const project = new schema.Entity('project', { avatar: avatar, tiles: [tile], client: organization, members: [user], activities: [activity], config: config }, { idAttribute: 'oid' })    