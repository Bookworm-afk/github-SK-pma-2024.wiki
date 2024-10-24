Toast a Snackbar jsou uživatelská oznámení, která jsou krátce zobrazena uživateli bez nutnosti interakce. Toast se zobrazuje jako malé okno, zatímco Snackbar může obsahovat akce (např. tlačítko „Undo“).

Důležité informace:

Toast: Krátká zpráva, která zmizí automaticky.
Snackbar: Krátká zpráva s možností akce, zobrazovaná na spodní části obrazovky.

Toast:

Copy code
Toast.makeText(context, "Hello, this is a Toast!", Toast.LENGTH_SHORT).show()
Ukázka kódu (Snackbar):

Snackbar:

Copy code
Snackbar.make(view, "This is a Snackbar", Snackbar.LENGTH_LONG)
    .setAction("Undo") {
        // Akce po kliknutí na tlačítko Undo
    }.show()