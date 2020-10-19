Modals:

  Usage of modals windows (dialogs) is centralised via vuex state. In order to open modal window, it should be set by calling `setModal` first

     dispatch("Config/setModal", {
        title: String (title that appears on window appbar)
        template: String (name of the template module)
        width: String (modal width in px)`
     })

  then calling `toggleModal`

    dispatch("Config/toggleModal") 

  To close the modal, call `toggleModal` again