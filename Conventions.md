# Keeping view lifecycle methods simple

The `onCreate()` method should never have any logic in it unless strictly unavoidable. Good programming practice dictates that modularisation should be a priority. All logic should be abstracted to their own methods, and then called from the lifecycle methods. In the case of initially setting up the activity and view bindings, the following is a template that always ensures separation of duties.

```kt
class LoginActivity 
    : AppCompatActivity() {

    private lateinit var binding: ActivityLoginBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setupBindings()
        setupLayoutUi() // <-- These must be called in this order before everything else

        // <-- Initialise lateinit dependencies such as services here
        // <-- Call any methods to set up listeners
    }


    private fun setupBindings() {
        binding = ActivityLoginBinding.inflate(layoutInflater)
    }

    private fun setupLayoutUi() {
        enableEdgeToEdge()
        setContentView(binding.root)

        // <-- Add anything to do with configuring UI
    }
}
```