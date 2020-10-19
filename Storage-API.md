Storage API:

  Basic CRUD, usually these methods are not called directly but rather used as a part of 
  vuex actions

   * Create a new document
   * @param {*} _
   * @param {Object} [data = {}]
   * @returns {Promise} document

  _function create(data = {})_

   * Read a document with `id` from the database 
   * @param {*} _
   * @param {String} [data = oid]
   * @returns Promise

  _function read(id)_

   *  Update the document
   * @param {*} _
   * @param {Object} [data = {oid: required, ...}]
   * @returns {Promise} document

  function update(data)
  
   * Delete the document with `id`
   * @param {*} _
   * @param {String} [data = oid]
   * @returns {Promise} document

  funciton delete(id)

   * Update the document by key path. Assume a document has the following structure 
   * { id: 1, logo: { icon: { name: 'mdi-security', color: 'green', options: [ {test: 1} {test: 2} ]} } }
   *  keyPath will be 'logo.icon.name' or logo.icon.options.0.test
   * @param {*} id
   * @param {*} data
   * @returns {Promise} document

  function updateByKeyPath(id, data)

  Collection operations

  * Get list of all documents 
  * @returns {Promise} array of documents
  
  function list(offset, limit, index, filter) 

   * Get list of all documents sorted by `index`
   * 
   * @param {*} index
   * @returns {Promise} array of documents

  function listByIndex(index)

   * Get pagination metadata
   * @param {number} [page=1]
   * @param {number} [pageSize=100]
   * @returns {Promise} object 

  pagination(page = 1, pageSize = 100) 

   * Get total number of documents
   * @returns Number
  
  count() 