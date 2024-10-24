Důležité informace: ConstraintLayout je flexibilní rozvržení, které umožňuje nastavit vztahy (constraints) mezi různými prvky UI. Může být použito k vytvoření komplexních rozvržení bez zanořování dalších rozvržení, což zlepšuje výkon aplikace.

Každý prvek může být „připoután“ (constrained) k jiným prvkům nebo k hranám obrazovky.
Je ideální pro vytvoření dynamického a responzivního rozložení.

```
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello, World!"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click me"
        app:layout_constraintTop_toBottomOf="@id/textView"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

</androidx.constraintlayout.widget.ConstraintLayout>

```

TextView je umístěn uprostřed nahoře a tlačítko pod ním, vše je zarovnáno ve středu.