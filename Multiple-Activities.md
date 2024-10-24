V Androidu lze aplikaci rozdělit do několika aktivit, které reprezentují různé obrazovky. Každá aktivita může obsahovat své vlastní UI a logiku. Když přecházíte mezi aktivitami, používáte Intent k navigaci.

Používání více aktivit umožňuje přehlednější strukturu aplikace.
Mezi aktivitami můžete předávat data pomocí Intent.
Ukázka kódu (Vytvoření dvou aktivit):

První aktivita (MainActivity):

```class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val button: Button = findViewById(R.id.button)
        button.setOnClickListener {
            // Spustit SecondActivity
            val intent = Intent(this, SecondActivity::class.java)
            startActivity(intent)
        }
    }
}

```
Druhá aktivita (SecondActivity):

```class SecondActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_second)
    }
}

```
XML rozvržení pro obě aktivity (activity_main.xml a activity_second.xml) by mělo obsahovat základní UI, například tlačítko pro přechod na další aktivitu.

Další materiály: https://www.itnetwork.cz/java/android/intenty