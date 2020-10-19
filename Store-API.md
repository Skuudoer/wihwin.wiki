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

  _function bulkAdd({ commit }, collection)_

   * Copies a single object from `store.collection` to `store.active`
   * @param {*} { commit }
   * @param {*} id

  _function setActiveItem({ commit }, key)_ 

   * Bulk load all documents from the database then calls `bulkAdd` to add them to the store
   * @param {*} { commit, dispatch }
   * @returns {Promise} array of documents

  _function async loadCollection({ commit, dispatch }, {offset = 0, limit = 50, index = api.schema.idAttribute, filter } = {})_

   * Create a new document
   * @param {*} { commit }
   * @param {*} obj
   * @returns {Promise} document
  
  _function async create({ commit }, obj)_

   * Create or update a document if exists
   * @param {*} { state, commit }
   * @param {*} item
   * @returns {Promise} document

  _function async createOrUpdate({ state, commit }, obj)_

   * Reads a single document from the database, it is a wrapper for API `read`
   * @param {*} _
   * @param {*} id
   * @returns {Promise} document
   */

  _function async read(_, id)_

   * Update the document 
   * @param {*} { state, commit }
   * @param {*} item
   * @returns {Promise} document

  _function async update({ state, commit }, obj)_

   * Update the document by key path
   * @param {*} { state, commit }
   * @param {*} { oid, keyPath, value }
   * @returns {Promise} document

  _function async updateByKeyPath({ state, commit }, { oid, keyPath, value })_

   * Delete the document
   * @param {*} { commit }
   * @param {*} oid
   * @returns
  
  _function async delete({ commit }, oid)_

   * Count the number of documents, with optional filter
   * @param {*} _
   * @param {*} [filter=undefined]
   * @returns
  
  _function async count(_, filter = undefined)_

   * Expose document schema
   * @returns {Object} schema

  _function schema()_

   * Exposes document model
   * @returns {Object} model

  _function model()_