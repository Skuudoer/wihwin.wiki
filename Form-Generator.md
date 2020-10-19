Form Generator:

The application forms are built dynamically from a schema. The schema is an array of POJO in the following format, each object defines an individual field   

    const schema = [
      {
        key: String (corresponding document key)
        type: String (field type, one of the following is available: text-input, text-area-input, switch, list-select, date-select)
        width: String (field length in px)
        options: Object (an optional object with any additional formatting attributes that should be passed directly to the component)
      },
      ...
    ]

The results are bind to an object   

Usage:   
    `ww-form-generator(  
      :width="component widht"  
      :schema="schema array"  
      v-model="formData"  
    )  `

`formData` has an attribute `valid` (Boolean). If any validation rules passed via `schema.options` are failed the attribute will be `false`, otherwise it will return `true`   
