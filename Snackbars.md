Snackbars:

Usage of snackbar (on screen notification) is centralised via vuex state. In order to show snackbard, it should be set by calling `setSnackbar` first

    dispatch("Config/setSnackbar", {
        color: String (snackback background color)
        delay: Number (optional: how long should be snackbar visible)
        text: String (notificatio text)
        button: false (optional: show close button)
    })

then call `toggleSnackbar`

    dispatch("Config/toggleSnackbar")

The snackbar will close automatically after delay time expires. To close the snackbar manually, enable close button in `setSnackbar` 