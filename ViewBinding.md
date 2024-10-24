ViewBinding je technika v Androidu, která umožňuje snadno přistupovat k prvkům UI z kódu pomocí jejich ID. Odstraňuje potřebu metody findViewById.

Důležité informace:

Automaticky generuje vazby pro každý layout soubor.
Typově bezpečné přístupování k prvkům v layoutu.
viewbidning se musí povolit v graddle

````class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Nyní můžete přistupovat k prvkům přímo přes binding
        binding.textView.text = "Hello, ViewBinding!"
    }
}
````
Dá se povolovat dvěma způsoby, já preferuji tento starý způsob:
````android {
    ...
    viewBinding {
        enabled = true
    }
}
````
Nový způsob:
````
android {
    ...
    buildFeatures {
        viewBinding = true
    }
}

````
