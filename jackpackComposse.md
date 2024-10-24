Jetpack Compose je moderní toolkit pro vytváření uživatelských rozhraní (UI) v Android aplikacích pomocí deklarativního přístupu. Místo používání XML pro definici UI můžete v Compose psát čistý Kotlin kód.

Důležité informace:

Umožňuje snadno tvořit dynamické uživatelské rozhraní.
Používá deklarativní syntaxi, což znamená, že popisujete, jak by mělo UI vypadat v závislosti na stavech aplikace.


```import androidx.compose.material.*
import androidx.compose.runtime.*
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.foundation.layout.*

@Composable
fun Greeting(name: String) {
    Text(text = "Hello, $name!")
}

@Preview

@Composable
fun PreviewGreeting() {
    Greeting(name = "World")
}```

