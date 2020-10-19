Store API
  Vuex actions. These actions can be extended with additional actions by importing the helper module and adding the exported functions to the `actions` object, e.g.

  // API service
  import Services from "@/services";
  const api = Services.get('service_name');

  const store.actions = {
    ...actionsCore({ api }
  }

   * Bulk add all objects from `collection` to the store, call mutation `add`
   * @param {*} { commit }
   * @param {*} collection

  function bulkAdd({ commit }, collection)

   * Copies a single object from `store.collection` to `store.active`
   * @param {*} { commit }
   * @param {*} id

  function setActiveItem({ commit }, key) 

   * Bulk load all documents from the database then calls `bulkAdd` to add them to the store
   * @param {*} { commit, dispatch }
   * @returns {Promise} array of documents

  function async loadCollection({ commit, dispatch }, {offset = 0, limit = 50, index = api.schema.idAttribute, filter } = {})

   * Create a new document
   * @param {*} { commit }
   * @param {*} obj
   * @returns {Promise} document
  
  function async create({ commit }, obj)

   * Create or update a document if exists
   * @param {*} { state, commit }
   * @param {*} item
   * @returns {Promise} document

  function async createOrUpdate({ state, commit }, obj)

   * Reads a single document from the database, it is a wrapper for API `read`
   * @param {*} _
   * @param {*} id
   * @returns {Promise} document
   */
  function async read(_, id)

   * Update the document 
   * @param {*} { state, commit }
   * @param {*} item
   * @returns {Promise} document

  function async update({ state, commit }, obj)

   * Update the document by key path
   * @param {*} { state, commit }
   * @param {*} { oid, keyPath, value }
   * @returns {Promise} document

  function async updateByKeyPath({ state, commit }, { oid, keyPath, value })

   * Delete the document
   * @param {*} { commit }
   * @param {*} oid
   * @returns
  
  function async delete({ commit }, oid)

   * Count the number of documents, with optional filter
   * @param {*} _
   * @param {*} [filter=undefined]
   * @returns
  
  function async count(_, filter = undefined)

   * Expose document schema
   * @returns {Object} schema

  function schema()

   * Exposes document model
   * @returns {Object} model

  function model()